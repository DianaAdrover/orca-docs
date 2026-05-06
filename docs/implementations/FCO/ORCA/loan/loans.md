# Loans — Loan Account Lifecycle

> **Tag:** `Loans` — Loan account lifecycle endpoints. Lean retrieval (`LoanAccount`), detailed retrieval (`LoanAccountDetails`), volatile subresources (balances, schedule), and partial update (PATCH).
> **FCO service:** `acctservice` — `/acctservice/acctmgmt/accounts` (POST / PUT) · `/acctservice/acctmgmt/accounts/secured` (POST for GET)
> **Discriminator:** `AcctType = LOAN` (constant on every call)
> **Canonical spec:** `ORCA-spec/loan/loan-spec.md`
> **Mapping workbook tabs:** `POST Loan` · `GET Loan` · `PATCH Loan REV`

This document covers the six endpoints of the `Loans` tag: create, two read projections (lean and detailed), two volatile subresources (balances, schedule), and partial update. The domain-level framing and suite-wide conventions (`{AcctId}-{AcctType}` keys, `OvrdAutoAckInd`, `supplementaryData` rules, USD-only, error handling) live in [`loasn.md`](./loans.md) and the [FCO integration overview](../overview.md) and are only cross-referenced here.

---

## 1. Tag scope and status

| Endpoint | FCO operation | Workbook tab | Status |
|---|---|---|---|
| `POST /v1/loans` | Add Account (`AcctType = LOAN`) | `POST Loan` | **Mapped** |
| `GET /v1/loans/{id}` — lean (`LoanAccount`) | Get Account (`AcctType = LOAN`) | `GET Loan` | **Mapped** (canonical endpoint not yet declared — see §7) |
| `GET /v1/loans/{id}/detail` — rich (`LoanAccountDetails`) | Get Account + projection | — | **Debt** |
| `GET /v1/loans/{id}/balances` — volatile | Get Account + projection | — | **Debt** |
| `GET /v1/loans/{id}/schedule` — volatile | Get Account + schedule extraction | — | **Debt** |
| `PATCH /v1/loans/{id}` | Update Account (`AcctType = LOAN`) | `PATCH Loan REV` | **Mapped** |

---

## 2. The FCO `acctservice` — one service, three verbs

Premier's `acctservice` handles every account type (`DDA`, `SDA`, `CDA`, `LOAN`, `DDL`, `GLA`, `SDB`) through the same endpoint set. The `AcctType` discriminator selects the body shape:

| ORCA operation | HTTP verb | FCO path |
|---|---|---|
| Create (`POST /v1/loans`) | `POST` | `/acctservice/acctmgmt/accounts` |
| Retrieve (`GET /v1/loans/{id}`) | `POST` | `/acctservice/acctmgmt/accounts/secured` |
| Update (`PATCH /v1/loans/{id}`) | `PUT` | `/acctservice/acctmgmt/accounts` |

`POST .../secured` is Premier's idiom for reads on protected resources — the request carries the account keys in a POST body rather than a URL path. This keeps `AcctId` off the query string and out of access logs.

For `AcctType = LOAN`, the Premier body is `LoanAcctInfo` wrapped in the standard envelope (`AcctKeys`, `AcctStatus`, `OvrdAutoAckInd`). Deposit and GL accounts use the same envelope with different info blocks (`DepositAcctInfo`, `GLAcctInfo`).

---

## 3. `POST /v1/loans` — create a loan

**Premier operation:** `POST /acctservice/acctmgmt/accounts`, body shape `LoanAcctInfo`.

### 3.1 Required inputs

