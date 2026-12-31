# Focus Finance agent banking API: app guide

Prepared by Ssentezo · Updated 31 December 2026

**Changed on 31 December 2026**

- `/v1/loan-photos` now requires `id_number`, the number on the customer’s identity document. See [Loan photo](#loan-photo).
- Agent codes no longer have a dash: `SA0001`, not `SA-0001`. Codes given out earlier changed too. If your side checks or stores codes, accept the new form. Codes typed with the dash still work.

**Contents**

- [Part 1: Shared rules](#part-1-shared-rules)
  - [What Ssentezo sends you separately](#what-ssentezo-sends-you-separately)
  - [Requests](#requests)
  - [Replies](#replies)
  - [Signing a request](#signing-a-request)
  - [Encrypting passwords and PINs](#encrypting-passwords-and-pins)
  - [Password, PIN and code rules](#password-pin-and-code-rules)
  - [Timeouts and repeats](#timeouts-and-repeats)
  - [Withdrawals need the customer](#withdrawals-need-the-customer)
  - [Error codes](#error-codes)
- [Part 2: Agent app and client app](#part-2-agent-app-and-client-app)
  - [Agent app: headers](#agent-app-headers)
  - [Agent app: sign-in](#agent-app-sign-in)
  - [Agent app: everyday calls](#agent-app-everyday-calls)
  - [Agent app: float and earnings](#agent-app-float-and-earnings)
  - [Moving float from a super agent to an agent](#moving-float-from-a-super-agent-to-an-agent)
  - [Agent app: day close](#agent-app-day-close)
  - [Super agents only](#super-agents-only)
  - [Client app: approving a withdrawal](#client-app-approving-a-withdrawal)
  - [Example: a deposit](#example-a-deposit)
  - [Working code](#working-code)
  - [Tests to pass before going live](#tests-to-pass-before-going-live)

## Part 1: Shared rules

One API serves agents, super agents and customers, by USSD and in the apps. **It is running for a test company only**, not for real customers yet.

This guide is for the **app developer**. Part 1 has the shared rules. Part 2 has the agent app and the withdrawal approval screen in the client app.

### What Ssentezo sends you separately

| Item | For |
| --- | --- |
| Word that the service is live | Real customers |
| Institution code | The `X-Institution` header |
| Test super agent, agent and customer | Trying every screen |

The address is `https://agents.focusfinance.bi`. It uses the test company until Ssentezo tells you it is live. Keys, secrets and test logins are never in this guide. Never put them in an app, in source code or in a chat.

### Requests

- Every call is a `POST` over HTTPS, with a JSON body in UTF-8 of up to 64 KB. Two app calls send a file instead.
- Send amounts as whole numbers, such as `50000`. A JSON number with decimals is refused.
- Send phone numbers with the country code, such as `+25779000001`.
- Send dates as `2027-01-15`. Times come back as ISO 8601 with Burundi’s offset, such as `2027-01-15T10:30:00+02:00`.
- Treat every ID and reference as text. Only `account_id`, `bank_account_id` and `loan_application_id` are numbers.
- `Accept-Language` is `fr` or `en`. Without it, messages are in French.
- Ignore fields you do not know. New ones may be added.

### Replies

Every reply has the same outer shape. HTTP 200 always means success, and a refusal never returns 200.

```json
{
  "success": true,
  "code": "OK",
  "message": "Dépôt de 3 000 BIF effectué. Réf. TX-00000001.",
  "data": {},
  "request_id": "req_48642efc99a75268"
}
```

- Show `message` to the user. It is at most 160 characters.
- Make decisions on `code`, never on the text of `message`.
- Log `request_id` and quote it when you report a problem.

### Signing a request

The text to sign is five lines joined by a line feed (`\n`), with none at the end:

1. `POST`
2. The path, such as `/v1/deposits`
3. The value of `X-Timestamp`
4. The value of `X-Nonce`
5. The SHA-256 of the exact body bytes, in lowercase hex

| Header | Content |
| --- | --- |
| `X-Timestamp` | Current time in Unix seconds. Refused when more than 5 minutes off. Phone clocks are often wrong: at each start, compare the phone with `server_time` from `/v1/setup` and add the difference |
| `X-Nonce` | 8 to 100 visible characters without spaces, new for every attempt. A UUID works |
| `X-Signature` | Agent app: ECDSA P-256 with SHA-256, in base64. The client app does not sign |

Sign the same bytes you send. Turning the fields into JSON a second time can change them and break the signature.

**Check your code with this example.** An ECDSA signature is different every time, so compare the text and its hash instead:

```text
Body:
{"phone":"+25779000001"}

Text to sign:
POST
/v1/customers/find
1798012800
6f1c2a9e4b7d4c0f
9e36a7bd6fc298850a11ee89478f5776c9ab9187a9522786e91c78332c787072

SHA-256 of the text to sign:
c718e604db757481dbf37ceadf93bb4273e3a248ebc6ab12ec1bf8ca65f48bc4
```

### Encrypting passwords and PINs

A password or PIN is never sent as plain text. Both are encrypted the same way. Get the public key once from `/v1/setup`, which needs only the `X-Institution` header:

```bash
curl -X POST https://agents.focusfinance.bi/v1/setup -H "X-Institution: CODE"
```

It returns `institution`, `name`, `currency`, `language`, `dial_code`, `server_time` and `pin_public_key`. `server_time` is a number: whole Unix seconds in UTC, such as `1798012800`, the same format as `X-Timestamp`. The key is base64 of the SPKI (DER) form.

Encrypt the UTF-8 bytes of the password or PIN with RSA-OAEP, using SHA-256 for **both** the hash and MGF1, and send the result as base64.

- **Java and Android:** `OAEPWithSHA-256AndMGF1Padding` uses SHA-1 for MGF1 unless you pass an `OAEPParameterSpec` with `MGF1ParameterSpec.SHA256`. Without it, every password and PIN is refused with `INVALID_REQUEST`.
- **iOS:** use `rsaEncryptionOAEPSHA256`.
- Encrypt again for every request. Never store or log a password or PIN, encrypted or not.

### Password, PIN and code rules

- In the agent app, the **agent code is the username**, with a password the agent creates. The agent’s PIN is for USSD only and does not work in the app.
- A password has 8 to 72 bytes in UTF-8, with at least one letter and one number.
- Five wrong passwords in a row lock the password. Only Focus Finance can unlock it.
- A customer approves with the USSD PIN they already have. Three wrong PINs lock it for approvals.
- After a wrong password or PIN, `data.attempts_left` gives the tries left.
- Focus Finance staff send an agent’s one-time code (OTP) by SMS when the agent asks for it. It is not sent automatically. It works once, for 24 hours. After 5 wrong tries it stops working.

### Timeouts and repeats

After a timeout or `SERVER_ERROR`, the result is unknown. Send the request again with the **same** `Idempotency-Key` and the same fields, but a new timestamp, nonce and signature. The first result comes back and nothing is posted twice.

These calls need an `Idempotency-Key` of 8 to 200 visible characters without spaces:

- `/v1/deposits`
- `/v1/withdrawals`
- `/v1/float/requests`
- `/v1/float/send`
- `/v1/float/bank-deposits`
- `/v1/day-close/submit`
- `/v1/loan-photos`

Make one key for each action the user starts, and keep it until you have an answer. The same key with different details returns `IDEMPOTENCY_CONFLICT`. Confirming, approving, rejecting and cancelling are safe to repeat without a key.

### Withdrawals need the customer

An agent can only start a withdrawal. The customer approves it with their own PIN, by USSD or in the client app, on whichever channel the agent used.

1. The agent calls `/v1/withdrawals`. No money moves, and the status is `pending`.
2. The customer sees the request in `/v1/approvals/list`.
3. The customer calls `/v1/approvals/approve` with their PIN. The money moves now.
4. The agent calls `/v1/operations/status`. **The agent pays the cash only when it returns `approved`.**

A request expires after 15 minutes, unless Focus Finance changes that time. Always use `expires_at` rather than your own timer.

| Status | Meaning |
| --- | --- |
| `pending` | A withdrawal waiting for the customer. No money has moved |
| `approved` | A withdrawal that is approved and posted. The agent can pay the cash |
| `completed` | A deposit that is posted |
| `rejected` | The customer refused |
| `cancelled` | The agent cancelled before approval |
| `expired` | The customer did not approve in time |
| `reversed` | Focus Finance reversed it later |

### Error codes

A refusal never moves money. Only `SERVER_ERROR` and a missing answer are uncertain.

| HTTP | Code | What to do |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | Fix the request. `data.field` often names the field |
| 400 | `PASSWORD_WEAK` | Ask for another new password |
| 401 | `INVALID_SIGNATURE` | Check the device key, clock, nonce and body bytes |
| 401 | `SESSION_EXPIRED` | Ask for the password and open a new session |
| 401 | `DEVICE_NOT_APPROVED` | Forget the `device_id` and go back to sign-in |
| 403 | `PASSWORD_INCORRECT` | Ask again and show `data.attempts_left` |
| 403 | `PASSWORD_LOCKED` | Stop. The agent contacts Focus Finance, who unlock it or email a new link |
| 403 | `PASSWORD_NOT_SET` | Tell the agent to use the link in their email first |
| 403 | `LINK_INVALID` | The emailed link is wrong, expired or already used. The agent asks Focus Finance for a new one |
| 403 | `PIN_INCORRECT` | Ask again and show `data.attempts_left` |
| 403 | `PIN_LOCKED` | Stop. The person contacts Focus Finance |
| 403 | `PIN_NOT_SET` | Client app: the customer has no USSD PIN yet |
| 403 | `OTP_INVALID` | Ask for the code again |
| 403 | `NOT_ALLOWED` | Show the message and return to the menu |
| 403 | `ACCOUNT_SUSPENDED` | Stop and show the message. Keep the `device_id`. Focus Finance has suspended or closed the account. After a suspension the first call returns `SESSION_EXPIRED`, and signing in again returns this code |
| 404 | `NOT_FOUND` | Ask for the number or reference again |
| 409 | `OPERATION_NOT_PENDING` | Show the current status |
| 409 | `ALREADY_WAITING` | Show the request that is already waiting. For `/v1/float/send`, open the float requests: that agent has asked to buy float |
| 409 | `IDEMPOTENCY_CONFLICT` | A bug: one key was used for two different actions |
| 409 | `BANK_REFERENCE_USED` | Ask for the bank reference again |
| 409 | `PHOTO_NOT_NEEDED` | Show the message |
| 422 | `INSUFFICIENT_FLOAT` | Suggest topping up float |
| 422 | `INSUFFICIENT_BALANCE` | Return to the menu |
| 422 | `LIMIT_EXCEEDED` | Show the message, which says which limit, and ask for another amount |
| 422 | `PROOF_FILE_INVALID` | Ask for another file or photo |
| 422 | `EXPLANATION_REQUIRED` | Day close: show `data.difference`, then ask for a recount or a note |
| 426 | `APP_UPDATE_REQUIRED` | App: ask the user to update |
| 429 | `TOO_MANY_REQUESTS` | Stop and try again later. An agent can ask for 6 withdrawals per hour on the same account |
| 500 | `SERVER_ERROR` | Repeat with the same `Idempotency-Key` |

## Part 2: Agent app and client app

The **agent app** is for agents and super agents. The **client app** gets one new screen, where customers approve withdrawals. Read Part 1 for signing, encryption, repeats and error codes.

The apps use the same service as USSD, so balances and limits always match. The API sends no push notifications: the app asks for changes.

### Agent app: headers

| Header | When |
| --- | --- |
| `X-Institution` | Every call |
| `X-App-Version` | Every call, such as `1.0.0`. A version that is too old gets `APP_UPDATE_REQUIRED` |
| `X-Timestamp`, `X-Nonce`, `X-Signature` | Every call except `/v1/setup` |
| `X-Device-Id` | Every call after the phone is approved |
| `X-Session-Token` | Every call after sign-in |
| `Idempotency-Key` | The calls listed in Part 1 |

The agent app has no API key or shared secret. Each phone signs with its own private key.

### Agent app: sign-in

Focus Finance staff approve each agent. The agent then gets an **email** with their agent code and a link to create a password. The link works once, for 24 hours. There is no self-registration in the app.

#### The sign-in screen

Ask for the **agent code** and **password**. A code looks like `SA0001` (super agent) or `AG0002` (agent). Do not add a “Create your password” button. Show this text instead: “First time, or forgot your password? Your branch sends you a link by email to create it.”

1. At start, call `/v1/setup` and keep `pin_public_key`.
2. **This phone is already approved for that agent code:** call `/v1/app/sessions` with the password. The agent is signed in.
3. **This phone is not approved yet:** ask for the OTP that Focus Finance staff send by SMS. Make an ECDSA P-256 key pair in the Android Keystore or iOS Secure Enclave, and call `/v1/app/activate` with `agent_code`, `otp` and `password_encrypted`. Keep the `device_id` and `agent_code`, then call `/v1/app/sessions`.

#### Creating the password from the emailed link

The link looks like this, with 64 lowercase hex characters at the end:

```text
https://agents.focusfinance.bi/#/create-password/TOKEN
```

By default it opens the agent web app in the phone’s browser. The agent creates the password there. That approves the **browser**, not your app, so the first sign-in in the app still needs an OTP.

Your app can also take the link itself, which needs no OTP. For example, let the agent paste the link into the app before opening it in a browser:

1. Take the 64 characters after `#/create-password/`.
2. Ask for the new password twice.
3. Make the key pair, then call `/v1/app/activate` with `password_link` (the 64 characters) and `new_password_encrypted`. Leave out `agent_code` and `otp`.
4. Keep the `device_id` and the `agent_code` from the reply, then call `/v1/app/sessions`.

The link works once, so it cannot be used in both the browser and the app. Opening your app directly from the email (Android App Links or iOS Universal Links) is not set up on our server. Ask Ssentezo if you want it.

Sign `/v1/app/activate` with the new key and leave out `X-Device-Id`. The private key never leaves the phone. Never log or store the link.

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/app/activate` | `device_public_key`, `channel`: `app`; optional `device_name`. With an OTP: `agent_code`, `otp`, `password_encrypted`. With the emailed link: `password_link`, `new_password_encrypted` | `device_id`, `agent_code` |
| `/v1/app/sessions` | `password_encrypted` | `session_token`, `expires_at`, `role`, `name`, `agent_code`, `pending_approvals` |
| `/v1/app/sessions/end` | None | Nothing. Signs out |
| `/v1/password/change` | `password_encrypted`, `new_password_encrypted` | Nothing. Signs the agent out on their other devices |

- `device_public_key` is base64 of the SPKI (DER) form.
- `X-Signature` is base64 of the signature, as DER or as the raw 64 bytes.
- **Forgotten password:** Focus Finance staff email a new link. The old password works until the link is used. Creating the new password signs the agent out everywhere. A phone that was already approved stays approved, so it only needs the new password.
- A session ends after 5 minutes without use, and after 12 hours in any case. Every call extends it.
- Approving a new phone stops the old one. It needs a new OTP, or a new emailed link used in the app.
- A fingerprint can open the app, but it never replaces the password where a call needs `password_encrypted`.

**React Native:** it has no built-in way to make these keys or encrypt with RSA-OAEP. Use a native module that keeps the key in the Keystore or Secure Enclave. Do not keep the private key in JavaScript, MMKV or AsyncStorage.

### Agent app: everyday calls

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/app/home` | None | `role`, `name`, `agent_code`, `float_balance`, `earnings_today`, `pending_approvals`, `operations` (latest 5) |
| `/v1/customers/find` | `phone` or `account_no` | `accounts`: `account_id`, masked `account_no`, short `name` |
| `/v1/deposits` | `account_id`, `amount`, `password_encrypted` | The operation, and `float_balance` |
| `/v1/operations/quote` | `type`: `deposit` or `withdrawal`, `amount` | `fee`, and `account_change`: what is added to or taken from the customer’s account. Show both before the agent confirms. No money moves |
| `/v1/withdrawals` | `account_id`, `amount` | The operation, `pending` |
| `/v1/operations/status` | `operation_id` | The operation |
| `/v1/operations/cancel` | `operation_id` | The operation, `cancelled` |
| `/v1/operations/search` | Optional `from_date`, `to_date`, `type`, `status`, `page` | `operations`. The last 30 days unless you send dates |
| `/v1/operations/receipt` | `operation_id` | The operation, `institution`, `agent_code`, `agent_name`, `currency` |
| `/v1/operations/reversal-request` | `operation_id`, `reason`, `password_encrypted` | `status`: `pending`. Focus Finance decides |

An **operation** has `operation_id`, `type`, `status`, `customer`, `account_no`, `amount`, `fee`, `created_at` and `expires_at`.

While the agent waits for the customer, call `/v1/operations/status` every 5 seconds. **Show “Pay the cash” only when `status` is `approved`.**

Without a connection, the app can show saved history but must not start or approve anything.

`/v1/customers/find` returns the customer’s short name as `name`. Operations, earnings shares and loan photos return it as `customer`.

```json
{ "accounts": [ { "account_id": 50, "account_no": "***0900", "name": "Aline N***" } ] }
```

`role` is exactly `agent` or `super_agent`. Compare the whole value.

### Agent app: float and earnings

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/float/balance` | None | `float_balance` |
| `/v1/float/statement` | Optional `from_date`, `to_date`, `page` | `movements`: `reference`, `type`, `amount`, `balance`, `other_agent`, `created_at` |
| `/v1/float/requests` | `type`: `buy` or `sell_back`; `amount`; `password_encrypted` | The float request, `pending`. Agents only |
| `/v1/float/requests/list` | `page` | `requests`, waiting ones first |
| `/v1/float/requests/confirm` | `float_request_id`, `password_encrypted` | The float request, `confirmed`, and `float_balance` |
| `/v1/float/requests/reject` | `float_request_id` | The float request, `rejected` or `cancelled` |
| `/v1/earnings` | Optional `period` (`today`, `week`, `month`) or `from_date` and `to_date`; `page` | `total`, `by_type`, `not_paid_yet`, `shares` |
| `/v1/payouts/list` | `page` | `payouts`: `reference`, `method` (`float` or `bank`), `earned_up_to`, `commission`, `tax`, `amount`, `float_reference`, `paid_at` |

- A **float request** has `float_request_id`, `type`, `status`, `amount`, `agent_code`, `agent_name`, `super_agent_code`, `super_agent_name`, `can_confirm`, `can_reject` and `created_at`.
- **Whoever receives the cash confirms:** the super agent for `buy`, the agent for `sell_back`. Use `can_confirm` and `can_reject` to show the buttons.
- In a float statement, a negative `amount` means float went out.
- Movement types are `branch_cash`, `bank_deposit`, `agent_sale`, `agent_sellback`, `branch_sellback`, `customer_deposit`, `customer_withdrawal`, `reversal` and `commission`.
- In `/v1/earnings`, `by_type` is an object that always has `maintenance`, `withdrawal` and `deposit`, even when the amount is 0: `{ "maintenance": 0, "withdrawal": 30, "deposit": 0 }`.
- In an earnings share, `type` is one of those three, and `reason` is `recruiting`, `serving`, `responsible` or `executing`.
- Each earnings share has `reference`, `type`, `reason`, `customer`, `fee_date`, `amount`, `reversed` and `created_at`.

Lists have 25 items a page and return `page` and `pages`. Most also return `total`, the number of items. In `/v1/earnings`, `total` is the money earned.

### Moving float from a super agent to an agent

There are two ways. The super agent gives float and receives cash in both.

| Way | Who starts | Calls |
| --- | --- | --- |
| The super agent sends it | Super agent | `/v1/float/send` |
| The agent asks for it | Agent | `/v1/float/requests`, then `/v1/float/requests/confirm` |

#### The super agent sends it

A super agent can pass float to one of their own agents without waiting for a request. Send `agent_code`, `amount` and `password_encrypted`, with an `Idempotency-Key`.

1. Let them choose the agent from `/v1/agents/list`. Show suspended agents, but do not let them be chosen.
2. Ask for the amount.
3. Show the agent’s name, code, phone and the amount. Remind the super agent to confirm only with the cash in hand.
4. Ask for the password and call `/v1/float/send`. **The float moves at once and the super agent cannot undo it.**

```json
{
  "success": true,
  "code": "OK",
  "message": "Float de 5 000 BIF envoyé à Aline Niyonzima. Réf. FL-00000050.",
  "data": {
    "reference": "FL-00000050",
    "agent_code": "AG0042",
    "agent_name": "Aline Niyonzima",
    "amount": 5000,
    "created_at": "2026-12-26T00:47:52+02:00",
    "float_balance": 305000
  },
  "request_id": "req_ff672f30c3dc1c4c"
}
```

| Code | Why |
| --- | --- |
| `ALREADY_WAITING` | This agent has a `buy` request waiting. Answer it first, so the same float is not sent twice |
| `NOT_ALLOWED` | Not one of their own active agents, or the agent is suspended |
| `INSUFFICIENT_FLOAT` | The super agent does not have enough float |

#### The agent asks for it

1. The agent calls `/v1/float/requests` with `type` `buy`, the `amount` and their password. No float moves, and the status is `pending`.
2. The super agent sees it in `/v1/float/requests/list`. `pending_approvals` in `/v1/app/home` counts the requests waiting.
3. The super agent takes the cash, then calls `/v1/float/requests/confirm` with their password. The float moves now.
4. To refuse, the super agent calls `/v1/float/requests/reject`. No float moves.

The agent can also make the request by USSD, and the super agent can confirm it in the app, or the other way round.

To return float, the agent sends a request with `type` `sell_back`. The super agent pays the cash, and the **agent** confirms.

### Agent app: day close

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/day-close` | None | `last_closed_at`, `last_cash_counted`, `float_balance` |
| `/v1/day-close/submit` | `cash_counted`, `password_encrypted`; optional `cash_added`, `cash_taken`, `note` | `day_close_id`, `date`, `cash_counted`, `difference`, `status`, `note`, `answer`, `created_at` |
| `/v1/day-close/list` | `page` | `day_closes`, newest first |

- `cash_added` is the agent’s own money put in since the last count. `cash_taken` is cash taken out.
- Do not show the expected cash before the agent has counted.
- When the cash does not match and there is no `note`, the reply is `EXPLANATION_REQUIRED` with the `difference`. Let the agent recount or explain, then send it with a new `Idempotency-Key`.
- `status` is `agreed`, `to_check` or `checked`. `answer` is what Focus Finance wrote back.
- The first count is a starting point and never has a difference.

### Super agents only

Normal agents get `NOT_ALLOWED` on these calls.

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/agents/list` | Optional `search` (name, phone or code); `status`: `active` (default), `suspended` or `closed`; `page` | `agents`: `agent_code`, `name`, `status`, `shop`, `phone` |
| `/v1/float/send` | `agent_code`, `amount`, `password_encrypted` | `reference`, `agent_code`, `agent_name`, `amount`, `created_at`, and the super agent’s new `float_balance` |
| `/v1/float/bank-accounts` | None | `bank_accounts`: `bank_account_id`, `bank_name`, `account_name`, `account_number` |
| `/v1/float/proofs` | The file | `proof_id` |
| `/v1/float/bank-deposits` | `bank_account_id`, `amount`, `deposit_date`, `bank_reference`, `proof_id`, `password_encrypted` | The bank deposit, `pending` |
| `/v1/loan-photos/find` | `loan_application_id` | `loan_application_id`, `customer`, `photo_status` |
| `/v1/loan-photos/files` | The photo | `file_id` |
| `/v1/loan-photos` | `loan_application_id`, `id_number`, `file_id` | The loan photo, `pending` |
| `/v1/loan-photos/list` | Optional `status`, `page` | `loan_photos` |

For `/v1/float/send`, see [Moving float from a super agent to an agent](#moving-float-from-a-super-agent-to-an-agent).

In `/v1/agents/list`, the active list also includes suspended agents, with `status` `suspended`.

#### Sending a file

Send the file’s bytes as the whole body, not as a form. Sign it like any other call, with the SHA-256 of those bytes. A file can be up to 5 MB.

- **Proof of payment:** JPG, PNG or PDF.
- **Loan photo:** JPG or PNG.

The server checks the real content, not the file name. Use the `proof_id` or `file_id` within 24 hours, in the second call.

#### Bank deposit

1. Show the accounts from `/v1/float/bank-accounts`. The super agent pays into one of them.
2. Send the proof to `/v1/float/proofs`.
3. Send the details to `/v1/float/bank-deposits`.
4. Focus Finance checks the money and approves it. The float is added then, not before.

Follow it in `/v1/float/requests/list`, which gives super agents `bank_deposits` and `sell_backs` on the first page only. A bank deposit looks the same there and in the reply from `/v1/float/bank-deposits`:

```json
{
  "float_request_id": "BD-00000001",
  "status": "pending",
  "amount": 40000,
  "bank_name": "Banque Exemple",
  "bank_reference": "BRD-558201",
  "deposit_date": "2026-12-25",
  "reason": null,
  "created_at": "2026-12-25T11:59:51+02:00"
}
```

A sell-back has no ID:

```json
{ "amount": 10000, "status": "pending", "reason": null, "created_at": "2026-12-25T11:59:51+02:00" }
```

- For both, `status` is `pending`, `confirmed`, `rejected` or `reversed`. `reason` explains a rejection, and is `null` otherwise.
- `sell_backs` are the super agent’s own sales of float back to a branch. When an agent returns float to their super agent, it is in `requests` with `type` `sell_back`.

#### Loan photo

1. Enter the application number and call `/v1/loan-photos/find`. Continue only when `photo_status` is `needed` or `rejected`.
2. Ask for the number on the customer’s identity document, as it is written there.
3. Take a photo of the customer holding their identity document and the application number, with both readable. Use the camera, not the gallery.
4. Send the photo to `/v1/loan-photos/files`, then call `/v1/loan-photos` with the `file_id` and the `id_number`.
5. Focus Finance staff verify it. A super agent never approves a photo or a loan.

`photo_status` is `not_needed`, `needed`, `pending`, `approved` or `rejected`. A super agent cannot send the photo for their own application.

`id_number` is text of 4 to 50 characters. It starts with a letter or digit and can contain letters, digits, spaces, `.`, `/` and `-`. If it is missing or not valid, the photo is refused with `INVALID_REQUEST`.

`/v1/loan-photos` returns the loan photo, and `/v1/loan-photos/list` returns the same fields for each one in `loan_photos`:

```json
{
  "loan_photo_id": "LP-00000001",
  "loan_application_id": 70,
  "customer": "Aline N***",
  "id_number": "0801/12.345",
  "status": "pending",
  "reason": null,
  "created_at": "2026-12-25T11:59:51+02:00"
}
```

`status` is `pending`, `approved` or `rejected`. `reason` explains a rejection, and is `null` otherwise. `id_number` is `null` for photos sent before 31 December 2026.

### Client app: approving a withdrawal

The customer signs in as they do today. Send that existing token, without a signature or device ID:

```text
Authorization: Bearer CUSTOMER-TOKEN
X-Institution: CODE
```

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/approvals/list` | None | `approvals`: `operation_id`, `type`, `agent_name`, `agent_code`, `account_no`, `amount`, `fee`, `expires_at`. Also `pin_public_key` |
| `/v1/approvals/approve` | `operation_id`, `pin_encrypted` | `operation_id`, `approved`, the new `balance` |
| `/v1/approvals/reject` | `operation_id` | `operation_id`, `rejected` |

- Show the agent’s name and code, the amount and the fee before asking for the PIN.
- The PIN is the customer’s USSD PIN. A customer without one gets `PIN_NOT_SET`.
- Encrypt the PIN with the `pin_public_key` from the list, so the client app does not need `/v1/setup`.
- If the answer is lost, send the approval again. The money moves only once.

### Example: a deposit

This is a real reply from the test system. Names and numbers are invented.

```json
{
  "account_id": 50,
  "amount": 3000,
  "password_encrypted": "BASE64"
}
```

```json
{
  "success": true,
  "code": "OK",
  "message": "Dépôt de 3 000 BIF effectué. Réf. TX-00000001.",
  "data": {
    "operation_id": "TX-00000001",
    "type": "deposit",
    "status": "completed",
    "customer": "Aline N***",
    "account_no": "***0900",
    "amount": 3000,
    "fee": 0,
    "created_at": "2026-12-25T10:35:45+02:00",
    "expires_at": null,
    "float_balance": 17000
  },
  "request_id": "req_48642efc99a75268"
}
```

### Working code

This Node.js code has been run against the API, including approving a phone and file uploads. It shows the exact bytes and headers. On a phone, replace the key and signing lines with your native module.

```javascript
import { createHash, generateKeyPairSync, randomUUID, sign } from 'node:crypto';

const { BASE_URL, INSTITUTION } = process.env;

// On a phone, make this key in the Android Keystore or the iOS Secure Enclave.
export function newDeviceKey() {
  const { privateKey, publicKey } = generateKeyPairSync('ec', { namedCurve: 'P-256' });
  return { privateKey, publicKey: publicKey.export({ type: 'spki', format: 'der' }).toString('base64') };
}

// body: an object for JSON calls, or a Buffer for file uploads
export async function call(path, body, { privateKey, deviceId = '', token = '', idempotencyKey = '' }) {
  const bytes = Buffer.isBuffer(body) ? body : Buffer.from(JSON.stringify(body));
  const timestamp = String(Math.floor(Date.now() / 1000));
  const nonce = randomUUID();
  const hash = createHash('sha256').update(bytes).digest('hex');
  const text = ['POST', path, timestamp, nonce, hash].join('\n');
  const headers = {
    'Content-Type': Buffer.isBuffer(body) ? 'application/octet-stream' : 'application/json',
    'Accept-Language': 'fr',
    'X-Institution': INSTITUTION,
    'X-App-Version': '1.0.0',
    'X-Timestamp': timestamp,
    'X-Nonce': nonce,
    'X-Signature': sign('sha256', Buffer.from(text), privateKey).toString('base64'),
  };
  if (deviceId) headers['X-Device-Id'] = deviceId;           // every call after the phone is approved
  if (token) headers['X-Session-Token'] = token;             // every call after sign-in
  if (idempotencyKey) headers['Idempotency-Key'] = idempotencyKey;
  const res = await fetch(BASE_URL + path, { method: 'POST', headers, body: bytes });
  return res.json();
}
```

This is the matching encryption. `encryptPin` works for passwords too. On a phone, use your native module with the same settings:

```text
import { publicEncrypt, constants } from 'node:crypto';

const { BASE_URL, INSTITUTION } = process.env;

// Fetch once and keep it. This call needs no signature or session.
export async function pinPublicKey() {
  const res = await fetch(BASE_URL + '/v1/setup', { method: 'POST', headers: { 'X-Institution': INSTITUTION } });
  return (await res.json()).data.pin_public_key;
}

export function encryptPin(pin, publicKey) {
  const key = { key: Buffer.from(publicKey, 'base64'), format: 'der', type: 'spki' };
  return publicEncrypt({ ...key, padding: constants.RSA_PKCS1_OAEP_PADDING, oaepHash: 'sha256' }, Buffer.from(pin)).toString('base64');
}
```

### Tests to pass before going live

- [ ] A new phone is approved with the OTP and the password, and the same OTP is refused the second time
- [ ] If your app takes the emailed link: it creates the password, and the same link is refused the second time
- [ ] A suspended agent is signed out, and sees the message when signing in again
- [ ] A super agent sends float to their own agent; the repeat after a lost connection sends it once
- [ ] A session token copied to another phone does not work
- [ ] Approving a new phone stops the old one
- [ ] A withdrawal started in the app is approved by USSD, and one started by USSD is approved in the client app
- [ ] A customer cannot see or approve another customer’s request
- [ ] The connection drops during a deposit, and the repeat posts it once
- [ ] A super agent sends a proof of payment, and the float is added once, after approval
- [ ] The same bank reference is refused the second time
- [ ] A normal agent is refused every call under “Super agents only”
- [ ] Five wrong passwords lock the app, and USSD still works with the PIN
- [ ] The app’s logs and storage contain no passwords, PINs or private keys
