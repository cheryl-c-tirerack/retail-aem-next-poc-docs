# Retail: AEM + React Options, Full Explanations

Source of truth: this file, in `retail-aem-next-poc-docs` (the copy in `all-code-and-docs` is a duplicate) (the Claude live doc it came from was deleted 2026-12-02, before this update). Reference for the option letters A–H. **These are the only option letters used in this docs folder**; other docs name their choices in words. The current planning document is `PLANNED/RETAIL-OPTIONS-REVISITED.md`, which works in shapes rather than letters.

Nov 4, 2026 · @Cheryl

Each open option (A, B, C, D, G, H) gets its own section below: what it is, the stack it uses, how it works end to end, what Marketing sees, where header, footer and nav live, theming, assumptions, open questions and risks. Nothing is chosen.

## How to read this doc

Every option section uses the same headings so they can be compared. "Assumption" means something we are treating as true without having confirmed it. "Question" means something that must be answered, with a suggested owner. Items marked **(verify)** are claims from Adobe docs, the DevOps brief or the Discount Tire diagram that we have not tested on our own systems.

This doc expands the one-row-per-option table in `DEPRECATED/RETAIL-AEM-REACT-INTEGRATION-OPTIONS.md`. It does not repeat the misperceptions or the codebase education sections; those live in `REFERENCE/RESPONSE-TO-FRONTEND-PLATFORM-AND-AEM.md` and `DEPRECATED/RETAIL-AEM-REACT-HYBRID-PLAN.md`.

## Constraints every option must meet

1. **Marketing authoring stays unchanged.** Tirerack wants authors to keep building and editing pages the way they do today. Decided 2026-12-02: AEM's Page Editor stays.
2. **AEM 6.5 on-premise today, moving to 6.5 LTS on-premise, with no Adobe-hosted dependency (decided 2026-12-02).** Cloud Service, Edge Delivery Services and the Universal Editor are out. The AEM developer owns the timing of the upgrade; core support for 6.5 ends 28 Feb 2027, and no Retail step waits on it.
3. **The Java (JSP) application keeps running** until something replaces it. It fetches AEM-rendered HTML snippets on the server today.
4. **HTL cannot run inside React.** React can run on AEM pages (clientlib, mount point or web component), not the other way round.
5. **RCL has no Retail theme.** Theming it takes per-component abstraction work plus a Retail token set and design sign-off.
6. **Module Federation (Next.js plugin) is ruled out.** It supports only the Pages Router and does not work with React Server Components or Turbopack. Other micro-frontend techniques are not covered by that ruling.
7. **Packages go through Rollup, JFrog and Curation** (7-day hold on new versions, install scripts off). Separate repos are preferred.
8. **SPA Editor, Edge Delivery Services and the Universal Editor are out.** The first is deprecated and frozen; the second is Cloud Service only; the third's editing interface is Adobe-hosted (experience.adobe.com) even when its editor service is self-hosted on 6.5 LTS.

## The stack the options build on

The options differ in how they combine these pieces, so the pieces are described once here. Facts come from the repo notes, the DevOps brief, a read of the public tirerack.com homepage and the Discount Tire diagram. Anything not confirmed against code is marked.

### Tire Rack today

| Piece | What it is | Notes |
| --- | --- | --- |
| AEM 6.5 (on-prem) | Author and Publisher instances, Dispatcher in front. 63 HTL site components, \~90 SCSS files, webpack front-end build, a global Retail stylesheet | Moving to 6.5 LTS on-premise; the AEM developer owns the timing. Homepage path is /content/tirerack/desktop/en/homepage |
| Experience fragments | The header and footer are AEM experience fragments, authored once | Rendered into pages as HTML; a .plain.html rendition exists for each fragment |
| Java (JSP) application | Serves the shopping pages: search, product, cart, account. Login posts to a Java servlet. It fetches AEM-rendered HTML snippets on the server | Cart count is likely read from the Java session (inferred from the page, not confirmed) |
| Third parties on the page | Google Tag Manager, Bing, Scarab personalization, an accessibility overlay, Google ratings, a consent tool | Adobe Target signal on the homepage is weak (verify) |
| Authoring | Marketing builds and edits pages in the Page Editor | Tirerack wants this unchanged |

### Shared front-end packages

| Piece | What it is | Notes |
| --- | --- | --- |
| React Component Library (RCL) | \~40 components, one bundled entry point, published as @tirerack/react-component-library, consumed by wheelrack-next and wholesale-next | Two themes (Wheelrack, Wholesale) as per-theme SCSS modules. Build tool (Rollup or Vite) still to confirm |
| RCL theming | A CSS-variable theme with a global theme switch was proven in a POC | Every themeable value must be abstracted into a variable, component by component. Retail has no theme |
| design-tokens-common | Figma (Tokens Studio) to Style Dictionary to SCSS, CSS and JS | Variables only. Expected to go away if Figma Enterprise is approved; kept separate for now because designers push to it |
| Next.js apps | wheelrack-next and wholesale-next: NextAuth, TanStack Query, Orval-generated API clients | Wholesale already reads AEM content server-side through an AEM SDK (repo notes, not code-reviewed) |
| Package pipeline | Rollup builds, JFrog registry, Curation (7-day hold, install scripts off) | A new Retail library would use the same pipeline |

### How React can reach an AEM page

Three mechanisms recur in the options. Knowing which one an option relies on tells you what breaks.

1. **Clientlib plus a mount point.** An HTL file renders an empty element such as `<div data-component="hero" data-props='{...}'>`. A clientlib script finds these and calls `createRoot(el).render(...)`. React runs only in the browser unless server rendering is added.
2. **Web component wrapper.** The same React code is registered as a custom element (`<tr-header>`). HTL just writes the tag. The element can use shadow DOM (isolated styles) or light DOM (inherits page CSS).
3. **Server-side include.** The Java app or Dispatcher stitches in pre-rendered HTML for a fragment. No client JavaScript is needed for the first paint.

