---
slug: css-interview-follow-up-questions
title: "CSS Interview Follow-Up Questions, Each One Tested in Chromium"
excerpt: "Specificity, cascade layers, z-index, margin collapsing, flexbox overflow, sticky headers and hidden elements: ten CSS questions interviewers follow up on, with every answer checked against what Chromium 153 actually rendered in about 50 small test pages."
tags: ["interview", "css", "frontend", "layout", "html"]
cover: /blog-images/css-interview-follow-up-questions/cover.png
---

CSS questions in interviews rarely stop at the first answer. "What is specificity?" is easy. "So why does my `z-index: 9999` still sit behind a `z-index: 2` element?" is where people start guessing, and the follow-ups are exactly the bugs you meet in real code: a sticky header that does not stick, a flex item that refuses to shrink, a margin that leaks out of its parent.

So instead of answering from memory, we wrote each question as a tiny HTML page and asked the browser. Every test loads a page into **Chromium 153** (driven by Playwright 1.63) and reads back what was rendered: the computed colour, the position of a box from `getBoundingClientRect()`, which element sits on top at a point from `document.elementFromPoint()`. That is about 50 test pages in total, and every number below is one the browser returned.

A few terms first:

- **Cascade:** the algorithm that decides which of several competing rules sets a property. It looks at origin and `!important`, then cascade layers, then specificity, then source order.
- **Specificity:** a score each selector gets from what it contains. The higher score wins when everything earlier in the cascade is equal.
- **Stacking context:** a group of elements that is painted as one unit. `z-index` values only compare with each other *inside* the same stacking context.
- **Block formatting context (BFC):** a region where block boxes are laid out top to bottom on their own. Starting a new one is how you stop several layout effects, such as margin collapsing, from crossing a boundary.

## 1. How is specificity calculated?

> **Short answer:** As three numbers compared left to right: (ids, classes + attributes + pseudo-classes, types + pseudo-elements). One id beats any number of classes. It is not a base-10 number.

Our test put two rules on the same paragraph:

```css
#app p { color: red; }                   /* (1,0,1) */
.a.b.c.d.e.f.g.h.i.j.k { color: blue; }  /* (0,11,0) */
```

Chromium painted it **red**. If specificity were a single number like 101 vs 110, eleven classes would win. They do not, because the id column is compared first and the class column is only looked at if the ids tie. [MDN describes the same three-column comparison](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity).

Here is a small calculator you can run. It follows the rules in the spec, including the special cases in the next question:

```javascript-run
// A small specificity calculator: [ids, classes, types].
// Handles ids, classes, attributes, pseudo-classes, types, pseudo-elements,
// and the special cases :is() / :not() / :has() (most specific argument) and :where() (zero).
function splitArgs(s) {
  const out = [];
  let depth = 0;
  let cur = "";
  for (const ch of s) {
    if (ch === "(") depth++;
    if (ch === ")") depth--;
    if (ch === "," && depth === 0) {
      out.push(cur.trim());
      cur = "";
    } else {
      cur += ch;
    }
  }
  out.push(cur.trim());
  return out;
}

function bigger(a, b) {
  for (let i = 0; i < 3; i++) {
    if (a[i] !== b[i]) return a[i] > b[i] ? a : b;
  }
  return a;
}

function specificity(sel) {
  const s = [0, 0, 0];
  let i = 0;
  while (i < sel.length) {
    const ch = sel[i];
    if (ch === "#") { s[0]++; i++; while (/[\w-]/.test(sel[i] || "")) i++; }
    else if (ch === ".") { s[1]++; i++; while (/[\w-]/.test(sel[i] || "")) i++; }
    else if (ch === "[") { s[1]++; i = sel.indexOf("]", i) + 1; }
    else if (sel.startsWith("::", i)) { s[2]++; i += 2; while (/[\w-]/.test(sel[i] || "")) i++; }
    else if (ch === ":") {
      i++;
      let name = "";
      while (/[\w-]/.test(sel[i] || "")) name += sel[i++];
      if (sel[i] === "(") {
        let depth = 1;
        let j = i + 1;
        while (depth > 0) {
          if (sel[j] === "(") depth++;
          if (sel[j] === ")") depth--;
          j++;
        }
        const inner = sel.slice(i + 1, j - 1);
        i = j;
        if (name === "where") continue;
        if (name === "is" || name === "not" || name === "has") {
          const best = splitArgs(inner).map(specificity).reduce(bigger);
          for (let k = 0; k < 3; k++) s[k] += best[k];
          continue;
        }
      }
      s[1]++;
    }
    else if (/[a-zA-Z]/.test(ch)) { s[2]++; while (/[\w-]/.test(sel[i] || "")) i++; }
    else i++; // combinators, spaces and *
  }
  return s;
}

const selectors = [
  "*",
  "ul li",
  "ul ol li.red",
  "#app p",
  ".a.b.c.d.e.f.g.h.i.j.k",
  ".menu .link.active",
  ":is(#nav, .menu) a",
  ":where(#nav, .menu) a",
  "#s12:not(FOO)",
  "button:hover::before",
];
for (const sel of selectors) {
  console.log(sel.padEnd(26) + "(" + specificity(sel).join(",") + ")");
}
```