| ORCA field | FCO field | Mapping |
|---|---|---|
| `loanParty[*].partyId` (≥ 1 with primary role) | `PartyAcctRelInfo[].PartyRef.PartyKeys.PartyId` | Direct. At least one primary borrower is mandatory. |
| `loanParty[0].supplementaryData.order = "First"` | `PartyAcctRelInfo[0].PartyAcctRelData[].PartyAcctRelOrder = "First"` | Required on the primary borrower. |
| `productId` | `LoanAcctInfo.ProductIdent` | Direct. Drives rate table, accrual method, fee structure, schedule template, default fields. |
| `amounts["InitialLoanAmount"]` | `LoanAcctInfo.InitialAmount.Amt` | Direct. Decimal, e.g. `"10035.00"`. |
| `currency` | `LoanAcctInfo.InitialAmount.CurCode.CurCodeValue` | Direct. Premier v11.0: `USD` only. |
| `dates["openDate"]` | `LoanAcctInfo.OpenDt` | Direct. `yyyy-mm-dd`. |
| `dates["maturityDate"]` | `LoanAcctInfo.MaturityDt` | Direct. Required for term loans. `yyyy-mm-dd`. |
| `supplementaryData.interestRate` | `LoanAcctInfo.Rate` | Decimal percentage, e.g. `9.9`. Required. |

The adapter additionally sets two constants on every POST:

- `LoanAcctInfo.AcctType = "LOAN"`
- `InitialAmount.CurCode.CurCodeType = "ISO4217-Alpha"`

And one derived control:

- `PartyAcctRelInfo[].TaxReportingOwnerInd = true` for the primary borrower.

### 3.2 Portfolio and account-number assignment

Premier carries multiple identifiers under `LoanAcctInfo.AcctIdent[]`, discriminated by `AcctIdentType`. The three consequential at create time:

| `AcctIdentType` | ORCA canonical | Purpose at create |
|---|---|---|
| `PORT` | `portfolioId` | Portfolio the new loan attaches to. If absent, Premier auto-assigns from the product's default portfolio. |
| `CLOC` | `identifiers["CLOC"]` | Credit-line account number. Sent **in place of** `PORT` when the loan is drawn against an existing credit line. |
| `AcctNum` | `identifiers["AcctNum"]` | The account number to assign to the new loan. If absent, Premier generates one. |

The rule is: `PORT` **or** `CLOC`, not both.

### 3.3 Payment scheduling — up to four segments

`LoanAcctInfo.PmtSched[]` supports up to four segments per loan. Two semantically different uses share the same array:

- **Regular segments** — sequential phases of the loan timeline. No `PmtAmtOption`, no `NumberOfTimes`. Their `Occurrences` run back-to-back in time; summing them equals the total loan term.
- **Alternate segments** — overlays on top of regular segments. Identified by the presence of `PmtAmtOption` (e.g., `InterestOnly`) or `NumberOfTimes`. They **do not add time** — they override the payment behaviour for a portion of the regular schedule.

Canonical ORCA surfaces only the primary segment:

| ORCA field | FCO field |
|---|---|
| `loanTerm.value` | `PmtSched[0].RecurModel.RecurRule[].Occurrences` (regular segments only; excluding alternate-segment overlays) |
| `loanTerm.unit` | `PmtSched[0].RecurModel.RecurRule[].RecurType` (`Monthly` / `Weekly` / `BiWeekly` / `Annual` / `Maturity`) |
| `dates["startDate"]` | `PmtSched[0].RecurModel.RecurRule[].RecurStartDate` |
| `amounts["PaymentAmount"]` | `PmtSched[0].CurAmt.Amt` |

Segments `[1..n]` (balloon, interest-only, step-up) ride through `supplementaryData.pmtSched[]`. `PmtSchedIdent` starts at `"1"` on segment `[0]` and increments — Premier rejects duplicates. `PmtSchedIdent` is product-driven (noted in the workbook); the adapter passes through the value rather than assigning it.

**Balloon example** — 120-month term with 119 amortizing payments + one balloon: `PmtSched[0].RecurType = "Monthly"` with `Occurrences = 119`, then `supplementaryData.pmtSched[1].recurType = "Maturity"` with `Occurrences = 1`.

