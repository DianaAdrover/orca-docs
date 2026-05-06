# Money Movement — FCO Integration

> **Canonical spec:** `ORCA-spec/money-movement.md`
> **Mapping workbook:** `ORCA_MoneyMov_FCO.xlsx` (working copy)
> **FCO services used today:** `xferservice` (Add Transfer — TMS and PRM paths) · `transactionservice` (Add Transaction) · `accttranservice` (Get Account Transaction History)
> **FCO services not yet wired:** Add Debit / Add Credit (Withdrawals / Deposits)
> **Status:** WIP — Transfers, Transactions, and Standing Orders mapped; Withdrawals and Deposits pending workbook coverage; lifecycle and behavioral actions not declared in canonical preview

---

## 1. Overview

The ORCA Money Movement API is the canonical surface for moving funds in and out of, and between, accounts at a US financial institution. It covers five resource families — **Transfers**, **Transactions**, **Withdrawals**, **Deposits**, and **Standing Orders** — with shapes and lifecycle borrowed from ISO 20022. This document describes how the canonical surface is realized on top of Fiserv Premier v11.0 via Banking Hub.

Design decisions that belong to the canonical surface (async-202 lifecycle, idempotency via `idempotencyId`, `OneLegCommonFields` mixin shared by Withdrawals and Deposits, balanced N-leg journals on Transactions) are covered in the canonical spec and are not repeated here. What this document covers:

- How Premier structures money movement, and how the canonical resource families map to Premier's services.
- FCO-specific constraints and translations the canonical spec does not describe (TMS vs PRM routing, the `XferType × AcctType` matrix, the `OvrdAutoAckInd` semantic difference between Transfer and Transaction).
- The current coverage of each tag, with pointers to the per-tag documentation.
- What is not yet mapped, and what is not available against Premier (§7).

Suite-wide conventions — composite `{AcctId}-{AcctType}` keys, `supplementaryData` path convention, USD-only / `ISO4217-Alpha`, error handling, date formats — live in the [FCO integration overview](../overview.md) §4 and are only cross-referenced here.

---

## 2. Principal characteristics (FCO-specific)

### 2.1 Canonical async-202 lifecycle, applied over a synchronous core

The canonical ORCA Money Movement contract is **asynchronous**: every create operation returns `202 Accepted` with an initial `status`, the caller polls the by-id retrieval endpoint, and the resource transitions through `PENDING → POSTED → COMPLETED` (or terminal `FAILED` / `CANCELLED`). Idempotency on retries is handled via the `idempotencyId` header. This is the canonical contract the integration must respect.

Premier's Banking Hub, in contrast, returns operationally synchronously:

- `XferAdd` (immediate / TMS path) memo-posts in real time and queues a TMS batch entry for nightly settlement; the response confirms acceptance.
- `Add Transaction` returns `transactionStatusRec.code = Valid` (validated, posting may still be queued) or `Posted` (fully posted).
- `XferAdd` (recurring / PRM path) creates the schedule and returns the `XferId`.

The canonical 202 envelope wraps the Premier response. The `status` field reflects what Premier reported at the moment of the call — typically `COMPLETED` (fully posted) or `PENDING` (validated and queued for batch). There is no FCO operation that exposes per-instruction lifecycle progression after the initial response.

**The canonical polling loop is unreachable against this implementation.** The retrieval endpoints that the canonical lifecycle depends on (`GET /transfers/{transferId}`, `GET /standing-orders/{id}`, etc.) cannot be served by Premier through the FCO services in scope — see §2.6. Callers should treat the initial 202 status as the final observable status for the instruction; polling will not return updated information. This is a structural canonical-FCO mismatch documented as an open item in §7.

### 2.2 Five resource families, three FCO services

Canonical ORCA has five tags. Fiserv Premier has three FCO services that back them today, not five — two services (`xferservice`, `transactionservice`) each cover multiple canonical resources via discriminator fields rather than separate endpoints.

