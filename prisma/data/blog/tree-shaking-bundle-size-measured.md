---
slug: tree-shaking-bundle-size-measured
title: "Tree Shaking, Measured: What Your Imports Really Add to the Bundle"
excerpt: "One import can add 3 KB or 900 KB depending on how you write it. We bundled 20 real imports with esbuild and Rollup (lodash, moment, date-fns, dayjs, lucide-react, a barrel file and dynamic imports) and measured what each one shipped, minified and gzipped, plus the rules that decide what gets dropped."
tags: ["frontend", "performance", "bundling", "javascript", "esbuild"]
cover: /blog-images/tree-shaking-bundle-size-measured/cover.png
---

You need a debounce function, so you write `import { debounce } from "lodash"`. Your bundle grows by 74 KB. Your colleague writes `import { debounce } from "lodash-es"` and theirs grows by 3 KB. Same function, same library author, 25 times the size.

The difference is **tree shaking**: the bundler's ability to drop code you import from but never use. It is automatic, invisible and easy to defeat by accident. Every kilobyte it fails to drop is downloaded, parsed and compiled on every page load, which shows up directly in metrics like [LCP](/blog/lcp-what-actually-moves-it) and [INP](/blog/interaction-to-next-paint-inp-fix-slow-clicks) on slower phones.

We measured it instead of guessing. Each test is a one- or two-line file, bundled for the browser and minified, with the output size reported raw and gzipped. The main bundler is esbuild 0.28.2; Rollup 4.70.2 with terser shows up where it behaves differently.

## Terms used in this post

- **Bundler:** a tool that follows your `import` statements and combines your code and its dependencies into a few files for the browser. esbuild, Rollup, webpack, Rspack, Parcel and Turbopack are bundlers.
- **Tree shaking:** removing exports that nothing imports, and modules whose code is never needed. Also called dead-code elimination.
- **ES modules (ESM):** JavaScript's standard `import`/`export` syntax. Bundlers can see exactly what each file exports and imports before running anything, which is what makes tree shaking possible.
- **CommonJS (CJS):** Node's older `require()`/`module.exports` system. Exports are assigned at runtime, so bundlers mostly cannot tell what is unused.
- **Side effect:** code that does something when a module is *loaded*, not when a function is called: writing to `window`, adding an event listener, patching a prototype, injecting CSS.
- **Barrel file:** an `index.js` that re-exports everything from a folder (`export { a } from "./a"; export { b } from "./b"`), so you can import from one place.

## The headline numbers

> **Short answer:** The import style mattered more than the library. Every row below uses one function or one icon, and the bundle ranged from 135 bytes to 910 KB.

| What the file imports | Minified | Gzipped |
|---|---|---|
| `import _ from "lodash"` | 73,854 bytes | 26,901 bytes |
| `import { debounce } from "lodash"` | 73,850 bytes | 26,901 bytes |
| `import debounce from "lodash/debounce"` | 3,528 bytes | 1,662 bytes |
| `import { debounce } from "lodash-es"` | 2,940 bytes | 1,462 bytes |
| `import * as _ from "lodash-es"`, then `_.debounce` | 2,940 bytes | 1,464 bytes |
| `import moment from "moment"` | 63,993 bytes | 20,816 bytes |
| `import { format } from "date-fns"` | 19,668 bytes | 5,733 bytes |
| `import dayjs from "dayjs"` | 7,801 bytes | 3,429 bytes |
| `new Intl.DateTimeFormat() (no import)` | 135 bytes | 139 bytes |
| `import { Search } from "lucide-react"` | 3,712 bytes | 1,842 bytes |
| `import * as icons from "lucide-react"`, then `icons.Search` | 3,722 bytes | 1,848 bytes |
| `import * as icons from "lucide-react"`, then `icons[name]` | 909,623 bytes | 223,572 bytes |

![Bar chart of gzipped bundle size for a single debounce function: lodash default or named import 26.9 KB, lodash/debounce path 1.7 KB, lodash-es 1.5 KB.](/blog-images/tree-shaking-bundle-size-measured/lodash.svg)

The rest of this post explains each group, because the reasons are what you can apply to your own code.

## 1. CommonJS packages do not tree-shake