### Who hosts the page

Every page has a **host**: the thing that sends it to the browser. Everything else on the page is a guest. The options mostly differ in who the host is.

```
Today:     Java page (host)        -> AEM HTML snippet (guest, included on the server)
Option H:  Next.js page (host)     -> AEM HTML (guest, injected)
Option A:  AEM page (host)         -> React component (guest, mounted in the browser)
```

| Option | Host |
| --- | --- |
| A | AEM (only for pages AEM serves directly) |
| B | AEM for marketing pages, Next.js for shopping pages |
| C | AEM and Next.js |
| D | Java (and AEM pages) |
| G | AEM, Java and Next.js, each hosting its own pages |
| H | Next.js |

Terms follow the DevOps brief: HTL, clientlib, experience fragment, content fragment, headless, Universal Editor. The brief's "React islands" appears only in its option 3 ("AEM renders everything, with shopping features as React islands in HTL"), and this doc does not use the word for anything else.

### Reference: how Discount Tire does it

From the PB-WEB-HYBRIS deployment diagram (Oct 29 2024) and a look at the live site's network calls on 2026-11-04, so still partly inferred:

- A React single-page app is served as static files from S3 and CloudFront behind a WAF; Lambda and Botify route bots (from the diagram). On the live site the app's JavaScript and CSS arrive as chunked static bundles, and API responses go through CloudFront with no caching.
- The app calls one GraphQL endpoint, `/webapi/discounttire.graph`, with one named operation per query. The home page makes seven: aemContent, CartSummary, StoreByCode, configurations, userLocationByIp, CmsHeaderFooter and CmsHomePage. Other pages call CmsPage. Commerce and content share the same endpoint.
- **Two content paths.** CmsHomePage, CmsHeaderFooter and aemContent return `contentSlots`, each holding `cmsComponents` (HTML snippets and structured items such as tooltip lists). That shape resembles a commerce-platform CMS, which fits the Hybris in the diagram. CmsPage takes a page path and returns the title, meta tags, breadcrumbs, analytics values, `htmlContent` and a `source` field.
- **AEM-rendered HTML comes through CmsPage.** For `/promotions/credit-card`, `source` is `External` and `htmlContent` is about 42 KB of markup carrying AEM signs: `cmp-experiencefragment`, `aem-Grid`, `parbase`, an "AEM Content Page Style Sheet" comment, a `show-in-author-only` rule and Scene7 image URLs. The React app injects it inside its own main element. This is rendered HTML, not the structured JSON that AEM's headless GraphQL returns.
- Hybris on EKS fetches content from AEM Publisher (diagram), and images come from Scene7. We infer that the gateway or Hybris is what calls Publisher; we cannot see that call.
- **The HTML carries its own styles.** Page content brings inline style blocks and class names. Some rules override the app's defaults (a comment says "modify default front-end styles"), and footer snippets use the app's generated class names. This is the fragile part: it only works while the content and the app's CSS are released together.
- **Placeholders.** Footer HTML contains tokens such as `{{email-signup-form}}` and `{{contact-chat-feedback}}`. The app presumably swaps these for React components; we saw the tokens, not the replacement code.
- React owns the shell, header, footer and shopping pages; AEM supplies page bodies and slots as HTML. Tirerack today is the reverse in one respect: the Java app owns the shell and fetches the same kind of AEM HTML.

**Assumption (revised 2026-11-04).** "Make it work like Discount Tire did it" most likely means a React shell that hosts AEM-rendered HTML through a gateway. That keeps AEM authoring page-based, so it is option H below, not a headless content store. Still unverified: how their authors preview pages, whether `source: External` means AEM Publisher, who calls Publisher, and whether their authors use the Page Editor. We cannot see authoring.

## Option A: AEM renders, React components through a clientlib

AEM keeps rendering every page and authors keep the Page Editor. The 63 AEM components are rebuilt in React, packaged in a new Retail component library, and each gets a thin AEM wrapper so it still appears in the editor. This matches the AEM owner's proof of concept as described so far.

**Host: AEM.** This option only reaches pages that AEM serves directly. Pages the Java app renders (including AEM snippets it includes on the server) do not load the React bundle unless the JSP also adds the script, which makes it option D for those pages. Which pages Java wraps and which AEM serves directly is not yet known, and it decides how much of A reaches users.

### Stack

| Layer | Choice |
| --- | --- |
| Page renderer | AEM 6.5 (HTL page templates, Dispatcher, Publisher) |
| Component source of truth | A new Retail React library (working name: Retail RCL), built with Rollup, published to JFrog through Curation |
| AEM side per component | A cq:dialog (authoring dialog), a Sling Model exposing the fields as JSON, and a short HTL file that writes the mount element |
| Delivery to the browser | One clientlib that contains the React runtime, the library bundle and a small bootstrap script |
| Styling | The library's own scoped styles, plus CSS variables for brand values; the global Retail stylesheet keeps styling the HTL pieces |
| Header, footer | Experience fragments, either rendered as before or replaced by one React component fed by JSON |
| Shopping pages | Unchanged (Java app) |

### How it works, step by step