| Canonical tag | Canonical scope | FCO service | FCO operation | Discriminator |
|---|---|---|---|---|
| **Transfers** | One-time, two-leg account-to-account | `xferservice` | `XferAdd` | `XferInfo.ExpediteInd = true` |
| **StandingOrders** | Recurring, two-leg arrangement | `xferservice` | `XferAdd` | `XferInfo.ExpediteInd = false` + `XferInfo.RecurModel` populated |
| **Transactions** (create) | Multi-entry balanced journal | `transactionservice` | `Add Transaction` | — |
| **Transactions** (search) | Account-scoped history | `accttranservice` | `Get Account Transaction History` | `AcctType` selects spec variant |
| **Withdrawals** | One-leg debit (cash out) | `trnservice` | `Add Debit` (PDF available) | — |
| **Deposits** | One-leg credit (cash in) | `trnservice` | `Add Credit` (PDF available) | — |

The same `xferservice` Banking Hub URL serves both the immediate (TMS) and recurring (PRM) paths — the path is selected entirely by `ExpediteInd` and the presence or absence of `RecurModel`. ORCA reflects this split in the canonical surface as two separate tags and resource families, but the FCO call is structurally identical.

### 2.3 TMS vs PRM — the routing split inside Premier

The `xferservice` URL (`POST /xferservice/payments/transfers`) routes to one of two Premier subsystems based on `ExpediteInd`:

```mermaid
flowchart TB
    ORCA["ORCA caller"]
    XS["xferservice<br/>POST /xferservice/payments/transfers"]
    TMS["TMS — Transaction Management System<br/>Immediate posting (memo + nightly batch)"]
    PRM["PRM — Premier Recurring Module<br/>Schedule creation + cyclical execution"]

    ORCA -->|"POST /transfers<br/>(Transfers tag)"| XS
    ORCA -->|"POST /standing-orders<br/>(StandingOrders tag)"| XS

    XS -->|"ExpediteInd = true<br/>RecurModel absent"| TMS
    XS -->|"ExpediteInd = false / absent<br/>RecurModel populated"| PRM

    classDef svc fill:#fff7e6,stroke:#b87900,color:#000;
    classDef sub fill:#f3f3f3,stroke:#666,color:#000;
    class XS svc;
    class TMS,PRM sub;
```

**TMS** (Transaction Management System) handles immediate transfers. The request memo-posts to both accounts in real time so balances reflect immediately. A TMS batch entry is queued for nightly processing to finalize settlement. If memo posting fails, the nightly batch updates account balances as fallback.

**PRM** (Premier Recurring Module) handles recurring schedules. The request creates a persistent record keyed by `XferKeys.XferId` that auto-generates independent payment executions on cadence. Each execution at runtime behaves like an immediate transfer at that moment.

Three observable consequences for the caller:

1. **Mutually exclusive routing.** `ExpediteInd = true` with `RecurModel` populated is a conflict. Adapter rejects with `422` before the `xferservice` call.
2. **Different account-type constraints per path.** Recurring (PRM) restricts the source `AcctType` to `DDA | SDA | CDA` only. Immediate (TMS) allows the full set (`DDA | SDA | CDA | LOAN | DDL | GLA | SDB`) per the matrix in §2.5.
3. **Different response shapes.** Immediate `XferAdd` returns no instruction-level identifier. Recurring `XferAdd` returns `XferKeys.XferId` (the PRM addenda number, the schedule arrangement identifier). Per-execution PRM postings are not surfaced through `xferservice` — they appear in `accttranservice` only.

### 2.4 `OvrdAutoAckInd` — same field name, different semantics across endpoints

`OvrdAutoAckInd` is a boolean field on every FCO write operation, optional in the request schema (`Required: false`). FCO does not document a default-when-absent value at the spec level. The field is exposed on the canonical surface through `supplementaryData.ovrdAutoAckInd` and passed through to FCO; the integration does not pick a side.

What matters for the caller is that **the semantics of `true` differ between the Transfer endpoint and the Add Transaction endpoint**:

| Endpoint | `true` means | `false` means |
|---|---|---|
| **Transfer** (`XferAdd`, immediate or recurring) | Premier auto-acknowledges **overridable warnings** (e.g., balance overrides) and surfaces them in `Status` with `OvrdExceptionInd = true`. The transfer / schedule proceeds. | Premier returns all exceptions including non-fatal warnings and blocks processing until the caller resubmits with explicit overrides. |
| **Add Transaction** | Premier posts the transaction **without validation**, including no duplicate-detection check (per the Add Transaction FCO spec: when `OvrdAutoAckInd = true` and `isValidateOnly = false`, transaction entries are posted without validation). | Premier validates entries (business rules, duplicate detection) before posting. |

