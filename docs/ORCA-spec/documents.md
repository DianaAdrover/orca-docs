# ORCA Document API

> **Spec file:** `spec/src/orca-document-api.yaml`
> **Title:** PortX ORCA Documents APIs
> **Version:** 1.0.0-preview
> **OpenAPI:** 3.0.4
> **Security:** `jwt`, `openIdConnect`
> **Tags:** `Documents`

---

## 1. Overview

The ORCA Document API is the **horizontal domain** of the suite. Where Account, Party, Loan, and Money Movement each model a distinct business domain with its own lifecycle, Document models **evidence and artefacts that attach to those business records** — promissory notes, deeds of trust, UCC filings, appraisal reports, insurance certificates, onboarding paperwork, regulatory disclosures, statements, customer correspondence. Its role in the `info.description` is explicit: "a central solution for managing document workflows within PortX Core Banking Integrations."

This positioning has a structural consequence that shows up immediately in the spec: the Document API is the **only spec in the suite that does not depend on `commons.yaml`**. Every schema it needs is defined locally, every field name is chosen independently, the standard error response set is not imported, the `X-Financial-Institution-Id` header is not used, and neither is `idempotencyId`. The Document API was built as a self-contained capability and plugged into the suite — it stands apart from the business-domain conventions established in the other four specs.

What unifies Document with the rest of the suite is the `Linkage` primitive: every `Document` carries a `linkages[]` array where each entry is `{ resourceType, resourceId, relationship }`. The allowed `resourceType` values are exactly `account`, `party`, `loan` — the three business domains that produce documents worth keeping. This is the bidirectional bridge: business records link out to `documentReferences[]` (defined in `commons.yaml`); document records link back via `linkages[]`. The two sides together form the document-evidence graph.

The `info.description` is unusually terse — a single sentence. There is no tag breakdown (no top-level `tags` array is declared), no mention of ISO 20022 lineage, and no discussion of scope boundaries. Everything that follows is inferred from the paths and schemas.

---

## 2. Principal characteristics

### 2.1 Horizontal/cross-cutting domain

Account, Party, Loan, and Money Movement are **vertical business domains** — each owns a discrete slice of banking semantics. Document is **horizontal**: any vertical domain can produce documents, and the Document API holds them, indexes them, and links them back. Design treats Document as a **peer domain** rather than a sub-resource of any single business domain. A mortgage has a promissory note, a deed of trust, a title insurance policy, an appraisal report — none of those are "owned" by the loan in a traditional aggregate-root sense; they are first-class records with their own lifecycle (retention, versioning, sharing, export) that happen to link to the loan.

This is why the Document API has its own complete CRUD surface, its own access-control model, its own share-link infrastructure, and its own bulk-export capability, rather than being surfaced as nested endpoints under each business domain.

### 2.2 Self-contained — no `commons.yaml` dependency

Unlike Account, Party, Loan, and Money Movement, the Document spec defines **all its schemas locally**. It does not `$ref` into `commons.yaml` for `Id`, `Date`, `DateAndTime`, `SupplementaryData`, `Pagination`, or the standard error responses. Practical consequences:

- No standard error response set (`400`, `403`, `404`, `409`, `422`, `5xx`) is declared on any operation.
- No `X-Financial-Institution-Id` header. The API is FI-agnostic at the surface.
- No `idempotencyId` header — despite `AuditInfo.idempotencyKey` being present in the upload payload.
- No `SupplementaryData` mechanism. Extension is done via `DocumentMetadata.more` (a single free-form string field labeled "Additional metadata fields to be added here"), `metadata.tags[]`, and `metadata.categories[]`.
- No standard `Id` type. IDs are plain `type: string` everywhere.
- Date-times are `type: string, format: date-time` inline rather than imported.

This independence is a deliberate design choice, but it is also the source of most of the open items in §8 — alignment with suite conventions is incomplete, and several high-value patterns (standardized errors, pagination, FI routing) are absent.

### 2.3 `Linkage` — the cross-domain bridge

The `Linkage` object is the single most important primitive in the spec:

```yaml
Linkage:
  required: [resourceType, resourceId]
  properties:
    resourceType:   enum [account, party, loan]
    resourceId:     string
    relationship:   string   # e.g. "primary", "collateral"
```

