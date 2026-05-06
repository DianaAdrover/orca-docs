# ORCA Account API

> **Spec file:** `spec/src/orca-account-api.yaml`
> **Title:** PortX ORCA Accounts and Parties APIs
> **Version:** 1.0.0-preview
> **Security:** `jwt`, `openIdConnect`
> **Tags:** `Accounts`

---

## 1. Overview

The ORCA Account API exposes the canonical surface over deposit and demand accounts held at US financial institutions. Its semantic and interaction model is scoped to the US banking domain. The stated scope covers the **account-opening, maintenance, closing, and reporting** communication flows.

In the current `1.0.0-preview`, the Account API is implemented as a **read-and-manage** surface: accounts themselves are searched, retrieved, and have their balances, holds, and standing-order references inspected. Write paths today focus on **hold management**. Account opening and closing endpoints are part of the published scope but are not yet present in the preview — they remain a candidate for a subsequent iteration.


The API depends on `commons.yaml` for all shared primitives: `Id`, `AccountId`, `AccountNumber`, `AccountType`, `AccountReference`, `Amount`, `CurrencyCode`, `Date`, `DateAndTime`, `DateAndTimeMap`, `Pagination`, `SupplementaryData`, `Description`, and the standard error response set.

---

## 2. Principal characteristics

### 2.1 Reference-first listing

List-style endpoints (`POST /accounts/search`) return arrays of the compact **`AccountReference`** projection — just `id`, `type`, `number`. Full account representations (`SimpleAccount`) are only returned on by-id retrieval. This keeps list payloads small and avoids leaking balance or status information in contexts (search, picker UIs) where it isn't needed.

### 2.2 Two-tier account representation

Two representations coexist for a single account resource:

- **`SimpleAccount`** — extends `AccountReference` with core servicing attributes: `branchId`, `name`, `type`, `ownershipType`, `identifiers`, `productId`, `currency`, `availableBalance`, `portfolioId`, `openDate`, `status`, `supplementaryData`. Returned by `GET /accounts/{accountId}`.
- **`AccountDetails`** WIP (referenced in descriptions as returned by `GET /accounts/{accountId}/detail`) — the full view including nested `accountDetails` and `accountTypeDetails` clusters, summarised balances, and summarised holds.

The lean/detailed split follows the same pattern used in the Loan API (`LoanAccount` vs `LoanAccountDetails`).

### 2.3 Balances

`GET /accounts/{accountId}/balances` returns an `AccountBalancesResult` containing an array of `Balance` buckets. Each bucket has its own `name`, `amount`, `currency`, and per-bucket `calculationDate`. The **set of returned keys depends on account type and FI capability**; unknown keys must be treated as informational. Canonical keys include both ISO 20022 codes and ORCA extensions:

| Key | ISO 20022 equivalent | Description |
|---|---|---|
| `Available` | `ITAV` / `CLAV` | Funds immediately available for withdrawal or payment |
| `Ledger` | `CLBD` | Book balance including all posted entries |
| `Current` | `PRCD` | Balance at close of previous business day |
| `PendingDebit` | — | Authorized debits not yet posted |
| `PendingCredit` | — | Credits received but not yet posted |
| `Hold` | — | Total under active holds |
| `Minimum` | — | Required minimum per agreement |
| `Float` | — | Deposited items not yet collected |

### 2.4 Holds — first-class resource with server-managed lifecycle

Holds are the **only write-capable resource** in the current preview. Design highlights:

- **System-managed fields** (`id`, `status`, `dates.HoldDate`) are absent from `HoldRequest` and only appear in responses. The `Hold` schema extends `HoldRequest` via `allOf` to inject them.
- **`externalId`** is the preferred way to link a hold back to its upstream trigger (check number, ACH trace, court order reference). This keeps the canonical model navigable; `supplementaryData` is a fallback, not the default.
- **Client-supplied `dates.ReleaseDate`** is a hint — the core may honor, adjust, or override it based on processing rules.
- **Idempotency** is supported via the `idempotencyId` header on hold creation.
- **Externalized enumerations** for `type`, `source`, and `status` — canonical values are documented but the actual value set is supplied by institution configuration. The API contract remains stable regardless of the value set.