Two things to take away:

- On Transfer, `true` is an "auto-acknowledge warnings" flag; on Add Transaction, `true` is a "skip validation" flag. Same field name, different operational meaning.
- A caller automating flows across both tags should not assume that whichever value works for one is appropriate for the other. The choice belongs to the caller, with full awareness of the FCO semantics on each endpoint.

The integration documents these semantics; it does not issue ORCA-level recommendations on which value to send. **`Not applicable for GLA accounts`** is documented at the FCO spec level for both endpoints — the field has no effect when the source or target is a GL account.

### 2.5 `XferInfo.TransferType` — FCO-required, no canonical equivalent

`XferInfo.TransferType` is a Premier-specific enum that selects the business purpose of the transfer and constrains valid source/destination account types. Premier strictly enforces the matrix; sending an incompatible combination returns a validation error at posting time. The field is **required** by FCO on every `XferAdd` call.

Canonical ORCA `TransferRequest` and `StandingOrderRequest` have **no `transferType` field** — neither in the schema body nor as a query parameter. The caller supplies the value through `supplementaryData.transferType`. The integration passes it through to `XferInfo.TransferType` unchanged. Whether the caller derives the right value from their own context (the channel, the workflow, the source/destination account types) is outside the scope of this integration.

The full `TransferType` matrix Premier accepts:

| `TransferType` | Allowed source `AcctType` | Allowed destination `AcctType` | Use case |
|---|---|---|---|
| `FundsTransfer` | `DDA`, `SDA`, `CDA`, `GLA` | `DDA`, `SDA`, `CDA`, `GLA`, `SDB`, `LOAN` (from `GLA` only) | Internal book transfer between deposit accounts; consumer self-service |
| `RegularPayment` | `DDA`, `SDA` | `LOAN`, `DDL` | Loan payment applied per amortization schedule |
| `PrincipalPayment` | `DDA`, `SDA` | `LOAN`, `DDL` | Loan payment applied to principal only |
| `InterestPayment` | `DDA`, `SDA` | `LOAN`, `DDL` | Loan payment applied to interest only |
| `EscrowPayment` | `DDA`, `SDA` | `LOAN` | Credit to the escrow sub-account on the loan |
| `LoanAdvance` | `LOAN` (drawdown), `DDL` | `DDA`, `SDA`, `LOAN` (from `LOAN`); `DDA`, `SDA` (from `DDL`) | Draw funds from a credit line or DDL |

The recurring path (PRM) supports the same matrix with the additional source-type restriction noted in §2.3 (PRM source must be `DDA | SDA | CDA`).

### 2.6 No FCO Get-by-id, and FCO returns no transaction-instruction identifier

A platform reality that shapes the entire domain. Three independent observations, all confirmed in the workbook and Banking Hub PDFs in scope:

**1. None of the three FCO services exposes Get-by-id.**

- `xferservice` — Add only. No `GetTransfer`, no `GetStandingOrder`. The recurring path returns `XferId` on creation, but no FCO operation reads a schedule back through this service.
- `transactionservice` — Add only. No `GetTransaction`.
- `accttranservice` — search only. The history endpoint returns transactions for an **account**, not by transaction ID.

**2. None of the three FCO POST operations returns a transaction-instruction identifier.** Standing Order is the partial exception — it returns `XferId`, which is the schedule **arrangement** identifier (not a transaction id):

| FCO operation | Returns | Canonical impact |
|---|---|---|
| `XferAdd` (immediate / TMS) | `XferStatusRec.XferKeys.AcctKeys` (source account only) | No identifier available for `Transfer.transferId`. |
| `XferAdd` (recurring / PRM) | `XferKeys.XferId` (PRM addenda number — the schedule arrangement id) | Maps directly to `StandingOrder.id` — the canonical resource is the arrangement, so this is sufficient. |
| `Add Transaction` | `receipt[].id` per entry; `transactionStatusRec.effectiveDateTime`. No transaction-level id. | No identifier available for `Transaction.transactionId`. Per-entry receipt ids surface through `supplementaryData.fco.receipts[]`. |

