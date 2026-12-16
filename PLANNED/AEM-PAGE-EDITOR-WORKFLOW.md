# Keep the Page Editor, in practice: AEM editor + Next.js live site

Status: proposal, 2026-12-02. Follows `IMPLEMENTED/AEM-AUTHORING-OPTIONS.md`. The Universal Editor has
been ruled out, so this is the plan of record for authoring.

## In one paragraph

Authors keep AEM's page editor exactly as it is. Next.js builds the public site from the same page
data (`.model.json`). Each AEM component is shown one of two ways: as a **React component** we
built, or as an **HTML island** that AEM rendered. Every component starts as an island and becomes
React when we are ready. The site never breaks during the move, and authors never notice it.

## 1. The workflow, end to end

```mermaid
flowchart LR
  A[Author edits page<br/>in AEM editor] --> B[AEM saves content]
  B --> C[Next.js reads<br/>page.model.json]
  C --> D{Do we have a React<br/>version of this type?}
  D -- yes --> E[Render React component]
  D -- no --> F[Fetch that one component's<br/>HTML from AEM = island]
  E --> G[Public page]
  F --> G
```

1. **An author** drags components onto a page in AEM, picks styles, and publishes. Nothing new
   for them.
2. **Next.js** asks the dispatcher for `<page>.model.json`. It lists every component on the page,
   in order, with its type (`:type`) and its content.
3. **For each component**, the renderer (`src/lib/aem/model/AemModelRenderer.tsx`) looks the type up
   in its list of known types.
   - **Known:** it renders our React version.
   - **Unknown:** it renders an HTML island.
4. **The page is cached**, and it refreshes on a timer (`revalidate = 60` today). Later, AEM
   could send a refresh signal when a page is published.

Proven in the spike: `/json/about/road-hazard-protection` (all React) and `/json/wheels` (mixed).

## 2. What an HTML island is, and why

**What it is.** An island is a single AEM component, rendered by AEM, placed inside our React page.
AEM can render one component on its own at this URL:

```
<page>/_jcr_content/<path to component>.html
e.g. en/wheels/_jcr_content/root/container/heroteaser.html
```

We fetch that HTML on the server, wrap it in `<div data-aem>`, and drop it into the page.
`AemContent` / `AemBlock` (`src/lib/aem/`) do this. It is the same trick the legacy Java app uses
for the lowering block.

**Why we use islands.**

- **Nothing has to be rebuilt first.** Tire Rack has many custom components (`heroTeaser`,
  `promotionCarousel`, `childTeaser`, `testimonialRow`, `video`, `linkList`, `htmlMarkup`, ...).
  Islands let us launch with all of them on day one.
- **It looks right for free.** AEM made the HTML, so AEM's own CSS styles it. The editor and the
  live site match exactly.
- **It is a safe default.** If an author adds a component type we have never seen, it shows up
  as an island and is not missing.
- **We can move one component at a time.** Changing a component from island to React is a
  one-line change in the renderer. There is no big-bang rewrite.

**What islands cost.**

| Cost | Why | How we handle it |
| --- | --- | --- |
| AEM's CSS and JS must be on the page | The island's markup expects them | Already loaded; CSS is wrapped in `@scope` so it only hits `[data-aem]` areas (`IMPLEMENTED/AEM-CSS-SCOPE-PLAN.md`) |
| One extra fetch per island | Each island is its own request | Fetched in parallel on the server and cached |
| Not "real" React | No React state or props inside it | Fine for static content; rebuild interactive ones first |
| Some call old Java endpoints | e.g. `comments.jsp`, `promos.jsp` | Tracked in `PLANNED/JAVA-CONTRACT-PLAN.md` |

## 3. How we build a React piece for a component

Use the same steps for every component. Each one is a small, separate pull request.

1. **Pick it.** Rank components by how many pages use them and how much they matter (e.g.
   interactive, above the fold, slow as an island). Start with the most used.
2. **Collect samples.** For a few real pages, save the component's `model.json` node and its
   AEM HTML (`<node>.html`). Include every **style option** an author can pick (Style System
   classes show up in `appliedCssClassNames`, e.g. `cmp-teaser--card`).
3. **Write the React component.** Read only the JSON fields. **Emit the same markup and `cmp-*`
   class names AEM's template (HTL) emits.** This is the key rule; see section 4.
4. **Register it.** Add its `:type` to the `TYPES` map in `AemModelRenderer.tsx`. From now on the
   type renders as React and stops being an island.
5. **Compare.** Take screenshots of the AEM page and our page at each breakpoint (the
   `regression-images` workflow) and diff them. They should match.
6. **Handle links and images.** Run every link through the link mapper (JCR path → site URL) and
   every image through `aemAssetUrl`.
7. **Keep a way back.** If a page uses a style option we have not mapped yet, fall back to the
   island for that one instance.

