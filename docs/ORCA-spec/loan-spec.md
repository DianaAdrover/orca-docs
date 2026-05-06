# ORCA Loan API

> **Spec file:** `spec/src/orca-loan-api.yaml`
> **Title:** PortX ORCA Loan API
> **Version:** 1.0.0-PREVIEW.13
> **Security:** `jwt`, `openIdConnect`
> **Tags:** `Loans`, `Escrows`, `Collateral`, `Loan Transactions`, `Loan Collaterals Relationships`, `Loan Parties Relationships`

---

## 1. Overview

The ORCA Loan API exposes the canonical surface for loan servicing at US financial institutions. Its semantic and interaction model is scoped to **U.S. banking loan servicing**. The API provides "canonical, minimal resources for loan origination, onboarding, maintenance, collateral management, party relationships, and escrows — while abstracting heterogeneous cores."

Where the Account API treats the loan as a passive deposit-style account, the Loan API treats it as a full **lending domain** with its own first-class subresources: pledged collateral, escrow sub-accounts, party relationships with formal roles, and a transaction history that preserves the principal/interest split. This is the most resource-rich spec in the suite, reflecting the operational complexity of servicing — origination is just the first event in a multi-year lifecycle that includes payment posting, rate resets, valuation refreshes, escrow analysis, lien perfection, and eventual payoff or charge-off.

The spec organizes its surface into **six tag families**:

- **Loans** — boarding, lifecycle, lean and detailed retrieval, partial update.
- **Escrows** — tax/insurance sub-accounts tied to loans (mortgage-centric).
- **Collateral** — pledged-asset records as standalone resources, with type-specific sub-shapes.
- **Loan Transactions** — search across posted activity.
- **Loan Collaterals Relationships** — many-to-many links between loans and collateral assets, supporting cross-collateralization.
- **Loan Parties Relationships** — many-to-many links between loans and parties, with formal roles (`Borrower`, `Guarantor`, etc.).

The API depends on `commons.yaml` for shared primitives — `Id`, `AccountNumber`, `Amount`, `CurrencyCode`, `Percentage`, `Date`, `DateAndTime`, `DateMap`, `AmountMap`, `IdentifiersMap`, `Pagination`, `SupplementaryData`, `PostalAddress`, `Balance`, `TransactionStatus`, `TransactionDirection`, `TransactionCode`, `Description`, `PartyType`, `TIN`, and the standard error response set — and on the Party API for canonical Person and Organization records referenced from loan-party relationships.

A spec-wide convention worth flagging up front: **search is done by `POST /…/by{Criteria}` with the criteria in the request body**, never via query parameters. The reasoning, captured in the spec for the borrower-search endpoint, is to keep sensitive identifiers (TINs, account numbers) out of URLs and server logs. This is the principal interaction idiom for discovering loans, escrows, collateral relationships, and party relationships.

---

## 2. Principal characteristics

### 2.1 Polymorphic collateral via `oneOf` + discriminator

`Collateral` and `CollateralRequest` are **discriminated union types**. The `collateralType` discriminator selects which type-specific subschema applies:

| `collateralType` | Subschema | Composition |
|---|---|---|
| `DepositAccount` | `DepositAccountCollateral` | `CollateralCommonFields` + `DepositAccountInfo` |
| `RealEstate` | `RealEstateCollateral` | `CollateralCommonFields` + `TitledAssetFields` + `RealEstateInfo` |
| `Vehicle` | `VehicleCollateral` | `CollateralCommonFields` + `TitledAssetFields` + `VehicleInfo` |
| `OtherPhysicalAsset` | `OtherPhysicalAssetCollateral` | `CollateralCommonFields` + `UccInfo` |
| `Other` | `OtherCollateral` | `CollateralCommonFields` (+ `category`) |

Each variant is composed via `allOf` from a small set of **mixin schemas** — `CollateralCommonFields` (universal: status, valuation, location, insurance), `TitledAssetFields` (title number, lien holder, lien position — for assets with formal title), `UccInfo` (UCC-1 financing statement details — for personal-property security interests), and asset-specific info buckets (`VehicleInfo`, `RealEstateInfo`, `DepositAccountInfo`). This is the same composition idiom used in Party (`PartyCommonFields` + `PersonFields` / `OrganizationFields`), applied to a richer matrix.

Three additional collateral variants are **defined but commented out**: `CommodityCollateral`, `FinancialAssetCollateral`, `LifeInsuranceCollateral` (life insurance cash surrender value assignments). They are pre-baked as iteration candidates for a future preview.

### 2.2 Lean vs. detailed retrieval — same pattern as Account

Two representations coexist:

- **`LoanAccount`** — lean summary optimized for listing and command validation. Carries identifiers, lifecycle (`status`, `accrualStatus`), keyed `amounts{}` and `dates{}` maps, term, portfolio, secured flag, embedded `escrows[]`. Returned by every search and find operation.
- **`LoanAccountDetails`** — full grouped view with nested clusters for interest, mortgage info, fee info, delinquency, etc. **Referenced in tag descriptions and endpoint comments but never returned by an active operation in the current preview.** A `GET /v1/loans/{id}/detail` is the implied path; it is not declared.

This mirrors the `SimpleAccount` / `AccountDetails` split in the Account API and the `LoanAccount` documentation reflects the same intent.

### 2.3 Three relationship resource families

The Loan API doesn't keep relationships hidden inside the loan resource. It exposes them as **first-class resources** under their own paths:

- **`/v1/loan-parties`** — `LoanPartyRelationship` records linking parties to loans with a formal `partyRole` (Borrower, CoBorrower, Guarantor, Cosigner, AuthorizedAgent, PowerOfAttorney).
- **`/v1/loan-collaterals`** — `LoanCollateral` records linking collateral assets to loans, carrying per-loan lien position, advance rate, coverage percentage. Supports many-to-many: one collateral asset can secure multiple loans (cross-collateralization), and one loan can be secured by multiple assets.
- **`/v1/escrows`** — `EscrowAccount` records tied to a loan via `loanAccountId`, with a typed `purpose` (PropertyTax, HazardInsurance, FloodInsurance, PMI, HOA, Other) and per-escrow analysis dates and shortage/surplus tracking.

Modeling these as standalone collections — rather than as nested children of the loan — is what enables many-to-many semantics, independent lifecycle (release vs. close), and search by either side of the relationship.

### 2.4 Boarding-with-seeding

`LoanAccountRequest` includes `loanParties: LoanPartyReference[]` to **seed initial party relationships** at boarding time. This is a deliberate ergonomic concession: a loan being booked virtually always has at least a primary borrower, and forcing two API calls (create loan, then create loan-party) is operationally clumsy. After boarding, additional parties are added via `POST /v1/loan-parties`.