**3. `AcctTrnIdent` returned by the search is not a usable lookup key.**

The FCO spec is explicit: *"For memo posted transactions this is a record key. Premier does not provide a unique transaction identifier for posted transactions. Transaction posting date and occurrence will be returned as transaction identifier. The `AcctTrnIdent` value cannot be used to look up transactions in Premier Navigator/User Interface."* The value is opaque and tied to date+occurrence; it cannot be passed back to any FCO endpoint to retrieve a single transaction.

**Consequences for the canonical contract.** Canonical `Transfer.transferId` and `Transaction.transactionId` are response fields that the integration cannot populate from any FCO data, and ORCA (being stateless and identifier-free) does not synthesize values to fill them. Callers that depend on these identifiers for tracking, audit cross-reference, or lifecycle management will find them absent or non-actionable. Real traceback to a posted transfer requires a Transaction History inquiry by source account + posting date — and even there, the row is identified opaquely. This is documented as an open item in §7.5.

For Standing Orders, `StandingOrder.id` *is* meaningfully populated from `XferKeys.XferId`, because the canonical resource is the arrangement (which Premier does identify) rather than a per-execution transaction (which Premier does not).

### 2.7 `postingMode` translation — uniform rejection of `MEMO_POST`

Canonical `postingMode` enum: `HARD_POST | VALIDATE_ONLY | MEMO_POST`. Across all three POST tabs:

| `postingMode` | Transfer / Transaction | Standing Order |
|---|---|---|
| `HARD_POST` | `IsValidateOnly = false` (validate + post) | n/a — no `IsValidateOnly` field in recurring `XferAdd`; schedule creation always proceeds to validation+create |
| `VALIDATE_ONLY` | `IsValidateOnly = true` (validate, do not post; no TMS / no journal entry) | n/a — same |
| `MEMO_POST` | **422** — Premier `IsValidateOnly` is binary, no memo-only mode | **422** — `postingMode` is not part of `StandingOrderRequest` at all |
| absent | per ORCA spec, defaults to `HARD_POST` | n/a |

`MEMO_POST` is never silently downgraded to `HARD_POST` — that would change the caller's intended semantics. Standing Orders reject any caller-supplied `postingMode` outright with 422 (the canonical `StandingOrderRequest` has no `postingMode` field; if a caller smuggles one in via `supplementaryData`, it is rejected).

### 2.8 Transaction-search has no server-side date filter

Premier's `Get Account Transaction History` accepts an account selector (`AcctTrnSel.AcctKeys`) and a posting-type filter (`TrnPostType`) — but **no date range**. ORCA's `TransactionSearchCriteria.dateRange` cannot be passed through.

The endpoint returns all available transactions for the account, subject to Premier's retention window (FI-configured, typically 90–365 days for posted transactions). Three options for the integration:

1. **Client-side filtering after pagination** — fetch all pages, filter by `effectiveDate` / `PostedDt` before returning to the canonical caller. Expensive for large accounts.
2. **Pass-through with caller filtering** — return all transactions and let the canonical caller filter. Simpler but pushes work to the caller.
3. **Reject `dateRange` with 422** — explicit "feature not supported" response.

A product decision is pending. Documented in §7 and inside [`transactions.md`](./transactions.md).

### 2.9 Pagination model mismatch

Canonical pagination uses `page` / `limit` semantics. Premier's `accttranservice` uses **cursor-based** pagination:

- First request: omit `RecCtrlIn.Cursor` entirely (FCO spec: *"Initial request should not have a Cursor field provided"*).
- Subsequent pages: pass the cursor returned in `RecCtrlOut.Cursor` from the prior response.
- Hard limit: max **250 posted transactions** per response (Premier-imposed, not configurable).
- Memo-posted transactions are **not** cursor-paginated — they all return in a single response.

When the canonical caller passes `page > 1`, the cursor from the prior response is what feeds the next FCO call. The cursor surfaces as ORCA `pagination.nextCursor` in the response (canonical-side change required if not already present).

