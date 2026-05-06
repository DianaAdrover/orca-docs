# Loan Collaterals Relationships — Pledge Records

> **Tag:** `Loan Collaterals Relationships` — Links between loans and collateral assets enabling many-to-many structures and cross-collateralization.
> **FCO service:** `acctcollateralrelservice` — `POST /acctcollateralrelservice/collateral/acctcollateral`
> **Canonical spec:** `ORCA-spec/loan/loan-spec.md` (`LoanCollateral` resource)
> **Mapping workbook tab:** `POST LoanCollateral`

This document covers the `Loan Collaterals Relationships` tag: the **pledge record** that links a loan to a collateral asset. The asset itself is documented under [`collaterals.md`](./collaterals.md); the loan itself under [`loans.md`](./loans.md). This tag is exclusively about the link between them.

Domain framing and suite-wide conventions (composite keys, `OvrdAutoAckInd`, `supplementaryData` rules, USD-only, error handling) live in [`loans.md`](./loans.md) and the [FCO integration overview](../overview.md) and are only cross-referenced here.

---

## 1. Tag scope and status

| Endpoint | FCO operation | Workbook tab | Status |
|---|---|---|---|
| `POST /v1/loan-collaterals` | Add Account Collateral Relationship | `POST LoanCollateral` | **Mapped** |
| `GET /v1/loan-collaterals/{id}` | — | — | **Not supported by FCO** — see §6 |
| `PATCH /v1/loan-collaterals` | — | — | **Not supported by FCO** — see §6 |
| `DELETE /v1/loan-collaterals/{id}` | — | — | **Not supported by FCO** — see §6 |
| `POST /v1/loan-collaterals/byAccountNumber` | — | — | **Not supported by FCO** — see §6 |
| `POST /v1/loan-collaterals/byCollateral` | — | — | **Not supported by FCO** — see §6 |

**Important:** the Fiserv Premier `acctcollateralrelservice` exposes **only the Add operation**. There is no Get, no List, no Search, no Update, no Delete endpoint on this service. This is a Premier platform constraint, not a pending task on our side. The canonical `Loan Collaterals Relationships` tag declares read, update, and search endpoints that cannot be served against Premier through this service. Pledge data can still be **read** indirectly via the parent loan (see §4); it cannot be **modified** in place or released through this service at all.

---

## 2. The pledge record as a first-class resource

Premier does not embed pledged assets inside the loan, and it does not embed loan references inside the collateral. Each pledge is a **separate record** — an `AcctCollateralRelInfo` instance — served by its own service: `acctcollateralrelservice`.

```mermaid
flowchart LR
    L["LoanAccount<br/>{AcctId}-LOAN"]
    C["Collateral<br/>CollateralId"]
    R["LoanCollateral<br/>relationshipId<br/>(AcctCollateralRelIdent)"]

    L  -.->|references| R
    R  -->|points at| L
    R  -->|points at| C
    C  -.->|referenced by| R

    classDef rel fill:#fff7e6,stroke:#b87900,color:#000;
    class R rel;
```

This separation is what makes ORCA's many-to-many semantics possible:

- **Cross-collateralization** — one collateral asset secures multiple loans. Two `AcctCollateralRelInfo` records share the same `CollateralKeys.CollateralId` but point at different `AcctKeys.AcctId`. Each record carries its own `LienPosition` (typically `1` for the senior loan, `2+` for subordinate loans).
- **Multi-asset pledge** — one loan is secured by multiple assets. Two `AcctCollateralRelInfo` records share the same `AcctKeys` but point at different `CollateralKeys.CollateralId`.

Premier's `AcctCollateralRelIdent` is a per-pledge identifier (max 3 characters) assigned by the core on creation. ORCA exposes it as `LoanCollateral.relationshipId`.

The relationship is keyed by **the triple** `(AcctId, CollateralId, AcctCollateralRelIdent)`, not by `AcctCollateralRelIdent` alone — `AcctCollateralRelIdent` is a record number scoped within the account/collateral pair, not a global handle. This has consequences for how a future GET endpoint will need to be designed (see §6).

---

## 3. `POST /v1/loan-collaterals` — pledge a collateral to a loan

