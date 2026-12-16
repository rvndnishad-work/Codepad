---
slug: streaming-llm-responses-sse-parsing-tested
title: "Streaming LLM Responses Without Bugs: SSE Parsing, Aborts and Buffering, Tested"
excerpt: "Most hand-written streaming clients for LLM APIs break on real networks. We fed 100 randomly chunked streams to four parsers and to Chromium's EventSource, then measured what happens when a user hits Stop and when gzip sits in the path. Here is what failed, and the small fixes for each."
tags: ["ai-engineering", "llm", "streaming", "sse", "javascript"]
cover: /blog-images/streaming-llm-responses-sse-parsing-tested/cover.png
---

Streaming is why chat apps feel fast. A model that takes five seconds to write an answer can show its first words almost at once, as long as each piece is sent to the browser the moment it exists. Most LLM APIs do this with **server-sent events**, and most apps then pass the stream through their own backend to the user.

That path has more ways to go wrong than it looks. The code that works on your laptop often fails on a phone, behind a proxy, or with text that is not English. And when the user presses Stop, the model on the other end may keep generating tokens you pay for.

So we built a small lab and tested each part:

- A Node server that sends the same short answer as server-sent events, cut into random network chunks of 1 to 16 or 1 to 64 bytes, with LF or CRLF line endings. The answer mixes English, Hindi and an emoji with a skin-tone modifier, so some characters take 3 or 8 bytes.
- **Four parsers** written the way people commonly write them, run with `fetch` in **Chromium 158** (driven by Playwright), plus the browser's own `EventSource` as the reference. Each one read **100 different chunkings** per setting.
- A simulated model that produces one token every 20 ms, to measure what happens on abort and behind gzip.

Every number below is from those runs.

## What a server-sent event stream looks like

> **Short answer:** Plain text over a normal HTTP response with `Content-Type: text/event-stream`. Each event is one or more `field: value` lines, and a blank line ends the event.

```text
: this line is a comment, often used as a keep-alive

id: 7
data: {"delta":"Hello"}

event: note
data: line one
data: line two

data: [DONE]

```