**Interest-only + amortizing example** — 24 months interest-only followed by 119 amortizing: `PmtSched[0]` carries the 143-month regular schedule; `supplementaryData.pmtSched[1]` carries an alternate segment with `PmtAmtOption = "InterestOnly"` and `NumberOfTimes = 24`.

### 3.4 Interest rate configuration

Beyond `supplementaryData.interestRate → LoanAcctInfo.Rate`:

- `supplementaryData.intRateData.accrualMethod → LoanAcctInfo.IntRateData.AccrualMethod` — `PrincipalAndInterest`, `PrincipalPlusInterest`, `Amortized`, `Rule78th`, `AddOnInterest`, `NegativeAmortization`. Required for all loans.
- `supplementaryData.intRateData.dailyAccrual → LoanAcctInfo.IntRateData.DailyAccrual` — `Actual365`, `Actual360`, `Standard360`. The combination of `AccrualMethod` + `DailyAccrual` selects the effective calculation method (`P&I + Actual365` = 365/365 standard; `P&I + Actual360` = 30/360).
- `supplementaryData.maturityIntCalc.rateType → LoanAcctInfo.MaturityIntCalcData.MaturityIntRateType` — `CurrentRate`, `RateAdjuster`, `RatePlusAdjuster`, `RatePlusAdjusterPct`. Rate applied after maturity.

For ARM / variable-rate loans, `supplementaryData.rateChangeData[]` maps to `LoanAcctInfo.RateChangeData[]`:

| Field | Values | Notes |
|---|---|---|
| `varianceFactorType` | `Variance`, `Factor`, `IndexPlus`, `Fixed`, `ScheduledRate` | Required for ARMs. |
| `rateVariance` | decimal | Spread when `varianceFactorType = Variance`. |
| `rateFactor` | decimal | Index-percentage when `varianceFactorType = Factor`. |
| `floorRate`, `ceilingRate` | decimal | Optional rate bounds. |
| `recurType` | `None`, `Monthly`, `Quarterly`, `SemiYearly`, `Yearly`, `Once`, `Maturity` | `None` = manual; `Once` = single future change. |
| `nextRateChangeDate` | `yyyy-mm-dd` | Required when `recurType ≠ None`. |
| `roundingOption` | `None`, `Up`, `Down`, `NearestEighth`, `RoundDown` | — |
| `rateVarianceTwo` | decimal | Secondary adjuster for split-rate products. |

### 3.5 Specialized loan clusters

For loans that use them, the following groups ride through `supplementaryData`:

- **HMDA / CRA** — `supplementaryData.hmda.*` → `LoanAcctInfo.HomeMortgageDisclosure.*`. Fields: `mortgageType` (`Conventional`, `FHA`, `VA`, `FmHA`, `FHLMC`, `FNMA`, `GNMA`, `Other`, `Unclassified`), `improvementCode` (`HomePurchase`, `HomeImprovement`, `Refinancing`), `propertyState`, `censusTract`, `cra.reportingIndicator` (boolean), `mortgageReportingData[]`. Required for HMDA-reportable mortgages.
- **SBA** — `supplementaryData.sba.status` → `LoanAcctInfo.SBAData.SBAStatus` (`Current`, `PastDue`, `PurchasedBySBA`, `FullyDisbursed`); `supplementaryData.sba.gpNumber` → `SBAData.GPNumber`. SBA loans only.
- **Student loan** — `supplementaryData.studentLoan.{typeCode, status, overrideRate}` → `LoanAcctInfo.StudentLoanData.*`. The override rate covers subsidized in-school deferment periods.
- **Dealer** — `supplementaryData.dealers[].{dealerId, reserveType, reserveRate, reserveAmount}` → `LoanAcctInfo.Dealer[].*`. Required when `directIndirectCode = Dealer`. `dealerId` must be > 0 for indirect loans.
- **Credit insurance** — `supplementaryData.insurance[]` → `LoanAcctInfo.CreditInsurance[]`. One entry per coverage type: `CreditLife`, `Disability`, `InvoluntaryUnemployment`, `GAP`. Premium calculation per entry: `SinglePremium` (lump sum financed at origination), `MonthlyOutstanding` (on balance), or `MonthlyOriginal` (on original amount). For rate-based methods, `ratePlan` points at the LAS insurance rate schedule.

