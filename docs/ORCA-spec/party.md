# ORCA Party API

> **Spec file:** `spec/src/orca-party-api.yaml`
> **Title:** PortX ORCA Party API
> **Version:** 1.0.0-preview
> **Security:** `jwt`, `openIdConnect`
> **Tags:** declared empty at the top level; `Parties` is used on individual operations

---

## 1. Overview

The ORCA Party API exposes the canonical model for the two entity types that transact with a US financial institution: natural **Persons** (individuals — borrowers, joint owners, guarantors, beneficiaries) and legal **Organizations** (corporations, LLCs, partnerships, trusts, non-profits, government entities). Its semantic and interaction model is scoped to the US banking domain. Its stated scope aligns with the Account domain: "bank account opening, maintenance, closing and reporting."

The API takes a deliberate design stance: rather than exposing a single polymorphic `/parties` resource, it provides **two specialized resource families** — `/v1/persons` and `/v1/organizations` — with a **shared search endpoint** (`/v1/parties/search`) and **shared navigation endpoints** (`/v1/parties/{id}/accounts`, `/v1/parties/{id}/parties`). The discriminator type (`PartyType: Person | Organization | Unknown`) is defined in `commons.yaml` and governs which resource family applies.

Person and Organization share a common set of attributes (TIN, addresses, phones, emails, document references, display name, supplementary data) and layer type-specific fields on top via `allOf` composition. This keeps the model consistent across entity types while allowing each to carry what's actually meaningful (birth date and employment for Persons; legal name, incorporation state, and NAICS code for Organizations).

---

## 2. Principal characteristics

### 2.1 Two specialized entity families, one shared search surface

The API splits creation, retrieval, and update into type-specific paths:

- `POST/GET/PATCH /v1/persons(/{id})` — natural persons
- `POST/GET/PATCH /v1/organizations(/{id})` — legal entities

But for discovery, a single cross-type search endpoint handles both:

- `POST /v1/parties/search` — returns `PartyReference[]` regardless of underlying type

This split reflects the reality of institutional workflows: a servicing agent opens a "new business" flow that is already scoped to `Organization` creation; a customer onboarding flow is scoped to `Person`. But when searching by TIN or account number, the caller doesn't know — and shouldn't need to know — which type will match.

### 2.2 Composition-based schemas via `allOf`

Every request and response schema in the Party API is composed from three reusable parts:

- **`PartyCommonFields`** — fields shared by all parties: `displayName`, `tin`, `documentReferences`, `documentIds`, `preferredLanguage`, `addresses`, `telephones`, `emails`, `supplementaryData`.
- **`PersonFields`** or **`OrganizationFields`** — type-specific fields.
- **The `id` wrapper** — added to response schemas only, containing the server-assigned canonical identifier.

`PersonRequest = PersonFields + PartyCommonFields`. `PersonResponse = { id } + PersonFields + PartyCommonFields`. Same pattern for Organization. This is the same request/response inheritance split used elsewhere in the suite (Hold in Account, Deposit/Withdrawal in Money Movement, Collateral in Loan), just with three `allOf` branches instead of two.

### 2.3 Reference projection for listings

Search and navigation endpoints return **compact projections** instead of the full entity:

- `PartyReference` (from `commons.yaml`) — `{ id, type, name, tin }` — used by `POST /v1/parties/search`.
- `RelatedParty` (from `commons.yaml`) — adds `relationshipType` on top of `PartyReference` — used by `GET /v1/parties/{id}/parties`.
- `AccountReference` (from `commons.yaml`) — used by `GET /v1/parties/{id}/accounts`.

This mirrors the `AccountReference` pattern in the Account API: list payloads stay compact; full entities are only fetched on explicit by-id retrieval.

### 2.4 TIN is a first-class, structured type

`TIN` (defined in `commons.yaml`) is an object, not a string: `{ number, type }` with type enumerated as `SSN | EIN | ITIN | Other`. This allows the same field to model SSN for a Person and EIN for an Organization without ambiguity. TIN appears in:

- `PartyCommonFields.tin` — on every person/organization record
- `PartyReference.tin` — in search results and relationship views
- `PartySearchCriteria.tin` — searchable
- `ByBorrowerCriteria.borrowerTin` (Loan API) — cross-domain borrower lookup

**Privacy note:** `PartyReference.tin` is returned in search results. Integrators handling PII should consider whether this projection is appropriate for all consumers of the search endpoint, or whether a TIN-less projection is needed for external-facing uses.

### 2.5 Structured names with a free-form display name

`PersonFields.names` is an array of `StructuredName` objects (`firstName`, `middleName`, `lastName`, `prefix`, `suffix`). This supports credit bureau matching, legal document generation, and systems that require parsed name parts. `PartyCommonFields.displayName` is the free-form fallback used in UIs — "Dr. John Q. Doe, Jr." or "Acme Holdings (NYSE: ACME)" — and doesn't have to match any structured name.

For Organizations, the split is `legalName` (registered with the state of incorporation) vs. `tradeName` (DBA / common abbreviation), with `displayName` again as the UI-preferred label.

### 2.6 Document linkage is bidirectional

`PartyCommonFields` carries two document-related arrays:

- **`documentReferences`** — array of `DocumentReference` (from `commons.yaml`): pointers to documents stored in the Document API or another DMS. Used for onboarding documents, signature cards, tax forms, corporate resolutions.
- **`documentIds`** — array of `DocumentId` (from `commons.yaml`): government-issued identifiers carried **on the party record itself** — SSN, EIN, ITIN, driver's license, passport, with `issuer`, `issuingCountry`, `issueDate`, `expirationDate`.

The distinction is deliberate: `documentIds` are **identity credentials** (the SSN itself), while `documentReferences` point to **attached documents** stored in the Document API.

### 2.7 Navigation endpoints are tag-shared, not resource-owned

`GET /v1/parties/{id}/accounts` and `GET /v1/parties/{id}/parties` intentionally use the `/parties/{id}` prefix rather than `/persons/{id}` or `/organizations/{id}`. A single identifier resolves through either entity family, and the navigation is polymorphic from the caller's perspective. This is the reverse side of the "specialized creation, shared discovery" stance from §2.1.

### 2.8 No lifecycle status on the party record (yet)

`commons.yaml` defines `PartyStatus` with canonical values `Active`, `Inactive`, `Suspended`, `Deceased`, `Dissolved`, `GoodStanding` — but neither `PartyCommonFields`, `PersonFields`, nor `OrganizationFields` references it. Party lifecycle state is not currently surfaced through the Party API. This is an iteration candidate (§8).

---

## 3. Composition — how the schemas fit together

Because the request/response inheritance is the central design move of this spec, it's worth drawing once:

```mermaid
classDiagram
    class PartyCommonFields {
        +string displayName
        +TIN tin
        +DocumentReference[] documentReferences
        +DocumentId[] documentIds
        +string preferredLanguage
        +PostalAddress[] addresses
        +Phone[] telephones
        +Email[] emails
        +SupplementaryData supplementaryData
    }

    class PersonFields {
        +StructuredName[] names
        +string gender
        +string nationality
        +string birthPlace
        +Date birthDate
        +string maritalStatus
        +Employment employment
    }

    class OrganizationFields {
        +string type
        +string legalName
        +string tradeName
        +Date incorporationDate
        +string incorporationState
        +string industryCode
        +integer numberOfEmployees
    }

    class PersonRequest {
        <<allOf>>
    }
    class PersonResponse {
        +Id id
        <<allOf>> <<id>>
    }
    class OrganizationRequest {
        <<allOf>>
    }
    class OrganizationResponse {
        +Id id
        <<allOf>> <<id>>
    }

    PersonRequest --|> PartyCommonFields
    PersonRequest --|> PersonFields
    PersonResponse --|> PartyCommonFields
    PersonResponse --|> PersonFields

    OrganizationRequest --|> PartyCommonFields
    OrganizationRequest --|> OrganizationFields
    OrganizationResponse --|> PartyCommonFields
    OrganizationResponse --|> OrganizationFields
```

