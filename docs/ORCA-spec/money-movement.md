
# ORCA Money Movement API

> **Spec file:** `spec/src/orca-money-movement-api.yaml`
> **Title:** PortX ORCA Money Movement API
> **Version:** 1.0.0-preview
> **Security:** `jwt`, `openIdConnect`
> **Tags:** `Transfers`, `Transactions`, `Withdrawals`, `Deposits`, `StandingOrders`

---

## 1. Overview

The ORCA Money Movement API exposes the canonical surface for moving funds in and out of, and between, accounts held at a US financial institution. Its semantic and interaction model is based on **ISO 20022** and scoped to the US banking domain. The stated scope covers five communication flows:

- **One-time transfers** between two accounts (two-leg, account-to-account).
- **Multi-entry journal transactions** (balanced N-leg postings for fees, splits, GL entries).
- **Standing orders** — persistent recurring payment arrangements.
- **Withdrawals** — one-leg debits where the offset is the core's vault GL.
- **Deposits** — one-leg credits where the offset is the core's vault GL.

The API is the principal **write surface** of the suite. Every transactional flow that affects an account's balance — internal book transfers, ACH originations from the institution's perspective, branch cash, scheduled rent payments, payroll splits — flows through this spec.

A central reality of payment processing colors the entire design: financial institutions process most of these instructions **asynchronously**. The API therefore returns `202 Accepted` (not `201 Created`) on every create operation; the caller receives an instruction record with a server-assigned `id` and an initial `status`, and is expected to poll the by-id retrieval endpoint to track lifecycle progression. ORCA also supports **idempotency** via the `idempotencyId` header on every create — a reissued request with the same key returns the original response without producing a duplicate instruction.

The API depends on `commons.yaml` for all shared primitives: `Id`, `AccountId`, `AccountNumber`, `AccountType`, `Amount`, `CurrencyCode`, `Date`, `DateAndTime`, `DateMap`, `DateAndTimeMap`, `TransactionCode`, `PostingMode`, `TransactionStatus`, `TransactionDirection`, `Description`, `Pagination`, `SupplementaryData`, `PostalAddress`, and the standard error response set.

---

## 2. Principal characteristics

### 2.1 Five resource families, one shared design idiom

Each family is its own collection (`/transfers`, `/transactions`, `/withdrawals`, `/deposits`, `/standing-orders`) but all share the same shape:

- **Create** with a `…Request` body → `202 Accepted` returning the full resource (with server-assigned `id` and initial `status`).
- **Retrieve by id** for state polling → `200 OK` returning the full resource.
- **Search** (where present) via a `POST` to `/{family}/search` to keep query-criteria objects out of URLs.

### 2.2 Two-leg vs. one-leg movements

The API draws a sharp line between **account-to-account** and **single-account** instructions:

| Family | Legs | Contra entry | Use when |
|---|---|---|---|
| **Transfers** | Two — `from` + `to` | Both supplied by client | Internal book transfer, account funding, sweep |
| **Transactions** | N — `entries[]` | All supplied by client; must balance | Fee posting, split deposits, complex GL journals |
| **Withdrawals** | One — `accountId` | Resolved internally by core (vault cash GL) | Branch cash out, ATM out |
| **Deposits** | One — `accountId` | Resolved internally by core (vault cash GL) | Branch cash in, deposit slip processing |
| **Standing Orders** | Two — `from` + `to` (recurring) | Both supplied by client | Recurring rent, scheduled transfers |

The Transfers API is for two-leg movements where the client knows both sides; the Withdrawals/Deposits APIs are for one-leg cash movements where only the customer-facing side is meaningful and the GL contra is the institution's concern. This division shows up in the schema layer as `TransferLeg` (used twice in transfers) versus `OneLegCommonFields` (shared by withdrawals and deposits).

### 2.3 `OneLegCommonFields` — the shared cash-instruction mixin

