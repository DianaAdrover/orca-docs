# LENDING USE CASES USE CASES
---
# UCxx - Create Escrow Account

> **Connector:** `EscrowAccount → FCO Add Escrow`
> **Core:** Fiserv Premier
> **Status:** Implemented
> **Last updated:** 2026-04-16

---

## Table of Contents

1. [Summary](#Summary)
2. [Developer Onboarding Notes](#developer-onboarding-notes)
3. [Field-Level Reference](#field-level-reference)
4. [Enum Value Explanations](#enum-value-explanations)

---

## Summary

This connector enables Financial Institutions (FIs) to manage escrow accounts attached to loans through the ORCA integration layer, without writing directly to Fiserv Premier. It abstracts Premier's proprietary FCO (File Conversion Object) API into a clean, ISO-aligned ORCA interface.

```mermaid
sequenceDiagram
    participant FI as Financial Institution
    participant ORCA
    participant Wrapper as FCO Wrapper
    participant Core as FCO Core
    FI ->> ORCA: Open escrow account
    ORCA ->> Wrapper: Map request
    Wrapper ->> Core: Call FCO Add Escrow
    Core ->> Wrapper: Return 200 SUCCESS
    Wrapper ->> ORCA: Return 201 CREATED"
    ORCA ->> FI: Return response
```

### What it does


- Allows FIs to **open and configure escrow accounts** on existing loans via a single ORCA API call
- Supports all major escrow categories: **taxes, insurance, and other** (e.g. HOA fees)
- Handles **disbursement scheduling** — both recurring rules and fixed date schedules (up to 4 per escrow)
- Supports **insurance-specific data** (policy terms, premium rates, expiration)
- Supports **PMI, tax, and client-defined data** extensions
- Fully manages the **escrow review cycle** (frequency, next review date)

### Key differentiators

- **Lean core model:** Only the fields that matter across cores are promoted to first-class ORCA fields. Everything else flows through `supplementaryData`, keeping the interface stable across core upgrades.
- **ISO 4217 currency alignment:** Currency is expressed as standard ISO codes, not core-specific numeric values.
- **Flexible disbursement logic:** FIs can configure either a recurrence rule (e.g. monthly) or an explicit disbursement schedule, giving full control over timing and amounts.
- **Escrow analysis support:** The connector exposes the `includeInAnalysis` flag, allowing FIs to control whether an escrow participates in the annual escrow analysis review process — a key compliance touchpoint.

### Supported use cases

| Use Case | Supported |
|---|---|
| Property tax escrow on mortgage | ✅ |
| Homeowner's insurance escrow | ✅ |
| PMI escrow | ✅ |
| HOA fee escrow | ✅ (via Other category) |
| Multi-disbursement schedule (up to 4) | ✅ |
| Auto-disbursement payout options | ✅ |
| Escrow review cycle configuration | ✅ |
| Client-defined flex fields | ✅ |

---

## Developer Onboarding Notes

### Overview

This connector maps the ORCA `EscrowAccount` resource to the Fiserv Premier `FCO Add Escrow` operation. The adapter is responsible for translating ORCA's canonical fields and `supplementaryData` extensions into the Premier request structure under `EscrowInfo`.

### Key concepts before you start

**1. The loan must already exist**
The escrow is always attached to an existing loan. `loanAccountId` in ORCA maps to `EscrowInfo.AcctKeys.AcctId` in Premier. The adapter splits the ORCA compound `[AcctId]-[AcctType]` string into two separate fields: `AcctId` and `AcctType`. `AcctType` is always `LOAN` for escrow operations — do not make this configurable.

**2. EscrowCategory is derived from ORCA `purpose`**
Premier uses a three-value enum (`Taxes`, `Insurance`, `Other`). ORCA's `purpose` field may carry more granular values (e.g. multiple insurance subtypes). The adapter must collapse these:
- Any insurance-type purpose → `Insurance`
- HOA → `Other`
- Tax-related → `Taxes`

This collapsing logic lives in the adapter and must be kept in sync if new ORCA `purpose` values are introduced.

**3. `supplementaryData` carries most of the Premier-specific fields**
Fields that are too Premier-specific to be part of the lean ORCA core are passed through `supplementaryData` as key-value extensions. These are not validated by ORCA's schema — the adapter owns validation for these. Pay close attention to fields marked as **Required by provider** in the reference table below (e.g. `DisburseTo`, `DisburseMethod`, `DisburseAmtUpdateOption`).

**4. Disbursement: RecurRule vs DisburseSched — choose one**
Premier requires either a recurring rule (`RecurRule`) or a fixed schedule (`DisburseSched`), never both. The adapter must enforce mutual exclusivity. If both are present in `supplementaryData`, prefer `DisburseSched` and log a warning.

**5. Currency is always USD**
Premier currently supports USD only. The adapter hardcodes `CurCode.CurCodeValue = USD` and `CurCode.CurCodeType = ISO4217-Alpha` on all amount fields. Do not pass through currency from ORCA if it differs — reject with a validation error instead.

**6. EscrowCategory-scoped fields**
Several fields in `supplementaryData` are only valid for specific escrow categories. The adapter should enforce these guards:

| Field | Only valid for |
|---|---|
| `description` | `Other` |
| `insurance.*` | `Insurance` |
| `disburse.payee.agentId` | `Insurance` |
| `tax.*` | `Taxes` |
| `pmi.*` | Any, but typically `Insurance` |

Sending category-scoped fields for the wrong category may cause silent data issues in Premier — Premier does not always reject them.

**7. Expiration dates**
There are two distinct expiration date concepts:
- `supplementaryData.expirationDate` → `EscrowInfo.ExpDt` — when Premier auto-deletes the entire escrow record
- `supplementaryData.insurance.expirationDate` → `EscrowInfo.EscrowExpDt` — when the insurance policy expires

Do not confuse these. Both use `yyyy-mm-dd` format.

**8. Client-defined data**
Premier supports institution-specific flex fields via `ClientDefinedData`. These are pass-through from `supplementaryData.clientDefinedData[]`. Each item requires a `dataId` (max 5 chars) and `value` (max 40 chars). For `DropDown` type fields, the `value` must match a configured `EnumValue` in Premier — the adapter cannot validate this without a Premier metadata call.

### Adapter responsibilities summary

| Responsibility | Where |
|---|---|
| Split `loanAccountId` into `AcctId` + `AcctType` | Adapter |
| Collapse ORCA `purpose` → Premier `EscrowCategory` | Adapter |
| Enforce RecurRule vs DisburseSched mutual exclusivity | Adapter |
| Hardcode `CurCodeType = ISO4217-Alpha` | Adapter |
| Enforce category-scoped field guards | Adapter |
| Validate `supplementaryData` required-by-provider fields | Adapter |
| Pass through `clientDefinedData` as-is | Adapter (no deep validation) |

---

## Field-Level Reference

The table below covers every mapped field. **Required** = must be present for a valid Premier request. **Required by provider** = not enforced by ORCA schema but Premier will reject the request without it.

| ***ORCA Field*** | ***Premier Field (FCO***) | ***Rule*** | ***Required*** | Constraint | Notes |
|---|---|---|---|---|---|
| **ACCOUNT KEYS** | | | | | |
| loanAccountId `[AcctId]-[AcctType]` | EscrowInfo.AcctKeys.AcctId | Derive | Yes | Max 15 chars | Split the compound string on `-`. Left part = AcctId. |
| loanAccountId `[AcctId]-[AcctType]` | EscrowInfo.AcctKeys.AcctType | Derive | Yes | Always LOAN | Right part of split. Always hardcode to LOAN for escrow ops. |
| **ESCROW TYPE & CLASSIFICATION** | | | | | |
| purpose | EscrowInfo.EscrowCategory | Enum | Yes | 3 values | Adapter collapses ORCA purpose to Taxes / Insurance / Other. HOA → Other. |
| supplementaryData.escrowType | EscrowInfo.EscrowType | Suppl. | No | 1–99 | User-defined type code per LAS escrow type spec. |
| supplementaryData.description | EscrowInfo.Desc | Suppl. | No | Max 200 chars | **Only valid when EscrowCategory = Other.** Adapter must guard. |
| supplementaryData.includeInAnalysis | EscrowInfo.IncEscrowAnalysisInd | Suppl. | No | Boolean | Controls escrow analysis participation. Affects compliance reporting. |
| supplementaryData.cushionPaymentMonths | EscrowInfo.CushionPmtNum | Suppl. | No | 0–99 | Reserve months held as cushion. RESPA limits this to 2 months for most escrows. |
| **AMOUNTS & CURRENCY** | | | | | |
| openingBalance | EscrowInfo.EscrowCoverageAmt.Amt | Direct | No | Decimal | For Insurance = insured amount. For other categories, adapter maps to initial collection amount. |
| currency | EscrowInfo.EscrowCoverageAmt.CurCode.CurCodeValue | Direct | No | USD only | Premier supports USD only. Reject non-USD at adapter layer. |
| | EscrowInfo.EscrowCoverageAmt.CurCode.CurCodeType | Constant | Yes | ISO4217-Alpha | Hardcoded by adapter. |
| projectedMonthlyContributionAmount | EscrowInfo.DisburseData.DisburseAmt.Amt | Direct | No | Decimal | Maps to next disbursement amount in Premier. |
| **DISBURSEMENT DATA** | | | | | |
| supplementaryData.disburse.payee.vendorId | EscrowInfo.DisburseData.DisburseTo | Suppl. | **Prov.** | Max 6 chars | **Required by Premier.** Vendor number for disbursement payee. |
| supplementaryData.disburse.payee.agentId | EscrowInfo.DisburseData.AgentId | Suppl. | No | Max 6 chars | **Insurance only.** Adapter must guard against sending for Taxes or Other. |
| supplementaryData.disburse.refNum | EscrowInfo.DisburseData.DisburseRefNum | Suppl. | No | Max 60 chars | Taxes = property ID; Insurance = policy number. |
| supplementaryData.disburse.method | EscrowInfo.DisburseData.DisburseMethod | Suppl. | **Prov.** | N,Y,R,P,S,F | **Required by Premier.** Controls auto-payout behavior. See Enum section. |
| supplementaryData.disburse.recurrence.type | EscrowInfo.DisburseData.TimeFrame.RecurRule[].RecurType | Suppl. | No | See enums | **Mutually exclusive with DisburseSched.** Prefer DisburseSched if both present. |
| supplementaryData.disburse.recurrence.interval | EscrowInfo.DisburseData.TimeFrame.RecurRule[].RecurInterval | Suppl. | No | 1–9 | Default 1. For Yearly: 2 = every 2 years, etc. |
| supplementaryData.disburse.nextDisbursementDate | EscrowInfo.DisburseData.NextDisburseDt | Suppl. | Cond. | yyyy-mm-dd | Required if DisburseSched not provided. |
| supplementaryData.disburse.amtUpdateOption | EscrowInfo.DisburseData.DisburseAmtUpdateOption | Suppl. | **Prov.** | See enums | **Required by Premier.** Controls how next disbursement amount is updated. |
| supplementaryData.disburse.dateUpdateOption | EscrowInfo.DisburseData.DisburseDtUpdateOption | Suppl. | No | See enums | Controls how next disbursement date is updated after each disbursement. |
| **DISBURSEMENT SCHEDULE** | | | | | |
| supplementaryData.disburseSched[].schedId | EscrowInfo.DisburseData.DisburseSched[].DisburseSchedIdent | Suppl. | No | 1–4 | Up to 4 schedule entries. Overrides RecurRule if provided. |
| supplementaryData.disburseSched[].date | EscrowInfo.DisburseData.DisburseSched[].DisburseDt | Suppl. | No | yyyy-mm-dd | Scheduled disbursement date per entry. |
| supplementaryData.disburseSched[].amount | EscrowInfo.DisburseData.DisburseSched[].DisburseAmt.Amt | Suppl. | No | Decimal | Amount for this specific scheduled disbursement. |
| **INSURANCE DATA** | | | | | |
| supplementaryData.insurance.term.count | EscrowInfo.EscrowInsuranceData.Term.Count | Suppl. | No | Max 999 | **Insurance only.** Policy duration. Requires term.units. |
| supplementaryData.insurance.term.units | EscrowInfo.EscrowInsuranceData.Term.TermUnits | Suppl. | Cond. | Month, Years | Required when term.count is provided. |
| supplementaryData.insurance.premiumRate | EscrowInfo.EscrowInsuranceData.PremiumPct | Suppl. | No | Percent | **Insurance only.** Premium rate used to calculate insurance amount. |
| supplementaryData.insurance.expirationDate | EscrowInfo.EscrowExpDt | Suppl. | No | yyyy-mm-dd | **Insurance only.** Policy expiration. Different from EscrowInfo.ExpDt (record expiry). |
| **PMI DATA** | | | | | |
| supplementaryData.pmi.companyCode | EscrowInfo.PMIData.CompanyIdent | Suppl. | No | Numeric, max 2 | PMI company identifier. |
| supplementaryData.pmi.reportingCode | EscrowInfo.PMIData.ReportingCode | Suppl. | No | Numeric, max 2 | PMI reporting code for stock reporting and customer notification. |
| **TAX DATA** | | | | | |
| supplementaryData.tax.townshipCode | EscrowInfo.EscrowTaxData.TownshipCode | Suppl. | No | | **Taxes only.** Township ID for escrow tax record. |
| supplementaryData.tax.county | EscrowInfo.EscrowTaxData.County | Suppl. | No | Max 32 chars | **Taxes only.** |
| supplementaryData.tax.state | EscrowInfo.EscrowTaxData.StateProv | Suppl. | No | ISO 3166-2:US | **Taxes only.** US state/province code. |
| supplementaryData.tax.serviceContract | EscrowInfo.EscrowTaxData.TaxServiceData.ServiceContract | Suppl. | No | Max 30 chars | Tax service contract number for automatic tax reporting. |
| supplementaryData.tax.propertyValue | EscrowInfo.PropertyValueAmt.Amt | Suppl. | No | Decimal | **Taxes only.** Stated property valuation. |
| **REVIEW DATA** | | | | | |
| supplementaryData.review.frequencyType | EscrowInfo.ReviewData.ReviewFrequency.RecurType | Suppl. | No | See enums | Review cycle frequency. Drives escrow review report generation. |
| supplementaryData.review.frequencyInterval | EscrowInfo.ReviewData.ReviewFrequency.RecurInterval | Suppl. | No | Default 1 | Review frequency interval. Always 1 in current spec. |
| supplementaryData.review.nextReviewDate | EscrowInfo.ReviewData.NextReviewDt | Suppl. | No | yyyy-mm-dd | Next scheduled review date. |
| **PAYEE ADDRESS** | | | | | |
| supplementaryData.disburse.payee.addressId | EscrowInfo.DisburseData.PostAddr.AddressIdent | Suppl. | No | Max 17 chars | Address record ID for disbursement payee. |
| | EscrowInfo.DisburseData.PostAddr.AddrType | Constant | Yes | Primary | Hardcoded to Primary by adapter. |
| **EXPIRATION & LIFECYCLE** | | | | | |
| supplementaryData.expirationDate | EscrowInfo.ExpDt | Suppl. | No | yyyy-mm-dd | When Premier auto-deletes the escrow record. If omitted, retained until manually deleted. |
| **CLIENT-DEFINED DATA** | | | | | |
| supplementaryData.clientDefinedData[].dataId | EscrowInfo.ClientDefinedData[].DataIdent | Suppl. | Cond. | Max 5 chars | Required for new client-defined field. Unique identifier per FI configuration. |
| supplementaryData.clientDefinedData[].value | EscrowInfo.ClientDefinedData[].Value | Suppl. | Cond. | Max 40 chars | For DropDown flex fields, must match a configured EnumValue in Premier. Adapter cannot validate without a metadata call. |
| supplementaryData.clientDefinedData[].dataLength | EscrowInfo.ClientDefinedData[].DataLength | Suppl. | No | | Length of the client-defined data field. |
| supplementaryData.clientDefinedData[].expirationDate | EscrowInfo.ClientDefinedData[].ExpDt | Suppl. | No | yyyy-mm-dd | Auto-expiration date for this specific client-defined data item. |

> **Required legend:** **Yes** = always required · **Prov.** = required by Premier (not enforced by ORCA schema) · **Cond.** = conditionally required · **No** = optional

---

## Enum Value Explanations

### EscrowCategory (purpose)

| Value | Meaning | ORCA purpose values that map here |
|---|---|---|
| `Taxes` | Property tax escrow | `TAX`, `PROPERTY_TAX` |
| `Insurance` | Insurance escrow | Any insurance-type purpose |
| `Other` | All other escrow types | `HOA`, any unrecognized purpose |

### DisburseMethod (supplementaryData.disburse.method)

| Value | Meaning | When to use |
|---|---|---|
| `N` | No auto payout | Manual disbursement only |
| `Y` | Auto payout | Automatic on schedule |
| `R` | Auto when released | Disburse once a release condition is met |
| `P` | Pending | Disbursement pending approval |
| `S` | Auto until note paid off | Automatic until loan is fully paid |
| `F` | Force payout this update | Forces payout on the current update cycle |

### DisburseAmtUpdateOption (supplementaryData.disburse.amtUpdateOption)

| Value | Meaning |
|---|---|
| `NoUpdate` | Disbursement amount never automatically updated |
| `Automatic` | Updated automatically based on system calculation |
| `AtDisburse` | Updated at the time of each disbursement |

### DisburseDtUpdateOption (supplementaryData.disburse.dateUpdateOption)

| Value | Meaning |
|---|---|
| `NoUpdate` | Next disbursement date never automatically updated |
| `AtDisburse` | Date advances after each disbursement |
| `Automatic` | Date updated automatically by the system |
| `Forecast` | Date projected based on disbursement forecast |

### RecurType — Disbursement (supplementaryData.disburse.recurrence.type)

| Value | Meaning |
|---|---|
| `None` | No recurrence |
| `Monthly` | Once per month |
| `BiMonthly` | Every two months |
| `SemiMonthly` | Twice per month |
| `Weekly` | Once per week |
| `BiWeekly` | Every two weeks |
| `Quarterly` | Every three months |
| `SemiYearly` | Twice per year |
| `Yearly` | Once per year (use RecurInterval for multi-year) |

### RecurType — Review (supplementaryData.review.frequencyType)

| Value | Meaning |
|---|---|
| `None` | No scheduled review |
| `Monthly` | Monthly review |
| `Quarterly` | Quarterly review |
| `SemiYearly` | Twice-yearly review |
| `Yearly` | Annual review (most common for RESPA compliance) |

### Term Units — Insurance (supplementaryData.insurance.term.units)

| Value | Meaning |
|---|---|
| `Month` | Policy term expressed in months |
| `Years` | Policy term expressed in years |