The same does **not** apply to collateral or escrows — those subresources must be created via their dedicated endpoints **after** the loan exists. The spec's `LoanAccountRequest` description is explicit on this.

### 2.5 PATCH operations use the full entity schema

`PATCH /v1/loans` requests `LoanAccount` (not `LoanAccountRequest`) in the body. `PATCH /v1/collaterals` requests `Collateral` (not `CollateralRequest`). `PATCH /v1/loan-collaterals` requests `LoanCollateral[]`. `PATCH /v1/loan-parties` requests `LoanPartyRelationship[]`.

This is consistent with the suite-wide rule established during the loan API work itself — **PATCH bodies reference the full entity schema, not the Request schema, per JSON Merge Patch (RFC 7396) semantics**. Resource IDs are passed in the request body, not the URL, "for security reasons" (the spec is explicit on this), keeping them off the URL line and out of access logs.

### 2.6 Keyed `amounts{}` and `dates{}` maps

Like the rest of the suite, the Loan API uses keyed maps as the principal extension primitive. The `commons.yaml` documentation for `DateMap` enumerates the canonical loan-domain keys:

| Key | Description |
|---|---|
| `OriginationDate` | Date loan boarded/funded |
| `MaturityDate` | Scheduled final maturity |
| `FirstDueDate` | First payment due date |
| `NextDueDate` | Next scheduled payment due |
| `LastPaymentDate` | Most recent payment received |
| `DrawPeriodEndDate` | End of draw period (LOC/construction) |
| `AmortizationStartDate` | When amortization begins (post-draw) |
| `RateReviewDate` | Next rate reset (variable) |
| `LastRateChangeDate` | When rate last changed |
| `DelinquencyStartDate` | When delinquency began |
| `ChargeOffDate` | When loan was charged off |
| `PaidOffDate` | When loan was paid in full |
| `ModificationDate` | Most recent modification effective date |
| `NextEscrowAnalysis` | Next escrow analysis due (mortgage) |
| `InsuranceExpirationDate` | Insurance policy expiration date |

Product-specific suggestions are documented in the spec: term loans use `OriginationDate`, `MaturityDate`, `FirstDueDate`, `NextDueDate`; LOC/construction loans add `DrawPeriodEndDate`, `AmortizationStartDate`; variable-rate loans add `RateReviewDate`, `LastRateChangeDate`; mortgages add `NextEscrowAnalysis`. The same key-set discipline applies to collateral `dates{}`, escrow analysis dates, and the `AmountMap` for balance buckets.

### 2.7 Externalized enumerations with documented canonical values

