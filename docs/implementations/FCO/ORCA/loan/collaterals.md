# Collateral — Pledged Asset Management

> **Tag:** `Collateral` — Pledged asset management: creation, valuation, and relations to loan accounts.
> **FCO service:** `collateralservice` — `/collateralservice/collateral/collateral` (POST / PUT) · `/collateralservice/collateral/collateral/secured` (POST for GET)
> **Canonical spec:** `ORCA-spec/loan/loan-spec.md` (`Collateral` polymorphic resource)
> **Mapping workbook tabs:** `POST Collateral` · `GET Collateral` · `PATCH Collateral REV`

This document covers the `Collateral` tag: creating, retrieving, and updating a collateral asset. The pledge of a collateral to a loan lives under the separate [`loan-collaterals.md`](./loan-collaterals.md) — the **Collateral** tag is about the asset itself; the **Loan Collaterals Relationships** tag is about which loan(s) each asset is pledged to.

Domain framing and suite-wide conventions (composite keys, `OvrdAutoAckInd`, `supplementaryData` rules, USD-only, error handling) live in [`loans.md`](./loans.md) and the [FCO integration overview](../overview.md) and are only cross-referenced here.

---

## 1. Tag scope and status

| Endpoint | FCO operation | Workbook tab | Status |
|---|---|---|---|
| `POST /v1/collaterals` | Add Collateral | `POST Collateral` | **Mapped** |
| `GET /v1/collaterals/{id}` | Get Collateral | `GET Collateral` | **Mapped** (canonical endpoint not yet declared — see §7) |
| `PATCH /v1/collaterals/{id}` | Update Collateral | `PATCH Collateral REV` | **Mapped** (workbook flags the Update spec as unconfirmed — see §7) |
| `POST /v1/collaterals/by{Criteria}` | — | — | **Debt** — no FCO inquiry service mapped yet |

---

## 2. The FCO `collateralservice`

Premier's `collateralservice` has three verbs on a single resource:

| ORCA operation | HTTP verb | FCO path |
|---|---|---|
| Create (`POST /v1/collaterals`) | `POST` | `/collateralservice/collateral/collateral` |
| Retrieve (`GET /v1/collaterals/{id}`) | `POST` | `/collateralservice/collateral/collateral/secured` |
| Update (`PATCH /v1/collaterals/{id}`) | `PUT` | `/collateralservice/collateral/collateral` |

`POST .../secured` is Premier's idiom for reads on protected resources (the composite key goes in the POST body rather than on the URL). The same convention applies to `acctservice` reads — see [`loans.md`](./loans.md) §2.1.

The body is `CollateralInfo`. No matter which collateral type is being created / retrieved / updated, the outer body is the same — the `CollateralType` discriminator selects which inner blocks are active.

---

## 3. Polymorphism — seven types, name divergences, single request body

Canonical ORCA uses `allOf` composition over a `CollateralCommonFields` base with seven subtype flavours:

```
Collateral = CollateralCommonFields  +  (one of:
               VehicleCollateral
             | RealEstateCollateral
             | OtherPhysicalAssetCollateral
             | LifeInsuranceCollateral
             | CommodityCollateral
             | DepositAccountCollateral
             | OtherCollateral  )
```

The Premier discriminator `CollateralType` maps 1:1 but **three names diverge**:

| ORCA `collateralType` | Premier `CollateralType` | Name diverges? |
|---|---|---|
| `Vehicle` | `Vehicle` | — |
| `RealEstate` | **`Property`** | ✓ |
| `OtherPhysicalAsset` | **`OtherProperty`** | ✓ |
| `LifeInsurance` | `LifeInsurance` | — |
| `DepositAccount` | `DepositAccount` | — |
| `Commodity` | `Commodity` | — |
| `Other` | **`Basic`** | ✓ |

The adapter applies this translation on every read and write — the ORCA caller never sees the Premier names.

Each `CollateralType` activates a type-specific Premier block:

| `CollateralType` | Active block(s) |
|---|---|
| `Vehicle` | `CollateralInfo.VehicleData` · `LienHolderData[]` |
| `Property` (RealEstate) | `CollateralInfo.PropertyData` · `LienHolderData[]` · `PropertyData.LegalData` |
| `OtherProperty` (OtherPhysicalAsset) | `CollateralInfo.CollateralFilingData` (UCC) · `PropertyTypeCode` |
| `LifeInsurance` | `CollateralInfo.LifeInsuranceData` |
| `DepositAccount` | `CollateralInfo.DepositAcctCollateralData` |
| `Commodity` | `CollateralInfo.CommodityData` |
| `Basic` (Other) | Free-text `CollateralDesc` only |

Common fields (`CollateralDesc`, `CollateralValueAmt`, `ImpairedAmt`, `AppraisalData`, `LastReviewDt` / `NextReviewDt`, `PartyCollateralRelInfo[]`, `CollateralInsuranceData[]`, `PostAddr[]`) apply regardless of type.

