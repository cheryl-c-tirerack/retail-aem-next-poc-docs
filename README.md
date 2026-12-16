# retail-aem-next-poc-docs

Documentation for the **retail-aem-next-poc** proof-of-concept — a Next.js app that renders Retail's
AEM header, footer, SEO content and other AEM pieces by fetching HTML fragments server-side, with no
Java app and no AEM change.

This folder is the single home for the POC's planning, findings, results and architecture docs. It
is a sibling of the code repo, kept separate on purpose: the code repo holds only `README.md`,
`CLAUDE.md`, `AGENTS.md` and `poc-evidence/`.

- **Code repo:** `../retail-aem-next-poc/`
- **Legacy source read for findings:** `../retail_desktop/` (the Java/JSP Retail app)
- **Evidence screenshots:** `../retail-aem-next-poc/poc-evidence/`

## Start here

| If you want to… | Read |
| --- | --- |
| Get the whole picture on one page (content, rendering, future, A/B) | [AEM-RENDERING-OVERVIEW.md](REFERENCE/AEM-RENDERING-OVERVIEW.md) |
| Understand how AEM content is fetched and rendered | [ARCHITECTURE.md](REFERENCE/ARCHITECTURE.md) |
| See the plan to migrate the Java-app calls | [JAVA-CONTRACT-PLAN.md](PLANNED/JAVA-CONTRACT-PLAN.md) |
| See the wider Retail options (who hosts the page, the platform decision, the spike) | [RETAIL-OPTIONS-REVISITED.md](PLANNED/RETAIL-OPTIONS-REVISITED.md) |

See [INDEX.md](INDEX.md) for the full list with descriptions.

## Folders

Same buckets as `wheelrack-docs` and `wholesale-docs`:

- **`PLANNED/`** — open work: plans and proposals not yet done.
- **`IMPLEMENTED/`** — done: plans that were built, reports, scans, decisions made.
- **`REFERENCE/`** — how things work today: architecture, background findings, explainers.
- **`DEPRECATED/`** — superseded; kept as history.
- **`REVIEWS/`** — plan and code reviews.

When a plan is built, move it from `PLANNED/` to `IMPLEMENTED/` and fix links that point at it
(including comments in the code repo that cite `retail-aem-next-poc-docs/<BUCKET>/<file>`).

## Conventions

- **The files here are the source of truth.** The Claude docs some of them were mirrored to were
  deleted on 2026-12-02; nothing is kept in the cloud. `REFERENCE/AEM-FINDINGS.md` also exists as
  `retail-desktop-aem-integration-findings.md` in `../all-code-and-docs/`, kept identical.
- **Git here is the author's job.** These docs are written by hand / by the agent, then committed by
  a person — the code repo's tooling does not touch this folder.
- **One canonical location.** New plans, reports, reviews and findings for this POC go here, not in
  the code repo.
