# Escrows — Tax and Insurance Sub-Accounts

> **Tag:** `Escrows` — Escrow sub-accounts for tax and insurance obligations tied to loans. Supports listing and creation.
> **FCO service:** `escrowservice` — `POST /escrowservice/lending/escrow`
> **Canonical spec:** `ORCA-spec/loan/loan-spec.md` (EscrowAccount resource)
> **Mapping workbook tab:** `POST Escrow`

This document covers the `Escrows` tag: creating an escrow sub-account on an existing loan and, in a future iteration, listing escrows by account. Domain framing and suite-wide conventions (composite keys, `OvrdAutoAckInd`, `supplementaryData` rules, USD-only, error handling) live in [`loans.md`](./loans.md) and the [FCO integration overview](../overview.md) and are only cross-referenced here.

---

## 1. Tag scope and status

| Endpoint | FCO operation | Workbook tab | Status |
|---|---|---|---|
| `POST /v1/escrows` | Add Escrow | `POST Escrow` | **Mapped** |
| Listing / GET / PATCH / DELETE | — | — | **Not supported by FCO** — see §4 |

**Important:** the Fiserv Premier `escrowservice` exposes **only the Add operation**. There is no Get, no List, no Update, no Delete endpoint on `escrowservice`. This is a Premier platform constraint, not a pending task on our side, and it means the ORCA canonical `Escrows` tag — which declares "listing and creation" as in-scope — is only partially serviceable against Premier. Downstream consumers that need to read or maintain escrow data must do so through the parent loan, which exposes `EscrowData[]` on its Get Account response (see §4). There is no standalone escrow read path.

---

## 2. What an escrow is, in Premier terms

An **escrow** in Premier is a sub-account tied to an existing loan — the loan identified by `EscrowInfo.AcctKeys` with `AcctType = LOAN`. The FI collects money into it on the regular payment cycle and pays it out to a named vendor (taxing authority, insurance carrier, HOA manager) on a recurring or scheduled cadence. Premier supports three categories via the `EscrowCategory` enum:

| `EscrowCategory` | Activates | Typical use |
|---|---|---|
| `Taxes` | `EscrowTaxData` block — township, county, state, tax service contract, property value | Property tax escrow |
| `Insurance` | `EscrowInsuranceData` block — term, premium rate, expiration; optional `PMIData` block | Hazard / flood / PMI insurance |
| `Other` | Free-text `Desc` (200 chars) | HOA dues, construction reserves, flex categories |

A single loan can have many escrows — one per tax bill, one per insurance policy, one per HOA fee, and so on. Premier does not cap the number.

Response from Add Escrow carries the system-assigned `EscrowIdent` (the escrow sub-account identifier), its `EscrowStatus` (status code + effective date), and the parent `AcctKeys`.

---

## 3. `POST /v1/escrows` — create an escrow sub-account

**Premier operation:** `POST /escrowservice/lending/escrow`, body shape `EscrowInfo` under the top-level envelope (`EFXHeader`, `OvrdAutoAckInd`, `EscrowInfo`).

### 3.1 Canonical → Premier category translation

ORCA's `EscrowAccount.purpose` carries a richer canonical enum than Premier's `EscrowCategory`. The mapping collapses four ORCA values into Premier's `Insurance`:

| ORCA `purpose` | Premier `EscrowCategory` | Activates |
|---|---|---|
| `PropertyTax` | `Taxes` | `EscrowTaxData` |
| `HazardInsurance` | `Insurance` | `EscrowInsuranceData` |
| `FloodInsurance` | `Insurance` | `EscrowInsuranceData` |
| `PMI` | `Insurance` | `EscrowInsuranceData` + `PMIData` |
| `HOA` | `Other` | Free-text `Desc` |
| `Other` | `Other` | Free-text `Desc` |

The collapse is lossy: a Premier `EscrowCategory = Insurance` does not round-trip back to the original ORCA flavour. To retain the distinction on GET when listing / retrieval is added, the adapter will need to promote the canonical purpose into `supplementaryData.purpose` on write and echo it on read.

### 3.2 Required inputs

From the `POST Escrow` workbook tab and the Add Escrow spec:

| ORCA field | FCO field | Mapping notes |
|---|---|---|
| `loanAccountId` | `EscrowInfo.AcctKeys.AcctId` + `AcctKeys.AcctType` | Derive. Split the canonical composite `{AcctId}-LOAN`. `AcctType` must be `LOAN`. Max `AcctId` length: 15. |
| `purpose` | `EscrowInfo.EscrowCategory` | Enum (table above). The Banking Hub schema marks `EscrowCategory` as `Required: false` but the field description says **"Required field"** — treat as required. |
| `supplementaryData.disburse.payee.vendorId` | `EscrowInfo.DisburseData.DisburseTo` | User-defined vendor number. **Required by Premier** even though the schema marks it optional. Max 6 chars. |
| `supplementaryData.disburse.method` | `EscrowInfo.DisburseData.DisburseMethod` | Enum (table below). Required by Premier. |
| `supplementaryData.disburse.amtUpdateOption` | `EscrowInfo.DisburseData.DisburseAmtUpdateOption` | Enum (`NoUpdate`, `Automatic`, `AtDisburse`). Required by Premier. |

The adapter additionally sets two constants:

- `EscrowCoverageAmt.CurCode.CurCodeType = "ISO4217-Alpha"`
- `EscrowCoverageAmt.CurCode.CurCodeValue = "USD"`

And the tenant-level flag from the ORCA request:

- `OvrdAutoAckInd` from `supplementaryData.ovrdInd` (defaults to `true` for automated flows — see overview §4.5).

### 3.3 Amounts

| ORCA field | FCO field | Applies when |
|---|---|---|
| `openingBalance` | `EscrowInfo.EscrowCoverageAmt.Amt` | `EscrowCategory = Insurance` (represents the insured amount). For Taxes / Other, the adapter may surface as initial collection amount. |
| `projectedMonthlyContributionAmount` | `EscrowInfo.DisburseData.DisburseAmt.Amt` | Next scheduled disbursement amount. Used as the seed for periodic disbursement. |
| `supplementaryData.tax.propertyValue` | `EscrowInfo.PropertyValueAmt.Amt` | `EscrowCategory = Taxes` only. |

### 3.4 Disbursement — the `RecurRule` ↔ `DisburseSched` exclusivity

Premier offers **two mutually exclusive** ways to express the payout cadence. The adapter rejects with `422` when both are populated.

**Option A — recurrence rule (`DisburseData.TimeFrame.RecurRule[]`)**, for calendar-cadence disbursement (monthly, quarterly, yearly…):

| ORCA field | FCO field | Values |
|---|---|---|
| `supplementaryData.disburse.recurrence.type` | `DisburseData.TimeFrame.RecurRule[].RecurType` | `None`, `Monthly`, `BiMonthly`, `SemiMonthly`, `Weekly`, `BiWeekly`, `Yearly`, `Quarterly`, `SemiYearly` |
| `supplementaryData.disburse.recurrence.interval` | `DisburseData.TimeFrame.RecurRule[].RecurInterval` | 1–9. Interpreted against `RecurType` — e.g., `Yearly` + interval `2` = every 2 years. Default `1`. |
| `supplementaryData.disburse.nextDisbursementDate` | `DisburseData.NextDisburseDt` | `yyyy-mm-dd`. Either this or `DisburseSched[]` is required. |