Three of the seven types — **LifeInsurance, Commodity, DepositAccount** — are flagged **`⚠ NEXT RELEASE`** in the POST Collateral workbook tab. Their mapping rows exist and are provisional; they are not in scope for the current implementation. Vehicle, Real Estate, Other Physical Asset, and Basic (Other) are production-ready.

---

## 4. `POST /v1/collaterals` — create a collateral asset

**Premier operation:** `POST /collateralservice/collateral/collateral`, body shape `CollateralInfo` plus top-level `OvrdAutoAckInd`.

### 4.1 Required inputs (any type)

| ORCA field | FCO field | Mapping |
|---|---|---|
| `ownerPartyId` | `PartyCollateralRelInfo[0].PartyRef.PartyKeys.PartyId` | Derive. Sent as a dedicated relationship entry with `PartyCollateralRelType = "Owner"` and `PartyCollateralRelOrder = "First"`. The party must exist in Premier before the call. |
| `collateralType` | `CollateralInfo.CollateralType` | Enum — see §3. |
| `currency` | `CollateralInfo.CollateralValueAmt.CurCode.CurCodeValue` | Direct. USD only. |
| `amounts["CurrentValue"]` | `CollateralInfo.CollateralValueAmt.Amt` | Direct. |
| `supplementaryData.collateralCode` | `CollateralInfo.CollateralCode` | **Required by Premier.** Client-defined integer classification code — **external mapping table needed**; values come from the FI's Premier collateral specification. |
| `supplementaryData.collateralSpecCode` | `CollateralInfo.CollateralSpecCode` | **Required by Premier.** Specification code forming a unique key with `CollateralCode`. The combined key selects the right collateral record type. Integer only. |
| `supplementaryData.originatingBranch` | `CollateralInfo.OriginatingBranch` | **Required by Premier.** Branch that created the collateral record. Max 3 chars. |

Adapter constants:

- `CollateralValueAmt.CurCode.CurCodeType = "ISO4217-Alpha"`
- `PartyCollateralRelInfo[0].PartyCollateralRelType = "Owner"`
- `PartyCollateralRelInfo[0].PartyCollateralRelOrder = "First"`
- `CollateralIdent[CollateralIdentType=PORT]` — set when `externalId` is provided; `CollateralIdentType = "PORT"` is a constant.
- `PostAddr[].AddrType = "Primary"` for the primary address record.
- `PostAddr[].CountryCode.CountryCodeSource = "SPCountryCode"` and `OpenDt = current timestamp` when creating a new address inline.

`supplementaryData.ovrdInd` drives `OvrdAutoAckInd` — suite-wide convention (see overview §4.5).

### 4.2 Additional party relationships

Beyond the owner, up to N additional parties can be attached through `supplementaryData.partyRelationships[]` → `PartyCollateralRelInfo[1..n]`. Premier's full `PartyCollateralRelType` enum is:

`Appraiser`, `Beneficiary`, `Borrower`, `Broker`, `Builder`, `CoBorrower`, `Custodian`, `DoingBusinessAs`, `Executor`, `Fiduciary`, `InsuranceAgent`, `InsuranceCompany`, `Issuer`, `JointWithRights`, `Landlord`, `LienHolder`, `Owner`, `OwnerNonBorrower`, `PolicyHolder`, `Seller`, `Signer`, `OwnerSigner`, `Tenant`, `Trustee`

Client-defined values are also supported — the adapter passes them through.

`PartyCollateralRelOrder` ordinals: `First` is reserved for the owner (enforced by the adapter on POST). `Second` and `Third` each exist once; `Other` may repeat. Used for joint tenancy and joint-tenants-in-common structures.

### 4.3 Common amounts

| ORCA field | FCO field | Notes |
|---|---|---|
| `amounts["CurrentValue"]` | `CollateralValueAmt.Amt` | Market/book value. Currency from `currency`. |
| `amounts["ImpairedAmount"]` | `ImpairedAmt.Amt` | Non-pledgeable impaired portion. Premier subtracts from collateral value when calculating available pledge. |
| `amounts["MarginAmount"]` | `CollateralValueData.MarginAmt.Amt` | Disposal cost margin. **Mutually exclusive with `supplementaryData.valueData.marginPercent` → `MarginPercent`** — send one or the other. Adapter rejects with `422` when both are populated (noted at overview §6.3). |
| `amounts["OriginalAppraisedValue"]` | `AppraisalData.OriginalAppraisalAmt.Amt` | Appraisal amount at origination. |
| `amounts["PurchasePrice"]` | `CollateralValueData.PurchasePriceAmt.Amt` (for **Basic**) · `VehicleData.PurchasePriceAmt.Amt` (for **Vehicle**) | Two different Premier fields depending on type — see §4.8.1. |

