# AEM rendering overview: start here

One page that ties the other docs together. It covers four things:

1. What AEM content we have.
2. How the POC fetches and renders it today.
3. Where rendering goes next.
4. What A/B testing adds.

Each part is a short summary that links to the doc with the detail. Written 2026-12-11.

> Audience: anyone joining the Retail AEM + Next.js work, or coming back to it, who needs to get
> oriented before reading the detailed docs.

## 1. What AEM content we have

- **The legacy app.** The Java (JSP) app fetches finished HTML snippets from AEM on the server and
  places them in its pages. Detail: `REFERENCE/AEM-FINDINGS.md`.
- **The site.** The AEM sitemap lists 204 pages, built from **41 component types**. Detail:
  `IMPLEMENTED/AEM-COMPONENT-INVENTORY.md` (data in `IMPLEMENTED/aem-component-inventory.csv`).

| Bucket | Types | Share of placements* |
| --- | --- | --- |
| React now | 14 (8 already built in the POC) | 83% |
| React later | 3 | 4% |
| Keep as HTML island | 15 | 12% |
| Shell (header, footer, page settings) | 9 | n/a, the Next layout covers it |

\* About 2,600 placements, not counting containers and the shell.

- **Core vs custom.** Core Components (title, text, teaser, accordion, …) map cleanly to React.
  Tire Rack's custom components (`heroTeaser`, `promotionCarousel`, …) do not, so they stay as AEM
  HTML until someone rebuilds them.

## 2. How the POC renders it today

Everything is fetched **on the server**, from internal dispatchers on VPN. The public site is
blocked by Akamai. There are two ways in:

- `getAemFragment`, for HTML.
- `getAemModel`, for `.model.json`.

Full detail, with every route and file: `REFERENCE/ARCHITECTURE.md`.

| Method | What it does | Used for | Route / code | Type in ARCHITECTURE |
| --- | --- | --- | --- | --- |
| **Shell fragment** | Fetch AEM's HTML and place it in our layout | Header, footer, SEO blurb | `src/app/layout.tsx`, `src/app/tires/[size]/page.tsx` | 1, 3 |
| **Head includes** | Fetch AEM's `<link>`/`<script>` list, keep the ones we allow, run them in order | AEM's CSS and JS | `src/app/layout.tsx`, `src/lib/aem/keepList.ts` | 2 |
| **Content block** | Place one AEM component's HTML in a Next page, then re-run its scripts in the browser | "A Look at Lowering", welcome modal | `src/lib/aem/AemContent.tsx`, `AemBlock.client.tsx` | 4 |
| **Pass-through** | Return AEM's full page as-is, with no Next shell | Wheels landing | `/aem/en/wheels` → `src/app/aem/[...path]/route.ts` | 5 |
| **model.json** | Read the page's data and draw it with our React. Any type we haven't built falls back to that one component's AEM HTML (an island) | Any page body (spike) | `/json/<path>` → `src/app/json/[...path]/page.tsx`, `src/lib/aem/model/` | 8 |

Plumbing that serves all of the methods above:

- **Scoped CSS.** AEM's CSS is rewritten so it styles AEM markup only, never Next-owned markup
  (`/aem-scoped-css/...`). Detail: `IMPLEMENTED/AEM-CSS-SCOPE-PLAN.md`.
- **Asset proxy.** AEM's clientlibs and images are proxied through Next (Type 7).
- **Sitemap.** AEM's XML sitemap is passed through (Type 6).

**Stage vs prod.** Content comes from stage unless the path is in `PROD_PATHS`
(`src/lib/aem/aemSources.ts`).

## 3. Where rendering goes next

**Decided (2026-12-02):** authors keep AEM's drag-and-drop page editor, and Next renders the live
site from `.model.json`. That is the **model.json** method. The Universal Editor is ruled out, because the platform
stays on AEM 6.5 LTS on-premise with no Adobe-hosted dependency.

- Decision: `IMPLEMENTED/AEM-AUTHORING-OPTIONS.md` ("Keep the Page Editor").
- How it works, step by step: `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`. Every component starts as an
  island and becomes React one at a time, so the site never breaks.