`WithdrawalRequest` and `DepositRequest` are both literally `allOf: [OneLegCommonFields]`. The mixin carries everything common: `accountId`, `accountNumber`, `accountType`, `transactionCode`, `amount`, `currency`, `postingMode`, `description`, `dates{}`, `supplementaryData`. The only difference between a withdrawal and a deposit is **direction**, and that's implicit in the endpoint URL — there is no `direction` field. This is the suite-wide request/response composition pattern (`allOf` inheritance) applied to two near-identical resources.

The `Withdrawal` and `Deposit` response schemas extend the request via `allOf` to inject `id` and `status` — same pattern as `Hold` over `HoldRequest` in the Account API.

### 2.4 Transactions are stateless, balanced N-leg journals

`TransactionRequest` carries an `entries[]` array of `TransactionEntry` items. The spec requires `minItems: 2` and notes that **entries must be balanced** (sum of debits == sum of credits) and **must contain at least one debit entry**. Each entry carries its own `accountId`, `direction` (`CREDIT` | `DEBIT`), `amount`, and `transactionCode`. This is the canonical surface for fee assessment, split deposits, GL journal entries, and any situation where the simple debtor/creditor model of a transfer doesn't fit.

Unlike transfers, the create response is the slim **`CreateTransactionResponse`** (`{ transactionId, status }`) — not the full transaction body. Individual leg history is then queried via `POST /transactions/search`, which returns `AccountTransaction[]` — a per-leg view.

### 2.5 Standing Orders are arrangements, not instructions

A standing order is **not a queued transfer**. It is a **persistent arrangement** that tells the core to generate independent payment executions on a schedule. The arrangement persists across executions, can be suspended, amended, or cancelled independently of any individual execution, and survives restarts. Each execution is processed as a separate payment under the core's normal payment rules.

Lifecycle states: `Pending` → `Active` → (`Suspended` ⇄ `Active`) → `Cancelled`.

PATCH on a standing order uses **JSON Merge Patch (RFC 7396)** — `application/merge-patch+json` is the declared content-type — and supports amendments to `amount`, `description`, `schedule`, and `supplementaryData`. Amendments to `from`, `to`, or `currency` may not be supported by all FIs.

DELETE permanently cancels; suspending without termination is done via PATCH to `status: Suspended` (where the FI supports it).

### 2.6 `PaymentSchedule` and the canonical `supplementaryData` keys

The `PaymentSchedule` object is the most explicit place in the suite where the **`supplementaryData` promotion pipeline** is documented in detail. Beyond `frequency` and `dates.StartDate/EndDate`, the schedule carries institution-specific scheduling nuances via `supplementaryData` with **canonical keys**:

| Key | Type | Description |
|---|---|---|
| `executionDay` | integer | Day of month for execution (1–31) |
| `executionDayRule` | string | `First`, `Last`, `Specific`, `SameAsStart` |
| `businessDayConvention` | string | `Following`, `Preceding`, `ModifiedFollowing` |
| `totalExecutions` | integer | Self-termination cap |

These are documented as canonical so that integrators across cores converge on the same keys, even though the values themselves still flow through the supplementary channel until promotion to first-class fields.

### 2.7 Externalized enumerations

Per the suite-wide convention, status and code fields are typed as strings with documented canonical values rather than YAML `enum` constraints. The only places `enum` appears are:

- `PostingMode`: `VALIDATE_ONLY | MEMO_POST | HARD_POST` (operational toggle, not a status)
- `TransactionDirection`: `CREDIT | DEBIT` (direction, not a status)
- `Stop.status.statusName`: `PENDING | ACTIVE | EXPIRED | CANCELLED | COMPLETED` (legacy from the unwired Stop schemas)

`TransactionStatus` is a string with canonical values `PENDING`, `POSTED`, `COMPLETED`, `FAILED`, `CANCELLED`. Standing-order status uses a different canonical set: `Pending`, `Active`, `Suspended`, `Cancelled`. The two should not be conflated.

### 2.8 `dates{}` keyed maps, with client-supplied vs server-populated split

The cash-instruction `dates` field on `OneLegCommonFields` is a `DateAndTimeMap` with explicitly documented client-vs-server keys:

| Key | Supplied by | Description |
|---|---|---|
| `RequestedExecutionDate` | Client | Requested value date; core may adjust for cut-offs / holidays |
| `PostingDate` | Server | When the core actually posted |
| `EffectiveDate` | Server | Value date applied (may differ from requested) |