**Option B — explicit schedule (`DisburseData.DisburseSched[]`)**, for fixed-date disbursement (property tax installments on specific dates, staggered insurance premium payments):

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.disburseSched[].schedId` | `DisburseData.DisburseSched[].DisburseSchedIdent` | 1–4. Up to **four** schedules per escrow. |
| `supplementaryData.disburseSched[].date` | `DisburseData.DisburseSched[].DisburseDt` | `yyyy-mm-dd`. |
| `supplementaryData.disburseSched[].amount` | `DisburseData.DisburseSched[].DisburseAmt.Amt` | Schedule-specific amount. |

When `DisburseSched[]` is present, it overrides the recurrence rule. The workbook's guidance (`POST Escrow` R23, R28) is explicit: **provide one, not both**.

### 3.5 Disbursement method — auto-payout codes

`DisburseData.DisburseMethod` (required by Premier) controls whether the FI auto-draws the vendor payment or requires a human step:

| Code | Behaviour |
|---|---|
| `N` | No auto-disbursement — escrow disbursement transactions are not generated automatically. |
| `Y` | Auto — escrow disbursement transactions are generated automatically each cycle. |
| `R` | Auto when released — an analyst reviews and releases; the disbursement then auto-posts. |
| `P` | Pending — disbursement is queued; additional account information must be supplied; must ultimately resolve to `R`. |
| `S` | Auto until note paid off — auto-disbursement continues until the parent loan is paid off. |
| `F` | Force payout this update — single-shot override on this update only. |

The ORCA canonical layer does not attempt to normalize these into a canonical enum — the values ride through `supplementaryData.disburse.method` verbatim. This is a deliberate call: the semantics are FI-operational rather than transactional.

### 3.6 Category-specific clusters

#### Taxes — `EscrowTaxData`

Active only when `EscrowCategory = Taxes`.

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.tax.townshipCode` | `EscrowInfo.EscrowTaxData.TownshipCode` | FI-configured township identifier. |
| `supplementaryData.tax.county` | `EscrowInfo.EscrowTaxData.County` | Max 32. |
| `supplementaryData.tax.state` | `EscrowInfo.EscrowTaxData.StateProv` | ISO 3166-2:US. |
| `supplementaryData.tax.serviceContract` | `EscrowInfo.EscrowTaxData.TaxServiceData.ServiceContract` | Tax service contract number (max 30). |
| `supplementaryData.tax.propertyValue` | `EscrowInfo.PropertyValueAmt.Amt` | Stated property valuation. |

#### Insurance — `EscrowInsuranceData`

Active only when `EscrowCategory = Insurance`.

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.insurance.term.count` | `EscrowInfo.EscrowInsuranceData.Term.Count` | Max 999. |
| `supplementaryData.insurance.term.units` | `EscrowInfo.EscrowInsuranceData.Term.TermUnits` | `Month`, `Years`. Required when `Count` present. |
| `supplementaryData.insurance.premiumRate` | `EscrowInfo.EscrowInsuranceData.PremiumPct` | Percent — used to calculate insurance amount. |
| `supplementaryData.insurance.expirationDate` | `EscrowInfo.EscrowExpDt` | `yyyy-mm-dd`. Insurance-policy expiration (distinct from `ExpDt`, which is the escrow-record auto-delete date — see §3.9). |

#### PMI — `PMIData`

Active only alongside `EscrowCategory = Insurance` when the canonical `purpose = PMI`.

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.pmi.companyCode` | `EscrowInfo.PMIData.CompanyIdent` | Numeric, max 2. |
| `supplementaryData.pmi.reportingCode` | `EscrowInfo.PMIData.ReportingCode` | Numeric, max 2. Drives stock reporting, customer notification, account updates. |

