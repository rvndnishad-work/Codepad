---
slug: rag-chunking-size-overlap-measured
title: "RAG Chunking, Measured: Chunk Size, Overlap and Headings at a Fixed Token Budget"
excerpt: "Bigger chunks always look better when you compare top-5 results, and that comparison is misleading. We split 29 documents 18 ways, ran 40 questions through a BM25 retriever, and compared strategies at the same context budget. Section-aware chunks of about 256 tokens found the answer 93% of the time in 1,000 tokens; 1,024-token chunks managed 10%."
tags: ["ai-engineering", "rag", "retrieval", "chunking", "evaluation"]
cover: /blog-images/rag-chunking-size-overlap-measured/cover.png
---

Before a RAG app can search your documents, it has to cut them into pieces. Those pieces, **chunks**, are what the retriever ranks and what the language model finally reads. Chunk size and the way you split are usually picked once, from a tutorial default like "512 tokens with 50 overlap", and never revisited.

That choice matters more than it looks, and the usual way of comparing options gets it wrong. So we measured it on a real corpus.

**The setup:**

- **Corpus:** the 29 posts on this blog at the time of writing, 148,815 tokens in total (counted with the `o200k_base` tokenizer from `js-tiktoken`). Real technical writing with headings, tables and code.
- **Questions:** 40 hand-written questions, each with a short **answer phrase** that appears in exactly one post (for example "How many dead rows did vacuum leave while one worker transaction was open?", answer phrase "**100,000** were left"). A retrieved chunk counts as a hit only if it contains the whole phrase.
- **Retriever:** BM25, the classic keyword-ranking formula (k1 = 1.2, b = 0.75), written in about 20 lines of JavaScript. No embedding model was involved; more on that in the limits section.
- **18 chunking strategies:** fixed token windows of 64 to 1,024 tokens, the same with 25% overlap, paragraph packing, section-aware packing, and section-aware with the post title and heading added to every chunk.

How to read the numbers: with 40 questions, each question is 2.5 percentage points. A difference of one or two questions is noise; we only draw conclusions from bigger gaps.

## 1. Comparing at "top 5" rewards big chunks for the wrong reason

> **Short answer:** Hit rate at a fixed number of chunks (top 1, 3 or 5) goes up with chunk size, all the way to whole documents. That is because a bigger chunk simply contains more text, not because the retrieval is better. The model then has to read all of it.

Hit rate at *k* chunks, fixed-size windows with no overlap:

| Chunk size | Chunks | Hit @1 | Hit @3 | Hit @5 | Tokens the model reads at @5 |
|---|---|---|---|---|---|
| 64 | 2,339 | 25% | 48% | 63% | about 320 |
| 128 | 1,177 | 40% | 68% | 83% | about 630 |
| 256 | 597 | 50% | 78% | 88% | about 1,250 |
| 512 | 304 | 60% | 95% | 100% | about 2,450 |
| 1,024 | 159 | 68% | 100% | 100% | about 4,700 |
| whole post | 29 | 93% | 100% | 100% | about 25,700 |

Read only the hit columns and the conclusion is "use whole documents". But top 5 whole posts is about 25,700 tokens of context for one question. That is slow and expensive, and it gives the model a lot of unrelated text to read past to find the one sentence that matters. Comparing hit@5 across chunk sizes compares different amounts of reading.

## 2. Compare at the same token budget instead

> **Short answer:** Decide how many tokens of retrieved context you can afford per question, fill that budget with the top-ranked chunks, and then measure. At 1,000 tokens, section-aware 256-token chunks found the answer 93% of the time; 1,024-token chunks found it 10% of the time, and whole documents never.

We filled a budget of 1,000, 2,000 or 4,000 tokens with top-ranked chunks, in order, stopping when the next chunk would not fit:

| Strategy | Budget 1,000 | Budget 2,000 | Budget 4,000 |
|---|---|---|---|
| fixed 64 | 80% | 80% | 88% |
| fixed 128 | 88% | 90% | 93% |
| fixed 256 | 78% | 95% | 98% |
| fixed 512 | 63% | 95% | 100% |
| fixed 1,024 | **10%** | 73% | 100% |
| paragraphs, up to 256 | 83% | 98% | 100% |
| **sections, up to 256** | **93%** | **98%** | 100% |
| sections, up to 512 | 85% | 95% | 100% |
| whole post | **0%** | **0%** | 15% |

