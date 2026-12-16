# Adobe Target A/B Testing with SSR in Next.js — Plan

**Goal:** Run Adobe Target A/B tests on the server in a Next.js (App Router) app, so each visitor gets
the right version in the first HTML, with no flicker, and pages still cache.

Written 2026-11-30, revised 2026-12-01. Status: planned, not started.

> Audience: engineers building the Next.js retail site, and the people who will explain the
> trade-offs to business.

---

## 1. Short answer for business

Yes, A/B testing with SSR works. It is a normal, supported Adobe Target pattern, and Next.js is a good
fit for it.

The trade-off: tests are built **with developers**, not dragged and dropped. Target's point-and-click
editor (the Visual Experience Composer, VEC) changes the page in the browser, so it can't be used
for server tests. Server tests use Target's **form-based** editor. A developer builds each test slot
once, then marketing runs tests in it from Target.

If business needs VEC, it can still be used on top of the server-rendered page, mainly for AEM
content. <big>**Those tests run in the browser, can flicker, and can't safely change the app (React) parts
of the page.**</big> See section 3.6.

---

## 2. How tirerack.com does it today (for context)

All live testing is **in the browser**. Checked in `retail_desktop` (branch `master`) on 2026-11-30.

- AEM's head fragment loads `clientlibs-analytics.min.js`, which bundles `at.js`
  (`clientCode: "tirerack"`, `pageLoadEnabled: true`, global mbox `target-global-mbox`). It runs on
  every page.
- The page loads, then `at.js` asks Target which version to show and changes the page. <big>**This is where
  flicker comes from.**</big>
- 13 JSPs ask for named mboxes in inline script (`adobe.target.getOffers()` / `applyOffers()`, or old
  `mboxCreate`):

| JSP | Mboxes |
| --- | --- |
| `htdocs/tires/TireSearchResults.jsp` | `PN1595200`, `PN2313200`, `PN2373100` |
| `htdocs/tires/SelectTireSize.jsp` | `PN2332850`, `PN2362550` |
| `htdocs/tires/dg/DecisionGuideContainer.jsp` | `pn1198446` |
| `htdocs/tires/reviews/index.jsp` | `GeoTarget2015_RatingsReviews` |
| `htdocs/WEB-INF/jsps/tires/tests/index.jsp` | `GeoTarget2015_TireTestResults` |
| `htdocs/wheels/CloseUp.jsp` | `PN1685400`, `productPage` |
| `htdocs/accessories/detail.jsp` | `productPage` |
| `htdocs/cart/InstallAndDelivery.jsp` | `PN2203250` |
| `htdocs/ssl/OrderSummary.jsp` | `PN1092544` |
| `htdocs/ssl/OrderConfirmation.jsp` | `orderConfirmPage` |
| `htdocs/landing/Landing.jsp` | `LandingPageTest` (`mboxCreate`) |
| `htdocs/shippingquote/shipQuote.jsp` | `shipQuote` (`mboxCreate`) |
| `htdocs/tires/brand.jsp` | `trackingMbox` (`mboxUpdate`) |

- No mbox is wired into the header, footer or other AEM fragments. But because `at.js` runs on every
  page, a VEC activity could still change them. Only Target admin shows that.
- **Server-side SDK present, not used.** `retail_desktop/classes/com/tirerack/adobetarget/TargetService.java`
  (commit `8153553d7`, 2026-08-06, "Adding Target Server-Side SDK Support") wraps `target-java-sdk`
  with `DecisioningMethod.SERVER_SIDE`. Nothing calls it on `master`. Someone may already be planning
  server-side tests; Next should line up with them.

---

## 3. How to do it in Next.js

### 3.1 The flow

```
Browser
  → proxy.ts  (runs before the page)
      ├─ read or create the visitor's Target IDs (mbox / AMCV cookies)
      ├─ ask Target which version this visitor gets
      ├─ set cookies so the visitor keeps that version
      └─ rewrite the URL to the version path:  /tires/225-45-17  →  /B/tires/225-45-17
  → page / layout for that version (cached per version)
  → finished HTML with the right version, no flicker
```

### 3.2 Picking the version: `proxy.ts`

- Use Adobe's Node SDK (`@adobe/target-nodejs-sdk`) with **on-device decisioning**. The server
  downloads the test rules (an "artifact") on a timer and decides by itself. No call to Adobe per
  visit, so it stays fast.
- If a test needs something on-device decisioning can't do, fall back to **server-side decisioning**
  (one call to Adobe per visit; slower).
- Use the proxy `matcher` so only pages in a running test go through Target.
- Write Target's cookies back on the response, so the visitor's ID and version stick.

### 3.3 Showing the version: a version segment

The version travels in the URL path, not in a cookie the page reads.

```
app/
  [v]/                 ← "A" or "B" (hidden from the visitor by the rewrite)
    layout.tsx         ← can test the header / footer
    tires/[size]/page.tsx
```

- Every page and layout under `[v]` gets the version from `params`.
- **Header and footer tests work** this way, because the layout sits under `[v]` too.
- Visitors still see the normal URL. The rewrite is internal.

What a "B" version can be:

