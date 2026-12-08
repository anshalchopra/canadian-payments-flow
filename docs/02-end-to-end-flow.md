# End-to-end flow

Example transaction: $5.00 contactless Visa tap at a café. Issuer: Wealthsimple Payments Inc.

## Diagram

Each column is one message. Arrow: direction of travel. White block: data sent. Red block: failure and decline points.

### Authorization

#### Request path (steps 1–4)

```mermaid
block-beta
    columns 4
    a1<["Step 1<br/>Card → Terminal"]>(right) a2<["Step 2<br/>Terminal → Acquirer"]>(right) a3<["Step 3<br/>Acquirer → Visa network"]>(right) a4<["Step 4<br/>Visa network → Issuer"]>(right)
    d1["Amount $5.00 from the POS<br/>PAN (Primary Account Number)<br/>Expiry date<br/>Cryptogram (one-time code)<br/>ATC (Application Transaction Counter)"] d2["Authorization request (ISO 8583 0100)<br/>PAN, Amount, Date/time<br/>MCC (Merchant Category Code)<br/>MID (Merchant Identifier)<br/>TID (Terminal Identifier)<br/>Entry mode: contactless chip<br/>EMV data (Europay, Mastercard and Visa chip data)<br/>Encrypted in transit"] d3["Request forwarded (0100)<br/>Same fields as step 2"] d4["Request delivered (0100)<br/>Same fields as step 2<br/>Network reference number added"]
    f1["Card not read<br/>Expired card<br/>Over contactless limit (PIN needed)"] f2["Terminal offline or timeout<br/>Acquirer declines: MID inactive<br/>Acquirer declines: TID not linked to the merchant<br/>Acquirer declines: merchant limit exceeded<br/>Acquirer declines: BIN (Bank Identification Number) not recognised"] f3["Network declines: format error<br/>Network declines: acquirer not registered<br/>Network declines: no active issuer for the BIN<br/>Network declines: timeout<br/>Stand-in processing if the issuer is unreachable"] f4["Issuer declines: cryptogram mismatch<br/>Issuer declines: ATC inconsistent<br/>Issuer declines: card blocked or expired<br/>Issuer declines: insufficient funds (code 51)<br/>Issuer declines: limit exceeded<br/>No answer before timeout"]
    classDef arrow fill:#dbe7ff,stroke:#3b6fd4,color:#1f2d5c,font-weight:bold
    classDef data fill:#ffffff,stroke:#3b6fd4,color:#1f2d5c
    classDef fail fill:#fde2e2,stroke:#d93636,color:#8a1c1c
    class a1,a2,a3,a4 arrow
    class d1,d2,d3,d4 data
    class f1,f2,f3,f4 fail
```

#### Response path (steps 5–7)

```mermaid
block-beta
    columns 3
    a1<["Step 5<br/>Issuer → Visa network"]>(left) a2<["Step 6<br/>Visa network → Acquirer"]>(left) a3<["Step 7<br/>Acquirer → Terminal"]>(left)
    d1["Response (0110)<br/>Response code (field 39)<br/>Approval code<br/>Issuer EMV data"] d2["Response forwarded (0110)<br/>Same fields as step 5"] d3["Response forwarded (0110)<br/>Result shown to the café: Approved or Declined"]
    f1["Response lost or late"] f2["Response lost or late<br/>Acquirer may send a reversal (0400) to cancel the hold"] f3["Terminal never receives it<br/>Timeout and reversal"]
    classDef arrow fill:#dbe7ff,stroke:#3b6fd4,color:#1f2d5c,font-weight:bold
    classDef data fill:#ffffff,stroke:#3b6fd4,color:#1f2d5c
    classDef fail fill:#fde2e2,stroke:#d93636,color:#8a1c1c
    class a1,a2,a3 arrow
    class d1,d2,d3 data
    class f1,f2,f3 fail
```