1. **Author drops a component on the page.** In the Page Editor the author sees the same palette and dialogs as today. The component's cq:dialog is unchanged or recreated one to one.
2. **AEM renders a placeholder.** The HTL file calls the Sling Model and writes something like `<div class="retail-react" data-component="HeroTeaser" data-props="{...json...}"></div>`. Authored text can also be written into the markup as a fallback, which helps search engines and first paint.
3. **The page loads the clientlib.** AEM includes one script (a category such as `tirerack.react`). The bootstrap code finds every `.retail-react`, looks up the component by name, parses the props and calls `createRoot(el).render(...)`. Using one script and one React copy per page matters; two copies double the weight and break shared context.
4. **Hydrate or render.** Without server rendering, the placeholder is replaced when React mounts, which can cause layout shift. With a server-rendered fallback, `hydrateRoot` attaches to it. Server rendering for AEM pages would need a Node render step (see questions).
5. **Editor mode.** In the Page Editor, the editing frame must tolerate React replacing the DOM. Components typically render a static preview in author mode (wcmmode=edit), or re-mount when the editor refreshes the component after a dialog save.
6. **Release.** A change to a component is a library version bump and a new AEM build that pulls the version. The library and the AEM project release separately, so the AEM build pins a version.

### What Marketing sees

- Page Editor, templates, policies and the component palette unchanged; this is the strongest answer to "authoring stays unchanged".
- Style System choices and Layout Mode only keep working if each React component honours the same CSS class names the AEM style choices write. This needs to be designed in (see assumptions).
- Preview in the editor shows real React output, which is the same output as the live site.

### Header, footer and nav

Two variants. **A1:** leave the experience fragments as HTL and only share tokens; there is one renderer, but it is not React, so nothing is shared with Next.js. **A2:** one React header component mounted by an HTL wrapper, reading JSON from the experience fragment through a Sling Model. A2 gives one renderer to keep in sync. Account state and cart count must be read in the browser (cookie or a small endpoint) because the page itself is cached at the Dispatcher.

### Theming and styles

The library carries its own styles, so the 63 rebuilds are also where the Retail look is recreated. The global Retail stylesheet is the source of the values; it should not be relied on to style React output. Plan for three isolation levels to be tested in a spike:

1. Scoped class names only. Cheap, but element rules in the global stylesheet (h1, a, button, resets) still bleed in.
2. Scoped class names plus a wrapper reset or CSS cascade layers.
3. Shadow DOM per mounted component. Complete isolation, but the global stylesheet no longer reaches in, so every needed style must be inside the component or passed as variables.

RCL itself is not required here. A Retail library built separately avoids waiting for the RCL abstraction work, at the cost of two libraries.

### Rendering, SEO and performance

AEM output must contain real text for crawlers. Either the HTL writes fallback markup next to the mount element, or the React component is server-rendered. Pure client rendering of marketing copy is the main SEO risk. Bundle size matters because every page carries React; one shared, cached bundle with code splitting by component is the usual answer. Layout shift is avoided by reserving space in the placeholder.

### Assumptions

- The AEM owner's POC shows that wrappers around React components can be edited in the Page Editor. We have not seen it.
- React can be loaded once per page and does not collide with any jQuery or older libraries in the current clientlibs.
- The Dispatcher can cache these pages the same way as today, because personalisation happens in the browser.
- Author-mode previews can be made to work without a custom editor extension.
- Rebuilding 63 components is acceptable scope; not all are needed on day one.

### Questions

| Question | Suggested owner |
| --- | --- |
| Do dialogs and Sling Models carry over unchanged, or does each component change shape? | AEM developer |
| Do Style System choices and Layout Mode still work with React-rendered components? | AEM developer, Marketing |
| Is server rendering needed for SEO, and where would a Node render step run? | Frontend, DevOps |
| Which of the 63 components come first, and which can stay HTL? | Marketing, frontend |
| Which isolation level (scoped, layered, shadow DOM) works against the global Retail stylesheet? | Frontend (spike) |
| One library or reuse RCL? Who owns the Retail theme? | Frontend, design |
| How is the bundle versioned inside the AEM build, and who bumps it? | Frontend, AEM developer |
| What happens in editor mode when React replaces the DOM? | AEM developer (spike) |
| Which pages does AEM serve directly, and which does the Java app wrap? (A reaches only the first kind.) | AEM developer, Java team |

### Risks

The cost is the 63 rebuilds plus a Retail theme. Mixed HTL and React pages risk style clashes. Two copies of React or an uncached bundle slow pages. Editor-mode behaviour is the least predictable part, and it decides whether authoring really is unchanged.

### Choose this if

Authoring must be untouched, pages stay on AEM for now, and the team accepts rebuilding components to get one library shared later with Next.js.

## Option B: Route split

One domain, two renderers. AEM (and the Java app where it still serves pages) keeps the marketing and content routes. A Next.js app takes over the shopping routes (search, product, cart, account) and uses a Retail-themed React library. Which side serves a request is decided at the web tier.

**Host: AEM for marketing pages, Next.js for shopping pages.** AEM pages stay HTL and Next.js pages are plain React.

### Stack

| Layer | Choice |
| --- | --- |
| Marketing pages | AEM 6.5 as today: HTL, Page Editor, Dispatcher |
| Shopping pages | A new Next.js app (App Router or Pages Router: the choice is open, since Module Federation is not used) |
| Components for Next.js | RCL, themed for Retail through the CSS-variable theme switch, or a separate Retail library |
| Routing | Reverse proxy, CDN or Dispatcher rules that send path prefixes to one side or the other |
| Content for Next.js pages | Content fragments or JSON from AEM, fetched server-side; preview from AEM draft content |
| Shared pieces | Tokens as CSS variables; one header data contract; shared session or token for login and cart |

### How it works, step by step

