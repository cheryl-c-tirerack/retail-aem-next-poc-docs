<!-- fed-plan-review:v1 -->
---
repo: retail-aem-next-poc
plan: POC-PLAN.md
spec: none
type: plan-review
repo_context: nextjs-app
reviewed_at: 2026-11-11
reviewer: claude-opus-5-5
verdict: revise
---

# Retail AEM + Next.js POC Plan — Plan Review

## Badge Legend
| Badge | Meaning |
|-------|---------|
| ![blocking](https://img.shields.io/badge/blocking-red) | Must fix before implementation |
| ![important](https://img.shields.io/badge/important-orange) | Should fix before implementation |
| ![suggestion](https://img.shields.io/badge/suggestion-blue) | Improvement idea, not required |
| ![question](https://img.shields.io/badge/question-purple) | Needs clarification from author |
| ![nit](https://img.shields.io/badge/nit-lightgrey) | Minor style preference |
| ![teaching](https://img.shields.io/badge/teaching-yellow) | Concept worth understanding (plan is correct) |
| ![praise](https://img.shields.io/badge/praise-brightgreen) | Done well |

## Plan Summary
- **Goal:** Show whether an empty Next.js app on `localhost:3000` can render Retail's AEM content the way the Java app does, by fetching finished HTML fragments from AEM and placing them in the page. No AEM change, no VPN.
- **Repo context:** nextjs-app (standalone POC, not multi-tenant; folder is not a git repo and has no code yet)
- **Spec:** none (background evidence in `AEM-FINDINGS.md`)
- **Tasks:** 9 steps (0–8); no File map, so file counts are not stated (about 8 files implied: helper, filter, selector parser, layout, `[size]` page, `next.config`, `.env.local`, report)
- **Surface touched:** routing (root layout, `/tires/[size]`), `next.config` rewrites, third-party script loading. Not touched: state, API codegen (those reviewers were skipped).

## Checklist
### Standards
- [ ] Code samples in plan use single quotes, 7-group imports, dual exports — *n/a: the plan has no code samples*
- [ ] No `any` in proposed types; discriminated unions where appropriate — *`getAemFragment` returns `string | null`; see suggestion*
- [ ] No hazard is mitigated by a comment / tripwire / "remember to" where a type, test, or config would close it — *vendor-request guarantee, tag filter and script order are all prose or manual checks*

### File map
- [ ] All Create/Modify entries justified by tasks; no orphans — *no File map section*
- [x] Each new component has its full file set — *n/a: no React components are built*
- [x] Library components have both Wholesale and Wheelrack story files — *n/a: library out of scope*

### Routing (apps)
- [x] All new routes under [partner]/... — *n/a for this standalone POC; see teaching note for partner apps*
- [x] Client vs server boundary explicit — *no client components; fragments stay in Server Components*

### State management
- [x] No server data proposed for Redux — *n/a*
- [x] No UI flags proposed for TanStack Query — *n/a*
- [x] Controlled-mode pattern for new library stateful primitives — *n/a*

### API contract
- [x] No proposed edits to api/<env>/api/ generated code — *n/a*
- [x] Imports via @/api/active/* and @/api/custom-instance only — *n/a*
- [x] Regen step present if spec change implied — *n/a*

### Accessibility
- [x] Interactive elements use semantic HTML — *reuses AEM's server-rendered markup*
- [ ] Keyboard, focus, and live-region strategy described upfront — *checks are mouse/visual only*

### Testing
- [x] Verification section present with specific commands — *"Done when" per step plus Success criteria*
- [ ] Tests land with their production code (not deferred) — *tag filter and selector parser have no tests*

### Task structure
- [ ] Each task independently committable — *no git repo, Step 4 bundles three changes*
- [ ] Commit messages have `<type>(<scope>): <subject>` shape — *no commits defined*

## Findings

#### ![blocking](https://img.shields.io/badge/blocking-red) The "send nothing to vendors" promise rests on a manual Network-tab check, and stylesheet links are never filtered
**Section:** Tags to remove (lines 57–73); also Approach step 2 (line 48)
**Category:** standards-compliance (also raised by necessity-check)
**Description:** The tag filter only runs over extracted `<script>` tags (line 49). The head fragment's stylesheet links go into `<head>` unfiltered (line 48), yet the remove table identifies Meru by `merudata.app` in `src` **or `href`**, and `AEM-FINDINGS.md` counts 2 Meru CSS links in the head fragment. Header and footer HTML go in whole, so any vendor `<link>`, `<img>` or `<iframe>` is never checked. The clientlib bundles are unread (line 73). The only guard is "check the Network tab".
**Why this matters:** A manual check only catches what someone looks at, on one page, on one day; a config can make the forbidden request impossible.
**Fix:** In Step 4, (a) add a Content-Security-Policy header via `next.config` `headers()` that allows only `'self'` and `https://www.tirerack.com` for `script-src`, `style-src`, `img-src`, `connect-src`, `frame-src` (`'unsafe-inline'` is acceptable for a POC). Missed tags then fail as console CSP violations, which become evidence for the report. (b) Run the remove list over `<link>` and any `src`/`href` element, not just `<script>`. Keep the Network-tab check as confirmation. CSP does not cover the Akamai edge script or `akam-sw` installer (same host), so the filter still handles those.

```ts
// next.config.ts (sketch)
const csp = [
  "default-src 'self'",
  "script-src 'self' 'unsafe-inline' https://www.tirerack.com",
  "style-src 'self' 'unsafe-inline' https://www.tirerack.com",
  "img-src 'self' data: https://www.tirerack.com",
  "connect-src 'self'",
  "frame-src 'none'",
].join('; ');
```

**Reference:** `fed-standards/standards/engineering-hygiene.md` — "Never ship a note where a fix would fit" (rung 3: config)

---

#### ![blocking](https://img.shields.io/badge/blocking-red) The plan has no File map
**Section:** Steps (lines 75–92); Approach step 3 (line 49)
**Category:** file-map-completeness
**Description:** Files are only implied in prose. No section gives a path for the fetch helper, tag filter, selector parser, stubs (`s`, `dataLayer`, `sessionIsSet`), layout, route, config or report. The tag filter and the Java-page stubs — the riskiest code, where load order matters — have no home file at all.
**Why this matters:** Without paths, the implementer guesses where logic lives, and success criteria can't be traced to the code that meets them.
**Fix:** Add a short `## File map` after `## Approach`. A POC needs about 8 lines, not full component parity:
- Create: `.env.local` (`AEM_HOST`), `next.config.ts` (rewrites, CSP, fetch logging), `src/lib/aem/getAemFragment.ts` (`import 'server-only'`), `src/lib/aem/filterTags.ts` (remove list as one exported typed array), `src/lib/aem/seoSelector.ts`, `src/app/aem-stubs.ts` (rendered `beforeInteractive`), `src/app/layout.tsx`, `src/app/tires/[size]/page.tsx`, `POC-REPORT.md`
- Untouched: `POC-PLAN.md`, `AEM-FINDINGS.md`

**Reference:** Plan Approach items 1–5 (lines 47–51); Steps rows 1, 4, 8

---

#### ![important](https://img.shields.io/badge/important-orange) Root layout waits on three Akamai fetches with no timeout
**Section:** Approach steps 1–2 (lines 47–48)
**Category:** routing-architect (also raised by standards-compliance)
**Description:** "`null` on failure" covers a fetch that errors, not one that hangs. Risk 1 already expects Akamai to treat Node differently; a tarpit or stalled TLS handshake won't reject fast. The root layout wraps every route, so one hung fetch blanks every page, including `/tires/[size]`.
**Why this matters:** A hang reads as "Next.js is broken", not "upstream blocked after N ms" — exactly what Step 0 is trying to learn.
**Fix:** In Step 1, pass `signal: AbortSignal.timeout(5000)` and treat timeout as a failure. Log path, status and elapsed ms on every outcome — free timing evidence for Steps 0 and 7.
**Reference:** `fed-standards/standards/nextjs-detail.md` — `Promise.all` blocks on the slowest call

---

#### ![important](https://img.shields.io/badge/important-orange) Root layout doesn't define the landmark, skip-link and `lang` contract the JSP used to provide
**Section:** Approach step 2 (line 48)
**Category:** accessibility
**Description:** On the Java side, the JSP supplies the page shell around the fragments. If the header has a skip link (e.g. `href="#main-content"`), its target and the `<main>` landmark come from the JSP, not AEM. A bare layout leaves that link pointing at nothing.
**Why this matters:** Skip links and landmarks are how keyboard and screen-reader users get past a 78 KB header, and they are part of the host contract this POC is discovering.
**Fix:** In Step 5, inspect the header for a skip link and its target id; render route content in `<main id="<that id>">`; keep `<html lang="en">`; avoid duplicate `<header>`/`<footer>` landmarks. Add "landmark and skip-link contract" to the production-needs list on line 118.
**Reference:** WCAG 2.1 SC 2.4.1 Bypass Blocks, 1.3.1, 3.1.1

---

#### ![important](https://img.shields.io/badge/important-orange) `next/script` default strategy won't keep AEM scripts in their original order
**Section:** Approach step 3 (line 49); Risks rows 3 and 5 (lines 99–101)
**Category:** routing-architect (also raised by standards-compliance)
**Description:** The plan renders kept scripts "with `next/script` in their original order" and mitigates ordering with the prose "Load clientlib JS first". Default `afterInteractive` scripts run in the order they finish downloading, not source order. Kept inline scripts call `$` and `trGetCookie` from the clientlibs, so a late clientlib breaks them. `document.write` does nothing useful in a script injected after load.
**Why this matters:** Random "X is not defined" errors that change with network timing would be misread as "AEM scripts don't work in Next.js".
**Fix:** Choose a strategy per script in the plan. Either render stubs and clientlib JS with `strategy="beforeInteractive"` (allowed in the root layout), or emit plain `<script>` elements from the server layout so the browser runs them in document order. Give each inline script a stable `id` from its `src` or a content hash, not the array index. Add "scripts run in source order (console.log stamp per script)" to Step 4's Done-when. Note in the plan that `document.write` failures are a loading artifact.
**Reference:** Next.js `next/script` strategies; `fed-standards/standards/engineering-hygiene.md`; `react-patterns.md` (stable keys)

---

#### ![important](https://img.shields.io/badge/important-orange) Tag filter and selector parser are pure logic with no automated test
**Section:** Approach steps 3 and 5 (lines 49–51)
**Category:** standards-compliance (also raised by testing-strategy, task-atomicity, file-map-completeness)
**Description:** The filter is 11 substring/prefix/regex rules over live HTML; the parser copies `SEOTireContent.java` rules. Both are checked only by eye (one happy-path size; one Network-tab look). Leading whitespace before `// akam-sw.js` or a renamed variable silently turns "remove" into "keep". Edge sizes like `255-35-19.5` are never tried.
**Why this matters:** The filter enforces a recorded decision; a millisecond test against saved fragments catches drift that a human scan won't.
**Fix:** Keep "no other dependencies" by using Node's built-in `node:test`. Save the three live fragments to `fixtures/` (also evidence for the report). Add a table-driven test in Step 4: every remove rule strips its tag; the keep list (clientlibs-external/responsive, `slideNum` carousel, phone-number scripts) survives in original order. Add parser tests in Step 2: decimal diameter → underscore, empty → `0`. Break one rule once to prove the test can fail. Define the remove list once as an exported `{ name, match }` array.
**Reference:** `fed-standards/standards/engineering-hygiene.md` (rung 2: make it fail a test); `testing-discipline.md`

---

#### ![important](https://img.shields.io/badge/important-orange) `/tires/[size]` has no metadata
**Section:** Approach step 5 (line 51)
**Category:** routing-architect (also raised by accessibility)
**Description:** Nothing sets `<title>`/description; the default "Create Next App" would ship. The AEM head fragment has only CSS/JS, no `<meta>`. The App Router route announcer reads `document.title`, so screen-reader users hear nothing useful between sizes.
**Why this matters:** SEO parity is why this route exists; a "yes" without a title is only partly true.
**Fix:** In Step 2, add `generateMetadata` to `src/app/tires/[size]/page.tsx` (e.g. "225/45R17 Tires | Tire Rack") and replace the root layout's default `metadata`. Render a host `<h1>` above the blurb so its heading level matches production. If skipped, list it under Out of scope.
**Reference:** App Router Metadata API; WCAG 2.1 SC 2.4.2

---

#### ![important](https://img.shields.io/badge/important-orange) The size parser normalises but never validates — any URL becomes an AEM request
**Section:** Approach step 5 (line 51)
**Category:** standards-compliance (also raised by routing-architect)
**Description:** `/tires/foo-bar-baz` or `/tires/225-45` becomes an invented selector sent to production AEM and renders an empty slot with a 200.
**Why this matters:** Splitting into three parts doesn't prove they're a tire size; a 200 for bad input is the routing mistake most likely to carry into production.
**Fix:** In Step 2, match a shape regex first, then normalise; call `notFound()` on mismatch and optionally add `not-found.tsx`. Don't wrap `notFound()` in `try/catch` or `Promise.allSettled`.

```ts
const SIZE = /^(\d{2,3}(?:\.\d+)?)-(\d{2}(?:\.\d+)?)-(\d{2}(?:\.\d+)?)$/;
```

**Reference:** `engineering-hygiene.md` (validate shape, not just structure); `nextjs-detail.md` (don't swallow `notFound()`)

---

#### ![important](https://img.shields.io/badge/important-orange) Removing UsableNet is fine for localhost, but the report must list it as a production requirement
**Section:** Tags to remove (line 68)
**Category:** accessibility
**Description:** UsableNet is grouped with tracking tags, but it is a user-facing accessibility service, not telemetry. The production-needs list on line 118 leaves it out.
**Why this matters:** A production build could ship without the site's accessibility service.
**Fix:** Mark the row "Removed for POC only; required in production". Add "restore UsableNet (or an approved replacement)" to line 118. Optionally add a Decisions row.
**Reference:** `AEM-FINDINGS.md` line 63

---

#### ![important](https://img.shields.io/badge/important-orange) No git repo, commit boundaries or commit messages
**Section:** Steps (lines 79–89)
**Category:** task-atomicity
**Description:** The folder isn't a git repo and Step 1 has no `git init`. No step says what a committable unit is.
**Why this matters:** "Each step can stop the POC early" has no rollback point, and the diffs behind Step 0 and Step 4 evidence are lost.
**Fix:** Add `git init` and a `.gitignore` entry for `.env.local` to Step 1. Give each code step a commit line with explicit paths and a conventional message, e.g. `feat(poc): add getAemFragment server fetch helper`.
**Reference:** `fed-standards/standards/engineering-hygiene.md`

---

#### ![important](https://img.shields.io/badge/important-orange) `create-next-app` may refuse a folder that already has the plan files
**Section:** Steps row 1 (line 82)
**Category:** file-map-completeness (also raised by task-atomicity)
**Description:** `create-next-app` stops on files outside a small allow-list; `POC-PLAN.md` and `AEM-FINDINGS.md` likely count. Not run to confirm.
**Why this matters:** Step 1 could fail for a setup reason before any code exists.
**Fix:** State the exact command. Either scaffold into a temp folder and move contents up, or move the docs into `docs/` first and update the Decisions row.

---

#### ![important](https://img.shields.io/badge/important-orange) Step 4 bundles three changes, and its Done-when needs Step 5
**Section:** Steps row 4 (line 85)
**Category:** task-atomicity
**Description:** Rewrites, tag filter, and head placement land together. "No request to any host on the remove list" can't be fully checked until the header (which holds the Akamai edge script) is placed in Step 5.
**Why this matters:** One big change is hard to bisect when a 404 or style leak appears.
**Fix:** Split into 4a (rewrites + asset URLs return 200), 4b (filter as a pure function + tests), 4c (head stylesheets and scripts). Move the header half of the vendor check into Step 5.

---

#### ![important](https://img.shields.io/badge/important-orange) Step 7 caching check can't tell hits from misses, and dev mode is the wrong place to measure
**Section:** Steps row 7 (line 88)
**Category:** routing-architect (also raised by testing-strategy)
**Description:** A log inside the helper prints on every call, hit or miss, because caching happens inside `fetch`. `next dev` renders every request and doesn't behave like production for caching.
**Why this matters:** The "one-minute caching like the Java app" claim would go into the report without real evidence.
**Fix:** Run against `next build && next start`. Set `logging: { fetches: { fullUrl: true } }` in `next.config` for HIT/MISS lines. Reload within 60 s (HIT), wait >60 s (one MISS, background revalidate), reload again (HIT, fresh). Confirm `next build` reports `/` and `/tires/[size]` as static/ISR. Optionally add route-level `export const revalidate = 60`.
**Reference:** `fed-standards/standards/_nextjs-preamble.md` (route revalidate → `React.cache` → per-fetch)

---

#### ![important](https://img.shields.io/badge/important-orange) Header checks are mouse-and-visual only; keyboard and ARIA behaviour are untested
**Section:** Success criteria (lines 111–112); Steps row 6
**Category:** accessibility
**Description:** "Menus and search open and close" and Step 6's "click through" check only mouse behaviour. AEM's JS drives keyboard handling and `aria-expanded`, and the plan changes exactly what that JS depends on (load order, stubs, stripped tags).
**Why this matters:** A header can look right and open on click but be unusable by keyboard, and the POC's yes/no would hide it.
**Fix:** Add a criterion: "Header menus, search and mobile nav work by keyboard as on production (Tab, Enter/Space, Escape, focus return); `aria-expanded`/`aria-hidden` toggle the same." In Step 6, repeat the walkthrough keyboard-only and record differences.
**Reference:** WCAG 2.1 SC 2.1.1, 2.4.3, 4.1.2

---

#### ![important](https://img.shields.io/badge/important-orange) "No request leaves localhost" is one Network-tab look on page load
**Section:** Success criteria (line 115)
**Category:** testing-strategy
**Description:** Vendor tags often fire late (timeout, consent callback, scroll, click). The check sits in Step 4, before Step 6's interactions. The criterion covers only remove-list hosts; line 73 asks about any non-Tire Rack host.
**Why this matters:** A kept bundle could report to a vendor after interaction and still pass.
**Fix:** Two layers. Server: `curl -s localhost:3000/tires/225-45-17 | grep -E 'googletagmanager|bat.bing|ScarabQueue|lpTag|merudata|a42cdn|__dcid|akam-sw|clientlibs-analytics'` prints nothing. Client: Network tab with Preserve log and `-domain:localhost`, re-checked at the end of Step 6; save a HAR. Reword the criterion to "no request to any host other than localhost during load and Step 6 interactions".

---

#### ![question](https://img.shields.io/badge/question-purple) Should Step 0 try named User-Agents too?
**Section:** Steps row 0 (line 81)
**Category:** necessity-check
**Description:** The Java client sends `User-Agent: TireRack-Tomcat-<server>`, and `wholesale-next/src/app/actions/aemSdk.ts` sends a fixed custom UA. That hints at an existing Akamai allow rule keyed on UA, which may already answer Open question 1.
**Why this matters:** A plain-UA curl could fail and stop the POC when an existing allow path would have worked.
**Fix:** Curl three times (plain, Tomcat-style, wholesale-style) and record which pass. Ask who set up the wholesale UA whether it's an allowlist entry before escalating.

---

#### ![question](https://img.shields.io/badge/question-purple) Are hydration warnings evidence to record, or something to prevent?
**Section:** Risks row 6 (line 102)
**Category:** standards-compliance
**Description:** Server Components don't stop mismatches: `<html>`/`<body>` still hydrate, and AEM scripts that add classes to `<body>` or insert siblings will trigger React.
**Why this matters:** "Note any warnings" is a note where a structural choice might fit.
**Fix:** State the intent. If evidence: make it a named report category. If prevention: load mutating scripts `afterInteractive`/`lazyOnload`, give each fragment its own wrapper, and add `suppressHydrationWarning` on `<html>`/`<body>` only if AEM is shown to touch them.

---

#### ![question](https://img.shields.io/badge/question-purple) How will style leaks show up on a page with no content of its own?
**Section:** Risks row 7 (line 103); Success criteria line 116
**Category:** testing-strategy
**Description:** The host page is deliberately bare (line 53), so AEM's global resets have nothing to restyle. The leak list would come back empty and look like a pass.
**Why this matters:** An empty result would wrongly suggest AEM's CSS is safe to share a page with.
**Fix:** Add a `/style-probe` route with plain host elements (h1–h3, p, a, button, input, ul, table, a CSS-module div). Screenshot with AEM stylesheets on and off; list computed-style differences. Add to Step 4's Done-when.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Return a discriminated union from `getAemFragment`, and enforce server-only
**Section:** Approach step 1 (line 47)
**Category:** standards-compliance
**Description:** `string | null` can't tell a 403, 404, timeout and network error apart — the distinction Step 0 and Risk 1 depend on. "Server-only" is prose only.
**Fix:**

```ts
type AemFragmentResult =
  | { ok: true; html: string }
  | { ok: false; status: number | 'timeout' | 'network'; path: string };
```

Add `import 'server-only'` (Next resolves it — no new dependency). Keep `AEM_HOST` without `NEXT_PUBLIC_`.
**Reference:** `typescript-conventions.md`; `engineering-hygiene.md` (rung 1)

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) The "failed fetch leaves an empty slot" promise is never tested
**Section:** Approach step 1 (line 47)
**Category:** testing-strategy
**Fix:** Add to Step 3's Done-when: with `AEM_HOST` unreachable and with a bad path that 404s, every route still renders with empty slots and no unhandled error.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Render head stylesheets as JSX `<link>` with React 19 `precedence`
**Section:** Approach step 2 (line 48)
**Category:** routing-architect
**Description:** The plan doesn't say how links reach `<head>`; `dangerouslySetInnerHTML` isn't allowed on `<head>` and would re-add filtered scripts.
**Fix:** Parse `<link rel="stylesheet">` hrefs (after filtering) and render `<link rel="stylesheet" href={href} precedence="aem" />` in source order.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Add a type-check to the Done-when of code steps
**Section:** Steps row 1 (line 82)
**Category:** testing-strategy
**Fix:** Add "`npx tsc --noEmit` passes" to Steps 1, 2 and 4. `next dev` doesn't fail on type errors.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Footer lands (Step 3) before the tag filter exists (Step 4)
**Section:** Steps rows 3–4 (lines 84–85)
**Category:** task-atomicity
**Description:** Footer HTML holds GTM, Bing, dataLayer, gPlatform and DigiCert inline scripts. They likely don't run via `dangerouslySetInnerHTML`, but the plan doesn't say so.
**Fix:** State in Step 3 that inline scripts are inert until Step 4, or strip them in Step 3.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Add an axe comparison against production to the write-up
**Section:** Steps row 8 (line 89)
**Category:** accessibility
**Fix:** Run the axe DevTools extension (no project dependency) on production and on `localhost:3000`; record only issues that appear on localhost.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) Include focus visibility in the style-leak check, and empty `globals.css`
**Section:** Risks row 7 (line 103)
**Category:** accessibility
**Fix:** In Step 4, Tab through header and footer; confirm focus indicators match production. Empty the `create-next-app` `globals.css` so it adds no resets of its own.

---

#### ![suggestion](https://img.shields.io/badge/suggestion-blue) "Matches production visually" has no widths and no artifact
**Section:** Success criteria (line 111)
**Category:** testing-strategy
**Fix:** Name widths (e.g. 375 px and 1280 px). Save side-by-side screenshots of production and localhost per width. List the interactions per width (desktop menu, mobile hamburger, search). Playwright MCP can make it repeatable.

---

#### ![nit](https://img.shields.io/badge/nit-lightgrey) Step 5's Done-when leaves out console errors and hydration warnings
**Section:** Steps row 5 (line 86)
**Category:** testing-strategy
**Fix:** Append "console errors and React hydration warnings (dev build) are recorded for the report".

---

#### ![nit](https://img.shields.io/badge/nit-lightgrey) Step 8 report has no path
**Section:** Steps row 8 (line 89)
**Category:** file-map-completeness
**Fix:** Name it, e.g. `POC-REPORT.md` next to `POC-PLAN.md`.

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) Reading `AEM_HOST` in the root layout must not make the app dynamic
**Section:** Approach (lines 45–48)
**Category:** standards-compliance
**Description:** The design is right: per-fetch `revalidate: 60` keeps routes static/ISR. As the POC grows, don't add `cookies()`/`headers()`/`connection()` to the root layout (e.g. to forward session cookies to AEM) — it makes every route dynamic.
**Reference:** `nextjs-detail.md` — "Never force all routes dynamic"

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) wholesale-next has a server-side AEM wrapper — not reusable here, but its patterns carry over
**Section:** Approach step 1 (line 47)
**Category:** necessity-check
**Description:** `wholesale-next/src/app/actions/aemSdk.ts` uses GraphQL persisted queries, so it can't replace `getAemFragment`. Worth copying: cache tags (`['aem', 'aem:' + path]`) so a later invalidate-on-publish test can call `revalidateTag`, and an explicit User-Agent.

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) In a `[partner]` app this code moves to `[partner]/layout.tsx`
**Section:** Approach step 2 (line 48)
**Category:** routing-architect
**Description:** Root layout is correct for this standalone POC. In wheelrack-next/wholesale-next, the root layout can't read `[partner]`, so fragment fetching would move to `src/app/[partner]/layout.tsx` — where `beforeInteractive` isn't available. Note this in the Step 8 write-up.

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) Dynamic route `params` is a Promise in current Next.js
**Section:** Approach step 5 (line 51)
**Category:** routing-architect

```tsx
export default async function Page({ params }: { params: Promise<{ size: string }> }) {
  const { size } = await params;
  // ...
}
```

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) Keep the fetch helper out of the route tree
**Section:** Steps row 1 (line 82)
**Category:** routing-architect
**Description:** Put it at `src/lib/aem/` (or an `_lib` private folder under `src/app/`) with `import 'server-only'` at the top.

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) Don't let React re-render nodes whose ARIA state AEM controls
**Section:** Risks row 6 (line 102)
**Category:** accessibility
**Description:** AEM JS toggles `aria-expanded` and focus inside the injected containers. A client component above them that re-renders could reset that markup, leaving menus open but announced as collapsed. Keep fragment containers out of client components; after a client-side route change, check `aria-expanded` still matches what's visible.

---

#### ![teaching](https://img.shields.io/badge/teaching-yellow) Link the POC report to the existing AEM + React options doc
**Section:** Success criteria (lines 105–119)
**Category:** necessity-check
**Description:** `wholesale-docs/PLANNED/aem-65-react-integration-plan.md` compares SPA Editor and headless GraphQL. This POC tests a third option (server-side fragment inclusion), and its `.model.json` 404 finding is direct evidence against that doc's Option A on Retail. Cross-link them in Step 8.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Scope table keeps the work small and honest
**Section:** Goal and scope (lines 15–21)
**Category:** file-map-completeness, necessity-check
**Description:** Library, theme, React rebuilds, deployment and single-component fetches are explicitly out, with the last tied to Open question 2. Every step maps to a success criterion; nothing is ride-along work.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Copies the Java app's existing contract instead of inventing one
**Section:** Approach (lines 43–54)
**Category:** necessity-check
**Description:** `getAemFragment` ↔ `CQServiceHandlerImpl.invokeCQ`, 60 s revalidate ↔ the tag cache, selector rules ↔ `SEOTireContent.java`, `s` stub ↔ `headInclude.jsp`. A "yes" says something real about a migration path.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Reusing AEM's server-rendered HTML keeps existing semantics intact
**Section:** Approach (lines 47–53)
**Category:** accessibility
**Description:** No hand-rebuilt widgets, so AEM's existing markup reaches the browser unchanged — the cheapest way to avoid migration a11y regressions.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Layout for site chrome, rewrites for asset paths
**Section:** Approach steps 2 and 4 (lines 48–50)
**Category:** routing-architect
**Description:** Standard App Router split. `/etc.clientlibs`, `/etc/designs`, `/content/dam` can't collide with app routes.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Cheapest-unknown-first ordering with an observable check per step
**Section:** Steps (lines 77–89)
**Category:** task-atomicity, testing-strategy
**Description:** Step 0 is a curl that can end the POC before any code exists, and every step has a concrete Done-when.

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) No client components; fragments stay in Server Components
**Section:** Risks row 6 (line 102)
**Category:** routing-architect

---

#### ![praise](https://img.shields.io/badge/praise-brightgreen) Deferrals have owners and the step they block
**Section:** Open questions (lines 122–126)
**Category:** standards-compliance
**Description:** Out-of-reach fixes are recorded with an owner and reason, and inert personalization is turned into evidence (Step 6) rather than a silent gap.

---

## Summary

**Plan:** POC-PLAN.md
**Repo context:** nextjs-app
**Findings:** 2 blocking, 13 important, 8 suggestion, 3 question, 2 nit, 7 teaching, 7 praise

### Action Items (before implementation)
1. ![blocking](https://img.shields.io/badge/blocking-red) Add a CSP header and filter `<link>`/`src`/`href` tags, not just `<script>` — make vendor requests impossible, not just checked
2. ![blocking](https://img.shields.io/badge/blocking-red) Add a short File map (about 8 entries, including the filter and stubs)
3. ![important](https://img.shields.io/badge/important-orange) Add a fetch timeout to `getAemFragment`
4. ![important](https://img.shields.io/badge/important-orange) Define the landmark / skip-link / `lang` shell in the layout
5. ![important](https://img.shields.io/badge/important-orange) Pick a script-loading strategy that guarantees source order
6. ![important](https://img.shields.io/badge/important-orange) Add `node:test` tests for the tag filter and size parser against saved fixtures
7. ![important](https://img.shields.io/badge/important-orange) Add `generateMetadata` and an `<h1>` to `/tires/[size]`
8. ![important](https://img.shields.io/badge/important-orange) Validate the size shape and `notFound()` on bad input
9. ![important](https://img.shields.io/badge/important-orange) Mark UsableNet as required in production
10. ![important](https://img.shields.io/badge/important-orange) `git init` in Step 1 and define a commit per step
11. ![important](https://img.shields.io/badge/important-orange) Fix the `create-next-app` non-empty-folder problem
12. ![important](https://img.shields.io/badge/important-orange) Split Step 4 into 4a/4b/4c
13. ![important](https://img.shields.io/badge/important-orange) Run Step 7 on a production build with fetch HIT/MISS logging
14. ![important](https://img.shields.io/badge/important-orange) Add keyboard/ARIA checks to the header criteria
15. ![important](https://img.shields.io/badge/important-orange) Make the vendor-request check two-layer and re-run it after Step 6

Questions to answer:
1. ![question](https://img.shields.io/badge/question-purple) Try named User-Agents in Step 0?
2. ![question](https://img.shields.io/badge/question-purple) Hydration warnings — record or prevent?
3. ![question](https://img.shields.io/badge/question-purple) How will style leaks show on a bare page? (add `/style-probe`)

Optional follow-ups:
1. ![suggestion](https://img.shields.io/badge/suggestion-blue) Discriminated-union return + `server-only` for `getAemFragment`
2. ![suggestion](https://img.shields.io/badge/suggestion-blue) Test the empty-slot fallback
3. ![suggestion](https://img.shields.io/badge/suggestion-blue) Head stylesheets as `<link precedence="aem">`
4. ![suggestion](https://img.shields.io/badge/suggestion-blue) `tsc --noEmit` in Done-when
5. ![suggestion](https://img.shields.io/badge/suggestion-blue) Say footer inline scripts are inert in Step 3
6. ![suggestion](https://img.shields.io/badge/suggestion-blue) axe comparison in the write-up
7. ![suggestion](https://img.shields.io/badge/suggestion-blue) Focus visibility check; empty `globals.css`
8. ![suggestion](https://img.shields.io/badge/suggestion-blue) Named widths and screenshot artifacts

### Verdict
**Revise plan first** — 2 blocking issues.
