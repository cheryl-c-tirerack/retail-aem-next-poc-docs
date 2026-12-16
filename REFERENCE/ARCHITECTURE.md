# Retail AEM + Next.js POC — Architecture

How AEM content reaches this Next.js app, where each piece comes from (stage vs prod), how it is
fetched (content type + server/client), and the Java functions still needed for each section to
fully work.

> Audience: engineers working on this POC and the AEM/Java migration.

## At a glance

Every AEM piece the app uses. The numbers link to the type sections in [section 3](#3-aem-content-sorted-by-type).

| Component | Type | Core cmp? |
| --- | --- | --- |
| Header | [1 — Experience fragment in app shell](#type-1--experience-fragments-rendered-in-the-app-shell) | No (custom) |
| Footer | [1 — Experience fragment in app shell](#type-1--experience-fragments-rendered-in-the-app-shell) | No (custom) |
| Head libs / JS includes | [2 — Head / JS includes](#type-2--head--js-includes) | No |
| Tire SEO blurb | [3 — SEO content fragment](#type-3--seo-content-fragment) | No (custom) |
| "A Look at Lowering" | [4 — Content block](#type-4--content-blocks-the-tirerackcqresource-pattern) | No (custom) |
| Welcome modal | [4 — Content block](#type-4--content-blocks-the-tirerackcqresource-pattern) | Barely (Container only) |
| Wheels landing page | [5 — Whole AEM page (proxy)](#type-5--whole-aem-pages-pass-through-proxy) | **Yes** |
| Sitemap | [6 — XML](#type-6--xml) | No |
| Clientlibs / designs / DAM | [7 — Clientlib JS/CSS assets](#type-7--clientlib-jscss-assets) | N/A |
| Tomcat images | [7 — Clientlib JS/CSS assets](#type-7--clientlib-jscss-assets) | N/A |
| Any AEM page body, as React (spike) | [8 — Page model JSON rendered as React](#type-8--page-model-json-rendered-as-react-modeljson) | **Yes** for the React parts; custom types fall back to HTML |

**Two ways to render a page.** Types 1–5 place HTML that AEM already rendered. Type 8 reads the
page's data (`.model.json`) and draws it with our own React, asking AEM for HTML only for the
components we have not built yet. Type 8 is the path chosen for the future
(`IMPLEMENTED/AEM-AUTHORING-OPTIONS.md`, `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`).

---

## 1. The one way in: `getAemFragment`

Every piece of AEM content is pulled the same way the legacy Java app pulls it — the Java
`CQServiceHandlerImpl.invokeCQ(url)` is reimplemented as `src/lib/aem/getAemFragment.ts`.

- It is **server-only** (`import 'server-only'`). AEM is never fetched from the browser.
- Base host is `AEM_HOST_STAGE` or `AEM_HOST_PROD`, picked per path (the Java `TRUtil.getCQHostName()`).
- Base content root is `/content/tirerack/desktop/`.
- It handles timeouts, non-200s, and the Akamai block page, returning a typed result.

`getAemModel(pagePath)` in `src/lib/aem/aemModel.ts` is its JSON twin. It uses the same host,
timeout and error helper (`fetchAemText`), asks for `<page>.model.json`, and also checks that the
answer really is JSON (the public site sends back an HTML page with a 200).

So the browser only ever talks to **our** Next server; our server talks to AEM. This is required:
public `www.tirerack.com` blocks server-side fetches (Akamai), so AEM must be read from an internal
dispatcher over VPN.

---

## 2. Source environment: stage vs prod

| Setting | Value | In use? |
| --- | --- | --- |
| `AEM_HOST_STAGE` (stage dispatcher) | `http://dispatcher.stage.tirerack.net` | ✅ Default for every page and fragment |
| `AEM_HOST_PROD` (prod dispatcher, internal) | `http://dispatchers-int.tirerack.com` | ✅ Only for paths listed in `PROD_PATHS` (today: `en/wheels.html`) |
| Public site | `https://www.tirerack.com` | ❌ Never used server-side — Akamai blocks it |

**Content comes from stage unless its path is in `PROD_PATHS`** in `src/lib/aem/aemSources.ts`.
`getAemFragment` picks the host per path. For prod HTML it also moves root-relative asset paths
(`/etc.clientlibs`, `/etc/designs`, `/content/dam`, `/content/tirerack`) under `/aem-prod/...`, and
`next.config.ts` proxies `/aem-prod/...` to the prod dispatcher. So a prod page's images, CSS and
JS come from prod too. Asset URLs that AEM JavaScript builds at runtime are not rewritten and still
go to stage.

### Prod-only pages still out of reach

The prod host (`dispatchers-int.tirerack.com`, from the Java `getCQHostName()` fallback) serves
ordinary AEM pages/fragments (e.g. `en/wheels.html`), but the specific prod-only pages we wanted —
`whytirerack` test-track block, `wheels/by-brand`, `customer-support/sales-form`, `google` — return
**404/403 on the internal prod dispatcher** at their `/content/...` paths. They only render through
the full public `www` stack, which blocks our server-side fetches. So they are **out of scope**:
not fetchable server-side from an internal dispatcher as-is. Pursue later only with the correct
internal path/host for those pages.

---

## 3. AEM content, sorted by type

Columns: **Type** = what kind of AEM content it is · **Fetch** = how we get it · **Side** = server
or client · **Source** = which env (all stage today) · **Core cmp?** = whether the HTML is built from
AEM Core Components.

**How "Core cmp?" was checked** (2026-11-30, on VPN): fetched each path and counted `cmp-*` class
names, which Core Components always emit. Only the wheels page is really built from them. The
header and footer are called "experience fragments" here, but their HTML has no `cmp-*` markup, so
they are custom Tire Rack components.

### Type 1 — Experience fragments rendered in the app shell
Authored AEM blocks wrapped inside our own `<header>`/`<main>`/`<footer>` layout.

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Header | `en.headerResponsive.html` | `getAemFragment` → `parseFragment` → `dangerouslySetInnerHTML` | Server | Stage | No (custom) | `src/app/layout.tsx` |
| Footer | `en.footerResponsive.html` | same | Server | Stage | No (custom) | `src/app/layout.tsx` |

### Type 2 — Head / JS includes
AEM's clientlib `<link>`/`<script>` set, injected into `<head>` in source order (keep-list filtered).

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Head libs / JS includes | `en.rsResponsiveJSincludes.html` | `getAemFragment` → `parseFragment('head')` → kept tags | Server fetch; **tags execute client-side** | Stage | No (just `<link>`/`<script>` tags) | `src/app/layout.tsx` |

### Type 3 — SEO content fragment
Per-tire-size marketing copy.

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Tire SEO blurb | `en.seocontent.<w>.<r>.<d>.html` | `getAemFragment(seoContentPath())` | Server | Stage | No (custom) | `src/app/tires/[size]/page.tsx` |

### Type 4 — Content blocks (the `<tirerack:CQResource>` pattern)
Authored AEM blocks dropped into an otherwise-app page.

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| "A Look at Lowering" | `en/parts/suspension/_jcr_content/root/container/<node>.html` | `getAemModel('en/parts/suspension')` → `findComponentPath` by type `tirerack/components/lookatlowering` → `getAemFragment` via `AemContent` | Server | Stage (prod also works) | No (custom) | `src/app/suspension/lowering/page.tsx` + `src/lib/aem/AemContent.tsx` |
| Welcome modal | `en/welcome-modal.html` | `getAemFragment` via `AemContent` | Server | Stage | Barely: a core Container around custom content | `src/app/welcome-modal/page.tsx` |

The lowering block's node name differs per env (prod renamed it `lookatlowering_copy` on
2026-12-02), so the page looks it up by component type in `model.json` instead of hard-coding the
name. See `DEPRECATED/AEM-PROD-RESCAN-2026-12-02.md`.

### Type 5 — Whole AEM pages (pass-through proxy)
Complete AEM documents that ship their own `<html>`/`<head>`/header/footer — returned as-is, NOT
wrapped in our shell.

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Wheels landing | `en/wheels.html` (via `/aem/en/wheels`) | `getAemFragment` → raw `Response` | Server | Prod | **Yes**: Teaser, Separator, Container, Title, Image | `src/app/aem/[...path]/route.ts` |

### Type 6 — XML
| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Sitemap | `en.sitemap.xml` (via `/sitemap.xml`) | `getAemFragment` → raw XML `Response` | Server | Stage | No (XML) | `src/app/sitemap.xml/route.ts` |

### Type 7 — Clientlib JS/CSS assets
Referenced by the fragments above; the **browser** loads them. Proxied to AEM so same-origin URLs
resolve.

| Piece | Path prefix | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Clientlibs / designs / DAM | `/etc.clientlibs/*`, `/etc/designs/*`, `/content/dam/*` | `next.config` rewrite → AEM | **Client** (browser requests, our server proxies) | Stage | N/A (assets; core component JS/CSS rides along) | `next.config.ts` |
| Tomcat images | `/images/*` | `next.config` redirect → `https://static.vordn.com/images/*` | **Client** (browser redirect) | static.vordn.com | N/A | `next.config.ts` |

### Type 8 — Page model JSON rendered as React (`.model.json`)
A spike, built 2026-12-02 (`IMPLEMENTED/AEM-MODEL-JSON-SPIKE-PLAN.md`). Next reads the page's data
from AEM's Sling Model Exporter and renders the body inside our app shell. No `clientlib-base` JS
or CSS is needed for the React parts.

| Piece | AEM path | Fetch | Side | Source | Core cmp? | Code |
| --- | --- | --- | --- | --- | --- | --- |
| Any page body (`/json/<path>`, e.g. `/json/wheels`, `/json/about/road-hazard-protection`) | `en/<path>.model.json` | `getAemModel` → `AemModelRenderer` walks `:items` in `:itemsOrder` | Server (accordion is a client component) | Per `PROD_PATHS` (checked as `en/<path>.html`), so `/json/wheels` is prod | **Yes** | `src/app/json/[...path]/page.tsx`, `src/lib/aem/aemModel.ts`, `src/lib/aem/model/` |

**How each node is drawn**, by its `:type`:

| What | Component types | Rendered by |
| --- | --- | --- |
| **React** | `tirerack/components/` `container`, `title`, `text`, `separator`, `button`, `teaser`, `image`, `accordion`; `core/wcm/components/image/v3/image` | Our React in `src/lib/aem/model/` (`Teaser.tsx`, `RichText.tsx`, `Accordion.client.tsx`) |
| **Skipped** | `experiencefragment`, `header`, `footer` | Nothing. The app shell already renders them (Type 1) |
| **HTML island** (anything else) | e.g. `heroTeaser`, `promotionCarousel`, `childTeaser`, `testimonialRow`, `video`, `linkList`, `htmlMarkup` | `HtmlFallback` asks AEM for that one node's HTML (`<page>/_jcr_content/<node path>.html`) and places it with `AemContent`, the same as Type 4 |

Known gaps (from the spike results):
- **Links can come back as raw JCR paths** (`/content/tirerack/desktop/en/shipping.html`, not
  `/shipping`). A real build needs a link mapper.
- **Rich text is still authored HTML**, so it still needs AEM's text CSS.
- **Islands that call Java still 404** (`comments.jsp`, `promos.jsp`, `videoLookUp`), the same as on
  the Type 5 pass-through.
- **Looks are a stand-in.** `aemModel.module.css` does not match tirerack.com yet.
- **The JSON shape is AEM's**, and can change when AEM upgrades. Narrow guards make a bad node fall
  back instead of crashing the page.

Which of the site's 41 component types should become React next is in
`IMPLEMENTED/AEM-COMPONENT-INVENTORY.md`.

### Notable client-side behavior that rides along
- **Sticky-on-scroll-up header**: AEM's `headerScroll()` in `clientlibs-responsive.min.js`. Runs
  **client-side**; no migration needed because we load that clientlib (Type 7).
- **Header height spacer**: `src/app/HeaderSpacer.client.tsx` measures the live header client-side
  so `<main>` clears the fixed header.

### Adobe Target (A/B testing)
Checked 2026-11-30 on VPN by fetching each piece and its clientlibs.

| Piece | Target loads? | Why |
| --- | --- | --- |
| Wheels landing (Type 5) | **Loads, but blocked** | The page is passed through as-is and loads `clientlibs-analytics.min.js`, which bundles `at.js` (`clientCode: "tirerack"`, `pageLoadEnabled: true`, global mbox `target-global-mbox`). Our CSP blocks its calls, so no test runs. See below. |
| Header, footer, SEO blurb, content blocks, welcome modal, model.json pages (Types 1–4, 8) | **No** | `clientlibs-analytics` is not on the keep list (`src/lib/aem/keepList.ts`), so `at.js` never loads on app-shell pages. |

**Our CSP blocks Target (seen in the browser, 2026-11-30).** Loading `localhost:3000/aem/en/wheels` in
Chrome, the CSP from `next.config.ts` (`connect-src 'self'`) blocked:
- Target's delivery call: `tirerack.tt.omtrdc.net/rest/v1/delivery` → no A/B test can run.
- Adobe visitor ID calls: `dpm.demdex.net`, `tirerack.d1.sc.omtrdc.net/id`.
- Adobe Analytics beacons: `tirerack.d1.sc.omtrdc.net/b/ss/…` (blocked by `img-src`).

To let Target run, add `https://tirerack.tt.omtrdc.net` (and the Adobe ID/Analytics hosts) to
`connect-src` / `img-src`, or skip the CSP on `/aem/*`. Not done yet.

Who does what in a Target test: AEM only ships `at.js` in its clientlib. The test is set up and
decided in Adobe Target (a separate Adobe cloud service). `at.js` in the browser asks Target which
version to show, then swaps the content on the page.

Notes:
- **Old mbox calls are dead code.** `mboxDefine('mboxPN8240')` in `clientlibs-responsive.min.js` and `mboxPN4918` in `wheels.html` are both commented out.
- **Live activities are not visible from code.** Whether a test is running is set in the Target admin UI. Someone with Target access has to check.
- **URL mismatch (not tested).** We serve wheels at `/aem/en/wheels`, not `/wheels`. A Target activity scoped to the real `/wheels` URL may not fire on ours.
- **Legacy Java also uses Target, server side.** `retail_desktop/classes/com/tirerack/adobetarget/TargetService.java`, used by about 20 JSPs (tire search, order pages, landing). Outside the AEM pieces, but needed when those pages migrate.

---

## 4. Java functions still needed for each section to fully work

The AEM markup renders, but several sections call Java endpoints for data/behavior. Status reflects
the Phase 1 work in `PLANNED/JAVA-CONTRACT-PLAN.md`.

### Header
| Java function | What it did | POC status |
| --- | --- | --- |
| `register/LoginServlet` (validateLogin) | Sign in, returns `<loginStatus>` XML | **Stub** — flips a cookie, no real auth call |
| `rest/v1/UserProfileService/getUser` | Signed-in name / guest state (JSONP) | Stub — reads session, placeholder name |
| `rest/v1/cartService/getCartDetails` | Cart badge count (JSONP) | Stub — returns `0` (no cart service exists) |
| `includes/Components/querySuggestions.jsp` | Search box suggestions (`KeywordSearch.getQuerySuggestions`) | Partial — static category list; top-searches/brands need backend |
| `includes/Components/getTireBrands.jsp` | Brand match on Enter (`TRUtil.getBrands`) | Stub `[]` — needs `service-catalog-tire` or a data snapshot |
| `includes/Components/getTireSizes.jsp` | Size match on Enter (`TireUtil.getAllAvailableTireSizes`) | Stub `[]` — needs tire-size endpoint or snapshot |
| `includes/Components/getTireMakeModels.jsp` | Make/Model match on Enter (`TireUtil.getMakesAndModels`) | Stub `[]` — needs make/models endpoint or snapshot |

### Footer
| Java function | What it did | POC status |
| --- | --- | --- |
| `mail/emailsignup_popup.jsp` | Newsletter signup (`newsLetterSignUp`) | Not migrated — footer email form has no backend |
| `phoneNumber` global | JSP sets the footer phone number | Not migrated — phone shows blank (`phoneNumber is not defined`) |

### Content blocks / SEO (Types 3, 4)
| Need | What it is | POC status |
| --- | --- | --- |
| `/scripts/TR.js` | Legacy shared Tomcat utility defining `changeTRTabs()` for the block's tab arrows | ✅ Served from `public/scripts/TR.js` (copied from retail_desktop) |
| Block scripts must execute | Inline `vehicles` data + component clientlib (`clientlib-lookatlowering.min.js`) bind the thumbnail carousel; `dangerouslySetInnerHTML` does not run `<script>`s, and a hydration mismatch would make React discard the DOM the block bound to | ✅ `AemBlock.client.tsx` renders an empty div (no SSR mismatch), then in an effect injects the HTML and re-creates each `<script>` so it runs |
| SEO blurb | Self-contained copy | ✅ Works as-is (plain server `dangerouslySetInnerHTML`; no scripts) |

Note: interactive content blocks are rendered **client-side** (`AemBlock.client.tsx`), so they are
not in the SSR HTML and work on client-side navigation. The self-contained SEO blurb stays server-
rendered.

### Whole AEM pages (Type 5)
| Java function | What it did | POC status |
| --- | --- | --- |
| In-page links/redirects (`a.jsp`, search, cart) | The wheels page links to Java-rendered pages | Not migrated — those target pages are later phases |
| `ProcessFormServlet` | Handles `sales-form` POST | Out of scope (sales-form itself not reachable server-side) |
| `VideoService.java` (`/rest/v1/videoLookUp/id/{id}`) | Returns a video's title, length, image and AMP fragment URL | Not migrated — the in-page video iframe stays empty |
| `videos/amp/player.jsp` | The Bitmovin/AMP media player the video iframe loads; needs a Bitmovin license key from `VaultService.getKey("amp.license-key")` plus `scripts/amp_helper.js`, `video.css` | Not migrated — licensed player + Vault secret, a backend job |

### Core plumbing (already migrated)
| Java function | Replacement |
| --- | --- |
| `CQServiceHandlerImpl.invokeCQ(url)` | `src/lib/aem/getAemFragment.ts` |
| `TRUtil.getCQHostName()` | `AEM_HOST` env var |
| JSTL tags `header` / `footer` / `javascript` / `seocontenttsr` / `CQResource` | `layout.tsx`, `AemContent`, per-page fetches |

---

## 5. Summary

- **One fetch path**, server-side only, from the **stage** dispatcher.
- AEM content falls into 8 types (1–8); content is fetched server-side, while clientlibs, images,
  and the sticky header run client-side.
- Two ways to render: place AEM's finished HTML (Types 1–5), or read `.model.json` and render React with
  HTML islands for the rest (Type 8, the chosen direction).
- The biggest remaining work is **Java data/behavior** behind the header (login, cart, search
  routing) and footer (newsletter, phone), plus the target pages whole AEM pages link to.
- Prod is wired per path (`PROD_PATHS`). The 4 prod-only pages are still deferred (not reachable
  server-side from an internal dispatcher today).
