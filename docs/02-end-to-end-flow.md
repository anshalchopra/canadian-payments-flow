# End-to-end flow

## Diagram

## Step table

| Step | Phase | From | To | Data / message | Fees | Failure / decline points |
|---|---|---|---|---|---|---|
| 1 | Authorization | Card (cardholder tap) | Terminal | • Amount $5.00 from the POS<br>• PAN (Primary Account Number)<br>• Expiry date<br>• Cryptogram (one-time code for this transaction)<br>• ATC (Application Transaction Counter) | None | • Card not read<br>• Expired card<br>• Over contactless limit (PIN needed) |
| 2 | Authorization | Terminal | Acquirer | • Authorization request (ISO 8583 message type 0100)<br>• PAN<br>• Amount<br>• Date/time<br>• MCC (Merchant Category Code)<br>• MID (Merchant Identifier)<br>• TID (Terminal Identifier)<br>• Entry mode: contactless chip<br>• EMV data (Europay, Mastercard and Visa chip data)<br>• Encrypted in transit | None | • Terminal offline or timeout<br>• Acquirer declines internally: MID inactive<br>• Acquirer declines internally: TID not linked to the merchant<br>• Acquirer declines internally: merchant limit exceeded<br>• Acquirer declines internally: BIN (Bank Identification Number) not recognised |
| 3 | Authorization | Acquirer | Visa network | • Request forwarded (0100)<br>• Same fields as step 2 | None at this stage | • Network declines internally: format error<br>• Network declines internally: acquirer not registered<br>• Network declines internally: no active issuer for the BIN<br>• Network declines internally: timeout<br>• Stand-in processing if the issuer is unreachable |
| 4 | Authorization | Visa network | Issuer (Wealthsimple Payments Inc.) | • Request delivered (0100)<br>• Same fields as step 2<br>• Network reference number added | None at this stage | • Issuer declines internally: cryptogram mismatch<br>• Issuer declines internally: ATC inconsistent<br>• Issuer declines internally: card blocked or expired<br>• Issuer declines internally: insufficient funds (code 51)<br>• Issuer declines internally: limit exceeded<br>• No answer before timeout |
| 5 | Authorization | Issuer | Visa network | • Response (0110)<br>• Response code (field 39)<br>• Approval code<br>• Issuer EMV data | None at this stage | • Response lost or late |
| 6 | Authorization | Visa network | Acquirer | • Response forwarded (0110)<br>• Same fields as step 5 | None at this stage | • Response lost or late<br>• Acquirer may send a reversal (0400) to cancel the hold |
| 7 | Authorization | Acquirer | Terminal | • Response forwarded (0110)<br>• Result shown to the café: Approved or Declined | None | • Terminal never receives it<br>• Timeout and reversal |