**Reading notes:**
- `PartyCommonFields` sits on both branches — every party record carries TIN, addresses, contact info, and document linkage regardless of type.
- `PersonFields` and `OrganizationFields` are **mutually exclusive** — they never combine into the same payload.
- Response schemas differ from request schemas only by the injected `id` property.

---

## 4. Typical use cases

**Onboarding a new retail customer.** Customer submits KYC information through a digital channel. Application calls `POST /v1/persons` with a `PersonRequest` containing structured name, TIN (SSN), birth date, addresses (residential + mailing), phone, email, and `documentIds` for driver's license and passport. Response returns `PersonResponse` with the canonical `id`. The returned `id` becomes the key for all downstream references — account ownership, loan borrower relationships, document linkages.

**Onboarding a commercial customer.** `POST /v1/organizations` with legal entity type, legal name, DBA, incorporation date and state, NAICS industry code, headquarters address, primary contact. `tin` carries the EIN. For complex structures (holding company + subsidiaries), each legal entity is a separate Organization record; relationships are expressed later through the related-parties endpoint.

**Customer lookup by TIN at the branch.** Teller takes the customer's SSN at a branch terminal. `POST /v1/parties/search` with `{ "tin": { "type": "SSN", "number": "123-45-6789" } }` returns matching parties as `PartyReference[]`. The teller picks the right record (usually one) and navigates into the full record via `GET /v1/persons/{id}`.

**Due-diligence lookup by account number.** Investigator has an account number but not a customer ID. `POST /v1/parties/search` with `{ "accountNumber": "012345678" }` returns the parties associated with that account. This is a cross-cutting search — the API searches the party-to-account linkage internally.

**Customer 360 view.** A servicing portal wants to show a customer's full relationship with the institution. Starting from the party `id`:
- `GET /v1/persons/{id}` — identity and contact.
- `GET /v1/parties/{id}/accounts` — all deposit accounts (Account API references).
- `GET /v1/parties/{id}/parties` — co-borrowers, spouses, trustees, beneficiaries.
- (Cross-domain) `POST /v1/loans/byBorrower` on the Loan API with the party `id` — all loans where this party is a borrower.

**Address change maintenance.** Customer notifies the bank of a new mailing address. Servicing UI calls `PATCH /v1/persons/{id}` with only the new `addresses` array (per JSON Merge Patch — RFC 7396). Other fields are left untouched.

**Linking an existing party as a co-borrower on a new loan.** During loan origination, the Loan API's `partyRelationshipsSeed` in `LoanAccountRequest` points at Person IDs by their canonical Party identifier. The Party API itself is not mutated — the relationship is modeled on the loan side.

---

## 5. Endpoint list

All endpoints are tagged `Parties` and carry the standard error response set (`400`, `403`, `404`, `409`, `422`, `5xx`). `X-Financial-Institution-Id` header is accepted on create operations.

### Parties (cross-type)

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/parties/search` | `searchParties` | Cross-type search; returns `PartyReference[]` |
| GET | `/v1/parties/{id}/accounts` | `getAccountsForParty` | Accounts linked to a party; returns `AccountReference[]` |
| GET | `/v1/parties/{id}/parties` | `getRelatedPartiesForParty` | Related parties; returns `RelatedParty[]` |

### Persons

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/persons` | `createPerson` | Create a Person record; returns `PersonResponse` |
| GET | `/v1/persons/{id}` | `findPersonById` | Retrieve a Person; returns `PersonResponse` |
| PATCH | `/v1/persons/{id}` | `updatePersonById` | Partial update per JSON Merge Patch (RFC 7396) |

### Organizations

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/organizations` | `createOrganization` | Create an Organization record; returns `OrganizationResponse` |
| GET | `/v1/organizations/{id}` | `findOrganizationById` | Retrieve an Organization; returns `OrganizationResponse` |
| PATCH | `/v1/organizations/{id}` | `updateOrganizationById` | Partial update per JSON Merge Patch (RFC 7396) |

---

## 6. Data structures and payload examples

### 6.1 `PartyReference` — the shared listing projection

Defined in `commons.yaml`. Used by `POST /v1/parties/search`.

```json
{
  "id": "5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "type": "Person",
  "tin": {
    "number": "123-45-6789",
    "type": "SSN"
  },
  "name": "John Doe"
}
```

### 6.2 `PartySearchCriteria` — search request body

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "type": "Person",
  "tin": {
    "type": "SSN",
    "number": "123-45-6789"
  },
  "accountNumber": "012345678"
}
```

