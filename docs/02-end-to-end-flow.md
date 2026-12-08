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
<ul>
<li>Amount $5.00 from the POS</li>
<li>PAN (Primary Account Number)</li>
<li>Expiry date</li>
<li>Cryptogram (one-time code for this transaction)</li>
<li>ATC (Application Transaction Counter)</li>
</ul>
</td>
<td valign="top">None</td>
<td valign="top">
<ul>
<li>Card not read</li>
<li>Expired card</li>
<li>Over contactless limit (PIN needed)</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">2</td>
<td valign="top">Authorization</td>
<td valign="top">Terminal</td>
<td valign="top">Acquirer</td>
<td valign="top">
<ul>
<li>Authorization request (ISO 8583 message type 0100)</li>
<li>PAN</li>
<li>Amount</li>
<li>Date/time</li>
<li>MCC (Merchant Category Code)</li>
<li>MID (Merchant Identifier)</li>
<li>TID (Terminal Identifier)</li>
<li>Entry mode: contactless chip</li>
<li>EMV data (Europay, Mastercard and Visa chip data)</li>
<li>Encrypted in transit</li>
</ul>
</td>
<td valign="top">None</td>
<td valign="top">
<ul>
<li>Terminal offline or timeout</li>
<li>Acquirer declines internally: MID inactive</li>
<li>Acquirer declines internally: TID not linked to the merchant</li>
<li>Acquirer declines internally: merchant limit exceeded</li>
<li>Acquirer declines internally: BIN (Bank Identification Number) not recognised</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">3</td>
<td valign="top">Authorization</td>
<td valign="top">Acquirer</td>
<td valign="top">Visa network</td>
<td valign="top">
<ul>
<li>Request forwarded (0100)</li>
<li>Same fields as step 2</li>
</ul>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<ul>
<li>Network declines internally: format error</li>
<li>Network declines internally: acquirer not registered</li>
<li>Network declines internally: no active issuer for the BIN</li>
<li>Network declines internally: timeout</li>
<li>Stand-in processing if the issuer is unreachable</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">4</td>
<td valign="top">Authorization</td>
<td valign="top">Visa network</td>
<td valign="top">Issuer (Wealthsimple Payments Inc.)</td>
<td valign="top">
<ul>
<li>Request delivered (0100)</li>
<li>Same fields as step 2</li>
<li>Network reference number added</li>
</ul>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<ul>
<li>Issuer declines internally: cryptogram mismatch</li>
<li>Issuer declines internally: ATC inconsistent</li>
<li>Issuer declines internally: card blocked or expired</li>
<li>Issuer declines internally: insufficient funds (code 51)</li>
<li>Issuer declines internally: limit exceeded</li>
<li>No answer before timeout</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">5</td>
<td valign="top">Authorization</td>
<td valign="top">Issuer</td>
<td valign="top">Visa network</td>
<td valign="top">
<ul>
<li>Response (0110)</li>
<li>Response code (field 39)</li>
<li>Approval code</li>
<li>Issuer EMV data</li>
</ul>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<ul>
<li>Response lost or late</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">6</td>
<td valign="top">Authorization</td>
<td valign="top">Visa network</td>
<td valign="top">Acquirer</td>
<td valign="top">
<ul>
<li>Response forwarded (0110)</li>
<li>Same fields as step 5</li>
</ul>
</td>
<td valign="top">None at this stage</td>
<td valign="top">
<ul>
<li>Response lost or late</li>
<li>Acquirer may send a reversal (0400) to cancel the hold</li>
</ul>
</td>
</tr>
<tr>
<td valign="top">7</td>
<td valign="top">Authorization</td>
<td valign="top">Acquirer</td>
<td valign="top">Terminal</td>
<td valign="top">
<ul>
<li>Response forwarded (0110)</li>
<li>Result shown to the café: Approved or Declined</li>
</ul>
</td>
<td valign="top">None</td>
<td valign="top">
<ul>
<li>Terminal never receives it</li>
<li>Timeout and reversal</li>
</ul>
</td>
</tr>
</tbody>
</table>
