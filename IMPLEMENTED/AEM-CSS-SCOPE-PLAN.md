# AEM CSS Scope Plan

**Goal:** Keep AEM's CSS on AEM's markup (header, footer, AEM content blocks) and off the Next.js host's own elements. Today it restyles every `h1`, `p`, `a`, `ul`, `button` and `input` on the page (see `../../retail-aem-next-poc/poc-evidence/step4c-style-probe-diffs.txt`).

**Approach:** Wrap AEM's CSS in a CSS `@scope` with a hole cut out for Next-owned content:

```css
@scope (:root, [data-aem]) to ([data-next]) {
  /* AEM's rules */
}
```

- `:root` as a scope root: AEM rules reach the whole page, `html` and `body` included.
- **Every selector also gets `:where(:scope, :scope *)` on its subject** (before any `::before`-style pseudo-element). Without it, `@scope` reads `.x` as `:scope .x`. Then any selector that starts on `<html>` never matches: `html`, `:root`, and AEM's A/B rules like `.ab-test-b #headerSearchMobile` (the clientlibs put `ab-test-*` on `<html>`). The first build missed this. The header showed a second promo bar and stacked icons. `:where` adds no specificity.
- `to ([data-next])`: nothing inside an element marked `data-next` is styled. `<main>` gets the mark.
- `[data-aem]` as a second root: an AEM block that sits *inside* `<main>` is still styled, because it is its own scope root.

Written 2026-11-13. Status: built 2026-11-13 (uncommitted). See "Results" at the end.

## Findings this plan is built on (stage, 2026-11-13)

The head fragment `en.rsResponsiveJSincludes.html` brings in these stylesheets, and the keep list renders four of them:

| Sheet | Size | What's in it | Plan |
| --- | --- | --- | --- |
| `clientlibs-external.min.css` | 5 KB | 1 `@font-face`, 6 `url(../…)` | Scope |
| `clientlibs-responsive.min.css` | 294 KB | 16 `@font-face`, 2 `@keyframes`, 67 `@media`, 208 `url(../…)`, 7 `url(clientlibs-responsive/…)`, `:root{--vars}`, `body{…}`, `html{font-size:16px}` | Scope |
| Head inline `<style>` | <1 KB | `.cc_div` cookie-banner rules | Scope |
| Google Fonts Lato | — | `@font-face` only, no selectors | Leave as-is; it styles nothing |

What this means:

- **You can't put `@scope` around a `<link>`.** Next has to fetch the CSS text on the server and wrap it.
- **Relative `url()`s break once the CSS moves.** All 215 of them are relative to the clientlib folder. They must become root-relative (`/etc.clientlibs/…`) so the existing `next.config.ts` rewrites still serve them.
- **`@font-face` and `@keyframes` are hoisted out of the scope** and stay global. They only define a font or an animation, and they don't style any element.
- **`html{font-size:16px}` is the browser default**, so leaving it global changes no `rem` values.

## Design

### 1. A route handler serves scoped copies of the AEM sheets

`src/app/aem-scoped-css/[...path]/route.ts` with a `GET` handler:

1. Takes the original clientlib path, for example `/aem-scoped-css/etc.clientlibs/settings/…/clientlibs-responsive.min.ACSHASH….css`.
2. Fetches `${AEM_HOST_STAGE}/etc.clientlibs/…` on the server, with the same timeout and Akamai-block checks as `getAemFragment`.
3. Runs the text through `scopeAemCss` (step 2).
4. Returns `text/css` with a long `Cache-Control`. The ACSHASH in the file name changes when the content changes, so the URL never goes stale.
5. Accepts only `etc.clientlibs/` paths ending in `.css`, so it can't be used as an open proxy.

Why a route and not an inline `<style>` in the layout: the browser keeps caching the 294 KB file, and every HTML response stays small.

### 2. `scopeAemCss(css, sheetPath)` does the CSS rewrite

New server-only file `src/lib/aem/scopeAemCss.ts`. A single pass over the CSS text that tracks brace depth, strings and comments. No new dependency.

1. **Rewrite `url()`**: resolve each relative URL against the sheet's own path with `new URL(ref, 'http://x' + sheetPath).pathname`. Leave `data:`, `http(s):` and `//` URLs alone.
2. **Split top-level blocks**: `@font-face`, `@keyframes`, `@-webkit-keyframes`, `@charset` and `@import` go to a "global" list. Everything else (style rules, `@media`, `@supports`) goes to a "scoped" list.
3. **Output**: global blocks first, then `@scope (:root, [data-aem]) to ([data-next]) { …scoped blocks… }`.

The selector lives in one exported constant, `AEM_SCOPE`, so the layout and the CSS agree on it.

### 3. The layout links the scoped copies

`src/app/layout.tsx`, `AemKeptTags`:

- `stylesheet` tags whose href starts with `/etc.clientlibs/` render `<link rel="stylesheet" href="/aem-scoped-css{href}" precedence="aem" />`. Other sheets, like Google Fonts, are unchanged.
- `style` tags (the inline cookie-banner CSS) render `scopeAemCss(tag.css, '/')` inline. They are tiny.
- `<main id="main-content">` gets `data-next`.

