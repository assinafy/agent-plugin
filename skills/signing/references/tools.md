# Assinafy MCP tool reference

Every tool in the Assinafy connector, with the corresponding
REST operation it calls, its arguments, a request and a response. Arguments are sent
as the MCP `tools/call` `arguments` object. Read `structuredContent` for JSON results.
Cards and binary downloads have a separate text summary. Encoded file content appears only in
`structuredContent`. Deletion returns text alone. IDs, names, emails and dates are fictional.

For every complete input and response schema, including optional fields and cost
previews, read [tool-payloads.json](tool-payloads.json). It matches MCP server v3.7.3;
the sections below provide the conversational flow and representative payloads.
Each tool's `requestExample` pairs with `responseExample`. For variants such as
contract actions, match `additionalRequestExamples` and `additionalResponseExamples`
by index. The four cost previews have separate estimate pairs.

Omit `account_id`. The OAuth grant selects the workspace and a different ID is rejected.
Use the MCP argument names below. REST parameters such as `sign_as`, `approvers`,
`allow_handoff`, `require_scroll_to_end`, `embedded`, `team_id` and automatic `reminder`
are unavailable here. If the user needs one, stop before sending and use Assinafy.

## Conventions

- **Signing tools keep one operation each**; the two CLM tools group fixed read and write actions separately. Each accepts only its documented arguments.
- **Timestamps** returned by Assinafy are RFC 3339 (`2026-12-31T23:59:59Z`).
  Assignment expiry input accepts an ISO 8601 date or date-time as documented below.
- **Lists** return `{"data": [...], "meta": {...}}`; `meta` comes from Assinafy's
  pagination headers and is omitted when absent. Pages start at 1. Some tools accept
  `per_page` up to 100, but the API caps results at 50 (20 by default).
  Follow returned `meta.per_page` and `meta.last_page` instead of assuming the requested size.
- **Errors** return `isError: true` with one text block:
  - API failure: `API error 404: Página não encontrada.` (Assinafy messages are in
    Portuguese). A missing permission appends the challenge:
    `API error 403: ... (Bearer error="insufficient_scope", scope="documents:write")`.
  - Input rejected by the server: the bare message, for example `Document ID is required`.
  - Input rejected by the schema: `validating "arguments": validating root: required: missing properties: ["hash"]`.
  - Plan limits: `API error 403: A notificação via WhatsApp não está disponível para o seu plano atual.`
    or `API error 403: A assinatura com certificado digital não está disponível para o seu plano atual.`
  - Stable API codes such as `ContractChanged`, `PlanRestricted` and
    `CreditCeilingExceeded` appear in the error text with any field errors.
- **Transport**: HTTP `401` with `WWW-Authenticate: Bearer resource_metadata=...` starts
  the OAuth sign-in; `403 insufficient_scope` asks for more scopes; `429` honours
  `Retry-After`. A `503` may also mean the service could not check sending capacity.
  On `FreePlanEmailLimit` wait until the indicated time. For `FreePlanSignerLimit`
  or `PlanRestricted`, report the plan limit. Complete `MfaSetupRequired` in
  Assinafy. `InactiveWorkspaceMember` needs a workspace owner. Check the current
  document after any interrupted send before deciding whether to continue.

## Cost previews

Set `estimate_only: true` on the existing PDF send, assignment, template or reminder
tool. Successful preview responses return `{cost_estimate: {...}}`. For signatures, check
`has_sufficient_resources`, `blocking_reason`, balances and `total_credits` before
sending. `blocking_reason` is null when no resource condition blocks the request.
Estimates reserve nothing; Assinafy rechecks eligibility and balances at send time.
Null `document_balance` or `credit_balance` means unlimited, not zero. Prices depend
on the workspace's plan; use the returned breakdown instead of hard-coded rates.
Reminder previews use `total`, `credit_balance` and `has_sufficient_credits` and
consume no document. They do not check deadlines or reminder limits. A successful
template estimate does not guarantee permission to send from a team template.

To cap spending, pass the preview's `total_credits` as `max_total_credits` on the
send (PDF, assignment, template, review card or placement card). Zero allows only a
zero-credit send. If the current price is higher, Assinafy returns
`409 CreditCeilingExceeded` without charging; preview again and ask the user before
raising the cap. Estimates ignore the ceiling. A template send can still fail after
creation if its price rises during background processing; inspect the retained document.

| Tool | Preview behavior |
|---|---|
| `assinafy_send_pdf_for_signature` | Uploads and processes the PDF, returning `{document,cost_estimate}`; creates no contacts or invitations. Use the returned document ID with `assinafy_create_assignment` to send. |
| `assinafy_create_assignment` | Needs `document_id`, `method` and signing choices; signer IDs are optional. Collect also needs `entries`, without reading page geometry. Creates no assignment. |
| `assinafy_create_document_from_template` | Needs `template_id` and one `role_id` per signer; no contact information required. Creates no contacts, documents or invitations. |
| `assinafy_resend_notification` | Needs the normal document, assignment and signer IDs. Sends no notification. |

Request example for an existing document:

```json
{"document_id":"1f0a2b3c4d5e6f708192a3b4c5d6","method":"virtual","signers":[{"verification_method":"Email"}],"estimate_only":true}
```

Response example:

```json
{"cost_estimate":{"documents":1,"credits":0,"needs_extra_document":false,"extra_document_cost":0,"total_credits":0,"breakdown":[{"code":"NotificationEmail","name":"Email Notification","cost":0,"quantity":1,"unit_cost":0}],"document_balance":10,"credit_balance":20,"has_sufficient_resources":true,"blocking_reason":null,"message":null}}
```

To send after a preview, supply real signer IDs or authorized template contacts
and omit `estimate_only` or set it false. Keep a prepared PDF's document ID;
rerunning the PDF upload would create another document. Review and placement
cards accept only sending arguments, without `estimate_only`.

## Shared objects

### Document

Returned by `assinafy_get_document`, `assinafy_list_documents` items,
`assinafy_upload_document`, `assinafy_rename_document` and
`assinafy_create_document_from_template`.

