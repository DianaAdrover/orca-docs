# Lending — FCO Integration

> **Canonical spec:** `ORCA-spec/loan/loan-spec.md`
> **Mapping workbook:** `ORCA_Lending_FCO.xlsx`
> **FCO services used:** Add / Get / Update Account (`AcctType = LOAN`) · Add / Get / Update Collateral · Add Account-Collateral-Relationship · Get / Update Party-Account-Relationship · Add Escrow
> **Status:** Mature — most write and read paths mapped; searches, balances, and transactions remain canonical-side gaps. Escrow GET/PATCH are not available from `escrowservice` and are therefore out of reach on Premier.

---

## 1. Overview

The ORCA Loan API exposes a canonical surface for loan origination and servicing at US financial institutions — loans as first-class resources with pledged collateral, escrow sub-accounts, party relationships, and transaction history. This document describes how that canonical surface is realized on top of Fiserv Premier v11.0 via Banking Hub.

Design decisions that are canonical ORCA (polymorphic collateral discriminator, keyed `amounts{}` / `dates{}` maps, `Request` vs. full entity schemas, `POST /…/by{Criteria}` search idiom, JSON Merge Patch for PATCH) are covered in the canonical loan spec and are not repeated here. What **is** covered here:

- How Premier structures lending, and how that structure maps to ORCA's resource model.
- FCO-specific constraints and enum translations that the canonical spec does not describe.
- The current coverage of each mapped endpoint, with pointers to the per-endpoint documentation.
- What is not yet mapped (§7).

Everything that follows is derived from the lending mapping workbook and the Banking Hub endpoint PDFs listed above. Conventions that apply suite-wide — composite `{AcctId}-{AcctType}` keys, USD-only / `ISO4217-Alpha`, `OvrdAutoAckInd` semantics, `supplementaryData` path convention, error handling, date formats — are documented in the top-level [FCO integration overview](../overview.md) §4 and only referenced from here.

---

## 2. Principal characteristics (FCO-specific)

### 2.1 A loan is an "account" with `AcctType = LOAN`

Premier does not have a separate "loan" service. Loans, deposits, and GL accounts are all served by the same FCO operations (`Add Account`, `Get Account`, `Update Account`), discriminated by the `AcctType` field on `AcctKeys`:

```
AcctType ∈ { DDA, SDA, CDA, LOAN, DDL, GLA, SDB }
```

For every lending operation `AcctType` is set to `LOAN` explicitly. Two practical consequences follow from this "loan-is-an-account" model:

1. **The loan body lives under `LoanAcctInfo`** on the Add / Get / Update Account request and response. The same top-level envelope (`AcctKeys`, `AcctStatus`, `OvrdAutoAckInd`) used by deposit accounts applies — Premier discriminates the body by `AcctType`, not by service.
2. **The pledged-collateral link and the party relationship are each served by their own dedicated FCO service**, not embedded inside the Account service. Writing a loan end-to-end therefore touches multiple independent services.

Wherever the canonical ORCA `loanAccountId` is used, it maps to the composite `{AcctId}-LOAN`. See overview §4.2.

**Lending-domain FCO services.** Five Banking Hub services back the lending domain, each with its own path:

| FCO service | Path | Verb(s) | Backs canonical resource |
|---|---|---|---|
| Account | `/acctservice/acctmgmt/accounts` | `POST` (Add) · `PUT` (Update) · `POST .../secured` (Get) | `LoanAccount` (discriminated by `AcctType = LOAN`) |
| Collateral | `/collateralservice/collateral/collateral` | `POST` (Add) · `PUT` (Update) · `POST .../secured` (Get) | `Collateral` (polymorphic) |
| Account-Collateral-Relationship | `/acctcollateralrelservice/collateral/acctcollateral` | `POST` (Add) | `LoanCollateral` (pledge record) |
| Party-Account-Relationship | `/partyacctrelservice/partyacctrel/partyacctrel` | `PUT` (Update) · `POST .../secured` (Get) | `LoanPartyRelationship` |
| Escrow | `/escrowservice/lending/escrow` | `POST` (Add) | `EscrowAccount` |