The standing-order `schedule.dates` follows the same pattern:

| Key | Supplied by | Description |
|---|---|---|
| `StartDate` | Client (required) | First execution; core may snap to nearest business day |
| `EndDate` | Client (optional) | Cap; omit for open-ended |
| `NextExecutionDate` | Server | Next scheduled execution |
| `LastExecutionDate` | Server | Most recent successful execution |
| `ActivationDate` | Server | When the arrangement went `Active` |

This client/server split is the same pattern used on Hold (`ReleaseDate` client, `HoldDate` server) in the Account API — a suite-wide convention for keyed-map date fields.

### 2.9 Behavioral actions advertised but not yet wired

The `info.description` advertises "behavioral actions such as reversal, cancellation, and stop/unstop." The schemas are present — `CancelTransferRequest`, `TransactionReversalRequest`, `StopRequest`, `Stop`, `RemoveStopRequest` — but **no paths are declared in the current preview** to invoke them. They sit in `components.schemas` waiting for endpoint definitions in a subsequent iteration. See §8.

---

## 3. Sequence: Asynchronous transfer lifecycle with idempotency

The async + idempotent + status-polling pattern is the single most important thing to internalize about this API. It applies, with minor variations, to every create operation across all five families.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant ORCA as Money Movement API
    participant CORE as Core Banking

    Note over C,CORE: First attempt
    C->>ORCA: POST /transfers<br/>TransferRequest { from, to, amount, currency, description }<br/>Header: idempotencyId=ido-001
    ORCA->>CORE: Submit transfer instruction
    CORE-->>ORCA: transferId, status=PENDING
    ORCA-->>C: 202 Accepted<br/>Transfer { transferId, status=PENDING }

    Note over C,CORE: Network blip — client retries
    C->>ORCA: POST /transfers (same body)<br/>Header: idempotencyId=ido-001
    ORCA-->>C: 202 Accepted<br/>(original Transfer returned, no duplicate created)

    Note over C,CORE: Async processing
    CORE->>CORE: Apply funds availability checks
    CORE->>CORE: Post debit + credit
    CORE->>CORE: status: PENDING → POSTED → COMPLETED

    Note over C,CORE: Client polls for state
    loop until status is terminal
        C->>ORCA: GET /transfers/{transferId}
        ORCA->>CORE: Read instruction state
        CORE-->>ORCA: current status
        ORCA-->>C: 200 OK Transfer { status=COMPLETED, settlementDate }
    end
