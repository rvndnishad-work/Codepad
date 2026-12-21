---
slug: responsive-images-srcset-sizes-lazy-tested
title: "Responsive Images, Tested: What Chromium Downloads for srcset, sizes and loading=lazy"
excerpt: "A missing sizes attribute made Chromium download a 124 KB image for a 300px card that needed 10 KB. We served one photo in six widths and logged every request Chromium 158 made across srcset, sizes, sizes=auto, lazy loading thresholds, fetchpriority and hidden images."
tags: ["frontend", "performance", "images", "html", "lcp"]
cover: /blog-images/responsive-images-srcset-sizes-lazy-tested/cover.png
---

Images are usually the heaviest part of a web page, and HTML gives you a lot of control over which file the browser fetches: `srcset`, `sizes`, `<picture>`, `loading="lazy"`, `fetchpriority`. The attributes are easy to write and easy to get slightly wrong, and a slightly wrong `sizes` value does not break anything visible. The page looks fine. It just downloads ten times more than it needs to.

So we checked what the browser actually does. The lab:

- One test photo saved at six widths: **400, 600, 800, 1200, 1600 and 2400 pixels**, as JPEG (mozjpeg, quality 75), from 9,736 bytes to 268,961 bytes. Plus a 1200px AVIF and WebP for the format test.
- A local server that logs every request. **Chromium 158**, driven by Playwright, at different window sizes and **device pixel ratios** (DPR, how many physical pixels a phone or laptop screen uses for one CSS pixel; 1 on a basic monitor, 2 or 3 on most phones and laptops).
- For each test we recorded which file was requested, when, and at what network priority, read through the Chrome DevTools Protocol.

A few terms first:

- **`srcset`:** a list of candidate files. With **width descriptors** (`photo-800.jpg 800w`) you tell the browser how wide each file is; with **density descriptors** (`photo-800.jpg 2x`) you tell it which screen density each file is for.
- **`sizes`:** how wide the image will be *displayed*, in CSS pixels, which the browser needs before it has done layout. For example `sizes="(max-width: 600px) 100vw, 300px"`.
- **Slot width:** the display width that `sizes` resolves to for the current window.

## 1. Forgetting `sizes` costs 13 times the bytes

> **Short answer:** With width descriptors and no `sizes`, the browser assumes the image is as wide as the whole window (`100vw`). A 300px card on a 1280px laptop then gets the 1600px or 2400px file.

The test page puts the image in a 300px-wide card on a 1280×800 window:

```html
<div style="width: 300px">
  <img srcset="photo-400.jpg 400w, photo-600.jpg 600w, photo-800.jpg 800w,
               photo-1200.jpg 1200w, photo-1600.jpg 1600w, photo-2400.jpg 2400w"
       sizes="300px" src="photo-800.jpg" style="width: 100%" alt="">
</div>
```

| Device pixel ratio | Without `sizes` | With `sizes="300px"` |
|---|---|---|
| 1 | `photo-1600.jpg` (123,551 B) | `photo-400.jpg` (9,736 B) |
| 2 | `photo-2400.jpg` (268,961 B) | `photo-600.jpg` (19,937 B) |
| 3 | `photo-2400.jpg` (268,961 B) | `photo-1200.jpg` (72,010 B) |

Without `sizes`, a normal laptop screen downloaded 12.7 times the bytes it needed, and a high-density laptop 13.5 times. On a product grid with twenty cards, that is several megabytes nobody sees. The browser has no way to know the card is 300px wide, because it chooses the file from the HTML *before* the CSS has been applied and layout has run. `sizes` is how you tell it.

Across every combination we tried, Chromium followed one simple rule: take the slot width, multiply by the device pixel ratio, and pick the **smallest candidate at least that wide**. Here it is as code, with our measured byte counts:

```javascript-run
// The rule Chromium 158 followed in every one of our tests:
// pick the smallest candidate whose width covers (slot width x device pixel ratio).
const candidates = [
  { file: "photo-400.jpg", width: 400, bytes: 9736 },
  { file: "photo-600.jpg", width: 600, bytes: 19937 },
  { file: "photo-800.jpg", width: 800, bytes: 33957 },
  { file: "photo-1200.jpg", width: 1200, bytes: 72010 },
  { file: "photo-1600.jpg", width: 1600, bytes: 123551 },
  { file: "photo-2400.jpg", width: 2400, bytes: 268961 },
];

function pick(slotWidth, dpr) {
  const needed = slotWidth * dpr;
  return candidates.find((c) => c.width >= needed) || candidates[candidates.length - 1];
}

// A 300px card on a 1280px-wide desktop window.
// Without a sizes attribute the browser assumes 100vw, the full window width.
const viewport = 1280;
const card = 300;

console.log("DPR | no sizes (assumes 1280px)  | sizes=300px            | extra bytes");
for (const dpr of [1, 2, 3]) {
  const wrong = pick(viewport, dpr);
  const right = pick(card, dpr);
  const extra = wrong.bytes - right.bytes;
  console.log(
    String(dpr).padEnd(4) + "| " +
    (wrong.file + " " + wrong.bytes).padEnd(26) + "| " +
    (right.file + " " + right.bytes).padEnd(23) + "| " +
    extra + " (" + (wrong.bytes / right.bytes).toFixed(1) + "x)"
  );
}
```