The rules that matter for a parser come from the [HTML standard](https://html.spec.whatwg.org/multipage/server-sent-events.html):

- A line can end with `\n`, `\r\n` or `\r`. All three are valid.
- A **blank line** dispatches the event. Nothing is complete until it arrives.
- Several `data:` lines in one event are joined with `\n`.
- One space after the colon is removed; a line starting with `:` is a comment.
- `event:` gives the event a name; without one it is a `message`.

How a stream ends is up to the API. Some send a sentinel like `data: [DONE]`. Anthropic's Messages API instead uses named events such as `content_block_delta` and a final `message_stop` ([streaming docs](https://platform.claude.com/docs/en/build-with-claude/streaming)). Either way, your parser has to see the whole event to know.

Why not just use the browser's `EventSource`? It handles all of the above, but it only makes GET requests and cannot send custom headers such as `Authorization`, while LLM endpoints are usually POST requests with a JSON body. So almost every LLM client reads the stream with `fetch` and parses it by hand. That hand-written parser is where the bugs are.

## 1. Network chunks do not line up with events

> **Short answer:** TCP delivers bytes, not events. One chunk can hold half a line, or three events and a bit. A parser that treats each chunk as complete lines failed on every one of our chunked runs.

Here is the first version nearly everyone writes:

```javascript
const reader = res.body.getReader();
const decoder = new TextDecoder();
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  for (const line of decoder.decode(value).split("\n")) {
    if (line.startsWith("data: ")) handle(JSON.parse(line.slice(6)));
  }
}
```

It works in a demo, because on localhost each `write()` on the server often arrives as its own chunk. On a real network, chunks are cut wherever the TCP segments, TLS records, proxies and the browser happen to cut them.

Results over 100 random chunkings (answer text correct, and `[DONE]` seen):

| Parser | LF, chunks up to 16 B | LF, up to 64 B | CRLF, up to 16 B | CRLF, up to 64 B |
|---|---|---|---|---|
| `naive`: decode and split each chunk | 0 / 100 | 0 / 100 | 0 / 100 | 0 / 100 |
| `streamDecode`: same, with `{ stream: true }` | 0 / 100 | 0 / 100 | 0 / 100 | 0 / 100 |
| `lineBuffer`: keep partial lines, split on `\n` | 100 / 100 | 100 / 100 | 0 / 100 | 0 / 100 |
| `spec`: the parser below | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |
| `EventSource` (reference) | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |

The naive parser hit a `JSON.parse` error in 100 of 100 runs with small chunks and 99 of 100 with larger ones: a line like `data: {"del` was cut in two, the first half failed to parse and the second half did not start with `data: ` at all. A typical result for the 64-byte case was the answer `" — is "`, with everything else silently dropped.

The fix is a **line buffer**: keep the text after the last newline and prepend it to the next chunk. `lineBuffer` did exactly that and got every LF run right.

![A stream of three events drawn as a ribbon of bytes, with network chunk boundaries falling in the middle of a line and in the middle of a multi-byte character, not on event boundaries.](/blog-images/streaming-llm-responses-sse-parsing-tested/chunks.svg)

## 2. Multi-byte characters get cut in half

> **Short answer:** `TextDecoder.decode(chunk)` treats each chunk as complete. When a chunk ends partway through a character, you get `�` (U+FFFD) instead. Pass `{ stream: true }` and keep one decoder for the whole response.

UTF-8 uses 1 byte for ASCII, 3 bytes for each Devanagari letter in "नमस्ते", 3 for an em dash and 4 for each half of "👋🏽". Network chunks do not care.

To isolate this bug, we ran a line-buffered parser in Node over 1,000 random chunkings of a 256-byte stream, once decoding each chunk separately and once with a single decoder in streaming mode:

| Largest chunk | Runs with corrupted text, separate decode | Same, `{ stream: true }` | `�` characters produced |
|---|---|---|---|
| 16 bytes | 946 / 1,000 | 0 / 1,000 | 6,054 vs 0 |
| 64 bytes | 498 / 1,000 | 0 / 1,000 | 1,655 vs 0 |
| 256 bytes | 105 / 1,000 | 0 / 1,000 | 294 vs 0 |

Even with chunks of up to 256 bytes, as large as the whole stream, about one run in ten broke. This is also a bug that hides in testing: an English-only test prompt will never hit it, and the first user who writes in Hindi, Japanese or with emoji will.

With `{ stream: true }`, the decoder holds back the incomplete bytes at the end of a chunk and finishes the character when the next chunk arrives. One decoder per response, created once outside the loop.

## 3. CRLF line endings, and the `[DONE]` that never arrives

> **Short answer:** Servers may end lines with `\r\n`. Splitting on `\n` leaves a `\r` on every line, so `"[DONE]\r" !== "[DONE]"` and the client never sees the end of the stream.

The `lineBuffer` parser got the right *text* on CRLF streams, because `JSON.parse` treats the trailing `\r` as whitespace. But it failed all 100 runs anyway: it never recognised `[DONE]`, so the "finished" logic (closing the spinner, saving the message, enabling the input) never ran. A named-event API has the same problem in another form, since `event: message_stop\r` does not equal `message_stop`.

A correct parser splits on `\r\n`, `\r` or `\n`. There is one more catch: a chunk can end right between the `\r` and the `\n`. If you split on the `\r`, the `\n` at the start of the next chunk then looks like an extra blank line, and fires an empty event. The parser below holds back a trailing `\r` until it sees the next character.

Here is a stream cut in exactly the bad places: inside a line, inside two multi-byte characters, and between a `\r` and its `\n`. Three parsers read the same chunks:

```javascript-run
// An SSE stream from a model, as bytes, cut into network chunks at awkward places.
const body =
  'data: {"delta":"Hello! "}\r\n\r\n' +
  'data: {"delta":"नमस्ते 👋🏽"}\r\n\r\n' +
  ": keep-alive comment\r\n\r\n" +
  "event: note\r\ndata: line one\r\ndata: line two\r\n\r\n" +
  "data: [DONE]\r\n\r\n";
const bytes = new TextEncoder().encode(body);
const cuts = [10, 50, 66, 146]; // inside a line, inside two characters, between \r and \n
const chunks = [];
let start = 0;
for (const end of [...cuts, bytes.length]) {
  chunks.push(bytes.slice(start, end));
  start = end;
}

// 1. The common first attempt: decode and split each chunk on its own.
function naive(chunks) {
  const out = [];
  for (const chunk of chunks) {
    const text = new TextDecoder().decode(chunk);
    for (const line of text.split("\n")) {
      if (line.startsWith("data: ")) out.push(line.slice(6));
    }
  }
  return out;
}

// 2. Better: keep a buffer of unfinished lines, but still decode each chunk on its own
//    and split only on "\n".
function buffered(chunks) {
  const out = [];
  let buffer = "";
  for (const chunk of chunks) {
    buffer += new TextDecoder().decode(chunk);
    const lines = buffer.split("\n");
    buffer = lines.pop();
    for (const line of lines) {
      if (line.startsWith("data: ")) out.push(line.slice(6));
    }
  }
  return out;
}

// 3. A parser that follows the SSE rules.
function createParser(onEvent) {
  let buffer = "";
  let data = [];
  let eventName = "";
  function handleLine(line) {
    if (line === "") {
      if (data.length > 0) onEvent({ event: eventName || "message", data: data.join("\n") });
      data = [];
      eventName = "";
      return;
    }
    if (line.startsWith(":")) return; // comment
    const colon = line.indexOf(":");
    const field = colon === -1 ? line : line.slice(0, colon);
    let value = colon === -1 ? "" : line.slice(colon + 1);
    if (value.startsWith(" ")) value = value.slice(1);
    if (field === "data") data.push(value);
    if (field === "event") eventName = value;
  }
  return function feed(text) {
    buffer += text;
    const re = /\r\n|\r|\n/g;
    let last = 0;
    let m;
    while ((m = re.exec(buffer))) {
      // a "\r" at the very end might be the first half of "\r\n"
      if (m[0] === "\r" && m.index === buffer.length - 1) break;
      handleLine(buffer.slice(last, m.index));
      last = re.lastIndex;
    }
    buffer = buffer.slice(last);
  };
}

function correct(chunks) {
  const out = [];
  const decoder = new TextDecoder();
  const feed = createParser((e) => out.push(e.event === "message" ? e.data : e.event + ": " + JSON.stringify(e.data)));
  for (const chunk of chunks) feed(decoder.decode(chunk, { stream: true }));
  return out;
}

for (const [name, parse] of [["naive", naive], ["buffered", buffered], ["correct", correct]]) {
  console.log(name + ":");
  for (const item of parse(chunks)) {
    let shown = JSON.stringify(item);
    try {
      shown += item === "[DONE]" ? "  <- end of stream" : "  -> " + JSON.stringify(JSON.parse(item).delta);
    } catch {
      shown += "  (not JSON)";
    }
    console.log("  " + shown);
  }
}
```

Output:

```text
naive:
  "{\"de"  (not JSON)
  "{\"delta\":\"न�"  (not JSON)
  "line one\r"  (not JSON)
  "line two\r"  (not JSON)
  "[DONE]\r"  (not JSON)
buffered:
  "{\"delta\":\"Hello! \"}\r"  -> "Hello! "
  "{\"delta\":\"न��स्ते ���🏽\"}\r"  -> "न��स्ते ���🏽"
  "line one\r"  (not JSON)
  "line two\r"  (not JSON)
  "[DONE]\r"  (not JSON)
correct:
  "{\"delta\":\"Hello! \"}"  -> "Hello! "
  "{\"delta\":\"नमस्ते 👋🏽\"}"  -> "नमस्ते 👋🏽"
  "note: \"line one\\nline two\""  (not JSON)
  "[DONE]"  <- end of stream
```

The naive parser lost every event. The buffered one kept the events but mangled the Hindi word and the emoji into `�` characters, missed the `[DONE]` because of the `\r`, and split the multi-line event into two unrelated lines. The spec parser got all four events right. In the 100-run tests, this parser and `EventSource` agreed on every run.

If you would rather not maintain this yourself, provider SDKs parse their own streams, and small libraries such as `eventsource-parser` on npm exist for exactly this job. Whatever you use, test it with chunked, non-English, CRLF input.

## 4. When the user presses Stop, does the model stop?

> **Short answer:** Not unless you make it. Aborting `fetch` in the browser closes the connection to *your* server, but your server keeps running the loop, and keeps paying for the upstream call, unless it listens for the close and aborts its own request.

The test: the client starts a 100-token generation (one token every 20 ms) and calls `AbortController.abort()` after 300 ms.

| Server code | Tokens the client received | Tokens the server generated |
|---|---|---|
| Ignores the closed connection | 16 | **100 of 100** |
| Listens for `close` and stops | 15 | **16 of 100** |

In Node, `res.write()` on a closed connection does not throw. The first server happily wrote all 100 tokens into a socket nobody was reading. If those tokens came from a paid API, you paid for 84 tokens that no one saw. With long answers and users who press Stop or close the tab often, that adds up.

The fix is to pass the abort through every hop:

```javascript
// Node server that proxies a model stream to the browser
app.post("/chat", async (req, res) => {
  const upstream = new AbortController();
  res.on("close", () => upstream.abort()); // browser went away: stop the model call

  const modelRes = await fetch(MODEL_URL, {
    method: "POST",
    body: JSON.stringify(req.body),
    signal: upstream.signal,
  });
  res.writeHead(200, { "content-type": "text/event-stream" });
  try {
    for await (const chunk of modelRes.body) res.write(chunk);
  } catch (err) {
    if (err.name !== "AbortError") throw err;
  }
  res.end();
});
```

The `close` event on a Node response fires both when the response finishes normally and when the connection drops, so calling `abort()` after a normal finish is harmless. When the upstream `fetch` is aborted, the provider sees the connection close; how much it bills for an aborted generation depends on the provider, so check its documentation. The point is to stop asking for more.

![Three boxes in a row, browser, your server and the model API, with an abort arrow from the browser to the server and a second abort arrow from the server to the model API, which is the step often missing.](/blog-images/streaming-llm-responses-sse-parsing-tested/abort.svg)

## 5. Compression and proxies can hold the whole stream back

> **Short answer:** A gzip stream buffers output until it has enough to compress. Without a flush after each event, our client got nothing for a full second and then every event at once, which is the same as not streaming.

The test server wrote 50 events, one every 20 ms, through Node's `zlib.createGzip()` with `Content-Encoding: gzip`. We measured when the client decoded its first event (two runs each, same results within 5 ms):

| Setup | First event | All 50 events |
|---|---|---|
| No streaming (one JSON response) | 1,014 ms | 1,014 ms |
| Streaming, gzip, no flush | **1,018 ms** | 1,018 ms |
| Streaming, gzip, `flush()` after each event | **23 ms** | 1,013 ms |

Without the flush, the stream was technically streaming and the user still saw nothing for a second, then the whole answer at once. That looks exactly like the non-streaming version. Total time is the same in all three; what streaming buys you is the *first* event, and buffering takes it away.

The same thing happens in places you do not control in code:

- **Compression middleware** in your framework may gzip `text/event-stream` responses. Either exclude that content type or make sure it flushes per write.
- **Reverse proxies** buffer responses by default. In nginx, `proxy_buffering off;` on the location, or an `X-Accel-Buffering: no` response header, turns it off for that response ([nginx proxy module docs](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)).
- **Hosting platforms and CDNs** each have their own rules for streaming responses; check them before assuming a stream reaches the user unbuffered.

The quick check: `curl -N` your endpoint through the real production path (with `-H "Accept-Encoding: gzip" --compressed` too) and watch whether events appear one by one or all at the end.

![Two timelines over one second: with gzip and no flush the client receives everything at the very end, and with a flush after each event the first event arrives after about 20 milliseconds.](/blog-images/streaming-llm-responses-sse-parsing-tested/buffering.svg)

## A checklist for a streaming LLM client

| Problem | What we saw | Fix |
|---|---|---|
| Events split across chunks | Naive parser failed 100 of 100 runs | Buffer partial lines across chunks |
| Characters split across chunks | Up to 946 of 1,000 runs with `�` | One `TextDecoder`, `{ stream: true }` |
| CRLF line endings | `[DONE]` never detected, 100 of 100 runs | Split on `\r\n`, `\r` or `\n`; hold a trailing `\r` |
| Multi-line `data:` | Split into unrelated lines | Join `data` lines with `\n`, dispatch on blank line |
| User presses Stop | Server generated 100 of 100 tokens | `res.on("close")` aborts the upstream `fetch` |
| gzip or a proxy in the path | First event after 1,018 ms instead of 23 ms | Flush per event, or disable buffering |

Streaming only helps if the first event really reaches the user early, every character survives, and the work stops when the user stops reading. Each of those took a few lines of code to fix, and each was invisible in a quick localhost demo.

For the other half of LLM cost and latency, see [prompt caching](/blog/prompt-caching-llm-apps) and [how tokenizers count your text](/blog/llm-tokenizers-token-counts-measured).