```json
{
  "resource": "document",
  "id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "account_id": "1a2b3c4d5e6f708192a3b4c5d6e7",
  "name": "Contrato de Servicos.pdf",
  "status": "pending_signature",
  "artifacts": {
    "original": "https://api.assinafy.com.br/v1/documents/1f0a2b3c4d5e6f708192a3b4c5d6/download/original",
    "thumbnail": "https://api.assinafy.com.br/v1/documents/1f0a2b3c4d5e6f708192a3b4c5d6/thumbnail"
  },
  "pages": [
    {
      "id": "2a0b1c2d3e4f5061728394a5b6c7",
      "number": 1,
      "height": 1651,
      "width": 1275,
      "download_url": "https://api.assinafy.com.br/v1/documents/1f0a2b3c4d5e6f708192a3b4c5d6/pages/2a0b1c2d3e4f5061728394a5b6c7/download"
    }
  ],
  "is_closed": false,
  "signing_url": "<SIGNING_URL>",
  "verification_code": null,
  "verification_url": null,
  "assignment": {
    "id": "3b0c1d2e3f405162738495a6b7c8",
    "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
    "created_at": "2026-10-10T13:42:38Z",
    "sender_email": "sender@example.com",
    "method": "virtual",
    "expires_at": "2026-12-31T23:59:59Z",
    "message": "Please sign",
    "signers": [
      {
        "id": "4c0d1e2f30415263748596a7b8c9",
        "full_name": "Ana Example",
        "email": "ana@example.com",
        "has_accepted_terms": false,
        "verification_method": "Email",
        "notification_methods": ["Email"],
        "step": 1,
        "notified": true,
        "completed": false,
        "notification_history": [
          {
            "event": "signature_request",
            "status": "sent",
            "sent_at": "2026-10-10T13:42:38Z"
          }
        ]
      }
    ],
    "summary": {
      "signer_count": 1,
      "completed_count": 0,
      "signers": [
        {"id": "4c0d1e2f30415263748596a7b8c9", "full_name": "Ana Example", "email": "ana@example.com", "completed": false}
      ]
    },
    "signing_urls": [
      {"signer_id": "4c0d1e2f30415263748596a7b8c9", "url": "<SIGNING_URL>", "embedded": false}
    ]
  },
  "created_at": "2026-10-10T13:42:23Z",
  "updated_at": "2026-10-10T13:42:38Z"
}
```

- In `assinafy_get_document`, `assinafy_list_documents`,
  `assinafy_create_document_from_template` and `assinafy_set_assignment_expiration`
  results, some empty or null fields are omitted (`assignment` until signatures are
  requested, `template_id` unless generated from a template, empty `tags`,
  `copy_receivers`, `items`). Clearing the deadline returns `expires_at: null`.
  Document fields `verification_code` and `verification_url` are always
  present and null until certification. Signers preserve `government_id` and
  `identity_verification_status` when supplied; read the contact before a certificate
  or biometric request (the CPF/CNPJ is saved in Assinafy, not through the MCP).
  `InReview` requires manual review in Assinafy.
  `assinafy_create_assignment` and `assinafy_rename_document` return Assinafy's
  response unchanged. Raw results can include `team_id` on the document and `language`
  on contacts. Read-only access omits `signing_urls`. An embedded signer can have a null URL.
- `artifacts` gains `certificated`, `certificate-page` and `bundle` (and `pades` where
  signed with ICP-Brasil) after certification. Download `pades` for the signers'
  digital signatures. The certified PDF flattens them. `is_closed` becomes `true`. `verification_code` and
  `verification_url` identify the public certificate verification. Workspace detail
  responses include `has_contract` when contract tracking is available; an omitted
  key means unknown.
- For `collect` assignments, `items` lists each placement: `page`, `signer`, `field`,
  `display_settings`, `value`, `completed`.
- `decline_reason` and `declined_by` are set when a signer rejects.
- Signing URLs and one-time codes are sensitive; never use or show them. Pass a
  `verification_code` only to `assinafy_verify_document`, and keep it out of replies.

### Statuses

| Status | Meaning | Deletable |
|---|---|:---:|
| `uploading`, `uploaded`, `metadata_processing` | Upload received, pages being processed | no |
| `metadata_ready` | Pages ready; can be prepared or sent | yes |
| `pending_signature` | Awaiting signatures or queued for certification | yes |
| `pending_identity_review` | All signed, account identity review required | yes |
| `certificating` | All signed; certificate being applied | no |
| `certificated` | Signed and certified; artifacts available | no |
| `expired` | Assignment expired | yes |
| `rejected_by_signer`, `rejected_by_user` | Declined | yes |
| `failed` | Processing failed | yes |

### Signer in a request

Used by `assinafy_create_assignment`, `assinafy_review_signature_request` and `assinafy_place_fields`:

| Field | Required | Values |
|---|:---:|---|
| `id` | yes for sending | Workspace signer ID; optional for an assignment cost preview |
| `verification_method` | no | `Email` (default), `Whatsapp`, `DigitalCertificate`, `IdDocumentFaceMatchBasic` |
| `notification_methods` | no | Exactly one compatible channel: `Email` or `Whatsapp`; inferred when omitted |
| `step` | no | Signing order from 1, contiguous; set on every signer or none. Same step signs in parallel |

- Use the cost preview for document allowance and any extra-document charge.
- `Whatsapp` verification needs the WhatsApp channel and a paid plan; the WhatsApp
  notification is charged at the rate returned by the estimate.
- `DigitalCertificate` signs with the signer's ICP-Brasil A1 or A3 certificate. It needs
  `method: "virtual"`, the Digital Certificate feature, a CPF or CNPJ that the account
  saved on the contact in Assinafy (`government_id` in `assinafy_get_signer`; the MCP
  does not accept one), and the signer alone in its step, so give every signer a
  `step` when others sign too. Its cost includes certificate signing and notification;
  use the current estimate for the workspace.
  A CPF needs that person's e-CPF (or an e-CNPJ naming them as legal representative);
  a CNPJ needs that company's e-CNPJ.
- `IdDocumentFaceMatchBasic` requires its account feature and a valid CPF saved on
  the contact in Assinafy. The signer consents and provides ID photos and liveness on
  Assinafy's signing page; never ask for or pass biometric data in chat or tool
  arguments. Use `estimate_only` for its per-signer cost. `InReview` is resolved by
  the account in Assinafy. `pending_identity_review` holds certification until approval.
  Rejection puts the document in `rejected_by_user` and sends cancellation notices
  to signers and copy recipients. The review note stays private.
- `verification_method` takes a method name only; no tool accepts identity evidence.
- Email verification pairs with Email notification, Whatsapp with Whatsapp;
  certificate and biometric verification accept either channel, one per signer.
  Use one entry per contact. The plugin cannot assign two signing capacities to one person.

### Copy recipients

Use a saved template's optional `CopyReceiver` role with a contact that has an
email address. Otherwise set up copies in Assinafy before sending. Direct assignments,
including review and placement cards, accept `copy_receivers` but can silently omit
them. REST takes `copy_receiver_ids`, which is not a tool argument. If a copy is
required, do not proceed with a direct send. After a send, match each requested ID
against `assignment.copy_receivers`. Report missing recipients without sending a
second assignment or making them signers.

### Collect entries

Required for `method: "collect"`. One object per page:

```json
{
  "page_id": "2a0b1c2d3e4f5061728394a5b6c7",
  "fields": [
    {
      "signer_id": "4c0d1e2f30415263748596a7b8c9",
      "field_id": "5d0e1f2031425364758697a8b9ca",
      "display_settings": {"left": 386, "top": 1400, "width": 421, "height": 46, "fontSize": 22, "fontFamily": "Arial", "backgroundColor": "#d7f4e0"}
    }
  ]
}
```

Geometry is in pixels of Assinafy's 150-DPI page image, from the top-left corner; keep
each rectangle inside the page `width` and `height` from `assinafy_get_document`.
Use nonnegative `left` and `top` and positive `width`, `height` and `fontSize`.
Every signer must have a field, and each placement must name a participating signer.
`field_id` comes from `assinafy_list_fields` with `include_standard: true` (types
`signature`, `initial`, `signatureDate`, plus input fields).

---

## Find and inspect documents

### `assinafy_list_documents`

API: `GET /v1/accounts/{accountId}/documents`

Required: none
Optional: `page`, `per_page`, `search`, `sort`, `status`, `account_id`, `method`, `tags`

`search` matches document name or signer. `sort` is `name` or `updated_at`, prefixed
with `-` for descending. `status` takes one status code. `method` filters `virtual`
or `collect`; `tags` is a comma-separated list of tag IDs that must all match.

Request:

```json
{"status": "pending_signature", "search": "Contrato", "sort": "-updated_at", "per_page": 20}
```

Response:

```json
{
  "data": [
    {
      "id": "1f0a2b3c4d5e6f708192a3b4c5d6",
      "account_id": "1a2b3c4d5e6f708192a3b4c5d6e7",
      "name": "Contrato de Servicos.pdf",
      "status": "pending_signature",
      "artifacts": {"original": "https://api.assinafy.com.br/v1/documents/1f0a2b3c4d5e6f708192a3b4c5d6/download/original"},
      "signing_url": "<SIGNING_URL>",
      "verification_code": null,
      "verification_url": null,
      "created_at": "2026-10-10T13:42:23Z",
      "updated_at": "2026-10-10T13:42:38Z"
    }
  ],
  "meta": {"current_page": 1, "last_page": 1, "per_page": 20, "total": 1}
}
```

Items can include pages and the assignment (omitted above). `is_closed` appears only when true.

### `assinafy_get_document`

API: `GET /v1/documents/{documentId}`

Required: `document_id`
Optional: none

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6"}
```

Response: a [Document](#document).

### `assinafy_list_document_activities`

API: `GET /v1/documents/{documentId}/activities`

Required: `document_id`
Optional: `page`, `per_page`, `sort`

Pages start at 1 and contain 20 activities by default, capped by the API at 50. `sort` is `-id`
(default, newest first) or `id` (oldest first); a page past the end has empty `data`.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "sort": "-id", "page": 1, "per_page": 20}
```

Response (newest first; `payload` varies by event, `origin` is `null` for system events):

```json
{
  "data": [
    {
      "id": 37854,
      "event": "signature_requested",
      "message": "Solicitação para assinar enviada para Ana Example <ana@example.com>.",
      "payload": {"signer_email": "ana@example.com", "signer_full_name": "Ana Example", "notification_method": "email", "signer_whatsapp_phone_number": null},
      "origin": null,
      "created_at": "2026-10-10T13:42:38Z"
    },
    {
      "id": 37849,
      "event": "document_uploaded",
      "message": "Documento criado.",
      "payload": [],
      "origin": {"ip": "203.0.113.10", "user-agent": "Assinafy-MCP"},
      "created_at": "2026-10-10T13:42:23Z"
    }
  ],
  "meta": {"current_page": 1, "last_page": 1, "per_page": 20, "total": 2}
}
```

### `assinafy_list_whatsapp_notifications`

API: `GET /v1/documents/{documentId}/assignments/{assignmentId}/whatsapp-notifications`

Required: `document_id`, `assignment_id`
Optional: none

This lists rendered WhatsApp messages. Check `assignment.signers[].notification_history`
for delivery on either channel. Email delivery and open events are absent from
document activities. The separate REST notification history adds `delivered_at` and
`opened_at`. The plugin exposes delivery stages through `assinafy_get_document`.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "assignment_id": "3b0c1d2e3f405162738495a6b7c8"}
```

Response (`sent_at` is an RFC 3339 timestamp):

```json
{
  "data": [
    {
      "signer_id": "6e0f102132435465768798a9bacb",
      "phone_number": "+5511900000000",
      "sent_at": "2026-10-10T13:42:38Z",
      "header": "Documento para assinatura: Contrato de Servicos.pdf",
      "body": "Olá, Bruno Example. Você recebeu um documento para assinar.",
      "buttons": [{"text": "Abrir documento"}]
    }
  ]
}
```

An assignment without WhatsApp notifications returns `{"data": []}`. Button URLs
are stripped. Never quote message bodies containing codes or signer access links.

### `assinafy_show_document`

API: `GET /v1/documents/{documentId}`

Required: `document_id`
Optional: none

Hosts that support MCP Apps render a status card with **Remind** and **Refresh**; other
hosts show the text summary.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6"}
```

Response text: `Contrato de Servicos.pdf: pending_signature. 0 of 1 signed. Waiting for Ana Example. Expires 2026-12-31T23:59:59Z.`

Response:

```json
{
  "view": "status",
  "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "name": "Contrato de Servicos.pdf",
  "status": "pending_signature",
  "assignment_id": "3b0c1d2e3f405162738495a6b7c8",
  "expires_at": "2026-12-31T23:59:59Z",
  "signed": 0,
  "signers": [{"id": "4c0d1e2f30415263748596a7b8c9", "name": "Ana Example", "signed": false, "step": 1}]
}
```

---

## Prepare a document

### `assinafy_upload_document`

API: `POST /v1/accounts/{accountId}/documents`

Required: `file_name`, `file_base64`
Optional: `account_id`

Uploads without inviting anyone. `file_name` ends in `.pdf`; the decoded PDF is at most
25 MiB and 2,000 pages and must contain `%PDF-` within its first 1 KiB.

Request:

```json
{"file_name": "Contrato de Servicos.pdf", "file_base64": "<BASE64_PDF>"}
```