All fields are optional; multiple criteria combine with logical **AND**. Practical patterns from the spec:

- Search by name: `{ "firstName": "John", "lastName": "Doe", "type": "Person" }`
- Search by SSN: `{ "tin": { "type": "SSN", "number": "123-45-6789" } }`
- Search by EIN: `{ "tin": { "type": "EIN", "number": "12-3456789" } }`
- Search by account number: `{ "accountNumber": "012345678" }`

### 6.3 `PersonRequest` — Person creation payload

Composed of `PersonFields + PartyCommonFields` (via `allOf`).

```json
{
  "displayName": "Dr. John Q. Doe, Jr.",
  "tin": {
    "number": "123-45-6789",
    "type": "SSN"
  },
  "names": [
    {
      "firstName": "John",
      "middleName": "Quincy",
      "lastName": "Doe",
      "prefix": "Dr.",
      "suffix": "Jr."
    }
  ],
  "gender": "Male",
  "nationality": "US",
  "birthPlace": "San Diego, CA, USA",
  "birthDate": "1985-04-17",
  "maritalStatus": "Married",
  "employment": {
    "status": "Employed",
    "employerName": "Pacific Northwest Health System",
    "jobTitle": "Cardiologist",
    "yearsEmployed": 12
  },
  "preferredLanguage": "en",
  "addresses": [
    {
      "description": "Residence",
      "addressLine": "123 Main Street",
      "addressLine2": "Apt 4B",
      "city": "San Diego",
      "state": "CA",
      "postalCode": "92101",
      "country": "US"
    },
    {
      "description": "Mailing",
      "addressLine": "PO Box 7788",
      "city": "San Diego",
      "state": "CA",
      "postalCode": "92138",
      "country": "US"
    }
  ],
  "telephones": [
    {
      "type": "Mobile",
      "countryCode": "1",
      "number": "619-555-0147"
    }
  ],
  "emails": [
    {
      "type": "Personal",
      "address": "john.doe@example.com"
    }
  ],
  "documentIds": [
    {
      "type": "DriversLicense",
      "identifier": "D1234567",
      "issuer": "California DMV",
      "issuingCountry": "US",
      "issueDate": "2022-05-10",
      "expirationDate": "2027-05-10"
    },
    {
      "type": "Passport",
      "identifier": "X12345678",
      "issuer": "US Department of State",
      "issuingCountry": "US",
      "issueDate": "2020-03-15",
      "expirationDate": "2030-03-14"
    }
  ],
  "documentReferences": [
    {
      "documentId": "doc_9a1f8c32-2b11-41d4-bd9c-5e8a3fe11c22",
      "documentReference": "kyc/2025/john-doe/w9.pdf",
      "title": "W-9 Form",
      "date": "2025-01-12"
    }
  ],
  "supplementaryData": {
    "customerSegment": "MassAffluent",
    "coreCustomerNumber": "C-00918273"
  }
}
```

**Canonical `maritalStatus` values:** `Single`, `Married`, `Separated`, `Divorced`, `Widowed`.
**Canonical `employment.status` values:** `Employed`, `SelfEmployed`, `Retired`, `Unemployed`, `Military`, `Student`, `Disabled`, `Homemaker`.

### 6.4 `PersonResponse` — retrieval / creation response

Adds the canonical `id` to the request shape.

```json
{
  "id": "5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "displayName": "Dr. John Q. Doe, Jr.",
  "tin": {
    "number": "123-45-6789",
    "type": "SSN"
  },
  "names": [
    {
      "firstName": "John",
      "middleName": "Quincy",
      "lastName": "Doe",
      "prefix": "Dr.",
      "suffix": "Jr."
    }
  ],
  "birthDate": "1985-04-17",
  "...": "(all other fields from PersonRequest)"
}
```

### 6.5 `OrganizationRequest` — Organization creation payload