```

**Reading notes:**
- Step 1 returns **`202`**, not `201` — the instruction is queued, not necessarily booked.
- Steps 4–5 show idempotency in action: same `idempotencyId` returns the original response without creating a duplicate.
- Steps 6–8 are entirely on the **core's** clock; ORCA reflects what the core reports.
- The same shape applies to `POST /withdrawals`, `POST /deposits`, `POST /standing-orders`, `POST /transactions`. Only the resource type and terminal status set differ.

---

## 4. Typical use cases

**Internal book transfer (customer self-service).** Customer moves funds from checking to savings via mobile app. Channel calls `POST /transfers` with `from.accountId` (checking), `to.accountId` (savings), amount, currency, and a description. `idempotencyId` is generated client-side from a session-scoped UUID so retries from network glitches don't duplicate. Channel polls `GET /transfers/{transferId}` until `status = COMPLETED`.

**Branch cash deposit at the teller window.** Teller scans a deposit slip with cash. Branch app calls `POST /deposits` with `accountId`, `amount`, `currency`, `transactionCode` (institution's deposit code), and `description = "Cash deposit at branch — teller receipt 00042891"`. The 202 returns the queued instruction; teller receipt is printed once the FI confirms. The contra entry against the branch's vault GL is the core's concern, not the client's.

**ATM cash withdrawal.** ATM driver calls `POST /withdrawals` with the customer's `accountId`, requested amount, and `postingMode: HARD_POST` (immediate book entry). On a successful 202 + subsequent `COMPLETED` poll, the dispenser releases cash. On `FAILED`, no cash is dispensed. The vault GL contra is again the core's concern.

**Service fee with split GL posting.** Monthly service fee on a checking account with a portion routed to a fee-income GL and a portion to a partner-revenue-share GL. Build a `TransactionRequest` with three balanced entries: one debit on the customer account for the full fee, two credits totaling the same amount across the two GL accounts. `description` carries the fee narrative; `entries[].entryName` differentiates the two credit legs.

**Recurring monthly rent.** Customer sets up a standing order to send rent on the first business day of each month. `POST /standing-orders` with `from.accountId` (customer's checking), `to.accountId` (landlord — internal account if same FI, else use AccountReference fields), `amount`, `currency: USD`, `schedule.frequency: Monthly`, `schedule.dates.StartDate: 2025-04-01`, and `schedule.supplementaryData: { executionDay: 1, executionDayRule: First, businessDayConvention: ModifiedFollowing }`. Initial status `Pending`; flips to `Active` once the core activates. Each month the core generates an independent payment execution.

**Suspending a standing order during a customer dispute.** Customer disputes a recurring charge. Servicing UI calls `PATCH /standing-orders/{id}` (with `application/merge-patch+json`) sending only `{ "status": "Suspended" }`. No further executions are generated until a follow-up PATCH restores `status: Active`. The arrangement itself is preserved — schedule, amount, routing all untouched.

**Cancelling a standing order permanently.** Customer closes their checking account and the standing orders sourcing from it must be terminated. Servicing UI calls `DELETE /standing-orders/{id}`. Returns `204 No Content`. Executions already in progress at the moment of cancellation complete; nothing further is generated. Cancellation is irreversible.

**Account transaction history view.** Customer-facing app loads the transaction history for an account. App calls `POST /transactions/search` with `{ accountId, dateRange: { from, to } }` and pagination. Response is `TransactionSearchResult` carrying `AccountTransaction[]` — one item per leg, so a transfer surfaces as two entries (debit on `from`, credit on `to`).

---

## 5. Endpoint list

All endpoints carry the standard error response set (`400`, `403`, `404`, `409`, `422`, `5xx`). `X-Financial-Institution-Id` is accepted on every operation. `idempotencyId` is accepted on every create operation.

### Transfers

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/transfers` | `createTransfer` | Create a one-time payment instruction (202) |
| GET | `/transfers/{transferId}` | `getTransferById` | Retrieve a transfer by its ID |

### Transactions

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/transactions` | `createTransaction` | Create a multi-entry balanced journal transaction (202) |
| POST | `/transactions/search` | `listTransactions` | Search transactions; returns `TransactionSearchResult` (paginated `AccountTransaction[]`) |

### Withdrawals

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/withdrawals` | `createWithdrawal` | Create a one-leg debit cash instruction (202) |
| GET | `/withdrawals/{id}` | `getWithdrawalById` | Retrieve a withdrawal by its ID |

### Deposits

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/deposits` | `createDeposit` | Create a one-leg credit cash instruction (202) |
| GET | `/deposits/{id}` | `getDepositById` | Retrieve a deposit by its ID |

### Standing Orders

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/standing-orders` | `createStandingOrder` | Create a recurring arrangement (202) |
| GET | `/standing-orders/{id}` | `getStandingOrderById` | Retrieve a standing order arrangement |
| PATCH | `/standing-orders/{id}` | `updateStandingOrderById` | Partial update per JSON Merge Patch — `application/merge-patch+json` |
| DELETE | `/standing-orders/{id}` | `cancelStandingOrderById` | Permanently cancel; returns 204 |

### Not yet in preview — schemas defined, no paths declared

The `info.description` advertises "behavioral actions such as reversal, cancellation, and stop/unstop." The supporting schemas exist, but no operations are declared:

- **Transfer cancellation** — schema `CancelTransferRequest` (with `reason`); expected path along the lines of `POST /transfers/{transferId}/cancel`.
- **Transaction reversal** — schema `TransactionReversalRequest` (mapped to ISO 20022 `CancellationReasonInformation` from `camt.056`); expected path along the lines of `POST /transactions/{transactionId}/reverse`.
- **Stop payment** — schemas `StopRequest`, `Stop`, `RemoveStopRequest`; expected paths along the lines of `POST /stops`, `GET /stops/{stopId}`, `DELETE /stops/{stopId}`.
- **Single transaction retrieval** — `GET /transactions/{transactionId}` is **commented out** in the source.

See §8 for the full open-items list.

---

## 6. Data structures and payload examples

### 6.1 `TransferRequest` — one-time, two-leg payment

```json
{
  "externalId": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
  "from": {
    "accountId": "12345-DDA",
    "accountNumber": "012345678",
    "accountType": "Checking",
    "transactionCode": "520"
  },
  "to": {
    "accountId": "12346-SAV",
    "accountNumber": "012345679",
    "accountType": "Savings",
    "transactionCode": "120"
  },
  "amount": "1500.00",
  "currency": "USD",
  "postingMode": "HARD_POST",
  "description": "Payment for Invoice 987",
  "supplementaryData": {
    "channelId": "MOBILE",
    "deviceId": "ios-9c2f"
  }
}
```

**Required:** `from`, `to`, `amount`, `currency`, `description`.
**Per-leg required:** `transactionCode`. Provide either `accountId` (preferred) or `accountNumber` + `accountType` to identify each leg.
**`description.maxLength`:** 80.

### 6.2 `Transfer` — creation/retrieval response

```json
{
  "transferId": "tr_8f3a1c0e-2b9d-4a17-bd83-9e5c0a4f2d11",
  "status": "PENDING",
  "settlementDate": "2025-04-23",
  "externalId": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
  "from": { "accountId": "12345-DDA", "accountNumber": "012345678", "accountType": "Checking", "transactionCode": "520" },
  "to":   { "accountId": "12346-SAV", "accountNumber": "012345679", "accountType": "Savings",  "transactionCode": "120" },
  "amount": "1500.00",
  "currency": "USD",
  "postingMode": "HARD_POST",
  "description": "Payment for Invoice 987"
}
```

**Canonical `status` values:** `PENDING`, `POSTED`, `COMPLETED`, `FAILED`, `CANCELLED`.

### 6.3 `TransactionRequest` — multi-entry balanced journal

Service-fee example with split-credit posting (one debit on the customer; two credits across GL accounts).

```json
{
  "externalId": "fee-2025-04-918273",
  "currency": "USD",
  "postingMode": "HARD_POST",
  "description": "Monthly service fee — split posting",
  "entries": [
    {
      "direction": "DEBIT",
      "amount": "12.00",
      "entryName": "Customer service fee",
      "accountId": "12345-DDA",
      "accountNumber": "012345678",
      "accountType": "Checking",
      "transactionCode": "950"
    },
    {
      "direction": "CREDIT",
      "amount": "9.00",
      "entryName": "Fee income",
      "accountId": "GL-FEE-INC-001",
      "accountType": "GL",
      "transactionCode": "9501"
    },
    {
      "direction": "CREDIT",
      "amount": "3.00",
      "entryName": "Partner rev share",
      "accountId": "GL-PARTNER-REV-001",
      "accountType": "GL",
      "transactionCode": "9502"
    }
  ],
  "supplementaryData": {
    "feeRunBatchId": "FRB-2025-04-001"
  }
}
```

**Constraint:** `entries.minItems: 2`. Sum of `DEBIT` amounts must equal sum of `CREDIT` amounts. Must contain at least one debit entry.

### 6.4 `CreateTransactionResponse` — 202 response

```json
{
  "transactionId": "txn_4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "status": "PENDING"
}
```

### 6.5 `WithdrawalRequest` and `Withdrawal`

`WithdrawalRequest = OneLegCommonFields`. Cash debit; vault GL contra resolved by the core.

```json
{
  "externalId": "wd-001-9c2f-2025-04-23",
  "accountId": "12345-DDA",
  "accountNumber": "012345678",
  "accountType": "Checking",
  "transactionCode": "030",
  "amount": "200.00",
  "currency": "USD",
  "postingMode": "HARD_POST",
  "description": "ATM withdrawal — terminal SEA-0142",
  "dates": {
    "RequestedExecutionDate": "2025-04-23T14:22:00Z"
  },
  "supplementaryData": {
    "atmTerminalId": "SEA-0142",
    "cardLast4": "9182"
  }
}
```