### 2.5 Standing Order references — cross-domain projection

`GET /accounts/{accountId}/standing-orders` returns lightweight `StandingOrderReference` projections, not full arrangements. The canonical resource lives in the **Money Movement API**; clients follow the reference's `id` through to `GET /standing-orders/{id}` for the full arrangement. This is the principal cross-domain reference pattern in the suite — a projection in one domain pointing to a canonical resource in another.

### 2.6 Externalized, keyed `dates` on the Hold schema

The Hold follows the suite-wide **`DateAndTimeMap`** pattern rather than named date fields. Keys are split between client-supplied and server-populated:

| Key | Supplied by | Description |
|---|---|---|
| `ReleaseDate` | Client (optional) | Expected release time; core may adjust |
| `HoldDate` | Server | Set on creation; never client-supplied |

This pattern scales naturally as institutions surface additional date-time keys without changing the schema shape.

>### 2.7 The account has no canonical `POST` or `PATCH` today
>
>The current preview does not include `POST /accounts` or `PATCH /accounts/>{accountId}`. The spec's description advertises opening/maintenance/closing, >but those operations are not yet present. Integrators should treat account >provisioning as out-of-band for this version.

---

## 3. Typical use cases

**Account discovery by number.** Digital channel or servicing UI receives an account number from a customer and needs to resolve it to the canonical `accountId`. `POST /accounts/search` with `{ accountType, accountNumber }` returns a list of matching `AccountReference` values. The caller picks the right one and retains the `id`.

**Real-time availability check before a payment.** Before posting a debit (a transfer, a withdrawal, an ACH origination), the client reads `GET /accounts/{accountId}/balances`, locates the `Available` bucket, checks the `calculationDate` freshness, and compares against the payment amount. For precision-sensitive flows (wire cut-off, intraday overdraft), this endpoint is preferred over the summarised balances inside `AccountDetails`.

**Regulation CC hold placement on a deposited check.** On deposit of an item subject to delayed availability, the deposit-processing workflow calls `POST /accounts/{accountId}/holds` with `type: RegulationCC`, `source: RegCC`, the deposited amount, and `dates.ReleaseDate` set to the expected next-day or second-day cut-off. The response returns the system-assigned `id` and initial `status: Active`. The hold record is reconciled later using `externalId` (the deposited check number).

**Fraud engine placing a proactive hold.** Fraud detection system fires a hold with `type: FraudHold`, `source: FraudEngine`, and `externalId` pointing to the fraud alert ID. No `ReleaseDate` is supplied — the hold stays until a case worker releases it.

**Reconciliation of active holds during end-of-day close.** `GET /accounts/{accountId}/holds?status.eq=Active` returns the currently-active holds; reconciliation compares the sum against the `Hold` balance bucket to validate the core is consistent.

**Listing a customer's scheduled payments from the account context.** A servicing agent views an account and wants to see its recurring payments. `GET /accounts/{accountId}/standing-orders?status.eq=Active` returns the lightweight references; the agent clicks through to the Money Movement API for full details of a specific arrangement.

---

## 4. Sequence: Hold placement, listing, and release

