# AEM component inventory

Status: complete, 2026-12-03. Re-run 2026-12-11: `heroTeaser` moved from React later to React now (built in the POC). Plan: `IMPLEMENTED/AEM-COMPONENT-INVENTORY-PLAN.md`. Workflow it feeds:
`PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`. Sortable data: `IMPLEMENTED/aem-component-inventory.csv` (this folder).

## Summary

We crawled every page in the AEM sitemap (**205 pages**, plus the shared header and footer
fragments) on the prod internal dispatcher. **0 failures.** We found **41 component types**.

| Bucket | Types | What it means |
| --- | --- | --- |
| **React now** | 15 | Build (or already built) in React. 9 are done in the POC. |
| **React later** | 2 | Used a lot, but fine as an island today |
| **Keep island** | 15 | Rare, self-contained, or raw author HTML |
| **Shell** | 9 | Header, footer, page settings. The Next shell already covers these. |

**How much of the content this covers.** Leaving out containers and the shell, there are about
2,585 component placements on the site:

- **86%** are "React now" types.
- **72%** are types **already built in the POC** (title, text, separator, teaser, button,
  accordion, image, heroTeaser).
- 12% stay islands. 2% are "React later".

**The big surprises:**

1. **Six components wait for the old Java app**, then call Java. Their scripts wait for a
   `sessionStarted` event from the Java app, then call `.jsp` or `/rest` URLs. As islands they
   **break** once the Java app is gone. This is the strongest reason to rebuild in React.
2. **The breadcrumb is missing on our `/json` pages.** It's different on every page and carries
   schema.org SEO data (JSON-LD). It lives inside the header fragment, which our renderer skips.
3. **A/B tests sit only in the shell (header and footer) today.** No content component has a test
   built into it. Adobe Target's visual tests are still unknown (see the A/B section).

## The rules used

Interactive alone does **not** mean React. AEM's own JS still runs inside an island. A type goes
to **React now** if one of these is true:

- It's already built in the POC.
- It calls Java endpoints (`.jsp`, `/rest/...`). They are going away.
- It's an interactive form that talks to the app.
- It's a Core Component on 5+ pages. The markup is known, so it's cheap to build.

Every type was checked in this order:

1. Shell parts and page settings → **Shell**.
2. `htmlMarkup` → always **Keep island**.
3. Already built in the POC → **React now**.
4. On 1–2 pages → **Keep island**. If it calls Java, that is noted.
5. Calls Java → **React now**.
6. Interactive form → **React now**.
7. Core Component on 5+ pages → **React now**.
8. Custom, on 10+ pages, static → **React later**.
9. Anything left → **Keep island**.

Two types were classified by hand, because the automatic checks got them wrong. Both are marked
in the CSV.

## React now

| Component | Pages | Placements | Why | Status |
| --- | --- | --- | --- | --- |
| container | 206 | 1,840 | Layout for everything. Core. | **Built** |
| breadcrumb | 198 | 198 | Different on every page, with SEO JSON-LD. In the header fragment, so `/json` pages miss it today. Links come in `model.json`. | **To do, first** |
| title | 137 | 346 | Core | **Built** |
| text | 129 | 480 | Core. Authors often use the `tableClass` style (475). | **Built** |
| separator | 116 | 542 | Core | **Built** |
| teaser | 71 | 222 | Core. Styles: `--featured` 135, `--card` 59, `--three-col` 59, `--full-width` 18 | **Built**. `--featured` and `--card` mapped; `--three-col` and `--full-width` to do |
| button | 63 | 65 | Core | **Built** |
| accordion | 53 | 53 | Core | **Built** |
| image | 50 | 88 | Core. Styles: `--center` 43 | **Built** |
| heroTeaser | 72 | 72 | Full-width banner, mostly the `--thin` style (61). Moved up from React later. | **Built** (2026-12-11) |
| promotionCarousel | 50 | 50 | Waits for Java session, calls `/includes/Components/promos.jsp` | To do |
| carousel | 36 | 37 | Core. Uses AEM's carousel JS. | To do |
| findInstaller | 36 | 36 | Form + waits for Java session, calls `/includes/Components/installerMap.jsp` | To do |
| video | 27 | 29 | Waits for Java session, calls `/rest/v1/videoLookUp` and `/videos/amp/player.jsp` | To do |
| testimonialRow | 16 | 16 | Waits for Java session, calls `/includes/Components/comments.jsp` | To do |

**Note on the Java callers.** Our POC sets `window.sessionIsSet = true` (in `aem-stubs.ts`), so
these scripts run right away. Their Java URLs already 404 in the POC (known from the spike). So
these four are broken as islands today, not just later. Each needs a data source first, either the
retail BFF or a Next route (see `PLANNED/JAVA-CONTRACT-PLAN.md`). Then it needs a React component.

**Suggested build order:**
1. breadcrumb (every page, SEO, small)
2. teaser style mapping (`--three-col`, `--full-width` left)
3. promotionCarousel and testimonialRow (they share a pattern and sit on the same `/parts` pages)
4. findInstaller
5. video
6. carousel