Response: a [Document](#document) with `status` `uploaded` and no `assignment`. It
reaches `metadata_ready` within seconds; check with `assinafy_get_document`.

### `assinafy_rename_document`

API: `PATCH /v1/documents/{documentId}`

Required: `document_id`, `name`
Optional: none

Allowed in `uploaded` or `metadata_ready` before an assignment exists. `name` is 1–255 characters. Assinafy removes
diacritics and replaces unsupported characters with dashes.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "name": "Contrato de Servicos v2.pdf"}
```

Response: the updated [Document](#document).

---

## Request signatures

### `assinafy_send_pdf_for_signature`

API: `POST /v1/accounts/{accountId}/documents`, `GET /v1/documents/{documentId}`,
`GET /v1/accounts/{accountId}/signers`, `POST /v1/accounts/{accountId}/signers`,
`POST /v1/documents/{documentId}/assignments`
With `estimate_only: true`, also uses `POST /v1/documents/{documentId}/assignments/estimate-cost`; see [cost previews](#cost-previews).

Required: `file_name`, `file_base64`, `signers`
Optional: `message`, `expires_at`, `max_wait_secs`, `poll_secs`, `account_id`, `estimate_only`, `max_total_credits`

Uploads, waits for processing, creates or reuses each signer by exact email, and sends
a `virtual` request with Email verification and Email notification. `signers` items
are `{full_name, email}`; duplicate emails are rejected. `max_wait_secs` is 1–600
(default 30). `poll_secs` defaults to 2 and cannot exceed the wait. One call accepts at most 10 signers and
has an end-to-end deadline of `max_wait_secs` plus two minutes. `expires_at` is an
ISO 8601 date or date-time; `max_total_credits` caps the send at the
[previewed cost](#cost-previews).

Request:

```json
{
  "file_name": "Contrato de Servicos.pdf",
  "file_base64": "<BASE64_PDF>",
  "signers": [
    {"full_name": "Ana Example", "email": "ana@example.com"},
    {"full_name": "Bruno Example", "email": "bruno@example.com"}
  ],
  "message": "Please review and sign",
  "expires_at": "2026-12-31T23:59:59Z"
}
```

Response:

```json
{
  "document": {
    "id": "1f0a2b3c4d5e6f708192a3b4c5d6",
    "account_id": "1a2b3c4d5e6f708192a3b4c5d6e7",
    "name": "Contrato de Servicos.pdf",
    "status": "uploaded",
    "artifacts": {"original": "https://api.assinafy.com.br/v1/documents/1f0a2b3c4d5e6f708192a3b4c5d6/download/original"},
    "pages": [],
    "is_closed": false,
    "verification_code": null,
    "verification_url": null,
    "created_at": "2026-10-10T13:42:23Z",
    "updated_at": "2026-10-10T13:42:23Z"
  },
  "assignment": {
    "id": "3b0c1d2e3f405162738495a6b7c8",
    "method": "virtual",
    "expires_at": "2026-12-31T23:59:59Z",
    "message": "Please review and sign",
    "signers": [
      {"id": "4c0d1e2f30415263748596a7b8c9", "full_name": "Ana Example", "email": "ana@example.com", "verification_method": "Email", "notification_methods": ["Email"], "step": 1, "notified": true, "completed": false},
      {"id": "6e0f102132435465768798a9bacb", "full_name": "Bruno Example", "email": "bruno@example.com", "verification_method": "Email", "notification_methods": ["Email"], "step": 1, "notified": true, "completed": false}
    ],
    "summary": {"signer_count": 2, "completed_count": 0}
  },
  "signer_ids": ["4c0d1e2f30415263748596a7b8c9", "6e0f102132435465768798a9bacb"]
}
```

`document` is the upload response, so its `status` and `pages` are from upload time; call
`assinafy_get_document` for current status and pages. A failure after upload names the retained `document_id`; continue with `assinafy_create_assignment`.
If the access token expires within `max_wait_secs` plus two minutes, nothing is uploaded
and the error says how many seconds remain.

### `assinafy_create_assignment`

API: `POST /v1/documents/{documentId}/assignments`, `GET /v1/documents/{documentId}` for collect geometry
With `estimate_only: true`, also uses `POST /v1/documents/{documentId}/assignments/estimate-cost`; see [cost previews](#cost-previews).

Required: `document_id`, `method`, `signers`
Optional: `entries`, `message`, `expires_at`, `copy_receivers`, `estimate_only`, `max_total_credits`

`method` is `virtual` (sign the whole document) or `collect` (sign placed fields; needs
`metadata_ready` and [entries](#collect-entries)). `signers` uses
[Signer in a request](#signer-in-a-request). `virtual` accepts `uploaded`,
`metadata_processing` and `metadata_ready`. See [copy recipients](#copy-recipients)
before using `copy_receivers`. `max_total_credits` caps the send at the
[previewed cost](#cost-previews). Inspect the document first; if it already
has an `assignment`, follow up instead.

`DigitalCertificate` signers require `method: "virtual"`. The tool rejects `collect`
before both cost estimation and assignment creation with the stable code
`digital_certificate_requires_virtual`, so no unusable invitation is sent or charged.

Request (signing order, WhatsApp and certificate):

```json
{
  "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "method": "virtual",
  "signers": [
    {"id": "4c0d1e2f30415263748596a7b8c9", "verification_method": "Email", "notification_methods": ["Email"], "step": 1},
    {"id": "6e0f102132435465768798a9bacb", "verification_method": "Whatsapp", "notification_methods": ["Whatsapp"], "step": 2},
    {"id": "7f10213243546576879809bacbdc", "verification_method": "DigitalCertificate", "notification_methods": ["Email"], "step": 3}
  ],
  "message": "Please sign in order",
  "expires_at": "2026-12-31T23:59:59Z"
}
```

Response: Assinafy's assignment, unchanged (abridged here). It also contains `items` and
`signing_urls`; signing URLs are sensitive, never show or use them.

```json
{
  "resource": "assignment",
  "id": "3b0c1d2e3f405162738495a6b7c8",
  "sender_email": "sender@example.com",
  "method": "virtual",
  "expires_at": "2026-12-31T23:59:59Z",
  "message": "Please sign in order",
  "signers": [
    {"id": "4c0d1e2f30415263748596a7b8c9", "full_name": "Ana Example", "email": "ana@example.com", "verification_method": "Email", "notification_methods": ["Email"], "step": 1, "notified": true, "completed": false},
    {"id": "6e0f102132435465768798a9bacb", "full_name": "Bruno Example", "email": "bruno@example.com", "whatsapp_phone_number": "+5511900000000", "verification_method": "Whatsapp", "notification_methods": ["Whatsapp"], "step": 2, "notified": false, "completed": false},
    {"id": "7f10213243546576879809bacbdc", "full_name": "Carla Example", "email": "carla@example.com", "verification_method": "DigitalCertificate", "notification_methods": ["Email"], "step": 3, "notified": false, "completed": false}
  ],
  "copy_receivers": [],
  "summary": {"signer_count": 3, "completed_count": 0}
}
```

Later steps are notified when the previous step completes.

### `assinafy_create_document_from_template`

API: `POST /v1/accounts/{accountId}/templates/{templateId}/documents`,
`GET /v1/accounts/{accountId}/templates/{templateId}` or `GET /v1/accounts/{accountId}/templates`,
`GET /v1/accounts/{accountId}/signers` and `POST /v1/accounts/{accountId}/signers` for inline contacts
With `estimate_only: true`, also uses `POST /v1/accounts/{accountId}/templates/{templateId}/documents/estimate-cost`; see [cost previews](#cost-previews).

Required: `template_id`, `signers`
Optional: `name`, `message`, `expires_at`, `tags`, `editor_fields`, `account_id`, `estimate_only`, `max_total_credits`

One `signers` entry per Signer role; CopyReceiver roles are optional. Editor roles
take no entry; their values come only from `editor_fields`.

| Field | Required | Values |
|---|:---:|---|
| `role_id` | yes | Role from `assinafy_list_templates` |
| `id` | one of | Existing signer ID |
| `full_name`, `email` | one of | New or reused contact (exact email match is reused) |
| `verification_method` | no | `Email`, `Whatsapp`, `DigitalCertificate`, `IdDocumentFaceMatchBasic` |
| `notification_methods` | no | At most one: `Email` or `Whatsapp` |
| `step` | no | Contiguous from 1; all Signer roles or none; ignored for CopyReceiver roles |

Inline `full_name` and `email` contacts are Email-only. Whatsapp notification or
verification, `DigitalCertificate` and `IdDocumentFaceMatchBasic` require an
existing signer `id` whose authorized contact data was prepared first. If one
Signer role sets `step`, all must; a certificate signer must be alone in its step.
CopyReceiver roles ignore verification, notification and step.

A template with placed signer fields uses a `collect` assignment and cannot use a
`DigitalCertificate` signer; editor fields alone allow certificate signing. The tool
reads the template's roles and fields before cost estimation or creation and returns
`digital_certificate_requires_virtual` without creating contacts or documents,
sending invitations or charging. Assinafy still checks role eligibility, so a later
failure can leave newly created contacts behind.

`editor_fields` is `[{field_id, value}]` with the placement's `field_id` and a string
value (validate first with `assinafy_validate_fields`). `tags` are tag names merged with
the template's defaults.

Request:

```json
{
  "template_id": "91324354657687980a1b2cdcedfe",
  "name": "NDA - Acme Ltda",
  "signers": [
    {"role_id": "a2435465768798091b2c3dedfe0f", "full_name": "Carla Example", "email": "carla@example.com"},
    {"role_id": "b3546576879809a12c3d4efe0f10", "id": "4c0d1e2f30415263748596a7b8c9", "verification_method": "Whatsapp", "notification_methods": ["Whatsapp"]}
  ],
  "editor_fields": [{"field_id": "c46576879809a1b23d4e5f0f1021", "value": "Acme Ltda"}],
  "tags": ["nda"],
  "message": "Please sign the NDA",
  "max_total_credits": 0.45
}
```

Response: the generated [Document](#document) with `template_id` set, initially
`uploaded` with no `assignment` while Assinafy processes it in the background. Poll
`assinafy_get_document` with bounded checks for the assignment; never create a
second assignment while processing is pending. A background failure leaves the
document `failed` without charging. Inspect the reason before starting over.

### `assinafy_review_signature_request`

API: `GET /v1/documents/{documentId}`, `GET /v1/accounts/{accountId}/signers/{signerId}`

Required: `document_id`, `method`, `signers`
Optional: `entries`, `message`, `expires_at`, `copy_receivers`, `max_total_credits`

The sending arguments of `assinafy_create_assignment`, without `estimate_only`; sends nothing.
`max_total_credits` is kept in the echoed `request` and applies when the card sends. MCP Apps hosts show a card whose
**Send** button rechecks the document and sends exactly the reviewed request.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "method": "virtual", "signers": [{"id": "4c0d1e2f30415263748596a7b8c9"}], "expires_at": "2026-12-31T23:59:59Z"}
```

