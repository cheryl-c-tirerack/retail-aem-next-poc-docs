# Retail: AEM + React Integration Options

Source of truth: this file, in `retail-aem-next-poc-docs` (the copy in `all-code-and-docs` is a duplicate) (final version, rev 26, of the Claude live doc, which was deleted 2026-12-02). Written 2026-10-30 and updated with the platform decision; the current planning document is `PLANNED/RETAIL-OPTIONS-REVISITED.md`.

This lists the ways Retail could combine AEM authoring with React components inside the constraints we know today. None is chosen. The AEM platform is decided: 6.5 LTS, on-premise, with no Adobe-hosted dependency.

## Known constraints

Every option below has to respect these. Items marked TBD are not decided, so options are built to work whichever way they go.

| Area | Constraint | Status |
| --- | --- | --- |
| Marketing | Self-service authoring in AEM, ideally with the same components and styling. Tirerack wants Marketing's authoring to stay unchanged | Known goal |
| AEM platform | AEM 6.5 on-premise today, moving to 6.5 LTS on-premise. No Adobe-hosted dependency for the platform, so Cloud Service, Edge Delivery Services and the Universal Editor are out. The AEM developer owns the timing of the upgrade | Decided 2026-12-02 |
| AEM content | 63 HTL site components; header and footer are experience fragments; pages styled by a global Retail stylesheet | Known |
| HTL and React | HTL cannot run inside a React page; React can run on AEM pages through a clientlib, a mount point or a web component | Known |
| Universal Editor | Out. Its editing interface is Adobe-hosted (experience.adobe.com), and the platform will carry no Adobe-hosted dependency. The Page Editor is Retail's authoring surface. For the record: on 6.5 LTS it is documented as headless only, needs a self-hosted editor service, and does not bring back the Template Editor, Style System or Layout Mode | Closed 2026-12-02 |
| Retail components | RCL has no Retail theme. It can be themed with CSS variables and a global theme switch (proven in a POC), but each component's values must be abstracted first. Retail would need its own token set and design sign-off | Known |
| AEM owner's POC | The 63 AEM components work in a Java AEM instance; the work is rebuilding each in React and rolling them up to a Retail component library | POC; details to review |
| Rendering | Pages holding interactive components will be client-rendered. Next.js client components are still pre-rendered on the server, so the real question is which pieces cannot render there | Known, to clarify |
| Packages | Published through Rollup, JFrog and Curation (7-day hold on new versions, install scripts off). Separate repos preferred | Known |
| Tokens | design-tokens-common is expected to go away if Figma Enterprise is approved; requested, not approved | TBD |
| Retail today | A Java (JSP) application that fetches AEM-rendered HTML snippets server-side | Known |

## Options

The options differ on two things: where pages render (AEM, Next.js or both) and where components come from (HTL, a React library, or web components). They are not exclusive; C is A and B combined. Because Marketing's authoring is to stay unchanged, E conflicts with that requirement and is kept only as a fallback. F is ruled out: the Universal Editor's interface is Adobe-hosted.

| Option | What it is | Marketing authoring | AEM version sensitivity | Main risk |
| --- | --- | --- | --- | --- |
| A. AEM renders, React islands | The 63 AEM components are rebuilt in React in a Retail component library (Rollup). Each keeps a thin AEM wrapper: authoring dialog, Sling Model, HTL file that mounts the React component. AEM pages load the library as a clientlib | Page Editor, unchanged | Works on any 6.5 version and on Cloud Service | The cost is 63 rebuilds plus a Retail theme. React has to load once per page, and style clashes with the global Retail stylesheet need a spike |
| B. Route split | AEM keeps marketing pages as HTL. Next.js takes shopping routes (search, product, cart, account) on the same domain, using the Retail-themed React library. Shared tokens and a shared header | Page Editor for marketing pages; content fragments with preview for Next.js pages | Any | Two component sets can drift. Routing, shared login and cart state, SEO, analytics and Adobe Target on both halves, two caches |
| C. Route split with one library (A + B) | Next.js shopping and AEM marketing pages both use the same Retail React library. AEM pages get it through wrappers (A); Next.js installs it from npm | Page Editor, plus preview for Next.js pages | Any | Largest scope, but the most consistent look and the least duplicated code |
| D. Java app stays, React islands added | The JSP application stays. React components arrive as a script-loaded bundle (or web components) mounted into JSP and AEM pages. Header and footer come from the AEM experience fragments | Unchanged | Any | Slowest convergence on the new stack, and JSP pages still need server-side header and fallback handling |
| E. Next.js renders everything, AEM as content source | Marketing pages move to Next.js, reading content fragments from AEM (headless), with preview from draft content | Form-based editing of content fragments, with a live preview. No page building, so it conflicts with unchanged authoring | Any (wholesale already does this on 6.5) | Marketing loses page building, and each component needs a content model |
| F. Next.js renders everything, Universal Editor | Ruled out 2026-12-02: the Universal Editor's interface is Adobe-hosted. Was: as E, but Marketing edits the real page in place in the Universal Editor, with instrumented React components | In-place editing; add, remove and reorder components must be proven. Style choices become content fields. Layout Mode, Style System and Template Editor do not return, so it conflicts with unchanged authoring | Needs service pack 23+, the feature pack or 6.5 LTS, plus a self-hosted editor service and a healthy Dispatcher | Ruled out; no spike |
| G. Web component library | A Retail-only library of components built with a tool such as Stencil or Lit, usable in JSP, AEM and Next.js without a React runtime. AEM keeps thin wrappers | Page Editor, unchanged | Any | A new component codebase beside RCL. Server rendering exists for web components but is untested here. Decide whether to wrap React or rewrite |

