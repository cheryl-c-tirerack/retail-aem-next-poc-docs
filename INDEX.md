# Index — retail-aem-next-poc-docs

All documentation for the Retail AEM + Next.js POC. See [README.md](README.md) for how this folder
fits with the code repo and what each bucket folder means.

**Naming rule: labels never clash.** Option letters (A–D, G, H) appear only in
`REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md`. Content types in `REFERENCE/ARCHITECTURE.md` are
numbered (Type 1–8). The authoring decision uses names ("Keep the Page Editor", "Universal Editor").
"A/B" means A/B testing only. The full table is in `REFERENCE/AEM-RENDERING-OVERVIEW.md`. (Docs in
`DEPRECATED/` predate this rule.)

One count note: the wider Retail planning docs (written 2026-10-30 to 2026-12-02; duplicates live in
`all-code-and-docs`) count 63 HTL components from the AEM project, where the inventory counts 41
component types in use on the site.

## PLANNED — open work

| Document | What it is |
| --- | --- |
| [AEM-PAGE-EDITOR-WORKFLOW.md](PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md) | How the Page Editor approach works: the author-to-live workflow, what an HTML island is and why, the steps to build each React component, and pitch ideas for keeping AEM and Next stylesheets in sync. Status: proposal 2026-12-02; plan of record for authoring. |
| [RETAIL-OPTIONS-REVISITED.md](PLANNED/RETAIL-OPTIONS-REVISITED.md) | The current planning view for the wider Retail revamp: three shapes (one host, two hosts by route, AEM authors it and Next.js renders it), what makes or breaks one host, a Retail web component library, data fetching and the BFF, migration, the two-week spike, questions by owner. Platform decision of 2026-12-02 recorded (6.5 LTS on-premise, no Adobe-hosted dependency). |
| [JAVA-CONTRACT-PLAN.md](PLANNED/JAVA-CONTRACT-PLAN.md) | Plan to move the Java-app calls AEM's header/footer make onto Next.js and the retail BFF (`bff-retail-desktop`), keeping AEM's URLs. Phase 1 built; phases 2–3 open. |
| [TARGET-SSR-PLAN.md](PLANNED/TARGET-SSR-PLAN.md) | How to run Adobe Target A/B tests server-side in Next.js (proxy + Node SDK + version segment, one cached copy per version). Includes how tirerack.com tests today and the trade-offs for business. Status: planned 2026-11-30. |

## IMPLEMENTED — done, kept as the record

| Document | What it is |
| --- | --- |
| [AEM-CSS-SCOPE-PLAN.md](IMPLEMENTED/AEM-CSS-SCOPE-PLAN.md) | Keep AEM's CSS on AEM markup only, using CSS `@scope` with a `data-next` hole for host content. Built 2026-11-13, with results. |
| [AEM-MODEL-JSON-SPIKE-PLAN.md](IMPLEMENTED/AEM-MODEL-JSON-SPIKE-PLAN.md) | Fix the lowering path and scoped-CSS host, then render Core Component pages from `.model.json` as React. Built 2026-12-02, with results. |
| [AEM-AUTHORING-OPTIONS.md](IMPLEMENTED/AEM-AUTHORING-OPTIONS.md) | Decision record: keep AEM's drag-and-drop editor with a React front end ("Keep the Page Editor") vs Adobe's Universal Editor. Decided 2026-12-02 — Keep the Page Editor chosen, Universal Editor ruled out. |
| [AEM-COMPONENT-INVENTORY-PLAN.md](IMPLEMENTED/AEM-COMPONENT-INVENTORY-PLAN.md) | Plan to crawl all 204 sitemap pages' `model.json` and sort every AEM component into React now / React later / keep island, with A/B-test flags. Done 2026-12-03. |
| [AEM-COMPONENT-INVENTORY.md](IMPLEMENTED/AEM-COMPONENT-INVENTORY.md) | Results: all 41 AEM component types on the site, sorted into React now / React later / keep island / shell, with A/B-test findings. Data: [aem-component-inventory.csv](IMPLEMENTED/aem-component-inventory.csv). Complete 2026-12-03. |

## REFERENCE — how things work