The full field list per cluster is in the `POST Loan` tab sections labelled `HMDA / HOME MORTGAGE DISCLOSURE`, `SBA DATA`, `STUDENT LOAN DATA`, `DEALER`, and `INSURANCE (Credit / CPI)`.

### 3.6 Request example

```http
POST /v1/loans HTTP/1.1
Host: orca.portx.io
Authorization: Bearer eyJhbGciOi...
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/json
Idempotency-Key: 9f4f2a0e-2e1b-4e3b-8a6e-9b2c4f6d1a33

{
  "loanParty": [
    {
      "partyId": "0000001234",
      "role": "Borrower",
      "supplementaryData": { "order": "First" }
    }
  ],
  "productId": "CRE-MORT-001",
  "portfolioId": "82361",
  "loanName": "123 Main St Mortgage",
  "amounts": { "InitialLoanAmount": "350000.00" },
  "currency": "USD",
  "dates": {
    "openDate":     "2026-04-15",
    "maturityDate": "2056-04-15",
    "contractDate": "2026-04-15",
    "startDate":    "2026-05-15"
  },
  "loanTerm":   { "value": 360, "unit": "Monthly" },
  "secured": true,
  "supplementaryData": {
    "ovrdInd":      true,
    "interestRate": 6.75,
    "revolvingLoanCode": "SingleAdvance",
    "directIndirectCode": "Direct",
    "intRateData": {
      "accrualMethod": "PrincipalAndInterest",
      "dailyAccrual":  "Actual365"
    },
    "hmda": {
      "mortgageType":    "Conventional",
      "improvementCode": "HomePurchase",
      "propertyState":   "CA",
      "censusTract":     "06075020100",
      "cra": { "reportingIndicator": true }
    },
    "collateralCode": "326",
    "callReportCode": "110"
  }
}
```

Premier responses carry `AcctKeys.AcctId` and `AcctKeys.AcctType`; the adapter concatenates into the canonical `id = "{AcctId}-LOAN"` on the way out.

---

## 4. `GET /v1/loans/{id}` — lean retrieval (`LoanAccount`)

**Premier operation:** `POST /acctservice/acctmgmt/accounts/secured` with `AcctKeys = { AcctId, AcctType = "LOAN" }` in the body.

The canonical endpoint is not yet declared in the ORCA spec (see §7). The mapping in `GET Loan` is ready and defines the `LoanAccount` projection returned today by downstream consumers (search result shapes, loan-party GET embeds).

### 4.1 Identification

| FCO field | ORCA field | Mapping |
|---|---|---|
| `AcctKeys.AcctId` + `AcctKeys.AcctType` | `id` | Concatenate `{AcctId}-{AcctType}` |
| `AcctKeys.AcctId` | `accountNumber` | Direct |
| `AcctIdent[AcctIdentType=EXT].AcctIdentValue` | `externalId` | Direct (falls back to `id` when absent) |
| `AcctIdent[]` (all other types) | `identifiers{}` | Keyed map: `AcctIdentType` → key, `AcctIdentValue` → value. `PORT` and `EXT` are already promoted and excluded from the map. Typical additional keys: `COMMITMENT`, `CUSIP`, `ABA`. |

### 4.2 Classification — derivation-driven