Hold lifecycle is worth a diagram because the release step is **asynchronous** and the client-supplied `ReleaseDate` is a hint, not a command. Integrators consistently miss this and implement synchronous polling that doesn't match the core's actual behavior.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant ORCA as Account API
    participant CORE as Core Banking

    Note over C,CORE: Placement
    C->>ORCA: POST /accounts/{accountId}/holds<br/>HoldRequest { type, amount, currency, dates.ReleaseDate }<br/>Header: idempotencyId
    ORCA->>CORE: Apply hold (native protocol)
    CORE-->>ORCA: holdId, HoldDate, status=Active
    ORCA-->>C: 201 Created<br/>Hold { id, status=Active, dates.HoldDate, dates.ReleaseDate }

    Note over C,CORE: Availability check during hold
    C->>ORCA: GET /accounts/{accountId}/balances
    ORCA->>CORE: Fetch balance buckets
    CORE-->>ORCA: Balances (Available reduced, Hold populated)
    ORCA-->>C: 200 AccountBalancesResult

    Note over C,CORE: Release (core-driven, async)
    CORE->>CORE: ReleaseDate reached OR core rule triggers
    CORE->>CORE: status: Active → Released

    Note over C,CORE: Client polls to observe release
    C->>ORCA: GET /accounts/{accountId}/holds?status.eq=Active
    ORCA->>CORE: List active holds
    CORE-->>ORCA: (the hold no longer appears)
    ORCA-->>C: 200 AccountHoldSearchResult { holds: [...] }
```

**Reading notes:** Steps 1–3 are synchronous. Step 7 is driven by the **core**, not the client — the client's `ReleaseDate` was a hint, and the actual transition happens when the core decides. Clients observe the release by re-listing active holds (or by inspecting the `Hold` balance bucket).

---

## 5. Endpoint list

All endpoints are tagged `Accounts` and carry the standard error responses (`400`, `403`, `404`, `409`, `422`, `5xx`). `X-Financial-Institution-Id` header is accepted on every operation.

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/accounts/search` | `searchAccounts` | Search accounts by criteria; returns `AccountReference[]` |
| GET | `/accounts/{accountId}` | `findAccountById` | Retrieve `SimpleAccount` by canonical id |
| GET | `/accounts/{accountId}/balances` | `listAccountBalances` | List balance buckets for an account |
| GET | `/accounts/{accountId}/holds` | `listAccountHolds` | Paginated list of holds; filters `status.eq`, `holdType.eq` |
| POST | `/accounts/{accountId}/holds` | `createAccountHold` | Place a hold; idempotent via `idempotencyId` |
| GET | `/accounts/{accountId}/standing-orders` | `listAccountStandingOrders` | List `StandingOrderReference` for the account; filters `status.eq`, `frequency.eq`, `nextExecutionDate.gte/lte` |

**Not yet in preview** (advertised in the `info.description` scope but no operation present):

- `POST /accounts` — account opening
- `PATCH /accounts/{accountId}` — maintenance
- `DELETE /accounts/{accountId}` or closure controller — closing
- `GET /accounts/{accountId}/detail` — referenced throughout descriptions as returning `AccountDetails`, but the operation itself is not declared in the current preview

---

## 6. Data structures and payload examples

### 6.1 `AccountReference` — the shared projection

Defined in `commons.yaml`; returned by every list endpoint on Account and by `GET /v1/parties/{id}/accounts` on the Party API.

```json
{
  "id": "12345-DDA",
  "type": "Checking",
  "number": "012345678"
}
```

### 6.2 `SimpleAccount` — the base retrieval payload

Returned by `GET /accounts/{accountId}`. Extends `AccountReference` (via `allOf`) with core servicing attributes.

```json
{
  "id": "12345-DDA",
  "type": "Checking",
  "number": "012345678",
  "branchId": "SEA_1",
  "name": "Hermes PD_CA 0002",
  "ownershipType": "SingleOwnerAccount",
  "identifiers": {
    "routingNumber": "021000021",
    "iban": "GB29NWBK60161331926819"
  },
  "productId": "PROD-CHK-STD-001",
  "currency": "USD",
  "availableBalance": "4250.00",
  "portfolioId": "RETAIL-NW",
  "openDate": "2022-04-17",
  "status": "Active",
  "supplementaryData": {
    "coreAccountSubType": "PRM",
    "rewardsProgramId": "R-917"
  }
}
```

**Field notes:**
- `identifiers` is a keyed map. Canonical keys defined: `routingNumber`, `iban`, `bban`. `additionalProperties: true` allows FI-specific extensions (e.g., `swiftBic`, `internalLedgerRef`).
- `availableBalance` on `SimpleAccount` is a convenience snapshot; for the full balance picture use `GET /accounts/{accountId}/balances`.
- `status` is externalized (string) — canonical example is `Active`.

