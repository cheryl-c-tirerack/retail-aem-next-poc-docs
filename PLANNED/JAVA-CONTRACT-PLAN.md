# Retail Header: Java App Migration Plan

**Goal:** Move every Java-app call that AEM's header and footer make onto Next.js and the retail BFF (`bff-retail-desktop`), keeping the URLs AEM's JavaScript already calls, so the header works fully with no Java app and no AEM change.

**Spec:** `DEPRECATED/POC-REPORT.md` (Step 6 and "What a production version would need"). Code: `/Users/cherylcarpenter/CODE-tr-repo/retail-aem-next-poc`.

**Tech Stack:** Next.js 16.0.1 App Router route handlers, TypeScript. BFF: `tirerack/bff-retail-desktop` (Java 21, Spring), behind `gateway-retail-desktop`.

Written 2026-11-11. Status: planned, not started. Replaces the earlier fake-data version of this plan.

## Findings this plan is built on

### Sign-in probe (2026-11-11, against dev)

Tried the hardcoded accounts from `wholesale-next/src/constants/testAccounts.json` against the dev password grant (`POST /api/v1/authentication/token`, body `{grantType:"password", username, password, tenantCode}`).

- **A login works:** `bigotest` / `pv1926`, `tenantCode: "WHSL"` → 200 with `accessToken`, `refreshToken`, `expiresIn: 900` (15 min). This proves the grant and the whole session flow can be built and tested end-to-end **now**.
- **Only the `WHSL` tenant answers.** `tenantCode` `RTL`, `RETAIL`, `RD`, `RETAIL_DESKTOP` all returned 404 "Remote call failed". So **retail web customers are not in the dev identity service yet** (confirms open question 2). The POC signs in with a wholesale account on `WHSL`; the retail tenant code is a backend prerequisite, not our work.
- **The display name is NOT in the token.** JWT claims are `sub`, `account_number`, `identity_id`, `tenant_code`, `roles`, `permissions`, `tenant_membership_id`, `sid` — no name, email or vehicle. So `getUser`'s `name`/`email`/`billZip`/vehicle fields need a **profile endpoint that the BFF does not have yet** (confirms open question 1). Those fields are **stubbed** in the POC.

### Which header endpoints need auth (2026-11-11, dev)

| Endpoint | No token | With a token | Verdict |
| --- | --- | --- | --- |
| `GET /api/v1/vehicles/years`, `makes`, `models` | 200 | 200 | **No auth.** Real in the POC |
| `POST /api/v1/search-index/search` | 401 | passes auth (400 on my test body) | Needs **any** bearer token, i.e. a **service** `client_credentials` token — **not** a customer login |

So a customer login is needed **only** to show the signed-in name and that person's cart. The data endpoints (vehicles, search) do not depend on a person being signed in; search uses the shared service token the Java app already used.

**Decision (Cheryl, 2026-11-11):** **Login is stubbed. No real API call is wired to the login.** Sign-in flips a cookie and a stubbed display name — the password grant is **not** called in the POC (we have no retail customer and no retail tenant). Endpoints that need no auth (vehicles → makes/models) are **real**. Endpoints that need a service token we do not have (search results), and everything with no BFF endpoint (cart, profile, suggestions data, brands, sizes), are **stubbed** behind the real URL.

### Where the retail BFF is

| Env | Base URL | Notes |
| --- | --- | --- |
| dev | `https://dev.api.tirerack.com` | `GET /api/v1/vehicles/years` returned 200 from a laptop, no token |
| qa | `https://qa.api.tirerack.com` | Same |
| prod | `https://api.tirerack.com` | Not tested |

- `gateway-retail-desktop` routes `/api/**` to `bff-retail-desktop` (`tirerack/microservice-configurations`, `gateway/gateway-retail-desktop/application.yml` on GitHub `main`, 2026-11-09).
- OpenAPI specs per group at `/api-docs/<group>`: `authentication`, `identity`, `vehicle`, `search-index`, `admin`, `partner`, `secret`, `survey`.
- BFF source: `tirerack/bff-retail-desktop`, branch `develop` (release 0.0.33, 2026-10-26). `main` is an empty skeleton.
- Service-to-service auth today: `retail_desktop` `GatewayClient` gets a bearer token from `POST /api/v1/authentication/token` (`client_credentials`) using the `retail_gateway_key`, caches it, and retries once on 401.
- The local clone of `microservice-configurations` is from 2025-06-20 and does not show any of this; pull it before relying on it.

