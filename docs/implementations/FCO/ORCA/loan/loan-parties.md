# Loan Parties Relationships — Borrowers, Guarantors, and Owners on a Loan

> **Tag:** `Loan Parties Relationships` — Links between loans and parties. Party relationships can also be seeded in `LoanAccountRequest`.
> **FCO service:** `partyacctrelservice` — `POST /partyacctrelservice/partyacctrel/partyacctrel/secured` (Get) · `PUT /partyacctrelservice/partyacctrel/partyacctrel` (Update)
> **Canonical spec:** `ORCA-spec/loan/loan-spec.md` (`LoanPartyRelationship`, `LoanPartyReference`)
> **Mapping workbook tabs:** `GET LoanParty` (complete, 27 rows) · `PATCH LoanParty` (lean, 14 rows)

This document covers the `Loan Parties Relationships` tag: the records that link a loan to its borrowers, co-borrowers, guarantors, and other roleholders. The party entities themselves (Person, Organization, contact details, demographics) live in the **Party** domain — this tag is exclusively about the **link** between a loan and a party.

Domain framing and suite-wide conventions live in [`loans.md`](./loans.md) and the [FCO integration overview](../overview.md) and are only cross-referenced here.

---

## 1. Tag scope and status

| Endpoint | FCO operation | Workbook tab | Status |
|---|---|---|---|
| `GET /v1/loan-parties/{id}` (by loan account) | Get Party Account Relationship | `GET LoanParty` | **Mapped** (workbook complete) |
| `PATCH /v1/loan-parties` | Update Party Account Relationship | `PATCH LoanParty` | **Partially mapped** — see §7.1 |
| `POST /v1/loan-parties` (incremental add) | — | — | **Not supported by FCO** — see §6 |
| `POST /v1/loan-parties/byAccountNumber` | — | — | **Mapping debt** — same FCO call as GET (§7.3) |

**Important:** the Fiserv Premier `partyacctrelservice` exposes **only the Get and Update operations**. There is no standalone Add, no Delete, and no by-criteria search beyond the same loan-account selector used by Get. This is a Premier platform constraint, not a pending task on our side.

The implications:

- **Initial party relationships** are not created through this service. They are seeded inline at loan creation through `POST /v1/loans` — covered in [`loans.md`](./loans.md) §3.1.
- **The canonical incremental-add endpoint** (`POST /v1/loan-parties`) cannot be served as a single FCO call. The only path is a canonical-layer orchestration that combines Get and Update — see §6.
- **The canonical full-replace endpoint** (`PATCH /v1/loan-parties`) maps cleanly onto FCO Update, with full-replace semantics on both sides — see §5.
- **The canonical by-account-number search** (`POST /v1/loan-parties/byAccountNumber`) is the same FCO call as `GET /v1/loan-parties/{id}` with the loan account number sourced from the request body instead of the path. Mapping debt only — no new FCO capability needed.

---

## 2. The "loan party" is a generic party reference, not a typed entity

A point worth establishing up front because it shapes everything else: the `loanParty[]` items returned by this tag are **`LoanPartyReference`** records, not `Person` or `Organization` entities. The shape is intentionally lean:

```
LoanParty = {
   partyId,            // pointer to a Party in the Party domain
   partyType,          // Person | Organization | Unknown — discriminator only
   role,               // Borrower, CoBorrower, Guarantor, ... — relationship semantics
   status,
   supplementaryData   // relationship-scoped flags (order, ownership, taxReportingOwner, ...)
}
```

The full party entity — name, demographics, addresses, identifiers, TIN, contact methods, employment, citizenship, KYC status, and so on — lives in the Party domain and is reached through the Party API (`GET /v1/persons/{id}` or `GET /v1/organizations/{id}`). The Party API is the **system of record** for party data; the loan-party records here are **referential links** that carry only the attributes specific to *this party's relationship with this loan* (their role, their ordinal position, their ownership percent on this account).