`POST .../secured` is Premier's idiom for read operations on protected resources (a POST body is used to carry the query keys). The Party-Account-Relationship service is the same service used for deposit-account party relationships; the mapping workbook scopes it to loans through the `AcctType = LOAN` key. The Account-Collateral-Relationship, Collateral, and Escrow services are dedicated: no other account type routes through them.

### 2.2 Product-driven origination

Premier leans heavily on `LoanAcctInfo.ProductIdent`: the product identifier drives the rate table, accrual method, fee structure, schedule templates, and default field set for the new loan. The adapter requires `productId` on every create — it is the single most consequential field in a POST Loan request.

Canonical ORCA `loanType` (Mortgage, HELOC, Auto, Personal, Student, CommercialTerm, CRE, Construction, LOC, Boat, RV, Equipment, SBA, Other) is **not** an FCO field. It is derived at GET time by looking up the product description associated with `ProductIdent` and mapping that description into a canonical value. Every FI ships its own product catalogue, so `loanType` derivation requires an FI-specific mapping table — see overview §4.7 and §7 below.

### 2.3 Account identification — portfolio, credit line, and account number

Premier carries multiple account-level identifiers under `LoanAcctInfo.AcctIdent[]`, each discriminated by `AcctIdentType`. Three are consequential at origination:

| `AcctIdentType` | ORCA canonical | Purpose |
|---|---|---|
| `PORT` | `portfolioId` | Portfolio account to which the new loan is attached. Required workflow; Premier auto-assigns from the portfolio if absent. |
| `CLOC` | `identifiers["CLOC"]` | Credit-line account number, when a loan is drawn against an existing credit line. Send in place of portfolio account number. |
| `AcctNum` | `identifiers["AcctNum"]` | Account number to assign to the new loan. If absent, Premier generates one. |

On GET, every additional `AcctIdent[]` entry beyond `PORT` and `AcctNum` is surfaced in the canonical `identifiers{}` keyed map using `AcctIdentType` as the key (`COMMITMENT`, `CUSIP`, `ABA`, …).

### 2.4 Party-to-loan relationships — seeded at create, maintained via a separate service

ORCA exposes loan-party relationships as a standalone resource at `/v1/loan-parties`, while Premier splits the lifecycle:

- **At create time**, parties are seeded inline in the POST Loan request as `PartyAcctRelInfo[]`. At least one party with `PartyAcctRelOrder = "First"` is mandatory.
- **After create**, parties are read and modified through a separate service — `Get / Update Party-Account-Relationship` — which is what powers `GET /v1/loan-parties/{id}` and `PATCH /v1/loan-parties` in ORCA.

Two mapping points worth surfacing here:

**Role translation (lossy in one direction).** Premier `PartyAcctRelType` and ORCA `loanParty[].role` are related by a small lookup table:

| Premier `PartyAcctRelType` | ORCA `role` (GET direction) | ORCA `role` (POST/PATCH direction) |
|---|---|---|
| `OwnerSigner` | `Borrower` | (from `Borrower`) |
| `Signer` | `CoBorrower` | (from `CoBorrower`) |
| `CoSigner` | `CoBorrower` | — |
| `Guarantor` | `Guarantor` | (from `Guarantor`) |
| `Owner` | `Owner` | (from `Owner`) |
| `Trustee` / `Executor` / `Custodian` / `Fiduciary` / `DoingBusinessAs` / `Beneficiary` | same | same |

`Signer` and `CoSigner` both collapse to ORCA `CoBorrower` on GET. The POST/PATCH mapping picks `Signer` for `CoBorrower` — the original distinction is not recoverable.

**PATCH is full-replace, not merge.** `Update Party-Account-Relationship` is a PUT-style call: the array sent is the complete set of parties that will remain on the loan afterwards. Parties omitted from the array **are removed**. Premier constrains every update to contain at least one party with `PartyAcctRelOrder = "First"`. Full detail is in [`loan-parties.md`](./loan-parties.md).