Per the suite-wide convention, lifecycle and classification fields are typed as strings with documented canonical values rather than YAML `enum`. The exceptions in this spec are `CollateralType` (strict enum because it's the discriminator) and `UccInfo.category` (strict enum). Everything else — `LoanStatus.value`, `accrualStatus`, `amortizationType`, `loanType`, `LoanCollateral.status`, `EscrowAccount.status`, `EscrowAccount.purpose`, `Collateral.status`, `valuationSource`, `valuationMethod`, `titleStatus`, `Insurance.coverageType`, `PartyRole`, `Limit.scope/type/periodType/status`, `Interest.calculationBasisCode/rateTypeCode/paymentFrequency` — is a free string with documented canonical values, configurable per FI.

### 2.8 Product-specific buckets via documented patterns

The `LoanAccount` description encodes a "product type → additional buckets" guidance table:

| `loanType` | Include buckets |
|---|---|
| `Mortgage`, `HELOC` | `mortgageInfo` |
| `Auto`, `Boat`, `RV` | (standard fields sufficient) |
| `Construction` | `drawScheduleInfo` (via `supplementaryData`) |
| `CommercialTerm`, `CRE` | `covenantInfo` (via `supplementaryData`) |
| `LOC`, `Revolving` | `creditLimitInfo` (via `supplementaryData`) |
| `Student`, `Personal` | (standard fields sufficient) |

This is the **`supplementaryData` promotion pipeline made explicit**: `mortgageInfo` (and the implied `RealEstateInfo` / `TitledAssetFields` it leans on) are first-class buckets because mortgages are the dominant product. Construction `drawScheduleInfo`, commercial `covenantInfo`, and LOC `creditLimitInfo` live in `supplementaryData` until they prove general enough to promote — same approach as the Money Movement `PaymentSchedule.supplementaryData` canonical-keys table.

### 2.9 Scope advertised vs. delivered

The `info.description` covers "loan origination, onboarding, maintenance, collateral management, party relationships, and escrows." All six are present at the path level. However, several specific operations referenced in tag descriptions or endpoint comments are **not declared** in the current preview:

- `GET /v1/loans/{id}` — lean retrieval by id (commented out in source).
- `GET /v1/loans/{id}/detail` — detailed retrieval returning `LoanAccountDetails` (referenced in the `Loans` tag description).
- `GET /v1/loans/{id}/transactions` — per-loan transaction listing (commented out in source).
- `GET /v1/loans/{id}/balances`, `GET /v1/loans/{id}/schedule` — referenced in the `Loans` tag description as "volatile subresources" (no path declared).
- `POST /v1/escrows/byId` — escrow retrieval by id (commented out in source).

See §8 for the full list.

---

## 3. Data model — collateral composition

The collateral schema is the single most intricate piece of structure in the suite, so it warrants a class diagram. Each variant inherits `CollateralCommonFields` and layers asset-specific mixins on top via `allOf`.

```mermaid
classDiagram
    class CollateralCommonFields {
        +CollateralType collateralType
        +string externalId
        +string description
        +string status
        +Id ownerPartyId
        +CurrencyCode currency
        +string valuationSource
        +string valuationMethod
        +AmountMap amounts
        +DateMap dates
        +boolean perfected
        +PostalAddress location
        +InsuranceInfo insuranceInfo
        +SupplementaryData supplementaryData
    }

    class TitledAssetFields {
        +string titleNumber
        +string titleState
        +string titleStatus
        +string lienHolder
        +string lienHolderAddress
        +integer lienPosition
    }

    class UccInfo {
        +string category
        +string filingNumber
        +string filingJurisdiction
        +string filingType
        +string filingStatus
    }

    class VehicleInfo {
        +string vin
        +string type
        +integer year
        +string make
        +string model
        +integer mileage
        +string engineSize
        +string fuelType
        +DateMap dates
    }

    class RealEstateInfo {
        +string occupancyType
        +string propertyType
        +Amount valueAmount
        +Percentage ltvRatio
        +Percentage cltvRatio
        +boolean hmdaReportingIndicator
        +boolean pmiRequired
        +string parcelNumber
        +string propertyUse
    }

    class DepositAccountInfo {
        +string accountNumber
        +string accountInstitution
    }

    class DepositAccountCollateral {
        <<allOf>> + <<id>>
    }
    class VehicleCollateral {
        <<allOf>> + <<id>>
    }
    class RealEstateCollateral {
        <<allOf>> + <<id>>
    }
    class OtherPhysicalAssetCollateral {
        <<allOf>> + <<id>>
    }
    class OtherCollateral {
        <<allOf>> + <<id>> + <<category>>
    }

    DepositAccountCollateral --|> CollateralCommonFields
    DepositAccountCollateral --|> DepositAccountInfo

    VehicleCollateral --|> CollateralCommonFields
    VehicleCollateral --|> TitledAssetFields
    VehicleCollateral --|> VehicleInfo

    RealEstateCollateral --|> CollateralCommonFields
    RealEstateCollateral --|> TitledAssetFields
    RealEstateCollateral --|> RealEstateInfo

    OtherPhysicalAssetCollateral --|> CollateralCommonFields
    OtherPhysicalAssetCollateral --|> UccInfo

    OtherCollateral --|> CollateralCommonFields
```

**Reading notes:**
- Every collateral variant carries `CollateralCommonFields` — universal status, valuation, location, insurance, and the keyed `amounts{}` and `dates{}` maps.
- `TitledAssetFields` is added when the asset has formal title (Vehicle, RealEstate; also Vessel and Aircraft handled inside `VehicleInfo` per spec note).
- `UccInfo` is added when perfection is via UCC-1 filing rather than title (typical for equipment, inventory, A/R, IP).
- Asset-specific info buckets (`VehicleInfo`, `RealEstateInfo`, `DepositAccountInfo`) carry the attributes that only matter for that asset class.
- The `Collateral` and `CollateralRequest` polymorphic types use OpenAPI 3 `discriminator: { propertyName: collateralType, mapping: { … } }` to dispatch to the right variant on the wire.

---

## 4. Sequence — boarding a secured commercial loan

Loan boarding is a multi-step orchestration: the loan itself is created with seeded parties, then collateral is created as a standalone asset, then the asset is linked to the loan, then escrows (if any) are added. This is worth a diagram because the ordering matters and integrators frequently get the dependencies wrong.

```mermaid
sequenceDiagram
    autonumber
    participant LOS as Loan Origination System
    participant ORCA as Loan API
    participant PRT as Party API
    participant CORE as Core Banking

    Note over LOS,CORE: Pre-condition — parties already exist in Party API
    LOS->>PRT: GET /v1/organizations/{borrowerId}<br/>(verify borrower exists)
    PRT-->>LOS: 200 OrganizationResponse

    Note over LOS,CORE: Step 1 — Board the loan with seeded parties
    LOS->>ORCA: POST /v1/loans<br/>LoanAccountRequest { loanType, loanTerm, amounts.OriginalPrincipal, dates.OriginationDate, secured: true, loanParties: [Borrower, Guarantor] }
    ORCA->>CORE: Create loan account (native)
    CORE-->>ORCA: loanId, status=Active
    ORCA-->>LOS: 201 LoanAccount { id, accountNumber, status }

    Note over LOS,CORE: Step 2 — Create collateral as standalone asset
    LOS->>ORCA: POST /v1/collaterals<br/>CollateralRequest { collateralType: RealEstate, valuationSource, amounts.AppraisedValue, location, titleNumber }
    ORCA->>CORE: Create collateral record
    CORE-->>ORCA: collateralId
    ORCA-->>LOS: 201 RealEstateCollateral { id, status: Active }

    Note over LOS,CORE: Step 3 — Link collateral to loan with lien position
    LOS->>ORCA: POST /v1/loan-collaterals<br/>LoanCollateralRequest { loanAccountId, collateralId, lienPosition: 1, advanceRatePercentage }
    ORCA->>CORE: Establish loan-collateral link
    CORE-->>ORCA: relationshipId
    ORCA-->>LOS: 201 LoanCollateral { relationshipId, status: Active }

    Note over LOS,CORE: Step 4 — Optional: create escrow accounts (mortgage)
    LOS->>ORCA: POST /v1/escrows<br/>CreateEscrowAccountRequest { loanAccountId, purpose: PropertyTax, projectedMonthlyContributionAmount }
    ORCA->>CORE: Create escrow sub-account
    CORE-->>ORCA: escrowId
    ORCA-->>LOS: 201 EscrowAccount { id, status: Active }

    Note over LOS,CORE: Servicing begins — payments, rate resets, valuation refreshes
```

**Reading notes:**
- Step 1 is synchronous (`201`, not `202` — loan boarding is not an async pattern in this API, in contrast to Money Movement instructions).
- Steps 2–4 are independent resources — collateral exists without a loan link; the link is the third resource. This is what makes cross-collateralization work.
- The same collateral asset can be linked to additional loans by repeating step 3 with a different `loanAccountId` and `lienPosition` (typically `lienPosition: 2` for a second lien).
- Escrows (step 4) are mortgage-specific; auto loans, personal loans, and most commercial loans skip this step.

---

## 5. Typical use cases

**Boarding a 30-year mortgage with seeded parties.** Origination system has already created a `Person` for the borrower (and possibly a `Person` for a co-borrower) in the Party API. It calls `POST /v1/loans` with `loanType: Mortgage`, `amortizationType: Amortizing`, `loanTerm: { value: 30, unit: Years }`, `amounts.OriginalPrincipal`, `dates.OriginationDate` and `dates.FirstDueDate`, `secured: true`, and `loanParties: [{ partyId: ..., partyRole: Borrower }, { partyId: ..., partyRole: CoBorrower }]`. Receives `LoanAccount` with the canonical `id` and `accountNumber`. Then creates the property as `RealEstateCollateral` (with `valuationSource: Appraisal`, `RealEstateInfo.ltvRatio`, parcel number, occupancy type), and links the two via `POST /v1/loan-collaterals` with `lienPosition: 1`. Finally creates two escrow accounts: `purpose: PropertyTax` and `purpose: HazardInsurance`.

**Onboarding an auto loan.** `POST /v1/loans` with `loanType: Auto`, `loanTerm: { value: 60, unit: Months }`, `amounts.OriginalPrincipal`, `loanParties` seeding the borrower. `POST /v1/collaterals` with `collateralType: Vehicle`, `VehicleInfo.vin` (17-char), make, model, year, `valuationSource: NADA`, `amounts.AppraisedValue`. `POST /v1/loan-collaterals` to link them with `lienPosition: 1`. Title perfection is tracked via `TitledAssetFields.titleStatus: PendingTitle` initially, transitioning to `LienRecorded` once the DMV returns the title. No escrows.

**CD pledge for a secured personal loan.** Customer pledges a $50K CD to secure a $40K personal loan at 80% advance rate. `POST /v1/collaterals` with `collateralType: DepositAccount`, `DepositAccountInfo.accountNumber: "****5678"`, `DepositAccountInfo.accountInstitution: "Internal"`, `amounts.PledgedAmount: 50000.00`. `POST /v1/loan-collaterals` with `advanceRatePercentage: 80`, `coveragePercentage: 125` (CD value / loan amount), `lienPosition: 1`. The pledged CD is held against the loan via the underlying core's account hold mechanism (Account API `Hold` with `type: CollateralHold`).

**Cross-collateralization across two commercial loans.** Borrower has two separate commercial term loans, both secured by the same office building. Real estate collateral exists once. `POST /v1/loan-collaterals` is called twice — once per loan — with `lienPosition: 1` for the senior loan and `lienPosition: 2` for the subordinate loan. The single collateral's overall lien position is recorded in `TitledAssetFields.lienPosition`; the per-loan position is recorded on each `LoanCollateral` link.

**Searching all loans for a borrower.** Servicing portal receives a borrower lookup. Calls `POST /v1/loans/byBorrower` with `{ "borrowerId": "..." }` (or `{ "borrowerTin": { "type": "SSN", "number": "..." } }` if only the TIN is on hand). Receives `LoanSearchResponse` with paginated `LoanAccount[]`. Picks the loan and calls `POST /v1/loans/byAccountNumber` (or the not-yet-active `GET /v1/loans/{id}/detail`) for the full record.

**Adding a guarantor to an existing loan.** Guarantor's `Person` already exists in the Party API. Servicing UI calls `POST /v1/loan-parties` with `LoanPartyRelationshipRequest { loanAccountId, partyId, partyType: Person, partyRole: Guarantor }`. Receives `LoanPartyRelationship` with `relationshipId`. The loan now has Borrower + Guarantor; both surface in `GET /v1/loan-parties/{loanAccountId}`.

**Updating a borrower's relationship role.** Borrower transitions to `PowerOfAttorney` after incapacitation, with a new party assuming the `Borrower` role. Servicing UI calls `PATCH /v1/loan-parties` with an array of two `LoanPartyRelationship` records — the existing borrower changed to `PowerOfAttorney`, and a new relationship for the POA-holder with `partyRole: Borrower`. IDs are in the body, not the URL.

**Refreshing an annual collateral valuation.** Vehicle collateral needs an updated NADA value. Servicing job calls `PATCH /v1/collaterals` with the full `VehicleCollateral` body — updated `amounts.AppraisedValue`, updated `dates.CurrentValuationDate`, unchanged everything else. Per JSON Merge Patch semantics, the array fields (`amounts{}`, `dates{}`) are merged at the key level inside their map structures.

**Searching the loan transaction ledger.** Servicing or audit team needs all transactions for a loan in Q3 2025. `POST /v1/loans/transactions/search` with `LoanTransactionSearchCriteria { loanAccountId, status: POSTED, dateRange: { from: 2025-07-01, to: 2025-09-30 } }`. Receives `LoanTransactionsResponse` with paginated `LoanTransaction[]`, each entry carrying `totalAmount`, `principalAmount`, `interestAmount` for the principal/interest split.

**Releasing collateral on payoff.** Loan reaches `PaidOffDate`. Servicing job calls `PATCH /v1/loan-collaterals` with the existing `LoanCollateral` body modified to `status: PendingRelease`, then `Released` once the lien release is confirmed by the DMV / county recorder. The `Collateral` itself transitions independently to `status: Released` via `PATCH /v1/collaterals` once the lien holder's interest is fully relinquished.

---

## 6. Endpoint list

All endpoints carry the standard error response set (`400`, `403`, `404`, `409`, `422`, `5xx`). `X-Financial-Institution-Id` header is accepted on every operation. Pagination uses `cursor` (cursor-based) and/or `page` (page-based) query parameters where applicable.

### Loans

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/loans` | `createLoanAccount` | Board a new loan account; supports party-relationship seeding |
| PATCH | `/v1/loans` | `updateLoanAccount` | Partial update; loan ID in body |
| POST | `/v1/loans/byBorrower` | `searchLoansByBorrower` | Find loans by `borrowerId` or `borrowerTin` |
| POST | `/v1/loans/byAccountNumber` | `findLoanByAccountNumber` | Find a loan by its display account number |

### Loan Transactions

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/loans/transactions/search` | `searchLoanTransactions` | Search loan transactions by criteria |

### Escrows

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/escrows` | `createEscrowAccount` | Create a new escrow sub-account under a loan |
| POST | `/v1/escrows/byAccountNumber` | `findEscrowAccountsByLoan` | Find escrow accounts by loan account number |

### Collateral

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/collaterals` | `createCollateral` | Create a new collateral asset (polymorphic by `collateralType`) |
| PATCH | `/v1/collaterals` | `updateCollateral` | Partial update; collateral ID in body |
| GET | `/v1/collaterals/{id}` | `getCollateral` | Retrieve a collateral asset by id |

### Loan Collaterals Relationships

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/loan-collaterals` | `createLoanCollateral` | Link a collateral asset to a loan |
| PATCH | `/v1/loan-collaterals` | `updateLoanCollateral` | Update one or more loan-collateral links (array body) |
| GET | `/v1/loan-collaterals/{id}` | `getCollateralsByLoanId` | Get collaterals for a loan-collateral relationship id |
| POST | `/v1/loan-collaterals/byAccountNumber` | `findLoanCollateralsByAccountNumber` | Find loan-collateral relationships by loan account number |
| POST | `/v1/loan-collaterals/byCollateral` | `findLoanCollateralsByCollateral` | Find loan-collateral relationships by collateral id |

### Loan Parties Relationships

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/loan-parties` | `createLoanParty` | Link a party to a loan with a formal role |
| PATCH | `/v1/loan-parties` | `updateLoanParty` | Update one or more loan-party relationships (array body) |
| GET | `/v1/loan-parties/{id}` | `getLoanParties` | Retrieve a specific loan-party relationship by id |
| POST | `/v1/loan-parties/byAccountNumber` | `findLoanPartiesByAccountNumber` | Find party relationships by loan account number |

### Not yet in preview — referenced or commented-out in source

- `GET /v1/loans/{id}` — lean retrieval by id (commented out).
- `GET /v1/loans/{id}/detail` — detailed retrieval returning `LoanAccountDetails` (described in tag).
- `GET /v1/loans/{id}/balances` — volatile balance subresource (described in tag).
- `GET /v1/loans/{id}/schedule` — amortization schedule subresource (described in tag).
- `GET /v1/loans/{id}/transactions` — per-loan transaction listing (commented out).
- `POST /v1/escrows/byId` — escrow retrieval by id (commented out).

See §8 for the full open-items list.

---

## 7. Data structures and payload examples

### 7.1 `LoanAccount` — lean retrieval representation

```json
{
  "id": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "accountNumber": "LN-2025-00012345",
  "externalId": "LOS-MTG-2025-00091823",
  "identifiers": {
    "investorLoanNumber": "FRE-9182734",
    "miNumber": "MGIC-00112233"
  },
  "loanName": "Freddie Mac Loan",
  "loanType": "Mortgage",
  "amortizationType": "Amortizing",
  "productId": "PROD-MTG-30Y-FXD-001",
  "status": {
    "value": "Active",
    "date": "2025-03-28T09:11:42Z"
  },
  "accrualStatus": "Accruing",
  "currency": "USD",
  "amounts": {
    "OriginalPrincipal": "425000.00",
    "PrincipalBalance": "418250.75",
    "InterestAccrued": "1247.18",
    "EscrowBalance": "3120.00"
  },
  "dates": {
    "OriginationDate": "2025-03-28",
    "FirstDueDate": "2025-05-01",
    "NextDueDate": "2025-07-01",
    "MaturityDate": "2055-03-28",
    "LastPaymentDate": "2025-06-01"
  },
  "loanTerm": {
    "value": 360,
    "unit": "Months"
  },
  "portfolioId": "RES-MTG-2025",
  "openDate": "2025-03-28",
  "secured": true,
  "escrows": [
    {
      "id": "esc_8a1b2c3d-4e5f-6789-abcd-ef0123456789",
      "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "purpose": "PropertyTax",
      "currency": "USD",
      "status": "Active"
    },
    {
      "id": "esc_9b2c3d4e-5f67-89ab-cdef-012345678901",
      "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "purpose": "HazardInsurance",
      "currency": "USD",
      "status": "Active"
    }
  ],
  "supplementaryData": {
    "investorCode": "FRE",
    "servicingFlag": "Internal"
  }
}
```

**Canonical `loanType` values:** Consumer — `Mortgage`, `HELOC`, `Auto`, `Personal`, `Student`. Commercial — `CommercialTerm`, `CRE`, `Construction`, `LOC`. Other — `Boat`, `RV`, `Equipment`, `SBA`, `Other`.
**Canonical `amortizationType` values:** `Amortizing`, `InterestOnly`, `Balloon`, `NegativeAmortization`, `LevelPayment`, `BulletPayment`.
**Canonical `accrualStatus` values:** `Accruing`, `NonAccrual`, `Reversed`.
**Canonical `LoanStatus.value`:** `Active`, `Current`, `PastDue`, `Default`, `Matured`, `Closed`, `ChargedOff`, `Delinquent`, `InForeclosure`, `Forbearance`, `Modification`.

### 7.2 `LoanAccountRequest` — origination/boarding payload

```json
{
  "externalId": "LOS-MTG-2025-00091823",
  "identifiers": {
    "investorLoanNumber": "FRE-9182734"
  },
  "loanName": "Freddie Mac Loan",
  "loanType": "Mortgage",
  "productId": "PROD-MTG-30Y-FXD-001",
  "currency": "USD",
  "amounts": {
    "OriginalPrincipal": "425000.00",
    "DownPayment": "75000.00"
  },
  "dates": {
    "OriginationDate": "2025-03-28",
    "FirstDueDate": "2025-05-01",
    "MaturityDate": "2055-03-28"
  },
  "loanTerm": {
    "value": 360,
    "unit": "Months"
  },
  "portfolioId": "RES-MTG-2025",
  "secured": true,
  "loanParties": [
    {
      "partyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "partyType": "Person",
      "partyRole": "Borrower"
    },
    {
      "partyId": "person_8cda4f20-7c3e-48e1-a012-f9b7a3b92ac4",
      "partyType": "Person",
      "partyRole": "CoBorrower"
    }
  ],
  "supplementaryData": {
    "investorCode": "FRE",
    "originalLtv": "82.35",
    "decisionDate": "2025-03-15"
  }
}
```

**Notes:** Collateral and escrows are **not** seeded in `LoanAccountRequest` — they are created via their dedicated endpoints after the loan exists. Only party relationships can be seeded at boarding.

### 7.3 `ByBorrowerCriteria` and `LoanSearchResponse`

```json
{
  "borrowerId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002"
}
```
or by TIN
```json
{
  "borrowerTin": {
    "type": "SSN",
    "number": "123-45-6789"
  }
}
```

200 LoanSearchResponse
```json
{
  "loans": [
    { "id": "loan_5fb9d4d6-…", "accountNumber": "LN-2025-00012345", "loanType": "Mortgage", "...": "..." },
    { "id": "loan_7c2a81e0-…", "accountNumber": "LN-2024-00009182", "loanType": "Auto", "...": "..." }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 2
  }
}
```

### 7.4 `Collateral` — polymorphic asset record

A real-estate example:

```json
{
  "id": "coll_re_7d2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
  "collateralType": "RealEstate",
  "externalId": "COLL-RE-2025-00091823",
  "description": "Single-family residence — 123 Main St, San Diego CA",
  "status": "Active",
  "ownerPartyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "currency": "USD",
  "valuationSource": "Appraisal",
  "valuationMethod": "ComparableSales",
  "amounts": {
    "AppraisedValue": "525000.00",
    "OriginalAppraisedValue": "525000.00",
    "InsuranceCoverageAmount": "525000.00"
  },
  "dates": {
    "CurrentValuationDate": "2025-03-15",
    "OriginalValuationDate": "2025-03-15",
    "NextValuationDate": "2030-03-15",
    "PledgeDate": "2025-03-28",
    "InsuranceExpirationDate": "2026-03-15"
  },
  "perfected": true,
  "location": {
    "addressLine": "123 Main Street",
    "city": "San Diego",
    "state": "CA",
    "postalCode": "92101",
    "country": "US"
  },
  "insuranceInfo": {
    "policyNumber": "HO-2025-7891234",
    "carrier": "State Farm Insurance",
    "coverageType": "Hazard"
  },
  "titleNumber": "CA-2025-1234567",
  "titleState": "CA",
  "titleStatus": "LienRecorded",
  "lienHolder": "First National Bank",
  "lienHolderAddress": "123 Main St, Suite 100, Sacramento, CA 95814",
  "lienPosition": 1,
  "occupancyType": "OwnerOccupied",
  "propertyType": "SingleFamily",
  "valueAmount": "525000.00",
  "ltvRatio": "82.35",
  "cltvRatio": "82.35",
  "hmdaReportingIndicator": true,
  "pmiRequired": true,
  "parcelNumber": "123-456-789-000",
  "propertyUse": "OwnerOccupied",
  "supplementaryData": {
    "appraisalReportId": "AR-2025-991823",
    "floodZone": "X"
  }
}
```

A vehicle example:

```json
{
  "id": "coll_veh_3a1b2c3d-4e5f-6789-abcd-ef0123456789",
  "collateralType": "Vehicle",
  "externalId": "COLL-AUTO-2025-00012345",
  "description": "2023 Toyota Camry SE - Silver",
  "status": "Active",
  "ownerPartyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "currency": "USD",
  "valuationSource": "NADA",
  "valuationMethod": "Market",
  "amounts": {
    "AppraisedValue": "28500.00",
    "InsuranceCoverageAmount": "28500.00"
  },
  "dates": {
    "CurrentValuationDate": "2025-03-20",
    "TitleReceivedDate": "2025-04-12",
    "InspectionDate": "2025-03-15"
  },
  "perfected": true,
  "insuranceInfo": {
    "policyNumber": "AUTO-2025-1122334",
    "carrier": "GEICO",
    "coverageType": "Comprehensive"
  },
  "titleNumber": "CA-2025-9876543",
  "titleState": "CA",
  "titleStatus": "LienRecorded",
  "lienHolder": "First National Bank",
  "lienPosition": 1,
  "vin": "1HGCM82633A123456",
  "type": "Auto",
  "year": 2023,
  "make": "Toyota",
  "model": "Camry SE",
  "mileage": 25000,
  "engineSize": "2.5L",
  "fuelType": "Gasoline"
}
```

A deposit-account example (CD pledge):

```json
{
  "id": "coll_da_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11",
  "collateralType": "DepositAccount",
  "description": "12-month CD pledged as collateral",
  "status": "Active",
  "ownerPartyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "currency": "USD",
  "amounts": {
    "PledgedAmount": "50000.00",
    "CurrentBalance": "52450.00",
    "HoldAmount": "50000.00"
  },
  "dates": {
    "PledgeDate": "2025-04-01",
    "MaturityDate": "2026-04-01",
    "LastVerificationDate": "2025-06-01"
  },
  "accountNumber": "****5678",
  "accountInstitution": "Internal"
}
```

**Canonical `collateralType` values:** `DepositAccount`, `RealEstate`, `Vehicle`, `OtherPhysicalAsset`, `Other`. (`Commodity`, `FinancialAsset`, `LifeInsurance` are pre-baked but commented out.)
**Canonical `Collateral.status` values:** `Active`, `PendingPerfection`, `Released`, `Substituted`, `Liquidated`.
**Canonical `valuationSource` values:** `Appraisal`, `AVM`, `NADA`, `KBB`, `BlackBook`, `BPO`, `Dealer`, `Owner`, `Manual`.
**Canonical `valuationMethod` values:** `Market`, `Book`, `ComparableSales`, `Income`, `Cost`, `Liquidation`, `FairValue`.
**Canonical `titleStatus` values:** `Clear`, `LienRecorded`, `PendingTitle`, `ElectronicTitle`, `Released`, `Defective`.

### 7.5 `LoanCollateral` — relationship payload

```json
{
  "relationshipId": "lc_4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "loanAccountNumber": "LN-2025-00012345",
  "collateralId": "coll_re_7d2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
  "lienPosition": 1,
  "advanceRatePercentage": "82.35",
  "coveragePercentage": "121.43",
  "amounts": {
    "AssignedValue": "525000.00",
    "AvailableEquity": "100000.00"
  },
  "status": "Active",
  "supplementaryData": {
    "linkOriginatedBy": "LOS-MTG-2025"
  }
}
```

**Required (per `LoanCollateralRequest`):** `collateralId`, `loanAccountId`.
**Canonical `LoanCollateral.status` values:** `Active`, `Released`, `PendingRelease`, `Rejected`.
**Lien position note:** `LoanCollateral.lienPosition` is the **per-loan** lien position (this loan's interest in the asset). The asset's **overall** lien position lives in `TitledAssetFields.lienPosition` (or is inferred from UCC filing priority for UCC-secured assets).

### 7.6 `LoanPartyRelationship` and `LoanPartyReference`


POST /v1/loan-parties — LoanPartyRelationshipRequest
```json
{
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "loanAccountNumber": "LN-2025-00012345",
  "partyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "partyType": "Person",
  "partyRole": "Guarantor"
}
```

201 LoanPartyRelationship
```json
{
  "relationshipId": "lpr_2b4f1a0c-9d83-4a11-b7e2-5f0d8a2f7e11",
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "loanAccountNumber": "LN-2025-00012345",
  "partyId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "partyType": "Person",
  "partyRole": "Guarantor"
}
```

**Required fields (per `LoanPartyRelationshipRequest`):** `loanAccountId`, `partyId`, `partyType`, `partyRole`.
**Canonical `partyRole` values:** `Borrower` (primary, full liability), `CoBorrower` (joint liability), `Guarantor` (personal/corporate guarantor), `Cosigner` (no ownership interest), `AuthorizedAgent` (acts on behalf of borrower), `PowerOfAttorney` (POA holder).
**`partyType`** is the shared `PartyType` from `commons.yaml` (`Person`, `Organization`, `Unknown`) — the same discriminator used by the Party API.

### 7.7 `EscrowAccount` and `CreateEscrowAccountRequest`

POST /v1/escrows — CreateEscrowAccountRequest
```json
{
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "purpose": "PropertyTax",
  "currency": "USD",
  "openingBalance": "0.00",
  "projectedMonthlyContributionAmount": "260.00",
  "supplementaryData": {
    "taxJurisdiction": "San Diego County",
    "annualEstimate": "3120.00"
  }
}
```

201 EscrowAccount
```json
{
  "id": "esc_8a1b2c3d-4e5f-6789-abcd-ef0123456789",
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "purpose": "PropertyTax",
  "currency": "USD",
  "balance": {
    "amount": "260.00",
    "currency": "USD",
    "balanceName": "Current",
    "referenceDate": "2025-05-01T00:00:00Z"
  },
  "projectedMonthlyContributionAmount": "260.00",
  "shortageAmount": "0.00",
  "surplusAmount": "0.00",
  "lastAnalysisDate": "2025-03-28",
  "nextAnalysisDate": "2026-03-28",
  "nextDisbursementDate": "2025-12-10",
  "status": "Active",
  "supplementaryData": {
    "taxJurisdiction": "San Diego County"
  }
}
```

**Required fields (per `CreateEscrowAccountRequest`):** `loanAccountId`, `purpose`.
**Canonical `purpose` values:** `PropertyTax`, `HazardInsurance`, `FloodInsurance`, `PMI`, `HOA`, `Other`.
**Canonical `EscrowAccount.status` values:** `Active`, `Closed`, `Suspended`.

### 7.8 `LoanTransaction` and search

POST /v1/loans/transactions/search — LoanTransactionSearchCriteria
```json
{
  "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "status": "POSTED",
  "dateRange": {
    "from": "2025-07-01",
    "to": "2025-09-30"
  }
}
```

200 LoanTransactionsResponse
```json
{
  "transactions": [
    {
      "id": "ltx_aa11",
      "externalId": "PMT-2025-0801-MTG-00012345",
      "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "loanAccountNumber": "LN-2025-00012345",
      "transactionCode": "PMT-REG",
      "description": "Regular monthly payment",
      "direction": "CREDIT",
      "currency": "USD",
      "totalAmount": "2350.00",
      "interestAmount": "1391.67",
      "principalAmount": "698.33",
      "status": "POSTED",
      "creationDate": "2025-08-01",
      "effectiveDate": "2025-08-01",
      "supplementaryData": {
        "escrowPortion": "260.00",
        "feePortion": "0.00",
        "paymentChannel": "ACH"
      }
    },
    {
      "id": "ltx_bb22",
      "externalId": "PMT-2025-0901-MTG-00012345",
      "loanAccountId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "loanAccountNumber": "LN-2025-00012345",
      "transactionCode": "PMT-REG",
      "description": "Regular monthly payment",
      "direction": "CREDIT",
      "currency": "USD",
      "totalAmount": "2350.00",
      "interestAmount": "1389.34",
      "principalAmount": "700.66",
      "status": "POSTED",
      "creationDate": "2025-09-01",
      "effectiveDate": "2025-09-01"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 2
  }
}
```

**Note on principal/interest split:** `LoanTransaction` carries `totalAmount`, `principalAmount`, and `interestAmount` as separate fields — unlike the Money Movement `AccountTransaction` which models per-leg postings. This reflects the lending domain reality: a single payment posts against multiple buckets (principal, interest, escrow, fees), and the breakdown matters for amortization, regulatory reporting, and customer statements.

### 7.9 Auxiliary structures — `Interest`, `FeeInfo`, `DelinquencyInfo`, `Limit`, `LoanTerm`

These appear inside `LoanAccountDetails` (referenced but not yet returned) and as nested clusters; they are documented here because they shape the canonical lending model even before the detail endpoint is wired.

**`Interest`** — core interest configuration and accrual tracking:

```json
{
  "calculationBasisCode": "DailyBalance",
  "rateTypeCode": "Fixed",
  "nominalRate": "6.250",
  "marginRate": "0.000",
  "lastChangeTimestamp": "2025-03-28T00:00:00Z",
  "currency": "USD",
  "amounts": {
    "AccruedInterest": "1247.18",
    "InterestYearToDate": "8217.45"
  },
  "paymentFrequency": "Monthly"
}
```

**Canonical `calculationBasisCode` values:** `DailyBalance`, `AverageDailyBalance`, `CollectedBalance`, `SimpleInterest`, `Rule78`.
**Variable-rate loans:** add `referenceIndexCode` (e.g., `SOFR`, `Prime`) and use `marginRate`.

**`DelinquencyInfo`** — past-due tracking:

```json
{
  "daysPastDue": 45,
  "amount": "2350.00",
  "dates": {
    "DelinquencyStartDate": "2025-08-15",
    "Last30DPDDate": "2025-09-14"
  }
}
```

**Days-past-due thresholds drive servicing workflow:** 30 DPD (early), 60 DPD (serious), 90 DPD (default), 120+ DPD (charge-off / workout). Accurate DPD tracking is critical for Call Report, CECL allowance calculations, and investor reporting.

**`Limit`** — quantitative or count boundary:

```json
{
  "scope": "Loan",
  "type": "Amount",
  "amount": "500000.00",
  "currency": "USD",
  "periodType": "Life",
  "status": "Active"
}
```

**Canonical `scope` values:** `Loan`, `Collateral`, `Borrower`, `Portfolio`. **`type`:** `Amount`, `Transactions`, `Utilization`, `Count`. **`periodType`:** `PerDay`, `PerMonth`, `PerYear`, `Life`, `Rolling30Day`. **`status`:** `Active`, `Disabled`, `PendingActivation`, `Exceeded`.

**`LoanTerm`** — duration:

30-year mortgage
```json
{ "value": 360, "unit": "Months" }
```
5-year auto
```json
{ "value": 60,  "unit": "Months" }
```
construction
```json
{ "value": 18,  "unit": "Months" }
```

### 7.10 PATCH semantics on Loan resources

Per the suite-wide rule, PATCH operations reference the **full entity schema**, not the Request schema, and IDs are passed in the request body for security:

```http
PATCH /v1/loans
Content-Type: application/json
```

```json
{
  "id": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "status": {
    "value": "Modification",
    "date": "2025-10-15T00:00:00Z"
  },
  "amounts": {
    "OriginalPrincipal": "425000.00",
    "PrincipalBalance": "418250.75",
    "InterestAccrued": "1247.18",
    "EscrowBalance": "3120.00",
    "ModificationCapitalizedInterest": "0.00"
  }
}
```

**Note:** Because the body is the full entity, omitted properties are treated per JSON Merge Patch semantics — they are left untouched. Explicitly setting a property to `null` deletes it. Inside keyed maps (`amounts{}`, `dates{}`), the merge happens at the key level.

The same shape applies to `PATCH /v1/collaterals` (full `Collateral`), `PATCH /v1/loan-collaterals` (array of full `LoanCollateral`), `PATCH /v1/loan-parties` (array of full `LoanPartyRelationship`).

---

## 8. Cross-domain references

| Direction | Target | Mechanism | Notes |
|---|---|---|---|
| Loan → Party | Party API | `LoanPartyRelationship.partyId` + `partyType` | Borrower, CoBorrower, Guarantor, Cosigner, AuthorizedAgent, PowerOfAttorney |
| Loan ← Party | Party API | `POST /v1/loans/byBorrower` with `borrowerId` or `borrowerTin` | Find loans for a party |
| Loan → Account | Account API | `DepositAccountCollateral` pledges an account; `accountNumber` reference | CD pledges, savings holds, cash collateral |
| Loan → Document | Document API | `commons.DocumentReference` carried via `supplementaryData` or returned in `LoanAccountDetails` | Promissory notes, deeds of trust, UCC filings, appraisal reports, insurance certificates, modification agreements |
| Loan → Money Movement | Money Movement API | Loan payments arrive via Money Movement (transfers, deposits, ACH) → posted as `LoanTransaction` | Cross-domain integration; not yet formalized in the spec |
| Loan ← Document | Document API | `Linkage { resourceType: "loan", resourceId }` | Document linkage from the Document side |

---

## 9. Open items and iteration candidates

- **`GET /v1/loans/{id}` and `GET /v1/loans/{id}/detail` are missing.** The lean-by-id endpoint is commented out in source; the detail endpoint is described in the `Loans` tag but never declared. The current preview only reaches a loan via `byBorrower` or `byAccountNumber` searches. Adding both is a high-value next step — the spec already names the response schema (`LoanAccountDetails`) and the path convention.
- **`LoanAccountDetails` is referenced but not defined.** The `Loans` tag description names "lean retrieval (LoanAccount), detailed retrieval (LoanAccountDetails)" but no `LoanAccountDetails` schema exists in `components.schemas`. The detail view is the gap that would expose `Interest`, `FeeInfo`, `DelinquencyInfo`, `Limit`, mortgage-specific clusters, and escrow rollups in their grouped form.
- **Volatile subresources missing.** The `Loans` tag advertises "volatile subresources (balances, schedule)." No `GET /v1/loans/{id}/balances` or `GET /v1/loans/{id}/schedule` is declared. For the balances endpoint, the Account API already has a precedent (`GET /accounts/{accountId}/balances` returns `AccountBalancesResult` of typed `Balance` buckets); the loan equivalent could mirror this shape with a loan-specific key set (`PrincipalBalance`, `InterestAccrued`, `PayoffAmount`, `EscrowBalance`, etc.).
- **`GET /v1/loans/{id}/transactions` is commented out.** Per-loan transaction listing currently requires going through `POST /v1/loans/transactions/search` with `{ loanAccountId }` in the body. Activating the GET path would align the loan with the Account API pattern.
- **Three collateral variants pre-baked but commented out.** `CommodityCollateral` (agricultural products, metals, energy), `FinancialAssetCollateral` (securities, cash instruments), and `LifeInsuranceCollateral` (CSV assignments) are sketched in source with full descriptions and example amount keys. Activating any of these requires uncommenting the schema, the `oneOf` entry in `Collateral` and `CollateralRequest`, the `discriminator.mapping` entry, and the corresponding entry in the `CollateralType` enum. The plumbing is ready.
- **`GET /v1/loan-collaterals/{id}` semantics are confused.** The path parameter is documented as the "unique identifier for the loan-collateral relationship" but the operation summary is "Get Collateral Assets by Loan ID" and it returns an array of `LoanCollateral`. Either the path semantics should change to `{loanId}` (and the operation renamed `getCollateralsForLoan`) or the response should be a single `LoanCollateral`. Worth resolving.
- **`POST /v1/escrows/byId` is commented out.** Escrow retrieval by id is sketched but disabled. Activation would let clients pull a single escrow record without going through a by-loan-account-number search.
- **`LoanCollateral.relationshipId` vs `id`.** The relationship resource uses `relationshipId` rather than `id` as its server-managed identifier. This deviates from the rest of the suite where `id` is the canonical name. Same applies to `LoanPartyRelationship.relationshipId`. Reconciling to `id` would simplify cross-resource patterns.
- **`PartyRole` description has spillover text from the wrong source.** The `PartyRole` enum description begins with "Canonical values:" but the next paragraph is "Payload for creating a party-loan association. Use when linking an existing party to a loan via `POST /loans/{id}/parties` or when seeding relationships during loan boarding." This appears to be misplaced content from `LoanPartyRelationshipRequest` — and references a path (`POST /loans/{id}/parties`) that does not exist (the actual path is `POST /v1/loan-parties` with `loanAccountId` in the body). Worth a cleanup.
- **`POST /loans/{id}/parties` referenced in description but not declared.** As above. The actual idiom is `POST /v1/loan-parties` with the loan id in the body. Description should align with actual paths.
- **No pagination on relationship listings.** `GET /v1/loan-parties/{id}` returns an array; `GET /v1/loan-collaterals/{id}` returns an array; `POST /v1/loan-parties/byAccountNumber`, `POST /v1/loan-collaterals/byAccountNumber`, `POST /v1/loan-collaterals/byCollateral`, `POST /v1/escrows/byAccountNumber` all return bare arrays. For large commercial relationships (a single CRE loan can have a dozen guarantors and multiple cross-collateralized properties), pagination should be added. The wrapper pattern (`{ items: [...], pagination: {...} }`) used by `LoanSearchResponse` and `LoanTransactionsResponse` is already the precedent.
- **Address on `RealEstateCollateral` lives in two places.** `CollateralCommonFields.location` (the address mixin) and the implicit physical address tracked inside `RealEstateInfo` overlap. The spec resolves this by saying "Physical address captured in `Collateral.location`" — i.e., the `RealEstateInfo` does not duplicate it. Worth a doc note for integrators who might expect address inside the asset-specific bucket.
- **`escrows[]` embedded in `LoanAccount` vs. dedicated escrow resource.** `LoanAccount` includes an inline `escrows[]` array of `EscrowAccount`, while escrows are also a first-class resource at `/v1/escrows`. The spec notes "This property may not be available depending on the underlying implementation" — i.e., FIs that don't expose escrow inline can still expose them via the dedicated path. Worth keeping the duality intentional rather than collapsing.
- **`LoanTransaction` direction semantics.** Carries `direction: TransactionDirection` (CREDIT / DEBIT). For loan payments, a customer payment is a `CREDIT` to the loan (reducing principal) — which is the opposite of how the same payment appears on the customer's deposit account (a `DEBIT`). Worth a doc clarification, since this trips up integrators who think of "credit" only in the deposit sense.
- **`partyRelationshipsSeed` documentation mismatch.** The `LoanAccountRequest` description says "Supports creating the loan plus party relationships via `partyRelationshipsSeed`." The actual property name in the schema is `loanParties`, not `partyRelationshipsSeed`. A description / property-name reconciliation is in order.
- **No close / payoff controller endpoint.** Loan closure is implied by status transitions (`PaidOffDate`, `status.value: Closed` or `Matured`) reachable via `PATCH /v1/loans`. There is no dedicated controller endpoint for payoff (`POST /v1/loans/{id}/payoff`) or charge-off. This is consistent with the rest of the suite (Account API also lacks closure endpoints) and may be intentional — lifecycle transitions are PATCH operations rather than commands.
- **PartyRole discrepancy with Party API's free-form `relationshipType`.** `LoanPartyRelationship.partyRole` is a documented canonical-values string (`Borrower`, `Guarantor`, etc.). `Party.RelatedParty.relationshipType` (in the Party API and `commons.yaml`) is also a free-form string with suggested values (`Spouse`, `Co-Borrower`, `Guarantor`). The two overlap conceptually — and the Party API's `Co-Borrower` (with hyphen) doesn't match the Loan API's `CoBorrower` (no hyphen). A `commons.PartyRole` or `commons.RelationshipType` shared between the two APIs would unify this. Strong candidate for the deliberate reference-types refactoring pass.