1. **Decide the split.** Paths are assigned to a side, for example `/tires/*`, `/cart`, `/account` to Next.js and `/research/*`, `/deals`, `/about` to AEM. The split should follow who owns the content: marketing-owned pages stay in AEM, app-owned pages go to Next.js.
2. **Route at the edge.** A CDN, load balancer or web server rule forwards by path. Requests for Next.js paths never reach AEM, and the reverse.
3. **Share identity.** A login on one side must be recognised on the other. This usually means a shared cookie domain and one token format, or a session lookup both sides call. The cart count in the header needs the same source on both.
4. **Render the same header and footer on both sides.** Content is authored once in the experience fragments. AEM renders them as it does now (HTL); Next.js fetches the same content as JSON and renders it with a React component. This is two renderers, so a contract test keeps them aligned.
5. **Next.js pages read AEM content.** For slots Marketing controls (a promo banner on the product page, say), Next.js fetches a content fragment or an experience fragment rendition from Publisher at build or request time, and caches it.
6. **Preview.** For Next.js pages Marketing sees changes through a preview mode that fetches draft content from Author. They edit the fragment form, then view the real page.

### What Marketing sees

- Marketing pages: the Page Editor, unchanged.
- Next.js pages: form editing of fragments with preview. They do not drag components around those pages. Where this is not acceptable, the page type stays on AEM.

### Header, footer and nav

Two renderers. The honest cost is keeping HTL and a React component visually identical. Options to reduce drift: generate both from the same tokens, test with screenshot diffs on both sides, or have Next.js fetch the fragment's `.plain.html` rendition and inject it, accepting that its markup is then HTL-authored and styled by the Retail stylesheet (which Next.js must also load). Cart count and sign-in state are read in the browser.

### Theming and styles

The AEM half keeps its global Retail stylesheet. The Next.js half uses RCL (after a Retail theme exists) or a Retail library. Both read the same CSS variables, so brand values stay in sync even though the components differ. RCL's Retail theme requires per-component abstraction work; the first set is the components shopping pages need (header, footer, nav, product cards, buttons, forms, search).

### Rendering, SEO and performance

Next.js pages are server-rendered or statically generated, which is good for SEO and speed. Interactive parts hydrate in the browser. Two caches exist (Dispatcher and the Next.js/CDN layer), so invalidation on content publish has to be wired to both.

### Assumptions

- The web tier can route by path on one domain without breaking cookies or analytics.
- Shopping routes can be rebuilt in Next.js against the same commerce APIs the Java app uses. We have not confirmed those APIs exist as clean services.
- Wheelrack-next and wholesale-next are reference patterns for auth and data fetching, not the code to extend (they are separate apps with separate rules).
- The Java app is replaced route by route rather than all at once.
- Marketing accepts form-based editing on Next.js-owned pages.

### Questions

| Question | Suggested owner |
| --- | --- |
| Can the web tier route paths between AEM, Java and Next.js on one domain? | DevOps |
| Which page types are marketing-owned and which are app-owned? | Marketing, frontend |
| Do commerce APIs exist for search, product, cart and account, or does the Java app own that logic? | Backend, Java team |
| How do login and cart state work across both sides? | Backend, frontend |
| How do Adobe Target, GTM and analytics run on both halves? | Marketing, frontend |
| How is SEO preserved when a URL moves between systems (redirects, canonicals, sitemaps)? | Marketing, frontend |
| What is the preview experience for Next.js pages, and is it good enough? | Marketing, frontend |
| How is publish invalidation wired to both caches? | DevOps, AEM developer |

### Risks

Two component sets can drift. Shared login and cart across systems is the hardest part. SEO can drop when URLs move. Two caches and two deploy pipelines raise operating cost. The Java replacement is a larger project than the AEM work.

### Choose this if

Shopping pages are the pain point, marketing pages are fine as they are, and the team wants the new stack where it adds most value without touching AEM authoring.

## Option C: Route split with one library (A + B)

Shopping routes run on Next.js and marketing routes stay on AEM, as in B, but both halves render from the same Retail React library. AEM pages get it through the wrappers from A; Next.js installs it from npm. This is the end state with the least duplicated code.

**Host: AEM and Next.js.** React components are mounted through a clientlib only on the AEM half (the A part).

### Stack

| Layer | Choice |
| --- | --- |
| Component library | One Retail React library (a themed RCL or a separate Retail RCL), built with Rollup, published through JFrog and Curation |
| AEM pages | HTL pages with thin wrappers that mount library components (option A) |
| Shopping pages | Next.js app that installs the same library (option B) |
| Routing | Path-based routing at the web tier on one domain |
| Shared contract | Versioned JSON for header, footer and nav; tokens as CSS variables |
| Content | Experience fragments and content fragments in AEM, read by both halves |

### How it works, step by step

1. **Build the library once.** Components are written in React with props as their only contract. Each component documents its props as a JSON shape, since AEM will fill them from dialogs.
2. **Two consumers.** The AEM project pins a library version and bundles it into a clientlib. The Next.js app installs the same version as an npm dependency. A version bump reaches both through ordinary releases.
3. **AEM wrapper per component.** Dialog, Sling Model and HTL mount file, as in A. The Sling Model output must match the props shape; a schema test catches mismatches.
4. **Next.js uses the component directly.** Props come from API data or content fragments rather than a dialog.
5. **One header.** The header component reads one JSON contract. The same component runs on AEM pages (mounted) and Next.js pages (imported). One renderer to keep in sync, which is the main benefit over B.
6. **Routing, identity and preview** work as in B.

### What Marketing sees

Page Editor, unchanged, on AEM pages. On Next.js pages, fragment forms with preview. The look is the same on both because the components are the same.

### Header, footer and nav

One React component, one JSON contract, cached and refreshed on publish. The contract is versioned so an AEM change cannot break a Next.js release. Cart count and sign-in state are read in the browser from a shared source.

### Theming and styles

Theming is solved once, in the library: Retail is a token set plus a theme switch value, with every themeable value abstracted. This is the same work whether the library is RCL or a Retail fork of it. The AEM page's global stylesheet only supplies shared variables; the components carry their own look. Isolation tests from A (scoped, layered, shadow DOM) still apply on AEM pages. On Next.js pages there is no clash because the global Retail stylesheet is not loaded.

