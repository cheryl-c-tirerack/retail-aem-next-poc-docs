# Retail: AEM + React Hybrid Plan

Source of truth: this file, in `retail-aem-next-poc-docs` (the copy in `all-code-and-docs` is a duplicate) (the Claude live doc it came from was deleted 2026-12-02). Status: superseded. Written 2026-10-30 for the 11/5 meeting; the current planning document is `PLANNED/RETAIL-OPTIONS-REVISITED.md`. The platform decision of 2026-12-02 (6.5 LTS, on-premise, no Adobe-hosted dependency) closes the Universal Editor items below, and they are marked where they occur. Kept for the education piece and the proof-of-concept questions; the maintained misperceptions table is in `REFERENCE/RESPONSE-TO-FRONTEND-PLATFORM-AND-AEM.md`.

## What we know and what is open

This document sets out options to work through, not a decision.

**Known:**

- HTL components cannot run inside React, but React or web components can run on AEM pages, so sharing only goes one way.
- RCL can be themed for Retail through the CSS-variable and global theme switch it already supports (proven in a POC). The work is labor-intensive because each component's tokens and variables have to be abstracted.
- Adobe lists AEM 6.5 core support as ending 28 Feb 2027 (per the DevOps brief). Decided 2026-12-02: the platform moves to 6.5 LTS on-premise, with no Adobe-hosted dependency; the AEM developer owns the timing.

**Open:**

- Which AEM version is best for this effort: decided 2026-12-02 (6.5 LTS, on-premise, no Adobe-hosted dependency). Every option below except C works there.
- Which page-rendering split and authoring model to use (options 1-3 and A-E).
- Whether the AEM owner's POC can supply components that are both AEM-authored and installable in Next.js (Option E).
- Whether the Universal Editor can edit instrumented HTL pages on our version: closed 2026-12-02. The Universal Editor is out, because its editing interface is Adobe-hosted.
- Whether web components, or a compiler such as Stencil, is the better way to share components across AEM, the Java pages and Next.js, now that Module Federation is ruled out.

**Also open: design-tokens-common.** The token repo will go away if our requested Figma Enterprise license is approved (Q18), because tokens could then be generated from Figma inside the library. That would let token and component changes ship together and help us move faster. The license is requested, not approved, so the Retail token work should not build more around the separate repo than it has to.

The starting shape in the DevOps brief (route split, AEM page authoring, headless preview) is one candidate that works on 6.5 today. It is not the only one.

Caveat: I have read the DevOps/platform brief and the repo notes (`REFERENCE/AEM-FINDINGS.md` here; `workspace-context.md` in `all-code-and-docs`), not the Retail code or the RCL source. Claims about RCL internals come from the repo notes and should be confirmed against the code before the 11/5 meeting.

## How our codebase works (the education piece)

There are three separate styling systems today: the token library, RCL, and AEM's own front end. RCL can already be themed with CSS variables and a global theme switch (proven in a POC), but components do not pick up a new brand just because a global stylesheet is loaded.

| Layer | What it is | How it styles things |
| --- | --- | --- |
| design-tokens-common | Figma (Tokens Studio) to Style Dictionary to SCSS, CSS and JS | Produces variables only: colors, type, spacing. No component styles. Expected to go away if our requested Figma Enterprise license is approved. |
| React Component Library (RCL) | ~40 components, one bundled entry point | Wheelrack and Wholesale ship today as per-theme SCSS modules and CSS outputs. A CSS-variable theme with a global switch has been proven in a POC, but it needs each component's values abstracted into variables. |
| wheelrack-next, wholesale-next | Next.js apps | Import RCL, and also pull RCL's SCSS variables in at build time |
| AEM front end | 63 components, ~90 SCSS files, webpack, HTL | Styled by a global Retail stylesheet (per team). The DevOps brief says it uses no tokens, RCL or React; whether it uses tokens is unconfirmed. That stylesheet is the likely source of Retail's current look, so it is the first place to check for Retail's real values. |

**Why theming RCL takes real work.** The theme switch is the easy part. The labor is in what sits behind it:

1. **Every themeable value must become a variable.** A component's colors, spacing, radii, shadows and states have to be pulled out of its styles and mapped to tokens, one component and one property at a time.
2. **Tokens only supply values.** A token says what the brand blue is; the component's styles decide which part uses it, how large padding is, and what hover looks like. A global stylesheet cannot make those choices.
3. **Component styles are scoped.** RCL uses SCSS modules, so a global sheet cannot target a button's inner parts by name. Theming has to come through variables the component already reads.

So Retail theming is feasible and the groundwork exists, but it is a per-component abstraction effort plus a Retail token set and design sign-off. It is not something existing global style sheets deliver for free. I have not seen the POC, so its scope and results should be reviewed.

**What shadow DOM is.** Shadow DOM is a browser feature that gives a component its own private DOM tree, attached to a host element such as `<tr-header>`. The browser enforces two walls:

- **Outside styles cannot reach in.** A selector like `.button { color: red }` in the page's stylesheet does not match anything inside the shadow tree, and the component's own styles do not leak out.
- **Some things pass through on purpose.** CSS custom properties (`--brand-blue`) and inherited properties such as font and color cross the boundary, and the component can expose chosen parts with `::part()` and `<slot>`.

This is why variable-based theming is the sanctioned route: the page sets `--brand-blue` and the component reads it, with no need to know the component's internals. It is also why shadow DOM is harder to theme than light DOM (Q13): anything not exposed as a variable, part or slot cannot be changed from outside.

**Why you cannot take over a React component's ids or classes at runtime.** Even without shadow DOM, a page script or AEM stylesheet cannot reliably restyle a React component by grabbing its id or class:

1. **The names are not stable.** With SCSS modules, class names are rewritten at build time into generated names (like `Button_primary__x7f2k`) that can change with every build. A selector written against today's name breaks on the next release. Ids and classes are not a public API.
2. **React owns the DOM it renders.** If a script changes a class, attribute or inner HTML, React does not know. The next re-render overwrites the change, or in Next.js the server-rendered HTML no longer matches what React expects and it throws a hydration mismatch.
3. **Specificity fights.** Overriding component styles from outside means out-ranking them with more specific selectors or `!important`, which is brittle and gets worse with every override.
4. **The component can change inside without warning.** A markup change in RCL, such as an extra wrapper, silently breaks every external selector.

The supported ways in are the props the component exposes, the CSS variables it reads, and, for web components, parts and slots. That is why theming has to be designed into each component rather than added from outside.

I have not confirmed that RCL's build generates hashed class names; the repo notes say it uses SCSS modules, which normally do. Worth checking in the build config before this is presented.

## Misperceptions to correct

| What people may believe | What is true | Source |
| --- | --- | --- |
| Drop RCL into Retail and our existing global stylesheets will theme it | Not by themselves. RCL can be themed with CSS variables and a global theme switch (proven in a POC), but each component's tokens and variables must be abstracted first, which is labor-intensive. | Team knowledge, repo notes |
| Tokens alone will theme the components | Only once components read those tokens as variables. A Retail token set covers the abstracted components; the rest still carry fixed values. | Team knowledge, repo notes |
| AEM can render our React components like its own | One-way only: HTL cannot run inside React, but React can run on AEM pages as web components loaded via a clientlib. | Brief, citing Adobe community docs |
| The Universal Editor gives Marketing the old page-building experience | No, and it is out regardless (2026-12-02): its editing interface is Adobe-hosted, and the platform will carry no Adobe-hosted dependency. The Page Editor is Retail's authoring surface. For the record, Adobe's 6.5 and 6.5 LTS docs say the Universal Editor supports only the headless use case (the LTS page also says it can edit AEM-rendered pages, and does not resolve that), and none of the docs mention Layout Mode, the Style System or the Template Editor, so those would not have come back. | Brief, citing Adobe docs; platform decision 2026-12-02 |
| The SPA Editor is the way to author a React site on AEM | Deprecated as of 6.5.23 and frozen. Nothing new should start on it. | Brief, citing Adobe docs |
| Module Federation will share RCL and the header across apps and AEM | Per DevOps and our Next.js SME: the Next.js plugin supports only the Pages Router, is deprecated, and does not work with React Server Components or Turbopack. It also cannot supply the SCSS variables the apps import at build time. | Brief (citing module-federation.io) and Next.js SME |
| Edge Delivery Services is an option for Retail now | Cloud Service only. Not available on 6.5, and the platform stays on-premise. | Brief, citing Adobe docs |
| Moving to the cloud is required for Retail | No. The platform is 6.5 LTS on-premise with no Adobe-hosted dependency (decided 2026-12-02), and every option on the table works there. The AEM developer owns the timing of the LTS upgrade. | Platform decision 2026-12-02 |