**Premier operation:** `POST /acctcollateralrelservice/collateral/acctcollateral`, body shape `AcctCollateralRelInfo` plus top-level `OvrdAutoAckInd`.

The POST mapping is small and self-contained — 19 rows in the workbook covering keys, lien position, pledge configuration, and a handful of supplementary fields.

### 3.1 Required inputs

| ORCA field | FCO field | Mapping notes |
|---|---|---|
| `loanAccountId` (or path parameter `id`) | `AcctCollateralRelInfo.AcctRef.AcctKeys.AcctId` + `.AcctType` | **Derive** from the canonical composite `{AcctId}-{AcctType}`. Split on the last hyphen. `AcctType` must be `LOAN` — Premier rejects pledges against any other account type via this service. Max `AcctId` length: 17. |
| `collateralId` | `AcctCollateralRelInfo.CollateralRef.CollateralKeys.CollateralId` | Direct. Premier collateral record identifier. Max 17. |
| `lienPosition` | `AcctCollateralRelInfo.LienPosition` | Direct. Client-defined integer 1..n serialized as a string. **Required by Premier.** Max 3 characters. |
| `supplementaryData.pledgeRule` | `AcctCollateralRelInfo.PledgeRule` | Pledge basis enum — see §3.3. |
| `supplementaryData.pledgeType` | `AcctCollateralRelInfo.PledgeType` | Required only when `pledgeRule = None` — see §3.3. |

`X-Financial-Institution-Id` is required at the suite level (overview §4.1) and is the tenant discriminator.

### 3.2 `OvrdAutoAckInd` — exception to the suite default

The workbook for this endpoint is explicit (`POST LoanCollateral` row R19) that the adapter should default `ovrdAutoAckInd = false` and only send `true` when an exception-override workflow is explicitly active:

> *"Top-level request flag. When true, Premier auto-acknowledges non-fatal override exceptions and returns them in Status. Adapter should default to false unless an exception-override workflow is explicitly active."*

This is the **opposite** of the suite-wide convention (overview §4.5), which defaults `OvrdAutoAckInd = true` for automated flows. The reasoning is operational: a pledge record is small, infrequent, and consequential — collateral coverage drives risk-weighted assets, regulatory reporting, and recovery on default. It is safer to make exceptions visible to the integrator on this endpoint.

The ORCA caller can override either default by setting `supplementaryData.ovrdAutoAckInd` explicitly. (Note the field name on this endpoint — `ovrdAutoAckInd`, not `ovrdInd` — matches the workbook row literally.)

### 3.3 Pledge rule and pledge type — picking the basis

Two related controls determine what fraction of the collateral's value backs this loan.

**`PledgeRule`** — selects the **basis**:

| Value | Meaning |
|---|---|
| `None` | Pledge is an explicit amount or percent — use `PledgeType` to disambiguate. |
| `Principal` | Pledge equals the loan's outstanding principal balance. Auto-tracks as the loan amortizes. |
| `AvailCreditPlusPrincipal` | For revolving lines: pledge equals available credit plus current principal. |
| `OriginalNoteAmount` | Pledge equals the original note amount, fixed at origination. |

**`PledgeType`** — only consulted when `PledgeRule = None`:

| Value | Activates | ORCA field |
|---|---|---|
| `Amount` | `CollateralPledgeAmt.Amt` | `amounts["PledgeAmount"]` |
| `Percent` | `CollateralPledgePercent` | `coveragePercentage` |

The Banking Hub spec describes `PledgeType` as *"Only applicable when the pledge rule is 'None'"*. The adapter enforces this:

- `pledgeRule = None` AND neither `pledgeType` nor an amount/percent supplied → `422`.
- `pledgeRule ≠ None` AND `pledgeType` supplied → `422` (the field is meaningless against a derivation rule).
- `pledgeType = Amount` AND `coveragePercentage` supplied (or vice versa) → `422`.
- Both `coveragePercentage` and `amounts["PledgeAmount"]` supplied simultaneously → `422` (`CollateralPledgePercent` and `CollateralPledgeAmt` are mutually exclusive at the Premier level too).

Adapter constants on the amount path:

- `CollateralPledgeAmt.CurCode.CurCodeType = "ISO4217-Alpha"`
- `CollateralPledgeAmt.CurCode.CurCodeValue = "USD"`

### 3.4 Supplementary fields