### What the BFF exposes (develop, 2026-11-11)

| Group | Endpoints | Auth |
| --- | --- | --- |
| authentication | `POST /api/v1/authentication/token`: `grantType` `password` (customer sign-in), `client_credentials` (service), `refresh_token`. Returns `accessToken`, `refreshToken`, `expiresIn`, `sid`, password-change fields | None |
| identity | Create identity, update credentials, reset password with nonce, transfer, membership status, look up username by account number and the reverse | Bearer |
| vehicle | `years`, `makes`, `models`, `clarifiers`, `model-families`, `model-families/winter-tire-sizes`, `fitments`, lookup by YMMC or id | None |
| search-index | `POST /api/v1/search-index/search` | Bearer |
| admin, partner, secret, survey | Member admin, partners, secrets, NPS survey | Bearer |

Not in the BFF: **cart**, **customer profile** (name, email, billing zip, current vehicle), **search suggestions**, **tire brands**, **tire sizes**. Backend services exist for some of these (`service-profile`, `service-catalog-tire`, `service-tire-size-search`, `service-order`, `service-payments`) but the retail BFF does not expose them. There is no cart service.

## Approach

1. **Keep AEM's URLs.** Next.js route handlers answer the exact paths AEM's JavaScript calls, in the Java response shapes. No AEM change. The Java app is retired path by path.
2. **Handlers call the BFF on the server where no auth is needed.** A server-only BFF client (base URL from `BFF_URL`) wraps the no-auth `vehicles` endpoints. Real data, no token. The client leaves a seam for a bearer token (service or user) to be added when a dev key exists.
3. **Login is a stub, no real auth call.** Sign-in flips an httpOnly cookie that records a stubbed signed-in user; the BFF password grant is not called (no retail customer, no retail tenant on dev). The cookie helper's shape (`getSession`, `startSession`, `endSession`) is the seam the real password grant and Auth.js replace later.
4. **Gaps return the Java "empty" shape** (guest user when the cookie is absent, cart count 0, static suggestions, empty brand/size lists) so AEM's JavaScript stays on its normal path. Nothing is faked as real data.

## The contracts

On localhost, `webApplicationBaseURL` is `""`, so every call is same-origin.

| # | Path | Called when | Response AEM's JS expects | BFF today | Phase |
| --- | --- | --- | --- | --- | --- |
| 1 | `POST /register/LoginServlet` | Sign In in the account panel (`validateLogin`) | XML with `<customerName>` on success; AEM then calls #2 and #3 and fires `customerLoggedIn` | ✅ Password grant | 1 |
| 2 | `GET /rest/v1/UserProfileService/getUser` | Every page load, after sign-in | JSONP `callback({"status":"success","data":{UserInfoBean}})`. Reads `loggedIn`, `name`, `email`, `uuid`, `aiAssistData` | ⚠️ Signed-in state yes; name, email, zip, vehicle need a profile endpoint | 1 (partial), 2 |
| 3 | `GET /rest/v1/cartService/getCartDetails` | Every page load, after sign-in | JSONP `callback({"status":"success","data":{"count":N}})` | ❌ No cart service | 2 |
| 4 | `GET /includes/Components/querySuggestions.jsp` | Search icon click; **search bar only opens on success** | JSON array: top 5 searches, then the 10 product categories, then tire brands | ⚠️ Categories are a fixed list in Java; top searches and brands are not in the BFF | 1 (categories), 2 |
| 5 | `GET /includes/Components/getTireMakeModels.jsp` | Enter in search | JSON array of "Make Model" strings | ⚠️ `vehicles/makes` and `models` exist; one flat list needs several calls or a new endpoint | 1 (check), 2 |
| 6 | `GET /includes/Components/getTireBrands.jsp` | Enter in search | JSON array of brand names | ❌ `service-catalog-tire` not exposed | 2 |
| 7 | `GET /includes/Components/getTireSizes.jsp` | Enter in search | JSON array of sizes | ❌ `service-tire-size-search` not exposed | 2 |