### 4.4 Common dates

| ORCA field | FCO field |
|---|---|
| `dates["CreatedDate"]` | `CollateralInfo.CreateDt` (`yyyy-MM-ddTHH:mm:ss.sss` — default: current run date) |
| `dates["LastAppraisalDate"]` | `AppraisalData.LastAppraisalDt` |
| `dates["NextAppraisalDate"]` | `AppraisalData.NextAppraisalDt` |
| `dates["LastReviewDate"]` | `CollateralInfo.LastReviewDt` (cannot be > current run date) |
| `dates["NextReviewDate"]` | `CollateralInfo.NextReviewDt` (must be > current run date; drives the tickler report prior to review) |

### 4.5 Perfection — derived, not a direct field

`perfected` is a canonical boolean; Premier has no direct field for it. The adapter derives it from the presence and state of perfection-related records:

```
perfected = true  ⇔  ( CollateralFilingData[] present AND FilingAmendmentType ≠ Termination )
                  OR ( LienHolderData[] present )
```

On write, `perfected = true` is expressed implicitly by populating `CollateralFilingData[]` (UCC for physical assets) or `LienHolderData[]` (for titled assets). `perfected = false` or absent → those sections are omitted.

### 4.6 Location — address inline vs. existing address record

Premier's `PostAddr[]` array does double duty: it can reference an existing address record by id, or create a new one inline.

| Scenario | Send | Result |
|---|---|---|
| Point at an existing address | `supplementaryData.addressIdent` | `PostAddr[0].AddressIdent` populated alone — Premier looks up the record. |
| Create a new address | `location.addressLine`, `city`, `state`, `postalCode`, `country` (+ adapter sends constants `AddrType = "Primary"`, `CountryCodeSource = "SPCountryCode"`, `OpenDt = "Now"`, `OriginatingBranch = supplementaryData.originatingBranch`) | `PostAddr[0]` body populated — Premier creates the record. |

Additional addresses (alternate mailing, insured-property address, seller address, and so on) go through `supplementaryData.addresses[]` with the same dual mode per entry. The `supplementaryData.addresses[].use` enum carries the address relationship (`CollateralLocation`, `InsuranceCompany`, `InsuranceAgency`, `Seller`, `Beneficiary`, `Issuer`, `Broker`, `Trustee`, `Builder`, `Appraiser`, `LienHolder`, `PolicyHolder`, `Landlord`, `Property`, `Mailing`, `Home`, `Business`, `Personal`, `None`). One address record can carry multiple uses.

Premier's address length limits depend on the "Address and Name Length Option" (0–3) configured in the Miscellaneous spec. Addr2 requires Option 2 or 3.

### 4.7 Insurance records — primary + array

Two related slots. The canonical `insuranceInfo` carries the primary policy; additional policies ride through `supplementaryData.insuranceRecords[]`. Both map to `CollateralInfo.CollateralInsuranceData[]` — the primary is `InsuranceIdent = 1`, the rest increment.

| ORCA field (primary) | FCO field |
|---|---|
| `insuranceInfo.policyNumber` | `CollateralInsuranceData[0].PolicyNum` |
| `insuranceInfo.carrier` | `CollateralInsuranceData[0].CompanyIdent` |
| `insuranceInfo.coverageType` | `CollateralInsuranceData[0].CoverageData[0].CoverageType` |

`CoverageType` enum: `AllHullRisk`, `Collision`, `Comprehensive`, `Fire`, `Liability`, `Theft`, `Homeowners`, `Flood`.

The secondary array entries (`supplementaryData.insuranceRecords[].*`) carry richer fields that the canonical primary does not — agent/agency ids, deductible, premium, coverage term, effective/expiration dates, review dates, multi-coverage. These are listed in the `POST Collateral` tab section **"SUPPLEMENTARY DATA — Insurance Records Array"**.

**Multi-coverage per policy:** `supplementaryData.insuranceRecords[].coverages[]` maps to `CollateralInsuranceData[].CoverageData[]` — a single policy can carry multiple coverage types (e.g., homeowners + flood).

### 4.8 Type-specific payloads

#### 4.8.1 Vehicle

Activates `CollateralInfo.VehicleData`. Core fields:

| ORCA | FCO | Notes |
|---|---|---|
| `vin` | `VehicleData.VehicleIdentificationNum` | Covers autos (VIN), motorcycles (VIN), vessels (Hull ID), aircraft (registration). Max 20. |
| `make` | `VehicleData.Make` | Max 40. |
| `model` | `VehicleData.Model` | Max 40. |
| `year` | `VehicleData.ModelYear` | Integer. Max 5. |
| `titleNumber` | `VehicleData.TitleNum` | State-issued title/registration. Max 20. |
| `amounts["PurchasePrice"]` | `VehicleData.PurchasePriceAmt.Amt` | Distinct from `CollateralValueData.PurchasePriceAmt` used for Basic type. |