A document can link to multiple business records — a single mortgage closing package might carry linkages to the loan, the borrower party, the co-borrower party, the real-estate collateral asset, *and* the loan's deposit-account disbursement target. The `relationship` field is free-form but the spec suggests canonical values through examples: `"primary"`, `"collateral"`.

One consequence worth highlighting: `resourceType` is a strict enum of `account`, `party`, `loan`. This is the only field in the Document API that uses a YAML `enum` constraint (beyond `ProcessingStatus.state`, `BulkExportStatus.status`, and `InlineDownload.encoding`). The enum does **not** include `collateral`, `escrow`, `transfer`, `transaction`, or `standingOrder` — which means a document attached to a specific piece of real-estate collateral would currently have to link to the parent loan instead. See §8.

### 2.4 Upload via inline Base64 payload

Uploads are a **JSON body with Base64-encoded content** — not multipart, not a pre-signed upload URL, not chunked. `DocumentUpload.data` is `type: string, description: "Base64-encoded payload"`, with `DocumentUpload.size` capped at `20971520` bytes — **20 MB**.

This is simple, self-contained, and works through any JSON-speaking client, but it means:

- Uploads larger than 20 MB are not supported at the API surface.
- The full payload sits in memory (and in request logs if not filtered) during upload.
- There is no resumable upload or multi-part flow — a network drop mid-upload requires a full retry.

### 2.5 Download — two modes via `oneOf`

`GET /v1/documents/{id}/download` returns one of two shapes depending on query parameters:

| Mode | When | Response shape |
|---|---|---|
| **Inline** | `?encoding=base64` (or `?encoding=hex`) | `InlineDownload { data, encoding, metadata: Document }` |
| **Signed URL** | `?url=true` | `SignedUrl { url, expiresAt }` |

The response schema is declared as `oneOf: [InlineDownload, SignedUrl]`. Callers pick the mode appropriate for the channel — inline is convenient for small documents embedded directly in a response, signed URL is necessary for large files or CDN-backed delivery.

### 2.6 Share-link creation with time-bounded access

`POST /v1/documents/{id}/share` issues a time-bounded shareable URL. `ShareRequest.expiresInMinutes` has `minimum: 1, maximum: 525600` — 525600 minutes = **365 days**, i.e. the upper bound is one year. `shareTo[]` is an array of free-form strings, presumably email addresses or user identifiers, but the schema doesn't constrain the format.

The response is `ShareResponse { urlId, url, expiresAt }`, and the `Document` record itself carries a `shareLinks[]` array of `ShareLink` — so every issued share is persisted on the document for revocation and audit purposes.

### 2.7 Async bulk export — same 202-then-poll pattern as Money Movement

Bulk export is the one place in the Document API where the async pattern shows up:

- `POST /v1/documents/export` accepts a `BulkExportRequest { filters, ids }` and returns `202 Accepted` with a `BulkExportJob { jobId, statusEndpoint }`.
- `GET /v1/documents/export/{jobId}/status` returns `BulkExportStatus { status, url }`. Terminal states: `Completed` (with `url` populated for download) or `Failed`.

This matches the Money Movement async idiom — 202 not 201, server-assigned id, poll for state. The one quirk: `BulkExportStatus.status` uses **PascalCase** canonical values (`Pending`, `Completed`, `Failed`), while the per-document `ProcessingStatus.state` uses **lowercase** values (`processing`, `ready`, `failed`). The two status vocabularies are similar enough that the casing inconsistency is probably unintentional.

### 2.8 PATCH uses `DocumentPatch`, not the full `Document`

`PATCH /v1/documents/{id}` accepts `DocumentPatch { name, accessControl[], metadata }` — **not** the full `Document` entity. This **deviates from the suite-wide rule** established during loan API work (PATCH bodies reference the full entity schema, per JSON Merge Patch RFC 7396). The patch body is a narrow subset of mutable fields; content replacement, linkage modification, and share-link revocation are not reachable through PATCH.

### 2.9 Access control as an explicit resource field

`Document.accessControl[]` is an array of `AccessControl { userId, role }` entries. Permissions travel with the document rather than being managed externally. `role` is a free-form string — the spec suggests no canonical values — so integrators can define their own vocabulary (`viewer`, `editor`, `owner`) per institution.

There is no separate access-control endpoint; grants and revocations are done by PATCHing `accessControl[]` via `DocumentPatch`.

### 2.10 Processing status — async processing lifecycle on upload