### 2.10 Date format inconsistency — concentrated in this domain

Most date fields use `yyyy-mm-dd` (date) or `yyyy-MM-ddTHH:mm:ss.SSS` (datetime). The known exception lives in this domain:

- **`XferInfo.RecurModel.RecurRule[].RecurEndDate`** uses **`mm/dd/yyyy`**.

Adapter normalization: when the canonical schedule provides `dates["EndDate"] = "2030-03-31"`, the FCO call sends `"03/31/2030"`. This is the only field in the workbook with this format; all other recurring-schedule dates (`RecurStartDate`, `EffDt`, `CreateDt`) are ISO 8601.

---

## 3. Money movement resource cluster

```mermaid
flowchart TB
    subgraph ORCA["ORCA Money Movement domain — canonical"]
        T["/transfers<br/>Transfer<br/><i>two-leg, immediate</i>"]
        SO["/standing-orders<br/>StandingOrder<br/><i>recurring arrangement</i>"]
        TX["/transactions<br/>Transaction<br/><i>balanced N-leg journal</i>"]
        TS["/transactions/search<br/>TransactionSearchResult<br/><i>account-scoped history</i>"]
        W["/withdrawals<br/>Withdrawal<br/><i>one-leg debit</i><br/><i>pending</i>"]
        D["/deposits<br/>Deposit<br/><i>one-leg credit</i><br/><i>pending</i>"]
    end

    subgraph PREM["Fiserv Premier — FCO services"]
        XS["xferservice<br/>POST /xferservice/payments/transfers<br/>(Add only)"]
        TXS["transactionservice<br/>POST /transactionservice/payments/transactions<br/>(Add only)"]
        ATS["accttranservice<br/>POST /accttranservice/acctmgmt/acctTrn/secured<br/>(search only)"]
        TRS["trnservice<br/>Add Debit · Add Credit<br/><i>not yet wired</i>"]
    end

    T   -->|"ExpediteInd=true<br/>(TMS)"| XS
    SO  -->|"ExpediteInd=false<br/>RecurModel<br/>(PRM)"| XS
    TX  --> TXS
    TS  --> ATS
    W   -.->|"pending"| TRS
    D   -.->|"pending"| TRS

    classDef orca fill:#e8f1ff,stroke:#3b6fb6,color:#000;
    classDef pending fill:#fafafa,stroke:#999,color:#666,stroke-dasharray: 5 5;
    classDef core fill:#f3f3f3,stroke:#666,color:#000;
    classDef coreP fill:#fafafa,stroke:#999,color:#666,stroke-dasharray: 5 5;
    class T,SO,TX,TS orca;
    class W,D pending;
    class XS,TXS,ATS core;
    class TRS coreP;
```

**Reading notes:**

- Five canonical resource families collapse onto three FCO services + one (`trnservice`) that backs the two pending tags.
- `xferservice` is the only service used by **two distinct canonical tags** — Transfers (immediate) and Standing Orders (recurring) — selected by `ExpediteInd`.
- `transactionservice` and `accttranservice` are dedicated. They share the **Transactions** canonical tag (which carries both `POST /transactions` and `POST /transactions/search`), but they are independent FCO endpoints with no operational link beyond the shared tag.
- No GET-by-id on any of these services. The canonical surface still declares some GET endpoints (`/transfers/{transferId}`, `/standing-orders/{id}`) that are unreachable against Premier through these PDFs (§2.6, §7).

---

## 4. Typical use cases

Each scenario walks one tag's mapping; the per-tag pages contain the field-level detail.

**Customer mobile transfer between own accounts.** Customer moves $1,500 from checking to savings. App calls `POST /transfers` with `from.accountId = "12345-DDA"`, `to.accountId = "12346-SDA"`, `amount = "1500.00"`, `currency = "USD"`, `description = "Move to savings"`, `postingMode = HARD_POST`, and `supplementaryData.transferType = "FundsTransfer"`. Adapter sets `XferInfo.ExpediteInd = true`, sends the per-leg transaction codes (FI-configured per `from.accountType` / `to.accountType`), and submits via `xferservice` (TMS path). Premier memo-posts immediately; nightly batch finalizes. Adapter returns 202 with `status = COMPLETED`; `Transfer.transferId` is absent because FCO returns no transaction identifier on immediate `XferAdd` (see §2.6).

