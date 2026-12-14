# DeltaPay Bulk Payment Import CSV Specification

## 1. Purpose

This CSV format is used to submit bulk payment instructions into DeltaPay.

It supports the following payment routes:

* **DELTA**: DeltaPay to DeltaPay payments
* **EPS**: EPS fast payments up to and including **E50,000** per row
* **BANK**: bank transfer payments, typically for payments above **E50,000**

Each CSV row represents one payment instruction.

Submit the file to `POST /transaction/bulk-csv` as `multipart/form-data` with fields `file` and `private_key`. For EPS rows, use the private key for the wallet linked to your API key. DeltaPay derives the wallet address from the signing key and obtains the lookup receipt for each eligible EPS payment. The upload takes no separate authentication header or receipt. A successful upload returns HTTP 202 with `{"success": true}` and queues background processing. Use payment callbacks to reconcile individual outcomes.


## 2. File format

* File type: **CSV**
* Encoding: **UTF-8**
* Delimiter: **comma (, )**
* Size limits: 5 MiB and 10,000 payment rows per upload
* First row: **header row required**, including `payment_method` and `amount`
* One payment instruction per row
* Empty values should be left blank
* Do not include formulas or multiple values in one cell

### General rules

* Column names must match the specification exactly
* Amounts may be whole SZL or have up to two decimal places. Use a period as the decimal separator, for example `1500.00`.
* No currency column is included; all amounts are assumed to be **SZL / E**
* Values are **case-sensitive** and must match exactly
* No abbreviations or alternative spellings are allowed
* Any value outside this list will result in validation failure

### Phone number format

All phone numbers in the CSV must

* be in **international format without the "+" symbol**
* contain **country code + number**
* contain **digits only (no spaces, dashes, or brackets)**

**Example**

```
26878725616
```

### Validation behaviour

#### File-level validation

- Invalid CSV format → entire file rejected
- Missing required headers → entire file rejected
- An upload that requires EPS validation during an active lookup cooldown returns HTTP 429 with `Retry-After` before any rows are queued, including DELTA and BANK rows in the same file.

#### Row-level validation

- Invalid rows are rejected individually
- The worker processes eligible rows independently. If a submission outcome is uncertain, it can stop before sending the remaining rows. Reconcile before resubmitting.
- Only fields relevant to the selected `payment_method` may be populated
- Any unrelated field being non-empty must result in validation failure

### Whitespace

- No leading or trailing whitespace allowed
- Empty strings and whitespace-only values are treated as empty


## 3. High-level design

The file uses one required routing field:

* `payment_method`

Allowed values:

* `DELTA`
* `EPS`
* `BANK`

This determines which recipient fields are required for that row.

## 4. Column specification

### 4.1 Common columns

These columns apply to all rows.

| Column             |                    Required | Type    | Description                                                                   |
| ------------------ | --------------------------: | ------- | ----------------------------------------------------------------------------- |
| `payment_method`   |                         Yes | enum    | One of `DELTA`, `EPS`, `BANK`                                                 |
| `amount`           |                         Yes | decimal | Payment amount in SZL                                                         |
| `note`             |                          No | string  | Human-readable payment note                                                   |
| `client_reference` | No but strongly recommended | string  | External reference stored in transaction metadata for reconciliation |

Use a unique `client_reference` for each payment. Submitting the same reference or file again can create duplicate payments.

#### Amount validation

- Must be greater than `0`
- Maximum of 2 decimal places
- Must not exceed system or regulatory limits
    - For `EPS`, must be `<= 50,000`
    - `BANK` also accepts positive amounts at or below E50,000.


### 4.2 DELTA recipient columns

These columns are used only when `payment_method = DELTA`.

Exactly **one** of the following must be provided:

* `delta_recipient_account_id`
* `delta_recipient_username`
* `delta_recipient_phone_number`

| Column                         | Required for DELTA | Type   | Description           |
| ------------------------------ | -----------------: | ------ | --------------------- |
| `delta_recipient_account_id`   |      Conditionally | string | DeltaPay account ID   |
| `delta_recipient_username`     |      Conditionally | string | DeltaPay username     |
| `delta_recipient_phone_number` |      Conditionally | string | DeltaPay phone number |
| `transaction_type` |          No but recommended | string  | Source-defined transaction type, preferably populated for DeltaPay processing |


