# PortX ORCA — Fiserv Premier (FCO) Integration Overview

> **Target core:** Fiserv Premier v11.0 (via Banking Hub REST facade)
> **ORCA version:** `1.0.0-preview` (per-domain specs aligned)
> **Mapping workbooks:** `ORCA_Lending_FCO.xlsx`, `ORCA_Party_FCO.xlsx`, `ORCA_MoneyMov_FCO.xlsx`
> **Status:** Lending mature · Party partial · Money Movement WIP · Account pending
> **Contact:** `orca@portx.io`

---

## 1. What this documentation covers

This section of the ORCA docs describes how the canonical ORCA APIs are realized on top of **FCO Premier**, a core banking platform for community and mid-market US financial institutions. Premier exposes its operational surface through the **Banking Hub** REST facade. Throughout this documentation the term **FCO** (Fiserv Communication Open) is used as shorthand for "Premier via Banking Hub" — it is the integration target, not a protocol the caller ever sees directly.

The audience is threefold:

- **Integration developers** consuming ORCA against an FI that runs on Premier.
- **Marketing and sales teams** positioning ORCA's Premier coverage to prospects already on the FCO Premier stack.
- **Onboarding customers** under NDA who need a field-level view of which of their Premier fields pass through ORCA canonically.

The generic ORCA API specifications — resource model, endpoint list, payload shapes — are documented in `ORCA-spec/`. This document is the **implementation** layer: what the canonical surface looks like when it sits in front of Premier. Where a design decision exists only because of Premier's shape (`AcctType` discriminator, `supplementaryData` passthrough, `OvrdAutoAckInd`), it is documented here. Design decisions that belong to the canonical ORCA surface are not repeated.

The integration documents form a tree that mirrors the canonical ORCA spec tree but adds a leaf layer:

```
Top (FCO integration overview)
  └── Domain (Loan / Party / Money Movement / …)
        └── Endpoint (POST Loan / GET Person / POST Transfer / …)
              └── Field-by-field mapping, enum translations, debts
```

Companion mapping spreadsheets carry the exhaustive per-field tables. This documentation tree is the readable surface that explains and interprets them.

---

## 2. Architecture

ORCA is a canonical surface; FCO is the integration target. The connector translates between ORCA's canonical resources and Premier's FCO-shaped operations over Banking Hub.

```mermaid
flowchart TB
  subgraph CH["Client / Channel layer"]
    C["Digital banking, LOS,<br/>branch, partner integrators"]
  end
  subgraph CONNECTOR ["ORCA Connector"]
    subgraph ORCA["ORCA API Suite - canonical surface"]
      direction TB
      LN["Loan API"]
      PRT["Party API"]
      MM["Money Movement API"]
      ACC["Account API<br/><i>pending</i>"]
    end
    subgraph WRAP["FCO — adapter layer"]
      direction TB
      TENANT["Tenant resolution<br/>(X-Financial-Institution-Id)"]
      MAP["Field mapping +<br/>enum translation"]
    end
  end
  subgraph PREM["Fiserv Premier v11.0"]
    BH["Banking Hub<br/>(REST / JSON facade)"]
    ESF["ESF<br/>Entity Services"]
    TMS["TMS<br/>Transaction Mgmt Sys<br/>(immediate)"]
    PRM["PRM<br/>Premier Recurring Module<br/>(scheduled)"]
  end
  C --> ORCA
  ORCA --> WRAP
  WRAP --> BH
  BH --> ESF
  BH --> TMS
  BH --> PRM

  classDef orca fill:#e8f1ff,stroke:#3b6fb6,color:#000;
  classDef wrap fill:#fff7e6,stroke:#b87900,color:#000;
  classDef core fill:#f3f3f3,stroke:#666,color:#000;
  class LN,PRT,MM,ACC orca;
  class TENANT,MAP wrap;
  class BH,ESF,TMS,PRM core;
```

**Reading notes:**

- Premier is segmented internally: **TMS** handles immediate postings, **PRM** handles recurring / scheduled arrangements, **ESF** handles entity-level maintenance (parties, accounts, collateral). The routing between these is documented by the FCO mapping workbooks (notably the immediate vs. recurring transfer variants) and drives several Money Movement design decisions (see §5 and the Money Movement domain doc).
- Banking Hub is the only FCO entry point used by this integration.