### 2.5 Polymorphic collateral — seven Premier types

`CollateralInfo.CollateralType` is a strict enum on both sides. The canonical ORCA types and Premier types line up 1:1 but two use different names:

| ORCA `collateralType` | Premier `CollateralType` | Notes |
|---|---|---|
| `Vehicle` | `Vehicle` | Covers autos, motorcycles, vessels (Hull ID), aircraft. |
| `RealEstate` | `Property` | Name divergence. |
| `OtherPhysicalAsset` | `OtherProperty` | Name divergence. Covers equipment, inventory, A/R. |
| `LifeInsurance` | `LifeInsurance` | Face value and cash surrender value tracked separately. |
| `DepositAccount` | `DepositAccount` | Cash-secured loans; pledges a DDA/SDA/CDA. |
| `Commodity` | `Commodity` | Stocks, bonds, mutual funds; CUSIP tracked. |
| `Other` | `Basic` | Name divergence. Premier's generic / free-text category. |

Each `CollateralType` activates a type-specific Premier section: `VehicleData`, `RealEstateData`, `LifeInsuranceData`, `DepositAcctCollateralData`, `CommodityData`, or free-text `CollateralDesc` for `Basic`. Canonical ORCA uses `allOf` composition over a `CollateralCommonFields` base; the FCO mapping pulls type-specific subsets into the matching Premier section.

Common collateral fields (identification, party relationships, address, amounts, dates, appraisal data, review cycle) live in `CollateralInfo` at the top level and apply regardless of `CollateralType`.

### 2.6 The loan-collateral pledge is a first-class resource

Premier does not embed pledged assets inside the loan — the link is a separate record (`AcctCollateralRelInfo`) served by the Add Account-Collateral-Relationship operation. This aligns naturally with ORCA's `/v1/loan-collaterals` resource. Three fields of note:

- **`LienPosition`** — integer 1..n. Required by Premier, client-defined.
- **`PledgeRule`** — `None | Principal | AvailCreditPlusPrincipal | OriginalNoteAmount`. Selects the pledge basis.
- **`PledgeType`** — `Amount | Percent`. Applicable only when `PledgeRule = None`. Determines whether `coveragePercentage` (ORCA) routes to `CollateralPledgePercent` or whether `amounts["PledgeAmount"]` routes to `CollateralPledgeAmt`.

A single collateral asset can be pledged to multiple loans (cross-collateralization) by creating multiple relationship records — the collateral itself is untouched.

### 2.7 Escrow attaches to a loan account

Escrows are tax, insurance, or "other" sub-accounts on an existing loan. The FCO Add Escrow operation takes `EscrowInfo.AcctKeys` pointing at the loan (`AcctType = LOAN` is required), then layers category-specific data:

- **`EscrowCategory = Taxes`** activates `EscrowTaxData` (township, county, state, tax service contract, property value).
- **`EscrowCategory = Insurance`** activates `EscrowInsuranceData` (term, premium rate, expiration) plus optional `PMIData`.
- **`EscrowCategory = Other`** requires a free-text `Desc` (HOA fees, flex categories).

ORCA's `purpose` field carries a richer canonical value set (`PropertyTax`, `HazardInsurance`, `FloodInsurance`, `PMI`, `HOA`, `Other`) that collapses into Premier's three-value enum per the POST Escrow mapping. Disbursement is mutually exclusive — either `TimeFrame.RecurRule[]` or `DisburseSched[]`, never both.

### 2.8 Payment scheduling — regular vs. alternate segments

`LoanAcctInfo.PmtSched[]` supports up to four segments per loan. Premier's schema overloads the same array for two semantically different uses, and the distinction is not obvious from the field names alone:

- **Regular segments** define sequential phases of the loan timeline. They have no `PmtAmtOption` and no `NumberOfTimes`. Their `Occurrences` run back-to-back in time; summing `Occurrences` across all regular segments equals the total loan term.
- **Alternate segments** are overlays on top of regular segments. They are identified by the presence of `PmtAmtOption` (e.g., `InterestOnly`) and/or `NumberOfTimes`. They **do not add time** — they override the payment behaviour for a portion of the regular schedule.

