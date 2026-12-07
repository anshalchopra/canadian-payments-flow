# Overview and scope

## Purpose

Understand the Canadian payment flow systems and map parallels to the RTR (Real-Time Rail) system. RTR is the new system by Payments Canada that enables these phases to be done in real time, so there are no more delays in transactions. It is account-to-account.

The project is essentially the card flow vs the RTR flow for the same purchase: how the flow has worked up to now, and how it is going to work from 2027 onwards. Both flows will be mapped. Through that comparison, understand what RTR is, its challenges, its opportunities, and more.

A lot will change under RTR, including the stages at which fraud analytics takes place and the amount of data being sent. Fraud is out of scope; this is noted only as context.

## In scope

- Create a lightweight web application that generates synthetic data acting as transactions from a wide set of merchants, which goes through the entire payment flow.
- Start with the functional requirements and build the entire back end with data models.
- Scale from a few thousand transactions to a million transactions.
- Map how the system in a real bank would work: what data comes in from vendors, merchants and networks.
- Make a complete flow map of the entire journey, from the consumer's purchase to the bank being paid for issuing the card and settling all its dues.
- The synthetic data should reflect the true nature of real data and follow the ISO standards the industry uses (ISO 8583-style).
- Make sure proper security and regulations are respected.
- Mirror how it would work in a real bank.

## Out of scope

For now, all branches, such as:

- Fraudulent transaction detection
- AML
- Analytics on these payments

## Assumptions

None as of now.

## Open questions and notes

- Where refunds, reversals and chargebacks live: undecided.
- RTR: 2027 timeline to be verified by Anshal. Payments Canada says RTR launched on 9 November 2026, with onboarding through 2027.
- Under RTR, will acquirers (e.g. Square, Stripe) pay merchants in real time, or still batch payouts? The card network settlement hop between issuer and acquirer may still run on its own schedule.