JSONP note: contracts 2 and 3 use jQuery JSONP. Same-origin, jQuery fetches by XHR and **runs the body as JavaScript**. The handler validates the `callback` name against `^[A-Za-z_$][\w$.]*$` and returns `application/javascript`; an invalid name gets plain JSON.

`UserInfoBean` fields: `name`, `id`, `email`, `billZip`, `uuid`, `loggedIn`, `loginsuccessful`, `welcomeMessageShown`, `zipCode`, `firstName`, `lastName`, `phoneNumber`, `emarsysString`, `vehicleMake`, `vehicleModel`, `vehicleYear`, `vehicleTrim`, `shipToPostalCode`.

## Phase 1: what the BFF supports today

Each task is one commit with named paths and a `feat(poc): …` message.

1. **BFF client.** `src/lib/bff/client.ts` (server-only): base URL from `BFF_URL`, one retry on 401, 5-second timeout, typed errors. The `vehicles` endpoints need no token; calls that do carry the signed-in user's token (task 4). A service `client_credentials` token is added only if a no-user call needs it (the dev `client_credentials` key is a backend prerequisite, not our work). Done when a server call to `GET /api/v1/vehicles/makes` succeeds from the app.
2. **Types from the BFF spec.** Generate TypeScript types with Orval from `/api-docs/vehicle` (and `/search-index` for later), following wheelrack-next's `api:getConfigs` / `api:orval` scripts (decided 2026-11-11). Dev dependencies install with `jf npm install`. Done when `npx tsc --noEmit` passes with the generated types.
3. **Contract helpers.** `src/lib/java-contract/jsonp.ts` (callback validation, JSONP or JSON) and `types.ts` (`JavaRestEnvelope<T>`, `UserInfo`). Done when `tsc` passes.
4. **Stub session.** A small cookie helper for the POC. `src/lib/session/` reads and writes one httpOnly, `SameSite=Lax` cookie holding a stubbed signed-in user (no tokens, since no real auth call is made). `getSession`, `startSession`, `endSession` are the seam the real password grant + Auth.js replace later. Done when `startSession` sets the cookie and a later request reads it.
5. **Sign-in stub (contract 1).** `src/app/register/LoginServlet/route.ts` accepts the panel's form, **does not call any API**, starts the stub session, and returns the Java XML success shape. A `/poc/sign-out` route clears it. Done when signing in through the account panel shows the signed-in header with no page reload, and sign-out returns it to the guest state.
6. **Who is signed in (contract 2).** `src/app/rest/v1/UserProfileService/getUser/route.ts` returns `loggedIn: true` with a **stubbed** name/email/vehicle when the cookie is present, and the guest shape otherwise. Done when the header shows the stub name after sign-in and the guest state after sign-out.
7. **Search opens (contract 4, part).** `src/app/includes/Components/querySuggestions.jsp/route.ts` returns the 10 product categories (fixed in `KeywordSearch.java` today). Done when the search icon opens the search bar at 1280 px and 375 px and the box lists suggestions.
8. **Make-models (contract 5).** Check whether `vehicles/makes` and `vehicles/models` can build the flat "Make Model" list in a few cached calls. If yes, add the route; if not, record it as a phase 2 BFF request.
9. **Gaps answer politely.** Contract 3 returns count `0`; contracts 6 and 7 return `[]`. This removes the console `SyntaxError`s and keeps AEM's JavaScript on its normal path.
10. **Write-up.** Results section in `DEPRECATED/POC-REPORT.md`, screenshots in `poc-evidence/`, `README.md` updated.

## Phase 2: needs BFF work (backend team)