At a tight budget the picture flips. Large chunks waste the budget: a single 1,024-token chunk barely fits in 1,000 tokens, so most questions got one chunk or none. Tiny chunks fit many pieces, but each piece is too small to contain the answer together with enough words for BM25 to rank it well. The middle wins: about 200 to 250 tokens per chunk, split at natural boundaries.

With more budget the differences shrink, and at 4,000 tokens almost everything above 256 tokens hit every question. So the right chunk size depends on how much context you plan to give the model, which is a reason to pick the budget first.

![Line chart of hit rate against token budget: section-aware 256-token chunks are highest at 1,000 tokens, fixed 1,024-token chunks start near zero and catch up by 4,000 tokens, and whole documents stay near zero.](/blog-images/rag-chunking-size-overlap-measured/budget.svg)

## 3. Overlap stops answers being cut in half

> **Short answer:** A fixed window cuts wherever the token count says, including in the middle of the answer. Without overlap, 4 of our 40 answer phrases were split across two chunks at 64 tokens, 3 at 128 and 1 at 256, so those questions could never be answered. A 25% overlap brought that to zero.

| Fixed size | Answers cut, no overlap | Answers cut, 25% overlap | Budget 2,000, no overlap | Budget 2,000, 25% overlap |
|---|---|---|---|---|
| 128 | 3 | 0 | 90% | 95% |
| 256 | 1 | 0 | 95% | 95% |
| 512 | 0 | 0 | 95% | 93% |

Overlap means each chunk repeats the end of the previous one. It costs more chunks to store and embed (25% overlap turned 1,177 chunks into 1,557 at 128 tokens), and neighbouring results can contain the same text twice, which wastes budget. Here is the cutting problem in miniature, with words instead of tokens:

```javascript-run
// Fixed-size chunking with and without overlap, using words instead of tokens.
const text =
  "PostgreSQL defaults to Read Committed. Each statement sees data committed " +
  "before that statement started. Repeatable Read gives the whole transaction " +
  "one snapshot, and Serializable also aborts one transaction when needed.";
const answer = "defaults to Read Committed";

function chunk(words, size, overlap) {
  const chunks = [];
  const step = size - overlap;
  for (let i = 0; i < words.length; i += step) {
    chunks.push(words.slice(i, i + size).join(" "));
    if (i + size >= words.length) break;
  }
  return chunks;
}

// Start the text one word in, as happens when the previous text ends mid-chunk.
const words = ("Section: " + text).split(" ");

for (const [size, overlap] of [[4, 0], [4, 2], [5, 0], [5, 2], [5, 3]]) {
  const chunks = chunk(words, size, overlap);
  const found = chunks.findIndex((c) => c.includes(answer));
  console.log(
    `size ${size}, overlap ${overlap}: ${chunks.length} chunks, ` +
      (found === -1 ? "answer cut across chunks" : `answer whole in chunk ${found}: "${chunks[found]}"`)
  );
}
```

Output:

```text
size 4, overlap 0: 8 chunks, answer cut across chunks
size 4, overlap 2: 15 chunks, answer whole in chunk 1: "defaults to Read Committed."
size 5, overlap 0: 7 chunks, answer cut across chunks
size 5, overlap 2: 10 chunks, answer cut across chunks
size 5, overlap 3: 14 chunks, answer whole in chunk 1: "defaults to Read Committed. Each"
```

Overlap of 2 saved the 4-word answer at size 4 but not at size 5: whether a phrase survives depends on where the windows happen to fall. It is only guaranteed when the overlap is at least the phrase length minus one. That is why splitting at sentence, paragraph or section boundaries is usually better than adding overlap: it avoids cutting in the first place. Our paragraph and section chunkers cut at most one answer, and only at the smallest size, where a single paragraph was longer than the limit and had to be split.

![A row of fixed windows over a sentence, where the answer phrase falls across the boundary between two windows; with overlap, a third window starts earlier and contains the whole phrase.](/blog-images/rag-chunking-size-overlap-measured/overlap.svg)

