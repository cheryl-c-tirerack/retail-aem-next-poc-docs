# AEM prod re-scan (2026-12-02)

Checked whether recent AEM work on prod (mostly AEM Core Components) changes how this POC pulls in AEM.
Run on VPN against the internal prod dispatcher (`http://dispatchers-int.tirerack.com`) and stage
(`http://dispatcher.stage.tirerack.net`). Raw output was kept in the session scratchpad and not saved.

## What was checked

- Every AEM piece the POC uses (header, footer, head includes, SEO blurb, lowering block, welcome
  modal, wheels page, sitemap) on prod and stage.
- All 203 pages in prod's `en.sitemap.xml`, fetched from the prod dispatcher (all returned 200), with
  their `cmp-*` classes, component types and clientlibs counted.
- `.model.json` (Sling Model Exporter) on stage, prod and the public site.

## Results

### No change: header, footer, head includes, SEO blurb, sitemap (Types 1, 2, 3, 6)

- Same selectors, same structure. Header and footer differences are only authored menu links.
- `en.rsResponsiveJSincludes.html` has the same tags as before. Every rule in `src/lib/aem/keepList.ts`
  still matches.
- Header and footer still have no `cmp-*` markup.

### Broken: the lowering block on prod (Type 4)

The block's node was renamed on prod:

| Path under `en/parts/suspension/_jcr_content/root/container/` | Prod | Stage |
| --- | --- | --- |
| `lookatlowering.html` (what `src/app/suspension/lowering/page.tsx` asks for) | 404 | 200 |
| `lookatlowering_copy.html` | 200 (same 12 KB block) | 404 |

`.env.local` sets `AEM_HOST_STAGE` to the prod dispatcher, so locally this page is broken today.
Lesson: component-by-path URLs break when authors rename or copy a node. Prefer finding the block by
its type (`tirerack/components/lookatlowering`) in the page's `.model.json`, rather than hard-coding
the node name.

### Core Components are now everywhere on prod

- All 203 sitemap pages use Core Components. Counts of pages using each: container 203,
  experiencefragment 196, title 137, text 129, separator 116, image 115, button 83, teaser 72,
  hero 72, **accordion 53**, **carousel 36**, list 2.
- Components are Tire Rack proxies (`tirerack/components/*`) over Core. Image is
  `core/wcm/components/image/v3/image`.
- On full pages, the header and footer are **experience fragments**
  (`cmp-experiencefragment--header` / `--footer`) at
  `/content/experience-fragments/tirerack/desktop/en/{header,footer}/master`. Both answer 200 on the
  prod dispatcher as `.html` and `.model.json`.
- 196 pages turn on the Adobe Client Data Layer (`adobeDataLayer`, `data-cmp-data-layer`).

### Core Component JS/CSS is NOT in the head includes

Accordion, carousel, tabs and lazy images need `CQ.CoreComponents` JS. That ships in
`/etc.clientlibs/tirerack/clientlibs/clientlib-base.min.*.js` (plus `clientlib-dependencies` and
`core/.../container.min.js`). Full AEM pages load these. `en.rsResponsiveJSincludes.html` does not.

So any Core Component block dropped into a Next page (Type 4) would render but not work: accordions
would not open, carousels would not move, and lazy images would stay blank. Its styles in
`clientlib-base.min.*.css` (about 300 KB) are also missing.

### `.model.json` works on internal dispatchers

| Host | `en/wheels.model.json` |
| --- | --- |
| Prod internal | 200 JSON |
| Stage | 200 JSON |
| Public `www.tirerack.com` | 200 but an HTML page, not JSON (blocked) |

`REFERENCE/AEM-FINDINGS.md` recorded a 404, but that was only tried on the public site. The JSON has every
component's `:type`, text, links and image paths (Core's exporter format). This opens a headless path:
render AEM content as our own React components instead of injecting AEM's HTML, CSS and JS.

### Small finds

- Clientlib hashes differ per env (e.g. `clientlibs-responsive.min.css` is `ACSHASH9473…` on prod,
  `ACSHASH3030…` on stage). Each 404s on the other host. `src/app/aem-scoped-css/[...path]/route.ts`
  always fetches from the stage host, so a prod page sent through the app shell would get a 502 for its
  CSS. Hidden today because `.env.local` points both hosts at prod.

## What this means for the POC

| Area | Change needed? |
| --- | --- |
| Header / footer / head / SEO / sitemap | None |
| Wheels page (Type 5 pass-through) | None. It brings its own Core clientlibs |
| Lowering block | Yes. Path renamed on prod (see above) |
| New Core Component blocks in Next pages | Yes, if wanted. Load `clientlib-base` (+ dependencies) JS, and add its CSS to the `@scope` set |
| Scoped CSS route | Small fix: pick stage or prod host per request, not always stage |
| Long-term approach | Option, not required: use `.model.json` and render Core Components in React |