Output:

```text
DPR | no sizes (assumes 1280px)  | sizes=300px            | extra bytes
1   | photo-1600.jpg 123551     | photo-400.jpg 9736     | 113815 (12.7x)
2   | photo-2400.jpg 268961     | photo-600.jpg 19937    | 249024 (13.5x)
3   | photo-2400.jpg 268961     | photo-1200.jpg 72010   | 196951 (3.7x)
```

We checked the rule on 13 slot widths between 300 and 1,100 CSS pixels, at DPR 1 and 2, and it matched all 26 combinations; for example a 410px slot at DPR 1 picked the 600w file, not the slightly-too-small 400w. The HTML standard deliberately leaves the final choice to the browser, so other browsers, or Chromium with a larger copy already in its cache, may choose differently; we only tested a cold cache.

![Two laptop windows with the same 300 pixel card: without sizes the browser assumes the image spans the full 1280 pixel window and downloads the 1600w file; with sizes equal to 300px it downloads the 400w file.](/blog-images/responsive-images-srcset-sizes-lazy-tested/sizes.svg)

## 2. Writing `sizes` for a real layout

> **Short answer:** List media conditions for each layout, in order, with a fallback width at the end. The first matching condition wins. On a 390px-wide phone at DPR 3, a full-width image got the 1200w file, which is right.

A common layout: images are full width on phones and 300px in a grid on larger screens.

```html
<img srcset="..." sizes="(max-width: 600px) 100vw, 300px" alt="">
```

On a 390×844 phone window, this gave the 400w file at DPR 1, 800w at DPR 2, and 1200w at DPR 3 (390 × 3 = 1170 pixels needed). Note what that means: a phone legitimately downloads a larger file than a laptop showing the same image in a card. That is correct, because the phone shows it at almost four times the width, on a denser screen.

`sizes` does not have to be exact. If it is a little larger than the real width, the browser may pick one size up. If it is much too small, images look blurry. Check by comparing the image `currentSrc` with its rendered width in DevTools.

## 3. `sizes="auto"`: let the browser measure, for lazy images only

> **Short answer:** With `loading="lazy"`, `sizes="auto"` lets the browser use the real layout width, because lazy images are only fetched after layout. It picked 400w and 600w correctly. Without `loading="lazy"` it was ignored and Chromium fell back to the full window width: 2400w.

| Markup (300px card, 1280px window) | DPR 1 | DPR 2 |
|---|---|---|
| `loading="lazy" sizes="auto"` | `photo-400.jpg` | `photo-600.jpg` |
| `sizes="auto"` without `loading="lazy"` | (not tested) | `photo-2400.jpg` |