### 6.3 `AccountSearchCriteria` — search request body

```json
{
  "accountType": "Checking",
  "accountNumber": "012345678"
}
```

Both fields are required in the current preview. Additional criteria (`branchId`, `status`, `accountName.inc`) are commented out in the spec — listed as iteration candidates but not active.

### 6.4 `AccountBalancesResult` — balance retrieval payload

```json
{
  "calculationTimestamp": "2025-06-15T08:00:00Z",
  "balances": [
    {
      "name": "Available",
      "amount": "4250.00",
      "currency": "USD",
      "calculationDate": "2025-06-15T08:00:00Z"
    },
    {
      "name": "Ledger",
      "amount": "4500.00",
      "currency": "USD",
      "calculationDate": "2025-06-15T08:00:00Z"
    },
    {
      "name": "Hold",
      "amount": "250.00",
      "currency": "USD",
      "calculationDate": "2025-06-15T08:00:00Z",
      "supplementaryData": {
        "activeHoldCount": 2
      }
    },
    {
      "name": "PendingDebit",
      "amount": "0.00",
      "currency": "USD",
      "calculationDate": "2025-06-15T08:00:00Z"
    }
  ]
}
```

**Field notes:**
- `calculationTimestamp` on the envelope is a single freshness reference assembled by ORCA.
- Individual buckets may carry their own `calculationDate` when the core reports per-bucket freshness.
- `Available = Ledger − Hold − PendingDebit + PendingCredit` is a common relationship but is **not enforced** by ORCA — the values come from the core as-is.

### 6.5 `HoldRequest` — placement payload

```json
{
  "type": "RegulationCC",
  "source": "RegCC",
  "externalId": "CHK-0042891",
  "amount": "1200.00",
  "currency": "USD",
  "dates": {
    "ReleaseDate": "2025-06-17T08:00:00Z"
  },
  "reason": "Regulation CC hold on deposited check — next-day availability applies per 12 CFR Part 229.",
  "supplementaryData": {
    "depositTicketNumber": "DT-7788",
    "tellerId": "T-41"
  }
}
```

**Required fields:** `type`, `amount`, `currency`.

**Canonical `type` values:** `RegulationCC`, `CheckHold`, `ACHHold`, `FraudHold`, `LegalHold`, `CollateralHold`, `SystemHold`, `Other`.
**Canonical `source` values:** `System`, `Teller`, `FraudEngine`, `LegalOrder`, `RegCC`, `ACHReturn`, `API`.

**Client-supplied `dates` keys:** only `ReleaseDate`. `HoldDate` is server-populated and must not be supplied.

### 6.6 `Hold` — placement response / list entry

Extends `HoldRequest` via `allOf` to inject server-managed fields.

```json
{
  "id": "5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "status": "Active",
  "type": "RegulationCC",
  "source": "RegCC",
  "externalId": "CHK-0042891",
  "amount": "1200.00",
  "currency": "USD",
  "dates": {
    "HoldDate": "2025-06-15T14:22:03Z",
    "ReleaseDate": "2025-06-17T08:00:00Z"
  },
  "reason": "Regulation CC hold on deposited check — next-day availability applies per 12 CFR Part 229.",
  "supplementaryData": {
    "depositTicketNumber": "DT-7788",
    "tellerId": "T-41"
  }
}
```

**Canonical `status` values:** `Active`, `Released`, `Expired`, `Cancelled`.

### 6.7 `AccountHoldSearchResult` — paginated listing

```json
{
  "holds": [
    {
      "id": "5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "status": "Active",
      "type": "RegulationCC",
      "source": "RegCC",
      "externalId": "CHK-0042891",
      "amount": "1200.00",
      "currency": "USD",
      "dates": {
        "HoldDate": "2025-06-15T14:22:03Z",
        "ReleaseDate": "2025-06-17T08:00:00Z"
      }
    },
    {
      "id": "7c2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
      "status": "Active",
      "type": "FraudHold",
      "source": "FraudEngine",
      "externalId": "FRD-2025-00187",
      "amount": "500.00",
      "currency": "USD",
      "dates": {
        "HoldDate": "2025-06-14T19:08:11Z"
      }
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 2
  }
}
```