> **Short answer:** `lodash` is CommonJS, so the bundler includes all of it whether you import one function or the default object. `lodash-es` is the same code as ES modules, and only `debounce` and its helpers were kept.

Both of these produced the same 73.9 KB (26.9 KB gzipped) bundle:

```javascript
import _ from "lodash";             // 73,854 bytes minified
import { debounce } from "lodash";  // 73,850 bytes minified
```

The named import *looks* like it asks for one function, but `lodash` ships a single CommonJS file that builds one big object at runtime. The bundler has no reliable way to know which parts of that object are used, so it keeps the whole thing.

Two fixes, both measured:

- `import debounce from "lodash/debounce"` pulls in only that file and its helpers: 3.5 KB minified (15 files parsed instead of 2). This works for CommonJS packages that publish one file per function.
- `import { debounce } from "lodash-es"`, the ES module build: 2.9 KB minified.

Note the "files parsed" side of that last one: esbuild parsed **641** files from `lodash-es` to produce those 2.9 KB, because it had to read the package's index to find `debounce`. Tree shaking makes the *output* small, not the *work*. Large ES packages still cost build time and dev-server start-up time.

How to tell which kind of package you have: check its `package.json` for a `"module"` field or an `"exports"` map with an `"import"` condition, or for `"type": "module"`. If there is only a `"main"` pointing at a CommonJS file, expect no tree shaking.

## 2. The cheapest library is often no library

> **Short answer:** Formatting one date cost 64 KB with moment, 19.7 KB with date-fns, 7.8 KB with dayjs and 135 bytes with the browser's own `Intl.DateTimeFormat`.

All four files format the same date as "11 Dec 2026":

```javascript
import moment from "moment";
moment("2026-12-11").format("D MMM YYYY");                      // 63,993 bytes

import { format } from "date-fns";
format(new Date("2026-12-11"), "d MMM yyyy");                   // 19,668 bytes

import dayjs from "dayjs";
dayjs("2026-12-11").format("D MMM YYYY");                       // 7,801 bytes

new Intl.DateTimeFormat("en-GB", { day: "numeric", month: "short", year: "numeric" })
  .format(new Date("2026-12-11"));                              // 135 bytes
```

Moment is one large object with every method on it, so it cannot be shaken. date-fns is a set of separate ES modules, so only `format` and what it depends on were kept, but `format` is a big function: it supports every format token and pulls in the default English locale (esbuild read 305 files for it). dayjs is small by design. And `Intl` is built into every modern browser, so it costs only the code that calls it.

The general lesson: before adding a dependency for one feature, check whether the platform already does it. `Intl.DateTimeFormat`, `Intl.NumberFormat`, `Intl.RelativeTimeFormat`, `structuredClone`, `URL` and `fetch` replace a lot of small libraries.

## 3. Namespace imports are fine, dynamic property access is not

> **Short answer:** `import * as icons` and then `icons.Search` was tree-shaken exactly like a named import (3.7 KB). Looking up `icons[name]` with a variable kept every icon in the package: 910 KB.

The three icon tests, using lucide-react 1.89.0 (with React itself left out of the bundle):

```javascript
import { Search } from "lucide-react";              // 3,712 bytes

import * as icons from "lucide-react";
export const Search = icons.Search;                 // 3,722 bytes

import * as icons from "lucide-react";
export const pick = (name) => icons[name];          // 909,623 bytes
```

A namespace import is not the problem; bundlers track which properties you read from it. What breaks tree shaking is a *computed* property like `icons[name]`: the bundler cannot know which icons `name` might be at runtime, so it must keep all of them. This pattern shows up in "icon by name" components, `components[type]` lookup tables and plugin registries.

The fix is to make the list explicit: import the icons you actually use and put them in your own small map.

```javascript
import { Search, Settings, User } from "lucide-react";
const icons = { Search, Settings, User };
export const pick = (name) => icons[name];          // only these three are bundled
```

![Bar chart of gzipped size for lucide-react: a named import and a namespace import with a fixed property are both about 1.8 KB, while looking up an icon by a variable name keeps all of them at 224 KB.](/blog-images/tree-shaking-bundle-size-measured/icons.svg)

## 4. Barrel files and side effects

> **Short answer:** Importing one function from a barrel file also kept every module in the folder that *might* have side effects. Marking the package `"sideEffects": false` brought it back down to just the one function.