| ORCA field | Source | Strategy |
|---|---|---|
| `loanName` | `LoanAcctInfo.Nickname` (fallback: `AcctTitle`) | Direct, with fallback. |
| `loanType` | `LoanAcctInfo.ProductIdent` → product description lookup → canonical mapping | **External mapping table needed** — per-FI product catalogue. Canonical values: `Mortgage`, `HELOC`, `Auto`, `Personal`, `Student`, `CommercialTerm`, `CRE`, `Construction`, `LOC`, `Boat`, `RV`, `Equipment`, `SBA`, `Other`. |
| `amortizationType` | `IntRateData.AccrualMethod` + `RevolvingLoanCode` | **External mapping table needed**. `PrincipalAndInterest` + `SingleAdvance` → `Amortizing`; `PrincipalAndInterest` + `Revolving` → LOC (tracked separately in `supplementaryData`). |
| `productId` | `LoanAcctInfo.ProductIdent` | Direct. |

### 4.3 Status and accrual

| ORCA field | Source | Strategy |
|---|---|---|
| `status.value` | `LoanAcctInfo.AcctDtlStatus` | **External mapping table needed**. `AcctDtlStatus` is a client-defined code; canonical values are `Active`, `Current`, `PastDue`, `Default`, `Matured`, `Closed`, `ChargedOff`, `Delinquent`, `InForeclosure`, `Forbearance`, `Modification`. **Do not use `AcctStatus.AcctStatusCode`** — that reports record validity (`Valid`), not loan state. |
| `status.date` | `AcctStatus.EffDt` | Direct. ISO 8601 datetime. |
| `accrualStatus` | `NonAccrualInd` + `ChargeOffInd` | Derive. `NonAccrualInd=false` → `Accruing`; `NonAccrualInd=true` → `NonAccrual`; `ChargeOffInd=true` → `Reversed`. **Do not use `IntRateData.AccrualCode`** — it is a client-defined numeric with no standardized meaning. |

### 4.4 `amounts{}` — live balance map

Every `LoanAcctInfo.AcctBal[BalType=X]` becomes an entry in the canonical `amounts{}` map keyed on the ORCA-canonical balance name:

| FCO `BalType` | ORCA `amounts{}` key |
|---|---|
| `Principal` | `PrincipalBalance` |
| `InterestDue` | `InterestAccrued` |
| `Escrow` | `EscrowBalance` |
| `AvailCredit` | `AvailableCredit` |
| `DrawnAmt` | `DrawnAmount` |
| `UndrawnAmt` | `UndrawnAmount` |
| `PastDue` | `PastDueAmount` |
| `LateFee` | `LateFeeBalance` |
| `Orig` | `OriginalLoanAmount` |
| `PayOffAmt` | `PayoffAmount` |

Regular payment amount comes from a composite field, not a balance bucket: `LoanAcctInfo.RegPmt.PmtCompositeAmt[CompositeCurAmtType=Total].CurAmt.Amt` → `amounts["PaymentAmount"]` (with `AcctBal[BalType=PmtDue]` as secondary source).

Additional balance entries — `LoanExposure`, `ClosingLedger`, `ChargeOff`, `CreditLimit`, `DeferredFee`, `DeferredCost` — ride through `supplementaryData.balances.*` rather than the canonical `amounts{}` map.

### 4.5 `dates{}` — keyed map

Premier splits loan dates across three locations, all collapsed into the canonical `dates{}` map:

| Source | `dates{}` key |
|---|---|
| `LoanAcctInfo.OpenDt` (+ cross-check `OriginationDt`) | `OriginationDate` |
| `LoanAcctInfo.MaturityDt` | `MaturityDate` |
| `PmtSched[0].RecurModel.RecurRule[0].RecurStartDate` (or `DuePmt.DueDt`) | `FirstDueDate` |
| `NextPmt.PmtDt` | `NextDueDate` |
| `DateData[DateType=LastTrn].DateValue` | `LastPaymentDate` |
| `RateChangeData[0].NextRateChangeDt` (only when `RateChangeRecurType ≠ None`) | `RateReviewDate` |
| `EscrowCtrlData.NextAnalysisDt` | `NextEscrowAnalysis` |