| Document | What it is |
| --- | --- |
| [AEM-RENDERING-OVERVIEW.md](REFERENCE/AEM-RENDERING-OVERVIEW.md) | **Start here.** One page tying it together: what AEM content we have, the five ways the POC renders it, where rendering goes next, and how A/B testing complicates each, with links to the detail. |
| [ARCHITECTURE.md](REFERENCE/ARCHITECTURE.md) | How AEM content reaches the app: the fetch paths (`getAemFragment` for HTML, `getAemModel` for `.model.json`), stage vs prod, each content type 1–8 (fragment / page / XML / clientlib / model.json as React), server vs client, and the Java functions still needed per section. |
| [AEM-FINDINGS.md](REFERENCE/AEM-FINDINGS.md) | Background: how the legacy `retail_desktop` Java/JSP app pulls in AEM (the `invokeCQ` / JSTL-tag pattern), with the AEM URLs probed and recorded. |
| [RESPONSE-TO-FRONTEND-PLATFORM-AND-AEM.md](REFERENCE/RESPONSE-TO-FRONTEND-PLATFORM-AND-AEM.md) | Corrections to the DevOps `frontend-platform-and-aem` brief, how our codebase works (tokens, RCL, apps, AEM front end), why one global stylesheet cannot span RCL, Next.js and AEM, and the maintained misperceptions table. |
| [RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md](REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md) | Full explanation of the open options (A–D, G, H), one section each: stack, how it works end to end, what Marketing sees, header and footer, theming, SEO, assumptions, questions, risks. Includes the Discount Tire reference. |
| [tirerack-homepage-aem-outline.svg](REFERENCE/tirerack-homepage-aem-outline.svg) | Diagram of the tirerack.com homepage read from the public HTML on 2026-11-03: each block labelled experience fragment, core-style component, custom component, container, or not AEM. PNG render beside it. |

## DEPRECATED — superseded, kept as history

| Document | What it is |
| --- | --- |
| [RETAIL-AEM-REACT-HYBRID-PLAN.md](DEPRECATED/RETAIL-AEM-REACT-HYBRID-PLAN.md) | First pass for the 11/5 meeting. Superseded by `PLANNED/RETAIL-OPTIONS-REVISITED.md`; kept for the styling-systems education piece and the POC questions. |
| [RETAIL-AEM-REACT-INTEGRATION-OPTIONS.md](DEPRECATED/RETAIL-AEM-REACT-INTEGRATION-OPTIONS.md) | The one-row-per-option table (A–G), written 2026-10-30. Superseded by `PLANNED/RETAIL-OPTIONS-REVISITED.md`; full option detail is in `REFERENCE/RETAIL-AEM-REACT-OPTIONS-EXPLAINED.md`. |
| [POC-PLAN.md](DEPRECATED/POC-PLAN.md) | The POC plan — goal, steps 0–8, and scope. Revised after the plan review in `REVIEWS/`. History: the POC is built; how it works now is in `REFERENCE/ARCHITECTURE.md`. |
| [POC-REPORT.md](DEPRECATED/POC-REPORT.md) | Results of running the plan — what was built, what works, and what does not. Complete 2026-11-11, run against the stage dispatcher on VPN. |
| [AEM-PROD-RESCAN-2026-12-02.md](DEPRECATED/AEM-PROD-RESCAN-2026-12-02.md) | Re-scan of prod after the Core Components work: what changed, what broke (lowering block path), and that `.model.json` works on internal dispatchers. |

## REVIEWS

| Document | What it is |
| --- | --- |
| [POC-PLAN-plan-review.md](REVIEWS/POC-PLAN-plan-review.md) | The multi-agent plan review of `DEPRECATED/POC-PLAN.md` whose findings were applied back into the plan. |

## Reading order

0. **[AEM-RENDERING-OVERVIEW.md](REFERENCE/AEM-RENDERING-OVERVIEW.md)** — the one-page map of everything below.
1. **[AEM-FINDINGS.md](REFERENCE/AEM-FINDINGS.md)** — how the legacy app uses AEM (the problem).
2. **[ARCHITECTURE.md](REFERENCE/ARCHITECTURE.md)** — how the finished POC is wired.
3. **[AEM-PAGE-EDITOR-WORKFLOW.md](PLANNED/AEM-PAGE-EDITOR-WORKFLOW.md)** — where it goes next.

The original POC plan and report are in `DEPRECATED/` if you need the history.

## Related (outside this folder)

- Code: `../retail-aem-next-poc/` (its `README.md` lists the working URLs and what does not work yet)
- Evidence screenshots: `../retail-aem-next-poc/poc-evidence/`
- Legacy Java source: `../retail_desktop/`