Consequence: `loanTerm.value` is derived from regular-segment `Occurrences` only. Alternate-segment `Occurrences` must be excluded from the sum or the derived term will be inflated. Full treatment is in [`loans.md`](./loans.md).

Balloon loans use `RecurType = Maturity` on the final regular segment. Mixed-schedule examples (e.g., 24 interest-only + 119 amortizing + 1 balloon) fit inside the four-segment limit.

### 2.9 Interest rate — fixed and variable

The current rate and accrual configuration live at the top of `LoanAcctInfo`:

- `LoanAcctInfo.Rate` — current/contract rate as a decimal percentage.
- `LoanAcctInfo.IntRateData.AccrualMethod` — `PrincipalAndInterest`, `PrincipalPlusInterest`, `Amortized`, `Rule78th`, `AddOnInterest`, `NegativeAmortization`, `Simple`.
- `LoanAcctInfo.IntRateData.DailyAccrual` — `Actual365`, `Actual360`, `Standard360`.

The combination of `AccrualMethod` + `DailyAccrual` selects the effective calculation method. Combined with `RevolvingLoanCode` (`SingleAdvance` | `Revolving`), it is the primary signal used to derive ORCA's canonical `amortizationType` (requires an FI mapping table — see §7).

Variable-rate behaviour lives in `LoanAcctInfo.RateChangeData[]` (array — some products support a secondary adjuster):

| Field | Purpose |
|---|---|
| `VarianceFactorType` | `Variance`, `Factor`, `IndexPlus`, `Fixed`, `ScheduledRate` |
| `RateVariance` | Spread/margin added to the index |
| `RateFactor` | Percentage of index rate applied |
| `FloorRate` / `CeilingRate` | Rate floor and ceiling |
| `RateChangeRecurType` | `None`, `Monthly`, `Quarterly`, `SemiYearly`, `Yearly`, `Once`, `Maturity` |
| `NextRateChangeDt` | Next rate change date (only when RecurType ≠ None) |
| `RoundingOption` | `None`, `Up`, `Down`, `NearestEighth`, `RoundDown` |

These fields are all extensions in ORCA — they ride through `supplementaryData.rateChangeData[]` because canonical ORCA's `Interest` cluster is deliberately leaner.

### 2.10 Specialized loan data — HMDA, SBA, Student, Dealer, Credit Insurance

Premier supports several specialized loan program clusters that do not have canonical ORCA equivalents. All of them ride through `supplementaryData`:

- **HMDA / CRA** — `LoanAcctInfo.HomeMortgageDisclosure` (mortgage type, improvement code, property state, census tract, mortgage reporting program designations, CRA reporting indicator). Required for HMDA-reportable mortgages.
- **SBA** — `LoanAcctInfo.SBAData` (status, guaranty purchase number). Applicable only for SBA loans.
- **Student loan** — `LoanAcctInfo.StudentLoanData` (type code, status, override rate for in-school deferment).
- **Dealer** — `LoanAcctInfo.Dealer[]` (dealer ID, reserve type, reserve rate, reserve amount). Required when `DirectIndirectCode = Dealer`.
- **Credit insurance** — `LoanAcctInfo.CreditInsurance[]` (credit life, disability, involuntary unemployment, GAP). One entry per coverage type; carries its own premium calculation method (`SinglePremium`, `MonthlyOutstanding`, `MonthlyOriginal`).

All of these are FI-configurable — enum value sets and rate plans come from Premier LAS specifications and vary by institution.

### 2.11 UCC filing — one `CollateralFilingData`, many `FilingHistory[]`

Premier allows **exactly one** `CollateralFilingData` instance per collateral record. Multiple filing events (original UCC-1, continuations every five years, amendments, terminations) are tracked within the single `FilingData.FilingHistory[]` child array, not as separate filing records.