### Rendering, SEO and performance

Next.js pages are server-rendered. AEM pages need fallback markup or a Node render step as in A. The same library bundle is cached on AEM pages and installed on Next.js, so first-load cost is paid once per side.

### Assumptions

- The library can be written so that it works unchanged both in an AEM clientlib and in Next.js. That includes no Next.js-only imports (next/image, next/link) inside shared components, or wrappers that swap them.
- A single library version can be released on one cadence for both consumers. Breaking changes need a policy.
- Server components in Next.js are not used inside the shared library, because AEM cannot run them. The library uses client-safe components.
- A themed RCL is acceptable as the base, or a separate Retail library is accepted as a second codebase.

### Questions

| Question | Suggested owner |
| --- | --- |
| Is the library RCL (themed) or a new Retail RCL? Who owns it? | Frontend, design |
| Can components import next/image and next/link without breaking AEM? If not, what is the abstraction? | Frontend |
| What is the release cadence, and how are breaking changes handled for two consumers? | Frontend, DevOps |
| Is there a schema test linking each Sling Model to its props type? | Frontend, AEM developer |
| Which components does each side need first? | Marketing, frontend |
| Same open questions as A and B (editor mode, isolation, routing, login, SEO, caches) | Owners as in A and B |

### Risks

It is the largest scope: A plus B, plus library governance. Any shared-component mistake reaches both halves at once. Versioning across the AEM build and the Next.js app needs discipline, or one side lags. If the library choice is wrong early, all consumers pay.

### Choose this if

A and B are both wanted and the team will fund a shared library. It is also the natural long-term shape if the other options are sequenced: start with A or B and converge on C.

## Option D: Java app stays, React components added through a script tag

The JSP application keeps serving pages and keeps fetching AEM-rendered snippets. React arrives as a script-loaded bundle (or as web components) that mounts into chosen spots on JSP and AEM pages. Nothing is replaced wholesale; interactive pieces are upgraded one at a time.

**Host: Java.** The JSP application remains the host and React components are mounted into its pages through a script tag. This fits the current setup, where Java renders pages and includes AEM HTML.

### Stack

| Layer | Choice |
| --- | --- |
| Page renderer | The Java (JSP) application for shopping pages; AEM for content pages and fragments |
| AEM content in Java pages | HTML snippets and experience fragments included server-side, as today |
| React pieces | A Retail library, or RCL after theming, built with Rollup, loaded by a script tag or registered as custom elements |
| Mount points | Elements in JSP or HTL, such as `<div data-component="ProductFilters">` or `<tr-search>` |
| Data | JSON injected by the server into the page, or fetched by the component from an existing endpoint |
| Styling | The global Retail stylesheet remains; the components bring scoped styles or shadow DOM |

### How it works, step by step

1. **Pick one widget.** For example the vehicle selector, the cart count or product filters, where the JSP page is awkward to evolve.
2. **Build it in React.** The component takes props and talks to the existing Java endpoints (or new JSON ones). It does not own the page.
3. **Publish the bundle.** The library builds to one JavaScript file and one CSS file, versioned and published through JFrog, and deployed to a static path the Java app and AEM can both reference (for example through a CDN).
4. **Mount in JSP or HTL.** The server writes the mount element, initial data as JSON, and a script tag. A bootstrap script finds mount points and renders. As an alternative, register custom elements so the JSP only writes a tag.
5. **Server-render the first paint where needed.** Because JSP is already server-rendered, the page can include fallback HTML for each mounted component. React then hydrates or replaces it.
6. **Header and footer** continue to be included from the AEM experience fragments by the Java app. A React header is optional and is mounted like any other.

### What Marketing sees

Nothing changes. AEM authoring is untouched. Java-rendered pages are not authored in AEM today and are not after this either, except for the AEM snippets they include.

### Header, footer and nav

Stays as fragment HTML included on the server, so first paint is fast and there is no flash. Two renderers exist if a React header is added elsewhere (JSP include plus a React header). The simplest version keeps one renderer: the fragment, written by AEM, included by Java.

### Theming and styles

The mounted components have to fit pages that carry the global Retail stylesheet and JSP-specific CSS. The same three isolation levels apply (scoped, scoped plus layers, shadow DOM). Because the host pages are old, resets and element selectors are likely heavier, which raises the chance of clashes. The Retail theme is still needed for any library components used.

### Rendering, SEO and performance

JSP pages keep their current SEO behaviour. The bundle adds JavaScript to each page; keeping the bundle small and cached is the main performance task. Components that update after load (filters, cart) are the best candidates, because they gain interactivity without a full rewrite.

### Assumptions

- The Java app can serve or reference a static bundle and add script tags to its templates.
- The components can reach data through endpoints the Java app already exposes, or new JSON endpoints can be added cheaply.
- Page-level state (cart, login) is held by the Java session and does not need to be shared with a second system.
- Slow convergence on the new stack is acceptable, because the Java app is not being retired in this option.

### Questions

| Question | Suggested owner |
| --- | --- |
| What shopping widgets are the best first React components? | Product, frontend |
| Which Java endpoints return JSON, and which return HTML only? | Java team |
| Can JSP templates add script tags and mount points without a large refactor? | Java team |
| Where is the bundle hosted and cached, and who deploys it? | DevOps |
| What clashes arise with the JSP pages' own CSS and JavaScript (jQuery, resets)? | Frontend (spike) |
| Should the components be plain React mounts or web components? | Frontend |
| What is the long-term plan for the Java app? | Management, Java team |

### Risks

It is the slowest path to a unified stack, and it leaves two systems to maintain indefinitely. React components in old pages are more likely to clash with legacy CSS and JavaScript. Several small bundles on one page can duplicate React. The JSP pages still carry the cost of server-side fallback handling.

### Choose this if