Response (`Withdrawal`) extends the request with `id` + `status`:

```json
{
  "id": "wd_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11",
  "status": "PENDING",
  "externalId": "wd-001-9c2f-2025-04-23",
  "accountId": "12345-DDA",
  "amount": "200.00",
  "currency": "USD",
  "transactionCode": "030",
  "description": "ATM withdrawal — terminal SEA-0142",
  "dates": {
    "RequestedExecutionDate": "2025-04-23T14:22:00Z",
    "PostingDate": "2025-04-23T14:22:14Z",
    "EffectiveDate": "2025-04-23T00:00:00Z"
  }
}
```

**Required (from `OneLegCommonFields`):** `accountId`, `amount`, `currency`.

### 6.6 `DepositRequest` and `Deposit`

Identical shape to Withdrawal, opposite direction. Direction is implicit in the endpoint URL.

```json
{
  "externalId": "dep-2025-04-23-T-00042891",
  "accountId": "12345-DDA",
  "accountType": "Checking",
  "transactionCode": "120",
  "amount": "1200.00",
  "currency": "USD",
  "postingMode": "HARD_POST",
  "description": "Cash deposit at branch — teller receipt 00042891",
  "dates": {
    "RequestedExecutionDate": "2025-04-23T11:08:00Z"
  },
  "supplementaryData": {
    "branchId": "SEA_1",
    "tellerId": "T-41",
    "depositTicketNumber": "DT-7788"
  }
}
```

### 6.7 `StandingOrderRequest` — recurring arrangement

```json
{
  "externalId": "so-rent-2025-apt-4b",
  "from": {
    "accountId": "12345-DDA",
    "accountNumber": "012345678",
    "accountType": "Checking"
  },
  "to": {
    "accountId": "98712-COM",
    "accountNumber": "098765432",
    "accountType": "Commercial"
  },
  "amount": "2400.00",
  "currency": "USD",
  "schedule": {
    "frequency": "Monthly",
    "dates": {
      "StartDate": "2025-04-01",
      "EndDate": "2030-03-31"
    },
    "supplementaryData": {
      "executionDay": 1,
      "executionDayRule": "First",
      "businessDayConvention": "ModifiedFollowing"
    }
  },
  "description": "Monthly rent payment — Apartment 4B",
  "supplementaryData": {
    "leaseId": "L-2025-4B-001"
  }
}
```

**Required:** `from`, `to`, `amount`, `currency`. **Schedule required:** `frequency`. **Dates required:** `StartDate`.
**Canonical `frequency` values:** `Daily`, `Weekly`, `BiWeekly`, `Monthly`, `Quarterly`, `SemiAnnually`, `Annually`.

### 6.8 `StandingOrder` — creation/retrieval response

```json
{
  "id": "so_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11",
  "status": "Active",
  "externalId": "so-rent-2025-apt-4b",
  "from": { "accountId": "12345-DDA", "accountNumber": "012345678", "accountType": "Checking" },
  "to":   { "accountId": "98712-COM", "accountNumber": "098765432", "accountType": "Commercial" },
  "amount": "2400.00",
  "currency": "USD",
  "schedule": {
    "frequency": "Monthly",
    "dates": {
      "StartDate": "2025-04-01",
      "EndDate": "2030-03-31",
      "NextExecutionDate": "2025-07-01",
      "LastExecutionDate": "2025-06-01",
      "ActivationDate": "2025-03-28T09:11:42Z"
    },
    "supplementaryData": {
      "executionDay": 1,
      "executionDayRule": "First",
      "businessDayConvention": "ModifiedFollowing"
    }
  },
  "description": "Monthly rent payment — Apartment 4B"
}
```

**Canonical lifecycle states:** `Pending`, `Active`, `Suspended`, `Cancelled`.

### 6.9 PATCH on a standing order — JSON Merge Patch