ORCA's canonical `PhysicalAssetCollateral.uccFilings[]` is flat — a list of filing events. The FCO adapter preserves the first event (`CollateralFilingData.FilingDt`, `.FilingNum`, `.FilingAmendmentType`) at the `CollateralFilingData` level and emits every subsequent event through `CollateralFilingData.FilingHistory[]`. The roundtrip between a flat ORCA list and Premier's 1+N nested shape is the single most intricate part of the collateral mapping — details in [`collaterals.md`](./collaterals.md).

### 2.12 Heavy `supplementaryData` footprint

Canonical ORCA's loan model is deliberately lean: `LoanAccount` promotes only fields that are universal across cores. Premier carries considerably more configuration per loan (accrual method, rate change behaviour, late-fee configuration, notice delivery rules, delinquency profile, admin / branch / officer assignment, GL classification, CRA reporting, client-defined flex fields). Almost all of this rides through `supplementaryData` rather than canonical first-class fields.

The mapping workbook has nineteen `SUPPLEMENTARY DATA ──` section headers in `GET Loan` alone. When browsing the per-endpoint pages, expect to find the Premier-specific long tail under clearly grouped subsections — Admin / Branch / Org, Rate & Interest, Rate Change Data, Revolving / LOC, Late Fee, Delinquency, HMDA, Dealer, SBA, Student Loan, Credit Insurance, Client-Defined Data, and so on.

---

## 3. Lending resource cluster

The canonical lending resources and the Premier services that back them:

```mermaid
flowchart LR
  subgraph ORCA["ORCA Loan domain - canonical"]
    L["/loans\nLoanAccount"]
    C["/collaterals\nCollateral\n(polymorphic)"]
    LC["/loan-collaterals\nLoanCollateral\n(pledge record)"]
    LP["/loan-parties\nLoanPartyRelationship"]
    E["/escrows\nEscrowAccount"]
  end

  subgraph PARTY["ORCA Party"]
    P["/persons - /organizations"]
  end

  subgraph PREM["Fiserv Premier - FCO services"]
    AA["Add / Get / Update\nAccount\nAcctType = LOAN\nLoanAcctInfo"]
    AC["Add / Get / Update\nCollateral\nCollateralInfo"]
    ACR["Add Account-\nCollateral-\nRelationship\nAcctCollateralRelInfo"]
    PAR["Get / Update\nParty-Account-\nRelationship\nPartyAcctRelInfo"]
    AE["Add Escrow\nEscrowInfo"]
  end

  L   -->|POST/GET/PATCH| AA
  C   -->|POST/GET/PATCH| AC
  LC  -->|POST| ACR
  LP  -->|GET/PATCH| PAR
  E   -->|POST| AE

  L  -. seeds parties via .-> PAR
  L  -. references .-> P
  LP -. references .-> P
  C  -. pledged via .-> LC
  LC -. scopes AcctType=LOAN .-> L
  E  -. attaches to .-> L

  classDef orca fill:rgb(232,241,255),stroke:rgb(59,111,182),color:rgb(0,0,0)
  classDef party fill:rgb(238,249,232),stroke:rgb(74,143,59),color:rgb(0,0,0)
  classDef core fill:rgb(243,243,243),stroke:rgb(102,102,102),color:rgb(0,0,0)
  class L,C,LC,LP,E orca
  class P party
  class AA,AC,ACR,PAR,AE core
```

**Reading notes:**

- All five ORCA lending resources are backed by dedicated Premier services, each with its own path (table in §2.1). The Account service is the only one shared with a non-lending domain — it also serves deposit accounts, discriminated by `AcctType`. The Collateral, Account-Collateral-Relationship, and Escrow services are dedicated to collateral and lending; the Party-Account-Relationship service is reused for deposit-account party relationships but is not itself a relationship-flavour of the Account service.
- The two dotted arrows labelled "references" between ORCA Loan resources and ORCA Party reflect the canonical cross-domain link; no additional FCO mapping is needed — the `partyId` passed on the loan side is the same `PartyId` returned by Premier's Party services (covered in the Party domain doc).
- Party seeding at loan create is a one-way handoff: the same Premier `PartyAcctRelInfo` records are written by Add Account and subsequently read / rewritten by the PartyAcctRel service.

