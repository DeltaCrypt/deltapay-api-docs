# Payment Request API

The Payment Request API allows for the creation and management of requests for payments.

The recipient of the payment request (PR) receives a push notification and the PR is displayed on their home screen until either accepted or rejected. 

PRs can only be sent to individual users. When accepting the PR, the user can chose the account from which to pay.


## Creating a payment request

[`POST /payment-request/create`](https://api.dev.deltacrypt.net/docs#/payment_request/create_payment_request_payment_request_create_post)

**Description:**
Requesting a payment from a user. The user is specified either by their username or the phone number they used to sign up with DeltaPay.

#### Request Parameters

- `account_id`: *int*
- `amount`: *number*
- `transaction_type`: *string*  (A list of valid transaction types can be retrieved [here](https://api.dev.deltacrypt.net/transaction-types))
- `till_id`: *Optional[int]*
- `note`: *Optional[string]*
- `metadata`: *Optional[string]*
- `phone_country_dialcode`: *Optional[string]* (do not inlcude a '+')
- `phone_number`: *Optional[string]*
- `username`: *Optional[string]*

The `account_id` specifies the the recipient account that the payment is being requested into.

Either `username` **or** both `phone_country_dialcode` and `phone_number` must be provided.

The `metadata` is an optional free-form string (e.g., JSON-encoded string with order info).

**Required Permissions**

The caller must have the `create_payment_request` permission, either generally or specifically for the account.

<!-- TODO: Add docs on the till id  -->

## Viewing Payment Requests

There are two ways to view a payment request:
either by using the `payment_request_id` returned from the [`POST /payment-request/create`](https://api.dev.deltacrypt.net/docs#/payment_request/create_payment_request_payment_request_create_post) endpoint, or by using the `metadata` specified when the request was created.

When using `metadata`, please ensure that it can reasonably be assumed to be **unique**.
If multiple payment requests share the same metadata, the **most recent** one will be returned.

- [`GET /payment-request/from-id`](https://api.dev.deltacrypt.net/docs#/payment_request/get_payment_request_from_id_payment_request_from_id_get)

- [`GET /payment-request/from-metadata`](https://api.dev.deltacrypt.net/docs#/payment_request/get_payment_request_from_metadata_payment_request_from_metadata_get)

Both endpoints return the matching payment request or HTTP 404.
The sender of the PR is returned as a

 - user, if the account is a personal account
 - legal entity, if the account is a business account

#### Request Parameters

either

- `payment_request_id`: *int*

or

- `metadata`: *string*

respectively

**Required Permissions**

The caller must have the `view_payment_requests` permission, either generally or specifically for the user or legal entity of either the sender or recipient of the payment request.



## Viewing Incoming Payment Requests

[`GET /user/payment-requests/incoming`](https://api.dev.deltacrypt.net/docs#/payment_request/get_incoming_payment_requests_from_user_id_user_payment_requests_incoming_get)

This endpoint returns a list of PRs that have been sent to the specified user.
The sender of the PR is returned as a

 - user, if the account is a personal account
 - legal entity, if the account is a business account

#### Request Parameters

- `user_id`: *int*
- `status`: *string*

**Required Permissions**

The caller must have the `view_payment_requests` permission, either generally or specifically for the user.


## Viewing Outgoing Payment Requests

There are two endpoints for getting RPs outgoing from a user and a legal entity, respectively.


[`GET /user/payment-requests/outgoing`](https://api.dev.deltacrypt.net/docs#/payment_request/get_outgoing_payment_requests_from_user_id_user_payment_requests_outgoing_get)

This endpoint returns all PRs that request funds to be sent to an account the user is linked to.

#### Request Parameters

- `user_id`: *int*
- `status`: *string*

**Required Permissions**

The caller must have the `view_payment_requests` permission, either generally or specifically for the user.


[`GET /legal-entity/payment-requests/outgoing`](https://api.dev.deltacrypt.net/docs#/payment_request/get_outgoing_payment_requests_from_legal_entity_id_legal_entity_payment_requests_outgoing_get)

This endpoint returns all PRs that request funds to be sent to an account the legal entity is linked to.

#### Request Parameters

- `legal_entity_id`: *int*
- `status`: *string*

**Required Permissions**

The caller must have the `view_payment_requests` permission, either generally or specifically for the legal entity. 



## Payment Request state

A PR can be in one of the following states:

- pending
- cancelled
- rejected
- accepted
- succeeded
- failed
- reversed

A new payment request starts in the `pending` state. Creating the request asks the recipient to pay. DeltaPay initiates the linked transaction when the recipient accepts.

| Action | State change |
| --- | --- |
| Requester cancels | `pending` → `cancelled` |
| Recipient rejects | `pending` → `rejected` |
| Recipient accepts | `pending` → `accepted` |
| Linked transaction succeeds | `accepted` → `succeeded` |
| Linked transaction fails | `accepted` → `failed` |
| Linked transaction is reversed | The request changes to `reversed`. |

Use `payment_request_status` to follow the request. Once the payment has been initiated, its `transaction_id` and `transaction_status` let you follow the payment itself.
