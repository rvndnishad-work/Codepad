---
slug: cors-cookies-csp-interview-follow-up-questions
title: "CORS, Cookies, CSP and Caching: Interview Follow-Up Questions, Each One Tested in Chromium"
excerpt: Web fundamentals questions sound easy until the follow-up. We built a two-origin lab on one machine and ran nine common interview questions in Chromium 153, from "does CORS protect my API?" to SameSite cookies, CSP nonces and no-cache vs no-store, so every answer comes with what the browser actually did.
tags: ["interview", "frontend", "security", "http", "cors"]
cover: /blog-images/cors-cookies-csp-interview-follow-up-questions/cover.png
---

"What is CORS?" is an easy question. Most candidates can say "it lets a server allow requests from other origins". The follow-up is where it goes wrong: "So does CORS stop someone calling my API?" or "Why did my `fetch` fail when the server sends `Access-Control-Allow-Origin: *`?"

These questions come up in frontend, full-stack and backend interviews alike, because they sit right where the browser and the server meet. They are also full of half-remembered rules. So instead of writing answers from memory, we built a small lab and ran every one of them.

**The lab:** two tiny Node servers on one machine, and Chromium 153 driven by Playwright 1.63.

- The **app** is at `http://localhost:8080`. This is the page the user is on.
- The **API** is at `http://127.0.0.1:8081`. That is a different *origin* and also a different *site* (the next question explains the difference).

The API server logs every request it receives, including the method and the cookies, so for each question we can see exactly what reached the server and what the page got back. Each answer below starts with a short version you could say in an interview, then the evidence.

## 1. What is the difference between an origin and a site?

> **Short answer:** An origin is scheme + host + port. A site is scheme + the registrable domain (like `example.com`), ignoring subdomains and port. CORS works on origins; SameSite cookies work on sites.

| URL A | URL B | Same origin? | Same site? |
|---|---|---|---|
| `https://app.example.com` | `https://app.example.com:443/page` | yes | yes |
| `https://app.example.com` | `https://api.example.com` | no (host differs) | yes |
| `http://localhost:8080` | `http://localhost:8081` | no (port differs) | yes |
| `http://localhost:8080` | `http://127.0.0.1:8081` | no | no |
| `https://example.com` | `http://example.com` | no (scheme differs) | no (scheme differs) |