The Module Federation Next.js plugin is ruled out: it supports only the Pages Router and does not work with React Server Components or Turbopack. Even setting that aside, it solves "load a remote component at runtime," but our real problem is version drift and build-time theming. It would add a runtime service to host, version and roll back, and it moves the version question rather than answering it. A narrower tool that fits is web components, which load through a plain script tag and work in AEM, Next.js and the Java pages alike.

## Where common elements live, and how to share

The header and footer are already AEM experience fragments, so AEM is the right home for their content. What changes is how each half renders them.

| Element | Authored in | Delivered as | Rendered by |
| --- | --- | --- | --- |
| Header, footer, nav | AEM experience fragments (single owner, Q8) | Versioned JSON, cached, refreshed on publish | One RCL component, as a React component in Next.js and as a web component on AEM pages |
| Colors, type, spacing | Figma, via tokens repo | CSS variables (a Retail token set) | Everything: AEM SCSS, RCL, apps |
| Shopping widgets (cart count, search) | RCL | Web component bundle as an AEM clientlib | RCL |
| Marketing page body | AEM components | HTL (AEM pages) or content fragments (Next.js pages) | AEM or Next.js |

What we can and cannot share:

- **Can share:** tokens as CSS variables, the header data contract, and RCL pieces wrapped as web components.
- **Cannot share:** HTL components inside React. The 63 AEM marketing components stay HTL, or get rebuilt in React when a page type moves.
- **Trade-offs to decide:** shadow DOM isolates styles but is harder to theme; light DOM themes easily but can clash with AEM's SCSS (Q13). A web component header appears just after page load unless AEM renders a fallback first (Q14).
- **Load React once per page** so AEM pages do not ship a second copy.

## Options for the hybrid

Two decisions: which pages render where, and how Marketing authors. The DevOps brief proposes 1 + A + B as a starting shape, moving page types over as each proves out. Treat that as one candidate until the open questions are answered.

| Option | What it is | Pros | Cons |
| --- | --- | --- | --- |
| 1. Split by route | AEM keeps marketing pages; Next.js runs search, product, cart, account on the same domain | Authoring unchanged; new stack where it adds most | Routing, shared login/cart state, SEO, Target and analytics on both halves, two caches |
| 2. Next.js renders all | AEM is only the content source | One component library and one style system | Largest scope; with the Universal Editor out (2026-12-02), authoring is form-based (B); loses Layout Mode and Style System |
| 3. AEM renders all | Shopping features as React islands inside HTL | Best authoring on day one | Next.js barely used; React bundle and CSS clash risk on AEM pages |
| A. AEM page authoring | Marketing builds pages as today | Zero retraining | Pages need shared tokens and header or they drift from Next.js pages |
| B. Headless plus preview | Content fragments edited in AEM, real page previewed from draft | Small build; standard pattern | Form editing, not page building |
| C. Universal Editor on Next.js | Ruled out 2026-12-02: its editing interface is Adobe-hosted, and the platform carries no Adobe-hosted dependency | Was the closest to page building for React | Closed; no spike |
| D. Custom editor app | Build our own | Fits exactly | A second CMS to maintain; deferred unless the Page Editor proves insufficient |

The self-service piece Marketing cares about is mostly answered by A for pages that stay on AEM. For Next.js pages, set expectations early: authors fill in content and pick variants, they do not drag and resize.

