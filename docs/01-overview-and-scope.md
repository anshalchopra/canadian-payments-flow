# Overview and Scope

| | |
|---|---|
| **Project** | Canadian Payments Flow |
| **Document owner** | Anshal |
| **Status** | Draft for review |
| **Target completion** | 2026-12-20 |

## 1. Purpose

Trace a Canadian card payment end to end, from the card tap at the merchant to the credit in the merchant's bank account, through a payment-flow simulation. The project documents how the flow operates today across both the merchant and cardholder sides, and doubles as a BSA portfolio piece.

## 2. Objectives

- Map the full payment journey across four phases: authorization, clearing, settlement and funding.
- Model how a bank's systems handle the data received from vendors, merchants and card networks.
- Produce, for each phase, a PRD, user stories, acceptance criteria and UAT.
- Build a simulation in which the flow can be observed and tested.

## 3. In scope

### 3.1 Payment flow

- Phases: authorization, clearing, settlement and funding.
- Start point: card tap at the merchant.
- End point: credit to the merchant's bank account.
- Networks: Visa/Mastercard and Interac.
- Both sides of each transaction are tracked: the merchant and the cardholder.

### 3.2 Simulation

- A lightweight web application that generates synthetic transactions and processes them through the full flow.
- Population: 25–30 merchants and approximately 1,000 cardholders.
- Fully fake system: no real data and no connection to real networks.
- Synthetic data mirrors the structure of production data: ISO 8583-style fields and real card number patterns.
- Scope covers the data a bank receives from vendors, merchants and networks.

### 3.3 Build approach

- Functional requirements are defined first, then the full back end and its data models.
- Security and regulatory requirements are respected and captured as non-functional requirements in each PRD.

### 3.4 Users

- Anshal, as observer of the simulation.

## 4. Out of scope

- Fraud detection.
- Anti-money laundering (AML).
- Payment analytics.
- Risk and product recommendations.
- Real-Time Rail (RTR).

Fraud, AML, risk and product recommendations are candidate later branches, to be considered only once the core flow is solid.

## 5. Deliverables and approach

- Per phase: PRD, user stories, acceptance criteria and UAT.
- Functional requirements are listed in the PRD and broken into stories. Story acceptance criteria become UAT cases, with traceability links.
- Agile delivery. No BRD.

## 6. Assumptions

None recorded at this stage.

## 7. Open questions

| # | Question | Notes |
|---|---|---|
| 1 | Where do refunds, reversals and chargebacks sit? | Undecided. |
| 2 | What transaction volume will the simulation run? | Earlier scope cited a few thousand to one million transactions. The population has since been narrowed to 25–30 merchants and approximately 1,000 cardholders. |
| 3 | Which security standards and regulations apply? | Currently stated only as "respected". |
| 4 | Is the issuing bank's settlement in scope? | The end point is now the merchant's bank account. Issuer-side settlement is covered only if it forms part of the settlement phase. |
| 5 | Which transaction types are modelled? | For example, card-present tap only, or also online and cross-border. |
| 6 | Which currencies are modelled? | CAD only, or others. |