We made a small local package with a barrel `index.js` that re-exports three modules:

- `slugify.js`: a pure function. This is the only thing the app imports.
- `analytics.js`: writes to `window` and adds a `load` listener at the top level, then exports `trackPageView`.
- `countries.js`: exports `const countryNames = buildTable()`, a top-level function call that builds a lookup table.

The app file is just:

```javascript
import { slugify } from "my-utils";
export const s = slugify("Hello World");
```

What esbuild produced for four versions of the package:

| Package version | Minified | What was kept |
|---|---|---|
| Plain package | 395 bytes | `slugify`, the analytics set-up, the `buildTable()` call |
| With `/* @__PURE__ */` on `buildTable()` | 271 bytes | `slugify`, the analytics set-up |
| With `"sideEffects": false` | 133 bytes | `slugify` only |
| Importing `my-utils/slugify.js` directly | 133 bytes | `slugify` only |

The plain version kept code the app never asked for: the analytics set-up (which really is a side effect, so keeping it is correct) *and* the `buildTable()` call. esbuild cannot prove that calling a function has no side effects, so it keeps the call and everything it needs.

Two ways to tell the bundler more:

- **`/* @__PURE__ */` before a call** says "if the result is unused, this call can be dropped". It removed `buildTable()`, but the analytics code stayed, because it is not a call the annotation can mark.
- **`"sideEffects": false` in the package's `package.json`** says "no file in this package does anything on import". Now any module you import nothing from can be skipped entirely, and the result matched importing `slugify.js` directly.

Be careful with that flag: it is a promise. If a file really does have a side effect that matters (a CSS import, a polyfill, a `customElements.define`), the bundler will silently drop it. You can list those files instead of using `false`, for example `"sideEffects": ["*.css", "./src/polyfills.js"]`.

**Rollup did better here without help.** With Rollup 4.70.2, the plain package came out at 270 bytes: it analysed `buildTable`, saw that it only builds and returns a local object, and dropped the call on its own. It still kept the analytics code, correctly. Bundlers differ in how hard they look; annotations and the `sideEffects` field work in all of them.

Here is that decision process as a small model you can run. It follows the rules esbuild applied in our tests:

```javascript-run
// Tree shaking in miniature: keep what the entry file imports, then decide
// whether each untouched module can be dropped. A model of the rules esbuild
// followed in our tests, not a real bundler.
const modules = {
  "slugify.js":   { exports: ["slugify"],       topLevel: "none" },
  "analytics.js": { exports: ["trackPageView"], topLevel: "side effect" },  // touches window
  "countries.js": { exports: ["countryNames"],  topLevel: "function call" }, // const x = buildTable()
};

function shake(imported, { sideEffectsFalse = false, pure = false } = {}) {
  const kept = [];
  for (const [file, mod] of Object.entries(modules)) {
    const used = mod.exports.filter((e) => imported.includes(e));
    if (used.length) { kept.push(`${file}: ${used.join(", ")}`); continue; }
    if (sideEffectsFalse) continue;                    // package promised: safe to drop
    if (mod.topLevel === "side effect") kept.push(`${file}: top-level code`);
    if (mod.topLevel === "function call" && !pure) kept.push(`${file}: buildTable() call`);
  }
  return kept;
}

const runs = [
  ["import { slugify } from the barrel", {}],
  ["+ /* @__PURE__ */ on buildTable()", { pure: true }],
  ['+ "sideEffects": false in package.json', { sideEffectsFalse: true }],
];
for (const [label, opts] of runs) {
  console.log(label);
  for (const k of shake(["slugify"], opts)) console.log("   kept " + k);
}
```

Output:

```text
import { slugify } from the barrel
   kept slugify.js: slugify
   kept analytics.js: top-level code
   kept countries.js: buildTable() call
+ /* @__PURE__ */ on buildTable()
   kept slugify.js: slugify
   kept analytics.js: top-level code
+ "sideEffects": false in package.json
   kept slugify.js: slugify
```

![Three bundles from the same barrel import: the plain package keeps slugify, the analytics set-up and the buildTable call; with a pure annotation it keeps slugify and analytics; with sideEffects false it keeps only slugify.](/blog-images/tree-shaking-bundle-size-measured/barrel.svg)