---

## 3. Domain coverage

| ORCA Domain | Covered endpoints | Not yet mapped | Integration status |
|---|---|---|---|
| **Loan** | POST / GET / PATCH `/loans`; POST / GET / PATCH `/collaterals`; POST `/loan-collaterals`; POST `/escrows`; GET / PATCH `/loan-parties` | By-criteria searches (`byBorrower`, `byAccountNumber`), loan transactions, volatile subresources (balances, schedule). Escrow GET / PATCH not supported by FCO `escrowservice`. Loan-collateral GET / PATCH / DELETE / search not supported by FCO `acctcollateralrelservice`. Loan-parties incremental POST not supported by FCO `partyacctrelservice` (only Get / Update). | **Mature** |
| **Party** | GET `/persons/{id}`, GET `/organizations/{id}` | POST / PATCH `/persons`, POST / PATCH `/organizations`, POST `/parties/search`, GET `/parties/{id}/accounts`, GET `/parties/{id}/parties` | **Partial — read-only** |
| **Money Movement** | POST `/transfers` (immediate, Variant 1), POST `/standing-orders` (recurring, Variant 2), POST `/transactions/search` | GET `/transfers/{id}`, GET / PATCH / DELETE `/standing-orders/{id}`, POST `/withdrawals`, POST `/deposits`, POST `/transactions` (balanced N-leg), all behavioral actions (reverse, cancel, stop / unstop) | **WIP** |
| **Account** | — | Entire spec (search, get, balances, holds, standing-order references) | **Pending** |
| **Document** | — | — | **Out of scope for this implementation** |

Coverage is additive — each iteration promotes endpoints up the maturity ladder (WIP → partial → mature). The debts inventory in §6 lists the individual gaps by endpoint.

---

## 4. Cross-cutting conventions

Every FCO-mapped endpoint inherits the conventions below. They are documented once here and referenced from each domain / endpoint page rather than repeated.

### 4.1 Multitenancy — `X-Financial-Institution-Id`

The `X-Financial-Institution-Id` header is defined in ORCA's shared `commons.yaml` (parameter `FinancialInstitutionIdHeader`) and is accepted on every read and write operation across the suite. It carries the tenant identity and is the control that scopes an ORCA call to a specific FI on the underlying core.

In the FCO implementation the header identifies which Premier tenant the call is directed to and — for fields whose value sets are installed per FI (see §4.7) — which set of configured enumerations applies. The header is the only tenant discriminator on the wire; it is not inferred from the JWT subject or from network context.

### 4.2 Composite account keys — `{AcctId}-{AcctType}`

Premier identifies accounts with a compound key:

```
AcctKeys = { AcctId, AcctType }
```

where `AcctType ∈ { DDA, SDA, CDA, LOAN, DDL, GLA, SDB }` scopes the `AcctId`. The same `AcctId` value can legitimately exist across two different types.

ORCA flattens this into a single canonical `id`:

```
{AcctId}-{AcctType}         →    "1081077924-DDA"    (checking)
                                  "1082111042-LOAN"   (loan)
                                  "9822220001-GLA"    (GL account)
```

The composite is **split on the last hyphen** when calling Premier, and **concatenated** on the response path when returning the canonical id to ORCA. This convention is applied uniformly:

- `Loan.id`, `loanAccountId` on escrow / collateral-relationship / loan-party requests
- `from.accountId` / `to.accountId` on every Money Movement instruction
- `collateralId` uses Premier's `CollateralId` directly (single-part, no type discriminator)
- `partyId` uses Premier's `PartyId` directly (single-part)

**Important:** do not expose raw `AcctId` alone to ORCA callers — it ambiguously resolves across account types.

### 4.3 `supplementaryData` — path convention and namespace

`supplementaryData` is the canonical side-channel for fields that are too Premier-specific to promote to first-class ORCA fields. Rules:

- Paths follow the **ORCA parent component** at model level — no `premier.` or core-specific namespace prefix.
  - `supplementaryData.ovrdInd` sits at the **top level of the request body** (outside `XferInfo`, outside `LoanAcctInfo`).
  - `supplementaryData.disburse.method` sits under `EscrowAccount.supplementaryData`.
  - `loanParty[].supplementaryData.order` sits per-party, not globally.
  - `addresses[].supplementaryData.addressIdent` sits per-address, not at party level.
- Keys are **camelCase on the ORCA side**, preserving Premier's **PascalCase** field names verbatim only in narrative / mapping notes (e.g., `supplementaryData.ovrdInd` maps to Premier's `OvrdAutoAckInd`).

### 4.4 Currency — `ISO4217-Alpha` + USD-only

Every amount field on the Banking Hub wire is a compound:

```json
{
  "Amt": "10035.00",
  "CurCode": {
    "CurCodeType": "ISO4217-Alpha",
    "CurCodeValue": "USD"
  }
}
```

`CurCodeType` is always `ISO4217-Alpha` and `CurCodeValue` is always `USD`. Premier v11.0 supports USD only; per the Money Movement spreadsheet, non-USD requests are rejected with ORCA `422 Unprocessable Entity` before the Banking Hub call, because Premier returns unstructured provider errors for non-USD that do not round-trip cleanly to a canonical ORCA error.

`CurCode.CurCodeType` must accompany every `CurCode` object — omitting it causes deserialization issues in some Premier versions.

### 4.5 `OvrdAutoAckInd` — exception auto-acknowledgement

A top-level boolean flag on every Banking Hub write request, **outside** all info blocks. Semantics (per the Money Movement spreadsheet):

| Value | Behavior |
|---|---|
| `false` (default) | Premier returns every exception — including non-fatal warnings — in the `Status` aggregate and blocks processing until the caller resubmits with explicit override flags. |
| `true` | Premier auto-acknowledges overridable warnings (surfacing them in `Status.OvrdExceptionInd=true` with `SubjectRole` / `SubjectElement[]` for audit) and lets the request proceed. Non-overridable exceptions still block. |

**Convention for automated ORCA flows:** send `true`. Reserve `false` for applications that implement a human-in-the-loop exception-review workflow. The ORCA caller controls this via `supplementaryData.ovrdInd`, which maps directly to `OvrdAutoAckInd`.

### 4.6 Idempotency + `IsValidateOnly` + ORCA `postingMode`

Three related controls that should not be conflated:

| Control | Source | Purpose |
|---|---|---|
| **`idempotencyId`** (ORCA header) | Canonical (`commons.yaml`) | Replay-safety for network retries. A reissued request with the same key returns the original response without producing a duplicate instruction (canonical ORCA behavior). |
| **`IsValidateOnly`** (Premier, Money Movement only) | FCO | Boolean — validate business rules, account validity, and balance constraints **without posting**. All exceptions are returned; no funds move; no TMS entry is created. |
| **`postingMode`** (ORCA) | Canonical | `VALIDATE_ONLY` \| `MEMO_POST` \| `HARD_POST`. Translates per endpoint. |

Translation for transfers (per the Money Movement spreadsheet):

- `postingMode = VALIDATE_ONLY` → `IsValidateOnly = true`
- `postingMode = MEMO_POST` or `HARD_POST` → `IsValidateOnly = false`; the memo-vs-hard distinction is driven by the transaction code and `ExpediteInd` (see Money Movement domain doc).

`IsValidateOnly` is silently ignored by Premier for GLA source accounts.

### 4.7 External mapping tables — FI-configurable fields

Premier exposes many fields whose valid value sets are configured by the FI at installation time, not by Premier core. Two families emerge from the mapping workbooks:

- **Strict per-FI enumerations** — the caller must pass a value that the FI has configured. Examples: `TrnCode` (transaction code, varies per `TransferType × AcctType`), `CollateralCode` / `CollateralSpecCode`, `ReportGroupCode`, `NoticeType`, `OEDCode`.
- **Derivation-driven fields** — the canonical ORCA value is derived from one or more Premier fields plus an FI-configured lookup. Examples: `loanType` (derived from `ProductIdent` via a product-description lookup), `amortizationType` (derived from `IntRateData.AccrualMethod` + `RevolvingLoanCode`), `accrualStatus` (derived from `NonAccrualInd` + `ChargeOffInd`), `status.value` on loans (derived from `AcctDtlStatus`).

