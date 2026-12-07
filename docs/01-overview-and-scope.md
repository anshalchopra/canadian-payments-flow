# Overview and scope

## Purpose

Understand the Canadian payment flow systems and map parallels to the RTR (Real-Time Rail) system, the new payment flow from Payments Canada that all banks are adopting throughout 2027. Through that comparison, understand what RTR is, its challenges, its opportunities, and more.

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
- RTR: wording "phasing out" and 2027 timeline to be verified by Anshal.