Response text: `Ready to send Contrato de Servicos.pdf (virtual) to Ana Example <ana@example.com>. Expires 2026-12-31T23:59:59Z. Nothing has been sent: ...`

Response:

```json
{
  "view": "review",
  "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "name": "Contrato de Servicos.pdf",
  "status": "metadata_ready",
  "already_sent": false,
  "method": "virtual",
  "expires_at": "2026-12-31T23:59:59Z",
  "signers": [{"id": "4c0d1e2f30415263748596a7b8c9", "name": "Ana Example", "email": "ana@example.com"}],
  "request": {"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "method": "virtual", "signers": [{"id": "4c0d1e2f30415263748596a7b8c9"}], "expires_at": "2026-12-31T23:59:59Z"}
}
```

`verification` is shown only for signers whose request sets `verification_method`.
When `already_sent` is `true`, the document already has a request; do not send again.

### `assinafy_place_fields`

API: `GET /v1/documents/{documentId}`, `GET /v1/accounts/{accountId}/signers/{signerId}`,
`GET /v1/accounts/{accountId}/fields`

Required: `document_id`, `signers`
Optional: `message`, `expires_at`, `copy_receivers`, `max_total_credits`

`assinafy_create_assignment` arguments without `method`, `entries` and `estimate_only`; the document must be
`metadata_ready` with no assignment. MCP Apps hosts open a fullscreen editor that sends
with `method: "collect"`. Other clients get pages and field IDs to build
[entries](#collect-entries).

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "signers": [{"id": "4c0d1e2f30415263748596a7b8c9"}]}
```

Response text: `Contrato de Servicos.pdf has 1 pages ready for field placement. ... pages: 1 id 2a0b1c2d3e4f5061728394a5b6c7 1275x1651. Fields: Assinatura (signature, field_id 5d0e1f2031425364758697a8b9ca); ... Nothing has been sent.`

Response (one field shown):

```json
{
  "view": "place",
  "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "name": "Contrato de Servicos.pdf",
  "status": "metadata_ready",
  "pages": [{"id": "2a0b1c2d3e4f5061728394a5b6c7", "number": 1, "width": 1275, "height": 1651}],
  "signers": [{"id": "4c0d1e2f30415263748596a7b8c9", "name": "Ana Example", "email": "ana@example.com"}],
  "fields": [{"id": "5d0e1f2031425364758697a8b9ca", "name": "Assinatura", "type": "signature"}],
  "request": {"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "signers": [{"id": "4c0d1e2f30415263748596a7b8c9"}], "method": "collect"}
}
```

---

## Follow up

### `assinafy_resend_notification`

API: `PUT /v1/documents/{documentId}/assignments/{assignmentId}/signers/{signerId}/resend`
With `estimate_only: true`, also uses `POST /v1/documents/{documentId}/assignments/{assignmentId}/signers/{signerId}/estimate-resend-cost`; see [cost previews](#cost-previews).

Required: `document_id`, `assignment_id`, `signer_id`
Optional: `estimate_only`

Send once to an already notified, incomplete signer in the active step of an open
request before its deadline. A reminder can cost credits. A `400` may mean the
deadline passed or a reminder is in progress. Allow at least two minutes between
reminders. The workspace can remind a signer up to ten times in the 24 hours
from the first reminder, counting reminders across an envelope. Do not retry a refusal.
For `failed` history, inspect `error_code` and `error_message`. Resolve the cause
before a new authorized reminder. An `opened` event can come from a scanner.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "assignment_id": "3b0c1d2e3f405162738495a6b7c8", "signer_id": "4c0d1e2f30415263748596a7b8c9"}
```

Response (`is_sent` reports sending, not confirmed delivery or signing; inspect
notification history for `sent`, `delivered`, `opened` or `failed`):

```json
{"is_sent": true, "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "signer_id": "4c0d1e2f30415263748596a7b8c9"}
```

With `estimate_only: true`, no reminder is sent. The response uses reminder costs:

```json
{"cost_estimate":{"total":0,"breakdown":[{"code":"NotificationEmailResend","name":"Email Notification Resend","cost":0}],"credit_balance":20,"has_sufficient_credits":true}}
```

### `assinafy_set_assignment_expiration`

API: `PUT /v1/documents/{documentId}/assignments/{assignmentId}/reset-expiration`

Required: `document_id`, `assignment_id`, `expires_at`
Optional: none

`expires_at` is an ISO 8601 date or date-time at least one hour in the future, or
`null` to remove the deadline. A date alone means 23:59 UTC that day; a date-time
without an offset is UTC, while an explicit offset is honored. The latest deadline
is `2106-02-07T06:28:15Z`. Check that the request is still open.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "assignment_id": "3b0c1d2e3f405162738495a6b7c8", "expires_at": "2026-12-31T23:59:59Z"}
```

Response: the updated assignment (as in `assinafy_create_assignment`, omitting null or
empty optional fields) with the new `expires_at`, or `expires_at: null` after removal. No
reminder is sent.

---

## Contacts

Contact results include `language` when available. The signer chooses `pt-BR` or
`en` on Assinafy's signing page. A null value defaults email to Brazilian Portuguese.
An undeliverable new address can return `400 InvalidEmail`. Verify the address
with the user before changing it. Never send government IDs as contact inputs.

### `assinafy_list_signers`

API: `GET /v1/accounts/{accountId}/signers`

Required: none
Optional: `search`, `page`, `per_page`, `account_id`

Request:

```json
{"search": "ana@example.com"}
```

Response:

```json
{
  "data": [
    {"id": "4c0d1e2f30415263748596a7b8c9", "full_name": "Ana Example", "email": "ana@example.com", "whatsapp_phone_number": null, "government_id": null, "has_accepted_terms": false, "language": null}
  ],
  "meta": {"current_page": 1, "last_page": 1, "per_page": 20, "total": 1}
}
```

### `assinafy_get_signer`

API: `GET /v1/accounts/{accountId}/signers/{signerId}`

Required: `signer_id`
Optional: `account_id`

Request:

```json
{"signer_id": "4c0d1e2f30415263748596a7b8c9"}
```

Response:

```json
{"resource": "signer", "id": "4c0d1e2f30415263748596a7b8c9", "full_name": "Ana Example", "email": "ana@example.com", "whatsapp_phone_number": null, "government_id": null, "has_accepted_terms": false, "language": null}
```

### `assinafy_create_signer`

API: `POST /v1/accounts/{accountId}/signers`

Required: `full_name`
Optional: `email`, `whatsapp_phone_number`, `account_id`

Sends no invitation. Search first to avoid duplicate contacts; Assinafy may reject an
email that already exists in the workspace.
`whatsapp_phone_number` is E.164. The MCP does not accept a CPF or CNPJ; the account
saves it on the contact in Assinafy for certificate or biometric signing.

Request:

```json
{"full_name": "Bruno Example", "email": "bruno@example.com", "whatsapp_phone_number": "+5511900000000"}
```

Response:

```json
{"resource": "signer", "id": "6e0f102132435465768798a9bacb", "full_name": "Bruno Example", "email": "bruno@example.com", "whatsapp_phone_number": "+5511900000000", "government_id": null, "has_accepted_terms": false, "language": null}
```

### `assinafy_update_signer`

API: `PUT /v1/accounts/{accountId}/signers/{signerId}`

Required: `signer_id` and at least one of `full_name`, `email`, `whatsapp_phone_number`
Optional: `full_name`, `email`, `whatsapp_phone_number`, `account_id`

Only supplied fields change. Send `null` or an empty string to clear `email` or
`whatsapp_phone_number`; `full_name` cannot be cleared. A CPF/CNPJ is saved on the
contact in Assinafy, not through the MCP.
`email` and `whatsapp_phone_number` cannot change while that channel is verified on an
in-flight document (`400` naming the documents). Changing an unverified channel
invalidates earlier links and codes. The restriction can extend to another
unfinished document in the same envelope. Resend only when authorized.

Request:

```json
{"signer_id": "7f10213243546576879809bacbdc", "whatsapp_phone_number": "+5511911111111"}
```

Response:

```json
{"resource": "signer", "id": "7f10213243546576879809bacbdc", "full_name": "Carla Example", "email": "carla@example.com", "whatsapp_phone_number": "+5511911111111", "government_id": null, "has_accepted_terms": false, "language": null}
```

---

## Templates and fields

### `assinafy_list_templates`

API: `GET /v1/accounts/{accountId}/templates`

Required: none
Optional: `search`, `page`, `per_page`, `account_id`

Request:

```json
{"search": "NDA"}
```

Response:

```json
{
  "data": [
    {
      "id": "91324354657687980a1b2cdcedfe",
      "name": "NDA",
      "document_name": "nda.pdf",
      "status": "Ready",
      "pages": [
        {
          "id": "d576879809a1b2c34e5f60102132",
          "number": 1,
          "height": 1755,
          "width": 1240,
          "fields": [
            {
              "id": "e6879809a1b2c3d45f6071021324",
              "field_id": "5d0e1f2031425364758697a8b9ca",
              "role_id": "a2435465768798091b2c3dedfe0f",
              "label": "Assinatura",
              "display_settings": {"top": 562, "left": 386, "width": 421, "height": 46, "fontSize": 22, "fontFamily": "Arial", "backgroundColor": "#d7f4e0"}
            },
            {
              "id": "2c6ba128347aa789abee11001122",
              "field_id": "5d0e1f2031425364758697a8b9ca",
              "role_id": "b3546576879809a12c3d4efe0f10",
              "label": "Testemunha",
              "display_settings": {"top": 662, "left": 386, "width": 421, "height": 46, "fontSize": 22}
            },
            {
              "id": "3c6ba128347aa789abee11001122",
              "field_id": "c46576879809a1b23d4e5f0f1021",
              "role_id": "4c6ba128347aa789abee11001122",
              "label": "Empresa",
              "display_settings": {"top": 162, "left": 386, "width": 421, "height": 46, "fontSize": 22}
            }
          ]
        }
      ],
      "roles": [
        {"id": "a2435465768798091b2c3dedfe0f", "name": "Contratante", "assignment_type": "Signer"},
        {"id": "b3546576879809a12c3d4efe0f10", "name": "Testemunha", "assignment_type": "Signer"},
        {"id": "4c6ba128347aa789abee11001122", "name": "Empresa", "assignment_type": "Editor"}
      ],
      "created_at": "2026-10-02T21:03:39Z",
      "updated_at": "2026-10-02T21:10:08Z"
    }
  ]
}
```

Use a `Ready` template. Each `Signer` role needs an entry and, for a template with
signer fields, at least one placement. Use only an Editor placement's `field_id`
for `editor_fields`. Team membership can affect which templates are visible.

### `assinafy_get_template`

API: `GET /v1/accounts/{accountId}/templates/{templateId}` (compatibility lookup).
On `404` the server searches `GET /v1/accounts/{accountId}/templates` by ID across pages.

Required: `template_id`
Optional: `account_id`

Request:

```json
{"template_id": "91324354657687980a1b2cdcedfe"}
```

Response: one template object, as in `assinafy_list_templates`.

### `assinafy_list_fields`

API: `GET /v1/accounts/{accountId}/fields`

Required: none
Optional: `include_standard`, `include_inactive`, `account_id`

Request:

```json
{"include_standard": true}
```

Response:

```json
{
  "data": [
    {"id": "5d0e1f2031425364758697a8b9ca", "name": "Assinatura", "type": "signature", "regex": null, "is_pre_defined": true, "is_active": true, "is_required": true, "is_standard": true, "is_read_only": false, "is_visible": true},
    {"id": "f798a9bacbdcedfe0f1021324354", "name": "Data de Assinatura", "type": "signatureDate", "regex": null, "is_pre_defined": true, "is_active": true, "is_required": true, "is_standard": true, "is_read_only": true, "is_visible": true},
    {"id": "c46576879809a1b23d4e5f0f1021", "name": "Empresa", "type": "companyName", "regex": null, "is_pre_defined": true, "is_active": true, "is_required": false, "is_standard": false, "is_read_only": false, "is_visible": true}
  ]
}
```

### `assinafy_get_field`

API: `GET /v1/accounts/{accountId}/fields/{fieldId}`

Required: `field_id`
Optional: `account_id`

Request:

```json
{"field_id": "c46576879809a1b23d4e5f0f1021"}
```

Response: one field definition, as in `assinafy_list_fields`. For `type: "choice"`,
`choices` lists the allowed texts and `display` is `menu` or `radio`. Use the exact
text. Existing assignments retain the choices offered when they were created.

### `assinafy_validate_fields`

API: `POST /v1/accounts/{accountId}/fields/validate-multiple`

Required: `values`
Optional: `account_id`

`values` is `[{field_id, value}]`. Check every `success` before sending. A successful
tool call can contain invalid fields. Creates nothing. Preserve leading zeros as text.

Request:

```json
{"values": [{"field_id": "19bacbdcedfe0f10213243546576", "value": "ana@example.com"}, {"field_id": "cbfd35c76af098765432100098ab", "value": "not-an-email"}]}
```

Response:

```json
{
  "data": [
    {"field_id": "19bacbdcedfe0f10213243546576", "type": "email", "success": true, "error_message": ""},
    {"field_id": "cbfd35c76af098765432100098ab", "type": "email", "success": false, "error_message": "\"o valor de entrada\" não é um endereço de e-mail válido."}
  ]
}
```

---

## Download, verify, delete

### `assinafy_download_document`

API: `GET /v1/documents/{documentId}/download/{artifactName}`

Required: `document_id`
Optional: `artifact`

`artifact` is `original` (default), `certificated`, `certificate-page`, `pades` or
`bundle`. Download `certificated` only when the status is `certificated` and the
document's `artifacts` lists it. `bundle` is a ZIP with the original, certified PDF,
certificate page and `pades` when present. Binary limit 64 MiB.
Read the encoded file from `structuredContent`. The text response contains only a short summary.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "artifact": "certificated"}
```