**Loan payment from checking.** Customer pays a $750 monthly mortgage. App calls `POST /transfers` with `from.accountId = "12345-DDA"`, `to.accountId = "1082111042-LOAN"`, `amount = "750.00"`, `description = "April mortgage payment"`, `supplementaryData.transferType = "RegularPayment"`. Adapter sends the FI-configured loan payment credit code on the `to` leg, submits via TMS. Premier applies P&I per amortization schedule. Same `transferId` situation as above.

**Recurring rent on the 1st of each month.** Customer sets up a $2,400 rent transfer to the landlord's account at the same FI. App calls `POST /standing-orders` with `from.accountId`, `to.accountId`, `amount = "2400.00"`, `schedule.frequency = "Monthly"`, `schedule.dates["StartDate"] = "2026-05-01"`, `schedule.supplementaryData.executionDay = 1`. Adapter sends `XferInfo.ExpediteInd = false`, populates `RecurModel.RecurRule[]` with `RecurType = Monthly`, `RecurInterval = 1`, `DayOfMonth = "1"`, submits via `xferservice` (PRM path). Premier returns `XferKeys.XferId` (the schedule's PRM addenda number) which becomes the canonical `StandingOrder.id` — Standing Orders are the one Money Movement resource where Premier provides a stable identifier directly usable as the canonical id.

**Service fee with two-way GL split.** Monthly service fee on a checking account, with $4 to fee-income GL and $1 to a partner-revenue-share GL. App calls `POST /transactions` with three balanced entries: one debit on the customer DDA for $5, two credits on the GL accounts for $4 and $1. Adapter sorts entries with the debit first (FCO requires the debit in index 0), fans the canonical `currency` to per-entry `currencyCode`, sends to `transactionservice`. FCO requires exactly one debit per call — multi-debit canonical requests are rejected with 422 before the FCO call. Adapter returns 202; `Transaction.transactionId` is absent (FCO returns no transaction identifier); `supplementaryData.fco.receipts[]` carries the per-entry `receipt[].id` values for audit.

**Customer-facing transaction history view.** Mobile app loads transaction history for a checking account. App calls `POST /transactions/search` with `accountId = "12345-DDA"` and pagination. Adapter calls `accttranservice` Get Account Transaction History selecting the DDA spec variant. Returns up to 250 posted transactions per page (cursor-paginated) plus all memo-posted transactions in one shot. Date range filtering is unsupported — see §2.8.

**Loan payment history with principal / interest breakdown.** Customer views payment history for a mortgage. App calls `POST /transactions/search` with `accountId = "1082111042-LOAN"`. Adapter calls `accttranservice` selecting the LOAN spec variant — the response includes per-transaction `CompositeCurAmt[]` breaking each payment into `Interest`, `Escrow`, `AddtlPrincipal`, `Fees`, `Insurance` components. Surfaced in canonical response through `AccountTransaction[].supplementaryData.compositeCurAmt[]`.

**ATM cash withdrawal.** *(Pending — Withdrawals tag mapping not yet in workbook.)* When the mapping lands, ATM driver calls `POST /withdrawals` with the customer's `accountId`, `amount`, `transactionCode` (FI-configured ATM withdrawal code), `postingMode = HARD_POST`. Adapter routes to `trnservice` Add Debit. Vault GL contra is the core's concern.

**Branch cash deposit.** *(Pending — Deposits tag mapping not yet in workbook.)* Teller scans a deposit slip with cash. Branch app calls `POST /deposits` with `accountId`, `amount`, `transactionCode`. Adapter routes to `trnservice` Add Credit.

---

## 5. Tag list

Endpoints are grouped by ORCA API **tag**, with one documentation file per tag. Detailed mappings, request/response examples, and tag-scoped open items live in the tag file.

