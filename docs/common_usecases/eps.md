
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

A DeltaPay account can receive payments from other switch participants and send to the supported recipient institutions and schemes listed below.

DeltaPay abstracts the complexity of the switch, handling connectivity, settlement, and collateral requirements, so you can focus purely on your product and user experience.

<!-- # EPS Overview -->

### EWLT vs ACCT

The EPS distinguishes between two account schemes. **EWLT** (eWallet) refers to mobile money accounts, typically identified by phone-number-based formats. **ACCT** (Account) refers to traditional bank accounts, which follow institution-specific account numbering structures.  

**Exception – DeltaPay**

While DeltaPay supports both account-based and wallet-based user models internally, all DeltaPay accounts are represented as **EWLT** on the switch.

## Current EPS Participants

A switch participant can receive an outbound DeltaPay payment only on a scheme enabled for that institution. The following routes are configured for **production** by the receipt release. Keep agent codes and account identifiers as strings. The examples illustrate accepted formats. Only a successful preview verifies a recipient.

| Institution | Agent code | ACCT format and example | EWLT format and example |
| --- | --- | --- | --- |
| Eswatini Bank | `103001` | 11 digits starting with 770 or 774, e.g. `77012345678` | — |
| First National Bank | `103002` | 11 digits starting with 5, 62 or 63, e.g. `51234567890` | — |
| Nedbank | `103003` | 11 digits starting with 1199, 1299, 2000, 3000, 4000, 5000, 6000, 7000 or 8000, e.g. `11991234567` | Local number starts with 7, e.g. `26876123456` |
| Eswatini Mobile | `203001` | — | Local number starts with 79, e.g. `26879123456` |
| InstaCash | `203002` | — | Local number starts with 7, e.g. `26876123456` |
| MTN Fintech | `203003` | — | Local number starts with 76 or 78, e.g. `26878123456` |
| Swaziland Building Society | `203005` | 11 digits starting with 5, e.g. `51234567890` | Local number starts with 7, e.g. `26876123456` |

For EWLT on the direct API, the eight-digit local number and its `268` or `+268` form identify the same wallet. The [bulk CSV format](bulk_csv.md) requires international digits without a plus sign.

Development also configures ACCT routes for Standard Bank (`103004`), Central Bank of Eswatini (`103006`) and Letshego (`103007`) where those agents are present. Unayo (`203004`) is disabled. To pay another DeltaPay account (`203006`), use a [DeltaPay transfer](b2c.md). External institutions can still send incoming EPS payments to DeltaPay.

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

These instructions describe the **receipt-enabled API**. Confirm that your target environment returns `lookup_receipt` and `expires_at` on a successful preview before releasing a client that requires them. Check the enforcement date with DeltaPay when migrating an existing integration.

