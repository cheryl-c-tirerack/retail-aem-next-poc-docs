# Retail: Options Revisited

Source of truth: this file, in `retail-aem-next-poc-docs` (the copy in `all-code-and-docs` is a duplicate) (the Claude live doc it came from was deleted 2026-12-02). This is the current planning document; the hybrid plan (2026-10-30) and the option explanations (`REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md`) (2026-11-04) are earlier passes kept for reference. The POC-side decision of 2026-12-02 (`IMPLEMENTED/AEM-AUTHORING-OPTIONS.md`: keep AEM's editor, Next.js renders from `.model.json`, custom components as HTML islands) is the third shape below combined with the one-host shape; that doc names its choices in words; option letters belong only to `REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md`.

A fresh look at the Retail hybrid. The short version: replace the Java host with a Next.js host, keep AEM rendering content, and leave authoring alone. Three shapes are worth pursuing; a two-week spike and a review of the AEM developer's proof of concept decide between them.

## What the problem actually is

Two systems make pages today, on one domain. AEM makes the marketing pages, authored in the Page Editor with 63 HTL components, and serves them whole: the homepage comes straight from AEM's Dispatcher behind Akamai, cached for 12 hours (verified 2026-11-04). The Java (JSP) application makes the shopping pages. Those pages load AEM's design clientlibs for their styling, carry the same header and footer markup as the AEM experience fragments, and pull AEM content snippets. The revamp asks React to take the Java app's job. Nobody has asked React to take AEM's job, and Marketing wants authoring untouched.

So the ask reduces to one sentence: replace the Java host with a React host, and keep AEM as the content renderer.

The goals are the new stack for shopping, shared components and styling where the two systems meet, and authoring unchanged. Anything that asks React to render AEM content, or asks AEM to stop rendering, adds work those goals do not require.

The AEM platform is decided (2026-12-02): 6.5 LTS, on-premise, with no Adobe-hosted dependency. That rules out Cloud Service, Edge Delivery Services and the Universal Editor, and leaves the Page Editor as the only authoring surface. All three shapes below already assume it, and none depends on when the LTS upgrade happens.

Discount Tire confirms this reading. Their React app does what Tire Rack's Java app does: it fetches AEM-rendered HTML through a gateway and places it in a page. Their authoring stays in AEM. The only new ideas there are the gateway in front of AEM and client-side fetching, and the second is a weakness, not a feature.

## Three shapes worth pursuing

All three keep the Page Editor. The first two leave the 63 components as HTL and differ in who serves the marketing pages; they combine, one host for most pages and two hosts for the exceptions. The third rebuilds the components in React and has Next.js render them from AEM's page model; it pulls toward one host.

### One host: Next.js places AEM-rendered content

Next.js serves every page. For a marketing page it fetches the AEM page body and the experience fragments from Publisher on the server and places them inside a React layout built from RCL. Shopping pages are plain Next.js against the Spring Boot BFF. This is the Discount Tire shape with the fetch moved to the server.

| System | Role | What changes |
| --- | --- | --- |
| Next.js | The host. Layout, header, footer, navigation, routing, search, product, cart, account. Uses RCL with a Retail theme | New; replaces the Java app route by route |
| AEM | Renders marketing content: page bodies and experience fragments, as HTML. Page Editor, templates, HTL components as today | Needs a body-only rendering of a page (a template, selector or whatever the Java app already requests). Nothing else |
| Spring Boot BFF | Commerce data for shopping pages | Unchanged |
| Java app | Replaced | Retired route by route behind the same domain |
| RCL | Components for the host and shopping pages | Gets a Retail theme (the abstraction work already scoped) |
| Tokens | Brand values as CSS variables, read by RCL's Retail theme and by the AEM content stylesheet | A Retail token set |
| Edge and load balancers | Akamai at the edge; a pair of HAProxy load balancers behind the firewall, sending paths to AEM, Tomcat or Kubernetes | A backend and path rules for the Next.js entry point (Web Systems) |

**Where the host runs.** As a container on Tire Rack's Kubernetes (Nutanix Kubernetes Platform): built by Jenkins, stored in JFrog, rolled out by Flux when Git changes, inside the data center behind Akamai Site Shield, and mirrored to IAD like the other services. That puts Retail's front end on the container release path, while the Java app stays on the weekly Thursday train until it retires. Routing to it is a backend and path rules on the HAProxy load balancers (or at the Akamai edge), owned by Web Systems.

What this keeps out of the plan: any new editor, any rebuilt marketing components, any headless content modelling, any dependency on the AEM version, and any React running inside AEM pages. What it adds is one contract between the host's CSS and the content's CSS, covered below.

React's role is plain: it is the Java app's replacement. It owns the page and the shopping experience. It does not render AEM content; it places it.

### Two hosts by route: AEM serves marketing pages whole

This is the site's shape today, with the Java app where Next.js would go: Akamai, the edge, passes requests through the firewall to the HAProxy load balancers, and between them the homepage goes to AEM's Dispatcher, which serves it whole, and the .jsp paths go to the Java app on Tomcat. In the new shape the load balancers (or Akamai's rules in front of them) still route by path. Marketing paths go to AEM, which serves the whole page as it does today, header and footer included, rendered by HTL. Shopping paths go to Next.js, which renders them with RCL, including its own React header and footer fed by the same experience fragments. One domain, two renderers.

This needs no AEM change at all beyond exposing the fragments to Next.js. The cost is that two systems render the header, which must stay identical, and that login state and the cart count must be shared across two systems. Both costs are already paid today: the Java pages carry the same header and footer markup as the experience fragments, and the cart count already shows on AEM-served pages. Pages whose URL moves from one host to the other need redirects, and Target and analytics must run on both.

It is the right shape for pages that must be served whole by AEM: pages that rely on Dispatcher caching, on heavy AEM-specific JavaScript, or on preview fidelity that only AEM's own template gives. It is also the fallback if the spike shows the style contract or the body-only rendering is harder than expected.

### AEM authors it, Next.js renders it (the AEM developer's proof of concept)

The 63 components are rebuilt in React, live in the AEM project, and roll up into a library that Next.js installs. Authors build pages in the Page Editor through thin wrappers: a dialog, a Sling Model, and an HTL file that writes a mount point. AEM exports the page as a component tree through the Sling Model Exporter (`.model.json`, which Core Components already support). Next.js fetches the tree on the server and renders each node with the same React component. Inside AEM, the author's preview mounts the same components in the browser through a clientlib, which is what the proof of concept shows. The library's own CSS, shipped in the package, styles everything. That is the shared stylesheet the proof of concept demonstrates, and it works because it is one library's CSS, not a sheet shared by three systems.

What it solves: no style contract, because the host never injects foreign HTML; real components in the author's preview; interactive pieces are just components in the library, so no markers and no web components; no body-only rendering, because the model export replaces it.

What it costs: the 63 rebuilds, a Retail theme for the library and design sign-off; 63 wrappers and Sling Models whose JSON matches each component's props; a clientlib built from the package, so the library version is pinned in AEM and in Next.js and bumped in both; editor-mode behaviour to prove (dialogs, drag and drop, the Page Editor's refresh after a dialog save, Style System classes and Layout Mode carried through the model); and a preview in Author that is client-rendered, so AEM must never serve those pages to the public. The proof of concept proves the pattern; none of the 63 is built yet, so the estimate comes from building the first few.

That last point fixes its place. It fits the one-host shape, where Next.js server-renders the tree. It fits the two-host shape badly, where an AEM-served page would be React mounted in the browser, with no server rendering, so crawlers see mount points and the header appears after load.

The question it answers that nothing else does is whether the Retail library is built on RCL or beside it. Built on RCL primitives with the Retail theme, it is one library for marketing content and shopping pages alike, and drift ends at the root. Built beside RCL, it is a second library to keep aligned.

This is close to what Adobe's SPA Editor did, a JSON page model rendered by React. The difference is that authoring stays in the classic Page Editor through the HTL wrappers, so nothing depends on the SPA Editor and its deprecation does not apply.

### Side by side

|  | One host | Two hosts by route | AEM authors, Next.js renders |
| --- | --- | --- | --- |
| Marketing authoring | Page Editor, unchanged | Page Editor, unchanged | Page Editor through wrappers; dialogs and editor behaviour to prove |
| The 63 components | Stay HTL | Stay HTL | Rebuilt in React, in one library |
| Who serves marketing pages | Next.js, placing AEM bodies | AEM | Next.js, rendering AEM's page model |
| Header and footer renderers | One: React, fed by the fragments | Two: HTL on AEM pages, React on Next.js pages | One: the library component, in Next.js and in the author's preview |
| AEM change | A body-only rendering of a page | None beyond exposing fragments | 63 wrappers and Sling Models, the model export, a clientlib built from the package |
| Style risk | Content CSS meets host CSS on every marketing page | None on AEM pages; drift between the two header renderers | None; one library, one stylesheet |
| Author preview | Same body if the content CSS is self-contained; otherwise a preview route in Next.js | As today | The real components, mounted in the browser in Author |
| Login and cart count | One system once Java retires | Shared across AEM-served and Next.js-served pages, permanently | One system once Java retires |
| SEO | Server-rendered in Next.js | Unchanged on AEM; moved URLs need redirects | Server-rendered in Next.js; AEM must not serve the pages |
| Caches | Dispatcher, the host's cache and Akamai, each needing a flush on publish | Dispatcher and Akamai for AEM pages (flushed on the weekly release today), plus the host's cache for shopping pages | The host's cache and Akamai; the model fetch revalidated on publish |
| Biggest cost | The style contract | Two headers and shared login for good | The 63 rebuilds and the Retail theme |
| What settles it | The spike | Which pages must be served whole by AEM | The proof-of-concept review, and whether it is built on RCL |

## What makes or breaks the one-host shape

Three things, and all three are spike-sized, not project-sized.

**The style contract.** AEM content arrives with its own CSS and has to look right inside the React layout. Today that CSS is AEM's design clientlibs (tirerack-desktop-design), which the Java pages load too, so there is already one shared stylesheet to build the contract from. Discount Tire handles this badly: their content CSS reaches into the app's generated class names, so content and app must ship together. The fix is a small, stable set of documented classes that AEM content may use (a content design system), tokens as CSS variables that both RCL's Retail theme and the AEM stylesheet read, and CSS cascade layers so the host's CSS and the content's CSS have a fixed order. This contract is the only thing the AEM and frontend teams must agree on, and it is versioned with the Next.js app.

**Author preview.** Authors preview in AEM, which renders the page with AEM's own template, not the React layout. If the content CSS is self-contained and the AEM page template loads the same shared variables, the body looks the same in both places and only the chrome differs. If that is not good enough, a preview route in Next.js that fetches from Author is the standard answer. Discount Tire's `show-in-author-only` rule suggests they serve one stylesheet to both views.

**Interactive pieces inside authored content.** A promo with a form, or a vehicle picker an author drops into a page. Discount Tire uses placeholder tokens such as `{{email-signup-form}}` that the app swaps for React components. We can do the same, or build those few pieces as web components loaded through a clientlib, which would also work in AEM preview. This decides whether some marketing widgets must exist twice.

> **Why it comes up.** Injected HTML is inert to React: it has no event handlers, and the clientlib scripts and servlets that drove it are gone or in the way. The host already has React versions of the same widgets for the shopping pages.
>
> **Markers (the Discount Tire way).** The AEM component's HTL writes a marker, such as `{{email-signup-form}}` or `<div data-widget="vehicle-picker" data-make="Audi">`, and the host swaps a React component into its place. One implementation, shared with the shopping pages. Weak in AEM preview, where the author sees a placeholder instead of the widget, and the swap is custom host code.
>
> **Web components.** The HTL writes `<tr-vehicle-picker make="Audi">`; a clientlib registers the element, so it works on AEM-served pages and in the author's preview, and the host loads the same script so the injected tag upgrades itself with no swap. Weak at sharing state with the host (DOM events and attributes rather than props), and an element that wraps React carries its own React copy onto AEM pages. Ownership: the frontend team builds and publishes the elements as a package beside RCL (exporting the elements for AEM and the React components for the host); the AEM developer owns the clientlib that embeds a pinned version, built in ui.frontend, and the HTL components that write the tags. Every version bump is an AEM build, so agree early who bumps the pin and how often.
>
> **When a widget exists twice.** Only if the shopping pages use the React version and marketing content uses a web-component version. Markers avoid that for widgets that appear only inside the host; web components avoid it only if the React side uses the element too, or the element wraps the React component.
>
> **The likely list is short.** The newsletter form, the connect-with-us modal, a vehicle or size picker, and whatever the search layers become. Marketing and the frontend team name the real list and say whether any must also work on an AEM-served page; that answer picks the approach.
>
> **Release cadence.** Anything delivered through an AEM clientlib ships with AEM's deploys on the VM side; anything in the host ships through Flux when Git changes. That favours markers and React in the host for pieces that change often, and web components for pieces that must also render on AEM-served pages.
>
> **The third path, and why not to take it.** The host could keep loading AEM's clientlib JavaScript (the tirerack-desktop-design scripts) so the old behaviour keeps working inside the injected content. It is the least work on day one and a bad idea as a destination. It keeps alive the servlets and JSP layers those scripts call, so the Java app cannot retire. It puts jQuery-era scripts and React on the same DOM: the scripts expect a full page load and run on document ready, which React's client-side navigation never fires; React re-renders overwrite whatever the scripts changed; and server-rendered HTML that the scripts have altered no longer matches what React expects, so it throws hydration errors. It also ships the whole clientlib bundle on every host page for the sake of a few widgets. Treat it as a stopgap only, for a widget not yet rebuilt during migration, with a date to remove it.

## Would a Retail web component library help?

A narrow one would, and a full one would not pay for itself. The narrow version is a small set of Retail-themed custom elements for the chrome and the widgets: header, footer, nav, newsletter form, vehicle picker, the connect-with-us modal. Built with Lit or Stencil without a React runtime, themed through CSS variables from the Retail token set, loaded by a clientlib on AEM, a script tag on Java pages and an import in the host.

| Problem | Narrow web component set | Why |
| --- | --- | --- |
| Interactive pieces inside authored content | Solved | The HTL writes the tag; the element works in preview, on AEM pages and in the host |
| Widgets existing twice | Solved, if the host uses the same elements | One implementation across hosts |
| Two header renderers in the two-host shape | Solved | One header element everywhere, whoever serves the page |
| Style clash for the chrome and widgets | Solved | Shadow DOM keeps the AEM stylesheet and the host CSS out |
| Style contract for authored content | Not touched | The 63 HTL components still produce their own markup, styled by the AEM design clientlibs |
| Body-only rendering and preview of page bodies | Not touched | Those belong to the content, not the widgets |
| Retail theme work | Moved, not removed | Every element's values still come from tokens |

The costs: a second library beside RCL (the shopping pages use RCL, or wrap the elements in React), a new toolchain for a React team, server rendering of custom elements that is unproven on our setup (without it the header on AEM and Java pages appears after load), and state shared with the host through events and attributes rather than props.

The decision follows the shape. In the one-host shape, with few pages served whole by AEM, the header is React anyway and markers cover the handful of widgets, so the library solves a problem that no longer exists. In the two-host shape, with many pages served whole by AEM, the narrow set is the best way to keep one header and one set of widgets across hosts. A full library only pays off if the content components are rebuilt as elements too, which the goals do not require.

## Data fetching and the BFF

Next.js fetches AEM content with its own server-side data fetching: a server component or route handler calls Publisher, caches the result, and revalidates on publish. This is the shape wholesale-next already uses for AEM through its server-only SDK. Nothing from the Java app's code is reused.

The Java app has little to teach here. AEM serves the marketing pages whole today, so the Java app has never needed a page body; what it includes is the header, the footer and content snippets. How it gets those is worth knowing for the fragment contract, but the body-only rendering and the route to it through Dispatcher's cache are questions for the AEM developer.

The Spring Boot BFF keeps serving commerce. Whether AEM content should also pass through it is a separate choice.

| Where AEM content is fetched | When it fits |
| --- | --- |
| Straight from Next.js server code to Publisher | Default. The payload is HTML and nothing is reshaped, so a layer in between adds machinery without adding value |
| Through the Spring Boot BFF | If the backend team wants one place to govern access to Publisher, or if a screen needs commerce and content merged in one call |
| Through a frontend-owned layer (GraphQL or REST) | If wheelrack, wholesale and Retail should share one content API. A freestanding service, not inside one app, so the others are not coupled to its deploys |

Discount Tire merges commerce and content behind one GraphQL endpoint. For us that would duplicate the backend's BFF, so it is not the default.

## Migration

The Java app retires route by route behind one domain. While that happens, three hosts share the domain: Java for routes not yet moved, Next.js for moved routes, and AEM for any marketing pages served whole. The HAProxy load balancers route by path from day one, so the routing work is the same under either shape.

Login state and the cart count have to be shared between Java and Next.js for as long as both serve pages. That is unavoidable in the one-host shape too, so the shared session work is not a reason to prefer one shape over the other; it is only permanent in the two-host shape.

Checkout and card data are walled off for PCI, with tokens and a payment processor. The checkout route moves last, and card capture stays with the walled-off system whichever host renders the page around it.

If a shopping widget must change before its route moves, a React component can be added to a Java page through a script tag. That is a stopgap for the transition, not a destination, and it should not shape the library.

## What to do first

One two-week spike decides whether the one-host shape holds, and a review of the AEM developer's proof of concept decides whether the third shape replaces its content path. In parallel, the questions below go to their owners.

**The spike.** A Next.js page that fetches one AEM page body plus the header and footer fragments from Publisher on the server, loads the content CSS, and sits beside the AEM-rendered original for comparison. It should show: the body-only fetch works; the content looks the same in both places; the fragments render once, in the host; what breaks when the host's CSS and the content's CSS meet.

| Question | Owner | Decides |
| --- | --- | --- |
| How do the Java pages get their header, footer and AEM snippets today: fetched from AEM (which rendition, cached how), or a copy kept in JSP? | Java team | Whether the header exists twice today, and how Next.js gets the fragments |
| Does a body-only rendering of a page exist, or does one need to be added, and how does Next.js fetch it through Dispatcher's cache rather than from Publisher directly? | AEM developer | The only AEM change in the one-host shape, and what Next.js asks AEM for |
| Which pages does AEM serve directly today, and which does the Java app wrap? | AEM developer, Java team | Which pages need the two-host shape, and the migration order |
| How do authors preview, and would a preview route in Next.js be acceptable? | Marketing, AEM developer | The preview answer |
| Which interactive pieces appear inside authored content? | Marketing, frontend | Placeholders or web components |
| Which RCL components do the host and shopping pages need first? | Frontend, design | Retail theme scope |
| Can Web Systems add a backend for the Next.js entry point on Kubernetes to the HAProxy load balancers (or a rule at the Akamai edge) and move routes to it one at a time, and how is login shared across hosts? | Web Systems, backend | Migration, and the two-host shape |
| Today the AEM developer flushes the cache on the weekly release. In the one-host shape, how does a mid-week AEM publish reach Dispatcher, the host's cache and Akamai? | AEM developer, Web Systems | Cache invalidation under the one-host shape |
| Where does card capture happen today (hosted fields, redirect, walled-off pages), and what keeps the host out of PCI scope? | Backend, Web Systems | Checkout migration order |
| Does the proof of concept render the same React code in AEM preview and in Next.js, or is anything written twice? Does it use the Sling Model Exporter, and is that JSON the contract? | AEM developer | Whether the third shape has one implementation and a contract |
| Do the Page Editor's dialogs, drag and drop, refresh after save, Style System classes and Layout Mode work with the mounted components? | AEM developer, Marketing | Whether authoring is really unchanged in the third shape |
| Is the proof of concept's shared stylesheet the library's own CSS or a page-level global sheet, and is the library built on RCL or beside it? | AEM developer, frontend | One library or two |

**Then, in order.**

1. Content CSS contract: stable classes, shared variables, cascade layers. Agreed by the AEM and frontend teams.
2. Retail token set and the Retail theme for the first RCL components: header, footer, nav, buttons, forms.
3. The Next.js host with header, footer and navigation, placing one marketing page.
4. The first shopping route against the Spring Boot BFF, routed to Next.js on the same domain.
5. Java retired route by route; marketing pages placed by the host as each is verified, or left to AEM where they must be served whole.

Dependency hygiene for the shared packages (an upgrade round, Renovate, Changesets for RCL) runs alongside and is unaffected by this choice. The move to 6.5 LTS stays with the AEM developer; no step here depends on its timing.

## Assumptions and caveats

1. **The Java app fetches AEM content on the server.** Observed on /tires/sizes/index.jsp: the experience fragments' header and footer markup without AEM's grid wrappers, the same AEM modal content path, AEM design clientlibs and DAM images. Whether that markup is fetched from AEM or kept as a JSP copy is unconfirmed, and a page-body fetch was not observed; it comes from the team's description. The Java team can settle both.
2. **Discount Tire's authors use the Page Editor.** Inferred from AEM-rendered markup in their `CmsPage` responses (`cmp-experiencefragment`, `aem-Grid`, an "AEM Content Page Style Sheet" comment). We cannot see their authoring or preview.
3. **The content CSS can be made self-contained enough** that the body looks the same in AEM preview and in the host. If not, a preview route in Next.js is the fallback.
4. **Commerce logic is reachable through the Spring Boot BFF.** If parts of it live only in the Java app, those routes migrate last.
5. **RCL's Retail theme is still real work**, scoped to the components the host and shopping pages use, not all forty.
6. **Wholesale-next's server-side AEM fetch is a usable precedent.** From the repo notes, not a code review.
7. **No AEM version dependency.** A body-only rendering is plain HTL and Sling, available on any 6.5 service pack and on 6.5 LTS, the decided platform. The Sling Model Exporter the proof of concept relies on is also available there.
8. **The host deploys like the other containers.** Jenkins builds it, JFrog stores it, Flux rolls it out to Kubernetes in IGN and mirrors it to IAD, and it is part of the switch-over. A checklist item rather than a design problem, but it has to be on the list.
9. **AEM Author is reachable from the host over the private network,** so a preview route in Next.js can fetch from Author without exposing anything outside the firewall.

Sources: the Discount Tire deployment diagram (PB-WEB-HYBRIS, Oct 29 2024), the live discounttire.com network calls read on 2026-11-04, the live tirerack.com responses for the homepage and /tires/sizes/index.jsp read on 2026-11-04, the repo notes (`REFERENCE/AEM-FINDINGS.md` here; `workspace-context.md` in `all-code-and-docs`), and the Web Systems team's "Behind the Scenes: From Code to Customer" slides and notes (October 2026).

## Talking points

The one-liner: replace the Java host with a Next.js host, keep AEM rendering content, leave authoring alone. Three shapes; a spike and a proof-of-concept review pick.

**All three**

- Authors keep the Page Editor.
- React takes the Java app's job: page, header, footer, shopping.
- Routes move from Java to Next.js one at a time, at the HAProxy load balancers.
- Login and cart are shared across hosts during migration.

**One host: Next.js places AEM HTML**

- Next.js serves every page; AEM supplies marketing bodies as HTML.
- One header, rendered once.
- AEM change: a body-only rendering.
- Runs on Kubernetes through Flux: the fast release path.
- Risk: content CSS meets host CSS. Fix: content classes, variables, layers.
- Three caches to flush on publish.
- A two-week spike decides it.

**Two hosts by route: AEM serves marketing whole**

- How the site runs today, with Java in the Next.js seat.
- Zero AEM change.
- Cost: two headers, shared login for good, redirects, Target on both.
- For pages AEM must serve whole, and the fallback.

**AEM authors it, Next.js renders it: the proof of concept**

- The 63 components rebuilt in React, authored in the Page Editor through wrappers.
- AEM exports the page model; Next.js renders it with the same components.
- No style contract, no markers, real preview.
- Cost: 63 rebuilds, a Retail theme, editor behaviour to prove.
- Fits one host; not two hosts, since AEM pages would be client-rendered.
- Key question: built on RCL, or a second library?