This separation mirrors the pattern used elsewhere in the Loan domain — `LoanCollateral` is a reference + relationship-scoped attributes (lien position, pledge rule); `LoanPartyRelationship` is a reference + relationship-scoped attributes (role, order, owner flags). It also mirrors how Premier itself models the data: `partyacctrelservice` returns `PartyAcctRelInfo` records that carry `PartyRef` (the pointer) plus `PartyAcctRelData[]` (the relationship attributes) — the actual party entity lives in `partyservice`.

**One concession to ergonomics:** Premier's Get Party Account Relationship response *opportunistically inlines* a small set of demographic fields denormalized from the underlying party record — name, given/family/middle name, birth date, party-type detail. The GET mapping echoes these into `loanParty[].supplementaryData` so consumers building list views can render party names without round-tripping to the Party API for every entry. They are **denormalized convenience fields**, not authoritative — the authoritative values live on the Party endpoint and may diverge if the party record is updated without refreshing the relationship cache. The PATCH side does not accept these fields — relationship updates do not modify party data.

The canonical ORCA spec mirrors this. `LoanPartyReference` declares only `partyId`, `partyType`, `partyRole`, and `supplementaryData`. Any consumer that needs the borrower's full name, current address, or TIN goes to the Party domain.

---

## 3. The `partyacctrelservice` — Get and Update only

Premier's `partyacctrelservice` exposes **two operations** on the same path. Add does not exist on this service — initial party relationships are created as part of the loan's `acctservice` POST call (§3 of [`loans.md`](./loans.md)). Delete does not exist either — parties are removed by being omitted from a subsequent Update.

| ORCA operation | HTTP verb | FCO path |
|---|---|---|
| Retrieve all parties for a loan | `POST` | `/partyacctrelservice/partyacctrel/partyacctrel/secured` |
| Update the full party set for a loan | `PUT` | `/partyacctrelservice/partyacctrel/partyacctrel` |

`POST .../secured` is Premier's idiom for reads on protected resources — the request carries the account keys in a POST body. The selector body is `{ PartyAcctRelSel: { AcctKeys: { AcctId, AcctType: "LOAN" } } }`. The response is a `PartyAcctRelRec[]` array — one entry per party currently linked to the loan.

`PUT` updates the **complete** party set for a loan in a single call. Semantics are documented in §5.

---

## 4. `GET /v1/loan-parties/{id}` — list parties for a loan

**Premier operation:** `POST /partyacctrelservice/partyacctrel/partyacctrel/secured` with body `{ PartyAcctRelSel: { AcctKeys: { AcctId, AcctType: "LOAN" } } }`.

The canonical path parameter `id` is the loan's composite `{AcctId}-LOAN`, split before the call. The response is a JSON array of `LoanPartyRelationship` — one entry per party linked to the loan. Inactive relationships are not returned by Premier by default.

### 4.1 Identification

| FCO source | ORCA field | Mapping |
|---|---|---|
| `PartyAcctRelRec[].PartyAcctRelKeys.PartyKeys.PartyId` (also at `.PartyAcctRelInfo.PartyRef.PartyKeys.PartyId`) | `loanParty[].partyId` | Direct. Max 36 chars. The Premier customer number — used as the canonical pointer to the full Party record. |
| `PartyAcctRelInfo.PartyRef.PersonPartyListInfo` *or* `OrgPartyListInfo` (presence) | `loanParty[].partyType` | Derive: `PersonPartyListInfo` present → `Person`; `OrgPartyListInfo` present → `Organization`. The discriminator is structural — it lives in *which* sub-object Premier populates, not in a dedicated enum field. |
| `PersonPartyListInfo.PersonName.FullName` *or* `OrgPartyListInfo.OrgName.Name` | `loanParty[].name` | Derive by `partyType`. Person FullName max 96; Org Name max 80. **Denormalized** from the relationship record — the authoritative name lives on the Party record. |

### 4.2 Role and relationship

| FCO source | ORCA field | Mapping |
|---|---|---|
| `PartyAcctRelData[].PartyAcctRelType` | `loanParty[].role` | Enum translation — see §4.6 below. |
| `PartyAcctRelData[].PartyAcctRelDesc` | `loanParty[].supplementaryData.relationshipDescription` | Direct. Max 80 chars. Free-text description of the relationship as configured at the FI. |