| Need | Suggested BFF endpoint | Backed by |
| --- | --- | --- |
| Cart count, and the cart itself | `GET /api/v1/cart` (count, items) for the signed-in or guest session | A cart service; none exists. Today the cart lives in the Tomcat session (`savedCart`, `OrderManagerNew`) |
| Customer profile | `GET /api/v1/profile` (name, email, billing zip, current vehicle) | `service-profile` |
| Top searches | `GET /api/v1/search/suggestions` | The `top_searches` table, or `search-index` |
| Tire brands | `GET /api/v1/tires/brands` | `service-catalog-tire` |
| Tire sizes | `GET /api/v1/tires/sizes` | `service-tire-size-search` |
| Make-models list (if task 8 fails) | `GET /api/v1/vehicles/make-models` | `service-vehicle` |

When each lands, its contract route switches from the empty shape to the BFF call. No AEM change.

## Phase 3: pages the header links to (separate plans)

The header navigates to pages that are still Java: the cart (`/cart/HoldingArea.jsp`), search results (`/search.jsp`, which can use `search-index`), brand pages, registration and password reset (`identity` endpoints exist), order tracking. Each is its own migration plan.

## Alternative Phase 2-3: stub / fake data (no backend needed)

We don't have to wait on the BFF for all of it. Most of what Phase 2 feeds the header is **just a list of words**, so we can freeze a snapshot and serve it. The cart is the one real exception.

### Where the legacy data actually comes from

Read from `retail_desktop` on 2026-11-11:

| Contract | Legacy source | Shape | Fakeable? |
| --- | --- | --- | --- |
| `querySuggestions.jsp` | `KeywordSearch.getQuerySuggestions()` — a hardcoded product-category array + top-5 searches + brand list | List of strings | ✅ already stubbed with the category list |
| `getTireBrands.jsp` | `TRUtil.getBrands("tire")` → SQL `SELECT DISTINCT make FROM tire ORDER BY make` | List of strings | ✅ snapshot the list once |
| `getTireSizes.jsp` | `TireUtil.getAllAvailableTireSizes()` → SQL distinct width/ratio/rating/diameter | List of strings like `225/45R17` | ✅ snapshot the list once |
| `getTireMakeModels.jsp` | `TireUtil.getMakesAndModels()` → SQL distinct `make, model` | List of `"Make Model"` strings | ✅ snapshot the list once |
| `getCartDetails` (cart count + cart page) | Session beans `OrderManagerNew`, `SavedCartBean`, `ShipQuoteBean`, plus payment/rebate beans | Live stateful cart engine | ❌ only a fake shell; real shopping needs the backend |

So three of the four lists are plain `SELECT DISTINCT` word lists that rarely change. The cart is a live checkout machine, not data.

### What the alternative does

- **Brands / sizes / make-models:** capture a real snapshot and serve it from a static JSON file (e.g. `src/lib/java-contract/data/*.json`). Each contract route returns the snapshot instead of `[]`. Search then routes real matches on Enter. The route still swaps to the live BFF later with no AEM change — the file just becomes the fallback.
- **Suggestions:** already real enough (category list); optionally fold the snapshot brand list in.
- **Cart (Phase 2 count):** keep `{count: 0}`, or show a fixed fake count for demos. No real add/remove.
- **Cart page (Phase 3):** build a static page that *looks* like the cart with sample line items. It demos the layout; it does not really shop or check out.
- **Search results / brand pages (Phase 3):** render with sample data the same way.

### How to get the snapshot (one decision)

The lists come from a database we can't query from here. Two ways to fill the JSON:

1. **Real snapshot (recommended):** open the live site's `.jsp` endpoints in a browser once (they return the JSON arrays), freeze the output into the data files. Real words. Needs the site reachable.
2. **Hand-written lists:** invent believable brands/sizes. Fast, no site, but the values are made up.

### What this does NOT solve

- A **working cart / checkout** — still needs a real cart service.
- **Live-accurate** brands/sizes — the snapshot drifts as inventory changes until the BFF endpoint exists.
- Any page behind **real auth or pricing**.

## File map (phase 1)

