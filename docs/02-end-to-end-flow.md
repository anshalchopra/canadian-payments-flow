# End-to-end flow

Example transaction: $5.00 contactless Visa tap at a café. Issuer: Wealthsimple Payments Inc.

## Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as Card<br/>(cardholder tap)
    participant T as Terminal
    participant A as Acquirer
    participant V as Visa network
    participant I as Issuer<br/>(Wealthsimple Payments Inc.)

    rect rgb(240, 245, 255)
    Note over C,I: Phase 1: Authorization

    C->>T: Card data<br/>Amount $5.00 from the POS<br/>PAN (Primary Account Number)<br/>Expiry date<br/>Cryptogram (one-time code)<br/>ATC (Application Transaction Counter)
    Note right of T: Failure points<br/>Card not read<br/>Expired card<br/>Over contactless limit (PIN needed)

    T->>A: Authorization request (ISO 8583 0100)<br/>PAN, Amount, Date/time<br/>MCC (Merchant Category Code)<br/>MID (Merchant Identifier)<br/>TID (Terminal Identifier)<br/>Entry mode: contactless chip<br/>EMV data (Europay, Mastercard and Visa chip data)<br/>Encrypted in transit
    Note right of A: Failure points<br/>Terminal offline or timeout<br/>Internal declines: MID inactive,<br/>TID not linked to the merchant,<br/>merchant limit exceeded,<br/>BIN (Bank Identification Number) not recognised

    A->>V: Request forwarded (0100)<br/>Same fields as step 2
    Note right of V: Failure points<br/>Internal declines: format error,<br/>acquirer not registered,<br/>no active issuer for the BIN, timeout<br/>Stand-in processing if issuer unreachable

    V->>I: Request delivered (0100)<br/>Same fields as step 2<br/>Network reference number added
    Note right of I: Failure points<br/>Internal declines: cryptogram mismatch,<br/>ATC inconsistent, card blocked or expired,<br/>insufficient funds (code 51), limit exceeded<br/>No answer before timeout

    I-->>V: Response (0110)<br/>Response code (field 39)<br/>Approval code<br/>Issuer EMV data
    Note left of V: Failure point<br/>Response lost or late

    V-->>A: Response forwarded (0110)<br/>Same fields as step 5
    Note left of A: Failure points<br/>Response lost or late<br/>Acquirer may send a reversal (0400)<br/>to cancel the hold

    A-->>T: Response forwarded (0110)<br/>Result shown to the café:<br/>Approved or Declined
    Note left of T: Failure points<br/>Terminal never receives it<br/>Timeout and reversal
    end
```
