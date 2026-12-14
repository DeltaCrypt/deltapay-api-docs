
# Eswatini Payment Switch (EPS)

The **EPS (Eswatini Payment Switch)** is the national payment infrastructure operated under the oversight of the Central Bank of Eswatini. It connects banks, mobile money providers, and other financial institutions into a single interoperable network.

### Why it matters

- **Interoperability:** Enables transfers across different institutions (banks, mobile wallets, and fintechs) instead of siloed systems.  
- **Real-time payments:** Supports near-instant transactions between participants.  
- **Standardisation:** Provides a common scheme, message formats, and rules for all integrations.  
- **Financial inclusion:** Expands reach by allowing users on different platforms to transact seamlessly.  
- **Regulatory backbone:** Acts as the core infrastructure for national payment flows under central bank governance.


### Access via DeltaPay APIs

The EPS is accessible directly through the existing DeltaPay APIs, meaning no separate integration, licensing, or onboarding onto the switch is required.

By integrating once with DeltaPay, you gain **all-in-one access** to the national payment network, allowing you to use your DeltaPay account to **collect from and disburse to any domestic institution** (banks, mobile money providers, and other licensed participants on the switch).

DeltaPay abstracts the complexity of the switch, handling connectivity, settlement, and collateral requirements, so you can focus purely on your product and user experience.

<!-- # EPS Overview -->

### EWLT vs ACCT

The EPS distinguishes between two account schemes. **EWLT** (eWallet) refers to mobile money accounts, typically identified by phone-number-based formats. **ACCT** (Account) refers to traditional bank accounts, which follow institution-specific account numbering structures.  

**Exception – DeltaPay**

While DeltaPay supports both account-based and wallet-based user models internally, all DeltaPay accounts are represented as **EWLT** on the switch.

## Current EPS Participants

The following table is based on the *Wallet and Account Guidelines* published by the Central Bank of Eswatini.