**Done means:** screenshots match AEM, every style option is covered or falls back, keyboard and
screen-reader checks pass, and there are no AEM JS errors.

**Where the code lives:** in the POC for now. Once a component is stable, move it to
`react-component-library` so other apps (and Storybook) can use it.

## 4. Keeping the stylesheets in sync

The risk with this approach is that AEM's editor and our live site **look different**. Here are four
ways to prevent that, from least work to most.

### Idea 1 — Same markup, same CSS (recommended first step)

Our React components output the **same HTML and `cmp-*` classes** as AEM, inside a `data-aem`
wrapper. Then **AEM's existing stylesheet styles our React output too.**

- There is one stylesheet, owned by the AEM team, and nothing to keep in sync.
- An author's style choice (e.g. `cmp-teaser--card`) works because we pass the class through.
- It works today: AEM's `clientlib-base` CSS already styles `cmp-button`, `cmp-teaser`,
  `cmp-image`, `cmp-accordion`, `cmp-title`, and more. Our scoped-CSS setup already applies it to
  `[data-aem]` areas.
- Change for the POC: the spike's stand-in styles (`aemModel.module.css`) get replaced by AEM's
  classes.
- Downside: our React is tied to AEM's class names. That is fine while AEM owns the look.

### Idea 2 — Shared design tokens

AEM's CSS already defines its basic values as CSS variables (about 45 of them):

```css
--color-blue: #2b7088;   --font-family-primary: Lato;   --space-md: 1rem;
--color-red: #d70000;    --font-size-lg: 1.15rem;       --border-radius: 3px;
```

We already have a token pipeline: `design-tokens-common` (Figma → Style Dictionary → CSS, SCSS
and JS) has token sets for Wheelrack and Wholesale today.

- **The pitch:** add a **Retail** set that outputs these exact variable names. Publish it to npm.
  AEM's front-end build and Next.js both import the same file.
- A color change in Figma then reaches AEM and Next together.
- It covers colors, type and spacing, but not component layout. Pair it with Idea 1.

### Idea 3 — One shared component stylesheet package

Move the `cmp-*` component CSS out of AEM's clientlib into its own npm package (e.g.
`@tirerack/retail-aem-styles`). AEM's clientlib is built from it, and Next imports it.

- Every repo gets a single, versioned source of truth.
- This needs the AEM team to change their build. We have not seen their repo yet, so check
  first whether it has a `ui.frontend` module (Adobe's standard front-end build).
- It is bigger than Ideas 1–2. Worth it only if Next starts to own the look.

### Idea 4 — Guard rails (do these with any idea)

- **Screenshot diff in CI:** for each React component, compare it to the AEM version at each
  breakpoint. A mismatch fails the build.
- **Storybook stories from real AEM JSON:** each story shows our component next to AEM's own
  HTML for the same content.
- **New-style alarm:** log every `appliedCssClassNames` value we don't recognize. It tells us
  when authors get a new style option before anyone reports a bug.

### Suggested order

Start with **Idea 1** now (it costs almost nothing). Add **Idea 4** as each component lands.
Pitch **Idea 2** to design and the AEM team next. Keep **Idea 3** until we know who owns the look
long-term.

## 5. Pitch: why this works for the business

- **Authors:** no new tool, no retraining, and no lost features. Style System and grid are kept.
- **Low risk:** every page works on day one through islands. Each change after that is small and
  can be undone.
- **Steady progress:** each component moved to React is faster, more accessible, and easier to
  test. We can show progress as "X of Y component types are now React".
- **One look:** shared markup and shared tokens mean the brand can't drift between AEM and Next.
- **Builds on what we have:** the token pipeline, the component library, Storybook, and the
  scoped CSS from the POC.

## 6. Open questions

1. Which AEM version and service pack do we run? Does the AEM repo have a `ui.frontend` module?
   (Ask the AEM team. Needed for Ideas 2–3.)
2. Who owns the look long-term: AEM front end, our front end, or design?
3. Can AEM tell Next when a page is published, so we refresh on publish instead of on a timer?
4. Which custom components matter most? We need usage counts across pages.

## Next steps

1. Switch the spike's React components to AEM markup and classes (Idea 1); drop the stand-in CSS.
2. Add the link mapper.
3. Set up the screenshot diff for teaser, title, text, button and accordion.
4. Count component usage across pages and pick the first custom component to rebuild.
5. Take Ideas 2–3 to the AEM team and design.

## Related

- `IMPLEMENTED/AEM-AUTHORING-OPTIONS.md`: why keep the Page Editor over the Universal Editor
- `IMPLEMENTED/AEM-MODEL-JSON-SPIKE-PLAN.md`: the spike this builds on
- `IMPLEMENTED/AEM-CSS-SCOPE-PLAN.md`: how AEM CSS is kept to `[data-aem]` areas
- `PLANNED/JAVA-CONTRACT-PLAN.md`: the Java endpoints some islands call