```http
PATCH /standing-orders/so_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11
Content-Type: application/merge-patch+json
```

**Suspending the arrangement:**

```json
{ "status": "Suspended" }
```

**Amending the amount and adding a supplementary key:**

```json
{
  "amount": "2550.00",
  "supplementaryData": {
    "leaseId": "L-2025-4B-001",
    "amendmentReason": "Annual rent increase"
  }
}
```

Per RFC 7396, omitted fields are unchanged; explicit `null` deletes a field; arrays are replaced wholesale.

### 6.10 `TransactionSearchCriteria` and `TransactionSearchResult`

Search criteria:

```json
{
  "accountId": "12345-DDA",
  "status": "POSTED",
  "dateRange": {
    "from": "2025-04-01",
    "to": "2025-04-30"
  },
  "page": 1,
  "limit": 50
}
```

Result:

```json
{
  "transactions": [
    {
      "id": "le_aa11",
      "accountId": "12345-DDA",
      "externalId": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
      "transactionCode": "520",
      "description": "Payment for Invoice 987",
      "direction": "DEBIT",
      "postingMode": "HARD_POST",
      "currency": "USD",
      "amount": "1500.00",
      "status": "POSTED",
      "creationDate": "2025-04-23",
      "effectiveDate": "2025-04-23"
    },
    {
      "id": "le_bb22",
      "accountId": "12346-SAV",
      "externalId": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8",
      "transactionCode": "120",
      "description": "Payment for Invoice 987",
      "direction": "CREDIT",
      "postingMode": "HARD_POST",
      "currency": "USD",
      "amount": "1500.00",
      "status": "POSTED",
      "creationDate": "2025-04-23",
      "effectiveDate": "2025-04-23"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 2
  }
}
```

**Note:** `AccountTransaction` is the **per-leg** projection of a posted transaction — a single transfer surfaces as two entries (one debit, one credit) because each leg posts to a different account. Both entries share the originating `externalId` for trace correlation.

### 6.11 Schemas defined but not reachable through paths

These exist in `components.schemas` but no operations consume them in the current preview:

- **`CancelTransferRequest`** — `{ reason, supplementaryData }`. Awaits a transfer-cancellation controller endpoint.
- **`TransactionReversalRequest`** — `{ traceId, reasonCode, supplementaryData }`. `reasonCode` is documented as mapping to ISO 20022 `CancellationReasonInformation` (`camt.056`). Awaits a transaction-reversal controller endpoint.
- **`StopRequest`** — `{ traceId, target { accountId | transferId | check { … } }, reason, effectiveDate, expirationDate, supplementaryData }`. Targets are mutually exclusive — exactly one of `accountId`, `transferId`, or `check`.
- **`Stop`** — full stop record with `stopId`, `status.statusName`, `createdDate`, `lastModifiedDate`, plus the request body.
- **`RemoveStopRequest`** — `{ reason, supplementaryData }`. Awaits a stop-removal endpoint.
- **`UnstructuredBeneficiary`** — `{ name, accountNumber, routingNumber, bankAddress }`. Modeled for ad-hoc external beneficiaries (e.g., off-network wire targets) but not currently referenced by `TransferLeg` or `StandingOrderRequest.to`.

For an example of the stop payment shape (illustrative — no path to invoke):

```json
{
  "traceId": "stop-123e4567-e89b-12d3-a456-426614174000",
  "target": {
    "check": {
      "checkNumber": "1024",
      "payee": "ACME Corp",
      "amount": "500.00"
    }
  },
  "reason": "Lost check",
  "effectiveDate": "2025-01-01"
}
```

---

## 7. Cross-domain references

| Direction | Target | Mechanism | Notes |
|---|---|---|---|
| Money Movement → Account | Account API | `accountId` on every `from`/`to`/`accountId` field | All money movement operates against canonical Account IDs |
| Money Movement ← Account | Account API | `StandingOrderReference` on `GET /accounts/{accountId}/standing-orders` | Account projects MM standing orders; full record fetched here |
| Money Movement → Transactions on account | (within MM) | `POST /transactions/search` with `accountId` filter | Per-leg history view |
| Money Movement ← Loan | Loan API | Loan-side operations may settle via Money Movement instructions (loan disbursement, payment posting) | Cross-domain integration; not yet formalized in the spec |