A party may have multiple `PartyAcctRelData[]` entries on the same record (e.g., one party simultaneously the borrower and the tax-reporting owner). The adapter uses the primary entry for `loanParty[].role`; secondary entries may carry separate ownership / order flags but the primary role wins.

### 4.3 Status

| FCO source | ORCA field | Mapping |
|---|---|---|
| `PartyAcctRelStatus.PartyAcctRelStatusCode` | `loanParty[].status` | Enum: `Valid` → `Active`. |
| `PartyAcctRelStatus.EffDt` | `loanParty[].supplementaryData.statusEffectiveDate` | ISO 8601 datetime. |

**Premier currently returns only `Valid` for active relationships.** Inactive / closed relationships are filtered from the GET response by Premier — there is no observable `Inactive` or `Closed` value through this surface. Canonical ORCA values `Inactive` and `Closed` are not reachable here; integrators that need historical relationship data must source it elsewhere (an inactive party that was once a guarantor on a loan will simply not appear in the GET response after termination).

### 4.4 Supplementary data — order and ownership

These fields drive Premier's per-account ownership model. Each is a direct read from `PartyAcctRelData[]`.

| FCO source | ORCA field | Values | Notes |
|---|---|---|---|
| `PartyAcctRelOrder` | `loanParty[].supplementaryData.order` | `First`, `Second`, `Third`, `Other` | Ordinal position of the party on the account. **`First`** is the primary borrower (first name on the account). Required by Premier for at least one party on every loan. **`Other`** is typical for guarantors and non-ownership roles. |
| `TaxReportingOwnerInd` | `loanParty[].supplementaryData.taxReportingOwner` | boolean | Identifies the party responsible for tax reporting on this account. Exactly one party per account may carry this flag. |
| `PrimaryOwnerInd` | `loanParty[].supplementaryData.primaryOwner` | boolean | Explicit primary-owner flag. **Distinct from `PartyAcctRelOrder = First`** — Premier carries both, and they can disagree (see §7.5). |
| `OwnerInd` | `loanParty[].supplementaryData.ownerIndicator` | boolean | Indicates the party has an ownership interest in the account. Not applicable to non-ownership roles such as Guarantor. |
| `OwnerPercent` | `loanParty[].supplementaryData.ownerPercent` | decimal | Ownership percentage held by this party. Used for joint tenancy and co-ownership structures (e.g., `50.0` = 50%). |
| `Nickname` | `loanParty[].supplementaryData.nickname` | string (max 80) | Informal label assigned by the party for this account. |

### 4.5 Supplementary data — denormalized party demographics

Premier inlines a subset of party-record fields in the relationship response. The adapter passes them through as a convenience for list views; **they are not authoritative**.

| FCO source | ORCA field | Notes |
|---|---|---|
| `PersonPartyListInfo.PersonName.GivenName` | `loanParty[].supplementaryData.firstName` | Person parties only. Max 40. |
| `PersonPartyListInfo.PersonName.FamilyName` | `loanParty[].supplementaryData.lastName` | Person parties only. Max 40. |
| `PersonPartyListInfo.PersonName.MiddleName` | `loanParty[].supplementaryData.middleName` | Person parties only. Max 40. |
| `PersonPartyListInfo.BirthDt` | `loanParty[].supplementaryData.birthDate` | Person parties only. `yyyy-mm-dd`. |
| `PersonPartyListInfo.PartyType` *or* `OrgPartyListInfo.PartyType` | `loanParty[].supplementaryData.partyTypeDetail` | More granular than the canonical `partyType` (Person/Organization). Premier values: `Consumer`, `Corporate`, `SoleProprietorship`, `C-Corporation`, `S-Corporation`, `Partnership`, `Trust/Estate`, `LimitLiabilityC-Corp`, `LimitLiabilityS-Corp`, `LimitLiabilityPartnership`, `ThirdParty`, `Other`. |