Lien holders are carried in `CollateralInfo.LienHolderData[]`. The primary lien is promoted to canonical top-level fields; additional liens go through `supplementaryData.lienHolders[]` — see §4.9.

#### 4.8.2 Real Estate (Premier `Property`)

Activates `CollateralInfo.PropertyData`. Classification:

| ORCA | FCO | Notes |
|---|---|---|
| `propertyType` | `PropertyData.PropertyType` | Enum — see below. |
| `occupancyType` | `PropertyData.PrimaryResidenceInd` | Derive: `OwnerOccupied` → `true`, `Investment` → `false`. Premier only captures primary-vs-non-primary residence; finer canonical values (second home, etc.) require `supplementaryData`. |

`PropertyType` enum has spelling quirks — Premier writes **`ManufactedHousing`** (not Manufactured) and **`MixedUsed`** (not MixedUse). Canonical ORCA normalizes the spelling on read. Full Premier enum: `Family1_4`, `MultiFamily_2_4`, `MultiFamily_5Plus`, `SingleFamily`, `MultiFamily`, `Condominium`, `HighRiseCondominium`, `DetachedCondominium`, `PUD`, `Commercial`, `Land`, `ManufactedHousing`, `ManufactedHousingSingleWide`, `ManufactedHousingDoubleWide`, `ManufactedHousingMultiWide`, `Cooperative`, `MixedUsed`, `None`.

Valuation & LTV:

| ORCA | FCO |
|---|---|
| `valueAmount` | `PropertyData.MarketValueAmt.Amt` (also feeds top-level `CollateralValueAmt`) |
| `cltvRatio` | `CollateralLoanToValueData.CombinedLTVExceptionRatio` |

Parcel & legal:

| ORCA | FCO |
|---|---|
| `parcelNumber` | `PropertyData.LegalData.Parcel` — APN / tax parcel identifier (max 60) |
| `supplementaryData.legalDescription` | `PropertyData.LegalData.LegalDesc` (max 60) |
| `supplementaryData.legalBlock` | `PropertyData.LegalData.Block` |
| `supplementaryData.legalLot` | `PropertyData.LegalData.Lot` |
| `supplementaryData.subdivision` | `PropertyData.LegalData.Subdivision` |

Construction / supplementary classification:

| ORCA | FCO | Values |
|---|---|---|
| `supplementaryData.buildingStatus` | `PropertyData.BuildingStat` | `None`, `Existing`, `Proposed`, `AlterationImprovement`, `SubstantiallyRehabilitated`, `UnderConstruction` |
| `supplementaryData.numberOfUnits` | `PropertyData.NumberOfUnits` | Integer, max 11 |

Title & lien: canonical `lienHolder`, `lienPosition`, `lienHolderAddress` represent the primary lien on the property; additional liens ride through `supplementaryData.lienHolders[]` — see §4.9.

The workbook currently has three RealEstate fields stubbed without mapping: `titleNumber`, `titleState`, `titleStatus` (POST Collateral rows R165–R167). Tracked as an open item in §7.

#### 4.8.3 Other Physical Asset (Premier `OtherProperty`)

Activates `CollateralInfo.PropertyTypeCode` as the classification and `CollateralInfo.CollateralFilingData` for the UCC track.

| ORCA | FCO | Notes |
|---|---|---|
| `category` | `PropertyTypeCode` | Integer. The canonical `category` is a string (`Equipment`, `Inventory`, `AccountsReceivable`, etc.); Premier uses FI-defined integer codes. **External mapping table needed** — the POST row is flagged `NEED FCO VALUES`. |

UCC filing — see §4.10.

#### 4.8.4 Basic (Premier `Basic`) — catch-all

No type-specific block. Description goes in `CollateralDesc`; `amounts["PurchasePrice"]` in `CollateralValueData.PurchasePriceAmt`; supplemental fields like `loanReason`, `occupancyCode`, `underwritingRatios[]`, `marketPricingCode`, `marketMarginPercent` go through `supplementaryData`.

### 4.9 Lien holders — primary + N array

Same pattern as insurance records. The canonical primary lien (`lienHolder`, `lienPosition`, `lienHolderAddress`) maps to `LienHolderData[0]`. Additional liens live under `supplementaryData.lienHolders[]` and map to `LienHolderData[1..n]`.

`supplementaryData.lienHolders[].lienHolderType` enum: `None`, `Corporation`, `Partnership`, `LLC`, `SoleProprietorship`, `Individual`, `CorporateTrust`, `Association`, `LimitedPartnership`, `LimitedLiabilityPartnership`, `IndividualTrust`, `ProfessionalLLC`, `NonProfitCorporation`, `NonProfitAssociation`, `GovernmentEntity`.