Fields requiring an FI mapping table are marked **`EXTERNAL MAPPING TABLE NEEDED`** in the corresponding mapping workbook row. Maintaining these tables per tenant is an FI onboarding responsibility. A consolidated inventory of fields that need FI-provided tables is re-surfaced in §6 as a standing debt until tooling publishes it automatically.

### 4.8 Field length limits

Premier has noticeably tighter per-field character limits than ORCA. Representative examples pulled from the mapping workbooks:

| Premier field | Max length | ORCA canonical |
|---|---|---|
| `AcctKeys.AcctId` | 17 | `Id` (no hard cap) |
| `AcctTitle` | 40 | — |
| `Nickname` | 40 | `loanName` |
| `XferFromDesc[]` / `XferToDesc[]` | 80 per element | `description` |
| `PhoneDesc` | 15 | — |
| `EmailAddr` | 60 | `emails[].address` |
| `PostalCode` | 40 | `addresses[].postalCode` |
| `CollateralDesc` | 60 | `description` (ORCA allows 500) |
| `PartyId` | 36 (Banking Hub) / 17 (Premier internal) | — |

Per-field limits and overflow handling are tracked in the Notes column of each mapping workbook row.

### 4.9 Date and datetime formats

Premier is **not** internally consistent on date format:

| Shape | Used for |
|---|---|
| `yyyy-mm-dd` | Most date-only fields: `OpenDt`, `MaturityDt`, `BirthDt`, `PledgeDt`, most `DateData[].DateValue`, disbursement dates, review dates |
| `yyyy-MM-ddTHH:mm:ss.SSS` | Datetime fields: `EffDt`, `CreateDt`, `AcctStatus.EffDt`, `IssueDt`, `ExpDt` on issued identity docs |
| `mm/dd/yyyy` | **Exception:** `XferInfo.RecurModel.RecurRule[].RecurEndDate` on recurring transfers |

ORCA ISO-8601 input is normalized to the Premier format required by each specific field. The `mm/dd/yyyy` divergence on `RecurEndDate` is a known debt — see §6.

### 4.10 Error handling — Premier `Status` → ORCA HTTP codes

Premier Banking Hub responses carry a `Status` block (shape confirmed in the FCO endpoint specs and in the Money Movement spreadsheet):

```json
{
  "Status": {
    "Severity": "Error | Warning | Information",
    "StatusCode": "8155",
    "StatusDesc": "Expiration Date is a Past Date",
    "OvrdExceptionInd": false,
    "SubjectRole": "Teller",
    "SubjectElement": ["XferInfo/EffDt"],
    "AdditionalStatus": [ "nested" ]
  }
}
```

The mapping to ORCA HTTP codes uses the canonical `409` / `422` distinction defined in `commons.yaml` — `409` means **rejected by the core**, `422` means **rejected by the ORCA application layer**:

| Condition | ORCA response |
|---|---|
| ORCA-layer pre-check fails (e.g., non-USD currency; `MarginAmt` and `MarginPercent` both populated; `ExpediteInd=true` with `RecurModel`; `RecurRule` and `DisburseSched` both populated) | `422 Unprocessable Entity` |
| Premier returns `Status.Severity = Error` | `409 Conflict` |
| Premier returns `Status.Severity = Warning` with `OvrdExceptionInd = true` (auto-acknowledged because `supplementaryData.ovrdInd = true` was sent) | `2xx` success; warnings surfaced in response `supplementaryData.warnings[]` |
| Premier returns `Status.Severity = Warning` with `OvrdExceptionInd = false` (overridable but not acknowledged) | `409 Conflict` with guidance to resubmit with `supplementaryData.ovrdInd = true` |
| Banking Hub `5xx` / transport failure | ORCA `5xx` |
| No `Status` block (clean success) | `2xx` with mapped payload |

The `409` / `422` split is the same rule used suite-wide by ORCA. Integrators can write retry logic against these codes without needing to inspect the underlying Premier `StatusCode`.

### 4.11 Keyed maps — `amounts{}`, `dates{}`, `identifiers{}`

ORCA's canonical keyed-map primitives pass through to FCO unchanged:

- Map keys are **preserved verbatim** — the ORCA key is the contract, not the underlying Premier field path.
- When mapping **from** Premier (GET responses), each `AcctBal[BalType=...]` / `DateData[DateType=...]` / `AcctIdent[AcctIdentType=...]` element becomes one map entry with `BalType` / `DateType` / `AcctIdentType` as the key.
- When mapping **to** Premier (POST / PATCH requests), each `amounts[key]` or `dates[key]` lookup resolves to the corresponding Premier subfield per the endpoint mapping.

The canonical key sets per resource are documented at the endpoint level.

---

## 5. Routing inside Premier — TMS vs PRM vs ESF

One Premier-specific reality surfaces in several places: **immediate** postings and **recurring / scheduled** postings travel through different Premier services, even when the entry point is the same Banking Hub operation. This is documented in the Money Movement spreadsheet.

| Flow | Service | Trigger |
|---|---|---|
| Immediate transfer (`POST /transfers`, one-time) | **TMS** — Transaction Management System | `XferInfo.ExpediteInd = true` |
| Recurring transfer / standing order (`POST /standing-orders`) | **PRM** — Premier Recurring Module | `XferInfo.ExpediteInd` absent or `false`, `XferInfo.RecurModel` populated |
| Entity maintenance (add party, add account, add escrow, add collateral, …) | **ESF** — Entity Services Framework | N/A — service-level routing |

Consequences visible in the mapping:

- `ExpediteInd = true` with `RecurModel` populated is a conflict — rejected with `422` before the Banking Hub call.
- Recurring transfers restrict source `AcctType` to `DDA | SDA | CDA` (a PRM-level constraint not applied to immediate transfers, which allow additional source types).
- Neither variant of `XferAdd` returns a meaningful transaction identifier in the response. This is handled at the endpoint level — see the Money Movement domain doc.

The TMS / PRM / ESF split informs several endpoint-level decisions; it does not leak into the canonical ORCA surface.

---

## 6. Open items and iteration candidates

A rolling debt inventory for the FCO integration. Items are added as they are flagged in endpoint reviews and removed as they are resolved. This section is the single source of truth for "what is not done yet" — individual endpoint pages add more specific debts, but every standing debt is mirrored here.

### 6.1 Unmapped endpoints by domain

- **Loan** — by-criteria searches (`byBorrower`, `byAccountNumber`, `byCollateral`); `GET /loans/{id}` and `GET /loans/{id}/detail`; volatile subresources (not cachable); `GET /loans/{id}/transactions`, `GET /loans/{id}/balances`. **Not supported by FCO:** escrow GET / PATCH / listing — `escrowservice` exposes only Add; loan-collateral GET / PATCH / DELETE / search — `acctcollateralrelservice` exposes only Add; loan-parties incremental POST — `partyacctrelservice` exposes only Get and Update.
- **Party** — POST `/persons`, POST `/organizations`, PATCH on both (the mapping workbook tabs exist but are empty); `POST /parties/search`; `GET /parties/{id}/accounts`; `GET /parties/{id}/parties`; no delete / deactivate operation.
- **Money Movement** — `GET /transfers/{id}`; `GET` / `PATCH` / `DELETE /standing-orders/{id}`; `POST /withdrawals`; `POST /deposits`; `POST /transactions` (balanced N-leg); all behavioral actions (reversal, cancel, stop / unstop).
- **Account** — entire domain pending.

### 6.2 External mapping table inventory

Fields requiring per-FI configuration tables at onboarding. The current list — to be expanded as new endpoints are mapped:

- `ProductIdent` → `loanType` (product description lookup)
- `IntRateData.AccrualMethod` + `RevolvingLoanCode` → `amortizationType`
- `NonAccrualInd` + `ChargeOffInd` → `accrualStatus`
- `AcctDtlStatus` → `status.value` (lifecycle)
- `TrnCode` per `TransferType × AcctType` (debit and credit legs)
- `CollateralCode` / `CollateralSpecCode` (client-defined integer classification)
- `ReportGroupCode`, `FeeIdent`, `NoticeType` / `NoticeOption`
- `OEDCode`, `RiskRanking`, `NAICS` code validation
- `AddrType`, `AddrUse` (Premier configuration may add values beyond the canonical set)