The **registrable domain** is the part someone can actually register: `example.com`, or `example.co.uk` (browsers use the [Public Suffix List](https://publicsuffix.org/) to know that `co.uk` is a suffix, not a domain). The HTML standard also counts the scheme, so `http` and `https` versions of a domain are different sites ("schemeful same-site").

This matters because `api.example.com` called from `app.example.com` is **cross-origin** (so CORS applies) but **same-site** (so SameSite cookies are sent). Mixing the two up causes most of the confusion in the questions that follow.

![Two rows comparing URLs: app.example.com and api.example.com are different origins but the same site; localhost on port 8080 and 127.0.0.1 on port 8081 are different origins and different sites.](/blog-images/cors-cookies-csp-interview-follow-up-questions/origin-vs-site.svg)

## 2. Does CORS stop someone calling my API?

> **Short answer:** No. CORS controls whether *JavaScript on another origin can read the response*. A "simple" request is sent to the server and runs; the browser only hides the response from the page. And CORS does nothing at all for non-browser clients like `curl`.

We sent this from the app page to the API, which returned no CORS headers at all:

```javascript
// Page at http://localhost:8080, API at http://127.0.0.1:8081 (no CORS headers)
await fetch("http://127.0.0.1:8081/transfer?amount=100", { method: "POST", body: "x" });
```

What the page got, and what the server logged:

```text
fetch POST text/plain: rejected TypeError: Failed to fetch
server saw: [ 'POST /transfer?amount=100 cookie=-' ]
```

The page saw a failure. But the server received the `POST` and, in a real app, would have done the transfer. The browser blocked the *response*, not the *request*.

That is why CORS is not a security boundary for your API. Two consequences an interviewer will want to hear:

- **You still need authentication and authorization** on every endpoint. Anyone can call it from a script, a server or `curl`.
- **State-changing requests need CSRF protection.** Cross-site request forgery (**CSRF**) is when a malicious site makes the user's browser send a request to your site, with the user's cookies, without the user meaning to. CORS does not stop it. SameSite cookies (question 6) and CSRF tokens do.

![Sequence: the page sends a POST across origins, the server receives it and runs it, the response comes back without CORS headers, and the browser hides it from the page.](/blog-images/cors-cookies-csp-interview-follow-up-questions/cors-flow.svg)

## 3. When does the browser send a preflight?

> **Short answer:** When the request could not have been sent by a plain HTML form: a method other than GET, HEAD or POST, a custom header, or a `Content-Type` other than `text/plain`, `application/x-www-form-urlencoded` or `multipart/form-data`. JSON APIs therefore get a preflight on most writes.

A **preflight** is an extra `OPTIONS` request the browser sends first, asking the server "will you accept this method and these headers from this origin?" The real request only goes out if the answer is yes.

With the API now allowing the app's origin, here is what the server saw for each request:

```text
GET                        GET
POST text/plain            POST
POST form-urlencoded       POST
POST application/json      OPTIONS then POST
GET with X-Trace header    OPTIONS then GET
PUT                        OPTIONS then PUT
```

The rule makes sense once you know where it comes from. HTML forms could always send cross-site GETs and POSTs with those three content types, long before CORS existed. Servers already had to cope with them, so CORS lets them through without asking. Anything a form could *not* send (JSON bodies, `PUT`, `DELETE`, an `Authorization` header) is new, so the browser asks first.

Here is that decision as a function you can run. It follows the same rules (simplified: the real spec also limits header value length and characters):

```javascript-run
// Does this cross-origin fetch need a preflight (an OPTIONS request first)?
// A simplified version of the Fetch spec rules: safe methods, and only
// "CORS-safelisted" headers with short, simple values.
const SAFE_METHODS = ["GET", "HEAD", "POST"];
const SAFE_CONTENT_TYPES = ["application/x-www-form-urlencoded", "multipart/form-data", "text/plain"];
const SAFE_HEADERS = ["accept", "accept-language", "content-language", "content-type"];

function needsPreflight(method = "GET", headers = {}) {
  if (!SAFE_METHODS.includes(method.toUpperCase())) return `yes: ${method} is not GET, HEAD or POST`;
  for (const [name, value] of Object.entries(headers)) {
    const key = name.toLowerCase();
    if (!SAFE_HEADERS.includes(key)) return `yes: ${name} is not a safelisted header`;
    if (key === "content-type") {
      const mime = value.split(";")[0].trim().toLowerCase();
      if (!SAFE_CONTENT_TYPES.includes(mime)) return `yes: Content-Type ${mime}`;
    }
  }
  return "no";
}

const cases = [
  ["GET", {}],
  ["POST", { "Content-Type": "text/plain" }],
  ["POST", { "Content-Type": "application/x-www-form-urlencoded" }],
  ["POST", { "Content-Type": "application/json" }],
  ["GET", { "X-Trace": "1" }],
  ["PUT", {}],
  ["DELETE", {}],
  ["GET", { Authorization: "Bearer abc" }],
];
for (const [method, headers] of cases) {
  const label = `${method} ${Object.entries(headers).map(([k, v]) => `${k}: ${v}`).join(", ")}`;
  console.log(label.padEnd(52), "preflight?", needsPreflight(method, headers));
}
```

Output:

```text
GET                                                  preflight? no
POST Content-Type: text/plain                        preflight? no
POST Content-Type: application/x-www-form-urlencoded preflight? no
POST Content-Type: application/json                  preflight? yes: Content-Type application/json
GET X-Trace: 1                                       preflight? yes: X-Trace is not a safelisted header
PUT                                                  preflight? yes: PUT is not GET, HEAD or POST
DELETE                                               preflight? yes: DELETE is not GET, HEAD or POST
GET Authorization: Bearer abc                        preflight? yes: Authorization is not a safelisted header
```

The first six rows match what Chromium did in the lab. The last row is a common surprise: sending an `Authorization` header (for a bearer token) always triggers a preflight.

![Sequence: for a JSON POST the browser first sends OPTIONS, the server answers with the allowed origin, methods and headers, and only then does the browser send the real POST.](/blog-images/cors-cookies-csp-interview-follow-up-questions/preflight.svg)

## 4. How do you stop a preflight on every single request?

> **Short answer:** Send `Access-Control-Max-Age` on the preflight response so the browser caches it. Without it the cache is very short (about 5 seconds), and browsers cap how long they will cache it no matter what you send.

We sent a JSON POST twice with `Access-Control-Max-Age: 600`, then three times with no `Max-Age` header at 0 s, 1 s and 6.5 s:

```text
Max-Age 600, two requests: OPTIONS, POST, POST
no Max-Age, at 0 s, 1 s, 6.5 s: OPTIONS, POST, POST, OPTIONS, POST
```

With `Max-Age: 600`, the second request reused the cached preflight. Without it, the request one second later reused it too, but the one at 6.5 seconds needed a new `OPTIONS`. That fits the 5 second default that [MDN documents](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Max-Age) for when the header is missing. MDN also lists the browser caps: "Firefox caps this at 24 hours", and "Chromium (starting in v76) caps at 2 hours". So setting `Max-Age: 86400` buys you 2 hours in Chrome, not a day.

Two more ways to avoid preflights, each with trade-offs:

- **Serve the API from the same origin**, for example behind `/api` on the app's own domain via a reverse proxy. No cross-origin request, no CORS, no preflight.
- **Stick to "simple" requests**, for example sending JSON as `text/plain`. It works, but it is a hack: you lose the content type and give up the extra check the preflight gives you. Most teams do not do this.

## 5. Why does `credentials: "include"` fail with `Access-Control-Allow-Origin: *`?

> **Short answer:** For requests that carry credentials (cookies or HTTP auth), the browser refuses a wildcard. The server must echo the exact origin and also send `Access-Control-Allow-Credentials: true`.

Same API, same endpoint, three ways:

```text
credentials omit (default same-origin): resolved 200
credentials include: rejected TypeError: Failed to fetch
credentials include, exact origin + Allow-Credentials: resolved 200
```

The default for `fetch` is `credentials: "same-origin"`, which sends no cookies to another origin, so the wildcard was fine. Once we asked for cookies, `*` was no longer accepted. The fix is a server that checks the request's `Origin` header against an allow-list and echoes it back:

```javascript
// Server side: allow credentialed requests from known origins only.
const ALLOWED = new Set(["https://app.example.com", "https://admin.example.com"]);
const origin = req.headers.origin;
if (ALLOWED.has(origin)) {
  res.setHeader("Access-Control-Allow-Origin", origin);
  res.setHeader("Access-Control-Allow-Credentials", "true");
  res.setHeader("Vary", "Origin"); // the response differs by origin, so caches must key on it
}
```

The `Vary: Origin` line is the follow-up to the follow-up. Without it, a CDN or browser cache could store the response for one origin and serve it to another.

What *not* to do: echo back any `Origin` header unconditionally. That is the same as `*` with credentials, which is exactly what the browser was trying to prevent.

## 6. What does `SameSite=Lax` actually block?

> **Short answer:** Lax cookies are not sent on cross-site subrequests (`fetch`, images, iframes, form POSTs), but they *are* sent when the user navigates to your site with a top-level GET, like clicking a link. Strict cookies are not sent on any cross-site request. Cookies with no `SameSite` attribute are treated as Lax by Chromium, with one exception.

The API set three cookies: `implicit` (no `SameSite` attribute), `lax` (`SameSite=Lax`) and `strict` (`SameSite=Strict`). Then the app page at `localhost:8080` (a different site) made four kinds of request to it:

```text
cross-site fetch (credentials include): -
cross-site form POST (top-level): implicit=1
cross-site link click (top-level GET): implicit=1; lax=1
same-site navigation (typed URL): implicit=1; lax=1; strict=1
waiting 125 s to pass the 2 minute window...
cross-site form POST after 2 minutes: -
```

Reading it row by row:

- **`fetch` from another site:** no cookies at all, even with `credentials: "include"` and correct CORS headers. A cookie that should be sent there must be `SameSite=None; Secure`.
- **Link click from another site:** `implicit` and `lax` sent, `strict` not. This is why Lax is the usual choice for session cookies: users arriving from a search result or an email link are still logged in.
- **Typing the URL / bookmark:** everything sent, since there is no other site involved.
- **Form POST from another site:** `lax` was *not* sent, but `implicit` *was*. This is Chromium's **"Lax + POST"** exception, described in the [Chromium SameSite FAQ](https://www.chromium.org/updates/same-site/faq): cookies with no `SameSite` attribute are treated as Lax, except that "a cookie that is at most 2 minutes old will be sent on a top-level cross-site POST request." The FAQ calls this "purely a temporary solution and will be removed in the future", so do not build on it. After 2 minutes, it was not sent any more, as the last line shows.

So "no `SameSite` attribute" is *not* exactly the same as `SameSite=Lax` in Chromium. If you rely on SameSite for CSRF protection, set it explicitly.

![A grid of three cookie types against three kinds of cross-site request: fetch sends none; a link click sends the implicit and Lax cookies; a form POST sends only the implicit cookie, and only within 2 minutes of it being set.](/blog-images/cors-cookies-csp-interview-follow-up-questions/samesite.svg)

The rules as a runnable function (a model of what we observed, not of every browser):

```javascript-run
// Will the browser attach this cookie to a request?
// Models what Chromium did in our tests for a cross-site request
// (the page is on one site, the request goes to another).
function sentCrossSite(cookie, request) {
  const sameSite = cookie.sameSite ?? "unset";
  if (sameSite === "None") return cookie.secure ? "sent" : "rejected when set (None needs Secure)";
  if (sameSite === "Strict") return "not sent";
  const topLevelNav = request.kind === "navigation";
  if (topLevelNav && request.method === "GET") return "sent";             // Lax allows top-level GET
  // Chromium's "Lax + POST" exception: a cookie with NO SameSite attribute
  // that is under 2 minutes old is still sent on a top-level cross-site POST.
  if (sameSite === "unset" && topLevelNav && request.method === "POST" && cookie.ageSeconds < 120) return "sent (2 minute exception)";
  return "not sent";
}

const cookies = {
  "implicit (no SameSite)": { ageSeconds: 30 },
  "SameSite=Lax": { sameSite: "Lax", ageSeconds: 30 },
  "SameSite=Strict": { sameSite: "Strict", ageSeconds: 30 },
};
const requests = {
  "fetch() with credentials": { kind: "subresource", method: "GET" },
  "link click (GET)": { kind: "navigation", method: "GET" },
  "form POST": { kind: "navigation", method: "POST" },
};

for (const [rName, req] of Object.entries(requests)) {
  console.log(rName);
  for (const [cName, c] of Object.entries(cookies)) console.log("  " + cName.padEnd(24), sentCrossSite(c, req));
}
console.log("form POST, implicit cookie 3 minutes old:", sentCrossSite({ ageSeconds: 180 }, requests["form POST"]));
```

Output:

```text
fetch() with credentials
  implicit (no SameSite)   not sent
  SameSite=Lax             not sent
  SameSite=Strict          not sent
link click (GET)
  implicit (no SameSite)   sent
  SameSite=Lax             sent
  SameSite=Strict          not sent
form POST
  implicit (no SameSite)   sent (2 minute exception)
  SameSite=Lax             not sent
  SameSite=Strict          not sent
form POST, implicit cookie 3 minutes old: not sent
```

One more run shows the origin-versus-site difference from question 1. This time the API was on `http://localhost:8081`: a different origin from the app, but the *same site*. It tried to set a `SameSite=Lax` cookie and a `SameSite=None` cookie without `Secure`, then the app sent a credentialed JSON POST to it:

```text
cookies stored for localhost:8081: lax
OPTIONS /data cookie=-
POST /data cookie=lax=1
```

Three answers in three lines. Chromium refused to store the `SameSite=None` cookie because it was not `Secure`. The Lax cookie *was* sent on a `fetch`, because the request was same-site even though it was cross-origin. And the preflight `OPTIONS` carried no cookies at all, so an endpoint must not require a session cookie to answer a preflight.

## 7. Can JavaScript read an `HttpOnly` cookie?

> **Short answer:** No. `HttpOnly` hides the cookie from `document.cookie`, so an XSS attack cannot steal it. But the browser still sends it with requests, so injected script can still *use* the session while the page is open.

The app set `session=s3cr3t; HttpOnly` and `theme=dark`:

```text
document.cookie: "theme=dark"
cookies in the browser: session (HttpOnly), theme
```

The cookie exists, and it is sent on every request to the app, but script cannot see it. That is worth having for session cookies. The follow-up: "So `HttpOnly` stops XSS?" No. **XSS** (cross-site scripting: an attacker getting their script to run on your page) can still call `fetch("/api/transfer", ...)` from the victim's page, and the browser will attach the `HttpOnly` cookie for it. `HttpOnly` limits the damage (the attacker cannot take the cookie away and reuse it later), but it does not prevent the attack. Preventing XSS is the job of output escaping and a Content Security Policy.

## 8. How does a Content Security Policy stop XSS?

> **Short answer:** A CSP header tells the browser which scripts are allowed to run. With a policy like `script-src 'self' 'nonce-…'`, inline scripts and inline event handlers injected by an attacker are blocked, while your own scripts run because they carry the nonce.

The app served this page with the header `Content-Security-Policy: script-src 'self' 'nonce-abc123'`:

```html
<script nonce="abc123">r.push("nonce script ran")</script>
<script>r.push("inline script ran")</script>
<img src="x" onerror="r.push('onerror ran')">
```

What ran, and what the browser reported through the `securitypolicyviolation` event:

```text
nonce script ran
blocked: script-src-elem inline
blocked: script-src-attr inline
```

Only the script with the right nonce ran. The plain inline `<script>` and the `onerror` attribute, which are exactly what a typical XSS payload looks like, were both blocked. A **nonce** ("number used once") must be random and new on every page load; if it is fixed, like our `abc123`, an attacker can simply copy it. The violation event (and the `report-to` directive) also tells you when something was blocked, which helps you roll out a policy without breaking your own pages.

## 9. What is the difference between `no-cache` and `no-store`?

> **Short answer:** `no-cache` means "you may store it, but check with the server before every use". `no-store` means "do not store it at all". With an `ETag`, `no-cache` turns repeat requests into cheap `304 Not Modified` answers; `no-store` downloads the full response every time.

The page fetched the same URL three times under each header. The server logged each request and the `If-None-Match` header the browser sent (the `ETag` it had stored, which the server can answer with `304`):

```text
max-age   server saw 1 request(s): -
no-cache  server saw 3 request(s): -, "v1", "v1"
no-store  server saw 3 request(s): -, -, -
```

- **`max-age=60`:** one request. The next two came straight from the browser cache, without asking the server.
- **`no-cache`:** three requests, but the second and third carried `If-None-Match: "v1"`, and the server answered `304` with no body. The browser had stored the response and only checked it was still current.
- **`no-store`:** three full downloads. Nothing was stored, so there was nothing to revalidate.

The name `no-cache` is the trap: it sounds like "do not cache", which is what `no-store` does. Use `no-store` for responses that must never be written to disk (bank statements, one-time tokens). Use `no-cache` with an `ETag` for content that changes often but should still be cheap to re-check, like an HTML page. Use a long `max-age` plus a file name that changes on every deploy (like `app.3f9a1c.js`) for static assets.

## Quick-fire follow-ups

| Question | Answer |
|---|---|
| Can a server use CORS to block `curl`? | No. CORS is enforced by browsers only. |
| Is `localhost:3000` → `localhost:4000` cross-origin? | Yes (different port), but it is the same site. |
| Is `app.example.com` → `api.example.com` cross-site? | No. It is cross-origin but same-site, so Lax cookies are sent on its `fetch` calls. |
| Does a preflight carry cookies? | No. The `OPTIONS` request is sent without credentials, so do not require auth on it. |
| Why is my JSON POST sending two requests? | `Content-Type: application/json` triggers a preflight. |
| Can `SameSite=None` work without `Secure`? | No. Chromium rejects a `SameSite=None` cookie that is not `Secure`. |
| Does `HttpOnly` stop XSS? | No. It stops script *reading* the cookie, not *using* it. |
| `no-cache` vs `no-store`? | Revalidate before every use vs never store. |

## How we ran this

Everything above ran in Chromium 153 (headless, through Playwright 1.63) on Node 22. Two plain `http.createServer` servers played the app and the API, and the browser ran each scenario with `page.evaluate` (for `fetch` calls) or real form submissions and link clicks (for navigations). Other browsers can differ in the details, especially on cookies: the "Lax + POST" exception is Chromium-specific, and preflight cache caps differ between browsers. The two runnable functions in this post are simplified models of what we observed, written so you can play with the rules; they are not a full implementation of the specs.

## Cheat sheet

| Topic | Remember |
|---|---|
| Origin | scheme + host + port. |
| Site | scheme + registrable domain. Subdomains and ports do not matter. |
| CORS | Controls who can *read* responses in a browser. Not an access control for your API. |
| Simple request | GET, HEAD or POST with only safelisted headers and a form-like content type. No preflight. |
| Preflight | `OPTIONS` first, for JSON bodies, custom headers, `Authorization`, `PUT`, `DELETE`. |
| `Access-Control-Max-Age` | Caches the preflight. Default about 5 s; browsers cap it. |
| Credentials | No `*`. Echo the exact origin, add `Allow-Credentials: true` and `Vary: Origin`. |
| `SameSite=Lax` | Sent on top-level cross-site GET navigations only. |
| No `SameSite` in Chromium | Treated as Lax, plus top-level POSTs for the first 2 minutes. |
| `SameSite=None` | Must also be `Secure`. Needed for cross-site `fetch` with cookies. |
| `HttpOnly` | Hidden from `document.cookie`; still sent with requests. |
| CSP nonce | Random per page load; blocks injected inline scripts and `on…` handlers. |
| `no-cache` | Store, but revalidate every time (cheap `304` with an `ETag`). |
| `no-store` | Never store. |