Uploads aren't necessarily immediately ready. `Document.processing` is a `ProcessingStatus { state, startedAt, completedAt, progress }` where `state ∈ { processing, ready, failed }` and `progress` is `0–100`. This lets the backend perform virus scanning, OCR, indexing, or format conversion after the initial `201 Created` response without blocking the upload. Clients re-fetch the document via `GET /v1/documents/{id}` to check whether `processing.state` has transitioned to `ready` before depending on the content.

---

## 3. Component diagram — Document as the horizontal peer

The horizontal positioning is the single most distinctive thing about this API, so it earns a diagram. The three business domains on the left produce documents; the Document API in the centre holds them; the same three domains appear on the right as linkage targets.

```mermaid
flowchart LR
    subgraph BIZ["Business-domain APIs (vertical)"]
        direction TB
        ACC["Account API<br/><i>accounts, holds</i>"]
        PRT["Party API<br/><i>persons, organizations</i>"]
        LN["Loan API<br/><i>loans, collateral, escrows</i>"]
    end

    subgraph DOC_API["Document API (horizontal)"]
        direction TB
        DOC["Document<br/>id, name, fileType<br/>processing, url<br/>linkages[]<br/>accessControl[]<br/>shareLinks[]<br/>metadata"]
        LINK["Linkage<br/>{ resourceType: account | party | loan,<br/>resourceId, relationship }"]
        DOC -.contains many.-> LINK
    end

    subgraph TARGETS["Linkage targets<br/>(same business APIs)"]
        direction TB
        T_ACC["account<br/>records"]
        T_PRT["party<br/>records"]
        T_LN["loan<br/>records"]
    end

    ACC -- "produces (uploads)" --> DOC_API
    PRT -- "produces (uploads)" --> DOC_API
    LN  -- "produces (uploads)" --> DOC_API

    LINK -- "resourceType: account" --> T_ACC
    LINK -- "resourceType: party"   --> T_PRT
    LINK -- "resourceType: loan"    --> T_LN

    ACC -. "DocumentReference (commons.yaml) points back" .-> DOC
    PRT -. "DocumentReference (commons.yaml) points back" .-> DOC
    LN  -. "DocumentReference (commons.yaml) points back" .-> DOC

    classDef biz fill:#e8f1ff,stroke:#3b6fb6,stroke-width:1px;
    classDef doc fill:#fff7e6,stroke:#b87900,stroke-width:1px;
    classDef tgt fill:#f3f3f3,stroke:#888,stroke-width:1px;
    class ACC,PRT,LN biz;
    class DOC,LINK doc;
    class T_ACC,T_PRT,T_LN tgt;
```

**Reading notes:**
- The three business APIs on the left **produce** documents (channel apps, servicing jobs, boarding systems upload paperwork to the Document API).
- The Document API in the centre owns the canonical record and the linkage graph.
- The three targets on the right are the **same** business APIs — `Linkage.resourceType` lets the document point back to any of them.
- The dotted arrows are the reverse direction: business records carry `DocumentReference` fields (from `commons.yaml`) pointing at documents. The two directions together form the bidirectional evidence graph.

---

## 4. Typical use cases

**Uploading a mortgage promissory note at loan boarding.** Origination system has created the loan, borrower party, co-borrower party, and real-estate collateral. It now uploads the signed promissory note PDF. Calls `POST /v1/documents` with `DocumentUpload { ownerId: "org_fi_001", name: "PromissoryNote_LN-2025-00012345.pdf", fileType: "application/pdf", data: "<base64>", documentType: "PromissoryNote", linkages: [{ resourceType: "loan", resourceId: "loan_5fb9d...", relationship: "primary" }, { resourceType: "party", resourceId: "person_5fb...", relationship: "borrower" }, { resourceType: "party", resourceId: "person_8cda...", relationship: "coBorrower" }] }`. Receives `Document` with `id`, server-assigned `url`, and `processing.state: processing`. Polls `GET /v1/documents/{id}` until `processing.state: ready`.

**Listing all documents for a loan.** Servicing UI renders a loan detail screen and needs to show attached paperwork. Calls `GET /v1/documents?resourceType=loan&resourceId=loan_5fb9d...`. Receives an array of `Document` records. Optionally filters by `documentType` (e.g., `?documentType=PromissoryNote` for just the note).

