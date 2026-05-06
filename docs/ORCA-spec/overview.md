# PortX ORCA — API Suite Overview

> **Version:** 1.0.0-preview
> **Status:** Public preview
> **License:** ORCA Evaluation and Access License — `https://orca-docs.portx.io/license/`
> **Contact:** `orca@portx.io`

---

## 1. What is ORCA

PortX ORCA is a suite of REST APIs that provides a **canonical integration surface** over heterogeneous US core banking systems. Its semantic and interaction model is restricted to the **US banking domain** — the field set, terminology, and identifier conventions assume US-resident institutions, accounts, and parties.

ORCA is intentionally a **lean, opinionated abstraction layer**: it does not attempt to expose every field that every core supports. Instead, it exposes the universally meaningful subset and defers institution-specific extensions to a structured `supplementaryData` mechanism. This keeps integrators decoupled from the underlying core while still allowing access to nuance when needed.

The suite is organized into **five domain APIs** plus a **shared commons module**:

| Domain | API | Purpose |
|---|---|---|
| **Account** | `orca-account-api` | Bank account opening, maintenance, closing, balances, holds, reporting |
| **Party** | `orca-party-api` | Person and Organization (legal entity) management |
| **Loan** | `orca-loan-api` | Loan origination, servicing, collateral, escrows, party-loan relationships |
| **Document** | `orca-document-api` | Central document workflow management — upload, link, share, export |
| **Money Movement** | `orca-money-movement-api` | One-time transfers, multi-entry transactions, standing orders, withdrawals, deposits |
| **Commons** | `commons.yaml` | Shared schemas, parameters, error responses, security schemes |

All five APIs share the same versioning (`1.0.0-preview`), the same security model (`jwt` + `openIdConnect`), and the same set of cross-cutting conventions (error responses, headers, identifier types, address formats, etc.) defined in `commons.yaml`.

---

## 2. Architecture & Component Diagram

The diagram below shows the five domain APIs, the shared commons module they all depend on, and the principal cross-domain references that emerge in practice. Each domain is its own deployable specification — they are not merged into a single monolithic API, but they share types and reference each other through canonical IDs.