Risk must stay low, the Java app is not going away soon, and the aim is to improve specific interactions rather than replace pages.

## Option G: Web component library

A Retail-only library of components built as standard custom elements, using a compiler such as Stencil or a library such as Lit. The same tags (`<tr-header>`, `<tr-hero>`) work in JSP, AEM pages and Next.js with no React runtime. AEM keeps thin wrappers so authoring is unchanged. This is the option that fits "React owns nothing, everything shares", and the AEM owner has a proof of concept.

**Host: AEM, Java and Next.js, each hosting its own pages.** The custom elements load through a clientlib on AEM pages and a script tag on Java pages, and are ordinary elements in Next.js.

### Stack

| Layer | Choice |
| --- | --- |
| Component tool | Stencil (compiles to web components, with optional React, Angular and Vue wrappers and server-side hydrate output) or Lit (a small runtime library; has a server-rendering package) |
| Output | Custom elements, a loader script, and optionally generated React wrappers for Next.js |
| Packaging | One npm package built and published through Rollup or the tool's own build, JFrog and Curation |
| AEM side | Dialog, Sling Model and an HTL file that writes the custom element with attributes or a JSON property |
| Styling | Shadow DOM by default (isolated), with CSS custom properties and `::part()` for theming; or light DOM for easier inheritance |
| Server rendering | Stencil's hydrate module or Lit SSR, run in Node, where needed **(verify against our setup)** |
| Next.js | Imports the generated React wrappers or uses the tags directly (with client-side registration) |

### How it works, step by step

1. **Write a component once** in the chosen tool with typed properties, events and slots.
2. **Build.** The tool emits the custom elements and a loader. Stencil can also emit React proxies.
3. **Load on any page.** A script tag (or ES module import) registers the elements. JSP and HTL write the tag. Next.js imports the package in a client component, or uses generated wrappers.
4. **Pass data.** Simple values go as attributes, richer data as a JSON property or a script child. Events (add to cart, search submitted) bubble out as DOM events that any host can listen to.
5. **Theme.** The page sets CSS custom properties; components read them. Parts are exposed with `::part()` so hosts can style chosen pieces. Everything not exposed stays private to the component.
6. **Server-render the first paint** if the flash is unacceptable: render the component to HTML (declarative shadow DOM) on the server or in the build and include it, so it displays before JavaScript runs.
7. **AEM authoring.** The HTL file writes `<tr-hero title="..." image="...">`. Authors use the Page Editor as now.

### What Marketing sees

Page Editor, unchanged. Editing frames around custom elements need testing. Style System choices work if they set attributes or classes that the element honours.

### Header, footer and nav

One `<tr-header>` element in JSP, AEM and Next.js, fed by one JSON contract. One renderer. Without server rendering the header appears just after the page loads; with it, it appears with the page. Whether server rendering is practical in the Java app is an open question.

### Theming and styles

Shadow DOM isolates styles both ways, so the global Retail stylesheet cannot clash, and components cannot break the host. The cost is that styling comes only through variables, parts and slots, so Retail's look must be designed into the components. Light DOM is easier to theme but can clash with AEM's SCSS. Tokens work well: custom properties cross the shadow boundary. Next.js apps that already import RCL would use RCL for their own pages; this library would not replace RCL unless chosen to.

### Rendering, SEO and performance

Browser-only web components hide content from crawlers unless the text is also in the HTML. Server rendering support exists for both Stencil and Lit, but integrating it with AEM, the Java app and Next.js is untested here. Bundles are usually small because there is no framework runtime (Lit) or a small one (Stencil), which helps older JSP pages.

### Assumptions

- Stencil or Lit fits our team's skills. Our current stack is React, so this adds a toolchain and a style of coding.
- The AEM owner's POC can show web components working with AEM authoring. We have not seen it.
- Components built once do not also need to be maintained as React in RCL. If both are needed, it is double work.
- Shadow DOM's theming limits are acceptable.
- Next.js can consume the elements without hydration errors (custom elements need client-side registration, and server-rendered declarative shadow DOM needs care).

### Questions

| Question | Suggested owner |
| --- | --- |
| Wrap existing React components as web components, or rewrite in Stencil or Lit? | Frontend |
| Stencil or Lit, and why (SSR, wrappers, bundle size, skills)? | Frontend |
| Shadow DOM or light DOM, given AEM's SCSS and the need for theming? | Frontend, design |
| Is server rendering of the header practical in AEM and Java? | Frontend, Java team |
| How do Next.js pages use the elements without hydration mismatches? | Next.js SME |
| How does the library relate to RCL, and who owns both? | Frontend lead |
| What does the POC contain (framework, authoring, build)? | AEM developer |
| How do editor frames and Style System choices behave around custom elements? | AEM developer (spike) |

### Risks

A new component codebase beside RCL means two sets to maintain. Shadow DOM theming limits need design buy-in. Server rendering is the least proven part. Team skills and hiring are a factor. Wrapping React may bring its runtime back, which cancels the size benefit.

### Choose this if

One component set must run in AEM, Java and Next.js without React, the team accepts a new toolchain, and shadow DOM isolation is valued more than easy styling.

## Option H: React shell hosts AEM-rendered HTML (the Discount Tire pattern)

A React or Next.js application owns the page shell, header, footer and shopping pages. AEM keeps rendering content pages and slots as finished HTML, and a gateway delivers that HTML to the shell, which injects it. Authors keep using AEM as today. This is the Java app's current job (fetch AEM HTML, wrap it in a page) done by React instead of JSP. It is based on what the live Discount Tire site does, so the details of their authoring are inferred.

**Host: Next.js (or a React SPA).** React renders the shell and shopping pages; AEM content is injected HTML, not React. Only the host changes compared with today.

### Stack