Premier's own `DateData[]` uses its own `DateType` as the canonical dates-map key for anything not promoted above.

### 4.6 Loan term — derived from `PmtSched[0]`

| ORCA field | Source |
|---|---|
| `loanTerm.value` | `PmtSched[0].RecurModel.RecurRule[0].Occurrences` — sum across **regular segments only** when the schedule is multi-segment. Fallback: `(MaturityDt − OpenDt) ÷ payment frequency`. |
| `loanTerm.unit` | `PmtSched[0].RecurModel.RecurRule[0].RecurType` |

---

## 5. `GET /v1/loans/{id}/detail` — `LoanAccountDetails`

**Status:** debt.

The canonical `LoanAccountDetails` projection is lean-plus-deep (`LoanAccount` + all `supplementaryData` clusters: rate-change data, late-fee configuration, delinquency profile, HMDA, dealer, SBA, student, credit insurance, client-defined flex fields, admin / branch / officer, notices, address data, statement preferences). The `GET Loan` tab already contains the full field list — what is missing is the canonical-side endpoint declaration.

When declared, the same `POST /acctservice/acctmgmt/accounts/secured` call produces the body; the only difference from the lean endpoint is which fields the adapter projects into the response. No additional FCO call is required.

---

## 6. `PATCH /v1/loans/{id}` — partial update

**Premier operation:** `PUT /acctservice/acctmgmt/accounts`, body shape `LoanAcctInfo` under the standard envelope.

### 6.1 Semantics

Premier's Update Account is effectively a PUT — the sent `LoanAcctInfo` replaces the corresponding sections on the stored record. The ORCA layer accepts JSON Merge Patch (canonical PATCH) and translates: omitted fields are preserved by only sending the sections that carry changed values. The adapter does not send fields the caller did not provide.

`AcctKeys` goes in the top-level envelope, not inside `LoanAcctInfo`. The canonical path parameter `id` (composite `{AcctId}-LOAN`) is split into `AcctKeys.AcctId` + `AcctKeys.AcctType` before the call.

On every PATCH the adapter additionally sets:
- `OvrdAutoAckInd = true` (from `supplementaryData.ovrdInd` — defaults to `true` for automated flows; see overview §4.5).
- `NicknameOption` — derived from `loanName` presence: `Printed` if `loanName` is set, `NotPrinted` otherwise.
- `AcctTitleOption = "Printed"` when `supplementaryData.accountTitle` is being updated.

### 6.2 Read-only fields — cannot be changed via Update Account

The `PATCH Loan REV` workbook tab classifies every field as writable, read-only. The large read-only families:

| Family | Fields | Reason |
|---|---|---|
| **Identity** | `id`, `accountNumber`, `externalId`, `identifiers{}` | Premier identifiers are immutable post-origination. |
| **Product** | `productId`, `loanType`, `amortizationType` | `ProductIdent` cannot be changed after origination; derived fields follow. |
| **Lifecycle** | `status.value`, `status.date`, `accrualStatus` | System-managed — status changes happen through operational transactions (payments, charge-off batch, non-accrual workflows), not through file maintenance. |
| **Currency** | `currency` | Established at origination. Premier does not support currency change. |
| **Live balances** (all `amounts{}` entries) | `PrincipalBalance`, `InterestAccrued`, `EscrowBalance`, `AvailableCredit`, `DrawnAmount`, `UndrawnAmount`, `PastDueAmount`, `LateFeeBalance`, `OriginalLoanAmount`, `PayoffAmount` | All are system-computed live balances (`AcctBal[]`). Not modifiable. |
| **Open / origination date** | `openDate`, `identifiers["CommitmentId"]` | Immutable post-creation. |
| **Accrual configuration** | `supplementaryData.intRateData.accrualMethod`, `dailyAccrual`, `minimumInterest` | `IntRateData` is absent from the FCO Update body — product-driven. |
| **Pending credit limit** | `supplementaryData.pendingCreditLimit.*` | `PendingAvailCredit` is absent from the FCO Update body. |

