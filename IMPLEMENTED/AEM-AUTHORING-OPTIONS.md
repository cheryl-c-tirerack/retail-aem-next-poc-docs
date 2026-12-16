# Keeping AEM drag-and-drop authoring with a Next.js front end

Status: decided, 2026-12-02. **Keep the Page Editor chosen; the Universal Editor is ruled out.** How
we carry it out: `PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md`. Follows `IMPLEMENTED/AEM-MODEL-JSON-SPIKE-PLAN.md`.

## The question

The business wants to keep AEM's drag-and-drop page editor. The `model.json` spike showed we can
build AEM pages in React from AEM's JSON. If we do that, how do authors keep the editor they have?

## Background

**How authoring works today.** Authors build pages in AEM's page editor by dragging components
into containers. The editor draws each component with AEM's own templates (HTL), not with our code.
AEM saves the result as content.

**What the spike proved** (`/json/about/road-hazard-protection`, `/json/wheels`):

- AEM's `.model.json` gives every component's type and content as JSON on the internal dispatchers.
- **Core Components** (container, title, text, button, separator, teaser, accordion) render well as
  React. The accordion works without AEM's `clientlib-base` JavaScript.
- **Tire Rack custom components** (`heroTeaser`, `promotionCarousel`, `childTeaser`,
  `testimonialRow`, `video`, `linkList`, `htmlMarkup`) have no React version. They render as AEM HTML
  "islands", the same way the legacy Java app embeds the lowering block. That is about half of what
  the wheels page uses.
- Authored content relies on AEM's **Style System** (e.g. `cmp-teaser--card`, `cmp-title--center`)
  and **Responsive Grid** (`aem-Grid--12`). Both show up in the JSON.

## Keep the Page Editor — AEM's editor stays; Next.js renders the live site (chosen)

Authors keep the same editor. AEM still saves the page. Next.js reads that page's `model.json` and
renders the public site: Core Components as React, custom components as AEM HTML islands.

**For authors:** no change. Same editor, same drag and drop, same Style System and grid.

**For engineering:** each Core Component now has two renderings that must look the same. AEM's HTL
draws it in the editor, and our React draws it on the live site. Custom components stay HTML
islands, so they look the same in both places for free.

**How we keep the two in step:**

- Screenshot comparison for each component and breakpoint: the AEM page vs our page (the
  `regression-images` workflow covers this).
- Map AEM style classes (`appliedCssClassNames`) and grid classes to our React styles, so author
  choices carry over.
- Move one component at a time from "HTML island" to "React". Nothing breaks during the move.

**Risks:**

| Risk | Mitigation |
| --- | --- |
| Editor preview and live site drift apart | Screenshot checks in CI, per component |
| Authors' new style options don't appear on the live site | New style classes fall back to the HTML island until mapped |
| Raw JCR links in JSON (e.g. `/content/tirerack/desktop/en/shipping.html`) | A link mapper in the renderer (found in the spike) |

## Universal Editor — Adobe's newer editor (ruled out 2026-12-02)

Authors edit inside the Next.js pages themselves. We add `data-aue-*` attributes to our React
components, and a configuration lists which components can be dropped where. Adobe deprecated the
older React option (SPA Editor) in January 2025 and recommends the Universal Editor instead.

**For authors:** they see the real live rendering while editing, with one rendering and no drift.
But it is a **different editor** that needs retraining. It does **not** bring back the Style System,
the Responsive Grid or the Template Editor, and Tire Rack content uses the first two.

**For engineering:** there is no direct migration path; each component is set up again.
Availability depends on our AEM version. Our prod dispatcher looks self-hosted (Apache on Red Hat),
which suggests AEM 6.5, not AEM as a Cloud Service. On 6.5, Adobe's docs require a recent service
pack plus a feature pack (the pages disagree on which pack). The 6.5 LTS docs describe the
Universal Editor as supporting the headless case only. Community reports from on-prem 6.5 setups
are mixed.

## Comparison

| | Keep the Page Editor | Universal Editor |
| --- | --- | --- |
| Author retraining | None | Yes, new editor |
| Style System and Responsive Grid | Kept | Not supported |
| What authors see vs live site | Two renderings; must be matched | Same rendering |
| Works with the hybrid (React + HTML islands) | Yes, as built in the spike | Islands are not editable until rebuilt |
| AEM version needs | None beyond today | Recent 6.5 service pack + feature pack, or Cloud Service; to confirm |
| Main ongoing cost | Keeping React visually matched to HTL | Rebuilding authoring setup per component |

## Recommendation

Go with **Keep the Page Editor**. It meets the business requirement exactly: the editor does not change. It
works with the hybrid approach the spike already proved. Its main cost (keeping React matched to
AEM) falls on engineering, not on authors, and screenshot checks can automate it.

~~Keep the Universal Editor as a later option.~~ Closed 2026-12-02: the platform stays on AEM 6.5 LTS
on-premise with no Adobe-hosted dependency, and the Universal Editor's interface is Adobe-hosted.

## Next steps

1. Ask the AEM team for the exact AEM version and service pack. (Originally to check whether the
   Universal Editor was possible; that question closed on 2026-12-02.)
2. Add a link mapper to the `model.json` renderer (raw JCR paths → site URLs).
3. Set up the screenshot comparison for the Core Components already built (teaser, title, text,
   button, accordion), AEM page vs `/json/...` page.
4. Map the Style System classes those components use today to React styles.
5. Rank custom components by how many pages use them, and pick the first to rebuild in React.

## Sources

- [SPA Editor Deprecation (Cloud Service)](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/hybrid/spa-editor-deprecation?lang=en)
- [SPA Editor Deprecation (AEM 6.5)](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/spas/spa-editor-deprecation)
- [Page Editor and Universal Editor](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/page-editor-universal-editor)
- [Universal Editor Introduction (Cloud Service)](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/introduction.html)
- [Getting Started with the Universal Editor](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/universal-editor/getting-started.html?lang=en)
- [About the Universal Editor (AEM 6.5 LTS)](https://experienceleague.adobe.com/en/docs/experience-manager-65-lts/content/implementing/developing/headless/universal-editor/introduction)
- [The Universal Editor (AEM 6.5)](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/headless/universal-editor/introduction)
- [Community: Universal Editor setup for AEM 6.5.22 on-prem](https://experienceleaguecommunities.adobe.com/t5/adobe-experience-manager/universal-editor-setup-for-aem-6-5-22-on-prem-spa/td-p/742241)