| Action | Path | Purpose |
| --- | --- | --- |
| Create | `src/lib/bff/client.ts` | Server-only BFF client and service token |
| Create | `api/getConfigs.mjs`, `orval.config.*`, `src/lib/bff/generated/` | Orval setup and generated BFF types, following wheelrack-next |
| Modify | `package.json` | `api:getConfigs`, `api:orval`, `api:updateDev` scripts; Orval dev dependencies |
| Create | `src/lib/java-contract/jsonp.ts`, `types.ts` | Java response shapes and JSONP |
| Create | `src/lib/session/` | POC cookie helper: AES-256-GCM encrypted session holding BFF tokens; replaced by Auth.js later |
| Create | `src/app/register/LoginServlet/route.ts` | Contract 1 |
| Create | `src/app/rest/v1/UserProfileService/getUser/route.ts` | Contract 2 |
| Create | `src/app/rest/v1/cartService/getCartDetails/route.ts` | Contract 3 (count 0 until phase 2) |
| Create | `src/app/includes/Components/querySuggestions.jsp/route.ts` | Contract 4 |
| Create | `src/app/includes/Components/getTireMakeModels.jsp/route.ts` | Contract 5 (if task 8 passes) |
| Create | `src/app/includes/Components/getTireBrands.jsp/route.ts`, `getTireSizes.jsp/route.ts` | Contracts 6 and 7 (empty until phase 2) |
| Modify | `.env.local` | `BFF_URL=https://dev.api.tirerack.com`, service credentials, `SESSION_SECRET` (32 random bytes, base64) (git-ignored) |
| Modify | `next.config.ts` | Nothing expected: all calls are same-origin or server-side |
| Modify | `README.md` | Move items out of "Needs the Java app" |

A folder name with a dot (`querySuggestions.jsp`) is a valid App Router segment. If it conflicts, fall back to a rewrite from the `.jsp` path to a plain route.

## Verification

- `npx tsc --noEmit` after each task.
- Playwright MCP at 1280 px and 375 px: header as guest and signed in; account panel sign-in with a good and a bad password; search bar open with suggestions.
- Console: the two `SyntaxError: Unexpected token '<'` errors are gone; no new errors.
- Network: no Java URL returns 404 from localhost; BFF calls happen only on the server (none from the browser); tokens never appear in the browser.
- No automated tests (POC decision).

## Risks

| Risk | If it happens |
| --- | --- |
| The password grant needs a tenant or client id the retail BFF does not document | Ask the BFF owners; check `retail_desktop` for how tenant ids are used (`AuthorizationController` takes `tenantId`) |
| Retail customer accounts are not yet in the identity service the password grant checks | Sign-in fails for real accounts: record it as a phase 2 blocker; test with an account the identity service knows |
| The service credentials (`retail_gateway_key`) live in Vault (`api-key/retail`) and are not available locally | Ask for a dev credential; until then, phase 1 is limited to the no-auth endpoints (`vehicles`, password grant) |
| AEM's sign-in JavaScript expects more XML fields than `customerName`, or extra cookies (`trUUID`, remember-me) | Read `validateLogin` and the `LoginServlet` response fully in task 5; record each extra field |
| A signed-in header calls Java URLs not seen as a guest (wish list, vehicle, order status) | Record each with its status; they become new contracts |

## Open questions

| # | Question | Suggested owner |
| --- | --- | --- |
| 1 | Where does the customer's display name come from after a password-grant sign-in: token claims, an identity lookup, or a new profile endpoint? | `bff-retail-desktop` owners |
| 2 | Are retail web customers already in the identity service behind the password grant, or is that migration still to come? | Identity / authentication team |
| 3 | Is a cart service planned, and where will the cart live without the Tomcat session? | Retail backend / architecture |
| 4 | Can a dev `client_credentials` key for the retail BFF be issued for local use? | DevOps / Vault owners |
| 5 | In production, what routes `/rest/v1/*`, `/includes/*` and `/register/*` to the new app while the Java app still serves other paths (load balancer, Akamai, or Next.js)? | Web Systems / DevOps |