**Attaching a driver's license scan to a party record (KYC).** Onboarding system collects a driver's license image during KYC. Calls `POST /v1/documents` with `ownerId`, `name: "DL_JohnDoe.jpg"`, `fileType: "image/jpeg"`, `documentType: "IdentityDocument"`, `data: "<base64>"`, `linkages: [{ resourceType: "party", resourceId: "person_5fb9d...", relationship: "identityProof" }]`. Stored alongside the Party record via the linkage.

**Sharing an appraisal report with an external appraiser.** Loan officer needs to share the original appraisal report with a secondary appraiser for a review appraisal. Calls `POST /v1/documents/{id}/share` with `ShareRequest { expiresInMinutes: 10080, shareTo: ["reviewer@appraisal-review.com"] }` — 10,080 minutes = 7 days. Receives `ShareResponse { urlId, url, expiresAt }`. Forwards the URL to the reviewer. After the expiration, the URL stops working; `Document.shareLinks[]` retains the record for audit.

**Downloading a document inline for a mobile channel.** Customer-facing mobile app needs to display a copy of a recent statement. Calls `GET /v1/documents/{id}/download?encoding=base64`. Receives `InlineDownload { data: "<base64>", encoding: "base64", metadata: Document }`. Decodes and renders directly in the app.

**Downloading a large document via signed URL.** A 15 MB scanned mortgage closing package is requested by the servicing desk. Calls `GET /v1/documents/{id}/download?url=true`. Receives `SignedUrl { url: "https://...", expiresAt: "2025-04-23T17:22:00Z" }`. Redirects the browser to the URL for direct download, bypassing the JSON API for the payload.

**Updating document metadata after categorization.** Uploaded document was initially untagged; a back-office categorization job now assigns tags and categories. Calls `PATCH /v1/documents/{id}` with `DocumentPatch { metadata: { tags: ["mortgage", "2025", "closing"], categories: ["ClosingPackage"], fileHash: "sha256:..." } }`. Name, linkages, access control, and content are untouched.

**Revoking access for a user who left the institution.** Employee leaves; their access to all documents must be removed. Since access control travels on each document, the cleanup calls `PATCH /v1/documents/{id}` for every affected document with a new `accessControl[]` array that omits the departed user. No bulk-revocation operation is exposed at the API surface.

**Bulk export for a regulatory audit.** Compliance team needs all documents linked to a specific set of loans for a regulatory audit. Calls `POST /v1/documents/export` with `BulkExportRequest { filters: { resourceType: "loan", documentType: "PromissoryNote" }, ids: ["loan_001", "loan_002", ...] }`. Receives `202 Accepted` with `BulkExportJob { jobId, statusEndpoint }`. Polls `GET /v1/documents/export/{jobId}/status` until `status: Completed`, then downloads the exported bundle from the returned `url`.

**Processing-state polling after a large upload.** Scanning department uploads a 15 MB scanned closing package. Initial 201 response includes `processing.state: processing, progress: 0`. Back-office system polls `GET /v1/documents/{id}` every few seconds — progress climbs (`10`, `30`, `60`, `100`), eventually `processing.state: ready`. Only at `ready` does the system trust `url` to serve the document and expose it to downstream workflows.

---

## 5. Endpoint list

All endpoints are tagged `Documents` (the spec does not declare a top-level `tags` array but individual operations tag themselves). **No standard error response set is declared on any operation** — callers must handle HTTP-level errors without canonical bodies.

