# Project

## Goal
Trace a Canadian card payment end to end, from the card tap to the credit in the merchant's bank account, as a payment-flow simulation.

This is piece 1 of Anshal's BSA portfolio. An equal goal is mastering BSA craft.

## Phases
1. Authorization
2. Clearing
3. Settlement
4. Funding

## Deliverables
- Per phase: PRD, user stories, acceptance criteria, UAT.
- Agile. No BRD.

## Requirements approach
- Functional requirements are listed in the PRD, broken into stories. Story acceptance criteria become UAT cases, with traceability links.
- The PRD also holds non-functional requirements.

## Documentation language and organisation
- Language: polished business tone. Concise, clear, no vagueness.
- Audience: practitioners experienced in banking, finance and payments. Main documents do not explain basics; definitions belong in the glossary.
- Organisation is mandatory: consistent structure, headings and placement across all documents.

## Simulation
- The user is Anshal, as observer.
- Synthetic data only: thousands of merchants, millions of cardholder personas.
- Scope covers Visa/Mastercard and Interac.
- Fully fake system that mimics real structures (ISO 8583-style fields, real card number patterns).

## Open questions
- Where refunds, reversals and chargebacks live.

## Later branches
Fraud, product recommendations, risk and AML, only after the core flow is solid.

## Timeline
Finish by 2026-12-20.