Rich fields available per lien: `lienAmount`, `lienAccountNumber`, `lienAccountDate`, `lienMaturityDate`, `transactionPurpose`, `pledgePriority`, `book`, `mortgageDate`, `recordingDate`, `recordersEntry`, `trustee`, `description`, `signersCount`, `fdicCertNumber`. One quirk: Premier computes pledge value by **subtracting** each lien's `LienAmt` from the collateral value when calculating the maximum loan credit amount and LTV — so the lien amount array is not purely informational.

### 4.10 UCC filing — **one `CollateralFilingData`, many `FilingHistory[]`**

This is the single most nuanced part of the collateral mapping.

Premier allows **exactly one** `CollateralFilingData` instance per collateral record — not an array. Multiple filing events (original UCC-1, continuation every 5 years, amendments, assignments, terminations) are stored as child entries in `CollateralFilingData.FilingHistory[]` within that single record.

Canonical ORCA `PhysicalAssetCollateral.uccFilings[]` is flat — a list of filing events. Round-tripping between the flat ORCA list and Premier's 1+N nested shape:

| ORCA (flat) | FCO (1+N nested) |
|---|---|
| `uccFilings[0]` (oldest / first event: usually UCC-1 Original) | `CollateralFilingData[0]` top-level fields — `FilingNum`, `FilingDt`, `FilingAmendmentType = "None"`, `OrigFilingNum` |
| `uccFilings[1..n]` (continuations, amendments, assignments, terminations) | `CollateralFilingData[0].FilingHistory[]` — each entry carries `FilingNum`, `FilingDt`, `FilingAmendmentType`, etc. |

`FilingAmendmentType` enum: `None` (= original UCC-1), `Continuation`, `Assignment`, `Termination`, `CollateralAmendment`, `PartyAmendment`. The ORCA canonical value `Original` maps to Premier `None`.

Other top-level `CollateralFilingData` fields:

| ORCA | FCO |
|---|---|
| `filingNumber` (primary) | `CollateralFilingData[0].FilingNum` (also echoed in `uccFilings[].currentFilingNumber`) |
| `filingJurisdiction` | Derived — Premier has no dedicated jurisdiction field on `CollateralFilingData`; adapter pulls from `PostAddr[0].StateProv` (collateral address) or uses `supplementaryData.filingJurisdiction` as an override. Flagged `only in GET` in the workbook. |
| `filingType` | `CollateralFilingData[0].FilingAmendmentType` — enum translation `Original → None`, rest 1:1. |
| `supplementaryData.uccFilings[].filingDate` | `CollateralFilingData[0].FilingDt` (original UCC-1 filing date; continuation required every 5 years from this date) |
| `supplementaryData.uccFilings[].lastFilingDate` | `CollateralFilingData[0].LastFilingDt` |
| `supplementaryData.uccFilings[].originalFilingNumber` | `CollateralFilingData[0].OrigFilingNum` |
| `supplementaryData.uccFilings[].description` | `CollateralFilingData[0].FilingDesc` (max 40) |

**Consequences for callers:**

- Listing a collateral's filing history on GET means flattening the 1+N nested shape back into `uccFilings[]`.
- Adding a new filing event on PATCH means appending to `FilingHistory[]`, not creating a new `CollateralFilingData` entry.
- Terminating a UCC filing sets the most recent `FilingHistory[]` entry's `FilingAmendmentType = "Termination"` (also cascades to `perfected = false`).

Several `uccFilings[]` rows in the workbook (filing events details, filing jurisdiction, filing type on each historical entry) are flagged `pending` — tracked in §7.

### 4.11 Appraisal history

`AppraisalData.AppraisalHistory[]` is a true array — unlike `CollateralFilingData`, each appraisal event is its own entry. `supplementaryData.appraisalData.appraisalHistory[]` maps 1:1. Per-entry fields: `id` (adapter-assigned sequential integer, max 5), `appraisedValue`, `appraisedDate`, `feeAmount`, `appraiserId`, `appraiserAddressId`, `expirationDate`, `relationshipManagerId`, `clientDefinedData[]`, `comments[]`.

`amounts["AppraisedValue"]` on GET is derived as the most recent entry: `AppraisalHistory[last].AppraisedValueAmt.Amt` ordered by `AppraisedValueDt`.

### 4.12 Other supplementary fields

- **Administrative**: `oedCode`, `originatingBranch`, `responsibleBranch`, `reportGroupCode` (000–999), `retention` (boolean — if true, record survives when no loans attached), `pledgeIndicator`.
- **Valuation controls**: `valueData.valueUpdateOption` (`None`, `Always`, `ApraisalDecrease`, `ApraisalIncrese` — Premier spelling retained), `valueData.marginPercent` (mutually exclusive with `amounts["MarginAmount"]`), `valueData.marginIndicator`, `valueData.marketPricingCode`, `valueData.marketMarginPercent`, `valueData.unitCount`.
- **Relationship managers**: `relationshipManagers[].id` + `role` (`Officer`, `SecondOfficer` — note the collateral-level set differs from the loan-level set, which adds `ReferralOfficer`).