**Option E: one component package that is both AEM-authored and installable in Next.js.** The AEM owner has a proof of concept that rebuilds the 63 existing AEM components in a Java AEM instance, keeping them editable in the AEM editor and exportable as a Rollup-built library, like RCL, that a Next.js page can install. It would be the best result for Marketing, since authoring would not change. It works only if rendering is shared. There are two ways to build it:

- **Shared rendering:** React or web components are the source of truth. AEM gets a thin wrapper per component (authoring dialog, Sling Model that exposes the fields as JSON, and an HTL file that mounts the component). Next.js installs the same package from npm.
- **Duplicated rendering:** AEM components are the source of truth, and the package exports only their JSON and styles. Next.js then needs its own renderer, so each component is written twice and can drift.

Questions to answer before relying on the POC:

1. What does the exported package contain: React components, web components, or only JSON and CSS?
2. Is the rendering code identical on AEM pages and Next.js pages, or written twice?
3. Does it use the Sling Model exporter for the JSON, and is that JSON the contract Next.js reads?
4. Do authors still use the Page Editor with it today (drag, drop, dialogs)? (The Universal Editor is out as of 2026-12-02.)
5. How are tokens and brand styling applied, and can it be themed per brand the way RCL is?
6. How does it overlap with RCL: does it reuse RCL components, duplicate them, or replace them? Who owns the shared tokens?
7. How is React loaded on AEM pages (once per page, bundle size), and are components server-rendered or do they flash on load?
8. Do shadow DOM or scoped styles clash with AEM's ~90 SCSS files (Q13)?
9. How is it built and published: Rollup, versioning, and the JFrog and Curation process RCL uses?
10. Does it work the same on 6.5 LTS, the decided platform (2026-12-02)? The cloud half of the question is closed.
11. How much of the 63-component set is done, and how long did the POC take, as a basis for estimating the rest?

**Answers so far (Next.js SME), by question number:**

1. Proposed: build the components in React inside the AEM project and roll them up with Rollup into a separate Retail component library (a Retail RCL).
2. Open. Needs the AEM owner.
3. Open. Needs the AEM owner.
4. Open. Needs the AEM owner.
5. Theming would be custom for Retail, done inside Option E.
6. Overlap with RCL is not useful until a Retail theme exists, so treat the Retail library as separate for now. Who owns shared tokens is still open.
7. The Next.js pages that hold these components will have to be client-rendered because of user interactions. To clarify: in Next.js, client components are still pre-rendered to HTML on the server and then hydrated, so the question is which pieces genuinely cannot render on the server. On AEM pages the React bundle mounts only in the browser unless server rendering is added.
8. Needs research (below). The AEM styles will probably have to be recreated so they work with components that are nested in AEM containers and exported to Next.js.
9. Yes: it publishes through the same Rollup, JFrog and Curation process as RCL.
10. Open for the LTS service pack; the cloud half is closed.
11. The 63 components already work as AEM components in the POC. The effort is rebuilding each one in React; none of the 63 is rebuilt yet (confirmed 2026-12-02).

**What this changes in Option E:** it is now "rebuild the 63 AEM components in React in a Retail library, themed for Retail, with thin AEM wrappers so authoring keeps working." The main cost is the 63 rebuilds plus the Retail theme, not the export. The AEM wrappers stay: an authoring dialog and a Sling Model per component, and an HTL file that mounts the React component.

**Research: styling React components on AEM pages.** Adobe's knowledge-base article on third-party and SPA components lists a hybrid HTL-with-React pattern, loading the component through a client library, a web component wrapper or a container element ([Adobe KB](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-37206)). Its listed symptoms include missing styles and CSS that does not load. An Adobe community answer recommends building the React code in `ui.frontend`, deploying the JS and CSS as client libraries, and rendering into a mount `div` in the HTL template. That thread does not discuss style conflicts ([community thread](https://experienceleaguecommunities.adobe.com/t5/adobe-experience-manager/non-spa-react-integration-with-aem-project/m-p/735750)). Neither source says how to avoid clashes with AEM's own CSS, so the options below come from general practice and should be tested in a spike.