---

## 4. Typical use cases

The mappings in the lending workbook support these end-to-end scenarios. Each one walks through multiple endpoints; the per-endpoint pages contain the field-level detail.

**Originate a mortgage with HMDA reporting.** POST Loan with product pointing at the mortgage product in Premier, `partyId` for the primary borrower (and a co-borrower with `order = "Second"` if applicable), origination amount, rate and accrual configuration, payment schedule, HMDA cluster (`mortgageType`, `improvementCode`, `propertyState`, `censusTract`, `cra.reportingIndicator = true`), and `secured = true`. Follow up with POST Collateral (real estate) + POST Loan-Collateral to perfect the lien, then POST Escrow × 2 (taxes and hazard insurance).

**Originate a vehicle loan with dealer and VIN collateral.** POST Loan with `directIndirectCode = Dealer`, `dealers[0].dealerId`, loan amount, rate, amortizing payment schedule. POST Collateral with `collateralType = Vehicle`, VIN, make, model, year, title number, purchase price; POST Loan-Collateral with lien position 1. If credit life or GAP is being financed, add `insurance[]` entries on the loan.

**Originate a HELOC.** POST Loan with `revolvingLoanCode = Revolving`, credit-limit balance, draw-period end date, rate-change configuration, `secured = true` (real-estate collateral). Multi-segment payment schedule for draw period → amortization. POST Collateral (real estate) + POST Loan-Collateral with `pledgeRule = AvailCreditPlusPrincipal`.

**Add a guarantor to an existing loan.** PATCH Loan-Party with the complete updated party set (primary borrower with `order = "First"` + new guarantor with `order = "Other"`, `taxReportingOwner = false`). Full-replace semantics mean the existing primary and any existing co-borrowers must also be sent — omission deletes them.

**Cross-collateralize an asset across two loans.** POST Collateral once; POST Loan-Collateral once per loan. The second pledge record references the same `CollateralId` and picks a different `LienPosition`.

**Attach tax and insurance escrow to a mortgage.** POST Escrow with `loanAccountId = {AcctId}-LOAN`, `purpose = PropertyTax`, projected monthly contribution, disbursement vendor; POST Escrow again with `purpose = HazardInsurance`, insurance policy term, premium rate, expiration date. Both escrow records carry a review cycle to feed annual escrow analysis.

**Pledge a deposit account as collateral (cash-secured loan).** POST Collateral with `collateralType = DepositAccount`, pledged `accountId`, `accountType` (`DDA` / `SDA` / `CDA`), `amounts["HoldAmount"]`, `varyHoldAmountFlag`. POST Loan-Collateral binds the DA collateral to the loan. The Account API owns the pledged account itself — the Loan domain only records the pledge relationship.

---

## 5. Endpoint list

Endpoints are grouped by ORCA API **tag**, with one documentation file per tag. The detailed per-endpoint mapping, request / response examples, and tag-scoped debts live in the tag file.

| Tag | Path(s) | FCO service | Mapping status | Doc                                              |
|---|---|---|---|--------------------------------------------------|
| **Loans** | `POST /v1/loans` · `GET /v1/loans/{id}` · `GET /v1/loans/{id}/detail` · `GET /v1/loans/{id}/balances` · `GET /v1/loans/{id}/schedule` · `PATCH /v1/loans/{id}` | Account (`AcctType = LOAN`) | POST / GET lean / PATCH mapped; detail, balances, schedule are debts | [`loans.md`](./loans.md)                         |
| **Escrows** | `POST /v1/escrows` · (loan-scoped listing) | Escrow | POST mapped; `escrowservice` does not expose GET / list / PATCH — reads only via loan-GET projection | [`escrows.md`](./escrows.md)                     |
| **Collateral** | `POST /v1/collaterals` · `GET /v1/collaterals/{id}` · `PATCH /v1/collaterals/{id}` | Collateral | POST / GET / PATCH mapped | [`collaterals.md`](./collaterals.md)             |
| **Loan Collaterals Relationships** | `POST /v1/loan-collaterals` | Account-Collateral-Relationship | POST mapped; `acctcollateralrelservice` does not expose GET / list / search / PATCH / DELETE — reads only via loan-GET / collateral-GET projections | [`loan-collaterals.md`](./loan-collaterals.md)   |
| **Loan Parties Relationships** | `GET /v1/loan-parties/{id}` · `PATCH /v1/loan-parties` | Party-Account-Relationship | GET mapped; PATCH partially mapped; POST not supported by `partyacctrelservice` (only GET/PUT exist); inline seeding covered under the Loans tag | [`loan-parties.md`](./loan-parties.md)           |
| **Loan Transactions** | `POST /v1/loans/transactions/search` | Transaction Inquiry (pending) | Not yet mapped — entire tag is a debt | [`loan-transactions.md`](./loan-transactions.md) |