Within the context of the switch, participating institutions are referred to as **agents**. The table lists the agents and schemes you can **send to in production**. Pass agent codes and account identifiers as strings. Match the regular expression against the whole identifier. For `EWLT`, match the eight-digit local number. The direct API also accepts that number prefixed with `268` or `+268`. The [bulk CSV format](bulk_csv.md#phone-number-format) requires international digits without a plus sign.

| Institution | Agent code | Scheme | Account format regex | Examples |
| --- | --- | --- | --- | --- |
| Eswatini Bank | `103001` | ACCT | `77[04][0-9]{8}` | `77012345678`, `77412345678` |
| First National Bank | `103002` | ACCT | <code>5[0-9]{10}&#124;6[23][0-9]{9}</code> | `51234567890`, `62123456789`, `63123456789` |
| Nedbank | `103003` | ACCT | <code>(1[12]99&#124;[2-8]000)[0-9]{7}</code> | `11991234567`, `12991234567`, `80001234567` |
| Swaziland Building Society | `203005` | ACCT | `5[0-9]{10}` | `51234567890`, `50101010101` |
| Nedbank | `103003` | EWLT | `7[0-9]{7}` | `76123456` |
| Eswatini Mobile | `203001` | EWLT | `79[0-9]{6}` | `79123456` |
| InstaCash | `203002` | EWLT | `7[0-9]{7}` | `79123456`, `76123456`, `78123456` |
| MTN Fintech | `203003` | EWLT | `7[68][0-9]{6}` | `76123456`, `78123456` |
| Swaziland Building Society | `203005` | EWLT | `7[0-9]{7}` | `79123456`, `76123456`, `78123456` |

Nedbank and Swaziland Building Society support both schemes under the same agent code. Choose `ACCT` for a bank account and `EWLT` for a mobile wallet.

For testing in the development environment, the additional ACCT formats are listed below. Use preview to confirm that the participant and recipient are available.

| Institution | Agent code | Scheme | Account format regex | Examples |
| --- | --- | --- | --- | --- |
| Standard Bank | `103004` | ACCT | `911[0-9]{10}` | `9111234567890`, `9110101010101` |
| Central Bank of Eswatini | `103006` | ACCT | <code>10001620[0-9]{4}&#124;100004[0-9]{6}&#124;1008[0-9]{8}&#124;(200&#124;203&#124;204&#124;205&#124;101&#124;100&#124;748)[0-9]{9}</code> | `100016201234`, `748123456789` |
| Letshego | `103007` | ACCT | `209[0-9]{8}` | `20912345678` |

Unayo (`203004`) is unavailable for outbound EPS payments. To pay another DeltaPay account (`203006`), use a [DeltaPay transfer](b2c.md). External institutions can send incoming EPS payments to DeltaPay using the `EWLT` scheme.

## Receiving from Switch Participants

### User Flow

A user initiates an EPS transfer (often referred to as a *fast transfer*) from their bank or mobile money platform to a DeltaPay account.

As with DeltaPay-to-DeltaPay transactions, incoming transactions and their status changes are delivered via the standard [IPNs](../common_usecases/c2b.md#instant-payment-notification-ipn), provided a callback is registered for the recipient account ID.

### Example IPN Payload (Incoming)

```json
{
    "transaction_id": 4200,
    "transaction_type": "eps_mint",
    "transaction_status": "succeeded",
    "initialisation_time": "2026-04-23T18:00:50.148951",
    "settled_time": "2026-04-23T18:05:51.786546",
    "note": "Order 69",
    "metadata": null,
    "source_of_funds": null,
    "bank_account": null,
    "sender_account_id": null,
    "sender_account_name": null,
    "sender_name": null,
    "sender_till_name": null,
    "sender_phone_country_dialcode": null,
    "sender_phone_number": null,
    "recipient_account_id": 58,
    "recipient_account_name": "Test",
    "recipient_name": "DeltaPay",
    "recipient_till_name": null,
    "recipient_phone_country_dialcode": null,
    "recipient_phone_number": null,
    "amount": 42,
    "cashback_received": 0,
    "cashback_spent": 0,
    "fee": 0,
    "commission_amount": 0,
    "direction": "in",
    "payment_request_id": null,
    "eps_debtor_account_id": "77012345678",
    "eps_debtor_name": null,
    "eps_debtor_account_scheme": "ACCT",
    "eps_instructing_agent_id": "103001",
    "eps_instructing_agent_name": "Eswatini Bank",
    "eps_creditor_account_id": "58",
    "eps_creditor_name": null,
    "eps_creditor_account_scheme": "EWLT",
    "eps_instructed_agent_id": "203006",
    "eps_instructed_agent_name": "DeltaPay",
    "promotion_data": null,
    "signature": "Ny2QULuN8cga2i0mnvE............."
}
```

### EPS-Specific Fields

For EPS transactions, additional fields are populated to reflect switch-level data:

| Field | Description |
|------|-------------|
| `eps_debtor_account_id` | The **sender’s account identifier** on the switch (i.e. the party initiating the payment). |
| `eps_debtor_name` | Name of the sender, if provided by the originating institution (often `null`). |
| `eps_debtor_account_scheme` | Scheme of the sender account (`EWLT` or `ACCT`). |
| `eps_instructing_agent_id` | The institution that **initiated the payment** on behalf of the sender (e.g. the sender’s bank or wallet provider). |
| `eps_instructing_agent_name` | Name of the institution that **initiated the payment** on behalf of the sender. |
| `eps_creditor_account_id` | The **recipient account identifier** on the switch (i.e. the intended destination of the funds). |
| `eps_creditor_name` | Name of the recipient, if provided (often `null`). |
| `eps_creditor_account_scheme` | Scheme of the recipient account (`EWLT` or `ACCT`). |
| `eps_instructed_agent_id` | The institution that **receives and processes the funds** on behalf of the recipient. |
| `eps_instructed_agent_name` | Name of the institution that **receives and processes the funds** on behalf of the recipient. |

#### Mapping to DeltaPay Terminology

- **Debtor** &rarr; Sender  
- **Creditor** &rarr; Recipient  
- **Instructing Agent** &rarr; Sender’s institution (where the payment originates)  
- **Instructed Agent** &rarr; Recipient’s institution (where the payment is received)

The **payment reference** provided by the sender is mapped to the `note` field in DeltaPay.

### DeltaPay-Specific Behaviour (Incoming Payments)

For EPS transactions received by DeltaPay:
- **Debtor (sender)** is external
- **Creditor (recipient)** is always a DeltaPay account

- `eps_creditor_account_id` corresponds to the **DeltaPay account ID or phone number** that received the funds.
- The following fields are always set as:
    ```json
    {
      "eps_creditor_name": null,
      "eps_creditor_account_scheme": "EWLT",
      "eps_instructed_agent_id": "203006",
      "eps_instructed_agent_name": "DeltaPay"
    }
    ```
- The `transaction_type` will always be `eps_mint`

Incoming EPS transactions can, therefore, be handled using the same logic as standard DeltaPay-to-DeltaPay transactions. On the DeltaPay side, the funds are credited to the recipient account and represented as `eps_mint` transactions.


### Payment References

The EPS currently does not support a native *Request to Pay* mechanism or structured metadata fields comparable to DeltaPay payment requests, as a result:

- There is no guaranteed way to attach structured metadata that will be returned with the transaction.
- Senders may optionally include a payment reference on their originating platform.

This reference is received by DeltaPay in the `note` field and can assist with reconciliation in addition to sender, amount, and timestamp matching.

For reconciliation and business logic, integrators should rely on:

- `transaction_status`
- `eps_debtor_account_id` (sender)
- `amount`
- `initialisation_time` and `settled_time`
- `note` (payment reference, if provided)


## Sending to Switch participants

The general flow is very similar to the [DeltaPay-to-DeltaPay disbursement flow](b2c.md). For an EPS payment, preview is required because the switch must verify the recipient before you send.

1. [Preview the withdrawal](#check-preview-eps-withdrawal) and check `transaction_possible.possible`.
2. Send and sign the transfer in a single call (recommended), or sign it on your side. Both flows use the receipt from the successful preview.
3. Optionally, check the [blockchain transaction status](blockchain.md#get-blockchain-transaction-status) using the tracking ID returned on submission.
4. Receive a [callback (IPN)](../getting_started/callbacks.md) when the DeltaPay transaction status changes.
5. Use the DeltaPay `transaction_id` from the IPN to query the transaction.

Send the same `x-api-key` header on the preview and on either initiation route. Use the API key [linked to the sending wallet](../getting_started/setup.md#link-api-key), including when DeltaPay signs the transaction for you.

### Recommended flow

Use [`POST /transaction/eps-withdrawal`](https://api.dev.deltacrypt.net/docs#/transactions/eps_withdrawal_transaction_eps_withdrawal_post).

Send the recipient, amount, `lookup_receipt` and the sending wallet's `private_key` in the same JSON request. DeltaPay derives the sender address from the key and returns a numeric `tracking_id` for the submitted blockchain transaction. [Example request and response](#send-and-sign-transaction-recommended-flow)

### Manual / raw-transaction flow (advanced)

If you cannot send the private key, you can use the raw-transaction flow:

1. Include the preview’s `lookup_receipt` in the request body when calling [`POST /transaction/initiate-eps-withdrawal`](https://api.dev.deltacrypt.net/docs#/transactions/initiate_eps_withdrawal_transaction_initiate_eps_withdrawal_post) to obtain `transaction_id`, `raw_transaction` and `topic`
2. Sign it on your side
3. Submit the signed bytes and the returned `topic` using [`POST /blockchain/signed-transaction`](https://api.dev.deltacrypt.net/docs#/blockchain/send_signed_transaction_blockchain_signed_transaction_post)

This is only needed when your key-management requirements prevent you from using the recommended flow.
Details of signing and submitting raw transactions are described in the [blockchain section](blockchain.md).

### Check / Preview EPS Withdrawal

[`GET /transaction/eps-withdrawal-preview`](https://api.dev.deltacrypt.net/docs#/transactions/get_preview_eps_withdrawal_transaction_eps_withdrawal_preview_get) 


This endpoint is similar to the [DeltaPay-to-DeltaPay transfer preview](b2c.md#check-preview-transaction). It tells you whether to proceed and what fee to show your customer before you create a transaction.

DeltaPay checks whether the sender can fund the withdrawal and its fee, and validates the recipient’s agent, scheme and account format. It then asks the EPS whether the recipient account is active. When the switch verifies the recipient for that enquiry, DeltaPay returns a lookup receipt.

This does **not** guarantee that the transaction will succeed. The EPS enquiry only checks whether the target account is active. It does not validate the receiving institution’s transaction or account limits. The same race conditions that apply to standard transfer previews also apply here. For example, preview reserves no funds, so the sender’s available balance can change before the payment is submitted. Use the IPN to confirm the payment outcome.

#### Request Parameters

* `sender_wallet_address`: *string*
* `amount`: a positive SZL amount with up to 16 digits in total and at most two decimal places (for example, `125.50`). It must retain its cent value at the payment interface.
* `instructed_agent_id`: *string*
* `creditor_account_id`: *string*
* `creditor_account_scheme`: *string (`EWLT` or `ACCT`)*


The `sender_wallet_address` must be [linked](../getting_started/setup.md#link-api-key) to an account.

The `instructed_agent_id` identifies the switch participant to which the funds are sent. The `creditor_account_id` is typically an account number or phone number, depending on the receiving institution. Refer to the [participant table](#current-eps-participants) for institution-specific account formats.


For example, to preview E125.50 to a First National Bank account, send the following request with your API key. Substitute your registered wallet address and recipient.

```http
GET /transaction/eps-withdrawal-preview?sender_wallet_address=0x1111111111111111111111111111111111111111&amount=125.50&instructed_agent_id=103002&creditor_account_id=51234567890&creditor_account_scheme=ACCT
x-api-key: <linked-api-key>
```

#### Response structure

Read `transaction_possible.possible` first:

* If `true`, `transaction_possible` includes the `sender_account_id`. Use `fee_info` to show the fee and any cashback to your customer. Pass the `lookup_receipt` string unchanged in the JSON body when you initiate the withdrawal.
* If `false`, `error_name` and `error_arguments` inside `transaction_possible` explain why the transfer cannot proceed. The fee, receipt and expiry fields (`fee_info`, `lookup_receipt`, `expires_at`) are null. You can show the reason to the customer before they try to send.

The receipt is valid for **60 seconds** from recipient verification. `expires_at` is the expiry time in Unix seconds (UTC). DeltaPay checks it when initiation reaches the API. Local signing and settlement can finish later. Use the same API key, sender wallet, amount, agent, recipient account and scheme for both requests. If any change, preview the new payment details.

Both send routes require a valid receipt. A missing, expired or mismatched receipt returns HTTP 422 with `detail.code` equal to `EPS_LOOKUP_RECEIPT_REQUIRED` before a transaction is created. A matching receipt can be reused within its lifetime and each send can create a payment. After a timeout with an unknown outcome, reconcile before submitting again.

If your customer reviews a payment before sending, check `expires_at` after confirmation. For example, preview again when ten seconds or less remain to allow time for the send request. If the fee or cashback changes, show the updated terms for confirmation. If the lookup is declined, stop.

**Successful preview**

```json
{
  "transaction_possible": {
    "possible": true,
    "sender_account_id": 26,
    "fee": 10.0
  },
  "fee_info": {
    "fee": 10.0,
    "cashback_received": null
  },
  "lookup_receipt": "1800000000.<opaque-tag>",
  "expires_at": 1800000060
}
```

**Example EPS decline**

```json
{
  "transaction_possible": {
    "possible": false,
    "error_name": "EPS_CREDITOR_ACCOUNT_VALIDATION_FAILED",
    "error_arguments": [
      "AC03",
      "Creditor account number invalid or missing.",
      "203005",
      "26876123456",
      "EWLT"
    ]
  },
  "fee_info": null,
  "lookup_receipt": null,
  "expires_at": null
}
```

#### Failed lookups and cooldowns

A failed recipient check can return HTTP 200 with `transaction_possible.possible` set to `false`. A local rejection includes the validation reason. For a recognised switch decline such as `AC03`, the first two entries in `error_arguments` are the EPS reason code and DeltaPay’s standard description for that code.

Ten local recipient failures within five minutes start a ten-minute cooldown for the affected credential or sender. Unknown agents, disabled schemes, invalid account formats and DeltaPay recipients count. The tenth lookup returns its usual validation result. Further enquiries during cooldown return HTTP 429 with `Retry-After` in seconds. Wait that long before requesting another preview. EPS declines, including closed or blocked accounts, do not count.

A missing API key returns HTTP 401. An API key that is not linked to the sending wallet returns HTTP 403. HTTP 503 means the lookup service is temporarily unavailable.

### Send and Sign Transaction (Recommended Flow)

For most server-side integrations, you should use:

[`POST /transaction/eps-withdrawal`](https://api.dev.deltacrypt.net/docs#/transactions/eps_withdrawal_transaction_eps_withdrawal_post)

In a single call, DeltaPay:

1. Checks the payment details, verifies the receipt and confirms that the API key is linked to the signing wallet.
2. Creates the DeltaPay transaction.
3. Constructs the underlying raw blockchain transaction.
4. Signs it using the private key you provide.
5. Submits the signed transaction for blockchain processing and returns a **tracking ID** so you can follow it.

EPS processing continues asynchronously. A successful HTTP response acknowledges submission. Use the [transaction callback](../getting_started/callbacks.md) to find out whether the payment settled.

**Request body**

* `private_key`: *string*
* `lookup_receipt`: *string* from the successful preview
* `amount`: *number*
* `note`: *Optional[string]*
* `metadata`: *Optional[string]*
* `instructed_agent_id`: *string*
* `creditor_account_id`: *string*
* `creditor_account_scheme`: *string (`EWLT` or `ACCT`)*

The `private_key` must correspond to the [linked wallet address](../getting_started/setup.md#link-api-key) you sent at preview. The optional `metadata` is a free-form string, for example a JSON-encoded order reference you can use for reconciliation.

To send the E125.50 payment from the [First National Bank preview example](#check-preview-eps-withdrawal), use the same `x-api-key` header. Substitute the returned receipt and your signing key in the request body:

```json
{
  "private_key": "<sender-wallet-private-key>",
  "amount": 125.50,
  "instructed_agent_id": "103002",
  "creditor_account_id": "51234567890",
  "creditor_account_scheme": "ACCT",
  "lookup_receipt": "<lookup_receipt from preview>"
}
```

For local signing, send the same payload to `POST /transaction/initiate-eps-withdrawal` with `sender_wallet_address` in place of `private_key`.

**Example response**

```json
{
  "success": true,
  "tracking_id": 420
}
```

Pass `tracking_id` as the `transaction_id` query parameter to [Get Blockchain Transaction Status](blockchain.md#get-blockchain-transaction-status). The blockchain tracking ID and the DeltaPay transaction ID in the IPN identify different records.

### Example Payload (Outgoing)

```json
{
    "transaction_id": 10000,
    "transaction_type": "eps_withdrawal",
    "transaction_status": "approved",
    "initialisation_time": "2026-04-22T18:00:50.148951",
    "settled_time": null,
    "note": "Rent for uncle Tom",
    "metadata": null,
    "source_of_funds": null,
    "bank_account": null,
    "sender_account_id": 58,
    "sender_account_name": "Test",
    "sender_name": "DeltaPay",
    "sender_till_name": null,
    "sender_phone_country_dialcode": null,
    "sender_phone_number": null,
    "recipient_account_id": null,
    "recipient_account_name": null,
    "recipient_name": "n/a",
    "recipient_till_name": null,
    "recipient_phone_country_dialcode": null,
    "recipient_phone_number": null,
    "amount": 42,
    "cashback_received": 0,
    "cashback_spent": 0,
    "fee": 10,
    "commission_amount": 0,
    "direction": "out",
    "payment_request_id": null,
    "eps_debtor_account_id": "58",
    "eps_debtor_name": null,
    "eps_debtor_account_scheme": "EWLT",
    "eps_instructing_agent_id": "203006",
    "eps_instructing_agent_name": "DeltaPay",
    "eps_creditor_account_id": "51234567890",
    "eps_creditor_name": null,
    "eps_creditor_account_scheme": "ACCT",
    "eps_instructed_agent_id": "103002",
    "eps_instructed_agent_name": "First National Bank",
    "promotion_data": null,
    "signature": "E4hLq13GRblPnJ............."
}
```