## 5. Lazy loading: a dynamic import can load the whole package

> **Short answer:** Moving date-fns behind `await import("date-fns")` made the first bundle tiny, but esbuild then put *all* of date-fns in the lazy chunk: 72.6 KB instead of 19.7 KB. Importing a small local module lazily, which itself imports only `format`, fixed it.

**Code splitting** means putting code that is not needed right away into a separate file that loads later, usually with a dynamic `import()`. We tried it on an "Export" button that formats a date:

```javascript
// static.js: date-fns in the main bundle
import { format } from "date-fns";
button.addEventListener("click", () => console.log(format(new Date(), "d MMM yyyy")));

// lazy.js: load date-fns on click
button.addEventListener("click", async () => {
  const { format } = await import("date-fns");
  console.log(format(new Date(), "d MMM yyyy"));
});

// lazy-local.js: load our own small module on click
button.addEventListener("click", async () => {
  const { formatDate } = await import("./format-date.js"); // which does: import { format } from "date-fns"
  console.log(formatDate(new Date()));
});
```

| Version | Main bundle (gzip) | Lazy chunk (gzip) |
|---|---|---|
| Static import | 5,756 bytes | none |
| `await import("date-fns")` | 165 bytes | 18,461 bytes |
| `await import("./format-date.js")` | 157 bytes | 5,720 bytes |

All the lazy versions shrank the main bundle to about 160 bytes. But `await import("date-fns")` returns the package's whole namespace object, and esbuild did not tree-shake through it, so the lazy chunk contained every date-fns function: more than three times the static version. Wrapping the import in a local module gave the same small main bundle *and* a lazy chunk the size of the original.

Rollup handled the destructured `const { format } = await import("date-fns")` without the wrapper: its lazy chunk was 19.5 KB. Again, bundlers differ, and the local-module pattern works in all of them.

## How to find out what is in your bundle

Do not guess; every bundler can tell you.

- **esbuild:** build with `--metafile=meta.json` and upload it to the [esbuild bundle analyzer](https://esbuild.github.io/analyze/), or call `esbuild.analyzeMetafile()`.
- **Vite / Rollup:** `rollup-plugin-visualizer` draws a treemap of every module.
- **webpack:** `webpack-bundle-analyzer`.
- **Next.js:** the `@next/bundle-analyzer` package.
- **Before installing:** check the package's `package.json` for ES module entry points and a `sideEffects` field, or bundle a one-line test file like the ones in this post.

Then put a size budget in CI (for example with `size-limit`), so a 74 KB `lodash` import fails a pull request instead of reaching users.

## Common mistakes

- **Importing named exports from a CommonJS package** and assuming they tree-shake. `import { debounce } from "lodash"` kept all 74 KB.
- **Looking up exports by a variable** (`icons[name]`, `components[type]`). It kept the whole icon library: 910 KB.
- **Barrel files over modules with top-level code.** Every untouched module with a side effect or a top-level call stays in.
- **Setting `"sideEffects": false` on a package that imports CSS or polyfills.** The bundler will drop them.
- **`await import("big-package")` for one function.** In esbuild it loaded the whole package lazily. Import a small local wrapper instead.
- **Adding a library for something the platform does.** `Intl.DateTimeFormat` did our date formatting in 135 bytes.

## Cheat sheet

| Question | Answer |
|---|---|
| What is tree shaking? | Dropping exports and modules that nothing uses. |
| What does it need? | ES modules (`import`/`export`). CommonJS packages are kept whole. |
| lodash for one function? | `lodash-es` (2.9 KB) or `lodash/debounce` (3.5 KB), not `lodash` (73.9 KB). |
| Is `import * as x` bad? | No, as long as you read fixed properties (`x.Search`). |
| What defeats it? | Computed access (`x[name]`), top-level side effects, top-level function calls. |
| `/* @__PURE__ */`? | Marks a call as safe to drop if its result is unused. |
| `"sideEffects": false`? | Package-level promise that unused modules can be skipped entirely. |
| Barrel files? | Fine for pure modules; costly when re-exported modules run code on import. |
| Dynamic import of a package? | May bundle the whole package lazily. Wrap it in a small local module. |
| How do I check? | A bundle analyzer, plus a size budget in CI. |