**GET Loan** is included in the Loans tag file but is currently an orphan on the canonical side — the `GET /v1/loans/{id}` endpoint is not yet declared in the ORCA spec (ORCA-side debt). The mapping is already built in the `GET Loan` tab and will drop in as soon as the canonical endpoint is declared. Until then, the same mapping defines the `LoanAccount` projection returned by future search endpoints.

---

## 6. Cross-domain references

| Direction | Target domain | Mechanism | Notes |
|---|---|---|---|
| Loan → Party | Party | `LoanPartyRelationship.partyId` → Premier `PartyId` | Same identifier used by `GET /v1/persons/{id}` and `GET /v1/organizations/{id}`. No transformation — pass-through. |
| Loan → Account | Account (pending) | `DepositAccountCollateral.accountId` → Premier account composite `{AcctId}-{AcctType}` | For cash-secured loans. The Account domain owns the pledged deposit account; the Loan domain only records the pledge. |
| Loan → Money Movement | Money Movement | Loan payments / advances arrive via `POST /transfers` with `TransferType ∈ { RegularPayment, PrincipalPayment, InterestPayment, EscrowPayment, LoanAdvance }` | See the Money Movement domain doc for the transfer-type routing matrix. The canonical link (loan transactions populated from money-movement postings) is a canonical ORCA debt; not yet formalized on either side. |
| Loan → Document | — | Out of scope for this implementation. | Canonical `DocumentReference` is available but Document domain is not mapped here. |

---

## 7. Open items and iteration candidates

Lending-specific gaps. Suite-wide debts (format inconsistencies, external-mapping-table tooling, workbook hygiene) are tracked in the [FCO integration overview](../overview.md) §6 and not duplicated here.

### 7.1 Endpoint gaps

- **No by-criteria searches.** `/loans/byBorrower`, `/loans/byAccountNumber`, `/collaterals/byCriteria`, `/collaterals/byCollateral`, `/escrows/byAccountNumber` — none yet mapped. Until declared, the only way to reach a loan is via a known `loanAccountId`. **Not supported by FCO:** `/loan-collaterals/byAccountNumber` and `/loan-collaterals/byCollateral` — `acctcollateralrelservice` exposes only Add. The realistic path is a canonical-layer projection of loan-GET and collateral-GET responses (see [`loan-collaterals.md`](./loan-collaterals.md) §4). **Mapping debt only:** `/loan-parties/byAccountNumber` is the same FCO call as the GET endpoint with the loan account number sourced from the body instead of the path; mechanical to add (see [`loan-parties.md`](./loan-parties.md) §7.3).
- **`POST /v1/loans/transactions/search`** — not yet mapped. Transaction history exists in Premier (Banking Hub Transaction Inquiry) but the ORCA search surface for loan transactions has not been wired. This is the path that would surface the principal / interest / escrow / fee breakdown per posting.
- **Escrow `GET` and `PATCH` are unavailable at the FCO layer.** Premier's `escrowservice` offers only Add. A per-loan projection based on `LoanAcctInfo.EscrowData[]` is feasible at the canonical layer but has not been built. Standalone escrow retrieval and escrow maintenance (cushion adjustments, schedule changes, analysis-driven updates) cannot be offered against Premier without Fiserv introducing new `escrowservice` operations.
- **`GET /v1/loan-collaterals/{id}`, `PATCH /v1/loan-collaterals`, `DELETE /v1/loan-collaterals/{id}` — not supported by FCO.** `acctcollateralrelservice` exposes only Add. Pledge maintenance (lien repositioning, basis change, release on payoff) and standalone pledge lookup cannot be offered against Premier through this service. Pledge data is readable via the loan-GET / collateral-GET projection paths (see [`loan-collaterals.md`](./loan-collaterals.md) §4); the in-place modification operations have no equivalent.
- **`POST /v1/loan-parties` — not supported by FCO.** `partyacctrelservice` exposes only Get and Update; there is no Add operation. Initial party relationships are seeded inline at loan creation (covered under the Loans tag, [`loans.md`](./loans.md) §3.1); subsequent changes go through the full-replace `PATCH`. Whether to expose the canonical incremental POST through a connector-side GET-then-PUT orchestration is a design call — see [`loan-parties.md`](./loan-parties.md) §6.