| Approach | How styles are isolated | Cost or risk |
| --- | --- | --- |
| Components own their styles, using generated (scoped) class names | AEM's class selectors cannot hit them, but the global Retail stylesheet's element rules (`h1`, `a`, `button`, resets) still bleed in | Cheap. Need to audit the global stylesheet for element-level rules |
| Same, plus a wrapper reset or CSS layers | Limits bleed-in from the global stylesheet | Moderate. Layer support and ordering need testing |
| Shadow DOM (React rendered inside a web component) | Complete isolation in both directions | Highest. The global Retail stylesheet no longer applies, so all needed styles must be recreated inside the components or passed as variables |

Your point that the AEM styles must be recreated applies in all three: whichever approach is chosen, each component carries its own look, and the AEM stylesheet only supplies shared variables such as brand colors and type. Note that Adobe's KB article also lists module federation among its micro-frontend options, so Adobe does not rule it out in general; DevOps' and the SME's objection is specific to the Next.js plugin.

## What it takes to theme RCL for Retail

There are three ways to get Retail styling onto RCL components. The first builds on the POC and is the recommended one.

1. **Token-driven theming with the global theme switch.** Retail becomes a token set plus a switch value. The cost is the abstraction work: every token and variable in each component Retail uses. It pays back for any later brand and keeps one codebase.
2. **Add a Retail per-theme module set,** the way Wheelrack and Wholesale ship today, with a `retailIndex.css` output. Less abstraction, but it adds a third copy of every themed style.
3. **Fork components for Retail.** Fast, but it recreates the drift problem we are trying to remove.

Suggested scope: list the RCL components Retail pages actually use (header, footer, nav, product cards, buttons, forms, search first) and abstract those, rather than all ~40. Each needs design input on Retail's look. Existing Wheelrack and Wholesale modules can stay as they are while components migrate one at a time, as long as dual-theme components keep importing every theme module they need.

Open question for the code review: whether RCL's build is Rollup or Vite, since that decides how a third CSS output is produced.

## Phased plan, spikes and questions for 11/5

| Phase | What | Gate |
| --- | --- | --- |
| 0. Answers | AEM platform decided 2026-12-02, 6.5 LTS on-premise (Q3 closed), must-keep author behaviours by page type (Q4, Marketing), route-splitting feasibility (Q5, DevOps), marketing- vs app-owned page types (Q6, Marketing and frontend), header, footer and nav owner (Q8, Marketing and AEM team) | Owners bring answers to Q3-Q6 and Q8 to the 11/5 meeting |
| 1. Spikes | Universal Editor spike (Q10) closed 2026-12-02: the editor is out. Next.js preview against AEM author. Header as a web component on one AEM page. Review the AEM owner's POC (Option E questions). The current spike is defined in `PLANNED/RETAIL-OPTIONS-REVISITED.md` | Results shown to lead authors |
| 2. Foundations | Retail token set as CSS variables; Retail theme for header, footer, nav and the first shopping components in RCL; header JSON contract | Retail theme signed off by design |
| 3. First route split | Shopping routes on Next.js, marketing pages on AEM, shared header, login and cart state | SEO, analytics and Target verified on both halves |
| 4. Move page types | Only the ones Marketing agrees to, as preview proves out | Per page type |

In parallel, the dependency hygiene work from the DevOps brief (upgrade round, Renovate, drop `--legacy-peer-deps`, Changesets for RCL) makes adding Retail as a fifth consumer safe. The AEM platform is decided (2026-12-02): 6.5 LTS, on-premise, no Adobe-hosted dependency. The AEM developer owns the timing of the upgrade, which is outside this plan. Adobe lists core support for 6.5 as ending 28 Feb 2027.

**To confirm with DevOps:** their brief is internally consistent, but the Retail repo, the RCL source and the current RCL build tool were not reviewed here. Review those first, then adjust phases 2 and 3.

**Suggested talking points for Marketing:** page-building on Next.js is form-based, not drag-and-drop (the Universal Editor is out as of 2026-12-02); AEM-authored pages keep working as they do now.