Two additional fields ride through `supplementaryData`:

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.pledgeDate` | `AcctCollateralRelInfo.PledgeDt` | Date the collateral was pledged to this loan. `yyyy-mm-dd`. **Future dates are not supported by Premier** — the adapter rejects future-dated pledges with `422` before the call. |
| `supplementaryData.branchIdent[]` | `AcctCollateralRelInfo.AcctRef.AcctKeys.BranchIdent[]` | Branch identifier(s) associated with the pledging account. Array — Premier accepts multiple values per record. Max 3 characters per element. |

### 3.5 Request example — first lien pledge

A vehicle (`CollateralId = 55412`) pledged to a vehicle loan (`AcctId = 1082111042`, `AcctType = LOAN`) as the first lien, where the entire collateral value backs the loan:

```http
POST /v1/loan-collaterals HTTP/1.1
Host: orca.portx.io
Authorization: Bearer eyJhbGciOi...
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: a1b2c3d4-e5f6-4789-0abc-def012345678

{
  "loanAccountId": "1082111042-LOAN",
  "collateralId":  "55412",
  "lienPosition":  "1",
  "coveragePercentage": 100,
  "supplementaryData": {
    "pledgeRule":   "None",
    "pledgeType":   "Percent",
    "pledgeDate":   "2026-04-15",
    "branchIdent": ["1"],
    "ovrdAutoAckInd": false
  }
}
```

### 3.6 Request example — cross-collateralization second lien

The same collateral (`CollateralId = 55412`) pledged to a second loan (`AcctId = 1082111950`) as the subordinate lien. The senior loan already exists and was already pledged via §3.5; this is a separate POST against the new loan/collateral pair:

```http
POST /v1/loan-collaterals HTTP/1.1
...

{
  "loanAccountId": "1082111950-LOAN",
  "collateralId":  "55412",
  "lienPosition":  "2",
  "amounts":       { "PledgeAmount": "15000.00" },
  "currency":      "USD",
  "supplementaryData": {
    "pledgeRule":  "None",
    "pledgeType":  "Amount",
    "pledgeDate":  "2026-04-15",
    "branchIdent": ["1"]
  }
}
```

The second loan does not get the entire residual — it is pledged for an explicit `$15,000`. The first loan continues to be pledged at 100% of `CurrentValue`. The collateral asset record is unchanged across both pledges.

### 3.7 Request example — derivation rule against a revolving line

A HELOC's pledge tracks `AvailableCredit + Principal` rather than a fixed value:

```http
POST /v1/loan-collaterals HTTP/1.1
...

