# AEM model.json spike plan

Status: built 2026-12-02 (not committed yet). Results at the end. Follows `DEPRECATED/AEM-PROD-RESCAN-2026-12-02.md`.

**Goal:** fix the two bugs the re-scan found, then show that a Next page can render AEM Core
Component content from `.model.json` as our own React, with no `clientlib-base` JS or CSS.

**Not the goal:** pixel parity with tirerack.com, or replacing the HTML approach for header/footer.

## Part A — fixes

### A1. Lowering block: find it by type, not by node name

Prod renamed the node to `lookatlowering_copy`; stage still has `lookatlowering`. Hard-coding either
name breaks one env. Instead:

1. Fetch `en/parts/suspension.model.json`.
2. Walk `:items` for the first node with `:type` = `tirerack/components/lookatlowering`.
3. Build its HTML path from the tree path: `en/parts/suspension/_jcr_content/root/container/<node>.html`.
4. Render it with the existing `AemContent` (unchanged).

Code: new `findComponentPath(model, type)` in `src/lib/aem/aemModel.ts` (see B1);
`src/app/suspension/lowering/page.tsx` calls it.

### A2. Scoped CSS route picks the right host

Clientlib hashes differ per env, and each 404s on the other host. The route always uses stage.

- URL gets the env in it: `/aem-scoped-css/{stage|prod}/etc.clientlibs/...css`.
- `layout.tsx` `scopedHref` adds the env of the head fragment (`aemEnvFor('en.rsResponsiveJSincludes.html')`).
- Route validates the env segment, then uses `aemHostFor(env)`.

## Part B — model.json spike

### B1. Fetch the JSON: `src/lib/aem/aemModel.ts` (server-only)

- `getAemModel(pagePath)` → `{ ok: true, model } | { ok: false, status, path }`, same host pick,
  timeout, revalidate and Akamai-block check as `getAemFragment`. Move the shared bits (host, timeout,
  logging) into one helper so the two don't drift.
- Check the response is `application/json`. The public site answers with HTML and a 200.
- Types: `AemNode = { ':type': string; ':items'?: Record<string, AemNode>; ':itemsOrder'?: string[] }`
  plus narrow types and `is` guards for each known component. No `any`; unknown fields are `unknown`.