#### Other — free-text description

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.description` | `EscrowInfo.Desc` | Max 200. Applicable only when `EscrowCategory = Other`. |

### 3.7 Review data

Escrow analysis — the periodic review that checks collected funds against expected disbursements — runs on its own cadence, independent of the disbursement cadence:

| ORCA field | FCO field | Values |
|---|---|---|
| `supplementaryData.review.frequencyType` | `EscrowInfo.ReviewData.ReviewFrequency.RecurType` | `None`, `Monthly`, `Quarterly`, `SemiYearly`, `Yearly` |
| `supplementaryData.review.frequencyInterval` | `EscrowInfo.ReviewData.ReviewFrequency.RecurInterval` | Default `1` |
| `supplementaryData.review.nextReviewDate` | `EscrowInfo.ReviewData.NextReviewDt` | `yyyy-mm-dd` |

Analysis-cycle behaviour is controlled at the escrow level by `IncEscrowAnalysisInd` (whether this escrow participates in analysis) and `CushionPmtNum` (0–99 months of reserve). Both ride through `supplementaryData.includeInAnalysis` and `supplementaryData.cushionPaymentMonths`.

### 3.8 Payee address and agent

The vendor to whom Premier pays out requires an address record that already exists in Premier (same `AddressIdent`-based link the Loan and Party domains use). The adapter hard-codes the address type:

| ORCA field | FCO field | Notes |
|---|---|---|
| `supplementaryData.disburse.payee.addressId` | `EscrowInfo.DisburseData.PostAddr.AddressIdent` | Must reference an existing Premier address record. Max 17. |
| *(adapter constant)* | `EscrowInfo.DisburseData.PostAddr.AddrType = "Primary"` | Adapter always sends `Primary`. |
| `supplementaryData.disburse.payee.agentId` | `EscrowInfo.DisburseData.AgentId` | Insurance agent identifier. Applicable only when `EscrowCategory = Insurance`. Max 6. |
| `supplementaryData.disburse.refNum` | `EscrowInfo.DisburseData.DisburseRefNum` | For `Taxes` = property identification; for `Insurance` = policy number. Max 60. |

### 3.9 Expiration and lifecycle

Two different "expiration" concepts, easily confused:

- **`EscrowExpDt`** (`supplementaryData.insurance.expirationDate`) — the insurance policy expiration date. Drives business logic — when to prompt for renewal documentation.
- **`ExpDt`** (`supplementaryData.expirationDate`) — the date on which Premier **auto-deletes** the escrow record. If not provided, the escrow is retained until manually deleted.

The adapter keeps these in separate `supplementaryData` paths to avoid collision.

### 3.10 Client-defined data

Standard Premier flex-field pattern — four fields per entry, array of entries:

| ORCA field | FCO field |
|---|---|
| `supplementaryData.clientDefinedData[].dataId` | `EscrowInfo.ClientDefinedData[].DataIdent` (max 5) |
| `supplementaryData.clientDefinedData[].value` | `EscrowInfo.ClientDefinedData[].Value` (max 40; must match `EnumValue` for DropDown flex fields) |
| `supplementaryData.clientDefinedData[].dataLength` | `EscrowInfo.ClientDefinedData[].DataLength` |
| `supplementaryData.clientDefinedData[].expirationDate` | `EscrowInfo.ClientDefinedData[].ExpDt` (`yyyy-mm-dd`) |

### 3.11 Request example — tax escrow on a mortgage

```http
POST /v1/escrows HTTP/1.1
Host: orca.portx.io
Authorization: Bearer eyJhbGciOi...
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: e1d2c3b4-a567-4890-b123-456789abcdef

{
  "loanAccountId": "1082111042-LOAN",
  "purpose": "PropertyTax",
  "openingBalance": "2400.00",
  "currency": "USD",
  "projectedMonthlyContributionAmount": "200.00",
  "supplementaryData": {
    "ovrdInd": true,
    "escrowType": "10",
    "includeInAnalysis": true,
    "cushionPaymentMonths": 2,
    "disburse": {
      "payee": {
        "vendorId":  "100254",
        "addressId": "2046189"
      },
      "refNum":  "APN-123-456-789",
      "method":  "Y",
      "recurrence": { "type": "SemiYearly", "interval": 1 },
      "nextDisbursementDate": "2026-11-01",
      "amtUpdateOption":  "Automatic",
      "dateUpdateOption": "AtDisburse"
    },
    "tax": {
      "townshipCode":    "101",
      "county":          "San Francisco",
      "state":           "CA",
      "serviceContract": "TSC-2026-0001",
      "propertyValue":   "625000.00"
    },
    "review": {
      "frequencyType":     "Yearly",
      "frequencyInterval": 1,
      "nextReviewDate":    "2027-04-15"
    }
  }
}
```

### 3.12 Request example — PMI escrow

```http
POST /v1/escrows HTTP/1.1
Host: orca.portx.io
Authorization: Bearer eyJhbGciOi...
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: e1d2c3b4-a567-4890-b123-456789abcdef