- The wider Retail picture (one host, two hosts by route, AEM authors / Next renders):
  `PLANNED/RETAIL-OPTIONS-REVISITED.md`.

What happens to each method:

| Method | Future |
| --- | --- |
| Shell fragment | Stays for the header and footer for now. Their Java calls (sign-in, cart, search) move to Next and the BFF: `PLANNED/JAVA-CONTRACT-PLAN.md`. |
| Head includes | Shrinks as components move to React and stop needing AEM's JS. |
| Content block | Becomes the island fallback inside the model.json method. |
| Pass-through | A stopgap. Pages move to the model.json method. |
| model.json | **The main path.** Build the "React now" list from the inventory first. |

Open work before the model.json method is production-ready:

- A link mapper. The JSON sometimes gives raw paths like `/content/.../shipping.html`.
- Real styling. The POC's CSS is a stand-in.
- React versions of the custom components.

**How things are named in these docs** (so labels never clash):

| Label | Means | Where |
| --- | --- | --- |
| Option A–D, G, H | The wider Retail rendering options | `REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md` only |
| Type 1–8 | Kinds of AEM content the POC fetches | `REFERENCE/ARCHITECTURE.md` |
| Method names (Shell fragment, …, model.json) | How the POC renders | This page |
| "Keep the Page Editor" / "Universal Editor" | The authoring decision | `IMPLEMENTED/AEM-AUTHORING-OPTIONS.md` |
| A/B | A/B testing only | `PLANNED/TARGET-SSR-PLAN.md` |

## 4. A/B testing: the added complication

**Today on tirerack.com, all testing runs in the browser.** Detail: `PLANNED/TARGET-SSR-PLAN.md`,
section 2.

- **Homemade A/B classes.** AEM's JS adds `ab-test-a/b/c` to `<html>`, and 56 CSS rules show a
  different header or footer for each class.
- **Adobe Target (`at.js`)** loads on every page through `clientlibs-analytics`. <big>**It can change any
  part of the page after load, which is where flicker comes from.**</big>
- **13 Java pages** ask Target for named tests (tire search, cart, order pages). These are outside
  AEM, but they matter when those pages move to Next.
- **The footer fragment** is exported to Target as offer 1355631. Its status is `OUT_OF_SYNC`, so
  it is probably stale.

**In the POC:**

- `at.js` is not loaded on app-shell pages, because `clientlibs-analytics` is not on the keep list.
- On the wheels pass-through, `at.js` loads, but our CSP blocks its calls.
- So no test runs anywhere yet. Detail: `REFERENCE/ARCHITECTURE.md`, "Adobe Target".

**The plan: run Target on the server.**

- Next's `proxy.ts` asks Target which version a visitor gets.
- It rewrites the request to a hidden `/[v]/...` path, with one cached copy of the page per version.
- No flicker. Marketing builds tests in Target's form-based editor, and a developer builds each test
  slot once.

Detail: `PLANNED/TARGET-SSR-PLAN.md`, section 3.

**How A/B testing affects each rendering method:**

| Method | How A/B testing interacts with it |
| --- | --- |
| Shell fragment (header, footer) | The homemade classes still work. Better: pick the class on the server and put it in the HTML, so there is no flicker. |
| Content block, pass-through | The test version can be a different authored AEM path. Browser-side Target tests (VEC) still work here. |
| model.json | **The main risk.** Target's visual editor (VEC) finds content by CSS selector. If our React markup differs from AEM's, those tests break. Either keep AEM's `cmp-*` classes and ids in React (Idea 1 in `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`), or move that test to server-side Target. |

**The inventory found no content component that needs its own A/B solution today**
(`IMPLEMENTED/AEM-COMPONENT-INVENTORY.md`, "A/B testing"). The unknown is the live list of Target
activities, which only someone with Target admin access can see.

## Reading order

1. This page.
2. `IMPLEMENTED/AEM-COMPONENT-INVENTORY.md`: what we have.
3. `REFERENCE/ARCHITECTURE.md`: how the POC fetches and renders it.
4. `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`: where rendering goes.
5. `PLANNED/TARGET-SSR-PLAN.md`: A/B testing.