## 4. Split along the document's own structure

> **Short answer:** Packing whole paragraphs inside each `##` section, up to the size limit, beat fixed windows of the same size at a tight budget: 93% vs 78% at 256 tokens and 1,000 tokens of context.

The section-aware chunker splits at headings first, then packs whole paragraphs into chunks up to the limit, and only splits a paragraph if it is longer than the limit on its own. Each chunk is therefore about one topic, starts at a sensible place, and does not mix the end of one section with the start of the next.

| Up to 256 tokens | Average chunk | Hit @3 | Budget 1,000 | Budget 2,000 |
|---|---|---|---|---|
| fixed windows | 249 tokens | 78% | 78% | 95% |
| paragraphs | 202 tokens | 78% | 83% | 98% |
| sections + paragraphs | 179 tokens | 83% | 93% | 98% |

Part of the gain is that structure-aware chunks are smaller on average (179 tokens instead of 249), so more of them fit in a budget. That is not a trick; it is the point. A chunk that ends where the topic ends does not carry 70 tokens of the next topic with it.

For Markdown and HTML this is easy, because headings are explicit. For PDFs and plain text you need a splitter that understands paragraphs and sentences at least.

## 5. Adding the title and heading to each chunk: small and mixed

> **Short answer:** Prefixing every chunk with "post title > section heading" helped at 256 tokens (hit @3 from 83% to 90%) and did nothing clear at 128 or 512. In our data the effect was within a few questions either way.

| Sections, up to | Hit @3 without header | with header | Budget 2,000 without | with |
|---|---|---|---|---|
| 128 | 63% | 65% | 93% | 93% |
| 256 | 83% | 90% | 98% | 98% |
| 512 | 95% | 95% | 95% | 98% |

The idea is sound: a chunk that says "there were 100,000 left" means little on its own, and the header adds what it is about ("Postgres job queue > Holding a transaction during the work"). With a keyword retriever, the header also adds words the question may use. The cost is tokens: the header added 25 to 30 tokens to every chunk, which counts against your budget.

We would keep it, because it also helps the language model and a human reading the sources understand where each chunk came from. But in our test it was not the big lever. Size and boundaries were.

## Limits of this test

Be careful generalising from one small experiment:

- **BM25, not embeddings.** We used keyword retrieval because it is reproducible without a model. Embedding retrievers handle paraphrased questions better. We expect the budget effect to hold, since it comes from how many tokens each chunk costs, but we did not test it, and the exact numbers will differ. Hybrid search (keyword plus embeddings) is a common choice in production.
- **Our own questions.** We wrote the questions knowing the answers, which can leak wording from the text into the question. Real user questions are messier. The [RAG retrieval metrics post](/blog/measuring-rag-retrieval-recall-mrr-ndcg) covers building an eval set from real questions.
- **One answer per question.** Questions that need facts from two places (comparisons, "list all...") reward larger budgets and more chunks; we did not test them.
- **40 questions, one corpus.** Differences of 5 points or less are one or two questions.

The method is the part to copy: label 40 to 100 real questions with the text that answers them, fix a token budget, and compare chunkers at that budget. It runs in seconds with BM25, so you can try many options before paying to embed anything.

## Cheat sheet

| Question | What we found |
|---|---|
| How should I compare chunkers? | At the same token budget, not the same top *k* |
| Best size in our test? | About 200 to 250 tokens, split at sections and paragraphs: 93% at a 1,000-token budget |
| Are bigger chunks better? | Only if you can afford to read them: 1,024-token chunks scored 10% at 1,000 tokens, 100% at 4,000 |
| Is overlap needed? | It fixes answers cut at boundaries (3 of 40 at 128 tokens), but splitting at natural boundaries avoids the cuts |
| Title and heading in each chunk? | Small, mixed gain; worth it for readability, not the main lever |
| Whole documents? | Retrieved well, but never fit a 1,000 or 2,000-token budget |

For what that context costs and how to make repeated prefixes cheaper, see [prompt caching](/blog/prompt-caching-llm-apps); for counting the tokens themselves, [LLM tokenizers, measured](/blog/llm-tokenizers-token-counts-measured).