1. [Preview the withdrawal](#check-preview-eps-withdrawal) and check `transaction_possible.possible`.
2. Send the payment using either signing flow below. Include the receipt from that preview and authenticate as the same wallet owner.
3. Track submission using the blockchain tracking ID and use the [transaction callbacks](../getting_started/callbacks.md) to follow the payment outcome.

Partners use the sending wallet's linked API key in `x-api-key`. User integrations use the wallet owner's bearer token. This applies to preview and both initiation routes, including server-side signing. [Authentication](../getting_started/authentication.md)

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


Preview checks whether the sender can fund the withdrawal including its fee, validates the recipient agent, scheme and account format, and asks EPS to verify that recipient. A positive reply matching the original enquiry produces a receipt. A successful preview creates no payment and reserves no funds. This endpoint replaces the standalone `POST /eps/enquire` route in this release.

#### Request Parameters

* `sender_wallet_address`: *string*
* `amount`: a positive SZL amount with up to 16 digits in total and at most two decimal places (for example, `125.50`). It must retain its cent value at the payment interface.
* `instructed_agent_id`: *string*
* `creditor_account_id`: *string*
* `creditor_account_scheme`: *string (`EWLT` or `ACCT`)*


The `sender_wallet_address` must be [linked](../getting_started/setup.md#link-api-key) to an account.

The `instructed_agent_id` identifies the switch participant to which the funds are sent. The `creditor_account_id` is typically an account number or phone number, depending on the receiving institution. Refer to the [participant table](#current-eps-participants) for institution-specific account formats.


For example, to preview E125.50 to a First National Bank account, send the following request with the linked wallet credential. Substitute your registered wallet address and recipient.

```http
GET /transaction/eps-withdrawal-preview?sender_wallet_address=0x1111111111111111111111111111111111111111&amount=125.50&instructed_agent_id=103002&creditor_account_id=51234567890&creditor_account_scheme=ACCT
x-api-key: <linked-api-key>
```

#### Response structure

A successful preview returns `transaction_possible`, `fee_info`, an opaque `lookup_receipt` string and `expires_at` in Unix seconds (UTC). Pass the string unchanged in the JSON body of either send route. The 60 seconds start when EPS verifies the recipient and apply when initiation reaches DeltaPay. Signing and settlement can finish later.

The receipt is bound to the authenticated user or API key, sender wallet, amount, agent, normalized account and scheme. Preview again if any of those change. A declined preview returns `transaction_possible.possible: false` with `error_name` and `error_arguments` and has no usable receipt.

Both send routes require a valid receipt. A missing, expired or mismatched receipt returns HTTP 422 with `detail.code` equal to `EPS_LOOKUP_RECEIPT_REQUIRED` before a transaction is created. A matching receipt can be reused within its lifetime and each send can create a payment. After a timeout with an unknown outcome, reconcile before submitting again.

For a review or PIN flow, check `expires_at` immediately before sending. The DeltaPay app refreshes the same payment in the background when ten seconds or less remain (receipt age 50 seconds). If the new preview changes the fee or cashback, show the updated terms for confirmation. If the lookup is declined, stop. The same refresh is safe on the explicit `EPS_LOOKUP_RECEIPT_REQUIRED` rejection.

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

A failed recipient check can return HTTP 200 with `transaction_possible.possible` set to `false`. A local rejection includes the validation reason. A switch decline can also include its EPS code and description in `error_arguments`.

Ten local recipient failures within five minutes start a ten-minute cooldown for the affected credential or sender. Unknown agents, disabled schemes, invalid account formats and DeltaPay recipients count. The tenth lookup returns its usual validation result. Further enquiries during cooldown return HTTP 429 with `Retry-After` in seconds. Wait that long before requesting another preview. EPS declines, including closed or blocked accounts, do not count.

A missing credential returns HTTP 401. A valid credential that does not own the sending wallet returns HTTP 403. If the recipient directory or lookup controls are unavailable, HTTP 503 indicates the service is temporarily unavailable.

### Send and Sign Transaction (Recommended Flow)

For most server-side integrations, you should use:

[`POST /transaction/eps-withdrawal`](https://api.dev.deltacrypt.net/docs#/transactions/eps_withdrawal_transaction_eps_withdrawal_post)

This call verifies the receipt before creating a transaction, then signs and submits the blockchain transaction. EPS processing continues asynchronously. The response acknowledges submission.

**Request body**

* `private_key`: *string*
* `lookup_receipt`: *string* from the successful preview
* `amount`: *number*
* `note`: *Optional[string]*
* `metadata`: *Optional[string]*
* `instructed_agent_id`: *string*
* `creditor_account_id`: *string*
* `creditor_account_scheme`: *string (`EWLT` or `ACCT`)*

Use the key for the wallet address sent at preview. `metadata` can carry your own reconciliation reference.

For the E125.50 preview above, substitute the actual receipt and signing key. Use the same credential header as on the preview.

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

### Scheduled EPS sweeps

For an EPS-only business account sweep, configure `destination_type` as `external` and supply `eps_agent_id`, `eps_account_number` and `eps_account_scheme` on `POST /account-sweep/create` or when changing the destination with `POST /account-sweep/update`. Use `EWLT` for wallets. The scheme defaults to `ACCT`. Omit the bank fallback fields for an EPS-only sweep.

Once the configured minimum balance is met, the sweep sets aside the retained balance and splits the remaining budget into instalments of up to E10,000 each payable to the recipient. Each instalment's debit includes its fee. DeltaPay obtains a fresh preview for each payment immediately before initiation and waits for EPS settlement before sending the next instalment. Changing or pausing the destination stops the remaining unsent instalments. Previously submitted payments retain their own transaction records. [Account sweep API](https://api.dev.deltacrypt.net/docs#/account-sweep)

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