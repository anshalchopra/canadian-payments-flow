# End-to-end flow

## Diagram

## Step table

| Step | Phase | From | To | Data / message | Fees | Failure / decline points |
|---|---|---|---|---|---|---|
| 1 | Authorization | Card (cardholder tap) | Terminal | Amount $5.00 from the POS<br><br>PAN (Primary Account Number)<br><br>Expiry date<br><br>Cryptogram (one-time code for this transaction)<br><br>ATC (Application Transaction Counter) | None | Card not read<br><br>Expired card<br><br>Over contactless limit (PIN needed) |
| 2 | Authorization | Terminal | Acquirer | Authorization request (ISO 8583 message type 0100)<br><br>PAN<br><br>Amount<br><br>Date/time<br><br>MCC (Merchant Category Code)<br><br>MID (Merchant Identifier)<br><br>TID (Terminal Identifier)<br><br>Entry mode: contactless chip<br><br>EMV data (Europay, Mastercard and Visa chip data)<br><br>Encrypted in transit | None | Terminal offline or timeout<br><br>Acquirer declines internally: MID inactive<br><br>Acquirer declines internally: TID not linked to the merchant<br><br>Acquirer declines internally: merchant limit exceeded<br><br>Acquirer declines internally: BIN (Bank Identification Number) not recognised |
| 3 | Authorization | Acquirer | Visa network | Request forwarded (0100)<br><br>Same fields as step 2 | None at this stage | Network declines internally: format error<br><br>Network declines internally: acquirer not registered<br><br>Network declines internally: no active issuer for the BIN<br><br>Network declines internally: timeout<br><br>Stand-in processing if the issuer is unreachable |
| 4 | Authorization | Visa network | Issuer (Wealthsimple Payments Inc.) | Request delivered (0100)<br><br>Same fields as step 2<br><br>Network reference number added | None at this stage | Issuer declines internally: cryptogram mismatch<br><br>Issuer declines internally: ATC inconsistent<br><br>Issuer declines internally: card blocked or expired<br><br>Issuer declines internally: insufficient funds (code 51)<br><br>Issuer declines internally: limit exceeded<br><br>No answer before timeout |
| 5 | Authorization | Issuer | Visa network | Response (0110)<br><br>Response code (field 39)<br><br>Approval code<br><br>Issuer EMV data | None at this stage | Response lost or late |
| 6 | Authorization | Visa network | Acquirer | Response forwarded (0110)<br><br>Same fields as step 5 | None at this stage | Response lost or late<br><br>Acquirer may send a reversal (0400) to cancel the hold |
| 7 | Authorization | Acquirer | Terminal | Response forwarded (0110)<br><br>Result shown to the café: Approved or Declined | None | Terminal never receives it<br><br>Timeout and reversal |