Composed of `OrganizationFields + PartyCommonFields`.

```json
{
  "displayName": "Acme Holdings",
  "tin": {
    "number": "12-3456789",
    "type": "EIN"
  },
  "type": "Corporation",
  "legalName": "Acme Holdings, Inc.",
  "tradeName": "Acme",
  "incorporationDate": "2015-06-22",
  "incorporationState": "DE",
  "industryCode": "551112",
  "numberOfEmployees": 240,
  "preferredLanguage": "en",
  "addresses": [
    {
      "description": "Registered Office",
      "addressLine": "1209 Orange Street",
      "city": "Wilmington",
      "state": "DE",
      "postalCode": "19801",
      "country": "US"
    },
    {
      "description": "Headquarters",
      "addressLine": "500 Market Street",
      "addressLine2": "Suite 1200",
      "city": "San Francisco",
      "state": "CA",
      "postalCode": "94105",
      "country": "US"
    }
  ],
  "telephones": [
    {
      "type": "Work",
      "countryCode": "1",
      "number": "415-555-0100",
      "extension": "100"
    }
  ],
  "emails": [
    {
      "type": "Work",
      "address": "treasury@acme.example.com"
    }
  ],
  "documentIds": [
    {
      "type": "EIN",
      "identifier": "12-3456789",
      "issuer": "IRS",
      "issuingCountry": "US",
      "issueDate": "2015-06-22"
    }
  ],
  "documentReferences": [
    {
      "documentId": "doc_c8d3e215-44a7-48f9-8c91-91c5a2b6b1a4",
      "documentReference": "corporate/acme/articles-of-incorporation.pdf",
      "title": "Articles of Incorporation",
      "date": "2015-06-22"
    }
  ],
  "supplementaryData": {
    "dunsNumber": "123456789",
    "portfolioSegment": "MiddleMarket"
  }
}
```

**Canonical `type` values:** `Corporation`, `LLC`, `Partnership`, `SoleProprietor`, `NonProfit`, `Trust`, `Government`.
**`industryCode`:** 6-digit NAICS preferred; 4-digit SIC accepted.
**`incorporationState`:** 2-letter US state code (determines UCC filing jurisdiction).

### 6.6 `RelatedParty` — relationship navigation

Defined in `commons.yaml`. Returned by `GET /v1/parties/{id}/parties`.

```json
{
  "id": "8cda4f20-7c3e-48e1-a012-f9b7a3b92ac4",
  "type": "Person",
  "tin": {
    "number": "987-65-4321",
    "type": "SSN"
  },
  "name": "Jane Doe",
  "relationshipType": "Spouse"
}
```

**Common `relationshipType` values (not enum-constrained):** `Spouse`, `Co-Borrower`, `Guarantor`, `ParentCompany`, `Subsidiary`, `AuthorizedSigner`, `POA`, `Beneficiary`.

### 6.7 `AccountReference` — party-to-account navigation

Defined in `commons.yaml`. Returned by `GET /v1/parties/{id}/accounts`.

```json
[
  { "id": "12345-DDA", "type": "Checking", "number": "012345678" },
  { "id": "12346-SAV", "type": "Savings", "number": "012345679" },
  { "id": "88201-CD",  "type": "CertificateOfDeposit", "number": "088201234" }
]
```

### 6.8 PATCH request payloads (JSON Merge Patch)

Updates follow **RFC 7396** semantics. Only supplied fields are modified; omitted fields remain unchanged; explicit `null` deletes a field.

**Example: update only the mailing address on a Person.**

```http
PATCH /v1/persons/5fb9d4d6-1a3c-11ed-861d-0242ac120002
Content-Type: application/json
```

```json
{
  "addresses": [
    {
      "description": "Residence",
      "addressLine": "123 Main Street",
      "addressLine2": "Apt 4B",
      "city": "San Diego",
      "state": "CA",
      "postalCode": "92101",
      "country": "US"
    },
    {
      "description": "Mailing",
      "addressLine": "200 Pine Street",
      "addressLine2": "Apt 12",
      "city": "San Francisco",
      "state": "CA",
      "postalCode": "94104",
      "country": "US"
    }
  ]
}
```