### Documents — CRUD

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/documents` | `uploadDocument` | Upload a new document (201); inline Base64 payload, 20 MB max |
| GET | `/v1/documents` | `listDocuments` | List documents with optional `resourceType`, `resourceId`, `documentType` filters |
| GET | `/v1/documents/{id}` | `getDocument` | Retrieve document metadata |
| PATCH | `/v1/documents/{id}` | `updateDocument` | Partial update — `DocumentPatch` (`name`, `accessControl[]`, `metadata`) |

### Documents — Content access

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| GET | `/v1/documents/{id}/download` | `downloadDocument` | Download inline (`?encoding=base64\|hex`) or get a signed URL (`?url=true`); response `oneOf [InlineDownload, SignedUrl]` |
| POST | `/v1/documents/{id}/share` | `shareDocument` | Create a time-bounded shareable URL (1–525600 minutes) |

### Documents — Bulk export

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| POST | `/v1/documents/export` | `startBulkExport` | Start an async bulk export job; returns 202 with `BulkExportJob` |
| GET | `/v1/documents/export/{jobId}/status` | `getBulkExportStatus` | Check the state of a bulk export job |

### Not present in the current preview

- No `DELETE /v1/documents/{id}` — deletion is not exposed at the API surface.
- No `DELETE /v1/documents/{id}/share/{urlId}` — share-link revocation would require a PATCH-style approach or full replacement of `shareLinks[]`.
- No endpoint to list share links or access grants separately.
- No versioning or history endpoint — the `Document` record has `createdAt` and `updatedAt` but no version history.
- No `listDocuments` pagination — the endpoint returns a bare array with no pagination metadata.

See §8 for the full open-items list.

---

## 6. Data structures and payload examples

### 6.1 `DocumentUpload` — the upload request

```json
{
  "audit": {
    "idempotencyKey": "upload-2025-04-23-mtg-promissory-00091823",
    "servicerId": "SVC-001",
    "BranchId": "BR-SEA-1"
  },
  "ownerId": "org_fi_001",
  "name": "PromissoryNote_LN-2025-00012345.pdf",
  "fileType": "application/pdf",
  "size": 412981,
  "data": "JVBERi0xLjQKJaqrrK0KNCAwIG9iago8PCAvTGVuZ3RoIDUgMCBSIC9G...",
  "documentType": "PromissoryNote",
  "linkages": [
    {
      "resourceType": "loan",
      "resourceId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "relationship": "primary"
    },
    {
      "resourceType": "party",
      "resourceId": "person_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
      "relationship": "borrower"
    },
    {
      "resourceType": "party",
      "resourceId": "person_8cda4f20-7c3e-48e1-a012-f9b7a3b92ac4",
      "relationship": "coBorrower"
    }
  ],
  "accessControl": [
    { "userId": "user_loan_officer_042", "role": "owner" },
    { "userId": "group_mortgage_servicing", "role": "viewer" }
  ],
  "metadata": {
    "tags": ["mortgage", "2025", "closing", "promissory-note"],
    "categories": ["ClosingPackage"],
    "fileHash": "sha256:3f7a1c0e2b9d4a17bd839e5c0a4f2d11b7c0e9a55c7d4c81a3e25d9b4e1092f1"
  }
}
```

**Required fields:** `ownerId`, `name`, `fileType`, `data`, `documentType`.
**Size ceiling:** `DocumentUpload.size` (and `Document.size`) has `maximum: 20971520` bytes = 20 MB.
**`documentType`** is a free-form string — no canonical value set is declared in the spec. Institution-specific vocabularies apply (e.g., `PromissoryNote`, `DeedOfTrust`, `TitleInsurance`, `UCC-1`, `IdentityDocument`, `Statement`).

### 6.2 `Document` — creation/retrieval response

```json
{
  "id": "doc_7d2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
  "ownerId": "org_fi_001",
  "name": "PromissoryNote_LN-2025-00012345.pdf",
  "fileType": "application/pdf",
  "size": 412981,
  "createdAt": "2025-04-23T14:22:14Z",
  "updatedAt": "2025-04-23T14:22:48Z",
  "url": "https://docs.portx.internal/documents/doc_7d2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
  "processing": {
    "state": "ready",
    "startedAt": "2025-04-23T14:22:14Z",
    "completedAt": "2025-04-23T14:22:48Z",
    "progress": 100
  },
  "linkages": [
    { "resourceType": "loan",  "resourceId": "loan_5fb9d4d6-…", "relationship": "primary" },
    { "resourceType": "party", "resourceId": "person_5fb9d4d6-…", "relationship": "borrower" },
    { "resourceType": "party", "resourceId": "person_8cda4f20-…", "relationship": "coBorrower" }
  ],
  "accessControl": [
    { "userId": "user_loan_officer_042", "role": "owner" },
    { "userId": "group_mortgage_servicing", "role": "viewer" }
  ],
  "shareLinks": [],
  "metadata": {
    "tags": ["mortgage", "2025", "closing", "promissory-note"],
    "categories": ["ClosingPackage"],
    "fileHash": "sha256:3f7a1c0e2b9d4a17bd839e5c0a4f2d11b7c0e9a55c7d4c81a3e25d9b4e1092f1"
  }
}
```

**Required fields:** `id`, `ownerId`, `name`, `fileType`, `createdAt`, `url`.
**Canonical `processing.state` values:** `processing`, `ready`, `failed` (lowercase).

### 6.3 `DocumentPatch` — partial update

```json
{
  "name": "PromissoryNote_LN-2025-00012345_v2.pdf",
  "metadata": {
    "tags": ["mortgage", "2025", "closing", "promissory-note", "reviewed"],
    "categories": ["ClosingPackage", "LegallyBinding"],
    "fileHash": "sha256:3f7a1c0e2b9d4a17bd839e5c0a4f2d11b7c0e9a55c7d4c81a3e25d9b4e1092f1"
  },
  "accessControl": [
    { "userId": "user_loan_officer_042", "role": "owner" },
    { "userId": "user_compliance_reviewer_007", "role": "viewer" }
  ]
}
```

**Patchable fields only:** `name`, `accessControl[]`, `metadata`. Content, linkages, share links, processing state, ownership — none are reachable through PATCH.

### 6.4 Download responses — `oneOf [InlineDownload, SignedUrl]`

Inline mode — `GET /v1/documents/{id}/download?encoding=base64`:

```json
{
  "data": "JVBERi0xLjQKJaqrrK0KNCAwIG9iago8PCAvTGVuZ3RoIDUg...",
  "encoding": "base64",
  "metadata": {
    "id": "doc_7d2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
    "ownerId": "org_fi_001",
    "name": "PromissoryNote_LN-2025-00012345.pdf",
    "fileType": "application/pdf",
    "size": 412981,
    "createdAt": "2025-04-23T14:22:14Z",
    "url": "https://docs.portx.internal/documents/doc_7d2a81e0-…"
  }
}
```

Signed URL mode — `GET /v1/documents/{id}/download?url=true`:

```json
{
  "url": "https://storage.portx.io/signed/doc_7d2a81e0?sig=abc123&expires=1745426400",
  "expiresAt": "2025-04-23T17:22:00Z"
}
```

**Canonical `encoding` values:** `base64`, `hex`.

### 6.5 `ShareRequest` and `ShareResponse`

POST /v1/documents/{id}/share
```json
{
  "expiresInMinutes": 10080,
  "shareTo": ["reviewer@appraisal-review.com"]
}
```

201 ShareResponse
```json
{
  "urlId": "share_4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "url": "https://share.portx.io/s/4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "expiresAt": "2025-04-30T14:22:14Z"
}
```

**`expiresInMinutes` range:** `1 – 525600` (1 minute to 1 year).
Issued share links are persisted on the parent document's `shareLinks[]` array.

### 6.6 Bulk export — `BulkExportRequest` / `BulkExportJob` / `BulkExportStatus`

POST /v1/documents/export
```json
{
  "filters": {
    "resourceType": "loan",
    "documentType": "PromissoryNote"
  },
  "ids": [
    "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
    "loan_7c2a81e0-a4ff-4ef1-8f3b-2d5a7e71af01",
    "loan_3a1b2c3d-4e5f-6789-abcd-ef0123456789"
  ]
}
```

**`filters`** is `type: object` with no defined shape — effectively a free-form filter bag. **`ids`** is an array of strings; the schema doesn't constrain what they identify (documents, business-domain resources, or export selections).

202 BulkExportJob
```json
{
  "jobId": "export_9b2c3d4e-5f67-89ab-cdef-012345678901",
  "statusEndpoint": "https://api.portx.io/v1/documents/export/export_9b2c3d4e-5f67-89ab-cdef-012345678901/status"
}
```

GET /v1/documents/export/{jobId}/status — 200 BulkExportStatus
```json
{
  "status": "Completed",
  "url": "https://storage.portx.io/exports/export_9b2c3d4e.zip?sig=..."
}
```

**Canonical `BulkExportStatus.status` values:** `Pending`, `Completed`, `Failed` (PascalCase — note the inconsistency with `ProcessingStatus.state` which uses lowercase).

### 6.7 `Linkage` — cross-domain reference

```json
{
  "resourceType": "loan",
  "resourceId": "loan_5fb9d4d6-1a3c-11ed-861d-0242ac120002",
  "relationship": "primary"
}
```

**Required:** `resourceType`, `resourceId`.
**Canonical `resourceType` values (enum):** `account`, `party`, `loan`.
**`relationship`** — free-form; suggested values from the spec comments: `"primary"`, `"collateral"`. Realistic values in practice: `"borrower"`, `"coBorrower"`, `"guarantor"`, `"identityProof"`, `"powerOfAttorney"`, `"beneficiary"`, `"statement"`.

### 6.8 `AccessControl` and `ShareLink`

AccessControl — one entry per grant
```json
{
  "userId": "user_loan_officer_042",
  "role": "owner"
}
```

ShareLink — persisted on Document.shareLinks[] after each share creation
```json
{
  "urlId": "share_4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "url": "https://share.portx.io/s/4c81a3e2-5d9b-4e10-92f1-b7c0e9a55c7d",
  "expiresAt": "2025-04-30T14:22:14Z"
}
```

**`AccessControl.role`** is free-form — no canonical values declared.

### 6.9 `DocumentMetadata` — the soft-extension surface

```json
{
  "tags": ["mortgage", "2025", "closing"],
  "categories": ["ClosingPackage"],
  "fileHash": "sha256:3f7a1c0e2b9d4a17bd839e5c0a4f2d11b7c0e9a55c7d4c81a3e25d9b4e1092f1",
  "more": "additional institution-specific metadata"
}
```

`DocumentMetadata.more` is `type: string` with the source comment "Additional metadata fields to be added here" — a placeholder field, clearly not its final shape. A proper extension mechanism (object map, `supplementaryData`) would replace this during iteration.

### 6.10 `AuditInfo` — upload-time audit trail

```json
{
  "idempotencyKey": "upload-2025-04-23-mtg-promissory-00091823",
  "servicerId": "SVC-001",
  "BranchId": "BR-SEA-1"
}
```

Carried on `DocumentUpload.audit`. Worth flagging:

- **`AuditInfo.idempotencyKey` is in the request body, not a header.** Every other idempotent operation in the suite uses the `idempotencyId` header (defined once in `commons.yaml`). The Document API puts idempotency in the payload, probably because it doesn't import the commons header definition.
- **Field-casing inconsistency.** Two fields are camelCase (`idempotencyKey`, `servicerId`), one is PascalCase (`BranchId`). Likely a typo — other specs use `branchId` camelCase.

---

## 7. Cross-domain references

| Direction | Target | Mechanism | Notes |
|---|---|---|---|
| Document → Account | Account API | `Linkage { resourceType: "account", resourceId }` | Statements, notices, hold notifications, signature cards |
| Document → Party | Party API | `Linkage { resourceType: "party", resourceId }` | KYC documents, identity proofs, signature cards, POA records |
| Document → Loan | Loan API | `Linkage { resourceType: "loan", resourceId }` | Promissory notes, deeds, UCC filings, appraisals, insurance certs, modification agreements |
| Account → Document | (implicit) | `DocumentReference` in commons.yaml (when embedded in Account schemas) | Account-owned document references |
| Party → Document | (implicit) | `DocumentReference` in commons.yaml (when embedded in Party schemas) | Party-owned document references |
| Loan → Document | Loan API | `DocumentReference` in commons.yaml; may be surfaced in `LoanAccountDetails` | Loan document trail (promissory, deed, UCC, etc.) |

Note the asymmetry: Document→business-domain linkage is built into the `Document.linkages[]` array as a first-class field, while business-domain→Document references use the `commons.DocumentReference` type. Both directions are used in practice — a document's `linkages[]` lists the business records it attaches to, while a business record's `documentReferences[]` lists the documents attached to it.

---

## 8. Open items and iteration candidates

- **Spec does not import `commons.yaml`.** Consequence: no standard error responses (`400`, `403`, `404`, `409`, `422`, `5xx`) on any operation; no `X-Financial-Institution-Id` header; no `idempotencyId` header (despite `AuditInfo.idempotencyKey` being in the payload); no standard `Id` type (plain strings are used instead); no standard `Pagination` wrapper on `listDocuments`; no `SupplementaryData`. Aligning with the rest of the suite — even if just for errors and the FI header — would remove the Document API's outlier status without reshaping its core capability.
- **`Linkage.resourceType` enum is limited to `account`, `party`, `loan`.** It does not include `collateral`, `escrow`, `transfer`, `transaction`, `standingOrder`. Documents attached to specific collateral assets (e.g., a vehicle title scan, a real-estate appraisal) would currently have to link to the parent loan rather than the collateral itself. Expanding the enum is a natural next step.
- **No idempotency header on upload.** `AuditInfo.idempotencyKey` lives in the request body, but `POST /v1/documents` does not declare an `idempotencyId` header parameter. The rest of the suite uses the header for retry safety on creation operations. Moving the key to a header (or adding the header in addition to the body field) would align the API with the suite convention.
- **No pagination on `listDocuments`.** The endpoint returns a bare `Document[]` with no wrapper, no pagination metadata, no continuation token. For institutions with thousands of documents per loan (large commercial workouts can produce hundreds of documents alone), this is a scale problem. A `DocumentListResponse { documents: Document[], pagination: Pagination }` wrapper aligned with `LoanSearchResponse` / `TransactionSearchResult` is the obvious pattern.
- **No DELETE operation.** Document deletion is not exposed at the API surface. This is probably intentional for retention / audit reasons, but if soft-delete is needed (e.g., status transition to `Archived`), it would need to be added to `Document` and made patchable via `DocumentPatch`.
- **PATCH deviates from suite-wide rule.** `PATCH /v1/documents/{id}` uses `DocumentPatch` (narrow subset) rather than the full `Document` entity. This contrasts with the loan-API-established rule that PATCH references the full entity schema per JSON Merge Patch RFC 7396. Reconciliation would mean either (a) promoting PATCH to accept the full `Document` and having the server ignore server-managed fields, or (b) documenting that Document intentionally uses a narrow patch surface and the rule is loan-API-scoped.
- **`DocumentMetadata.more` is a placeholder.** Typed as a single string with the comment "Additional metadata fields to be added here." A proper extension surface — object map, `supplementaryData`-style free-form properties, or a typed sub-structure — should replace it.
- **Casing inconsistency between status vocabularies.** `ProcessingStatus.state` uses lowercase (`processing`, `ready`, `failed`). `BulkExportStatus.status` uses PascalCase (`Pending`, `Completed`, `Failed`). Both should converge on a single casing style (and ideally on the suite-wide convention of externalized string enums with canonical documented values rather than YAML `enum` constraints).
- **`AuditInfo.BranchId` uses PascalCase while siblings are camelCase.** `idempotencyKey` and `servicerId` are camelCase; `BranchId` is PascalCase. Almost certainly a typo. The Account API uses `branchId` camelCase; consistency argues for the same here.
- **`AccessControl.role` is free-form without canonical values.** No suggested vocabulary in the spec. Institutions defining their own values risk incompatibility when documents move across FIs or integrators. Canonical values (`owner`, `editor`, `viewer`, `auditor`) would help.
- **`shareTo` and `userId` are free-form strings.** `ShareRequest.shareTo[]` likely carries email addresses or user identifiers, but the schema doesn't constrain format. `AccessControl.userId` is similarly unconstrained — could be an opaque id, an email, a group name, or a directory DN. More specific typing (or at least a documented convention) would help.
- **`BulkExportRequest.filters` is `type: object` with no shape.** Free-form filter bag with no declared fields. Callers don't know which filter keys the server understands without out-of-band documentation. Declaring a concrete `BulkExportFilters` schema with canonical keys (`resourceType`, `documentType`, `dateRange`, `tags`, etc.) would make the endpoint discoverable.
- **`Document.url` semantics.** The response carries `url` as a required field with `format: uri`, but no spec guidance on whether it's always-accessible, requires a fresh signed download via `GET /v1/documents/{id}/download?url=true`, expires, or is the same URL returned by the download endpoint. Clarification worthwhile.
- **No version history / document versioning.** `Document` carries `createdAt` and `updatedAt` but no version chain. Re-uploading a replacement for a promissory note (e.g., after a re-signing event) creates a new `Document` with a new `id` — the link to the prior version is lost unless tracked in `metadata`. A proper versioning model (parent/version, `Document.parentDocumentId` or similar) is a likely iteration.
- **`Document.ownerId` vs `accessControl[]`.** `ownerId` is a required field; `accessControl[]` lists additional access grants. The relationship between the two is not explicit — is the owner automatically in `accessControl` with role `owner`? Is the owner the upload-initiator or the responsible business entity? Documentation clarification would reduce integrator confusion.
- **No audit history or change log.** `updatedAt` captures only the most recent change. For regulated document workflows, a per-change audit record (who, when, what field) is often required. This could live in `supplementaryData` today but belongs in a structured history field.
- **No top-level `tags: []` array declared.** Unlike Account (`Accounts`, `Balances`, `Holds`, `StandingOrders`, `Parties`, `Relationships`) and Loan (six tag families), the Document spec omits the top-level tags array; individual operations tag themselves as `Documents`. Minor, but worth consistency.
