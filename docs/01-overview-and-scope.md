# Overview and scope

## Purpose

Map the Canadian card payment flow end to end and compare it with Payments Canada's Real-Time Rail (RTR), using the same purchase as the reference case.

- **Card flow (current state):** authorization, clearing, settlement and funding, as the flow has operated to date.
- **RTR flow (future state):** RTR is Payments Canada's real-time, account-to-account payment system, in which clearing and settlement occur in real time. Bank adoption runs through 2027.

Both flows will be mapped. The comparison is intended to establish what RTR is and to identify its challenges and opportunities.

RTR will change several aspects of the flow, including the stages at which fraud analytics occur and the volume of data exchanged. Fraud is out of scope; it is noted here for context only.

## In scope

- **Simulation:** a lightweight web application that generates synthetic transactions from a broad merchant base and processes them through the full payment flow.
- **Build approach:** functional requirements first, followed by the full back end and its data models.
- **Volume:** scale from several thousand to one million transactions.
- **Data inputs:** the data a bank receives from vendors, merchants and networks, modelled on a real bank's systems.
- **End-to-end coverage:** from the consumer purchase through to the issuer being paid and all obligations being settled.
- **Data fidelity:** synthetic data that reflects the characteristics of production data and follows ISO 8583-style message standards.
- **Security and regulation:** applicable security and regulatory requirements are respected throughout.

## Out of scope

The following branches are excluded for now:

- Fraud detection
- Anti-money laundering (AML)
- Payment analytics

## Assumptions

None at this stage.

## Open questions

- **Refunds, reversals and chargebacks:** placement undecided.
- **RTR timeline:** to be verified by Anshal. Payments Canada states RTR launched on 9 November 2026, with onboarding through 2027.
- **Merchant funding under RTR:** will acquirers (e.g. Square, Stripe) fund merchants in real time or continue batch payouts? The card network settlement leg between issuer and acquirer may remain on its own schedule.