These appear only on GET. They are not accepted on PATCH (party-level data is not modified through this service) and not promoted to canonical first-class fields (the authoritative source is the Party domain).

### 4.6 Role enum translation

Premier's `PartyAcctRelType` and ORCA's `partyRole` overlap but are not identical. The GET-direction mapping:

| Premier `PartyAcctRelType` | ORCA `role` | Notes |
|---|---|---|
| `OwnerSigner` | `Borrower` | OwnerSigner is Premier's canonical primary borrower type. |
| `Borrower` | `Borrower` | Direct match (alternate Premier value for primary borrower). |
| `Signer` | `CoBorrower` | Lossy — see §7.4. |
| `CoSigner` | `CoBorrower` | Lossy — see §7.4. |
| `CoBorrower` | `CoBorrower` | Direct match. |
| `Guarantor` | `Guarantor` | — |
| `Owner` | `Owner` | — |
| `Trustee` | `Trustee` | — |
| `Executor` | `Executor` | — |
| `Custodian` | `Custodian` | — |
| `Fiduciary` | `Fiduciary` | — |
| `DoingBusinessAs` | `DoingBusinessAs` | — |
| `Beneficiary` | `Beneficiary` | — |

Canonical ORCA roles include `Cosigner`, `AuthorizedAgent`, and `PowerOfAttorney` that the workbook does not surface in either direction yet — see §7.6.

### 4.7 Response example — a mortgage with two borrowers

```http
GET /v1/loan-parties/1082111042-LOAN HTTP/1.1
Host: orca.portx.io
X-Financial-Institution-Id: ACME-FI-001
```

```json
[
  {
    "partyId": "0000001234",
    "partyType": "Person",
    "name": "Alice Maria Rodriguez",
    "role": "Borrower",
    "status": "Active",
    "supplementaryData": {
      "order": "First",
      "taxReportingOwner": true,
      "primaryOwner": true,
      "ownerIndicator": true,
      "ownerPercent": 50.0,
      "firstName": "Alice",
      "middleName": "Maria",
      "lastName": "Rodriguez",
      "birthDate": "1985-04-12",
      "partyTypeDetail": "Consumer",
      "statusEffectiveDate": "2026-04-15T09:30:00.000"
    }
  },
  {
    "partyId": "0000001891",
    "partyType": "Person",
    "name": "Robert J. Rodriguez",
    "role": "CoBorrower",
    "status": "Active",
    "supplementaryData": {
      "order": "Second",
      "taxReportingOwner": false,
      "primaryOwner": false,
      "ownerIndicator": true,
      "ownerPercent": 50.0,
      "firstName": "Robert",
      "middleName": "J.",
      "lastName": "Rodriguez",
      "birthDate": "1983-07-22",
      "partyTypeDetail": "Consumer",
      "statusEffectiveDate": "2026-04-15T09:30:00.000"
    }
  }
]
```

---

## 5. `PATCH /v1/loan-parties` — full-replace update

**Premier operation:** `PUT /partyacctrelservice/partyacctrel/partyacctrel`. Body shape is **the complete intended party set** for the account.

### 5.1 Full-replace semantics — read carefully

`Update Party Account Relationship` is a **full-replace** call, despite the canonical ORCA verb being `PATCH`. The array sent is the complete set of parties that will remain on the loan after the call. Parties **omitted** from the array are **removed**. Parties **present** are upserted.

This is **not** JSON Merge Patch behaviour. The canonical ORCA spec acknowledges this: the request body schema for `PATCH /v1/loan-parties` is a `LoanPartyRelationship[]` array (full entity), not a partial-object body.

Practical consequence: every PATCH call must echo the existing borrower(s) along with whatever change is being applied. To add a single guarantor, the caller must send the existing borrower(s) **plus** the new guarantor. To change a single field on an existing party, the caller must still send every other party with their current values.

A typical client flow:

1. `GET /v1/loan-parties/{id}` — retrieve the current party set.
2. Mutate the array locally (add / remove / change a party).
3. `PATCH /v1/loan-parties` — send the full mutated array.