### 4.13 Request example — vehicle collateral

```http
POST /v1/collaterals HTTP/1.1
Host: orca.portx.io
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: 2c3a5d9b-ba8f-4c11-90d2-a6f1c83b4e21

{
  "ownerPartyId":   "0000001234",
  "collateralType": "Vehicle",
  "description":    "2024 Ford F-150 — VIN 1FTFW1E8XNFA12345",
  "currency":       "USD",
  "amounts": {
    "CurrentValue":            "52000.00",
    "OriginalAppraisedValue":  "54000.00",
    "PurchasePrice":           "55450.00"
  },
  "dates":      { "LastAppraisalDate": "2026-04-10", "NextReviewDate": "2027-04-10" },
  "perfected":  true,
  "vin":   "1FTFW1E8XNFA12345",
  "make":  "Ford",
  "model": "F-150",
  "year":  2024,
  "titleNumber":       "CA-TITLE-998877",
  "lienHolder":        "ACME-FI-001",
  "lienPosition":      "1",
  "lienHolderAddress": "2046189",
  "supplementaryData": {
    "ovrdInd":            true,
    "collateralCode":     326,
    "collateralSpecCode": 10,
    "originatingBranch":  "1",
    "responsibleBranch":  "1"
  }
}
```

### 4.14 Response shape

The Add Collateral response carries the newly assigned `CollateralId`:

```json
{
  "Status": { "StatusCode": "I00000", "Severity": "Info", "SvcProviderName": "Premier" },
  "CollateralStatusRec": {
    "CollateralKeys": { "CollateralId": "55412" },
    "CollateralStatus": {
      "CollateralStatusCode": "Valid",
      "EffDt":                "2026-04-23T14:12:07.432"
    }
  }
}
```

The adapter surfaces canonical `id` directly from `CollateralId` — no composite. Premier collateral records are globally identified by a single integer; no `AcctType`-style discriminator applies.

---

## 5. `GET /v1/collaterals/{id}` — retrieve a collateral asset

**Premier operation:** `POST /collateralservice/collateral/collateral/secured` with `CollateralKeys.CollateralId` in the body.

The `GET Collateral` workbook tab documents the response shape. The canonical endpoint `GET /v1/collaterals/{id}` is not yet declared in the ORCA spec — same situation as `GET /v1/loans/{id}` (see [`loans.md`](./loans.md) §7.1). The mapping is ready; the canonical declaration is pending.

### 5.1 Identification on read

| FCO field | ORCA field |
|---|---|
| `CollateralInfo.CollateralKeys.CollateralId` | `id` — direct |
| `CollateralInfo.CollateralIdent[CollateralIdentType=PORT].CollateralIdentValue` | `externalId` |
| `CollateralInfo.CollateralDesc` | `description` |
| `CollateralInfo.CollateralType` | `collateralType` — enum translation (see §3) |
| `CollateralInfo.CollateralDetailStatus` | `status` — client-defined string; **external mapping table needed** to normalize into `Active`, `Released`, `PendingPerfection`, `Substituted`, `Liquidated` |
| `PartyCollateralRelInfo[OwnerInd=true OR PartyCollateralRelType=Owner].PartyRef.PartyKeys.PartyId` | `ownerPartyId` — derive: extract the single Owner entry from the party-relationship array |

The `ownerPartyId` derivation is flagged **`ONLY PRESENT IN ADD COLLATERAL`** in the workbook — Premier's Get Collateral response does return `PartyCollateralRelInfo[]`, but the workbook notes that the Owner entry might not always be recognizable on GET without walking the array. See §7.

### 5.2 Read-side projections

- **`amounts{}`** — the four canonical entries (`CurrentValue`, `ImpairedAmount`, `MarginAmount`, `OriginalAppraisedValue`) are projected from `CollateralValueAmt`, `ImpairedAmt`, `CollateralValueData.MarginAmt`, and `AppraisalData.OriginalAppraisalAmt`. `amounts["AppraisedValue"]` comes from the most recent entry in `AppraisalHistory[]`.
- **`dates{}`** — the five canonical entries (`CreatedDate`, `LastAppraisalDate`, `NextAppraisalDate`, `LastReviewDate`, `NextReviewDate`) project directly.
- **`perfected`** — derived from `CollateralFilingData[0].FilingNum` / `FilingAmendmentType` presence, or `LienHolderData[0].LienHolderNameIdent` presence (§4.5).
- **`location`** — first `PostAddr[AddrType=Primary]` entry maps to the canonical `location` object; the rest go through `supplementaryData.addresses[]`.
- **Type-specific fields** — read exactly as the POST side defines, with the enum name-translations of §3.

---

## 6. `PATCH /v1/collaterals/{id}` — update a collateral asset