### 7.2 Derivation-driven fields that require FI mapping tables

Already enumerated at the suite level in [overview §6.2](../overview.md#62-external-mapping-table-inventory). Lending contributes the majority:

- `ProductIdent` → `loanType` (requires FI product-catalogue lookup).
- `IntRateData.AccrualMethod` + `RevolvingLoanCode` → `amortizationType`.
- `NonAccrualInd` + `ChargeOffInd` → `accrualStatus`.
- `AcctDtlStatus` → `status.value` (lifecycle).
- `CollateralCode` / `CollateralSpecCode` — FI-configured classification keys used as required input on POST Collateral. No canonical ORCA equivalent; must be supplied from tenant configuration.

### 7.3 POST vs. GET asymmetries and shape mismatches

- **`loan-party` GET vs. POST asymmetry.** The GET mapping surfaces a richer `loanParty[]` — demographics denormalized from the party record (first name, last name, middle name, birth date, `partyTypeDetail`), plus per-relationship flags (`primaryOwner`, `ownerIndicator`, `ownerPercent`, `nickname`, `relationshipDescription`). The POST mapping is slimmer (identity, role, order, tax-reporting owner flag). A parity review — what is writable at create / update time vs. what is read-only — is pending.
- **UCC filing flat-vs-nested mismatch.** ORCA's `uccFilings[]` is a flat list; Premier allows exactly one `CollateralFilingData` with a `FilingHistory[]` child array. The current mapping preserves the most recent filing at the top level and routes the rest through `FilingHistory[]`, but the canonical-to-core roundtrip has several rows marked `pending` / `only in GET` in the workbook. A clean bidirectional contract is the open question.
- **`loan-party` status mapping is flattening.** Premier returns `PartyAcctRelStatus.PartyAcctRelStatusCode = "Valid"` for every active relationship. The FCO GET always maps this to ORCA `Active`. Inactive or terminated relationships are not returned by default; the ORCA surface cannot currently distinguish between "never existed" and "previously existed, terminated".

### 7.4 Fields flagged in the workbook

Rows in the lending workbook marked with statuses other than `mapped` — `pending`, `only in GET`, `?`, or `NEED FCO VALUES` — are enumerated per endpoint in the corresponding endpoint doc. The recurring themes are:

- **UCC filing** (`PhysicalAssetCollateral.filing.*`, `uccFilings[].filingEvents[].*`) — 6 rows `pending`.
- **Collateral status, perfection, review** (`LastReviewDate`, `perfected`) — derivation rules noted but not fully in workbook.
- **Real-estate property-type codes** (`category` → `PropertyTypeCode`) — marked `NEED FCO VALUES`; awaits FI-specific code list.
- **GET-side `amounts["MarginAmount"]` and margin percent interplay** — the mutually exclusive behaviour is documented but the GET-side round-trip is not fully verified for loans that use `MarginPercent` exclusively.