| Tag | Path(s) | FCO service | Mapping status | Doc |
|---|---|---|---|---|
| **Transfers** | `POST /transfers` | `xferservice` (TMS path) | POST mapped; `transferId` cannot be populated (§2.6) | [`transfers.md`](./transfers.md) |
| **StandingOrders** | `POST /standing-orders` | `xferservice` (PRM path) | POST mapped; `id` populated from `XferId` | [`standing-orders.md`](./standing-orders.md) |
| **Transactions** | `POST /transactions` · `POST /transactions/search` | `transactionservice` (Add) · `accttranservice` (search) | Both mapped; `transactionId` cannot be populated on POST (§2.6) | [`transactions.md`](./transactions.md) |
| **Withdrawals** | `POST /withdrawals` | `trnservice` Add Debit (PDF available, not yet in workbook) | Mapping debt | [`withdrawals.md`](./withdrawals.md) |
| **Deposits** | `POST /deposits` | `trnservice` Add Credit (PDF available, not yet in workbook) | Mapping debt | [`deposits.md`](./deposits.md) |

**Naming rename — candidate for soon update.** The `StandingOrders` canonical tag and resource (`StandingOrderRequest`, `StandingOrder`) is a candidate to rename to `RecurTransfers` (`RecurTransferRequest`, `RecurTransfer`) in an upcoming canonical revision — the field paths, mapping logic, and PRM routing are unchanged; only the resource path and resource name shift. Implementers should treat the canonical field paths as stable and update only the route once the rename ships. The Standing Orders mapping documentation will be updated at that time.

**Workbook tab labels.** The mapping workbook uses tab labels (`POST TransactionsSearch WIP`, `POST Transaction`) whose names do not match their content; the doc files are the source of truth for what each tag covers, the workbook is the source of truth for field-level mappings, and the labels are temporary working titles.

---

## 6. Cross-domain references

| Direction | Target domain | Mechanism | Notes |
|---|---|---|---|
| MM → Account | Account (pending) | `from.accountId` / `to.accountId` / per-entry `accountId` use the canonical composite `{AcctId}-{AcctType}` | The accounts being moved against are owned by the Account domain. The MM domain does not modify account records, only their balances. |
| MM → Loan | Loan | Loan payments and advances flow through `POST /transfers` with `TransferType ∈ { RegularPayment, PrincipalPayment, InterestPayment, EscrowPayment, LoanAdvance }`; loan payment history surfaces through `POST /transactions/search` with the LOAN spec variant of `accttranservice` (returning `CompositeCurAmt[]` breakdown) | The same composite `{AcctId}-LOAN` identifies the loan on both sides. The Loan domain is the system of record for loan terms, schedule, balances; MM is the system of record for postings against it. |
| MM → Party | Party | Indirect — `from` and `to` accounts are owned by parties (via account-party relationships), but the MM payload itself does not carry party references | No direct mapping needed at this layer. |

---

## 7. Open items and iteration candidates

Domain-scoped items. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates).

### 7.1 Withdrawals and Deposits — workbook gap

`POST /withdrawals` and `POST /deposits` are declared canonical endpoints; the FCO Banking Hub `Add Debit` and `Add Credit` PDFs are available; no workbook tabs exist yet. These are the next mapping items to land. Both endpoints share the canonical `OneLegCommonFields` mixin, so a single mapping pass can produce both with mostly mirrored content.

### 7.2 No FCO Get-by-id — across the entire domain

`xferservice`, `transactionservice`, and `accttranservice` are all Add-or-search-only. None expose Get-by-id. Canonical endpoints affected:

- **`GET /transfers/{transferId}`** — declared canonical, **not supported by FCO**. Even if FCO added a get path, no `transferId` is returned by the create call (§2.6) so there would be no key to look up.
- **`GET /standing-orders/{id}`** — declared canonical, **not supported by FCO** in the project PDFs.
- **`GET /transactions/{transactionId}`** — **commented out** in the canonical preview, so not a canonical contract. FCO platform reality (no by-id retrieval) reinforces the canonical decision.

The canonical lifecycle polling pattern (`POST 202 → poll GET until terminal status`) therefore cannot be exercised against this implementation. Initial 202 status is the final observable status for each create operation.

### 7.3 No PATCH or DELETE on Standing Orders