The `transaction_type` field is optional but **strongly recommended** for DELTA payments.
The following values are allowed for bulk upload:

* `income`
* `groceries`
* `transportation`
* `rent`
* `utilities`
* `healthcare`
* `education`
* `airtime`
* `clothing`
* `household`
* `entertainment`
* `business`
* `taxes`
* `savings`
* `eating_out`
* `deceased`
* `other`

If not provided, it will deafult to `income`.


### 4.3 EPS recipient columns

These columns are used only when `payment_method = EPS`.

Exactly **one** of the following must be provided:

  * `eps_recipient_account_number`
  * `eps_recipient_phone_number`

| Column                         | Required for EPS | Type   | Description                                     |
| ------------------------------ | ---------------: | ------ | ----------------------------------------------- |
| `eps_recipient_agent_id`       |              Yes | string | EPS agent / institution identifier              |
| `eps_recipient_account_number` |    Conditionally | string | Recipient account identifier for the ACCT scheme |
| `eps_recipient_phone_number`   |    Conditionally | string | Recipient wallet number for EWLT (e.g. `26876123456`) |

The `eps_recipient_agent_id` is the institution’s National Payment Switch participant identifier. These are the production destinations for each type of CSV row:

| Recipient column | Scheme | Institutions and agent codes |
| --- | --- | --- |
| `eps_recipient_account_number` | ACCT | Eswatini Bank (`103001`), First National Bank (`103002`), Nedbank (`103003`), Swaziland Building Society (`203005`) |
| `eps_recipient_phone_number` | EWLT | Nedbank (`103003`), Eswatini Mobile (`203001`), InstaCash (`203002`), MTN Fintech (`203003`), Swaziland Building Society (`203005`) |

Use the [EPS participant table](eps.md#current-eps-participants) to check the account format and see example numbers. Use `DELTA` for DeltaPay recipients.

The upload checks the agent, scheme and recipient format. A file contributes at most one local recipient failure across all its EPS rows. Before signing each eligible EPS row, the worker obtains a [fresh EPS preview and receipt](eps.md#check-preview-eps-withdrawal). A failed preview skips that row. EPS declines and worker rechecks do not add to the caller's failure count.

For example, these two instructions use different schemes. Replace the illustrative recipient details before uploading.

```csv
payment_method,amount,eps_recipient_agent_id,eps_recipient_account_number,eps_recipient_phone_number
EPS,125.50,103002,51234567890,
EPS,25.00,203003,,26876123456
```

### 4.4 BANK recipient columns

These columns are used only when `payment_method = BANK`.

| Column                          | Required for BANK | Type   | Description                                                     |
| ------------------------------- | ----------------: | ------ | --------------------------------------------------------------- |
| `bank_recipient_account_holder` |               Yes | string | Name of the bank account holder                                 |
| `bank_recipient_account_number` |               Yes | string | Bank account number                                             |
| `bank_recipient_bank_code`      |               Yes | string | Bank identifier from a DeltaPay-supported enum / reference list |
| `bank_recipient_branch_code`    |               Yes | string | Branch code                                                     |

The `bank_recipient_bank_code` field must use one of the following exact values:

* `FNB_SZ` — First National Bank
* `STB_SZ` — Standard Bank
* `NED_SZ` — Nedbank
* `ESW_SZ` — Eswatini Bank

## 5. Header definition

The recommended full CSV header is:

```csv
payment_method,amount,note,client_reference,transaction_type,delta_recipient_account_id,delta_recipient_username,delta_recipient_phone_number,eps_recipient_agent_id,eps_recipient_account_number,eps_recipient_phone_number,bank_recipient_account_holder,bank_recipient_account_number,bank_recipient_bank_code,bank_recipient_branch_code
```

### 5.1 DELTA row

Must populate:

* `payment_method = DELTA`
* `amount`
* exactly one DELTA recipient field

Must leave blank:

* all EPS fields
* all BANK fields

### 5.2 EPS row

Must populate:

* `payment_method = EPS`
* `amount`
* `eps_recipient_agent_id`
* exactly one of `eps_recipient_account_number` or `eps_recipient_phone_number`

Must leave blank:

* all DELTA fields
* all BANK fields

### 5.3 BANK row

Must populate:

* `payment_method = BANK`
* `amount`
* all BANK recipient fields

Must leave blank:

* all DELTA fields
* all EPS fields