Callers that try to PATCH a read-only field are rejected with ORCA `422` before the Banking Hub call.

### 6.3 Writable fields — categories

The `PATCH Loan REV` tab has 29 sections of writable fields. Headlines:

- **Cosmetic** — `loanName`, `supplementaryData.accountTitle`, account preferences (language, statement delivery).
- **Loan classification** — `revolvingLoanCode`, `directIndirectCode`, `accountOpenMethod`, `reportGroupCode`, `paymentFrequency` (update-only field; cross-references `PmtSched[0].RecurType`).
- **Interest rate (current rate only)** — `supplementaryData.interestRate → LoanAcctInfo.Rate`. The accrual method and day-count are read-only (above). `maturityIntCalc.rateType` and `productInterestRateId` are writable.
- **Rate-change (ARM)** — the full `rateChangeData[]` array is writable (variance factor, factor, floor, ceiling, recur type, next change date, rounding).
- **Revolving / LOC** — `locAdvance.waiveAdvanceFeeIndicator`. The pending credit-limit cluster is read-only.
- **Payment scheduling** — the `PmtSched[]` array is writable, addressed as `supplementaryData.paymentSchedules[]`. `loanTerm.value` and `loanTerm.unit` update through segment `[0]`'s `Occurrences` and `RecurType`.
- **Interest billing** — `interestBilling.recurType`.
- **Loan billing (auto-draft)** — billing method, auto-pay account (`AcctId` + `AcctType`), auto-pay option, draft-amount option, draft-delay days, recurrence.
- **Posting restrictions** — `pmtPostingRestrictions.reasonCode`, `advPostingRestrictions.{reasonCode, pastDueDays}`.
- **Admin / Branch / Org** — originating branch, responsible branch, OED code, relationship managers, NAICS, cost center, call-report code, class code, account-type code, accounting method, handling code, risk ranking.
- **Collateral & credit risk (account-level)** — `secured` (boolean), `collateralCode`, `ltvPercent`, `creditRisk[]`. The pledge relationship itself is managed through the **Loan Collaterals Relationships** tag.
- **Late fee** — calc option, balance percent, grace days, min/max amounts.
- **Delinquency** — `delinquentRateData`, `pastDueProfileData[]`.
- **Origination amounts** — add-on interest, expenses financed, fees financed, fees prepaid, sold amount, sold percent.
- **Escrow control** — next analysis date, recurrence type, cushion.
- **FDIC amounts** — FDIC-specific balance buckets for deposit insurance reporting.
- **HMDA**, **Student loan**, **SBA** — per-cluster writable fields.
- **Statement / notice preferences** — delivery method, notice data.
- **Account memos** — free-text memo entries.
- **Addresses** — address-record links via `AddressIdent[]`.
- **Additional date data** — `DateData[]` entries other than the promoted canonical dates.
- **Account preferences & misc** — language, print defaults.
- **Split-rate data** — secondary-rate configuration for split-rate products.
- **Rate matrix tiers** — tiered-rate lookup.

The per-field detail (enum values, Premier max lengths, cross-field requirements) lives in the `PATCH Loan REV` tab — one row per field with a `Writable` / `Read-Only` / `Identifier` flag in the last column.

### 6.4 Example — rename a loan and update its interest rate

```http
PATCH /v1/loans/1082111042-LOAN HTTP/1.1
Host: orca.portx.io
Authorization: Bearer eyJhbGciOi...
X-Financial-Institution-Id: ACME-FI-001
Content-Type: application/merge-patch+json
Idempotency-Key: 33a9f1bc-7d55-4a2e-b018-b2d5e3c9a6f1

{
  "loanName": "123 Main St Mortgage — Refi",
  "supplementaryData": {
    "ovrdInd": true,
    "interestRate": 6.25
  }
}
```