The adapter does not orchestrate this — the caller is responsible for the read-before-write pattern. The adapter does enforce the Premier constraint that **at least one party with `PartyAcctRelOrder = "First"` must be present in every PUT call** — requests that omit a `First`-ordered party are rejected with `422` before the FCO call.

### 5.2 Request keys

| ORCA source | FCO field | Mapping |
|---|---|---|
| Path parameter `id` (canonical composite `{AcctId}-LOAN`) | `PartyAcctRelKeys.AcctKeys.AcctId` | Derive — split on the last hyphen. Max 36. |
| (constant) | `PartyAcctRelKeys.AcctKeys.AcctType = "LOAN"` | Constant — required to scope the update to loan accounts. |
| `supplementaryData.ovrdInd` | `OvrdAutoAckInd` | Suite-wide flag — see overview §4.5. |

### 5.3 Per-party fields (the writable surface)

Every entry in the request array carries the following fields. The PATCH workbook tab is lean — only six writable fields per party:

| ORCA field | FCO field | Required | Notes |
|---|---|---|---|
| `loanParty[].partyId` | `PartyAcctRelInfo[].PartyRef.PartyKeys.PartyId` | Yes | Max 36. Must reference a Party that already exists. |
| `loanParty[].role` | `PartyAcctRelInfo[].PartyAcctRelData[].PartyAcctRelType` | Yes | Enum — see §5.4. |
| `loanParty[].supplementaryData.order` | `PartyAcctRelInfo[].PartyAcctRelData[].PartyAcctRelOrder` | Yes (≥1 party with `First`) | `First`, `Second`, `Third`, `Other`. |
| `loanParty[].supplementaryData.taxReportingOwner` | `PartyAcctRelInfo[].TaxReportingOwnerInd` | Yes (effective) | Boolean. Premier defaults to the `First` party if omitted; the workbook recommends sending it explicitly. |
| `loanParty[].supplementaryData.ownerPercent` | `PartyAcctRelInfo[].PartyAcctRelData[].OwnerPercent` | No | Decimal. If omitted, Premier retains existing percentage. |
| `loanParty[].supplementaryData.relationshipDescription` | `PartyAcctRelInfo[].PartyAcctRelData[].PartyAcctRelDesc` | No | Max 80. |

**Several fields available on GET are not writable through PATCH** — `primaryOwner`, `ownerIndicator`, `nickname`, `firstName`, `lastName`, `middleName`, `birthDate`, `partyTypeDetail`, `statusEffectiveDate`. The first three are relationship-level fields that Premier may accept in `PartyAcctRelInfo[].PartyAcctRelData[]` on PUT but the workbook has not mapped them yet (see §7.1). The latter five are party-record demographics — they are not modifiable through `partyacctrelservice` at all and must be updated via the Party domain.

### 5.4 Role enum translation (PATCH direction — reverse of GET)

| ORCA `role` | Premier `PartyAcctRelType` | Notes |
|---|---|---|
| `Borrower` | `OwnerSigner` | OwnerSigner is Premier's canonical primary borrower type. |
| `CoBorrower` | `Signer` | Lossy on the GET side: Premier `Signer` *and* `CoSigner` both round-trip to ORCA `CoBorrower`. The PATCH direction picks `Signer` — the `CoSigner` distinction is not recoverable from canonical input. |
| `Owner` | `Owner` | — |
| `Guarantor` | `Guarantor` | — |
| `Trustee` | `Trustee` | — |
| `Executor` | `Executor` | — |
| `Custodian` | `Custodian` | — |
| `Fiduciary` | `Fiduciary` | — |
| `DoingBusinessAs` | `DoingBusinessAs` | — |
| `Beneficiary` | `Beneficiary` | — |

Canonical roles `Cosigner`, `AuthorizedAgent`, `PowerOfAttorney` are not represented in the PATCH workbook either direction — see §7.6.

### 5.5 Request example — add a guarantor to an existing two-borrower loan

The loan currently has Alice (`First`, primary borrower) and Robert (`Second`, co-borrower). Adding a guarantor:

```http
PATCH /v1/loan-parties HTTP/1.1
Host: orca.portx.io
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: 9c2d3e4f-5678-90ab-cdef-1234567890ab

[
  {
    "loanAccountId": "1082111042-LOAN",
    "partyId":       "0000001234",
    "partyType":     "Person",
    "role":          "Borrower",
    "supplementaryData": {
      "ovrdInd": true,
      "order":              "First",
      "taxReportingOwner":  true,
      "ownerPercent":       50.0
    }
  },
  {
    "loanAccountId": "1082111042-LOAN",
    "partyId":       "0000001891",
    "partyType":     "Person",
    "role":          "CoBorrower",
    "supplementaryData": {
      "order":              "Second",
      "taxReportingOwner":  false,
      "ownerPercent":       50.0
    }
  },
  {
    "loanAccountId": "1082111042-LOAN",
    "partyId":       "0000002550",
    "partyType":     "Organization",
    "role":          "Guarantor",
    "supplementaryData": {
      "order":              "Other",
      "taxReportingOwner":  false,
      "relationshipDescription": "Corporate guarantor — Rodriguez Holdings LLC"
    }
  }
]
```

The two existing borrowers are echoed verbatim. Omitting either of them would have removed them from the loan.

### 5.6 Request example — change a borrower's role

Alice transitions from `Borrower` to `PowerOfAttorney` (after incapacitation), and Robert moves into the primary `Borrower` slot. The full set is sent:

> **Note:** `PowerOfAttorney` is a canonical role that the FCO mapping does not currently support — see §7.6. The example below illustrates the *canonical* request shape; until the role mapping is extended, the adapter would reject the `PowerOfAttorney` value with `422`.

```http
PATCH /v1/loan-parties HTTP/1.1
...

[
  {
    "loanAccountId": "1082111042-LOAN",
    "partyId":       "0000001891",
    "role":          "Borrower",
    "supplementaryData": {
      "order":             "First",
      "taxReportingOwner": true,
      "ownerPercent":      100.0
    }
  },
  {
    "loanAccountId": "1082111042-LOAN",
    "partyId":       "0000001234",
    "role":          "PowerOfAttorney",
    "supplementaryData": {
      "order":             "Other",
      "taxReportingOwner": false
    }
  }
]
```

---

## 6. Adding a single party — orchestration via Get + Update

The canonical `POST /v1/loan-parties` adds a single party to a loan without sending the full set. Premier's `partyacctrelservice` does not expose an Add operation, so this canonical endpoint cannot be served as a single FCO call. The only path is a canonical-layer orchestration:

```mermaid
sequenceDiagram
    autonumber
    participant Caller
    participant Connector as ORCA Connector<br/>(canonical layer)
    participant FCO as Fiserv Premier<br/>partyacctrelservice

    Caller->>Connector: POST /v1/loan-parties { partyId, role, ... }
    Connector->>FCO: GET (by AcctId+AcctType=LOAN)
    FCO-->>Connector: PartyAcctRelRec[] (current set)
    Note over Connector: Splice new party into the array
    Connector->>FCO: PUT (full updated set)
    FCO-->>Connector: 200 OK
    Connector-->>Caller: 201 LoanPartyRelationship
```

**Race condition.** Between the read (step 2) and the write (step 4), another caller can change the party set. Premier does not return an optimistic-concurrency token (no ETag, no version) on the GET response, so the connector cannot detect the conflict. Two callers each adding a different party can race: the second caller's PUT overwrites the first caller's addition. Mitigations:

- **Caller-driven:** the canonical caller can use the explicit `PATCH /v1/loan-parties` with the full intended set (which the caller assembles from a fresh GET) and avoid the orchestration entirely. This makes the read-modify-write boundary explicit and gives the caller a chance to handle any divergence.
- **Connector-driven (advisory only):** if the connector chooses to expose `POST /v1/loan-parties`, it should at least re-check the GET response immediately before the PUT and reject the request if the set has changed since the orchestration started. This narrows but does not eliminate the window.