{
  "loanAccountId": "1082111042-LOAN",
  "purpose": "PMI",
  "openingBalance": "1500.00",
  "currency": "USD",
  "projectedMonthlyContributionAmount": "85.00",
  "supplementaryData": {
    "ovrdInd": true,
    "disburse": {
      "payee": { "vendorId": "200773", "agentId": "AG007", "addressId": "2046412" },
      "refNum": "PMI-POLICY-4471-X",
      "method": "Y",
      "recurrence": { "type": "Monthly", "interval": 1 },
      "nextDisbursementDate": "2026-05-15",
      "amtUpdateOption":  "AtDisburse",
      "dateUpdateOption": "Automatic"
    },
    "insurance": {
      "term": { "count": 12, "units": "Month" },
      "premiumRate":    0.0062,
      "expirationDate": "2027-04-30"
    },
    "pmi": {
      "companyCode":   "12",
      "reportingCode": "04"
    }
  }
}
```

### 3.13 Response shape

Premier's `201 Created` response is lean — the adapter echoes the composite loan key, the assigned escrow identifier, and the escrow record status:

```json
{
  "Status": { "StatusCode": "I00000", "StatusDesc": "Success", "Severity": "Info", "SvcProviderName": "Premier" },
  "EscrowStatusRec": {
    "EscrowKeys": {
      "AcctKeys":       { "AcctId": "1082111042", "AcctType": "LOAN" },
      "EscrowCategory": "Taxes",
      "EscrowIdent":    "1"
    },
    "EscrowStatus": {
      "EscrowStatusCode": "Valid",
      "EffDt":            "2026-04-23T14:12:07.432"
    }
  }
}
```

The adapter exposes the ORCA canonical response `EscrowAccount` with:

- `id` — composite `{AcctId}-{AcctType}-{EscrowIdent}` (the loan composite suffixed by `EscrowIdent`, since Premier escrows are scoped to a loan, not globally).
- `loanAccountId` — the loan composite `{AcctId}-LOAN`.
- `purpose` — echoed from the request (the lossy canonical-to-Premier collapse is already applied; the request-side `purpose` is kept via `supplementaryData.purpose`).
- `status` — `EscrowStatus.EscrowStatusCode` (`Valid` → `Active`) and `EffDt`.
- Other fields — echoed from the request.

Note: the escrow-id composite scheme is the adapter's proposal for how a canonical `EscrowAccount.id` should be shaped. Because `escrowservice` does not expose a GET-by-id, the id is used only on the POST response and as a reference key on the parent loan's `EscrowData[]` projection (see §4). It is never the path parameter of a FCO read call.

---

## 4. Reading escrows — loan-scoped projection only

`escrowservice` offers **only** `POST /escrow`. There is no Get, no List, no Update, no Delete endpoint exposed by this service. The ORCA canonical tag declares listing in scope, but Premier cannot serve a standalone listing or retrieval call for escrow records.

The only way to read escrow data from Premier is **through the parent loan**. The `acctservice` Get Account response for a `LOAN`-type account carries an `EscrowData[]` array under `LoanAcctInfo`, with one entry per escrow attached to the loan. Each entry echoes the full escrow record — category, coverage amount, disbursement data, category-specific clusters, review data, and the `EscrowIdent`.

This has three practical consequences for the canonical surface:

- **Per-loan listing is achievable** by projecting `LoanAcctInfo.EscrowData[]` into a canonical `EscrowAccount[]` response. The projection uses the same field map as §3 in reverse. This projection is not a mapping-workbook task — it's a canonical-layer orchestration that would be defined in the Loans-tag GET, not under the Escrows tag.
- **Standalone escrow lookup is not possible.** `GET /v1/escrows/{id}` cannot be serviced against Premier because there is no backing inquiry. The canonical `id` composite (§3.13) is a key used to locate the record inside the loan's projection — not an argument to a FCO call.
- **No update path.** Escrow maintenance (analysis-driven cushion changes, disbursement rescheduling, vendor updates, expiration extensions) is not available through `escrowservice`. If Premier offers an update path through a different service on the FI's installation, it is not in the Banking Hub endpoint PDFs reviewed for this implementation.

These are hard platform limits, not work-to-do items in the mapping workbook.

---

## 5. Cross-domain references

| Direction | Target | Mechanism |
|---|---|---|
| Escrow → Loan | Loan (same domain) | `loanAccountId` is the canonical composite `{AcctId}-LOAN`. Adapter splits into `EscrowInfo.AcctKeys` on the Premier side. |
| Escrow → Party | Party (read-only, via loan) | Premier does not surface a party relationship on the escrow record itself. The escrow inherits its obligor set from the parent loan. No direct ORCA `→ Party` link on `EscrowAccount`. |
| Escrow → Money Movement | Money Movement | Escrow disbursements (to the named vendor) and escrow collections (from the borrower's payment) flow through the money-movement tag. The link is operational, not structural — it appears in loan transactions, not in escrow payload. |
| Escrow → Document | — | Out of scope for this implementation. |

---

## 6. Open items

Tag-scoped open items. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates); domain-level debts in [`loans.md` §7](./loans.md#7-open-items).

### 6.1 Listing endpoint — needs canonical-layer projection design

The `Escrows` tag declares listing in scope but `escrowservice` does not support it (§4). The realistic path is a canonical-layer projection of `LoanAcctInfo.EscrowData[]` on the parent loan's Get Account response. Open questions:

- Does the canonical endpoint sit under the **Escrows** tag (`POST /v1/escrows/byAccountNumber`) or under the **Loans** tag (`GET /v1/loans/{id}/escrows` as a subresource)? Both are coherent.
- Projection depth: return the full escrow record or a lean `EscrowSummary`?
- The projection mapping itself — `LoanAcctInfo.EscrowData[]` → `EscrowAccount[]` — has not been built in the workbook. It would mirror the POST mapping (§3) in reverse.

### 6.2 No standalone GET / PATCH / DELETE

`escrowservice` does not expose read, update, or delete operations. This is not a mapping gap that work will close — it is a Premier platform reality. The canonical endpoints for individual escrow retrieval or maintenance therefore cannot be served against Premier today. If Premier later adds these operations to `escrowservice`, or if an alternate service is identified, this note can be revisited.

### 6.3 Canonical `purpose` collapse is lossy

`PropertyTax`, `HazardInsurance`, `FloodInsurance`, `PMI` all map to Premier `EscrowCategory = Insurance` or `Taxes`, losing the original canonical flavour. For the loan-GET projection (§4) to return the original ORCA `purpose`, the adapter must:

- Stash the original canonical `purpose` in `supplementaryData.purpose` on every POST so the projection can echo it.
- Decide how to handle records created outside ORCA (where `supplementaryData.purpose` is absent). Derivation heuristics: `PMIData` presence → `PMI`; flood vs hazard cannot be reliably derived — default to `HazardInsurance` with a note that it may be overridden, or surface as generic `Insurance` using `Other` as a fallback.

### 6.4 Escrow id composite scheme not externally validated

The proposed canonical `id = {AcctId}-{AcctType}-{EscrowIdent}` (§3.13) is consistent with the account composite convention and is the only shape that uniquely identifies a Premier escrow record (since `EscrowIdent` is scoped within the loan). It has not been validated end-to-end because no read path exercises it yet; the shape becomes contractually binding once the loan-GET projection (§6.1) is implemented.

### 6.5 `EscrowExpDt` vs `ExpDt` naming collision

Premier exposes two distinct expiration dates with nearly identical names:

- `EscrowExpDt` — the insurance policy's expiration (business data).
- `ExpDt` — the escrow record's auto-delete date (retention control).

Both ride through `supplementaryData`, in separate paths (`supplementaryData.insurance.expirationDate` and `supplementaryData.expirationDate`). The risk of confusion on the integrator side is real — onboarding documentation should flag this explicitly.

### 6.6 Workbook rows not yet surfaced

The `POST Escrow` tab carries the RelationshipMgr and ReportGroupCode fields in the Banking Hub spec but not as rows in the workbook. If used, these would live under `supplementaryData.relationshipManagers[]` and `supplementaryData.reportGroupCode` per the Loan-domain precedent — confirm before promoting to documentation.

### 6.7 `DisburseMethod` code set has no canonical equivalent

The single-letter codes (`N`, `Y`, `R`, `P`, `S`, `F`) are FI-operational and ride through `supplementaryData.disburse.method` verbatim. If at some point a canonical `autoDisbursement.mode` enum is proposed, the mapping is non-trivial — `R` and `P` are two points on a release-workflow axis that canonical likely would not distinguish.