[//]: # (```mermaid)

[//]: # (flowchart TB)

[//]: # (    subgraph CLIENT["Client / Channel layer"])

[//]: # (        CH[Channels: digital banking, branch, partner integrators])

[//]: # (    end)

[//]: # ()
[//]: # (    subgraph ORCA["ORCA API Suite — 1.0.0-preview"])

[//]: # (        direction TB)

[//]: # (        ACC["Account API<br/>orca-account-api<br/><i>accounts, holds, balances</i>"])

[//]: # (        PRT["Party API<br/>orca-party-api<br/><i>persons, organizations</i>"])

[//]: # (        LN["Loan API<br/>orca-loan-api<br/><i>loans, escrows, collateral</i>"])

[//]: # (        MM["Money Movement API<br/>orca-money-movement-api<br/><i>transfers, withdrawals,<br/>deposits, standing orders</i>"])

[//]: # (        DOC["Document API<br/>orca-document-api<br/><i>upload, link, share, export</i>"])

[//]: # (        CM["commons.yaml<br/><i>shared schemas, errors,<br/>parameters, security</i>"])

[//]: # (    end)

[//]: # ()
[//]: # (    subgraph CORES["Core Banking Systems &#40;heterogeneous&#41;"])

[//]: # (        C1[&#40;FIS&#41;])

[//]: # (        C2[&#40;Fiserv FCO&#41;])

[//]: # (        C3[&#40;Jack Henry&#41;])

[//]: # (        C4[&#40;Other / in-house&#41;])

[//]: # (    end)

[//]: # ()
[//]: # (    CH --> ACC)

[//]: # (    CH --> PRT)

[//]: # (    CH --> LN)

[//]: # (    CH --> MM)

[//]: # (    CH --> DOC)

[//]: # ()
[//]: # (    ACC -.depends on.-> CM)

[//]: # (    PRT -.depends on.-> CM)

[//]: # (    LN  -.depends on.-> CM)

[//]: # (    MM  -.depends on.-> CM)

[//]: # (    DOC -.depends on.-> CM)

[//]: # ()
[//]: # (%% cross-domain references &#40;by ID, not by import&#41;)

[//]: # (    ACC -- "owns Party refs" --> PRT)

[//]: # (    LN  -- "owns Party refs &#40;Borrower, Guarantor...&#41;" --> PRT)

[//]: # (    MM  -- "operates on accountId" --> ACC)

[//]: # (    ACC -- "projects StandingOrderReference" --> MM)

[//]: # (    DOC -- "linkages: account / party / loan" --> ACC)

[//]: # (    DOC -. linkages .-> PRT)

[//]: # (    DOC -. linkages .-> LN)

[//]: # ()
[//]: # (    ACC --> C1 & C2 & C3 & C4)

[//]: # (    PRT --> C1 & C2 & C3 & C4)

[//]: # (    LN  --> C1 & C2 & C3 & C4)

[//]: # (    MM  --> C1 & C2 & C3 & C4)

[//]: # (    DOC --> C1 & C2 & C3 & C4)

[//]: # ()
[//]: # (    classDef api fill:#e8f1ff,stroke:#3b6fb6,stroke-width:1px;)

[//]: # (    classDef commons fill:#fff7e6,stroke:#b87900,stroke-width:1px;)

[//]: # (    classDef core fill:#f3f3f3,stroke:#888,stroke-width:1px;)

[//]: # (    class ACC,PRT,LN,MM,DOC api;)

[//]: # (    class CM commons;)

[//]: # (    class C1,C2,C3,C4 core;)

[//]: # (```)

**How to read the diagram:**

- **Solid arrows** between ORCA APIs represent canonical ID references that flow across domains (e.g., the Loan API embeds Party references for borrowers, the Money Movement API operates against `accountId` values owned by the Account API).
- **Dotted arrows to commons** indicate every spec imports shared schemas (Id, Amount, CurrencyCode, PostalAddress, error responses, header parameters) via `$ref: './commons.yaml#/...'`.
- **Cores** are not part of ORCA — ORCA connectors translate the canonical model into the native protocols of each core. Multiple cores can sit behind the same ORCA surface.

---

## 3. Foundational Conventions

These conventions are applied **uniformly** across all five domain APIs. Understanding them once makes every spec easier to read.

### 3.1 Identification

- **`Id`** — A canonical, opaque, server-assigned identifier used as the primary key for every resource (accounts, parties, loans, transfers, documents, etc.). Defined once in `commons.yaml`.
- **`externalId`** — Client-supplied trace identifier echoed back on responses; used for client-side correlation, never as the canonical key.
- **`identifiers{}`** — A keyed map for alternate identifiers an entity may carry (e.g., `routingNumber`, `iban`, `bban`, `accountNumber`).
- **`X-Financial-Institution-Id`** — Header carried on most operations to route a request to the right institution (bank, credit union, etc.) when ORCA serves multiple FIs from the same deployment.
- **`idempotencyId`** — Header on write operations that need at-least-once safety (creating transfers, deposits, withdrawals, standing orders). Same value within a window returns the original response.

### 3.2 Keyed maps as the primary extension pattern

Rather than enumerating every possible date or amount as a named field, ORCA uses **keyed maps** with externalized canonical keys:

- **`DateMap` / `DateAndTimeMap`** — `{ "OpenDate": "2025-01-15", "MaturityDate": "2030-01-15", ... }`
- **`AmountMap`** — `{ "OriginalPrincipal": "250000.00", "CurrentPrincipal": "242100.50", ... }`
- **`IdentifiersMap`** — `{ "routingNumber": "021000021", "iban": "GB29NWBK60161331926819", ... }`

Each map's canonical keys are documented in the relevant spec. **Not every key is supported by every FI** — integrators map only the keys they need and treat unknown keys as informational.

### 3.3 `supplementaryData` — the institution-specific escape hatch

Every primary resource carries an optional `supplementaryData` object. It holds key-value pairs whose semantics are **specific to the underlying core or to the institution's workflow** but cannot be modeled canonically. The promotion pipeline is explicit: when a key proves general across multiple cores, it is promoted to a first-class field; until then it lives in `supplementaryData`.

### 3.4 Reference projections

When a resource needs to be embedded in another domain, ORCA uses **lightweight reference projections** rather than the full resource. Examples:

- **`AccountReference`** — used in Party→Accounts listings and Account search results.
- **`PartyReference`** / **`RelatedParty`** — used in Loan party relationships and party-search results.
- **`StandingOrderReference`** — slim Account-domain projection of a Money Movement standing order.
- **`DocumentReference`** — used in Loan, Party, and Account schemas to point at Document API records.

### 3.5 Request vs. response schema split — and PATCH semantics

For most write paths, ORCA distinguishes a **`...Request`** schema (client-controlled fields only) from the **full entity schema** (which adds server-managed fields like `id`, `status`, audit timestamps). Response schemas typically use `allOf` inheritance to extend the request with server-managed fields.

**PATCH operations always reference the full entity schema** (not the Request schema), consistent with **JSON Merge Patch semantics — RFC 7396**. This convention is enforced across the suite to keep partial-update behavior predictable.

### 3.6 Standardized error responses

All operations return the same canonical set of error responses, defined once in `commons.yaml`:

| Status | Meaning |
|---|---|
| `400` | Bad Request — malformed or missing required parameters |
| `401` | Unauthorized — authentication issue (note: not authorization) |
| `403` | Forbidden — authorization issue |
| `404` | Not Found |
| `409` | Conflict — validation rejected by the **Core Banking System** |
| `422` | Unprocessable Entity — validation rejected by the **ORCA application** |
| `5xx` | Unexpected server error |

The `409` vs `422` distinction is deliberate: it tells the integrator which layer rejected the request.

### 3.7 Asynchronous money movement

Cash and payment instructions in the Money Movement API return **`202 Accepted`** rather than `201 Created`. The 202 confirms the instruction was queued; the integrator polls `GET /{resource}/{id}` to track processing. This reflects the asynchronous reality of US payment rails and core posting cycles.

### 3.8 Pagination

- **`limit`** — page size (1–100).
- **`page`** — 1-indexed page number.
- **`cursor`** — opaque continuation token for cursor-based pagination (used where the underlying core supports it, typical for high-volume transaction listings).

### 3.9 Security

All five specs declare the same two security schemes:

- **`jwt`** — HTTP bearer token, JWT format.
- **`openIdConnect`** — OIDC discovery URL: `https://auth.piam.tenants.portx.io/realms/{your-tenant}/.well-known/openid-configuration`.

### 3.10 Document linking

The Document API is **horizontal**: any record in Account, Party, or Loan can be linked to one or more documents through the `linkages` array (`{ resourceType, resourceId, relationship }`). Conversely, those domains carry `documentReferences` arrays pointing back at Document API records. Design treats Document as a peer domain rather than a sub-resource of any single business domain.

---

## 4. Cross-Domain Reference Map

A condensed view of how the five domains reference each other in practice:

| From | To | Mechanism | Typical Use |
|---|---|---|---|
| Account | Party | `AccountOwners` / party IDs in account ownership | Joint accounts, beneficial owners |
| Account | Money Movement | `StandingOrderReference` projection on account | List standing orders for an account |
| Loan | Party | `partyRelationshipsSeed`, `Borrower`, `CoBorrower`, `Guarantor`, etc. | Loan party roles |
| Loan | Account | `DepositAccountCollateral` (account pledged as collateral) | Cash-secured loans |
| Loan | Document | `DocumentReference` (promissory note, deed, UCC, appraisal) | Loan document trail |
| Money Movement | Account | `accountId` debtor / creditor on every instruction | All transfers, deposits, withdrawals |
| Document | Account / Party / Loan | `Linkage{ resourceType, resourceId }` | Attaching evidence to any business record |

---

## 5. Index

### Specifications

1. **[Account API](account.md)** — `orca-account-api.yaml`
   Bank account lifecycle: search, open, retrieve (lean and detailed), update, close, balances, holds, standing-order references.

2. **[Party API](party.md)** — `orca-party-api.yaml`
   Person and Organization records, relationships between parties, accounts associated with a party.

3. **[Loan API](loan-spec.md)** — `orca-loan-api.yaml`
   Loan origination and servicing, escrows, collateral (vehicle, real estate, deposit account, other), loan-party and loan-collateral relationships, loan transactions.

4. **[Document API](documents.md)** — `orca-document-api.yaml`
   Upload, list, retrieve, patch, share, bulk export. Cross-domain linkage to Account / Party / Loan.

5. **[Money Movement API](money-movement.md)** — `orca-money-movement-api.yaml`
   Transfers, transactions, withdrawals, deposits, standing orders. Behavioral actions (reverse, cancel, stop / unstop).

### Shared module

- **`commons.yaml`** — `Id`, `Date`, `DateAndTime`, `Amount`, `CurrencyCode`, `PostalAddress`, `Phone`, `Email`, `Contact`, `DocumentId`, `DocumentReference`, `TIN`, `PartyType`, `TransactionCode`, `PostingMode`, `TransactionStatus`, `TransactionDirection`, `Pagination`, `SupplementaryData`, `AccountReference`, `PartyReference`, `RelatedParty`, `Balance`, `Period`, `ByIdCriteria`, `ByAccountCriteria`, `ByAccountIdCriteria`, error responses (`400`, `401`, `403`, `404`, `409`, `422`, `5xx`), parameters (`LimitQueryParam`, `PageNumberQueryParam`, `CursorQueryParam`, `FinancialInstitutionIdHeader`, `IdempotencyIdHeader`), security schemes (`jwt`, `openIdConnect` / `OpenID`).

---

## 6. Reading guidance for the per-spec documents

Each domain spec document follows the same structure:

1. **Overview** — purpose, scope, ISO 20022 lineage where applicable.
2. **Principal characteristics** — design patterns specific to the domain (e.g., one-leg cash instructions for Money Movement, polymorphic collateral for Loan, request/response inheritance for Account).
3. **Typical use cases** — concrete integration scenarios.
4. **Diagrams** — sequence and/or component diagrams **only where they clarify** (e.g., async deposit lifecycle, loan boarding with party seeding, document linkage flow). Omitted otherwise.
5. **Endpoint list** — grouped by tag.
6. **Payload examples** — particular focus on data structures (keyed maps, polymorphic types, reference projections), with both request and response examples.