---

## 8. Open items and iteration candidates

- **Behavioral actions advertised but not declared.** The `info.description` promises "reversal, cancellation, and stop/unstop." `CancelTransferRequest`, `TransactionReversalRequest`, `StopRequest`, `Stop`, `RemoveStopRequest` are all defined as schemas but no paths invoke them. Likely additions: `POST /transfers/{transferId}/cancel`, `POST /transactions/{transactionId}/reverse`, `POST /stops`, `GET /stops/{stopId}`, `DELETE /stops/{stopId}`. These are controller-style operations per the REST design rulebook (§ "POST must be used to execute controllers"); deletion-of-stop arguably maps better to DELETE, but with a `RemoveStopRequest` body it suggests a controller.
- **`Stop` schema uses inconsistent enum style.** `Stop.status.statusName` is a YAML `enum` (`PENDING | ACTIVE | EXPIRED | CANCELLED | COMPLETED`), unlike the externalized-string convention used elsewhere. When the stop endpoints are wired, this should be reconciled with the suite-wide approach.
- **Two `TransactionStatus` value sets in play.** Money-movement instructions use `PENDING / POSTED / COMPLETED / FAILED / CANCELLED`; standing-order arrangements use `Pending / Active / Suspended / Cancelled`. The split is meaningful (one is per-instruction, the other is per-arrangement) but both are typed as `TransactionStatus` from `commons.yaml`. Likely a candidate for splitting into `TransactionStatus` and a dedicated `ArrangementStatus` (or `StandingOrderStatus`) in commons during the reference-types pass.
- **Local `AccountReference` in MM vs `commons.AccountReference` in commons.** This spec defines its own `AccountReference` (`accountId`, `accountNumber`, `accountType`) in `components.schemas` and explicitly comments it as "candidate to move to commons like partyReference". Meanwhile `commons.yaml` has a different `AccountReference` (`id`, `type`, `number`) used by the Account and Party APIs. The two schemas overlap in intent but diverge in field names (`accountId` vs `id`, `accountType` vs `type`, `accountNumber` vs `number`). Reconciliation is part of the planned reference-types refactoring pass.
- **`UnstructuredBeneficiary` is defined but unused.** Modeled for ad-hoc external beneficiaries (off-network wires, paper drafts) but not referenced by `TransferLeg` or `StandingOrderRequest.to`. Future use would involve making `to` polymorphic between an `AccountReference` (internal) and an `UnstructuredBeneficiary` (external).
- **`TransferRequest` PATCH is missing.** Transfers can be cancelled (when the cancel endpoint ships) but cannot be amended in flight. Whether amendment in flight is even meaningful for one-time payments is a design question; the answer for most US payment rails is "no, cancel and re-issue". Worth confirming this is intentional.
- **PATCH on standing order references the full `StandingOrder` schema.** This **does** follow the suite-wide rule (PATCH uses the full entity schema, not the Request schema, per JSON Merge Patch RFC 7396) — consistent with the loan API decision and a contrast with the Party API's current deviation.
- **Idempotency is not enforced on lifecycle controller actions** (cancel, reverse, stop) — once those endpoints are wired, idempotency should be applied to keep them aligned with the create operations. The cancel/reverse/stop bodies already include `traceId` fields, suggesting this was the intent.
- **`feesAmount` on `TransferRequest` is commented out.** A first-class fee field was sketched but disabled. For now, fees are modeled either as separate transactions or via `supplementaryData`. Worth deciding canonical placement.
- **No filter for `transactionCode` on `TransactionSearchCriteria`.** Searching by GL classification would be a common analytic need; the criteria schema covers `accountId`, `accountType`, `accountNumber`, `status`, `dateEq`, `dateRange` only.
- **Pagination on `TransactionSearchCriteria`** is via inheritance from `commons.PaginationRequest`. Worth verifying this schema exists in commons (the related `Pagination` response schema is defined; the request side may need to be added or aligned).
