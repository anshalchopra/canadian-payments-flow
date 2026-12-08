# End-to-end flow

## Diagram

## Step table

<table>
<thead>
<tr><th align="left">Step</th><th align="left">Phase</th><th align="left">From</th><th align="left">To</th><th align="left">Data / message</th><th align="left">Fees</th><th align="left">Failure / decline points</th></tr>
</thead>
<tbody>
<tr>
<td valign="top">1</td>
<td valign="top">Authorization</td>
<td valign="top">Card (cardholder tap)</td>
<td valign="top">Terminal</td>
<td valign="top">
<table>
<tr><td>Amount $5.00 from the POS</td></tr>
<tr><td>PAN (Primary Account Number)</td></tr>
<tr><td>Expiry date</td></tr>
<tr><td>Cryptogram (one-time code for this transaction)</td></tr>
<tr><td>ATC (Application Transaction Counter)</td></tr>
</table>
</td>
<td valign="top">None</td>
<td valign="top">
<table>
<tr><td>Card not read</td></tr>
<tr><td>Expired card</td></tr>
<tr><td>Over contactless limit (PIN needed)</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">2</td>
<td valign="top">Authorization</td>
<td valign="top">Terminal</td>
<td valign="top">Acquirer</td>
<td valign="top">
<table>
<tr><td>Authorization request (ISO 8583 message type 0100)</td></tr>
<tr><td>PAN</td></tr>
<tr><td>Amount</td></tr>
<tr><td>Date/time</td></tr>
<tr><td>MCC (Merchant Category Code)</td></tr>
<tr><td>MID (Merchant Identifier)</td></tr>
<tr><td>TID (Terminal Identifier)</td></tr>
<tr><td>Entry mode: contactless chip</td></tr>
<tr><td>EMV data (Europay, Mastercard and Visa chip data)</td></tr>
<tr><td>Encrypted in transit</td></tr>
</table>
</td>
<td valign="top">None</td>
<td valign="top">
<table>
<tr><td>Terminal offline or timeout</td></tr>
<tr><td>Acquirer declines internally: MID inactive</td></tr>
<tr><td>Acquirer declines internally: TID not linked to the merchant</td></tr>
<tr><td>Acquirer declines internally: merchant limit exceeded</td></tr>
<tr><td>Acquirer declines internally: BIN (Bank Identification Number) not recognised</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">3</td>
<td valign="top">Authorization</td>
<td valign="top">Acquirer</td>
<td valign="top">Visa network</td>
<td valign="top">
<table>
<tr><td>Request forwarded (0100)</td></tr>
<tr><td>Same fields as step 2</td></tr>
</table>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<table>
<tr><td>Network declines internally: format error</td></tr>
<tr><td>Network declines internally: acquirer not registered</td></tr>
<tr><td>Network declines internally: no active issuer for the BIN</td></tr>
<tr><td>Network declines internally: timeout</td></tr>
<tr><td>Stand-in processing if the issuer is unreachable</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">4</td>
<td valign="top">Authorization</td>
<td valign="top">Visa network</td>
<td valign="top">Issuer (Wealthsimple Payments Inc.)</td>
<td valign="top">
<table>
<tr><td>Request delivered (0100)</td></tr>
<tr><td>Same fields as step 2</td></tr>
<tr><td>Network reference number added</td></tr>
</table>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<table>
<tr><td>Issuer declines internally: cryptogram mismatch</td></tr>
<tr><td>Issuer declines internally: ATC inconsistent</td></tr>
<tr><td>Issuer declines internally: card blocked or expired</td></tr>
<tr><td>Issuer declines internally: insufficient funds (code 51)</td></tr>
<tr><td>Issuer declines internally: limit exceeded</td></tr>
<tr><td>No answer before timeout</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">5</td>
<td valign="top">Authorization</td>
<td valign="top">Issuer</td>
<td valign="top">Visa network</td>
<td valign="top">
<table>
<tr><td>Response (0110)</td></tr>
<tr><td>Response code (field 39)</td></tr>
<tr><td>Approval code</td></tr>
<tr><td>Issuer EMV data</td></tr>
</table>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<table>
<tr><td>Response lost or late</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">6</td>
<td valign="top">Authorization</td>
<td valign="top">Visa network</td>
<td valign="top">Acquirer</td>
<td valign="top">
<table>
<tr><td>Response forwarded (0110)</td></tr>
<tr><td>Same fields as step 5</td></tr>
</table>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<table>
<tr><td>Response lost or late</td></tr>
<tr><td>Acquirer may send a reversal (0400) to cancel the hold</td></tr>
</table>
</td>
</tr>
<tr>
<td valign="top">7</td>
<td valign="top">Authorization</td>
<td valign="top">Acquirer</td>
<td valign="top">Terminal</td>
<td valign="top">
<table>
<tr><td>Response forwarded (0110)</td></tr>
<tr><td>Result shown to the café: Approved or Declined</td></tr>
</table>
</td>
<td valign="top">None</td>
<td valign="top">
<table>
<tr><td>Terminal never receives it</td></tr>
<tr><td>Timeout and reversal</td></tr>
</table>
</td>
</tr>
</tbody>
</table>