| Layer | Choice |
| --- | --- |
| Shell | React SPA (Discount Tire) or Next.js (our choice): layout, header, footer, routing, shopping pages |
| Gateway | A GraphQL or REST layer in front of AEM Publisher and the commerce backend, with operations such as CmsPage(path) and CmsHeaderFooter. Discount Tire's returns `htmlContent`, `documentTitle`, `metaTags`, `breadcrumbs`, `pageAnalytics` and `source` |
| AEM | Unchanged: Page Editor, templates, Core Components, responsive grid, experience fragments; Publisher serves the page body HTML |
| Content CSS | A page-level stylesheet delivered inside the HTML, plus the shell's global styles |
| Interactive bits inside content | Placeholder tokens (for example `{{email-signup-form}}`) replaced by React components at render time (inferred) |
| Analytics | `data-trackidentifier` and `data-trackpayload` attributes in the HTML, read by one delegated listener in the shell (inferred from the markup) |
| Images | Scene7 or the AEM DAM |
| Delivery | Static shell on a CDN, API responses uncached or cached per path |

### How it works, step by step

1. **Route.** The shell matches a URL. App-owned routes (search, product, cart) render React components. Anything else is treated as a content page.
2. **Fetch.** For a content page the shell calls the gateway with the page path. The gateway asks AEM Publisher for the page body (or the HTL output without the site chrome) and returns it with its title, meta tags and breadcrumbs.
3. **Inject.** The shell sets the title and meta tags, then renders the HTML inside its main element (React's dangerouslySetInnerHTML or an equivalent). Styles inside the HTML take effect when it is inserted.
4. **Swap placeholders.** Tokens or marked elements in the HTML are replaced with React components, so forms and widgets work inside authored pages.
5. **Wire analytics and links.** One listener reads tracking attributes. Internal links are intercepted to navigate inside the shell without a reload.
6. **Header and footer** come from experience fragments through a separate operation and render as slots or React components.
7. **Publish.** Authors publish in AEM as before. The next request gets the new HTML; cache lifetimes decide how fast.

### What Marketing sees

If this works like our Java app and AEM today, nothing changes: the Page Editor, templates, components, experience fragments and publishing stay. The risks are in preview: authors need to see their page with the shell's styles. Discount Tire's `show-in-author-only` rule and inline stylesheets suggest the page carries its own CSS so it looks right either way, but we have not confirmed how their authors preview.

### Header, footer and nav

Authored once as experience fragments in AEM, fetched as HTML or structured fields, and rendered by the shell. One renderer in the shell plus the AEM HTML. Cart count and sign-in state belong to the shell and come from the commerce backend.

### Theming and styles

Two sources of CSS meet in one page: the shell's (themed RCL or any library) and the AEM content's own. The AEM stylesheet has to be written against the shell, which is the coupling Discount Tire shows: content rules override app defaults, and some snippets use the app's generated class names. To keep this safe: AEM content should use stable, documented class names (a small content design system), never the shell's generated names; the shell exposes CSS variables for brand values; the content stylesheet is versioned with the shell.

### Rendering, SEO and performance

A client-rendered shell (Discount Tire) fetches content in the browser, so crawlers depend on JavaScript rendering or on a bot-routing layer (their diagram shows Lambda and Botify). A Next.js shell can fetch the HTML on the server and send it in the first response, which avoids that. Responses that are not cached cost a round trip to Publisher per page view.

### Assumptions

- AEM Publisher can return the page body HTML without site chrome (a template or selector for that), and the Java app's current snippet fetch is a precedent. We have not seen how it fetches.
- Authors can preview pages with the shell's styles, or the content stylesheet is self-contained enough to look right alone.
- Interactive content (forms, widgets) can be handled with placeholders and React components.
- Experience fragments render the same HTML in both places.
- The commerce backend can be reached from the shell (the Java app's logic becomes API calls).
- The gateway can be built and run by our team or DevOps.

### Questions

| Question | Suggested owner |
| --- | --- |
| Is the shell React SPA or Next.js, and does it render content on the server? | Frontend, Next.js SME |
| How does the Java app fetch AEM HTML today (URL pattern, selector, caching)? Can the shell reuse it? | Java team, AEM developer |
| What does a gateway add over calling Publisher directly: auth, caching, shaping, one API for commerce and content? | Backend, DevOps |
| How do authors preview with the shell's styles (a preview URL on the shell, or an AEM-side copy of the CSS)? | AEM developer, frontend |
| What is the content design system (class names, utility classes) AEM pages may rely on, and who owns it? | Frontend, design |
| Which interactive pieces need placeholders, and what is the token format? | Frontend |
| How are analytics tracked inside injected HTML? | Marketing, frontend |
| How are SEO and crawlers served: server rendering, or a bot-routing layer as at Discount Tire? | DevOps, frontend |
| What replaces the Java app's pages, and in what order? | Java team, management |

### Risks

Style coupling between the AEM content and the shell is fragile; unscoped content CSS can break the shell and the reverse. Injected HTML cannot use React state without placeholder machinery. Client-rendered content hurts SEO unless the shell renders on the server. A gateway is another service to run. Preview mismatches can erode authors' trust.

### Choose this if

Authoring must stay as it is, the Java app is being retired, and the team wants React to own the shell and shopping pages while AEM keeps rendering content. It is the closest option to the stated requirement "make it work like Discount Tire did it."

## Side by side

A, C, D, G and H keep the Page Editor; B keeps it for marketing pages only. The rows below are for orientation; the sections above carry the reasoning.

| Option | Who renders pages | Component source | Marketing authoring | Renderers for header | Needs AEM change | Biggest unknown |
| --- | --- | --- | --- | --- | --- | --- |
| A. AEM renders, React through a clientlib | AEM | New Retail React library | Page Editor, unchanged | 1 (A2) or 1 non-React (A1) | Wrapper per component | Editor-mode behaviour, 63 rebuilds |
| B. Route split | AEM plus Next.js | Retail theme on RCL for Next.js; HTL on AEM | Page Editor on marketing pages; fragment forms on Next.js pages | 2 | Fragment delivery as JSON | Shared login, cart and routing |
| C. Route split, one library | AEM plus Next.js | One Retail React library | Page Editor, plus fragment forms on Next.js pages | 1 | Wrapper per component | Library governance across two consumers |
| D. Java stays, React through a script tag | Java app and AEM | Library or RCL, as script bundle | Unchanged | 1 to 2 | None beyond snippets | Clashes with legacy JSP CSS and scripts |
| G. Web component library | AEM, Java and Next.js | New Stencil or Lit library | Page Editor, unchanged | 1 | Wrapper per component | Server rendering and shadow DOM theming |
| H. React shell hosts AEM HTML | React or Next.js shell; AEM renders content bodies | Shell library (RCL or Retail library) plus AEM's own HTL | Page Editor, unchanged (preview to confirm) | 1 plus AEM HTML | Body-only output, content CSS rules | Style coupling, preview, SEO if client-rendered |

**Combinations.** A and D can start immediately and need no routing change. B adds the Next.js side. C is A plus B once one library exists. G can replace the library in A, C or D. H is the Java app's pattern with React as the host: React owns the shell and AEM keeps rendering content, so authoring is unchanged.

## Assumptions and questions across all options

The questions that recur most decide the most. The AEM owner's POC unlocks several options, so it comes first.

### Questions, by owner

| Question | Owner | Options it decides |
| --- | --- | --- |
| What does the AEM owner's POC contain (framework, wrappers, authoring in the Page Editor, build)? | AEM developer | A, C, D, G |
| Do Style System, Layout Mode and templates keep working with React or custom-element components? | AEM developer, Marketing | A, C, D, G |
| What happens in editor mode when React or a custom element replaces the DOM? | AEM developer (spike) | A, C, D, G |
| Decided 2026-12-02: 6.5 LTS, on-premise, no Adobe-hosted dependency; the AEM developer owns the timing of the upgrade | AEM developer | Closed; every remaining option works on LTS |
| Which author behaviours must Marketing keep, by page type? | Marketing | A, C, G (what the React components must support) |
| Which page types are marketing-owned and which are app-owned? | Marketing, frontend | B, C |
| Can the web tier route paths between AEM, Java and Next.js on one domain? | DevOps | B, C |
| How do login, cart state and the cart count work across systems? | Backend, frontend | B, C |
| Do commerce APIs exist, or does the Java app own the logic? | Backend, Java team | B, C, D |
| Which of the 63 components does Retail need first? | Marketing, frontend | A, C, G |
| Where do Retail's token values come from, and which RCL components get abstracted first? | Design, frontend | A, B, C, G |
| How are components isolated from the global Retail stylesheet and legacy JSP CSS? | Frontend (spike) | A, C, D, G |
| Is server rendering needed for AEM-served pages, and where would it run? | Frontend, DevOps | A, C, G |
| One library, which one (RCL or new Retail RCL), and who owns it? | Frontend lead | A, C, D, G |
| Wrap React as web components, or rewrite with Stencil or Lit? | Frontend | G |
| How do Adobe Target, GTM and analytics run on React pages? | Marketing, frontend | B, C |
| Does "no Adobe-hosted dependency" cover only the AEM platform, or also Adobe Target and Analytics on the live site? | Management, Marketing | B and H (Target on both hosts), and what replaces it if it goes |
| How is SEO preserved when URLs or renderers change? | Marketing, frontend | B, C |
| Who owns header, footer and nav content in AEM? | Marketing, AEM team | All |
| Is Figma Enterprise approved, and when? | Management | All (tokens) |
| What is the long-term plan for the Java app? | Management, Java team | B, C, D |
| How does the Java app fetch AEM HTML today (URL pattern, selector, caching), and how would authors preview a page with the shell's styles? | Java team, AEM developer | H, D |
| Does Discount Tire's gateway call AEM Publisher itself or through Hybris, and do their authors use the Page Editor? (Ask them; we cannot see it.) | Frontend lead, contact at Discount Tire | H |
| Which pages does AEM serve directly, and which does the Java app wrap? (Decides how much of A reaches users, and where D applies.) | AEM developer, Java team | A, D, H |

### Assumptions to confirm

1. **The AEM owner's POC works as described.** We have not seen it. Options A, C and G lean on it.
2. **"Make it work like Discount Tire did it" is a description of an end state**, not a requirement that authoring change. Option H matches it most closely.
3. **Authoring unchanged** applies to the Page Editor experience, not to the underlying storage. It does not forbid wrappers or new components.
4. **The AEM platform is decided (2026-12-02).** 6.5 LTS, on-premise, no Adobe-hosted dependency. Every option here works on LTS.
5. **RCL internals** (hashed class names, build tool, which components Retail needs) come from repo notes and have not been checked against code.
6. **Wholesale-next shows server-side AEM reads on 6.5**, based on the repo notes, not on a code review.
7. **The public tirerack.com homepage reading** (Java app beside AEM, fragments, jars of clientlibs) is inferred from page HTML, not from the AEM project.
8. **Discount Tire's setup** is read from one deployment diagram and the live site's network calls (2026-11-04). We cannot see its authoring.

### Suggested order of work

1. Review the AEM owner's POC (decides most of A, C, D, G).
2. Confirm whether the no-Adobe-hosted rule also covers Adobe Target and Analytics on the live site (decides how B and H run Target).
3. Ask Marketing for must-keep author behaviours by page type.
4. Get the web tier answer from DevOps, which decides B and C.
5. Pick the first 10 components, abstract them in a Retail theme and test isolation on one AEM page.