This is the nicest fix for content where you cannot know the layout width in advance (a CMS, user-generated layouts), but there are two catches. It only works on lazy images, so it does not help the images at the top of the page. And browser support is not universal yet: the [web-features explorer](https://web-platform-dx.github.io/web-features-explorer/features/sizes-auto/) lists Chrome and Edge 126 and Firefox 150 as supporting it, and Safari as not supporting it. You can add a fallback after it, as in `sizes="auto, 300px"`. We tested that in a 500px slot: Chromium used the real 500px width on a lazy image (600w at DPR 1, 1200w at DPR 2) and the 300px fallback on an eager one (400w and 600w). We could not test a browser without `auto` support, which is meant to skip the unknown `auto` entry and use the fallback. Give the image `width` and `height` attributes too, so it has a size before it loads.

## 4. Density descriptors for fixed-size images

> **Short answer:** For an image that is always the same CSS size (a logo, an avatar), `1x`/`2x` descriptors are simpler and need no `sizes`. DPR 1 got the 1x file, DPR 2 and 3 got the 2x file.

```html
<img width="300" srcset="photo-400.jpg 1x, photo-800.jpg 2x" src="photo-400.jpg" alt="">
```

At DPR 3 there is no `3x` candidate, so the browser used the largest it had, the 2x file. That is usually fine: most people cannot see the difference between 2x and 3x on a phone, and the 3x file would be more than twice the bytes.

## 5. `<picture>` for formats

> **Short answer:** The browser takes the first `<source>` whose `type` it supports. Chromium chose the AVIF and fetched nothing else.

```html
<picture>
  <source type="image/avif" srcset="photo-1200.avif">
  <source type="image/webp" srcset="photo-1200.webp">
  <img src="photo-1200.jpg" width="600" alt="">
</picture>
```

Only one request was made, for `photo-1200.avif`. Order the sources from the format you prefer to the one you prefer least; the browser does not compare file sizes. (Our synthetic test photo does not compress like a real photo, so we are not quoting format size savings from it.) A `<source>` with a `media` condition that does not match was also skipped without a request.

## 6. How far ahead does `loading="lazy"` load?

> **Short answer:** Not "when it scrolls into view". Chromium started loading lazy images that were within **1,250px** below the viewport on a normal connection, and within **2,500px** on an emulated slow 3G connection.

We placed lazy images at 25px steps down a long page, loaded it in a 1280×800 window without scrolling, and recorded which were requested:

| Connection | Furthest image loaded (distance below the viewport) | First image not loaded |
|---|---|---|
| No throttling | 1,225 px | 1,250 px |
| Emulated slow 3G | 2,475 px | 2,500 px |

These match the thresholds [web.dev documents for Chrome](https://web.dev/articles/browser-level-image-lazy-loading): 1250px on fast connections and 2500px on 3G or slower, a change made in 2020. The article also says the values may change, and they cannot be configured.

In practice this means a lazy image starts loading before the user reaches it, so a normal scroll usually does not show empty boxes. It also means `loading="lazy"` on the first few screens of a long page saves less than you might think.

![A tall page with the 800 pixel viewport at the top: lazy images within 1250 pixels below it load straight away on a fast connection, and the band extends to 2500 pixels on slow 3G.](/blog-images/responsive-images-srcset-sizes-lazy-tested/lazy.svg)

## 7. Never lazy-load the hero image

> **Short answer:** A lazy image is not requested until layout, which waits for render-blocking CSS. With a 500ms stylesheet, the hero request started at about 520ms instead of about 8ms. `fetchpriority="high"` starts it at High priority straight away.

The test page has a 1200×600 hero image at the top, a stylesheet that takes 500ms to arrive, and eight more images further down. Five runs each, time from the start of the page request:

| Hero image markup | Request started | Initial network priority |
|---|---|---|
| default | 6 to 11 ms | Medium (raised to High after layout in most runs) |
| `loading="lazy"` | **514 to 527 ms** | Low |
| `fetchpriority="high"` | 6 to 11 ms | **High** |

A normal `<img>` is found by the browser **preload scanner**, a fast pass over the HTML that starts downloads before the page is parsed and laid out. A lazy image cannot be: the browser needs layout to know whether it is near the viewport, and layout waits for the CSS. So the hero sat idle for half a second. Since the hero is usually the page's Largest Contentful Paint element, that wait goes straight into LCP (see [what actually moves LCP](/blog/lcp-what-actually-moves-it)).

`fetchpriority="high"` changed the starting priority from Medium to High; Without it, Chromium usually raised the default hero to High only once layout showed it was in the viewport. How much that saves depends on how many other requests compete for the connection. In our small local setup the difference in LCP was within the noise, so we are not quoting a number for it; treat it as cheap insurance for the one image that matters most, not as a guaranteed win.

## 8. Which hidden images still download?

> **Short answer:** An eager `<img>` downloads even inside a `display: none` parent. A lazy one does not, and neither does a CSS background on a `display: none` element.

| Markup | Downloaded? |
|---|---|
| `<img>` inside a `display: none` parent | **yes** |
| `<img loading="lazy">` inside a `display: none` parent | no |
| `background-image` on a `display: none` element | no |
| `background-image` on a visible element | yes |
| `<img style="visibility: hidden">` | yes |
| `<picture>` `<source>` whose `media` does not match | no (the `<img>` fallback loads instead) |

The first row is the common surprise: hiding a desktop-only image with CSS on mobile still downloads it on mobile. Use `<picture>` with `media` conditions to choose per screen, or `loading="lazy"` if hiding it is acceptable, instead of hiding with `display: none`.

## Cheat sheet

| Situation | What to write | What we measured |
|---|---|---|
| Image width depends on layout | `srcset` with `w` descriptors **and** `sizes` | No `sizes`: 12.7 to 13.5 times the bytes |
| Layout width unknown, image below the fold | `loading="lazy" sizes="auto, 300px"` | Used the real slot width; `auto` alone without lazy fell back to 2400w |
| Fixed-size image | `srcset` with `1x, 2x` | DPR 3 used the 2x file |
| Modern formats | `<picture>` with `type` sources, best first | Only the AVIF was requested |
| Below-the-fold images | `loading="lazy"` | Loaded from 1,250px away (2,500px on slow 3G) |
| Hero / LCP image | Eager, with `fetchpriority="high"` | Lazy hero waited about 520ms for CSS |
| Desktop-only image | `<picture>` with `media`, not `display: none` | Eager hidden images still downloaded |

Always set `width` and `height` on images, too, so the browser can reserve their space before they load; [the CLS post](/blog/cumulative-layout-shift-cls-measured) shows what happens when you do not.
