# Response to frontend-platform-and-aem

Source of truth: this file, in `retail-aem-next-poc-docs` (the copy in `all-code-and-docs` is a duplicate) (the Claude live doc it came from was deleted 2026-12-02, before this update). The misperceptions table here is the maintained one; the copy in `DEPRECATED/RETAIL-AEM-REACT-HYBRID-PLAN.md` is the earlier version.

These are the statements in the brief we would change before it is used for planning. We are not responding to the rest of it here.

## Corrections

| # | The brief says | What we think is accurate | Basis |
| --- | --- | --- | --- |
| 1 | On 6.5 the Universal Editor "only supports the headless case" and "can't edit AEM-rendered (HTL) pages" | Moot as of 2026-12-02: the Universal Editor is out. Its editing interface is Adobe-hosted (experience.adobe.com) on every AEM version; on 6.5 LTS only the editor service can be self-hosted, and the platform will carry no Adobe-hosted dependency. For the record, the brief's claim was never settled: Adobe's [6.5 LTS page](https://experienceleague.adobe.com/en/docs/experience-manager-65-lts/content/implementing/developing/headless/universal-editor/introduction) says "supports only the headless use case" but also that the editor "can edit pages rendered by AEM 6.5 LTS," and does not reconcile the two. No spike is planned. | Platform decision 2026-12-02; Adobe docs, [community post](https://experienceleaguecommunities.adobe.com/t5/adobe-experience-manager-blogs/universal-editor-with-classic-aem-components/ba-p/766233) |
| 2 | Web components "can't be server-rendered, so the header appears just after the page loads" | Stated too absolutely. Tools exist for server-rendering web components (Lit SSR, Stencil's hydrate output). Whether they suit AEM and our setup is for the header spike to show, not a given. | General practice; we have not verified against our setup |
| 3 | AEM's front end "doesn't use the token library, RCL or React, so it's a third styling system" | Retail's AEM pages use a global Retail stylesheet. Whether tokens or SCSS variables sit behind it is unconfirmed. That stylesheet is the likely source of Retail's current look and is the first place to take Retail's values from. | Frontend team (known) |
| 4 | Retail "becomes a fifth consumer of everything the repos publish," and RCL pieces can be published as web components for AEM | RCL has no Retail theme, so it cannot simply be consumed. RCL can be themed with CSS variables and a global theme switch (proven in a POC), but each component's tokens and variables have to be abstracted first. That is labor-intensive and has to be scoped component by component. | Frontend team; POC |
| 5 | Tokens as CSS variables give matching colors, type and spacing everywhere | Tokens supply values only. Which part of a component uses which token, and its spacing and states, live in the component's own styles. A global stylesheet cannot restyle a React component by its ids or classes: class names are generated at build time and React overwrites outside DOM changes. See "Why theming RCL takes real work" in the "How our codebase works" section below. | Frontend team; CSS modules behavior (build config to be confirmed) |
| 6 | An AEM upgrade "decision is coming regardless of retail" | Decided 2026-12-02: 6.5 LTS, on-premise, with no Adobe-hosted dependency. The AEM developer owns the timing. Every Retail option on the table works on LTS, so no Retail step waits on the upgrade. | Platform decision 2026-12-02; AEM developer owns the timing |
| 7 | Module Federation is ruled out, and also "moves the version question rather than answering it" | We agree it is ruled out, on one ground: the Next.js plugin supports only the Pages Router and does not work with React Server Components or Turbopack. The version-question point is an opinion rather than a technical limit, and other micro-frontend techniques are not covered by this ruling. | Next.js SME; [module-federation.io](https://module-federation.io/integrations/framework/nextjs/) |

**Also: design-tokens-common.** The token repo will go away if our requested Figma Enterprise license is approved, because tokens could then be generated from Figma inside the library. That would let token and component changes ship together and help us move faster. The license is requested, not approved. Until then we keep the repo separate because designers push to it directly, so plans should not build more around the separate repo than they have to.

## How our codebase works

Background for the corrections above. There are three separate styling systems today, and none is a global stylesheet that components read from.

| Layer | What it is | How it styles things |
| --- | --- | --- |
| design-tokens-common | Figma (Tokens Studio) to Style Dictionary to SCSS, CSS and JS | Produces variables only: colors, type, spacing. No component styles. Expected to go away if our requested Figma Enterprise license is approved. |
| React Component Library (RCL) | \~40 components, one bundled entry point | Wheelrack and Wholesale ship today as per-theme SCSS modules and CSS outputs. A CSS-variable theme with a global switch has been proven in a POC, but it needs each component's values abstracted into variables. |
| wheelrack-next, wholesale-next | Next.js apps | Import RCL, and also pull RCL's SCSS variables in at build time |
| AEM front end | 63 components, \~90 SCSS files, webpack, HTL | Styled by a global Retail stylesheet. Whether tokens sit behind it is unconfirmed. |

**Why theming RCL takes real work.** The theme switch is the easy part. The labor is in what sits behind it:

1. **Every themeable value must become a variable.** A component's colors, spacing, radii, shadows and states have to be pulled out of its styles and mapped to tokens, one component and one property at a time.
2. **Tokens only supply values.** A token says what the brand blue is; the component's styles decide which part uses it, how large padding is, and what hover looks like. A global stylesheet cannot make those choices.
3. **Component styles are scoped.** RCL uses SCSS modules, so a global sheet cannot target a button's inner parts by name. Theming has to come through variables the component already reads.

So Retail theming is feasible and the groundwork exists, but it is a per-component abstraction effort plus a Retail token set and design sign-off. It is not something existing global style sheets deliver for free.

**What shadow DOM is.** Shadow DOM is a browser feature that gives a component its own private DOM tree, attached to a host element such as `<tr-header>`. The browser enforces two walls:

- **Outside styles cannot reach in.** A selector like `.button { color: red }` in the page's stylesheet does not match anything inside the shadow tree, and the component's own styles do not leak out.
- **Some things pass through on purpose.** CSS custom properties (`--brand-blue`) and inherited properties such as font and color cross the boundary, and the component can expose chosen parts with `::part()` and `<slot>`.

This is why variable-based theming is the sanctioned route: the page sets `--brand-blue` and the component reads it, with no need to know the component's internals. It is also why shadow DOM is harder to theme than light DOM (Q13 in the brief): anything not exposed as a variable, part or slot cannot be changed from outside.

**Why you cannot take over a React component's ids or classes at runtime.** Even without shadow DOM, a page script or AEM stylesheet cannot reliably restyle a React component by grabbing its id or class:

1. **The names are not stable.** With SCSS modules, class names are rewritten at build time into generated names (like `Button_primary__x7f2k`) that can change with every build. A selector written against today's name breaks on the next release. Ids and classes are not a public API.
2. **React owns the DOM it renders.** If a script changes a class, attribute or inner HTML, React does not know. The next re-render overwrites the change, or in Next.js the server-rendered HTML no longer matches what React expects and it throws a hydration mismatch.
3. **Specificity fights.** Overriding component styles from outside means out-ranking them with more specific selectors or `!important`, which is brittle and gets worse with every override.
4. **The component can change inside without warning.** A markup change in RCL, such as an extra wrapper, silently breaks every external selector.

The supported ways in are the props the component exposes, the CSS variables it reads, and, for web components, parts and slots. That is why theming has to be designed into each component rather than added from outside.

To confirm: that RCL's build generates hashed class names. The repo notes say it uses SCSS modules, which normally do.

**Why one global stylesheet cannot span RCL, Next.js and AEM.** A stylesheet is selectors plus values. The values can be shared across all three, as CSS variables generated from tokens. The selectors cannot:

1. **The markup is different.** An RCL button, an AEM Core Component button and a JSP button are three DOM structures. A selector only works against markup it was written for, so one file would hold three sets of rules.
2. **RCL's class names are generated.** SCSS modules rewrite them at build time and they change between builds, so a global sheet has nothing stable to target, and the runtime-override route fails for the reasons above.
3. **RCL's CSS is compiled in.** The apps import RCL's SCSS modules and variables at build time; no component reads a global file at runtime. Only a CSS variable can reach it.
4. **Three build and delivery paths.** AEM compiles clientlibs with hashed URLs and deploys them with AEM; Next.js bundles and splits CSS per route; RCL ships CSS in an npm package through JFrog and Curation. One file would be published three ways, versioned three ways, and owned by three teams.
5. **Global is the bleed-in problem.** Element-level rules in a global sheet (`h1`, `a`, `button`, resets) are what reach into React components today. A bigger shared sheet makes that worse; scoped styles and cascade layers fix it.
6. **It cannot switch themes, and it cannot enter shadow DOM.** RCL's theme switch works through variables; shadow DOM admits custom properties and nothing else.

| Layer | Shareable? | How |
| --- | --- | --- |
| Values: colors, type scale, spacing, radii, shadows | Yes | Tokens compiled to CSS custom properties, one source of truth |
| Font loading | Yes | One @font-face set, loaded by each host |
| Cascade order | Yes, as a convention | CSS layers: tokens, reset, host, content, overrides |
| Resets and element rules | Barely, and dangerously | Keep minimal and layered, or they bleed into every component |
| Component styles (buttons, cards, nav) | No | Each system compiles its own from the shared variables |
| Layout and grid | No | AEM's responsive grid, RCL's layout components and JSP layouts are different systems |

The replacement for "one global stylesheet" is one token set and three stylesheets that read it.

## Other misperceptions to correct

Beliefs that are going around more widely, not only in the brief. Several overlap with the corrections above and are repeated here in plain terms so they can be shared on their own.

| What people may believe | What is true | Source |
| --- | --- | --- |
| Drop RCL into Retail and our existing global stylesheets will theme it | Not by themselves. RCL can be themed with CSS variables and a global theme switch (proven in a POC), but each component's tokens and variables must be abstracted first, which is labor-intensive. | Team knowledge, repo notes |
| Tokens alone will theme the components | Only once components read those tokens as variables. A Retail token set covers the abstracted components; the rest still carry fixed values. | Team knowledge, repo notes |
| AEM can render our React components like its own | One-way only: HTL cannot run inside React, but React can run on AEM pages as web components loaded via a clientlib. | DevOps brief, citing Adobe community docs |
| The Universal Editor gives Marketing the old page-building experience | No, and it is out regardless (2026-12-02): its editing interface is Adobe-hosted, and the platform will carry no Adobe-hosted dependency. The Page Editor is Retail's authoring surface. For the record, Adobe's 6.5 and 6.5 LTS docs say the Universal Editor supports only the headless use case (the LTS page also says it can edit AEM-rendered pages, and does not resolve that), and none of the docs mention Layout Mode, the Style System or the Template Editor, so those would not have come back. | Adobe docs; platform decision 2026-12-02 |
| The SPA Editor is the way to author a React site on AEM | Deprecated as of 6.5.23 and frozen. Nothing new should start on it. | DevOps brief, citing Adobe docs |
| Module Federation will share RCL and the header across apps and AEM | The Next.js plugin supports only the Pages Router, is deprecated, and does not work with React Server Components or Turbopack. It also cannot supply the SCSS variables the apps import at build time. | DevOps brief (citing module-federation.io) and Next.js SME |
| Edge Delivery Services is an option for Retail now | Cloud Service only. Not available on 6.5, and the platform stays on-premise. | DevOps brief, citing Adobe docs |
| Moving to the cloud is required for Retail | No. The platform is 6.5 LTS on-premise with no Adobe-hosted dependency (decided 2026-12-02), and every option on the table works there. The AEM developer owns the timing of the LTS upgrade. | Platform decision 2026-12-02 |
| One global stylesheet shared by RCL, Next.js and AEM will keep them consistent | No. The values (colors, type, spacing) can be shared as CSS variables from tokens; the selectors cannot, because the three systems produce different markup, RCL's class names are generated at build time, and each compiles and ships CSS through its own pipeline. One shared file would be three stylesheets in one, owned by three teams and deployed three ways. What works is one token set read by three stylesheets. See "Why one global stylesheet cannot span RCL, Next.js and AEM" above. | Frontend team; repo notes |