**Idempotency.** The `Idempotency-Key` header (suite-wide, see overview §4.6) protects the canonical caller from duplicate POSTs but does not protect against the underlying race — two distinct keys racing produce the conflict above.

**Status.** Whether to expose this orchestration through the connector at all, or to require canonical callers to use PATCH explicitly, is an open design call. Documented as an open item in §7.2.

---

## 7. Open items

Tag-scoped open items. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates); domain-level debts in [`loans.md` §7](./loans.md#7-open-items).

### 7.1 PATCH workbook is lean — known gaps versus the GET surface

The PATCH workbook tab carries 14 rows; the GET tab carries 27. Several fields readable on GET are not yet documented as writable on PATCH:

| Field | GET status | PATCH status | Comment |
|---|---|---|---|
| `loanParty[].supplementaryData.primaryOwner` | Mapped | **Not yet mapped** | Premier `PrimaryOwnerInd` — relationship flag, expected to be writable. |
| `loanParty[].supplementaryData.ownerIndicator` | Mapped | **Not yet mapped** | Premier `OwnerInd` — relationship flag, expected to be writable. |
| `loanParty[].supplementaryData.nickname` | Mapped | **Not yet mapped** | Premier `Nickname` on `PartyAcctRelData[]` — per-relationship label. |
| `loanParty[].supplementaryData.statusEffectiveDate` | Mapped | Not writable through this service | Premier-managed; status changes are an ESF / batch concern, not a PUT input. |
| `loanParty[].supplementaryData.relationshipDescription` | Mapped | Mapped | Symmetric. |
| `loanParty[].supplementaryData.order` | Mapped | Mapped | Symmetric. |
| `loanParty[].supplementaryData.taxReportingOwner` | Mapped | Mapped | Symmetric. |
| `loanParty[].supplementaryData.ownerPercent` | Mapped | Mapped | Symmetric. |

The first three (`primaryOwner`, `ownerIndicator`, `nickname`) are real mapping gaps — the FCO Update Party Account Relationship spec accepts them in `PartyAcctRelData[]` and the canonical schema already exposes them through `supplementaryData`. Adding them to the PATCH workbook is the work item.

### 7.2 Whether to expose the orchestrated `POST /v1/loan-parties`

§6 documents the read-modify-write orchestration that lets a canonical-layer connector serve `POST /v1/loan-parties` against an FCO that has no Add. Whether to expose this endpoint in the connector at all is an open design call:

- **Expose it.** Canonical callers get the ergonomic single-party POST they expect from the spec. The race-condition window is narrow and mitigatable by re-reading immediately before the PUT.
- **Do not expose it.** Canonical callers are required to use `PATCH /v1/loan-parties` with the full intended set (assembled from a fresh GET). The read-modify-write boundary becomes the caller's explicit responsibility, no implicit race is hidden inside the connector.

The current state is the latter — `POST /v1/loan-parties` is not served by the connector. Production callers use PATCH. Whether to add the orchestrated POST is a product decision.

### 7.3 `POST /v1/loan-parties/byAccountNumber` — mapping debt

The canonical search-by-account-number is declared but the workbook does not surface it. It is the **same FCO call** as `GET /v1/loan-parties/{id}` — Premier's `partyacctrelservice` Get already takes the loan account as input via `PartyAcctRelSel.AcctKeys`. The only difference between the two canonical endpoints is where the loan account number is sourced — path parameter vs. request body — both resolved to the same `AcctKeys` selector before the FCO call. Adding a `POST byAccountNumber` workbook tab and reusing the GET LoanParty mappings is mechanical work, not a new FCO capability.

### 7.4 Lossy GET-direction enum — `Signer` and `CoSigner` collapse

Premier `PartyAcctRelType = Signer` and `CoSigner` both map to ORCA `CoBorrower` on GET (§4.6). The PATCH direction picks `Signer` for canonical `CoBorrower` (§5.4). The original `CoSigner` distinction is therefore not recoverable through this surface — a loan that was created with a `CoSigner` party will appear as `CoBorrower` on GET, and a subsequent PATCH that echoes the role back to Premier will write `Signer`, silently losing the `CoSigner` label.

If the `Signer` / `CoSigner` distinction matters operationally to the FI, it must be preserved through `supplementaryData.relationshipDescription` (free-text) or by extending the canonical role enum. Currently neither is the case.

### 7.5 `PrimaryOwnerInd` versus `PartyAcctRelOrder = First`

Premier carries both `PrimaryOwnerInd` (boolean) and `PartyAcctRelOrder` (enum). They can disagree — a loan can have a party with `order = First` but `primaryOwner = false`, or vice versa. Canonical ORCA does not distinguish; the GET surface exposes both via `supplementaryData` but offers no guidance on which "wins" for canonical-layer derivations like "who is the primary borrower."

The pragmatic rule the GET mapping uses today is: `partyAcctRelOrder = "First"` is the structural primary; `primaryOwnerInd` is informational. Whether this is the FI-expected rule or whether the mapping should derive a canonical `loanParty[].isPrimary` boolean from the conjunction of both flags is open.

### 7.6 Three canonical roles are unmapped

Canonical `partyRole` includes `Cosigner`, `AuthorizedAgent`, and `PowerOfAttorney`. None of them appear in the GET or PATCH role tables.

- **`Cosigner`** could plausibly map to Premier `CoSigner` (which currently round-trips to canonical `CoBorrower` on GET — the lossy collapse in §7.4). Promoting Premier `CoSigner` to canonical `Cosigner` directly would fix that lossy collapse but creates a separate question: what is canonical `CoBorrower` then mapped to (Premier `Signer` only)?
- **`AuthorizedAgent`** has no obvious Premier equivalent in the documented `PartyAcctRelType` enum. Possibly maps to `Custodian` or rides through `relationshipDescription` as free text.
- **`PowerOfAttorney`** has no documented Premier equivalent. Same options as `AuthorizedAgent` — `Fiduciary`, `Custodian`, or free text.

All three need product input before being mapped. Until they are mapped, requests sent by canonical-layer callers using these role values will be rejected by the adapter with `422`.

### 7.7 No status surface beyond `Active`

Premier returns only `Valid` for active relationships through this surface (§4.3). Canonical `Inactive` and `Closed` are unreachable — terminated relationships disappear from the GET response rather than appearing with a different status. Two consequences:

- **No history.** A party that was once a guarantor and has been removed simply does not appear. The canonical ORCA surface cannot distinguish "never a party to this loan" from "previously a party, terminated."
- **No status-driven workflow.** Servicing flows that need to know "this party was the borrower until 2024-06-30" cannot be implemented from this tag's data alone.

Whether Premier exposes historical relationship data through a different service (or through audit data on the loan record) is outside the scope of the documented PDFs.

### 7.8 PATCH does not surface a `Status` block

The `Update Party Account Relationship` Banking Hub PDF response shape has not been examined in detail yet — the workbook does not document the response. If Premier returns a `Status` aggregate similar to other write operations (with `Severity`, `StatusCode`, `OvrdExceptionInd`), the adapter should propagate warnings through `supplementaryData.warnings[]` per the suite-wide convention (overview §4.5). Confirming this is a workbook-completion task.

### 7.9 `loanAccountNumber` not surfaced

Canonical `LoanPartyRelationship` carries an optional `loanAccountNumber` for caller convenience. The workbook does not surface it on either side. Adding it is mechanical — `loanAccountNumber` is the same value as the loan's `accountNumber` reachable through `GET /v1/loans/{id}`, but echoing it on the relationship response avoids a round-trip.

### 7.10 `relationshipId` is not surfaced

Canonical `LoanPartyRelationship` carries a `relationshipId` (server-managed identifier for the relationship record). Premier does carry an internal record number on `PartyAcctRelInfo` but the workbook has not surfaced it. The same canonical-side ambiguity that affects `LoanCollateral.relationshipId` (see [`loan-collaterals.md`](./loan-collaterals.md) §6 / loan-spec open items) applies here too — `relationshipId` versus `id` is inconsistent across the suite. Resolution requires canonical-side alignment first.