Holds are ordered by `dates.HoldDate` descending.

### 6.8 `StandingOrderReference` — account-domain projection of a Money Movement resource

Returned inside `AccountStandingOrdersResult` by `GET /accounts/{accountId}/standing-orders`.

```json
{
  "id": "so_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11",
  "amount": "750.00",
  "currency": "USD",
  "status": "Active",
  "frequency": "Monthly",
  "dates": {
    "StartDate": "2025-04-01",
    "EndDate": "2030-03-31",
    "NextExecutionDate": "2025-07-01",
    "LastExecutionDate": "2025-06-01"
  }
}
```

**Cross-domain follow-through:** use the `id` in `GET /standing-orders/{id}` against the Money Movement API for the full arrangement (routing, debtor/creditor, schedule, execution history).

**Canonical `status`:** `Pending`, `Active`, `Suspended`, `Cancelled`.
**Canonical `frequency`:** `Daily`, `Weekly`, `BiWeekly`, `Monthly`, `Quarterly`, `SemiAnnually`, `Annually`.

### 6.9 Account-domain schemas not returned directly

Defined in the spec but not reachable through any declared operation in the current preview — present for future use or for documentation consumers:

- **`AccountDetails`** / **`AccountTypeDetails`** — full detail view referenced in endpoint descriptions but without a declared path.
- **`AccountSearchResult`** — carries `results` + `pagination`; the search endpoint currently returns a bare `AccountReference[]` instead. Candidate for alignment in a subsequent iteration.
- **`AccountSearchBody`** (`oneOf` of `AccountSearchCriteria` and `CursorRequest`) — not wired to the search request body yet.
- **`AccountStatuses` / `StatusWithDate`** — historical status list with timestamps; not currently returned by any operation.

---

## 7. Cross-domain references

| Direction | Target | Mechanism | Notes |
|---|---|---|---|
| Account → Party | Party API | Account ownership (via `ownershipType`; party IDs) | Expected to be formalized when account opening ships |
| Account → Money Movement | Money Movement API | `StandingOrderReference.id` | Canonical standing order lives in Money Movement |
| Account ← Money Movement | Account API | `accountId` on every transfer, deposit, withdrawal, standing order | MM operates against Account's canonical IDs |
| Account ← Loan | Loan API | `DepositAccountCollateral.accountNumber` pledges an account | CD pledges, savings holds, cash collateral |
| Account ← Document | Document API | `Linkage { resourceType: "account", resourceId }` | Account agreements, signature cards, disclosures |
| Account ← Party | Party API | `GET /v1/parties/{id}/accounts` returns `AccountReference[]` | Party-to-account navigation |

---

## 8. Open items and iteration candidates

Documented here for consumers of the knowledge base so expectations are calibrated to the current preview.

- **Account opening / maintenance / closing** — advertised in scope; not present in the preview.
- **`GET /accounts/{accountId}/detail`** — referenced by description in `balances` and `holds` endpoints; no operation declared.
- **Unused schemas** (`AccountSearchResult`, `AccountSearchBody`, `AccountDetails`, `AccountStatuses`, `StatusWithDate`) — defined but unreferenced in the current path set.
- **`AccountReference` promotion** — currently defined in `commons.yaml` with the minimal triplet (`id`, `type`, `number`); Money Movement API has its own (richer) `AccountReference` variant with `accountType` — planned for reconciliation in the reference-type refactoring pass.
- **Search criteria extension** — `branchId`, `status`, `accountName.inc` are commented out in `AccountSearchCriteria`; activation is an iteration candidate.
- **Party / Relationships tags** — declared but with no operations wired up; either remove or populate in a follow-up.