## React later

| Component | Pages | Placements | Why later |
| --- | --- | --- | --- |
| childTeaser | 18 | 20 | Static, `/parts` pages |
| linkList | 14 | 19 | Static. Links point at old `.jsp` pages; the link mapper handles those. |

## Keep island

| Component | Pages | Notes |
| --- | --- | --- |
| htmlMarkup | 154 (297 placements) | Raw HTML pasted by authors. Always an island. Watch it: it's used a lot, and some of it links to `.jsp` pages. |
| distributionCentersMap | 3 | Google Map + jQuery, self-contained (hand-checked) |
| heroRandom | 3 | Picks a random hero image; self-contained |
| list | 2 | Core, but rare |
| formInjector | 1 | Waits for Java session, calls `/includes/Components/techArticle.jsp`. **Needs that endpoint kept.** |
| testTrack | 1 | Waits for Java session (video lookup). **Needs that endpoint kept.** |
| lookatlowering | 1 | Already works as an island in the POC (`/suspension/lowering`) |
| accessibilityStatement | 1 | Loads a UsableNet script |
| heroFreeForm | 1 | Loads a Woobox script (campaign) |
| hours, redCircleDivider, teaserGroup, autoLeftNavLinks, threeFeatureHeadline, headlineDivider | 1 each | One-offs |

## Shell (already handled by the Next layout)

| Component | Pages | Notes |
| --- | --- | --- |
| header, mainHeadline | 198 | In the header fragment. The Next shell loads `en.headerResponsive.html`. |
| footer, textImageCarousel, phoneContactMessagingNew | 198 | In the footer fragment. The Next shell loads `en.footerResponsive.html`. `textImageCarousel` is also placed on 2 pages directly. Its video slides call `/videos/amp/player.jsp`. |
| experiencefragment | 197 | The wrapper that pulls in header and footer |
| image (`core/wcm/.../image/v3`) | 157 | Page setting (`cq:featuredimage`), not shown as content |
| nt:folder, nt:unstructured | — | Data nodes, not components |

## A/B testing

| What | Where | Found by | What it needs |
| --- | --- | --- | --- |
| **Homemade A/B classes** (`ab-test-a/b/c` on `<html>`) | Header (`#newHeader`, `#newHeaderBar`, `#trustMessaging-desktop`, `#newAccount`, search icons) and footer (`textImageCarousel` trust carousel, `phoneContactMessagingNew` "connect" button). 56 CSS rules. Set by `clientlibs-responsive` JS. | Crawl | **Shell-level fix, not per component.** It works today: the header and footer are AEM HTML, and our layout already allows the class change on `<html>`. Better: pick the version on the server (a cookie) and render the class in the HTML, so there's no flicker (`PLANNED/TARGET-SSR-PLAN.md` 3.2–3.3). |
| **Footer fragment exported to Adobe Target** | Footer fragment has `cq:targetMetadata`: Target offer **1355631**, exported 2026-12-03, status `OUT_OF_SYNC` (the footer changed after export) | Crawl | Target can swap the footer as an offer. The footer stays AEM HTML, so this keeps working. Ask the Target owner if the offer is live; `OUT_OF_SYNC` suggests it's stale. |
| **Target hooks inside components** (`mboxCreate`, `getOffers`) | **None found** in any component's HTML | Crawl | Nothing to do |
| **Target visual tests (VEC)** | **Unknown.** They live in Target, not AEM | Needs the Target activity list | **Pending.** Any React rebuild must keep AEM's `cmp-*` markup and ids (Idea 1 in the workflow doc), so Target's selectors still match. If a test targets a component we rebuild with different markup, that test moves to server-side Target. |
| Old JSP mboxes (13) | Legacy Java pages, not AEM | `PLANNED/TARGET-SSR-PLAN.md` | Out of scope here |

**No content component needs its own A/B solution today.** The only A/B work found is in the
shell. The Target activity list could change that.

## What we can't see from the crawl

- **Pages not in the sitemap** (hidden or non-SEO pages) are not counted.
- **Target visual tests**: need the activity list from whoever runs Target.
- **Prod only.** Stage may differ.
- **Script checks are pattern matching.** Every scripted component was reviewed by hand. Two
  were corrected (`textImageCarousel`, `distributionCentersMap`).

## Next steps

1. Build the breadcrumb (with JSON-LD) in the `model.json` renderer.
2. Map teaser and image style classes. Switch React output to AEM's `cmp-*` markup (workflow
   Idea 1).
3. Pick a data source for `promos.jsp`, `comments.jsp`, `installerMap.jsp` and `videoLookUp` with
   the BFF team. Then rebuild those four components.
4. Ask the Target owner for:
   - the live activity list, with pages and selectors
   - whether footer offer 1355631 is live
5. Re-run the crawl after big AEM releases:

```
node scripts/aem-inventory.mjs --cache <scratch dir>/cache --out <scratch dir>
```