Canonical `PATCH /standing-orders/{id}` (suspend / re-activate / amend in place) and `DELETE /standing-orders/{id}` (cancel) are declared. Neither has an FCO mapping in the project PDFs, and neither is offered by `xferservice` based on what is documented. Schedule modification and cancellation are common servicing flows; the gap is real regardless of whether a Premier-side operation exists outside the documented PDFs.

### 7.4 Lifecycle and behavioral actions — canonical schemas declared, paths absent

The canonical preview spec declares schemas for several behavioral actions but **no paths**:

- **`CancelTransferRequest`** — for cancelling an in-flight transfer. No canonical path; no FCO operation.
- **`TransactionReversalRequest`** — for reversing a posted transaction (mapped to ISO 20022 `camt.056`). No canonical path; FCO offers no documented reversal operation.
- **`StopRequest`**, **`Stop`**, **`RemoveStopRequest`** — for stop payments. No canonical paths declared. **FCO has Add Stop Item and Get Stop Item PDFs** in the project — meaning stops are an area where FCO is actually ahead of canonical. A canonical Stops tag would be a candidate addition; until it lands, the FCO Stop Item operations are unmapped.

### 7.5 Canonical-FCO contract gap on `transferId` and `transactionId`

ORCA is stateless and does not synthesize identifiers. Canonical `Transfer.transferId` and `Transaction.transactionId` are response fields the integration cannot populate from any FCO data:

- `XferAdd` (immediate) returns no transaction identifier — `XferStatusRec.XferKeys.AcctKeys` is the source account, not a transaction id.
- `Add Transaction` returns per-entry `receipt[].id` and an effective date, but no transaction-level id.

The canonical contract therefore cannot be fully satisfied for these two fields against this implementation. Callers that depend on `transferId` or `transactionId` for tracking, audit cross-reference, or lifecycle management will find them absent or non-actionable.

`Standing Order.id` is unaffected — Premier's `XferKeys.XferId` provides a meaningful arrangement identifier that maps directly.

Resolution paths are upstream (Fiserv adding identifiers to the response, or the canonical contract being relaxed to make these fields optional in this integration's profile). Neither is in scope for this iteration.

### 7.6 Transaction-search has no server-side date filter

Documented in §2.8. Three options (client-side filter / pass-through / reject with 422) need a product decision. Until then, the integration's behavior is unspecified for any caller who provides `dateRange`.

### 7.7 Pagination model mismatch

Documented in §2.9. Canonical `page` / `limit` vs. FCO cursor. The canonical surface needs `nextCursor` exposed in the pagination metadata; "jump to page N" is not feasible against a cursor backend.

### 7.8 LOAN-account Transaction History — `DrCrType` derivation

The `accttranservice` LOAN spec variant does not always return `DrCrType`. The FCO spec notes that for LOAN transactions, direction is implicit in the transaction code. Populating canonical `AccountTransaction.direction` from `TrnCode` when `DrCrType` is absent requires an FI-supplied transaction-code lookup table. Listed in the suite-wide [external mapping table inventory](../overview.md#62-external-mapping-table-inventory).

### 7.9 `OvrdAutoAckInd` — revise suite-wide overview to remove ORCA-level recommendation

The current statement in [overview §4.5](../overview.md#45-ovrdautoackind--exception-auto-acknowledgement) — "send `true` for automated flows" — is an ORCA-level recommendation that goes beyond what FCO documents. The FCO field is optional in the schema with no documented default-when-absent, and its semantics differ across endpoints (warning auto-ack on Transfer, validation bypass on Add Transaction — see §2.4). The overview should be revised to:

- Document the FCO capability and field contract (optional, boolean).
- Document the cross-endpoint semantic divergence as a platform fact.
- Remove the "send `true`" recommendation; the choice belongs to the caller with full awareness of the per-endpoint semantics.

The same revision should incorporate the divergence already documented in [`loan-collaterals.md`](../loan/loan-collaterals.md) §3.2.

### 7.10 Naming rename — `StandingOrders` → `RecurTransfers` (candidate)

The canonical `StandingOrders` tag and resource is a candidate for renaming to `RecurTransfers` in an upcoming revision. Schemas, field paths, and PRM routing are unchanged; only the resource path and resource name shift. The Standing Orders mapping documentation will be updated when the rename ships. Listed here as a forward-looking item, not as a debt.