### 4. Mark every AEM island inside `<main>`

| Place | Today | Change |
| --- | --- | --- |
| `AemBlock.client.tsx` | `data-aem="content"` | None |
| `tires/[size]/page.tsx` SEO block | plain `<div>` | Add `data-aem="seo"` |
| Layout header/footer | `data-aem="header"` / `"footer"` | None. They sit outside `<main>`, so `:root` already covers them. |

### 5. Give the host its own base styles

`@scope` stops AEM *rules* from matching inside `[data-next]`. But inherited values still flow down from `body`: `font-family: Lato`, `color`, `line-height`, `font-weight`. Add to `globals.css`:

```css
[data-next] {
  color: initial;
  font: initial;
  letter-spacing: initial;
}
```

`initial` means the browser default. After this, host content looks the same as the "AEM CSS off" screenshot. When the host adopts `@tirerack/react-component-library` tokens, they replace this block.

## Out of scope (say so if you want them in)

- **CSS that AEM's JavaScript adds at runtime** (inline `style=""`, injected `<style>` tags). It isn't in the clientlib files. Inline `style=""` only lands on AEM's own elements anyway.
- **Whole AEM pages** at `/aem/[...path]`. They ship their own `<html>`, so they don't share a page with Next content.
- **Prod-dispatcher sheets.** The head fragment always comes from stage. If a prod head is ever needed, the route can choose the host the same way `aemSources.ts` does.

## Browser support

`@scope` works in Chrome/Edge 118+, Safari 17.4+ and Firefox 146+. That's fine for the POC. An older browser drops the whole `@scope` block, so AEM styles would be missing. If that's a concern for production, use cascade layers as the fallback (the other option from the chat).

## File map

| Action | File |
| --- | --- |
| Create | `src/lib/aem/scopeAemCss.ts` |
| Create | `src/app/aem-scoped-css/[...path]/route.ts` |
| Modify | `src/app/layout.tsx` (link scoped sheets, `data-next` on `<main>`) |
| Modify | `src/app/globals.css` (host base reset) |
| Modify | `src/app/tires/[size]/page.tsx` (`data-aem="seo"`) |
| Untouched | `keepList.ts`, `extractScripts.ts`, `AemBlock.client.tsx`, `next.config.ts` (CSP already allows `'self'` styles) |

## Verification

You start `npm run dev`. Agents don't start dev servers. Then, with Playwright at 1280 px:

1. **`/style-probe`**: computed styles of `h1`, `p`, `a`, `ul`, `button`, `input` and `table` match the "OFF" column in `step4c-style-probe-diffs.txt`. Screenshot: `poc-evidence/scope-style-probe-1280-localhost.png`.
2. **Header and footer** on `/` look the same as `step5-header-1280-localhost.png`, with fonts, icons and background images loading. The network tab shows no 404s for `url()` assets.
3. **`/suspension/lowering`** (an AemBlock inside `<main>`) still has AEM styling.
4. **`/tires/[size]`**: the SEO block still has AEM styling.
5. `npx prettier`, ESLint and `npx tsc --noEmit` pass on the touched files.

## Side note (not part of this plan)

`.env` and `.env.local` set `AEM_HOST`, but the code reads `AEM_HOST_STAGE` and `AEM_HOST_PROD` (as `.env.example` shows). If the app can't reach AEM locally, that's why.

## Results (2026-11-13, localhost:3000, Chromium 1280 px)

| Check | Result |
| --- | --- |
| `/style-probe` host elements | Match the "OFF" column exactly: `h1` Times, no uppercase, `21.44px` margin; `ul` disc bullets with 40px padding; native `button` and `input`. |
| Header and footer | Look the same as with the unscoped sheets (compared side by side in the browser). |
| Rules kept | The browser parsed every rule: 2,756 of 2,756 (responsive) and 40 of 40 (external). |
| `url()` assets | All rewritten to root-relative paths. No new failed requests. (`/images/trans.gif` and the resellerratings seal fail with or without this change.) |
| `/tires/225-45-17` | The host `h1` is Times, and the AEM SEO block (`data-aem="seo"`) is Lato with teal links. |
| `/suspension/lowering` | Not checked: AEM returns 404 for that fragment right now (unrelated). |
| ESLint, `tsc --noEmit` | Pass. The one `no-sync-scripts` error in `layout.tsx` was there before this change. |

Screenshots: `../../retail-aem-next-poc/.playwright-mcp/scope-*.png`.

**Fixed after first review:** an AEM island inside `<main>` was inheriting the host's reset color and font. The SEO text was black with tight lines, not AEM's `rgb(60, 56, 55)` at `22.4px`, because those came from AEM's `body` rule. `globals.css` now gives `[data-next] [data-aem]` the same base as AEM's `body` rule, using AEM's own `:root` variables. Checked: the SEO `p` is Lato, `rgb(60, 56, 55)`, `22.4px`.

**Open question:** host-owned headings, like the `/tires/[size]` `h1`, are plain now. Before this change they picked up AEM's uppercase Lato.
