# Index — retail-aem-next-poc-docs

All documentation for the Retail AEM + Next.js POC. See [README.md](README.md) for how this folder
fits with the code repo.

## Documents

| Document | What it is |
| --- | --- |
| [POC-PLAN.md](POC-PLAN.md) | The POC plan — goal, steps 0–8, and scope. Revised after the plan review below. The living copy is a Claude doc (linked at the top of the file); this is a snapshot. |
| [POC-REPORT.md](POC-REPORT.md) | Results of running the plan — what was built, what works, and what does not. Status: complete (2026-11-11), run against the stage dispatcher on VPN. |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How AEM content reaches the app: the single fetch path, stage vs prod, each content type (fragment / page / XML / clientlib), server vs client, and the Java functions still needed per section. |
| [JAVA-CONTRACT-PLAN.md](JAVA-CONTRACT-PLAN.md) | Plan to move the Java-app calls AEM's header/footer make onto Next.js and the retail BFF (`bff-retail-desktop`), keeping AEM's URLs. Phase 1 built; phases 2–3 noted. |
| [AEM-FINDINGS.md](AEM-FINDINGS.md) | Background: how the legacy `retail_desktop` Java/JSP app pulls in AEM (the `invokeCQ` / JSTL-tag pattern), with the AEM URLs probed and recorded. |
| [plan-reviews/POC-PLAN-plan-review.md](plan-reviews/POC-PLAN-plan-review.md) | The multi-agent plan review of `POC-PLAN.md` whose findings were applied back into the plan. |

## Reading order

1. **[AEM-FINDINGS.md](AEM-FINDINGS.md)** — how the legacy app uses AEM (the problem).
2. **[POC-PLAN.md](POC-PLAN.md)** — the plan to prove it works in Next.js.
3. **[POC-REPORT.md](POC-REPORT.md)** — what happened.
4. **[ARCHITECTURE.md](ARCHITECTURE.md)** — how the finished POC is wired.
5. **[JAVA-CONTRACT-PLAN.md](JAVA-CONTRACT-PLAN.md)** — the path to full migration.

## Related (outside this folder)

- Code: `../retail-aem-next-poc/` (its `README.md` lists the working URLs and what does not work yet)
- Evidence screenshots: `../retail-aem-next-poc/poc-evidence/`
- Legacy Java source: `../retail_desktop/`