| Kind of content | How B is made |
| --- | --- |
| Next-owned UI (React) | Render a different component, or the same one with different props from the Target offer. |
| AEM content (fragments, content blocks) | Fetch a different AEM path for B. AEM authors both versions. |
| A whole AEM page | Fetch `page.html` for A and an authored `page-b.html` for B. |
| Copy / settings from Target | Use the JSON the offer returns (form-based activity), e.g. `{ "heroTitle": "…" }`. |

### 3.4 Caching

- If a page reads `cookies()` or `headers()`, Next renders it fresh on every request and the page
  cache is lost.
- With the version in the path, each version is just another URL, so it gets **its own cached copy**.
  Two versions = two cached copies per page.
- Only the proxy is per-visitor, and on-device decisioning keeps it cheap.

### 3.5 Reporting

A test is useless without results.

- The server reports to Target which visitor saw which version (the SDK's notifications).
- Conversions (add to cart, orders) are tracked with Adobe Analytics, linked to Target through A4T
  (Analytics for Target). Analytics still runs in the browser.
- The CSP must allow the Adobe Analytics and visitor-ID hosts for the browser side. Server-to-Adobe
  calls don't go through the browser, so CSP doesn't affect them.

### 3.6 If business insists on VEC

SSR is not out. The page is still built on the server. Only the test's change happens later, in the
browser: the server sends version A, then `at.js` turns it into B. This is how tirerack.com works
today.

**Option 1 — `at.js` on top of the SSR page (simplest)**
- Load `at.js` in Next like any other script. VEC works as it does today.
- To hide flicker, `at.js` hides the page until the change is applied (pre-hiding). <big>**The page is blank
  for a moment, which hurts speed (LCP).**</big>

**Option 2 — Hybrid: server asks, browser applies (recommended for VEC)**
- While building the page, the server asks Target for the VEC result (page-load request) and puts the
  answer in the page.
- `at.js` 2.x takes it via `serverState` and applies it right away, with no second trip to Adobe.
  Less flicker and less pre-hiding than option 1.

**Option 3 — Server applies VEC changes to the HTML (custom, not recommended)**
- A VEC change is roughly "find this element, change it to this". In theory the server could apply
  those actions to the HTML before sending it.
- <big>**Custom work, not an Adobe feature, and fragile.**</big> It only makes sense for whole AEM pages passed
  straight through (no React). <big>**On React pages it breaks hydration.**</big>

**The Next.js gotcha (options 1 and 2): VEC vs React**

VEC changes the page's HTML in the browser. <big>**If that HTML belongs to React, React can undo the change
on re-render or report a hydration error when it takes over the page.**</big>

| Area of the page | VEC safe? |
| --- | --- |
| AEM content (fragments, content blocks) dropped in as raw HTML via `dangerouslySetInnerHTML` | **Yes.** React doesn't touch what's inside. |
| Whole AEM pages passed straight through | **Yes.** No React. |
| Next-owned React UI (product grid, cart button, forms) | **No.** Use a server test (section 3.3). |

Also: the CSP must allow `at.js` to reach Target (`<clientCode>.tt.omtrdc.net`) and the Adobe ID and
Analytics hosts.

**Recommendation: use both, and choose per test.**
- **VEC (option 2)** for quick marketing tests on AEM content: copy, images, banners.
- **Server tests (form-based)** for important tests and anything in React UI. No flicker, B is in the
  first HTML.

What to tell business: "You keep VEC, but <big>**VEC tests can flicker and can't safely touch the app
parts of the page.**</big>"

---

## 4. Phases

1. **Spike: one test, one page.** Add the Node SDK and `proxy.ts`, plus a `[v]` segment for one page.
   Test something simple, like a block of AEM copy, with two authored versions. Check: right version
   in the first HTML, the version sticks across reloads, one cached copy per version.
2. **Reporting.** Wire Target notifications and Analytics with A4T. Check that Target shows visits and
   conversions for the spike test.
3. **Header / footer test.** Move the root layout's header/footer under `[v]` and run a test on it.
4. **Whole AEM pages.** Serve A/B versions of a full AEM page.
5. **Process for marketing.** Agree how a new test slot is requested, built and handed to marketing
   in the form-based editor.

---

## 5. Open questions

1. Are form-based activities and on-device decisioning turned on for `tirerack` in Target? Who owns
   Target admin?
2. Will business accept no VEC (point-and-click editor) for server tests?
3. How does AEM author a "B" version: a second fragment/page, or Target offers exported from AEM?
4. Who added `TargetService.java` (2026-08-06), and what was it for? Reuse its Target environments
   (prod 4555, stage 4556, dev 4557)?
5. During migration, should the Java site and the Next site share Target visitor IDs, so a visitor
   keeps the same version across both?
6. Which of today's 13 mbox tests (section 2) are still live and need to move to Next?

---

## 6. Not verified yet

From knowledge, not checked against Adobe's current docs or Next 16's docs:
- The Node SDK name (`@adobe/target-nodejs-sdk`) and its on-device decisioning API.
- That on-device decisioning supports the activity types we need.
- A4T setup for server-side delivery.
- `at.js` 2.x `serverState` (hybrid) details.
- Which runtime Next 16's `proxy.ts` runs on, and whether the Node SDK works there.