Output:

```text
*                         (0,0,0)
ul li                     (0,0,2)
ul ol li.red              (0,1,3)
#app p                    (1,0,1)
.a.b.c.d.e.f.g.h.i.j.k    (0,11,0)
.menu .link.active        (0,3,0)
:is(#nav, .menu) a        (1,0,1)
:where(#nav, .menu) a     (0,0,1)
#s12:not(FOO)             (1,0,1)
button:hover::before      (0,1,2)
```

![Three columns labelled ids, classes and types; the selector with one id and one type beats the selector with eleven classes because the first column is compared first.](/blog-images/css-interview-follow-up-questions/specificity.svg)

## 2. What is the specificity of `:is()`, `:not()` and `:where()`?

> **Short answer:** `:is()`, `:not()` and `:has()` take the specificity of their *most specific* argument, even when a less specific argument is what matched. `:where()` always counts as zero.

This one catches people out:

```css
:is(#nav, .menu) a { color: red; }   /* (1,0,1), because of #nav */
.menu .link.active { color: blue; }  /* (0,3,0) */
```

```html
<div class="menu"><a class="link active">x</a></div>
```

There is no `#nav` element on the page; the `a` matched through `.menu`. Chromium still painted it **red**, because `:is()` takes the specificity of `#nav` whether or not that argument matched.

Swap `:is` for `:where` and the same rule loses even to a bare `a { color: blue }` selector: our test came back **blue**. That makes `:where()` a good fit for defaults, such as reset or library styles, that should be easy to override with any selector at all.

## 3. Where do cascade layers fit, and why does `!important` flip?

> **Short answer:** Layers are compared *before* specificity. For normal rules, later layers win and styles outside any layer win over all layers. For `!important` rules the order reverses: the earliest layer wins.

A **cascade layer** is a named bucket of rules declared with [`@layer`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@layer). Two tests:

```css
@layer base { #app .btn.primary { color: red; } }  /* (1,2,0), but in a layer */
.btn { color: blue; }                               /* (0,1,0), unlayered */
```

Result: **blue**. A weak selector outside any layer beat an id selector inside a layer, because specificity is never consulted once the layers differ.

```css
@layer reset, base;
@layer reset { .btn { color: red !important; } }
@layer base  { .btn { color: green !important; } }
.btn { color: blue !important; }
```

Result: **red**, from the first layer. Important declarations run the layer order backwards, so the lowest layer gets the final say when it marks something `!important`. The effect is protection: a reset or a design system in a low layer can mark a few things as essential, and later layers cannot override them by accident.

The same reversal applies between a stylesheet and an inline `style` attribute. A stylesheet `!important` rule beat a normal inline style (red), but when both were `!important`, the inline one won (blue).

![Two stacks of the same three layers: for normal rules unlayered styles sit on top and the reset layer at the bottom; for important rules the order is flipped and the reset layer is on top.](/blog-images/css-interview-follow-up-questions/layers.svg)

## 4. Why is my `z-index: 9999` behind a `z-index: 2` element?

> **Short answer:** Because an ancestor created a stacking context. `z-index` only competes inside its own stacking context, so the child can never rise above whatever level its ancestor sits at.

The test page has a red child with `position: absolute; z-index: 9999` inside a parent, and a blue sibling of the parent with `z-index: 2`, both covering the same square. We then gave the parent one property at a time and asked `elementFromPoint` which colour was on top.

| Property on the parent | Red child (z-index 9999) |
|---|---|
| nothing | on top |
| `position: relative` (no z-index) | on top |
| `position: relative; z-index: auto` | on top |
| `position: relative; z-index: 1` | underneath |
| `opacity: 0.99` | underneath |
| `transform: translateZ(0)` | underneath |
| `filter: blur(0)` | underneath |
| `will-change: transform` | underneath |
| `isolation: isolate` | underneath |
| `mix-blend-mode: multiply` | underneath |
| `contain: paint` | underneath |
| `z-index: 1` on a flex item (no `position`) | underneath |

Each "underneath" row created a stacking context on the parent. The parent itself has an effective level of 0 (or 1), which is below the blue box at 2, and the red child is painted *as part of* its parent. Its 9999 only ranks it among the parent's own descendants.