The adapter translates to a `PUT /acctservice/acctmgmt/accounts` body containing only `AcctKeys`, `OvrdAutoAckInd = true`, and `LoanAcctInfo.{ Nickname, NicknameOption, Rate }`. No other sections of the stored record are touched.

---

## 7. Open items

Tag-scoped debts. Suite-wide debts live in the [overview §6](../overview.md#6-open-items-and-iteration-candidates); domain-level debts in [`loans.md` §7](./loans.md#7-open-items).

### 7.1 `GET /v1/loans/{id}` — canonical endpoint not declared

The `GET Loan` tab is ready; the canonical `LoanAccount` by-id endpoint is not yet in the ORCA spec. This is a canonical ORCA debt, not an FCO one. Once the endpoint is declared, the mapping drops in as-is. Until then:

- The same mapping defines the `LoanAccount` projection embedded in search responses and loan-party GETs.
- Direct retrieval of a single loan is not possible through ORCA today. Callers reach a loan either through the search endpoints (also not yet mapped — see §7.4) or indirectly via `/loan-parties/{id}`.

### 7.2 `GET /v1/loans/{id}/detail` — `LoanAccountDetails` projection

Canonical `LoanAccountDetails` is not yet declared. The FCO side is ready — the field set already lives in the `GET Loan` tab's `SUPPLEMENTARY DATA` sections. No new FCO call is required; it's purely a projection of the same Get Account response.

### 7.3 `GET /v1/loans/{id}/balances` and `/schedule` — volatile subresources

Both are canonical debts. The data exists on the Get Account response (`AcctBal[]` for balances, `PmtSched[]` for schedule) and would be projected from it. Design question pending: are these endpoints intended to be thin projections of Get Account, or should they call separate Premier services for fresher data? The mapping workbook does not yet distinguish.

### 7.4 No by-criteria searches

`/loans/byBorrower`, `/loans/byAccountNumber`, and similar criteria-scoped searches are canonical endpoints with no FCO mapping yet. Premier's Get Account operates on a known `AcctKeys` only. Searches would need either:

- A separate Premier inquiry service (Party list → accounts, or a criteria-scoped account inquiry) that has not been mapped.
- An adapter-side orchestration (find parties → find their account relationships → project `LoanAccount` summaries).

Neither path is decided. Until this lands, there is no way to locate a loan except via a known `loanAccountId`.

### 7.5 PATCH read-only surface is large

Close to a third of the `PATCH Loan REV` fields are `Read-Only` — notably accrual method, day-count, pending credit limit, all live balances, and `IntRateData` as a whole. These reflect Premier's Update Account body limitations, not an ORCA design choice. Callers whose workflow requires changing any of these (e.g., loan modifications that re-term or re-rate) need to escalate to Premier file-maintenance workflows that are out of scope for this integration.

### 7.6 `supplementaryData.accountPreference.language` on create only

`accountPreference.language` is documented on the POST Loan mapping but has no counterpart row in `PATCH Loan REV`. Workbook status is unclear — either a mapping gap on PATCH, or a deliberate create-only field. Pending clarification.

### 7.7 Fields flagged in the workbook

Rows marked with statuses other than `mapped` / `Writable` / `Read-Only` / `Identifier`. The recurring items:

- `PmtSchedIdent` — marked **`THIS IS SET BY THE PRODUCT`** in POST Loan rows R50 and R52. The adapter passes through the value provided by the caller; whether the adapter should instead derive it from the product template is an open product decision.
- `loanTerm.value` and `loanTerm.unit` — same note (`THIS IS SET BY THE PRODUCT`). Same question.
- `AcctIdent[AcctIdentType=EXT]` — marked read-only on PATCH; behaviour on POST is documented but the round-trip (POST → GET) is not fully verified in the workbook for FIs that rely on this identifier.