- `findComponentPath(model, type)` for A1.
- `aemAssetUrl(path, env)`: prod image paths get the `/aem-prod` prefix (reuse `routeAssetsToProd`'s rule).

### B2. Render it: `src/lib/aem/model/`

A server `AemModelRenderer` walks `:itemsOrder` and maps `:type` to a component:

| `:type` (Tire Rack proxy over Core) | Render | Notes |
| --- | --- | --- |
| `tirerack/components/container` | `<div>` with children | Keep AEM grid classes off; simple flex/stack |
| `tirerack/components/title` | `h1`–`h6` from `type` | |
| `tirerack/components/text` | rich text island | Authored HTML, so `dangerouslySetInnerHTML` inside `data-aem` so AEM text styles (`redBullet`) still apply |
| `tirerack/components/separator` | `<hr>` | |
| `tirerack/components/button` | `<a>` | |
| `tirerack/components/teaser` | card: image, title, description, CTA links | `appliedCssClassNames` read for variant (card / featured) |
| `core/.../image/v3/image`, image | `<img loading="lazy">` | Plain `img`: AEM renditions come through the proxy; `next/image` would need remote config. Noted as follow-up |
| `tirerack/components/accordion` | **client** `Accordion` | `<button aria-expanded aria-controls>` + region; honors `singleExpansion`, `expandedItems`, `headingElement`; panel title from `cq:panelTitle` |
| `tirerack/components/experiencefragment` | skip | Our shell already renders header/footer |
| anything else | HTML island fallback | Fetch `<page>/_jcr_content/<node>.html` and render with `AemContent`. In dev, also log the unknown type so we can count them |

New files: `AemModelRenderer.tsx`, `Accordion.client.tsx`, `Teaser.tsx`, `RichText.tsx`,
`aemModel.module.css`. Dual exports, single quotes, import order per fed-standards.

### B3. Spike route: `src/app/json/[...path]/page.tsx`

`/json/about/road-hazard-protection` renders `en/about/road-hazard-protection.model.json` inside our
normal shell (AEM header/footer from the layout). Test pages:

- `about/road-hazard-protection`: accordion + rich text (the Core JS case)
- `wheels`: teasers, titles, images, separators, containers

Pick stage vs prod per page with the existing `PROD_PATHS`.

### Before coding

Per `AGENTS.md`, read the Next 16 docs in `node_modules/next/dist/docs/` for dynamic route params and
`fetch` caching, since this version differs from older Next.

## File map

| Create | Modify | Untouched |
| --- | --- | --- |
| `src/lib/aem/aemModel.ts` | `src/app/suspension/lowering/page.tsx` | header/footer/head flow |
| `src/lib/aem/model/AemModelRenderer.tsx` | `src/app/aem-scoped-css/[...path]/route.ts` | `keepList.ts`, `extractScripts.ts` |
| `src/lib/aem/model/Accordion.client.tsx` | `src/app/layout.tsx` (`scopedHref` only) | `/aem/[...path]` pass-through |
| `src/lib/aem/model/Teaser.tsx` | `src/lib/aem/getAemFragment.ts` (share host/timeout helper) | |
| `src/lib/aem/model/RichText.tsx` | `README.md` (new URLs) | |
| `src/lib/aem/model/aemModel.module.css` | | |
| `src/app/json/[...path]/page.tsx` | | |

## Commits

1. `fix(poc): find the lowering block by component type via model.json` (adds `aemModel.ts` fetch + finder)
2. `fix(poc): load scoped AEM CSS from the same env as the page`
3. `feat(poc): render AEM Core Component pages from model.json (spike)`

Each builds and lints alone.

## How we check it

There is no test runner in this repo, so:

- `npm run lint` and `npm run build` pass after each commit.
- `curl` / browser: `/suspension/lowering` shows the block with `.env.local` on prod, and with stage.
- `/json/about/road-hazard-protection`: accordion opens and closes by mouse and keyboard (Enter/Space),
  `aria-expanded` flips, no `clientlib-base` request in the Network tab.
- `/json/wheels`: teasers show images (from `/aem-prod/...`), CTAs link right.
- Screenshot both next to the real `/aem/en/wheels` pass-through for the report.
- Write results into this doc: what rendered, which types fell back to HTML, and the call on JSON vs HTML.

## Risks

- Rich text is still authored HTML, so the text island still needs AEM's text CSS.
- Custom Tire Rack components (`heroTeaser`, `promotionCarousel`, `childTeaser`, …) are not Core and
  will hit the HTML fallback, which may need their own clientlibs. The spike will count them.
- The JSON shape is AEM's exporter output and can change when AEM upgrades. Narrow types and guards
  keep a bad node from crashing the page (it falls back).

## Results (2026-12-02)

Run with `next dev` on VPN, with `.env.local` pointing both hosts at the prod dispatcher. Checked with
curl and Playwright.

| Check | Result |
| --- | --- |
| `tsc --noEmit` | Pass |
| `eslint src/lib/aem src/app` | 1 error, and it was already there: sync `<script>` in `layout.tsx` (on purpose, for AEM script order) |
| `/suspension/lowering` | 200. Block found by type as `lookatlowering_copy` on prod |
| Scoped CSS | `/aem-scoped-css/stage/etc.clientlibs/...` returns 200 |
| `/json/about/road-hazard-protection` | 200. 8 accordion items. Enter opens, Space closes, `aria-expanded` and `hidden` flip. **No `clientlib-base` request** |
| `/json/wheels` | 200. 5 teasers, 83 images, 0 broken. Prod images load from `/aem-prod/...` |
| `/json/nope-xyz` | 404 |

Screenshot: `../../retail-aem-next-poc/poc-evidence/json-wheels.png`.

### What fell back to AEM HTML

Across the two pages: `heroTeaser` ×2, `linkList` ×2, `htmlMarkup`, `promotionCarousel`, `video`,
`childTeaser`, `testimonialRow`. All are custom Tire Rack components, not Core. The page-level
`cq:featuredimage` node is now skipped (it is the share image, not body content).

Some fallbacks call Java endpoints we don't serve, so they 404, the same as on the `/aem/en/wheels`
pass-through: `includes/Components/comments.jsp`, `includes/Components/promos.jsp`,
`rest/v1/videoLookUp/id/312`.

### Things found

- **Some links come back as raw JCR paths.** A wheels teaser CTA is `/content/tirerack/desktop/en/shipping.html`,
  not `/shipping`. AEM's link rewriting doesn't fully run in the exporter. A real build needs a
  link mapper (strip `/content/tirerack/desktop/en`, drop `.html`).
- Core Image v3 exports no `src` by itself (only `id`, `lazyEnabled`). Teasers give `imagePath`, which works.
- Looks: our CSS is a simple stand-in, not a match for tirerack.com.

### Call

JSON works well for Core Components: accordion, teaser, title, text, button, separator and container
all render without AEM's JS. The blocker for going all-JSON is Tire Rack's custom components (about
half of what the wheels page uses). Each needs a React version, or it stays an HTML island. A hybrid
(JSON for Core, HTML for custom) works today.
