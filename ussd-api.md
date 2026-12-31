# Focus Finance agent banking API: USSD guide

Prepared by Ssentezo · Updated 31 December 2026

**Changed on 31 December 2026**

- Agent codes no longer have a dash: `SA0001`, not `SA-0001`. Codes given out earlier changed too. If your side checks or stores codes, accept the new form. Codes typed with the dash still work, and so do the digits alone, such as `2` for `AG0002`.

**Contents**

- [Part 1: Shared rules](#part-1-shared-rules)
  - [What Ssentezo sends you separately](#what-ssentezo-sends-you-separately)
  - [Requests](#requests)
  - [Replies](#replies)
  - [Signing a request](#signing-a-request)
  - [Encrypting PINs](#encrypting-pins)
  - [PIN and code rules](#pin-and-code-rules)
  - [Timeouts and repeats](#timeouts-and-repeats)
  - [Withdrawals need the customer](#withdrawals-need-the-customer)
  - [Error codes](#error-codes)
- [Part 2: USSD](#part-2-ussd)
  - [Headers](#headers)
  - [Fields on every call](#fields-on-every-call)
  - [Opening a session](#opening-a-session)
  - [Agent menu](#agent-menu)
  - [Moving float from a super agent to an agent](#moving-float-from-a-super-agent-to-an-agent)
  - [Float rules](#float-rules)
  - [Customer menu](#customer-menu)
  - [Day close (optional)](#day-close-optional)
  - [Loan applications](#loan-applications)
  - [Example: a withdrawal](#example-a-withdrawal)
  - [Working code](#working-code)
  - [Tests to pass before going live](#tests-to-pass-before-going-live)

## Part 1: Shared rules

One API serves agents, super agents and customers, by USSD and in the apps. **It is running for a test company only**, not for real customers yet.

This guide is for the **USSD developer**. Part 1 has the shared rules. Part 2 has the USSD menus and calls.

### What Ssentezo sends you separately

| Item | For |
| --- | --- |
| Word that the service is live | Real customers |
| Institution code | The `X-Institution` header on `/v1/setup` |
| API key and signing secret, different for test and live | Signing your calls |
| Test super agent, agent and customer | Trying every menu |

The address is `https://agents.focusfinance.bi`. It uses the test company until Ssentezo tells you it is live. Keys, secrets and test logins are never in this guide. Never put them in an app, in source code or in a chat.

**Please send Ssentezo the fixed IP addresses your requests will come from.** Requests from any other address are refused.

### Requests

- Every call is a `POST` over HTTPS, with a JSON body in UTF-8 of up to 64 KB.
- Send amounts as whole numbers, such as `50000`. A JSON number with decimals is refused.
- Send phone numbers with the country code, such as `+25779000001`.
- Send dates as `2027-01-15`. Times come back as ISO 8601 with Burundi’s offset, such as `2027-01-15T10:30:00+02:00`.
- Treat every ID and reference as text. Only `account_id` is a number.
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
| `X-Timestamp` | Current time in Unix seconds. Refused when more than 5 minutes off. Keep your server clock in sync, and compare it with `server_time` from `/v1/setup` |
| `X-Nonce` | 8 to 100 visible characters without spaces, new for every attempt. A UUID works |
| `X-Signature` | HMAC-SHA256 in lowercase hex |

Sign the same bytes you send. Turning the fields into JSON a second time can change them and break the signature.

**Check your code with this example.** The secret is made up:

```text
Secret:     example-secret
Path:       /v1/callers/lookup
Timestamp:  1798012800
Nonce:      6f1c2a9e4b7d4c0f
Body:       {"caller_phone":"+25779000001","ussd_session_id":"S-88213"}

SHA-256 of the body:
5ed7ce020a028ba4d6035d2f5b15d449457314012bc11e4f6bf7fefe51b64120

HMAC-SHA256 signature:
0f088142ca27ba7e9156ea36732f7b9ebc07a8890c34305d3078f8842a939096
```

### Encrypting PINs

A PIN is never sent as plain text. Get the public key once from `/v1/setup`, which needs only the `X-Institution` header:

```bash
curl -X POST https://agents.focusfinance.bi/v1/setup -H "X-Institution: CODE"
```

It returns `institution`, `name`, `currency`, `language`, `dial_code`, `server_time` and `pin_public_key`. The key is base64 of the SPKI (DER) form.

Encrypt the PIN digits with RSA-OAEP, using SHA-256 for **both** the hash and MGF1, and send the result as base64.

- **Java:** `OAEPWithSHA-256AndMGF1Padding` uses SHA-1 for MGF1 unless you pass an `OAEPParameterSpec` with `MGF1ParameterSpec.SHA256`. Without it, every PIN is refused with `INVALID_REQUEST`.
- Encrypt again for every request. Never store or log a PIN, encrypted or not.

### PIN and code rules

- An agent’s PIN has 5 digits. They cannot all be the same or count up or down.
- The PIN is for USSD only. In the app and web app, agents use a password. A customer uses the USSD PIN they already have.
- Three wrong PINs in a row lock the PIN. Only Focus Finance can unlock it.
- After a wrong PIN, `data.attempts_left` gives the tries left.
- Focus Finance staff send an agent’s one-time code (OTP) by SMS when the agent asks for it. It is not sent automatically. It works once, for 24 hours. After 5 wrong tries it stops working.

### Timeouts and repeats

After a timeout or `SERVER_ERROR`, the result is unknown. Send the request again with the **same** `Idempotency-Key` and the same fields, but a new timestamp, nonce and signature. The first result comes back and nothing is posted twice.

These calls need an `Idempotency-Key` of 8 to 200 visible characters without spaces:

- `/v1/deposits`
- `/v1/withdrawals`
- `/v1/float/requests`
- `/v1/float/send`
- `/v1/day-close/submit`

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
| 400 | `PIN_WEAK` | Ask for another new PIN |
| 401 | `INVALID_SIGNATURE` | Check the key, secret, clock, nonce, body bytes and IP address |
| 401 | `SESSION_EXPIRED` | Ask for the PIN and open a new session |
| 403 | `PIN_INCORRECT` | Ask again and show `data.attempts_left` |
| 403 | `PIN_LOCKED` | Stop. The person contacts Focus Finance |
| 403 | `PIN_NOT_SET` | Go to the first PIN |
| 403 | `OTP_INVALID` | Ask for the code again |
| 403 | `NOT_ALLOWED` | Show the message and return to the menu |
| 403 | `ACCOUNT_SUSPENDED` | Stop and show the message. Focus Finance has suspended or closed the account. After a suspension the first call returns `SESSION_EXPIRED`, and signing in again returns this code |
| 404 | `NOT_FOUND` | Ask for the number or reference again |
| 409 | `OPERATION_NOT_PENDING` | Show the current status |
| 409 | `ALREADY_WAITING` | Show the request that is already waiting. For `/v1/float/send`, show the float requests: that agent has asked to buy float |
| 409 | `IDEMPOTENCY_CONFLICT` | A bug: one key was used for two different actions |
| 422 | `INSUFFICIENT_FLOAT` | Suggest topping up float |
| 422 | `INSUFFICIENT_BALANCE` | Return to the menu |
| 422 | `LIMIT_EXCEEDED` | Show the message, which says which limit, and ask for another amount |
| 422 | `EXPLANATION_REQUIRED` | Day close: show `data.difference`, then ask for a recount or a note |
| 429 | `TOO_MANY_REQUESTS` | Stop and try again later. An agent can ask for 6 withdrawals per hour on the same account |
| 500 | `SERVER_ERROR` | Repeat with the same `Idempotency-Key` |

## Part 2: USSD

You build the menus and send the calls. Ssentezo checks PINs, limits and fees, and moves the money. Read Part 1 for signing, PIN encryption, repeats and error codes.

Your existing customer calls (activation, balance, transfers, mobile money and loans) stay as they are. This API adds the agent menus and the customer’s approval of a withdrawal.

### Headers

| Header | When |
| --- | --- |
| `X-Api-Key`, `X-Timestamp`, `X-Nonce`, `X-Signature` | Every call except `/v1/setup` |
| `X-Session-Token` | Every call after `/v1/sessions` |
| `Idempotency-Key` | The calls listed in Part 1 |
| `X-Institution` | Only `/v1/setup`. Your API key identifies the institution on other calls |

### Fields on every call

Except for `/v1/setup`, always send these two fields in the body, as well as those in the tables below:

- `caller_phone`: the number the telco reports, with `+257`. Never let the caller type it.
- `ussd_session_id`: the telco’s session ID, up to 100 characters.

### Opening a session

1. Call `/v1/callers/lookup` when the person dials.
2. If `roles` has both an agent role and `customer`, ask which menu they want. If it is empty, the number is not registered.
3. If `pin_status.agent` is `not_set`, ask for the OTP and a new PIN, then call `/v1/pin/set`. An agent without an OTP asks Focus Finance staff, who send one by SMS.
4. Ask for the PIN and call `/v1/sessions`. Use the `session_token` on every call that follows.

The app and web app use a password that the agent creates from an emailed link. That link has nothing to do with the USSD PIN, and the menus never ask for a password.

`/v1/callers/lookup` still shows the role of a suspended agent. `/v1/sessions` and `/v1/pin/set` then return `ACCOUNT_SUSPENDED`.

A session lasts 3 minutes, is never extended, and works only for the same `caller_phone` and `ussd_session_id`.

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/callers/lookup` | None | `roles`: `agent` or `super_agent`, and `customer`. `pin_status`: `set`, `not_set` or `locked` for `agent` and `customer` |
| `/v1/pin/set` | `otp`, `new_pin_encrypted` | Nothing. Agents only, for the first PIN |
| `/v1/sessions` | `role`: `agent`, `super_agent` or `customer`; `pin_encrypted` | `session_token`, `expires_at`, `name`, `pending_approvals`. Agents also get `role` and `agent_code` |
| `/v1/pin/change` | `pin_encrypted`, `new_pin_encrypted` | Nothing. Agents only |

For an agent, `pending_approvals` counts float requests they can confirm. For a customer, it counts withdrawals waiting for them.

### Agent menu

Super agents can use all of these too, except where noted.

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/customers/find` | `phone` or `account_no` | `accounts`: `account_id`, masked `account_no`, short `name` |
| `/v1/deposits` | `account_id`, `amount`, `pin_encrypted` | The operation, and `float_balance` |
| `/v1/operations/quote` | `type`: `deposit` or `withdrawal`, `amount` | `fee`, and `account_change`: what is added to or taken from the customer’s account. Show both before the agent confirms. No money moves |
| `/v1/withdrawals` | `account_id`, `amount` | The operation, `pending` |
| `/v1/operations/status` | `operation_id` | The operation |
| `/v1/operations/list` | `limit`, up to 5 | `operations`, newest first |
| `/v1/operations/cancel` | `operation_id` | The operation, `cancelled` |
| `/v1/float/balance` | None | `float_balance` |
| `/v1/float/requests` | `type`: `buy` or `sell_back`; `amount`; `pin_encrypted` | The float request, `pending`. Agents only |
| `/v1/float/requests/list` | None | `requests`: up to 5, waiting ones first |
| `/v1/float/requests/confirm` | `float_request_id`, `pin_encrypted` | The float request, `confirmed`, and `float_balance` |
| `/v1/float/requests/reject` | `float_request_id` | The float request, `rejected` or `cancelled` |
| `/v1/earnings` | `period`: `today`, `week` or `month` | `total`, `by_type`, `not_paid_yet`, `from_date`, `to_date` |
| `/v1/statements/mini` | None | `movements`: the last 5 float movements |

An **operation** has `operation_id`, `type`, `status`, `customer`, `account_no`, `amount`, `fee`, `created_at` and `expires_at`.

A **float request** has `float_request_id`, `type`, `status`, `amount`, `agent_code`, `agent_name`, `super_agent_code`, `super_agent_name`, `can_confirm`, `can_reject` and `created_at`.

The agent’s USSD session often ends while the customer is approving. When the agent dials again, show `/v1/operations/list` so they can see the result.

### Moving float from a super agent to an agent

There are two ways. The super agent gives float and receives cash in both.

| Way | Who starts | Calls |
| --- | --- | --- |
| The super agent sends it | Super agent | `/v1/agents/list`, then `/v1/float/send` |
| The agent asks for it | Agent | `/v1/float/requests`, then `/v1/float/requests/confirm` |

#### The super agent sends it

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/agents/list` | Optional `search` (name, phone or code), `page` | `agents`: `agent_code`, `name`, `status`, `shop`, `phone`. Also `page`, `pages` and `total` |
| `/v1/float/send` | `agent_code`, `amount`, `pin_encrypted` | `reference`, `agent_code`, `agent_name`, `amount`, `created_at`, and the super agent’s new `float_balance` |

1. Ask for the agent’s phone number or code, and send it as `search`. Only the super agent’s own agents are found. Search the digits of the phone number without the first `0`, such as `79000001`.
2. Show the agents found, up to 25 a page, and let the super agent choose one, even when there is only one. Do not let them choose an agent whose `status` is `suspended`.
3. Ask for the amount.
4. Show the agent’s name, code and the amount. Remind the super agent to confirm only with the cash in hand.
5. Ask for the PIN and call `/v1/float/send` with an `Idempotency-Key`. **The float moves at once and the super agent cannot undo it.**

If the USSD session drops before the answer arrives, the float may have moved. When the super agent dials again, show `/v1/statements/mini` before they send again. A repeat with the same `Idempotency-Key` never sends twice, even in a new session.

| Code | Why |
| --- | --- |
| `ALREADY_WAITING` | This agent has a `buy` request waiting. Answer it first, so the same float is not sent twice |
| `NOT_ALLOWED` | Not one of their own active agents, or the agent is suspended |
| `INSUFFICIENT_FLOAT` | The super agent does not have enough float |

#### The agent asks for it

1. The agent calls `/v1/float/requests` with `type` `buy`, the `amount` and their PIN. No float moves, and the status is `pending`.
2. The super agent dials and opens a session. `pending_approvals` counts the requests waiting for them.
3. Show the requests from `/v1/float/requests/list`, with the agent’s name, code and the amount.
4. The super agent takes the cash, then calls `/v1/float/requests/confirm` with the `float_request_id` and their PIN. The float moves now.
5. To refuse, the super agent calls `/v1/float/requests/reject`. No float moves.

To return float, the agent sends a request with `type` `sell_back`. The super agent pays the cash, and the **agent** confirms.

Both ways appear in `/v1/statements/mini` as `agent_sale`.

### Float rules

- An agent buys float only from their own super agent. The API knows who that is, so the menu never asks.
- **Whoever receives the cash confirms.** For `buy`, that is the super agent. For `sell_back`, it is the agent.
- Show Confirm only when `can_confirm` is true, and Reject only when `can_reject` is true.
- An agent can have one waiting `buy` and one waiting `sell_back` at a time.
- `/v1/float/requests` refuses a super agent with `NOT_ALLOWED`. They top up with cash at a Focus Finance branch, or by a bank deposit sent in the agent app.
- If the agent’s super agent is suspended, `/v1/float/requests` returns `NOT_ALLOWED`.
- A super agent’s `/v1/float/requests/list` also returns `bank_deposits` and `sell_backs`, so they can follow both by USSD.

### Customer menu

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/approvals/list` | None | `approvals`: `operation_id`, `type`, `agent_name`, `agent_code`, `account_no`, `amount`, `fee`, `expires_at` |
| `/v1/approvals/approve` | `operation_id`, `pin_encrypted` | `operation_id`, `approved`, the new `balance` |
| `/v1/approvals/reject` | `operation_id` | `operation_id`, `rejected` |

Show the agent’s name and code, the amount and the fee before asking for the PIN.

### Day close (optional)

Agents and super agents can count their cash at the end of the day. A day close moves no money.

| Path | Fields | Returns in `data` |
| --- | --- | --- |
| `/v1/day-close` | None | `last_closed_at`, `last_cash_counted`, `float_balance` |
| `/v1/day-close/submit` | `cash_counted`, `pin_encrypted`; optional `cash_added`, `cash_taken`, `note` | `day_close_id`, `date`, `cash_counted`, `difference`, `status`, `note`, `answer`, `created_at` |
| `/v1/day-close/list` | `page` | `day_closes`, newest first |

- `cash_added` is the agent’s own money put in since the last count. `cash_taken` is cash taken out.
- When the cash does not match and there is no `note`, the reply is `EXPLANATION_REQUIRED` with the `difference`. Ask for a recount or a short note, then send it with a new `Idempotency-Key`.
- `status` is `agreed`, `to_check` or `checked`.

### Loan applications

Customers still apply with your existing call. Focus Finance can now require a photo of the customer that shows the application number. After a successful application, show the number and tell the customer to take it to a super agent or a branch.

### Example: a withdrawal

These are real replies from the test system. Names and numbers are invented.

**1. The agent asks.** `/v1/withdrawals`

```json
{
  "caller_phone": "+25761000002",
  "ussd_session_id": "S-88213",
  "account_id": 50,
  "amount": 2000
}
```

```json
{
  "success": true,
  "code": "OK",
  "message": "Retrait de 2 000 BIF en attente. Le client doit l’approuver sur son téléphone. Réf. TX-00000002.",
  "data": {
    "operation_id": "TX-00000002",
    "type": "withdrawal",
    "status": "pending",
    "customer": "Aline N***",
    "account_no": "***0900",
    "amount": 2000,
    "fee": 0,
    "created_at": "2026-12-25T10:35:45+02:00",
    "expires_at": "2026-12-25T10:50:45+02:00"
  },
  "request_id": "req_e868b3d4da87d150"
}
```

**2. The customer types a wrong PIN.** `/v1/approvals/approve`, HTTP 403

```json
{
  "success": false,
  "code": "PIN_INCORRECT",
  "message": "Code PIN incorrect.",
  "data": { "attempts_left": 2 },
  "request_id": "req_947a05d38083e99e"
}
```

**3. The customer approves.** `/v1/approvals/approve`

```json
{
  "success": true,
  "code": "OK",
  "message": "Retrait de 2 000 BIF approuvé. Réf. TX-00000002.",
  "data": {
    "operation_id": "TX-00000002",
    "status": "approved",
    "balance": 6000
  },
  "request_id": "req_44149791c035b8cd"
}
```

### Working code

This Node.js code has been run against the API. It needs no extra packages.

```javascript
import { createHash, createHmac, publicEncrypt, randomUUID, constants } from 'node:crypto';

const { BASE_URL, API_KEY, SECRET, INSTITUTION } = process.env;

// Fetch once and keep it. This call needs no key, signature or session.
export async function pinPublicKey() {
  const res = await fetch(BASE_URL + '/v1/setup', { method: 'POST', headers: { 'X-Institution': INSTITUTION } });
  return (await res.json()).data.pin_public_key;
}

export function encryptPin(pin, publicKey) {
  const key = { key: Buffer.from(publicKey, 'base64'), format: 'der', type: 'spki' };
  return publicEncrypt({ ...key, padding: constants.RSA_PKCS1_OAEP_PADDING, oaepHash: 'sha256' }, Buffer.from(pin)).toString('base64');
}

export async function call(path, fields, { token = '', idempotencyKey = '' } = {}) {
  const body = JSON.stringify(fields);                       // sign and send these exact bytes
  const timestamp = String(Math.floor(Date.now() / 1000));
  const nonce = randomUUID();
  const hash = createHash('sha256').update(body).digest('hex');
  const text = ['POST', path, timestamp, nonce, hash].join('\n');
  const headers = {
    'Content-Type': 'application/json',
    'Accept-Language': 'fr',
    'X-Api-Key': API_KEY,
    'X-Timestamp': timestamp,
    'X-Nonce': nonce,
    'X-Signature': createHmac('sha256', SECRET).update(text).digest('hex'),
  };
  if (token) headers['X-Session-Token'] = token;
  if (idempotencyKey) headers['Idempotency-Key'] = idempotencyKey;
  const res = await fetch(BASE_URL + path, { method: 'POST', headers, body });
  return res.json();                                         // success, code, message, data, request_id
}
```

### Tests to pass before going live

- [ ] An agent sets a first PIN with the OTP, and the same OTP is refused the second time
- [ ] A deposit changes the float and the customer’s balance once, even when the request is sent twice
- [ ] A customer approves by USSD, and the agent sees `approved`
- [ ] A customer approves in the client app, and the agent sees `approved` by USSD
- [ ] A rejected, a cancelled and an expired withdrawal all move no money
- [ ] An agent buys float and their super agent confirms it; a super agent who tries to buy is refused
- [ ] A super agent sends float to their own agent, and a repeat of the same request sends it once
- [ ] Three wrong PINs lock the caller
- [ ] A suspended agent cannot open a session, and sees the message
- [ ] A wrong signature, an old timestamp, a reused nonce and an unregistered IP address are all refused
- [ ] Your logs contain no PINs, encrypted or not