Options A, C and D reuse the same pattern, a thin AEM wrapper around a library component. If the AEM owner's POC works as described, it is the cheapest way to test that pattern.

## Where header, footer and nav live

In every option the content stays authored once in AEM, where the header and footer are already experience fragments. The options differ in how it is delivered and how many renderers exist, since each extra renderer is something to keep in sync.

| Option | Delivered as | Rendered by | Renderers to keep in sync |
| --- | --- | --- | --- |
| A | JSON from a Sling Model, or the fragment itself | One React component, mounted by an HTL wrapper | 1 |
| B | JSON or fragment HTML | HTL on AEM pages, a React component on Next.js pages | 2 |
| C | One versioned JSON contract, cached and refreshed on publish | The same library component on both halves | 1 |
| D | Fragment HTML included server-side in JSP, JSON for React islands | JSP and React islands | 2 |
| E, F | JSON from content fragments or the fragment | One React component in Next.js | 1 |
| G | JSON | The same web component tag in JSP, AEM and Next.js | 1 |

Options B, C and D also need login state and the cart count to work on both halves; the current header already shows a cart count. A shared header on server-rendered pages may flash on load if it renders only in the browser, so a server-rendered fallback is worth testing in a spike.

## Ruled out or deferred

- **SPA Editor:** deprecated as of 6.5.23 and frozen. Nothing new should start on it.
- **Module Federation Next.js plugin:** supports only the Pages Router and does not work with React Server Components or Turbopack (Next.js SME and DevOps).
- **Edge Delivery Services:** AEM as a Cloud Service only. It will not; the platform stays on-premise.
- **Headless-only Retail with no page building:** Marketing could not build pages, so it does not fit a marketing-heavy site. Option E is kept only as a stepping stone.
- **Custom editor app:** deferred. It would rebuild layout, validation, preview, permissions, approval, versioning and scheduling that AEM already provides, and would need its own security review. Revisit only if the Page Editor proves insufficient.
- **Tokens Studio syncing directly into the library or a platform repo:** designers would need write access to a code repo.
- **Universal Editor:** its editing interface is Adobe-hosted, and the platform will carry no Adobe-hosted dependency (decided 2026-12-02). The Page Editor is the authoring surface.

## What decides between the options

The quickest first step is to review the AEM owner's POC, since it informs A, C, D and G. F is ruled out, so there is no Universal Editor spike.

| Question | Owner | Options it decides |
| --- | --- | --- |
| What does the POC's package contain, is rendering shared or written twice, and does it work in the Page Editor? | AEM developer | A, C, D, G |
| Closed 2026-12-02: the Universal Editor is out, because its interface is Adobe-hosted | Closed | Nothing now |
| Decided 2026-12-02: 6.5 LTS, on-premise, no Adobe-hosted dependency; the AEM developer owns the timing of the upgrade | AEM developer | Closed; every remaining option works on LTS |
| Which author behaviours must Marketing keep, by page type? | Marketing | A against E and F |
| Which page types are marketing-owned and which are app-owned? | Marketing, frontend | B, C |
| Which of the 63 components does Retail need first, and in what order? | Marketing, frontend | A, C effort |
| Where do Retail's token values come from (the global Retail stylesheet), and which RCL components get abstracted first? | Design, frontend | A, B, C, G |
| How are React components isolated from the global Retail stylesheet on AEM pages? | Frontend | A, C, D, G |
| Which parts of interactive components cannot render on the server? | Frontend | A, C, E, F |
| Can the web tier route paths between AEM and Next.js on one domain? | DevOps | B, C |
| How do Adobe Target and analytics run on React pages? | Marketing, frontend | B, C, E, F |
| Who owns header, footer and nav content in AEM? | Marketing, AEM team | All |
| Is Figma Enterprise approved, and when? | Management | All (tokens) |
| Wrap React as web components, or rewrite with Stencil or Lit? | Frontend | G |