Response:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "artifact": "certificated", "base64": "<BASE64_PDF>"}
```

### `assinafy_download_document_page`

API: `GET /v1/documents/{documentId}/pages/{pageId}/download`

Required: `document_id`, `page_id`
Optional: none

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "page_id": "2a0b1c2d3e4f5061728394a5b6c7"}
```

Response:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6", "page_id": "2a0b1c2d3e4f5061728394a5b6c7", "base64": "<BASE64_IMAGE>"}
```

### `assinafy_verify_document`

API: `GET /v1/documents/{documentSignatureHash}/verify` (public; no sign-in needed)

Required: `hash`
Optional: none

`hash` is the `verification_code` that `assinafy_get_document` returns after
certification, or the signature hash printed on the certificate page. Pass it
unchanged; never compute a hash of the PDF or pass a document ID.

Request:

```json
{"hash": "FE32EDDADE7CBDDCBB934E7402047450B0E59C02"}
```

Response (valid):

```json
{
  "id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "hash": "FE32EDDADE7CBDDCBB934E7402047450B0E59C02",
  "is_valid": true,
  "status": "certificated",
  "agreement_code": "550E8400-E29B-41D4-A716-446655440000",
  "page_count": "1",
  "signer_count": "2",
  "completed_count": 2,
  "completed_at": "2026-10-11T09:15:00Z",
  "certificated_at": "2026-10-11T09:15:04Z",
  "erased_at": null,
  "verified_at": "2026-10-12T10:00:00Z",
  "message": ""
}
```

Response (unknown or unsigned; always HTTP 200):

```json
{"id": null, "hash": "0000000000000000000000000000000000000000", "is_valid": false, "status": null, "agreement_code": null, "signer_count": null, "completed_count": null, "page_count": null, "completed_at": null, "certificated_at": null, "erased_at": null, "verified_at": "2026-10-10T13:41:52Z", "message": "Documento não assinado ou não encontrado."}
```

`completed_at` is the last signature time; `certificated_at` is the first certification
event time, or null if unavailable. `verified_at` is when this verification ran.
A non-null `erased_at` means retention removed the files and personal details.
Report `is_valid` and the erasure date together. Verification can still succeed.

### `assinafy_delete_document`

API: `DELETE /v1/documents/{documentId}`

Required: `document_id`
Optional: none

Only on the user's explicit request, and only in a deletable [status](#statuses).
Deleting in `pending_signature` or `pending_identity_review` first cancels the request
and notifies the signers and owner. Use Assinafy to cancel and keep the document.
An open envelope can prevent deletion even after removal from the envelope.
The REST guard `unassigned_only` is unavailable here. If deletion depends on that
condition, do not substitute a separate read and unconditional delete.

Request:

```json
{"document_id": "1f0a2b3c4d5e6f708192a3b4c5d6"}
```

Response text: `Document deleted successfully`

## Contract management

Use an existing document, or upload it once through the signing flow. The read tool
is available without a tracking plan. Writes need `documents:write` and a plan
with contract tracking. Both stay in the OAuth workspace. Contract terms are
independent of the signature deadline.

Read current terms before writing. Reuse their `updated_at`; renew also requires
the current `term`, even when an explicit new end date is provided. A `409` needs a
fresh read and review of the concurrent change. A timeout may follow a successful
write: inspect terms and document activities before continuing. Writes are not
automatically retried.

`set` changes only supplied terms; `external_references` replaces its entire list.
Null follows the API's clearing rules. For an existing record include
`terms.updated_at`; omit it for new terms or a first amendment link. To link a
signed instrument, set `parent_document_id`, `relation_type` (`amendment`,
`renewal`, `termination`) and the delta on its separate document. Assinafy applies
it after certification in signing order. On a pending amendment, null removes a
delta field; `parent_document_id: null` unlinks it. Use the link's own timestamp.
Inspect `apply_error` if it remains pending after certification.

Assinafy's hourly job uses Brasília dates for notice-period alerts, 45/30-day
expiry warnings, expiry and automatic renewal. Configure `notice_period_days`,
`auto_renew` and `renewal_term_months` only as authorized. Emails follow the
owner's or active creator's preferences; a tracking-plan lapse pauses this job.
`owner_id` is a known active workspace member, never a signer/contact ID.

Subscribe to `contract.activity` with a document ID when the host supports Events.
It delivers new upstream CLM activities, without replaying history, while the
client refreshes OAuth and the subscription. Root and amendment documents have
their own activities. The server persists pending delivery but no OAuth tokens;
restart needs a fresh client subscription refresh. Read current terms on an alert
and deduplicate deliveries. An event does not authorize renewal, termination or
an extra email. Use Assinafy's owner emails for reminders independent of the MCP
client.

### `assinafy_browse_contracts`

API: `GET /v1/accounts/{accountId}/contracts`, `GET /v1/accounts/{accountId}/documents/{documentId}/contract`, `GET /v1/accounts/{accountId}/documents/{documentId}/contract/related`
Required: `action`
Optional: `account_id`, `counterparty`, `document_id`, `end_date_from`, `end_date_to`, `ending_within_days`, `expand`, `external_id`, `external_system`, `page`, `per_page`, `search`, `sort`, `status`

`list` accepts filters and pagination. `status` is comma-separated;
`ending_within_days: 0` is today and 30 includes both boundary days. Use
`status: active` to restrict to contracts still in force and `expand: document`
for document names. `get` and `related` require `document_id` and reject list
filters. `get` returns that record or amendment; `related` returns its root and
family. The app can filter, page, inspect and send a proposed change to chat for
review. Opening the browser performs no write. List items and nested amendments
omit `resource`. Single records identify `document_contract` or `document_contract_amendment`.
When `get` or `related` returns `404`, verify the document and workspace before assuming
there are no terms. Never create terms solely because a read failed.

Request:

```json
{"action":"list","status":"active","ending_within_days":30,"sort":"end_date"}
```

Response:

```json
{
  "view": "contracts",
  "request": {
    "action": "list",
    "status": "active",
    "ending_within_days": 30,
    "sort": "end_date"
  },
  "result": {
    "data": [
      {
        "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
        "status": "active",
        "counterparty_name": "Example Company",
        "value": 1200.5,
        "currency": "BRL",
        "start_date": "2026-10-01",
        "end_date": "2026-11-20",
        "auto_renew": false,
        "renewal_term_months": 12,
        "notice_period_days": 15,
        "counterparty_taxpayer_id": null,
        "term": 1,
        "owner_id": null,
        "metadata": null,
        "external_references": [],
        "created_at": "2026-10-28T12:00:00Z",
        "updated_at": "2026-10-28T12:00:00Z"
      }
    ],
    "meta": {
      "current_page": 1,
      "last_page": 1,
      "per_page": 20,
      "total": 1
    }
  }
}
```

### `assinafy_update_contract`

API: `PUT /v1/accounts/{accountId}/documents/{documentId}/contract`, `POST /v1/accounts/{accountId}/documents/{documentId}/contract/renew`, `POST /v1/accounts/{accountId}/documents/{documentId}/contract/terminate`
Required: `action`
Optional: `account_id`, `document_id`, `end_date`, `reason`, `term`, `terms`, `updated_at`, `value`

Each action additionally requires `document_id`. `set` requires a nonempty `terms`
object, `renew` requires `term` and `updated_at`, and `terminate` requires
`updated_at`. The schema rejects fields belonging to another action. `renew`
accepts an optional later `end_date` and `value`. Without a date, renewal uses
`renewal_term_months` or 12 months by default. It can reopen an expired contract.
Do not renew a terminated contract. The API refuses it with `400`.
`terminate` accepts an optional `reason`.
These writes can trigger Assinafy lifecycle emails and webhooks. Termination
closes contract tracking; it does not cancel the signature assignment.

Request:

```json
{"action":"renew","document_id":"1f0a2b3c4d5e6f708192a3b4c5d6","term":1,"updated_at":"2026-10-28T12:00:00Z"}
```

Response:

```json
{
  "resource": "document_contract",
  "document_id": "1f0a2b3c4d5e6f708192a3b4c5d6",
  "status": "active",
  "counterparty_name": "Example Company",
  "value": 1200.5,
  "currency": "BRL",
  "start_date": "2026-10-01",
  "end_date": "2027-11-20",
  "auto_renew": false,
  "renewal_term_months": 12,
  "notice_period_days": 15,
  "counterparty_taxpayer_id": null,
  "term": 2,
  "owner_id": null,
  "metadata": null,
  "external_references": [],
  "created_at": "2026-10-28T12:00:00Z",
  "updated_at": "2026-10-28T12:01:00Z"
}
```
