---
slug: llm-tokenizers-token-counts-measured
title: "Why the Same Text Costs 10x More Tokens: LLM Tokenizers, Measured"
excerpt: LLMs read tokens, not characters, and you pay per token. We ran three real tokenizers (GPT-4's cl100k, GPT-4o's o200k and Llama 3's) over the same sentence in seven languages, the same data in five formats and the same function in four layouts. Here is what changes the count, by how much, and what it means for cost and context windows.
tags: ["ai-engineering", "llm", "tokenizers", "cost", "context-window"]
cover: /blog-images/llm-tokenizers-token-counts-measured/cover.png
---

Every LLM price list, context window and rate limit is written in **tokens**. A model with a "128k context" can read 128,000 tokens at once. An API that charges per million input tokens charges for tokens, not characters or words.

So how many tokens is your text? The usual answer is a rule of thumb: about 4 characters, or three quarters of a word, per token in English. That rule is fine for English prose. It is badly wrong for Hindi or Tamil, a bit wrong for code, and wrong in a way you can control for structured data like JSON.

We measured it. Three real tokenizers, run locally over the same content written different ways:

- **cl100k_base**, used by GPT-4 and GPT-3.5 Turbo.
- **o200k_base**, used by GPT-4o and later OpenAI models (the `js-tiktoken` 1.0.21 library maps `gpt-4o`, `gpt-4.1`, `o1`, `o3` and `gpt-5` to it).
- **Llama 3's tokenizer**, used by Meta's open-weight Llama 3 models (via `llama3-tokenizer-js` 1.2.0).

Each model family has its own tokenizer, so exact counts for other models (Claude, Gemini, Mistral) will differ. The *patterns* are what carry over.

## What a token is

> **Short answer:** A token is a chunk of text from a fixed vocabulary of about 100,000 to 200,000 pieces. Common words are one token; rare words, numbers and non-Latin scripts get split into several.

A model cannot read letters directly. It reads a list of integers, one per token, and each integer is a row in its vocabulary. The **tokenizer** is the program that turns text into that list and back.

Here is how `o200k_base` and `cl100k_base` split some short strings (each quoted piece is one token):

```text
"strawberry"                       o200k: "st" "raw" "berry"  | cl100k: "str" "aw" "berry"
" strawberry"                      o200k: " strawberry"  | cl100k: " strawberry"
"Strawberry"                       o200k: "Str" "aw" "berry"  | cl100k: "Str" "aw" "berry"
"STRAWBERRY"                       o200k: "ST" "RAW" "B" "ERRY"  | cl100k: "ST" "RAW" "B" "ERRY"
"1234567"                          o200k: "123" "456" "7"  | cl100k: "123" "456" "7"
"3.14159"                          o200k: "3" "." "141" "59"  | cl100k: "3" "." "141" "59"
"2026-12-07"                       o200k: "202" "6" "-" "12" "-" "07"  | cl100k: "202" "6" "-" "12" "-" "07"
"₹4,999"                           o200k: "₹" "4" "," "999"  | cl100k: "�" "�" "4" "," "999"
"👍"                               o200k: "👍"  | cl100k: "�" "�" "�"
"👨‍👩‍👧"                         o200k: "�" "�" "‍" "�" "�" "‍" "�" "�"  | cl100k: "�" "�" "�" "�" "�" "�" "�" "�" "�" "�" "�" "�" "�"
"ChatGPT"                          o200k: "Chat" "GPT"  | cl100k: "Chat" "G" "PT"
"useEffect"                        o200k: "use" "Effect"  | cl100k: "use" "Effect"
"antidisestablishmentarianism"     o200k: "ant" "idis" "est" "ablishment" "arian" "ism"  | cl100k: "ant" "idis" "establish" "ment" "arian" "ism"
"नमस्ते"                           o200k: "न" "म" "स्त" "े"  | cl100k: "न" "म" "स" "्�" "�" "े"
```

A few things to notice:

- **The leading space matters.** `" strawberry"` (with a space, as it appears mid-sentence) is a single token. `"strawberry"` at the start of a line is three: `st`, `raw`, `berry`. Different tokens, different numbers.
- **Case matters.** `STRAWBERRY` is four tokens. Text in capitals costs more.
- **Numbers are split into chunks of up to three digits.** `1234567` is `123`, `456`, `7`. A date is six tokens.
- **The `�` pieces are not errors.** Tokenizers work on bytes, and a character outside the vocabulary is split into its raw UTF-8 bytes. A single `👍` is one token in `o200k_base` but three byte-tokens in `cl100k_base`. The family emoji (three people joined by invisible characters) is 8 tokens in one and 13 in the other.
- **The two vocabularies agree on most English** but differ on everything else. `o200k_base` has roughly twice as many entries (its special end-of-text token sits at ID 199,999, against 100,257 in `cl100k_base`), and, as the next sections show, it handles other languages far better.

This splitting is also the honest answer to the famous "why can't the model count the r's in strawberry?" question. The model never sees the letters `s-t-r-a-w-b-e-r-r-y`. It sees one or three integers, and has to have *learned* how they are spelled.

## How a tokenizer learns its vocabulary

> **Short answer:** All three tokenizers in this post use **byte pair encoding (BPE)**: start with single bytes, then repeatedly merge the most frequent adjacent pair in a huge training corpus into a new token. Text that was common in that corpus ends up as few, long tokens. Rare text stays as many short ones.

Here is BPE on a toy corpus of four words, small enough to follow every step:

```javascript-run
// Byte pair encoding (BPE) in miniature: start from single characters and
// repeatedly merge the most frequent adjacent pair into a new token.
// Real tokenizers do this on bytes, over billions of words, ~100k-200k times.
const corpus = { low: 5, lower: 2, newest: 6, widest: 3 };   // word -> how often it appears

// Each word starts as a list of characters, plus an end-of-word marker.
let words = Object.entries(corpus).map(([w, n]) => ({ parts: [...w, "_"], n }));
const merges = [];

for (let step = 1; step <= 8; step++) {
  const pairs = new Map();
  for (const { parts, n } of words) {
    for (let i = 0; i < parts.length - 1; i++) {
      const key = parts[i] + "|" + parts[i + 1];
      pairs.set(key, (pairs.get(key) || 0) + n);
    }
  }
  // Most frequent pair; ties broken alphabetically so the output is stable.
  const [best, count] = [...pairs].sort((a, b) => b[1] - a[1] || a[0].localeCompare(b[0]))[0];
  const [a, b] = best.split("|");
  merges.push([a, b]);
  words = words.map(({ parts, n }) => {
    const out = [];
    for (let i = 0; i < parts.length; i++) {
      if (parts[i] === a && parts[i + 1] === b) { out.push(a + b); i++; } else out.push(parts[i]);
    }
    return { parts: out, n };
  });
  console.log(`merge ${step}: "${a}" + "${b}" -> "${a + b}" (seen ${count} times)`);
}

// Tokenize new words by replaying the merges in order.
function tokenize(word) {
  let parts = [...word, "_"];
  for (const [a, b] of merges) {
    const out = [];
    for (let i = 0; i < parts.length; i++) {
      if (parts[i] === a && parts[i + 1] === b) { out.push(a + b); i++; } else out.push(parts[i]);
    }
    parts = out;
  }
  return parts;
}
for (const w of ["lowest", "newer", "slow", "zebra"]) {
  console.log(w.padEnd(7), "->", tokenize(w).join(" "), `(${tokenize(w).length} tokens)`);
}
```

Output:

```text
merge 1: "e" + "s" -> "es" (seen 9 times)
merge 2: "es" + "t" -> "est" (seen 9 times)
merge 3: "est" + "_" -> "est_" (seen 9 times)
merge 4: "l" + "o" -> "lo" (seen 7 times)
merge 5: "lo" + "w" -> "low" (seen 7 times)
merge 6: "e" + "w" -> "ew" (seen 6 times)
merge 7: "ew" + "est_" -> "ewest_" (seen 6 times)
merge 8: "n" + "ewest_" -> "newest_" (seen 6 times)
lowest  -> low est_ (2 tokens)
newer   -> n ew e r _ (5 tokens)
slow    -> s low _ (3 tokens)
zebra   -> z e b r a _ (6 tokens)
```

After eight merges, `lowest` is two tokens (`low` + `est_`) because both parts were common in the training words. `newer` is five, because `er` never got merged. `zebra` is one token per letter: the tokenizer never saw anything like it.

That is the whole story of the next section. Real tokenizers run the same process over a huge amount of web text and stop after 100k to 200k merges. Whatever was common in their training data, mostly English and code, gets cheap tokens. Whatever was rare does not.

![Byte pair encoding: the characters l, o, w are merged into lo and then low after the pair is seen many times, while a rare word like zebra stays split into single letters.](/blog-images/llm-tokenizers-token-counts-measured/bpe.svg)

## The same sentence in seven languages

> **Short answer:** Non-English text can take many more tokens for the same meaning. With GPT-4's tokenizer, our Hindi sentence took 5.45 times as many tokens as the English one, and Tamil 10 times as many. GPT-4o's tokenizer cut that to 1.64x and 2.30x.

We took Article 1 of the Universal Declaration of Human Rights ("All human beings are born free and equal in dignity and rights…") and a translation of it in six other languages, and counted tokens with each tokenizer. The ratio is tokens divided by the English token count for the same tokenizer:

| Language | Characters | UTF-8 bytes | cl100k | o200k | Llama 3 |
|---|---|---|---|---|---|
| English | 170 | 170 | 33 (1.00x) | 33 (1.00x) | 33 (1.00x) |
| Spanish | 171 | 173 | 44 (1.33x) | 38 (1.15x) | 44 (1.33x) |
| French | 186 | 191 | 50 (1.52x) | 41 (1.24x) | 50 (1.52x) |
| Hindi | 187 | 497 | 180 (5.45x) | 54 (1.64x) | 93 (2.82x) |
| Tamil | 237 | 661 | 330 (10.00x) | 76 (2.30x) | 330 (10.00x) |
| Chinese | 43 | 129 | 50 (1.52x) | 35 (1.06x) | 36 (1.09x) |
| Japanese | 85 | 255 | 93 (2.82x) | 72 (2.18x) | 58 (1.76x) |

![Bar chart of tokens per language relative to English for cl100k and o200k: Hindi falls from 5.45 times to 1.64 times and Tamil from 10 times to 2.3 times with the newer tokenizer.](/blog-images/llm-tokenizers-token-counts-measured/languages.svg)

What stands out:

- **Even European languages cost more.** Spanish and French take 15% to 52% more tokens than English, depending on the tokenizer, for the same meaning.
- **Indian scripts were hit hardest by the older vocabulary.** In `cl100k_base`, most Devanagari and Tamil characters are not in the vocabulary as whole characters, so they fall back to bytes. Each of those characters is 3 bytes in UTF-8 (the Hindi sentence is 187 characters but 497 bytes), so instead of one token per word you get roughly one token per character for Hindi, and 1.4 per character for Tamil.
- **`o200k_base` fixed a lot of it.** Hindi went from 180 tokens to 54, Tamil from 330 to 76. That is a 3.3x and 4.3x cut. A community post on Microsoft's Tech Community that [measured longer translated documents](https://techcommunity.microsoft.com/t5/ai-azure-ai-services-blog/exploring-the-new-frontier-of-ai-openai-s-gpt-4-o-for-indic/ba-p/4142383) found a similar drop: an average of 2,090 tokens down to 655 for Hindi, and 3,949 down to 948 for Tamil.
- **Llama 3 helped Hindi but not Tamil.** It took the Hindi sentence in 93 tokens (vs 180 for `cl100k_base`), but Tamil in exactly the same 330. Meta's [Llama 3 model card](https://raw.githubusercontent.com/meta-llama/llama3/main/MODEL_CARD.md) says it "is intended for commercial and research use in English", and the [launch post](https://ai.meta.com/blog/meta-llama-3/) says only "over 5% of the Llama 3 pretraining dataset consists of high-quality non-English data". The tokenizer reflects that.
- **Chinese is dense in characters, not in tokens.** 43 characters, but 35 to 50 tokens: roughly one token per character.

One sentence is a small sample, and token ratios move a little with the exact wording of a translation. Treat these as rough multipliers, and measure your own text before you budget on them.

### What that means for cost and context

OpenAI's own [help article on tokens](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them) says it plainly: "The higher token-to-char ratio can make it more expensive to implement the API for languages other than English." Here is what our ratios do to a 2,000-token English support chat, and to how many of those chats fit in a 128k-token context window:

```javascript-run
// The same content in another language, using the token ratios we measured
// for one sentence (tokens relative to English). Real ratios vary by text.
const ratios = {
  //          cl100k  o200k  llama3
  English:  [1.00,   1.00,  1.00],
  Spanish:  [1.33,   1.15,  1.33],
  Hindi:    [5.45,   1.64,  2.82],
  Tamil:    [10.00,  2.30,  10.00],
  Japanese: [2.82,   2.18,  1.76],
};
const englishTokens = 2000;        // a support chat transcript in English
const contextWindow = 128000;      // tokens the model can read at once

console.log("Tokens for a 2,000-token English chat, and how many such chats fit in 128k:");
console.log("".padEnd(10), "cl100k".padStart(16), "o200k".padStart(16), "llama3".padStart(16));
for (const [lang, r] of Object.entries(ratios)) {
  const cells = r.map((x) => {
    const tokens = Math.round(englishTokens * x);
    return `${tokens} (${Math.floor(contextWindow / tokens)})`.padStart(16);
  });
  console.log(lang.padEnd(10), ...cells);
}
```

Output:

```text
Tokens for a 2,000-token English chat, and how many such chats fit in 128k:
                     cl100k            o200k           llama3
English           2000 (64)        2000 (64)        2000 (64)
Spanish           2660 (48)        2300 (55)        2660 (48)
Hindi            10900 (11)        3280 (39)        5640 (22)
Tamil             20000 (6)        4600 (27)        20000 (6)
Japanese          5640 (22)        4360 (29)        3520 (36)
```

With an older tokenizer, the same Tamil conversation costs 10 times as much and you can fit 6 of them in context instead of 64. If you serve users in Indian languages, the tokenizer is part of your model choice, not a detail.

## The same data in five formats

> **Short answer:** Formatting is not free. The same four records took 171 tokens as pretty-printed JSON and 57 as CSV. Indentation, repeated keys and quotes all cost tokens.

We wrote the same four user records (id, name, email, plan, active) five ways:

| Format | Characters | cl100k | o200k | Llama 3 | vs pretty JSON |
|---|---|---|---|---|---|
| JSON, pretty (2 spaces) | 470 | 171 | 169 | 171 | 100% |
| JSON, minified | 325 | 99 | 97 | 99 | 58% |
| CSV | 173 | 57 | 55 | 57 | 33% |
| YAML | 311 | 120 | 117 | 120 | 70% |
| Markdown table | 265 | 87 | 84 | 87 | 51% |

Pretty JSON pays for whitespace and newlines on every line *and* repeats every key name on every record. Minifying it saved 42%. CSV and Markdown tables write the column names once, which is why they took a third to a half of the tokens.

This matters most in **RAG** (retrieval-augmented generation, where you paste retrieved data into the prompt) and in tool results you feed back to a model. If you are sending 50 rows from a database into every request, the format is a cost knob you control.

The trade-off: models are usually good at reading JSON, and nested data does not fit neatly in a CSV. Minified JSON is a safe middle ground, and a table works well for flat rows.

![Bars showing tokens for the same four records: pretty JSON 171, YAML 120, minified JSON 99, Markdown table 87 and CSV 57, counted with cl100k.](/blog-images/llm-tokenizers-token-counts-measured/formats.svg)

## The same function, four layouts

> **Short answer:** Indentation is cheaper than it looks, because runs of spaces are single tokens. Going from 2-space to 4-space indent added 22 characters and zero tokens. Minifying code saved about 40%, but you rarely want to show a model minified code.

| Layout | Characters | cl100k | o200k | Llama 3 |
|---|---|---|---|---|
| JS, 2-space indent | 153 | 46 | 46 | 46 |
| JS, 4-space indent | 175 | 46 | 46 | 46 |
| JS, tabs | 142 | 44 | 44 | 44 |
| JS, minified | 81 | 28 | 28 | 28 |

All three tokenizers have tokens for runs of spaces, so doubling the indentation changed nothing. Tabs saved two tokens. Minifying saved about 40%, but it also renames variables to single letters, which throws away exactly the information a model uses to understand code. Strip comments and dead code if you need to save tokens; do not minify.

## Is "4 characters per token" right?

> **Short answer:** For English prose, yes. Across the 21 posts on this blog, prose averaged 4.14 characters and 0.69 words per token. Code averaged 3.4 characters per token, so the same number of characters costs about 20% more tokens as code.

OpenAI's help article gives the rule of thumb: "1 token ~= 4 chars in English", "1 token ~= ¾ words" and "100 tokens ~= 75 words". We checked it against every post on this blog, splitting prose from code blocks:

```text
posts: 21
prose  o200k   chars 321558 words 53385 tokens 77634 | 4.14 chars/token, 0.69 words/token
prose  cl100k  chars 321558 words 53385 tokens 77582 | 4.14 chars/token, 0.69 words/token
code   o200k   chars 112626 words 15966 tokens 33092 | 3.40 chars/token, 0.48 words/token
code   cl100k  chars 112626 words 15966 tokens 32959 | 3.42 chars/token, 0.48 words/token
```

The prose matched the rule almost exactly. Code came out at 3.4 characters per token, because symbols, brackets and short identifiers split into small tokens.

So: use 4 characters per token for a quick English estimate, about 3.4 for code, and **measure** anything else (other languages, JSON, logs). The libraries are small and fast; there is no reason to guess.

## Counting tokens in your own code

For OpenAI models, `tiktoken` (Python) is OpenAI's own tokenizer library, and `js-tiktoken` is a JavaScript port with the same encodings. This is how we counted everything in this post (Node 22, js-tiktoken 1.0.21):

```javascript
import { getEncoding, getEncodingNameForModel } from "js-tiktoken";

const enc = getEncoding(getEncodingNameForModel("gpt-4o")); // "o200k_base"
const tokens = enc.encode("सभी मनुष्यों को गौरव और अधिकारों के मामले में");
console.log(tokens.length);
console.log(tokens.map((id) => enc.decode([id])));
```

Output:

```text
14
[
  'स',     'भी',
  ' मन',   'ुष',
  '्यों',    ' को',
  ' गौर',  'व',
  ' और',   ' अधिकार',
  'ों',     ' के',
  ' मामले', ' में'
]
```

Common Hindi words like `और` ("and"), `के` and `में` are single tokens in `o200k_base`, with their leading space, just like common English words.

Two cautions:

- **Each model family has its own tokenizer.** A count from `tiktoken` is exact for OpenAI models and only an estimate for anyone else's. Providers that use a different tokenizer usually offer a token-counting endpoint or return the real count in each API response's usage field; use that for billing and limits.
- **Chat messages add a few tokens of their own.** The API wraps each message with role markers and separators, so the billed input is a little more than the sum of your message texts. Use the usage numbers the API returns as the source of truth.

## Common mistakes

- **Budgeting non-English traffic with the English rule.** Our Tamil sentence was 10 times the English token count in an older tokenizer.
- **Assuming one tokenizer for all models.** Counts differ between model families; even OpenAI's two current encodings differ a lot outside English.
- **Sending pretty-printed JSON to the model.** It was 3 times the tokens of the same data as CSV in our test.
- **Truncating text by characters.** A 4,000-character limit is about 1,000 tokens in English but could be several thousand in Hindi. Truncate by tokens, using the right tokenizer.
- **Splitting a document for RAG by characters.** Same problem: chunk sizes should be measured in tokens.
- **Expecting the model to count letters or digits reliably.** It sees tokens, not characters. Give it code to run, or do the counting yourself.

## Cheat sheet

| Question | Answer |
|---|---|
| What is a token? | A chunk from the model's fixed vocabulary (about 100k to 200k pieces). |
| How is the vocabulary built? | Byte pair encoding: repeatedly merge the most frequent adjacent pair. |
| English rule of thumb | About 4 characters or ¾ of a word per token (we measured 4.14 chars). |
| Code | About 3.4 characters per token. |
| Non-English | Measure it. Hindi was 5.45x English in cl100k, 1.64x in o200k. |
| Cheapest format for rows | CSV or a Markdown table. Pretty JSON was 3x CSV. |
| Indentation | Nearly free: 4-space cost the same tokens as 2-space. |
| Leading spaces and capitals | Change the tokens. `" strawberry"` is 1 token, `"STRAWBERRY"` is 4. |
| Numbers | Split into chunks of up to 3 digits. |
| Exact counts | Use the model's own tokenizer, or the usage numbers from the API. |