Notice the sneaky ones: `opacity: 0.99`, a no-op `transform` or `filter: blur(0)` (often added for animations or "GPU acceleration") and `z-index` on a flex or grid item, which works without `position`. [MDN keeps the full list](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context).

The fix is almost never a bigger number. Either move the element out (modals usually render at the end of `<body>`, which is what React portals are for) or remove the property that created the stacking context. `isolation: isolate` is the useful opposite: add it on purpose to a component so its internal z-indexes cannot leak out and fight the rest of the page.

![Two boxes in the page: a parent at level 1 containing a child at 9999, and a sibling at level 2; the sibling is painted above the whole parent, child included.](/blog-images/css-interview-follow-up-questions/stacking.svg)

## 5. Why did `position: fixed` stop being fixed?

> **Short answer:** An ancestor with `transform`, `filter`, `will-change: transform` or `contain: paint` becomes the containing block for fixed descendants. The "fixed" box is then positioned relative to that ancestor, not the viewport.

We put a `position: fixed; top: 0; left: 0` box inside a parent at (200, 300):

| Parent has | Fixed box ended up at |
|---|---|
| nothing | (0, 0), the viewport corner |
| `transform: translateX(0)` | (200, 300), the parent corner |
| `filter: blur(0px)` | (200, 300) |
| `will-change: transform` | (200, 300) |
| `contain: paint` | (200, 300) |
| `opacity: 0.5` | (0, 0) |

`opacity` creates a stacking context (question 4) but does *not* capture fixed descendants. The two effects overlap but are not the same list, which is a good detail to mention in an interview. This is the second reason modals and toasts are usually rendered at the end of `<body>`: an animated ancestor anywhere above them can break `fixed`.

## 6. Why does the margin of a child push its parent down?

> **Short answer:** Margin collapsing. A first child's top margin merges with its parent's top margin when nothing separates them, so the margin appears outside the parent. Padding, a border, or a new block formatting context stops it.

The test: a grey parent, and a child with `margin-top: 40px`.

| Parent has | Parent top | Child top |
|---|---|---|
| nothing | 40 | 40 |
| `padding-top: 1px` | 0 | 41 |
| `border-top: 1px solid` | 0 | 41 |
| `display: flow-root` | 0 | 40 |
| `overflow: hidden` | 0 | 40 |
| `display: flex` | 0 | 40 |
| `display: grid` | 0 | 40 |

In the first row, the parent moved down 40px with the child: the margin "escaped". `display: flow-root` is the clean fix, because its only job is to create a new block formatting context, with no clipping side effect like `overflow: hidden` has.

Sibling margins collapse too. A box with `margin-bottom: 30px` above a box with `margin-top: 20px` gave a gap of **30px**, the larger of the two, not 50. Put the same two boxes in a `flex-direction: column` container and the gap was **50px**: margins of flex and grid items never collapse. This is one reason many design systems now use `gap` on flex or grid containers instead of margins on children.

![Three panels: margin collapsing pushes the parent down by 40, a 1px border keeps the margin inside, and two sibling margins of 30 and 20 collapse into a 30 gap.](/blog-images/css-interview-follow-up-questions/margins.svg)

## 7. Why does my flex item not shrink, and overflow instead?

> **Short answer:** Flex items default to `min-width: auto`, which for most items means "never narrower than my content". Long unbreakable content (code, URLs, a wide table) then forces the item wider than the space. Set `min-width: 0` (or `overflow: hidden`) on the item.

The test: a 300px-wide row with a 100px sidebar and a `flex: 1` main column holding a long line of code in a `<pre>`.

| Main column has | Main column width | Row scroll width |
|---|---|---|
| default | 564px | 664px |
| `min-width: 0` | 200px | 664px |
| `overflow: hidden` | 200px | 300px |

By default the main column grew to 564px, the width of the code line, and pushed the row to 664px in a 300px container. With `min-width: 0` the column took its fair 200px, but the `<pre>` inside still overflowed it (scroll width stayed 664), so you would add `overflow-x: auto` on the `<pre>` to give it its own scrollbar. `overflow: hidden` on the item fixed the width *and* clipped the content, because an item whose `overflow` is not `visible` gets a minimum size of 0 automatically.

The same applies to `min-height: auto` in a column flex layout, which is the usual cause of "my scrollable panel grows instead of scrolling".

## 8. Why does `position: sticky` not stick?

> **Short answer:** A sticky element sticks to its nearest *scrolling* ancestor. If any ancestor has `overflow: hidden`, `auto` or `scroll`, that ancestor becomes the scroll container, and since it does not scroll itself, the element never sticks. `overflow: clip` does not have this problem.

The test: a sticky header with `top: 0` inside a wrapper, with 3000px of content, and the window scrolled by 500px.

