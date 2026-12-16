# Plan: AEM component inventory (full crawl)

Status: done, 2026-12-03. Results: `IMPLEMENTED/AEM-COMPONENT-INVENTORY.md`. Builds on `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`.

## Goal

List every AEM component type used on the public site. For each one, decide:
**React now**, **React later**, or **Keep as HTML island**. Flag any component that is A/B tested
and say what it needs.

**Output:** a fresh doc, `IMPLEMENTED/AEM-COMPONENT-INVENTORY.md`, plus a sortable
`IMPLEMENTED/aem-component-inventory.csv`. Both go in this docs folder.

## What we already know (checked 2026-12-03, prod internal dispatcher, VPN)

- **Sitemap:** `/content/tirerack/desktop/en.sitemap.xml` lists **204 pages**. The biggest groups
  are `/installers` (55), `/tires` (36), `/sponsorships` (26), `/parts` (10), `/deals` (10) and
  `/wheels` (9). A site URL maps to AEM like this: `/customer-support` →
  `/content/tirerack/desktop/en/customer-support.model.json` (returns JSON, status 200).
- **A/B testing, two kinds:**
  1. **Homemade A/B classes.** `clientlibs-responsive` JS adds `ab-test-a` / `ab-test-b` /
     `ab-test-c` to `<html>`. CSS then shows a different design per class. Today these rules only
     touch the **header and footer** (`#newHeader`, `#newHeaderBar`, `#trustMessaging-desktop`,
     `#newAccount`, `#headerSearchIconDesktop`, `.cmp-experiencefragment--footer`, ...).
  2. **Adobe Target.** `clientlibs-analytics` bundles `at.js`, which runs on every page. It can
     change any part of the page after load, using CSS selectors (VEC tests). These tests are
     **not stored in AEM content**, so a crawl of AEM alone cannot see them. See
     `PLANNED/TARGET-SSR-PLAN.md`.

## The rules for deciding

Interactive alone does **not** mean React. AEM's own JS still runs inside an island (the accordion
did). A component goes to React when it is interactive **and** at least one of these is true:

- **It talks to our app**, like cart, vehicle picker, fitment or sign-in. Islands can't easily
  share state with React.
- **It calls old Java endpoints** (`.jsp`, `/rest/...`). They are going away, so it gets rebuilt
  anyway.
- **It breaks on client-side page changes.** AEM scripts expect a full page load (document ready).
  Next.js changes pages without one, so the script may not start again.
- **It's heavy or hard to use**: lots of jQuery, or fails keyboard or screen-reader checks.

Also **React now**: **Core Components** used on many pages. Their markup is known and they are
cheap to build (the spike already has five).

**Keep island:**
- rarely used, or one-off (campaign pieces)
- static content with no script
- `htmlMarkup` (raw HTML authors paste in) **always** stays an island

**React later:** custom components used on many pages, but static and working fine as islands.

**A/B flag (on top of the bucket):** any component an A/B test touches gets a column that says
which kind of test and what it needs (see step 4).

## Steps

### 1. Crawl the pages (read-only)

A script reads the sitemap, turns each URL into its AEM path and fetches `<page>.model.json`.

- Prod internal dispatcher only (`http://dispatchers-int.tirerack.com`), VPN on.
- It only sends GET requests. It runs at most 4 at a time with a short pause, and retries each
  one once.
- Each response is saved to the scratchpad, so a re-run skips pages already fetched.
- Pages that fail or return non-JSON are listed in the output, not skipped silently.
- It also includes the header and footer experience fragments
  (`/content/experience-fragments/tirerack/desktop/en/{header,footer}/master`), since the A/B
  classes target them.

### 2. Count components

The script walks each page's `:items` tree. For each `:type` it records:

- the number of pages that use it, and the total number of instances
- 3 example pages
- the style options used (`appliedCssClassNames`) and how often
- Core or custom (does the type's `cq:` super-type come from `core/wcm`? if unknown, it uses
  the name and a sample of its HTML)
- whether our renderer already handles it (it's in the `TYPES` map)

### 3. Check each type's behavior

For each type, fetch **one sample's HTML** (`<page>/_jcr_content/<node>.html`), plus one per
style option. Scan it for:

- `<script>` tags, inline `on...=` handlers, `data-cmp-is` (Core JS hook)
- Java endpoint calls (`.jsp`, `/rest/`, other non-AEM paths in `src`, `action`, `data-*`
  attributes)
- forms and inputs (which suggest it talks to the app)
- Target hooks (`mboxCreate`, `adobe.target`, `getOffers`, `mbox` class names)

Then search AEM's clientlib JS (`clientlib-base`, `clientlibs-responsive`, `clientlibs-external`)
for each type's CSS class. A match means the component depends on site JS. Also check whether
that JS starts on document-ready only.

These are guesses from the code. For the top 10 components, I'll confirm by opening them in a
headless browser and moving between pages in Next.

### 4. A/B testing

| Kind | How we find it | What it needs (default) |
| --- | --- | --- |
| Homemade `ab-test-*` classes | Search all clientlib CSS and JS for `.ab-test-` and list the selectors and components they hit | Pick the version on the server (a cookie, as in `PLANNED/TARGET-SSR-PLAN.md` 3.2–3.3) and render that version. As an island it keeps working if the class is still put on `<html>`. As React it needs the version passed in. |
| Target VEC (`at.js` changes by selector) | **Can't crawl this.** Needs the list of live Target activities with their pages and selectors, from whoever runs Target (marketing / analytics), or from the Target Admin API with credentials | If a React rebuild keeps the same `cmp-*` markup (Idea 1 in the workflow doc), selectors still match and the test keeps working. If not, the test must move to a server-side version. |
| Target named mboxes in component HTML | Search the sample HTML (step 3) | Move to server-side Target (`PLANNED/TARGET-SSR-PLAN.md`). |
| Old JSP mboxes (13, listed in `PLANNED/TARGET-SSR-PLAN.md`) | Already known | Not AEM components. Listed for completeness only. |

**I won't load pages in a browser to watch `at.js`.** Every visit would count in live test
reports and skew results. The Target activity list is the safe source.

### 5. Score and write the output

Each type gets a bucket using the rules above. Every bucket comes with a one-line reason, like
"used on 48 pages, Core, already built" or "calls promos.jsp".

`IMPLEMENTED/AEM-COMPONENT-INVENTORY.md` has:
- a summary: counts per bucket and how much of the site the "React now" list covers
- the full table: type, pages, instances, Core/custom, scripts, Java calls, A/B, bucket, reason
- an A/B section, with each tested piece and what it needs
- open items (the Target activity list, any type we couldn't classify)

`IMPLEMENTED/aem-component-inventory.csv` has the same table, so it can be sorted in a spreadsheet.

## Where the code goes

`scripts/aem-inventory.mjs` in `retail-aem-next-poc`, so it can be run again later (e.g. after
new AEM releases). It is plain Node with no new packages. Raw crawl data stays in the scratchpad
and is not committed.

## Limits

- The sitemap may miss pages hidden from search, and pages under other roots. They are not
  counted. The output says so.
- Prod only. Stage can differ.
- The behavior checks are heuristics, confirmed by hand for the top 10.
- Target VEC tests need input from outside the crawl (step 4).

## Needs from you or others

- **Target activity list**: who can get it (marketing / analytics, or Target API access)?
  The inventory still ships without it, with that column marked "pending".