Tooling: auto-generate this inventory from the mapping workbooks' `EXTERNAL MAPPING TABLE NEEDED` markers rather than maintaining it by hand.

### 6.3 Format and schema inconsistencies carried from Premier

- **`RecurEndDate` uses `mm/dd/yyyy`** on recurring transfers, while every other date in Premier is `yyyy-mm-dd` or `yyyy-MM-ddTHH:mm:ss.SSS`. Raise to Fiserv for alignment in a future Premier version.
- **`MarginAmt` and `MarginPercent` are mutually exclusive** on collateral — send exactly one. No Premier-level enforcement; rejected with `422` at the ORCA layer when both are populated.
- **`RecurRule` vs `DisburseSched` exclusivity** on escrow disbursement — same pattern, ORCA-layer enforcement.
- **Field-casing inconsistency** — one Premier spec uses `BranchId` where others use `branchId`. Tracked in endpoint-level mapping notes.

### 6.4 Response shape gaps

- **Transfer response has no transaction ID.** Both immediate (TMS) and recurring (PRM) `XferAdd` responses omit a meaningful transaction identifier. Full correlation with the TMS-assigned batch ID requires a subsequent Transaction History inquiry — not currently wired. See Money Movement domain for specifics.
- **`loan-party` GET vs POST asymmetry.** The GET mapping surfaces a richer `loanParty[]` (including demographics denormalized from the party record); the POST mapping is slimmer. A parity review is pending.
- **No `PartyStatus` surfaced.** Premier returns `PartyAcctRelStatus` on the relationship but no first-class party lifecycle status. Canonical ORCA `PartyStatus` is currently always derived as `Active` — holds until the Party domain write paths and status history mapping are designed.

### 6.5 Workbook hygiene

- **Party workbook**: `POST PersonOrg WIP` and `PATCH PersonOrg WIP` tabs are empty — blocking the write-path documentation.
- **Money Movement workbook**: every tab marked WIP; field-level notes are thorough on Variant 1 / Variant 2 transfers but `TransactionsSearch` is thin.
- **Naming drift**: some tabs use `PATCH … REV` suffix to indicate a revised/reviewed pass; the convention is not yet consistent across workbooks.

---

## 7. Document tree — navigation

Each domain expands into its own tree. Endpoints within a domain share the domain's conventions; field-level tables are reached from each endpoint page.

- **[Loan](./loan/loans.md)** — domain overview + six tag files (Loans, Escrows, Collateral, Loan Collaterals Relationships, Loan Parties Relationships, Loan Transactions).
- **[Party](./party/party.md)** — domain overview + tag-scoped files (read-only today: GET person, GET organization; write-path tags pending workbook completion).
- **[Money Movement](./money-movement/money-movement.md)** — domain overview + tag-scoped files (POST transfer immediate, POST standing order, POST transactions search; remaining tags pending workbook completion).
- **Account** — pending. No pages yet.
- **Document** — out of scope for this implementation.

The canonical ORCA spec documents (resource model, endpoint shapes, payload examples) live one level up in `ORCA-spec/` and are the authoritative source for anything not overridden at the integration layer.

---

## 8. Companion artefacts

- **Mapping workbooks** — `ORCA_Lending_FCO.xlsx`, `ORCA_Party_FCO.xlsx`, `ORCA_MoneyMov_FCO.xlsx`. One sheet per endpoint, field-by-field ORCA ↔ FCO rows, with mapping type (Direct / Derive / Enum / Constant / supplementaryData / Conditional), enum translations, and per-field notes. The endpoint-level documentation pages interpret and summarize these workbooks; the workbooks remain the exhaustive reference.
- **Banking Hub endpoint specs** — the per-endpoint PDFs published by Fiserv (Add Account, Get Account, Update Account, Add / Get / Update Collateral, Add Escrow, Add / Update / Get Party-Account-Relationship, Get Party List, Add Account-Collateral-Relationship). Cited from each endpoint page where relevant.
- **ORCA canonical specs** — `ORCA-spec/overview.md` and the per-domain `*-spec.md` / `*.md` files. Referenced from the domain pages for anything that belongs to the canonical surface.