**Premier operation:** `PUT /collateralservice/collateral/collateral`, body shape `CollateralInfo` with `CollateralKeys.CollateralId` as the routing identifier.

**⚠ Workbook caveat.** The `PATCH Collateral REV` tab carries a header note: *"No FCO Update Collateral endpoint found in Postman collection. Mutability assessed from Add Collateral body, GET response, and collateral domain logic. Confirm with FCO BankingHub Update Collateral spec before implementation."* The Banking Hub Update Collateral PDF exists in the project (`/collateralservice/collateral/collateral` with verb `PUT`) so the path is known — but the mutability classifications in the workbook were inferred rather than read from an Update-specific spec, and should be double-checked per field before going live. Tracked in §7.

### 6.1 Semantics

PATCH semantics follow the same pattern as Update Account — Premier's Update Collateral is a PUT, the adapter translates canonical JSON Merge Patch by only sending the sections that carry changed values.

`CollateralKeys.CollateralId` comes from the path parameter and sits in the routing envelope, not inside `CollateralInfo`. On every PATCH the adapter sets `OvrdAutoAckInd = true` (from `supplementaryData.ovrdInd`, default `true`).

### 6.2 Read-only fields

| Family | Fields | Reason |
|---|---|---|
| **Identity** | `id`, `collateralType` | Premier does not permit type changes after creation. |
| **Currency** | `currency` | USD only; set at creation. |
| **Create timestamp** | `dates["CreatedDate"]` | System-assigned, immutable. |
| **Derived fields** | `amounts["AppraisedValue"]` (from `AppraisalHistory[]`), `perfected` (from filing / lien presence) | Update the source records, not the derivation. |
| **Party ownership** | `ownerPartyId` | Managed via the PartyCollateralRel endpoint — **not** through Update Collateral. |

### 6.3 Writable categories

The `PATCH Collateral REV` tab has 17 writable sections. Headlines:

- **Common identity** — `externalId`, `description`, `status`.
- **Amounts** — `CurrentValue`, `ImpairedAmount`, `MarginAmount`, `OriginalAppraisedValue`, `PurchasePrice`, plus type-specific amounts (`FaceValue`, `CashSurrenderValue`, `HoldAmount`).
- **Dates** — `LastAppraisalDate`, `NextAppraisalDate`, `LastReviewDate`, `NextReviewDate`, plus type-specific (`PolicyEffectiveDate` for LifeInsurance, `MaturityDate` for DepositAccount).
- **Location** — primary address (full mutable) + additional addresses (`supplementaryData.addresses[]`).
- **Insurance info** (primary policy) — policy number, carrier, coverage type; plus the `supplementaryData.insuranceRecords[]` array.
- **UCC Filing records array** — `supplementaryData.uccFilings[]` → `CollateralFilingData.FilingHistory[]` entries (note §4.10's 1+N constraint applies in full on PATCH).
- **Lien Holder records array** — `supplementaryData.lienHolders[]`.
- **Type-specific** — Vehicle (VIN, make, model, year, title, amounts, first lien), Real Estate (property type, valuation, parcel, first lien), Other Physical Asset (UCC), plus the three **⚠ Next Release** clusters (LifeInsurance, Commodity, DepositAccount) whose PATCH rows exist but are out of scope for the current implementation.

The full field list is in the `PATCH Collateral REV` workbook tab.

### 6.4 Common PATCH scenarios

- **Record a new appraisal.** Append to `supplementaryData.appraisalData.appraisalHistory[]` with new `appraisedValue`, `appraisedDate`, `appraiserId`. Premier updates `amounts["AppraisedValue"]` automatically (derived). If `valueData.valueUpdateOption = Always` or `ApraisalIncrese`, Premier also updates `CollateralValueAmt`.
- **Update market value** directly. Set `amounts["CurrentValue"]` — bypasses the appraisal workflow.
- **Terminate a UCC filing.** Append a new `FilingHistory[]` entry with `amendmentType = "Termination"`. `perfected` flips to `false` on the next GET.
- **Add a second lien holder.** Append to `supplementaryData.lienHolders[]`. Premier subtracts the new `lienAmount` from available pledge.
- **Substitute collateral** (swap in an updated appraised value, new parcel data, etc.) as a record-level update. Then use the Loan Collaterals Relationships flow ([`loan-collaterals.md`](./loan-collaterals.md)) to repoint pledges if needed.

### 6.5 Request example — record a new appraisal

```http
PATCH /v1/collaterals/55412 HTTP/1.1
Host: orca.portx.io
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/merge-patch+json
Idempotency-Key: 7f2a1b3c-9d8e-4f56-a012-b3c4d5e6f789

{
  "dates": {
    "LastAppraisalDate": "2026-10-12",
    "NextAppraisalDate": "2028-10-12"
  },
  "supplementaryData": {
    "ovrdInd": true,
    "appraisalData": {
      "appraisalHistory": [
        {
          "id":                    2,
          "appraisedValue":        "48500.00",
          "appraisedDate":         "2026-10-12",
          "feeAmount":             "450.00",
          "appraiserId":           "APPR-44",
          "appraiserAddressId":    "2046412",
          "expirationDate":        "2028-10-12"
        }
      ]
    },
    "valueData": { "valueUpdateOption": "ApraisalDecrease" }
  }
}
```

Note: `appraisalHistory[].id` is the adapter-assigned sequential integer — here `2`, because the original appraisal at POST time was `1`. Premier retains both entries.

---

## 7. Open items

Tag-scoped open items. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates); domain-level debts in [`loans.md` §7](./loans.md#7-open-items).


### 7.3 No by-criteria searches

`POST /v1/collaterals/byCriteria` (search by collateral class, value range, lien holder) is a canonical gap. Premier's `collateralservice` has Add / Get / Update but no inquiry operation documented in the project PDFs. The only way to locate a collateral today is via a known `CollateralId`. Similar gap to the one described for Loans.

### 7.4 UCC filing — flat ↔ 1+N round-trip has pending rows

The round-trip between ORCA's flat `uccFilings[]` and Premier's `CollateralFilingData` + `FilingHistory[]` is the most intricate piece of this mapping (§4.10). The workbook has six rows flagged `pending` or `only in GET`:

- `supplementaryData.uccFilings[].filingEvents[].filingDate` / `filingNumber` / `amendmentType` — historical-entry mapping via `FilingHistory[]`.
- `supplementaryData.filing.number` / `jurisdiction` / `type` — duplicated-shape rows that overlap with `uccFilings[]`.
- `supplementaryData.uccFilings[].currentFilingNumber` — the "latest" resolution.

The flat-vs-nested contract needs a tighter definition before the PATCH-side append-to-FilingHistory flow can be relied on.

### 7.5 Real Estate title fields unmapped

`POST Collateral` rows R165–R167 (`titleNumber`, `titleState`, `titleStatus` on `RealEstateCollateral`) have the canonical ORCA name but no Premier field mapping. Either the fields are genuinely out of Premier's Real Estate capture surface (store in `supplementaryData`), or the Premier equivalent hasn't been identified yet. Both need workbook clarification.

### 7.6 `category` → `PropertyTypeCode` for Other Physical Asset needs FI code list

The canonical `OtherPhysicalAssetCollateral.category` is a string enum (`Equipment`, `Inventory`, `AccountsReceivable`, …) but Premier `PropertyTypeCode` is an FI-defined integer. The workbook row is flagged **`NEED FCO VALUES`** — the mapping table per FI is required at onboarding (listed in the suite-wide external-mapping-table inventory, [overview §6.2](../overview.md#62-external-mapping-table-inventory)). No default code list exists.

### 7.7 Next-release collateral types — LifeInsurance, Commodity, DepositAccount

POST Collateral tab rows R207 onward, and PATCH Collateral REV rows R171 onward, carry the **`⚠ NEXT RELEASE`** marker. Their mappings exist and are provisional but not in scope for the current implementation. These cover a meaningful chunk of cash-secured lending (DepositAccount) and private-banking scenarios (LifeInsurance, Commodity).

### 7.8 `ownerPartyId` extraction on GET

`GET Collateral` row R9 flags the `ownerPartyId` derivation as `ONLY PRESENT IN ADD COLLATERAL` — the POST request has a dedicated `ownerPartyId` field that's routed to `PartyCollateralRelInfo[0]` with `PartyCollateralRelType = "Owner"`, but on GET the same party relationship appears in the array without any guaranteed ordering. The adapter needs a consistent extraction rule: "the first `PartyCollateralRelInfo[]` entry where `PartyCollateralRelType = Owner` AND `PartyCollateralRelOrder = First`". Pending validation against real GET responses.

### 7.9 `CollateralDetailStatus` is client-defined

Premier `CollateralDetailStatus` is a client-defined string. The GET mapping classifies it as **external mapping table needed** to normalize into ORCA's canonical values (`Active`, `Released`, `PendingPerfection`, `Substituted`, `Liquidated`). Per-FI tables will need to be provisioned at onboarding.

### 7.10 Premier enum spelling quirks

Three enums carry Premier-internal spellings that must be preserved verbatim on the FCO wire — the adapter does not normalize these on the way in, and translates them on the way out:

- `PropertyType` — `ManufactedHousing` (not Manufactured), `MixedUsed` (not MixedUse), plus all the `ManufactedHousing*` variants.
- `CollateralValueData.ValueUpdateOpt` — `ApraisalDecrease`, `ApraisalIncrese` (not Appraisal*).

The canonical ORCA surface uses the correctly-spelled equivalents. Integrators reading the workbook will see the Premier spellings and should expect the canonical response to have the corrected ones.
