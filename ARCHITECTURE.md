# Retail AEM + Next.js POC — Architecture

How AEM content reaches this Next.js app, where each piece comes from (stage vs prod), how it is
fetched (content type + server/client), and the Java functions still needed for each section to
fully work.

> Audience: engineers working on this POC and the AEM/Java migration.

---

## 1. The one way in: `getAemFragment`

Every piece of AEM content is pulled the same way the legacy Java app pulls it — the Java
`CQServiceHandlerImpl.invokeCQ(url)` is reimplemented as `src/lib/aem/getAemFragment.ts`.

- It is **server-only** (`import 'server-only'`). AEM is never fetched from the browser.
- Base host comes from the `AEM_HOST` env var (the Java `TRUtil.getCQHostName()`).
- Base content root is `/content/tirerack/desktop/`.
- It handles timeouts, non-200s, and the Akamai block page, returning a typed result.

So the browser only ever talks to **our** Next server; our server talks to AEM. This is required:
public `www.tirerack.com` blocks server-side fetches (Akamai), so AEM must be read from an internal
dispatcher over VPN.

---

## 2. Source environment: stage vs prod

| Setting | Value | In use? |
| --- | --- | --- |
| `AEM_HOST` (stage dispatcher) | `http://dispatcher.stage.tirerack.net` | ✅ Everything below is fetched from here |
| Prod dispatcher (internal) | `http://dispatchers-int.tirerack.com` | ❌ Identified, not wired up (see below) |
| Public site | `https://www.tirerack.com` | ❌ Never used server-side — Akamai blocks it |

**All AEM content in this POC currently comes from the stage dispatcher.** There is no per-piece
split; one `AEM_HOST` drives every fetch.

### Why prod is not wired up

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
or client · **Source** = which env (all stage today).

### Type A — Experience fragments rendered in the app shell
Authored AEM blocks wrapped inside our own `<header>`/`<main>`/`<footer>` layout.

| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Header | `en.headerResponsive.html` | `getAemFragment` → `parseFragment` → `dangerouslySetInnerHTML` | Server | Stage | `src/app/layout.tsx` |
| Footer | `en.footerResponsive.html` | same | Server | Stage | `src/app/layout.tsx` |

### Type B — Head / JS includes
AEM's clientlib `<link>`/`<script>` set, injected into `<head>` in source order (keep-list filtered).

| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Head libs / JS includes | `en.rsResponsiveJSincludes.html` | `getAemFragment` → `parseFragment('head')` → kept tags | Server fetch; **tags execute client-side** | Stage | `src/app/layout.tsx` |

### Type C — SEO content fragment
Per-tire-size marketing copy.

| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Tire SEO blurb | `en.seocontent.<w>.<r>.<d>.html` | `getAemFragment(seoContentPath())` | Server | Stage | `src/app/tires/[size]/page.tsx` |

### Type D — Content blocks (the `<tirerack:CQResource>` pattern)
Authored AEM blocks dropped into an otherwise-app page.

| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| "A Look at Lowering" | `en/parts/suspension/_jcr_content/root/container/lookatlowering.html` | `getAemFragment` via `AemContent` | Server | Stage | `src/app/suspension/lowering/page.tsx` + `src/lib/aem/AemContent.tsx` |
| Welcome modal | `en/welcome-modal.html` | same | Server | Stage | `src/app/welcome-modal/page.tsx` |

### Type E — Whole AEM pages (pass-through proxy)
Complete AEM documents that ship their own `<html>`/`<head>`/header/footer — returned as-is, NOT
wrapped in our shell.

| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Wheels landing | `en/wheels.html` (via `/aem/en/wheels`) | `getAemFragment` → raw `Response` | Server | Stage | `src/app/aem/[...path]/route.ts` |

### Type F — XML
| Piece | AEM path | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Sitemap | `en.sitemap.xml` (via `/sitemap.xml`) | `getAemFragment` → raw XML `Response` | Server | Stage | `src/app/sitemap.xml/route.ts` |

### Type G — Clientlib JS/CSS assets
Referenced by the fragments above; the **browser** loads them. Proxied to AEM so same-origin URLs
resolve.

| Piece | Path prefix | Fetch | Side | Source | Code |
| --- | --- | --- | --- | --- | --- |
| Clientlibs / designs / DAM | `/etc.clientlibs/*`, `/etc/designs/*`, `/content/dam/*` | `next.config` rewrite → AEM | **Client** (browser requests, our server proxies) | Stage | `next.config.ts` |
| Tomcat images | `/images/*` | `next.config` redirect → `https://static.vordn.com/images/*` | **Client** (browser redirect) | static.vordn.com | `next.config.ts` |

### Notable client-side behavior that rides along
- **Sticky-on-scroll-up header**: AEM's `headerScroll()` in `clientlibs-responsive.min.js`. Runs
  **client-side**; no migration needed because we load that clientlib (Type G).
- **Header height spacer**: `src/app/HeaderSpacer.client.tsx` measures the live header client-side
  so `<main>` clears the fixed header.

---

## 4. Java functions still needed for each section to fully work

The AEM markup renders, but several sections call Java endpoints for data/behavior. Status reflects
the Phase 1 work in `JAVA-CONTRACT-PLAN.md`.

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

### Content blocks / SEO (Types C, D)
| Need | What it is | POC status |
| --- | --- | --- |
| `/scripts/TR.js` | Legacy shared Tomcat utility defining `changeTRTabs()` for the block's tab arrows | ✅ Served from `public/scripts/TR.js` (copied from retail_desktop) |
| Block scripts must execute | Inline `vehicles` data + component clientlib (`clientlib-lookatlowering.min.js`) bind the thumbnail carousel; `dangerouslySetInnerHTML` does not run `<script>`s, and a hydration mismatch would make React discard the DOM the block bound to | ✅ `AemBlock.client.tsx` renders an empty div (no SSR mismatch), then in an effect injects the HTML and re-creates each `<script>` so it runs |
| SEO blurb | Self-contained copy | ✅ Works as-is (plain server `dangerouslySetInnerHTML`; no scripts) |

Note: interactive content blocks are rendered **client-side** (`AemBlock.client.tsx`), so they are
not in the SSR HTML and work on client-side navigation. The self-contained SEO blurb stays server-
rendered.

### Whole AEM pages (Type E)
| Java function | What it did | POC status |
| --- | --- | --- |
| In-page links/redirects (`a.jsp`, search, cart) | The wheels page links to Java-rendered pages | Not migrated — those target pages are later phases |
| `ProcessFormServlet` | Handles `sales-form` POST | Out of scope (sales-form itself not reachable server-side) |

### Core plumbing (already migrated)
| Java function | Replacement |
| --- | --- |
| `CQServiceHandlerImpl.invokeCQ(url)` | `src/lib/aem/getAemFragment.ts` |
| `TRUtil.getCQHostName()` | `AEM_HOST` env var |
| JSTL tags `header` / `footer` / `javascript` / `seocontenttsr` / `CQResource` | `layout.tsx`, `AemContent`, per-page fetches |

---

## 5. Summary

- **One fetch path**, server-side only, from the **stage** dispatcher.
- AEM content falls into 7 types (A–G); content is fetched server-side, while clientlibs, images,
  and the sticky header run client-side.
- The biggest remaining work is **Java data/behavior** behind the header (login, cart, search
  routing) and footer (newsletter, phone), plus the target pages whole AEM pages link to.
- Prod wiring and the 4 prod-only pages are deferred (not reachable server-side from an internal
  dispatcher today).