**Note:** Per JSON Merge Patch, arrays are replaced wholesale, not merged element-by-element. The client must send the complete `addresses` array (both residential and updated mailing) to avoid losing the residential entry.

---

## 7. Cross-domain references

| Direction | Target | Mechanism | Notes |
|---|---|---|---|
| Party → Account | Account API | `GET /v1/parties/{id}/accounts` → `AccountReference[]` | Party-to-account navigation |
| Party → Loan | Loan API | `POST /v1/loans/byBorrower` with `borrowerId` or `borrowerTin` | Lookup loans where the party is the borrower |
| Party ← Loan | Loan API | `LoanPartyRelationship.partyId` references party `Id` | Borrower, CoBorrower, Guarantor, Cosigner, AuthorizedAgent, POA |
| Party ← Document | Document API | `Linkage { resourceType: "party", resourceId }` | Onboarding docs, signature cards, tax forms |
| Party → Document | Document API | `PartyCommonFields.documentReferences[]` | Embedded document pointers on the party record |
| Party → Party | Party API | `GET /v1/parties/{id}/parties` → `RelatedParty[]` | Intra-domain relationship navigation |

---

## 8. Open items and iteration candidates

- **PATCH request bodies use `PersonRequest` / `OrganizationRequest` instead of the full entity schema.** The established suite-wide convention — and the rule applied during loan API development — is that PATCH operations reference the full entity schema to match JSON Merge Patch semantics. The current Party API deviates from this. Alignment would replace the PATCH request body `$ref` with `PersonResponse` / `OrganizationResponse`, making the update surface consistent with the rest of ORCA.
- **No `PartyStatus` on the request/response model.** `commons.yaml` defines `PartyStatus` with canonical values (`Active`, `Inactive`, `Suspended`, `Deceased`, `Dissolved`, `GoodStanding`), but none of `PartyCommonFields`, `PersonFields`, `OrganizationFields` references it. Party lifecycle state is not surfaced. Candidate: add `status: PartyStatus` to `PartyCommonFields`, and a `statuses: StatusWithDate[]` history (paralleling the shape from the Account API).
- **Empty top-level `tags: []`.** The spec declares an empty tag list at the document level; each operation individually sets `tags: [Parties]`. This works but is inconsistent with the Account and Money Movement specs, which declare the tag set at the top. A tag block with `Parties` (and potentially `Persons`, `Organizations`, `Relationships`) would improve doc tooling output.
- **No pagination on search or relationship listings.** `POST /v1/parties/search`, `GET /v1/parties/{id}/accounts`, and `GET /v1/parties/{id}/parties` all return unbounded arrays. For customers with many related parties or accounts (commercial relationships, legal structures with dozens of subsidiaries), this will not scale. Candidate: add `limit`, `page` (or cursor), and wrap results in a response envelope with `Pagination`.
- **`PartyReference.tin` is returned in search results.** Every search hit leaks the TIN. Depending on consumer privacy requirements, a TIN-less projection (`PartyReferenceMinimal`?) may be warranted for external-facing consumers. At minimum this behavior should be called out in the search endpoint description.
- **`RelatedParty.relationshipType` is free-form.** The description suggests common values (`Co-Borrower`, `Guarantor`, `Spouse`, `Parent Company`) but imposes no enum. Loan-domain party relationships (`LoanPartyRelationship.role`) are also free-form string with canonical-value guidance. A canonical `PartyRelationshipType` in `commons.yaml` would unify both — candidate for the deliberate reference-types refactoring pass.
- **`PartyReference` type mismatch across specs.** `commons.yaml` defines `PartyReference` with `{ id, type, tin, name }`. Worth reviewing whether this shape aligns with how Loan-domain party references (`LoanPartyRelationship.RelatedParty`) and Document-domain linkages reference the party. Part of the broader `accountRef` / `partyRef` / `transactionRef` commons refactoring.
- **No delete / deactivate operation.** DSAR / GDPR-style party removal, deceased indicator flow, and corporate dissolution are not modeled in the current surface. This is consistent with the "closing" gap in the Account API. Likely a joint iteration target.