{
  "loanAccountId": "1082113301-LOAN",
  "collateralId":  "55412",
  "lienPosition":  "1",
  "supplementaryData": {
    "pledgeRule":  "AvailCreditPlusPrincipal",
    "pledgeDate":  "2026-04-15",
    "branchIdent": ["1"]
  }
}
```

`pledgeType` is **not** sent — it would be rejected with `422` because `pledgeRule ≠ None`. `coveragePercentage` and `amounts["PledgeAmount"]` are also not sent — Premier computes the pledge basis from the loan's live `AvailCredit + Principal` directly.

### 3.8 Response shape

The Add Account Collateral Relationship response carries the system-assigned pledge identifier:

```json
{
  "Status": { "StatusCode": "I00000", "Severity": "Info", "SvcProviderName": "Premier" },
  "AcctCollateralRelStatusRec": {
    "AcctCollateralRelKeys": {
      "CollateralKeys": { "CollateralId": "55412" },
      "AcctKeys":       { "AcctId": "1082111042", "AcctType": "LOAN" },
      "AcctCollateralRelIdent": "1"
    },
    "AcctCollateralRelStatus": {
      "AcctCollateralRelStatusCode": "Valid",
      "EffDt": "2026-04-23T14:12:07.432"
    }
  }
}
```

`AcctCollateralRelStatusCode` is constrained by the Banking Hub spec to a single value: `Valid`. The adapter surfaces:

- `relationshipId` — direct from `AcctCollateralRelIdent` (the per-pledge record number).
- `loanAccountId` — `{AcctId}-LOAN` composite from `AcctKeys`.
- `collateralId` — direct from `CollateralKeys.CollateralId`.
- `status` — derived from `AcctCollateralRelStatusCode = "Valid"` → ORCA `Active`.
- `lienPosition`, `coveragePercentage` / `amounts["PledgeAmount"]`, `supplementaryData.pledge*` — echoed from the request.

Note on `relationshipId`: the canonical spec uses `relationshipId` rather than `id` for this resource (and the same for `LoanPartyRelationship`). This is a known canonical-side inconsistency — see [overview §6](../overview.md) and the `loan-spec.md` open items. It does not affect the FCO mapping.

---

## 4. Reading pledge records — loan-scoped projection only

`acctcollateralrelservice` offers **only** `POST /acctcollateralrelservice/collateral/acctcollateral`. There is no Get, no List, no Search, no Update, no Delete endpoint exposed by this service. Premier cannot serve a standalone read or search call for pledge records.

The only way to read pledge data from Premier is **through the parent loan**. The `acctservice` Get Account response for a `LOAN`-type account carries collateral references inside `LoanAcctInfo` — one entry per pledge attached to the loan. Each entry includes the linked `CollateralId`, the `AcctCollateralRelIdent` (pledge record number), `LienPosition`, the pledge configuration (`PledgeRule`, `PledgeType`, `CollateralPledgePercent` or `CollateralPledgeAmt`), and `PledgeDt`. The Get Collateral response carries the symmetric reverse — accounts pledged against a given collateral.

Three practical consequences for the canonical surface:

- **Per-loan listing is achievable** by projecting the loan-side pledge references into `LoanCollateral[]`. **Per-collateral listing is achievable** by projecting the collateral-side pledge references the same way. The projections use the same field map as §3 in reverse. Neither projection is a mapping-workbook task — they are canonical-layer orchestrations. Where they sit in the canonical surface is a design decision: under this tag (`POST /v1/loan-collaterals/byAccountNumber`, `byCollateral`) or under the originating tags (`GET /v1/loans/{id}` with embedded pledges, `GET /v1/collaterals/{id}` with embedded loan references). The current canonical declarations sit under this tag.
- **Standalone pledge lookup is not possible.** `GET /v1/loan-collaterals/{id}` cannot be serviced against Premier because there is no backing inquiry. A `relationshipId` returned by the POST is meaningful inside a loan's projection and inside a collateral's projection, but it is not a reachable canonical resource on its own.
- **No update path. No release path.** Pledge maintenance — lien repositioning, basis change (e.g., promoting a fixed-amount pledge to a tracking pledge after amortization), pledge release on payoff — is not available through `acctcollateralrelservice`. Whether Premier exposes these operations through a different service or through an underlying core flow is outside the scope of this implementation.

These are hard platform limits, not work-to-do items in the mapping workbook.

---

## 5. Common workflows

### 4.1 Originate a secured loan — single asset, single pledge

After `POST /v1/loans` and `POST /v1/collaterals` (covered in [`loans.md`](./loans.md) and [`collaterals.md`](./collaterals.md)), exactly one POST against this endpoint with `lienPosition = "1"`, `pledgeRule = None`, `pledgeType = Percent`, `coveragePercentage = 100`. The most common path. See §3.5.

### 4.2 Cross-collateralize an existing asset against a new loan

Asset already exists in Premier (`CollateralId` known) and is already pledged to one or more existing loans. `POST` once per additional loan with the same `collateralId`, a different `loanAccountId`, and an incremented `lienPosition`. The collateral record is untouched. See §3.6.

### 4.3 Multi-asset pledge against a single loan

`POST` once per asset with the same `loanAccountId` and a different `collateralId` each time. `lienPosition` is per-pledge — a loan with two assets typically has `lienPosition = "1"` against both, since both are first-lien on their respective assets.

### 4.4 Pledge a real-estate asset with margin coverage

Real estate property worth `$625,000` pledged at `80%` coverage (a common LTV-driven origination):

```json
{
  "loanAccountId": "1082114050-LOAN",
  "collateralId":  "55980",
  "lienPosition":  "1",
  "coveragePercentage": 80,
  "supplementaryData": {
    "pledgeRule":  "None",
    "pledgeType":  "Percent",
    "pledgeDate":  "2026-04-15"
  }
}
```

Premier records `CollateralPledgePercent = 80`. Pledged value = `CurrentValue × 80%` = `$500,000`.

---

## 6. Cross-domain references

| Direction | Target | Mechanism                                                                                                                                                                                                                                    |
|---|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| LoanCollateral → Loan | Loan (same domain) | `loanAccountId` is the canonical composite `{AcctId}-LOAN`. Adapter splits into `AcctRef.AcctKeys`.                                                                                                                                          |
| LoanCollateral → Collateral | Collateral (same domain) | `collateralId` is the Premier `CollateralId` directly. No composite.                                                                                                                                                                         |
| LoanCollateral → Party | — | No direct link. Party relationships sit on the loan ([`loan-parties.md`](loan-parties.md)) and on the collateral (`PartyCollateralRelInfo[]` — see [`collaterals.md`](./collaterals.md) §4.2). The pledge record itself carries no party. |

---

## 7. Open items

Tag-scoped open items. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates); domain-level debts in [`loans.md` §7](./loans.md#7-open-items).

### 7.1 Search endpoints — need canonical-layer projection design

The `Loan Collaterals Relationships` tag declares two search endpoints that `acctcollateralrelservice` cannot serve directly (§4): `POST /v1/loan-collaterals/byAccountNumber` (pledges for a loan) and `POST /v1/loan-collaterals/byCollateral` (loans against an asset — the cross-collateralization view). The realistic path is a canonical-layer projection of the loan-GET and collateral-GET responses respectively. Open questions:

- **Where the search endpoints sit.** The current canonical placement is under this tag; an alternative is to expose pledges as embedded subresources on `GET /v1/loans/{id}` and `GET /v1/collaterals/{id}`. Both work — the choice is canonical-side ergonomics.
- **Projection scope.** Whether to return the full pledge record per entry or a lean summary (`{ relationshipId, collateralId, lienPosition, pledgeRule }` for a list view, full record for a detail view).
- **The mapping itself** — the loan-GET / collateral-GET projection of pledge references into `LoanCollateral[]` is not built in the workbook. It would mirror §3 in reverse.

### 7.2 No standalone GET / PATCH / DELETE

`acctcollateralrelservice` does not expose read-by-id, update, or delete operations. This is not a mapping gap that work will close — it is a Premier platform reality.

The operational consequences are real:

- **Lien repositioning.** A subordinate-to-senior promotion (or vice versa) cannot be applied to an existing pledge record through this service.
- **Pledge basis change.** Switching `PledgeRule` from `None` to `Principal` to convert a fixed-amount pledge into a tracking one as a loan amortizes cannot be applied in place.
- **Pledge release on payoff.** When a loan is paid off and the collateral should be released, no `acctcollateralrelservice` operation expresses the release.

Whether Premier exposes these through a different service or through an underlying core operation is outside the scope of this implementation. If Fiserv later adds Update / Delete operations to `acctcollateralrelservice`, this note can be revisited.

### 7.3 No way to see "all pledges for a borrower"

A common servicing question — *show me everything this borrower has on the line* — currently has no end-to-end canonical path. The chain is theoretically navigable: party → loans (via search by borrower) → pledges (via the loan-GET projection in §4) → collateral assets (via collateral-GET). But every link in this chain is currently a debt or a projection that hasn't been built. Resolving the search endpoints in §7.1 is the most direct unlock.

### 7.4 `OvrdAutoAckInd` default differs from the suite-wide convention

The workbook prescribes `OvrdAutoAckInd = false` as the default for this endpoint, contrary to the suite-wide convention of `true` (overview §4.5). Documented in §3.2 and surfaced here as a debt because it represents a local exception that integrators reading the suite-wide convention will easily miss. Worth either lifting the convention or documenting the exception explicitly in the overview.

### 7.5 Field naming inconsistency on the override flag

The workbook (POST LoanCollateral row R19) uses `supplementaryData.ovrdAutoAckInd` for this endpoint, while all other FCO-mapped lending endpoints use `supplementaryData.ovrdInd`. The Premier-side field is `OvrdAutoAckInd` in both cases — the inconsistency is on the ORCA `supplementaryData` path. Either pick a single convention (preferable: `supplementaryData.ovrdInd` matching the rest of the suite, with this endpoint's row updated) or document why this endpoint diverges.
