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
| Understand what the POC is and how it was planned | [POC-PLAN.md](POC-PLAN.md) |
| See what was built and whether it works | [POC-REPORT.md](POC-REPORT.md) |
| Understand how AEM content is fetched and rendered | [ARCHITECTURE.md](ARCHITECTURE.md) |
| See the plan to migrate the Java-app calls | [JAVA-CONTRACT-PLAN.md](JAVA-CONTRACT-PLAN.md) |

See [INDEX.md](INDEX.md) for the full list with descriptions.

## Conventions

- **Snapshots, not the source of truth for everything.** The POC plan's living copy is a Claude doc
  (linked at the top of `POC-PLAN.md`); the file here is a snapshot.
- **Git here is the author's job.** These docs are written by hand / by the agent, then committed by
  a person — the code repo's tooling does not touch this folder.
- **One canonical location.** New plans, reports, reviews and findings for this POC go here, not in
  the code repo.
