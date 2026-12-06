# Decision log

Format: date, decision, why, alternatives considered.

| Date | Decision | Why | Alternatives |
|---|---|---|---|
| 2026-12-05 | Docs live in a GitHub repo as Markdown | Portfolio piece; versioned | Claude Doc, Notion, Google Drive |
| 2026-12-05 | Agile deliverables per phase: PRD, user stories, acceptance criteria, UAT | Matches an Agile environment | Full waterfall set (BRD, FSD, use cases) |
| 2026-12-05 | Functional requirements listed in the PRD, broken into stories, with acceptance criteria becoming UAT test cases | Payments need thorough analysis and fault tolerance; acceptance criteria prove the requirements work | FRs only in PRD; FRs only in stories |
| 2026-12-05 | No BRD; PRD only | Project changes no existing process and claims no business value; it maps the flow for personal use | BRD plus PRD |
| 2026-12-05 | The product is a payment-flow simulation; PRD includes non-functional requirements | UAT needs a system to run against | Documentation only |
| 2026-12-05 | User is Anshal as observer; synthetic data (thousands of merchants, millions of cardholders); covers Visa/Mastercard and Interac | Fully fake system, no real data | Single network |
| 2026-12-05 | Fake system mimics real structures (ISO 8583-style messages, realistic card number patterns) | Realism in requirements and testing | Simplified invented formats |