| Wrapper has | Header top after scrolling 500px |
|---|---|
| nothing | 0 (stuck) |
| `overflow: hidden` | -500 (scrolled away) |
| `overflow-x: auto` | -500 (scrolled away) |
| `overflow: clip` | 0 (stuck) |

The `overflow-x: auto` row surprises people, because they only asked for horizontal scrolling. But when one axis is `auto`, `visible` on the other axis computes to `auto` too: Chromium reported `overflow-y: auto` for that wrapper. With `overflow-x: clip`, the other axis stayed `visible`.

`overflow: clip` clips the content like `hidden` does, but does not make the element a scroll container, which is why the header kept sticking. It is the modern replacement for `overflow: hidden` when all you wanted was to hide what spills out.

The other common causes, which we did not need a test for because they follow directly from the definition: no `top` (or `bottom`) value set, or a parent that is exactly as tall as the sticky element, leaving it no room to move.

## 9. What are percentages relative to?

> **Short answer:** Width and horizontal *and vertical* padding and margin are relative to the containing block **width**. Height is relative to the containing block height, but only when that height is definite; otherwise `height: 100%` behaves like `auto`.

Three tests:

- A child with `padding-top: 50%` inside a **400×100** box came out **200px** tall. That is 50% of the width, not of the height. This is how the old "padding hack" made 16:9 boxes before the `aspect-ratio` property existed.
- A child with `height: 100%` inside a parent with no set height got **0px**. The parent height depends on its content, and the child height depends on the parent, so the percentage cannot be resolved and is ignored.
- The same `height: 100%` child inside a stretched flex item (whose height came from a 200px sibling) got **200px**. Flexbox treats a stretched item as having a definite height, so percentages inside it work.

## 10. `em` or `rem`?

> **Short answer:** `rem` is relative to the root font size and stays fixed. `em` is relative to the current element font size, so it compounds when nested, and for properties other than `font-size` it uses the element's *own* font size.

With the root at 16px, three nested list items with `font-size: 1.2em` gave the innermost item **27.648px** (16 × 1.2 × 1.2 × 1.2). With `1.2rem`, every level was **19.2px**. An element with `font-size: 20px; padding: 1em` got **20px** padding, from its own font size, not the parent 16px.

The usual interview answer: use `rem` for font sizes so nesting does not compound, and `em` for spacing that should scale with the text of that component, such as button padding.

## Bonus: `display: none`, `visibility: hidden` or `opacity: 0`?

> **Short answer:** `display: none` removes the element from layout, clicks, focus and the accessibility tree. `visibility: hidden` keeps its space but removes it from clicks, focus and the accessibility tree. `opacity: 0` only makes it transparent: it still takes clicks, focus and is read by screen readers.

We put three 40px-tall buttons in a column and hid the middle one each way, then clicked where it would be, pressed Tab from the first button, and took a Playwright accessibility snapshot of the page:

| Middle button hidden with | Takes space | Click lands on it | Tab focuses it | In accessibility tree |
|---|---|---|---|---|
| `display: none` | no | no (hit the next button) | no | no |
| `visibility: hidden` | yes | no | no | no |
| `opacity: 0` | yes | yes | yes | yes |

The `opacity: 0` row is the accessibility bug: an invisible button that a keyboard user can tab to and a screen reader announces. If you fade something out, also set `visibility: hidden` (or `inert`) when the animation ends. For text that should be read but not seen, use a visually-hidden utility class instead of any of these.

## Cheat sheet

| Question | One-line answer |
|---|---|
| Specificity | (ids, classes, types), compared left to right; one id beats any number of classes |
| `:is()` / `:not()` / `:where()` | Most specific argument / most specific argument / always zero |
| Cascade layers | Checked before specificity; unlayered wins for normal rules; earliest layer wins for `!important` |
| z-index not working | An ancestor made a stacking context (opacity, transform, filter, z-index, isolation...) |
| `fixed` not fixed | An ancestor with transform, filter, will-change or contain: paint captured it |
| Margin leaking out | Margin collapsing; fix with `display: flow-root`, padding or a border |
| Flex item overflowing | `min-width: auto`; set `min-width: 0` on the item |
| Sticky not sticking | An ancestor has `overflow` hidden/auto/scroll; use `overflow: clip` |
| `padding: 50%` | Relative to the containing block width, even for vertical padding |
| `em` vs `rem` | `em` compounds; `rem` does not |
| Hiding elements | Only `display: none` and `visibility: hidden` hide from keyboard and screen readers |

If you want the same treatment for the browser security questions that usually come next, see [CORS, Cookies, CSP and Caching: Interview Follow-Up Questions](/blog/cors-cookies-csp-interview-follow-up-questions), and for naming hidden and icon-only controls, [Accessible Names, Tested on 42 Markup Patterns](/blog/accessible-names-aria-label-tested).
