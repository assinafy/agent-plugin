# Assinafy tool guide

The [payload reference](tool-payloads.json) matches MCP server v3.7.3. Look up each
tool by name for its input schema and paired request and response examples. Match
additional examples by position. Cost previews have their own example pairs.
Read structured results from `structuredContent`. Deletion returns text only.

Use the workspace selected at sign-in. If access expires, reconnect. For a missing
scope, request the permission through OAuth. A plan restriction, inactive membership
or missing MFA setup needs action in Assinafy. Respect any retry time. If a write
times out, inspect the current record and its activities before taking another action.

## Find a document

### `assinafy_list_documents`

Search by document name or signer. Narrow the results by status or signing method.
Pages start at one. The usual page size is 20 and the API caps it at 50. Follow the
returned pagination metadata and ask the user to resolve ambiguous matches.

### `assinafy_get_document`

Read the assignment, current step, signer states and available files. If the
document already has an assignment, follow its progress. Never send it again.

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

### `assinafy_show_document`

Use the viewer to inspect pages and progress. Confirm the selected document with
the user if more than one matches. Keep private links and codes out of chat.

## Prepare contacts

### `assinafy_list_signers`

Search before creating a contact. Match the address or phone number exactly.
A shared name alone is insufficient to choose a recipient.

### `assinafy_get_signer`

Check the contact details needed for the selected channel. For a certificate,
check for a matching CPF or CNPJ in Assinafy. Biometric verification requires a
valid CPF. Never request or disclose government IDs or identity evidence in chat.

### `assinafy_create_signer`

Use the authorized full name and contact details. Supply international phone
numbers in E.164 format. Creating a contact sends no invitation.

### `assinafy_update_signer`

Change only the requested fields. Clear an email or WhatsApp number with null
or an empty string only on explicit request. The full name cannot be cleared.

## Cost previews

Enable `estimate_only` for a PDF, assignment, template or reminder. The PDF
preview retains the uploaded document. Reuse its ID for the assignment. Other
previews create no records. No preview sends messages or reserves credits.

For signatures, check `has_sufficient_resources`, `blocking_reason` and
`total_credits`. A null balance means unlimited. A reminder uses `total` and
`has_sufficient_credits` and consumes no document. It can still fail on time limits.

Carry the approved signature cost into `max_total_credits` on the send or card.
Zero allows only a free send. On `CreditCeilingExceeded`, get a new estimate and
ask before increasing the ceiling. Check the background result of template sends.

## Request signatures

### `assinafy_upload_document`

Upload the original PDF once, without inviting anyone. The maximum is 25 MiB
and 2,000 pages. Retain the document ID for the next step.

### `assinafy_rename_document`

Check the document and change its name before assigning it. Reuse its ID.

### `assinafy_send_pdf_for_signature`

Use for a new PDF with up to ten distinct email recipients and whole-document
signatures. The tool finds or creates contacts by email. Processing waits up to
30 seconds by default, configurable from one to 600 seconds. If the result reports
a retained document, inspect it and continue from there.

### `assinafy_create_assignment`

Use `virtual` to sign a whole document once uploaded. For `collect`, wait for
`metadata_ready` and group placements by page. Give each signer a field. Check
every rectangle against the page dimensions in pixels from the top left.

Choose exactly one channel per signer. Email and WhatsApp verification each
require the corresponding channel. Certificates and biometric checks allow
either. Omitted channels are inferred. Steps start at one, with no gaps. Set
them for everyone or omit them for everyone. Signers in one step sign in parallel.

A certificate signer needs a separate step and a virtual assignment. Signers
complete certificate signing, ID photos and liveness in Assinafy. If identity
review is pending, the account must decide in Assinafy before certification.

### Copy recipients

For required copies, use an optional `CopyReceiver` template role with a valid
email or arrange copies in Assinafy. Direct assignments and cards can omit copy
recipients. Check every recipient after sending. Report omissions without sending
again or turning a copy recipient into a signer.

### `assinafy_review_signature_request`

Present the proposed request for review. Keep the approved credit ceiling.
After the user acts, read the document to confirm whether it was sent.

### `assinafy_place_fields`

Use the placement editor for an unassigned document with ready pages. Review
and placement cards accept sending arguments only. Estimate separately.

## Templates and fields

### `assinafy_list_templates`

Find a `Ready` template visible to the workspace member. Team access can
affect visibility. Confirm the intended template before filling it.

### `assinafy_get_template`

Inspect roles and placements. If the direct lookup returns 404, the connector
searches the paginated list by ID. A missing template may be inaccessible.

### `assinafy_list_fields`

Include standard fields for signatures, initials and signing dates. Use the
returned identifiers when preparing placements.

### `assinafy_get_field`

Inspect type, format and allowed choices. Use an exact listed value for a choice.

### `assinafy_validate_fields`

Check each result before proceeding. Resolve every failed field with the user.

### `assinafy_create_document_from_template`

Preview with the template and signer role IDs. To send, fill each signer role
once. Inline contacts support email only. Use existing contacts for other methods.
Fill editor placements through `editor_fields`. Placed signer fields rule out
certificate signing. Editor fields alone do not.

The document initially returns as `uploaded`. Assinafy adds the assignment in
the background. Check for the assignment or failure before reporting success.

## Follow up

### `assinafy_list_document_activities`

Read the timeline, newest first by default. Email delivery and opens appear in
the signer's notification history on the document.

### `assinafy_list_whatsapp_notifications`

Inspect rendered messages for the assignment. Check notification history for
delivery. Report sent and delivered separately. An automated scan can register
an open. Inspect the reason for any failure before another authorized attempt.

### `assinafy_resend_notification`

Only remind a notified, incomplete signer in the active step before expiry.
Wait at least two minutes between reminders. The limit is ten per signer in
the 24 hours from the first reminder, including reminders across an envelope.

### `assinafy_set_assignment_expiration`

Use an ISO 8601 date or date-time at least one hour ahead. A date ends at
23:59 UTC. Times without an offset use UTC. The latest permitted deadline is
7 February 2106 at 06:28:15 UTC. Use null only to remove a deadline on request.

## Files and verification

### `assinafy_download_document`

Use a listed artifact. Retrieve the certified PDF only at `certificated`.
Choose `pades` for original digital signatures. The download limit is 64 MiB.
Provide files as attachments when supported and keep encoded data out of chat.

### `assinafy_download_document_page`

Choose a page ID from the document to inspect the rendered page and its dimensions.

### `assinafy_verify_document`

Use the verification code or printed signature hash unchanged. Public verification
works before sign-in. Report file erasure separately from validity.

### `assinafy_delete_document`

Require explicit authorization and check the [status](#statuses). Deletion during
signing or identity review cancels first and notifies signers and the owner. An
open envelope can prevent deletion. Use Assinafy to cancel while keeping the file.
If deletion depends on remaining unassigned, stop. The tool lacks that safeguard.

## Contract management

### `assinafy_browse_contracts`

Use `list` to filter and page through contracts. The end-date window includes
both boundary days. Zero means today. Use `get` for one document and `related`
for its family. Check the workspace and document on a missing result. A failed
read never establishes that terms are absent.

### `assinafy_update_contract`

Writes require contract tracking and document write access. Read current terms
before each authorized change. Use the current `updated_at` for existing terms.
On a conflict, read again and review the change. After a timeout, inspect terms
and activities before continuing. Contract dates are separate from signing deadlines.

- `set` changes supplied terms only. External references replace the whole list.
  Omit the timestamp for new terms or the first link to a parent.
- For a signed amendment, renewal or termination, link a separate document to
  its parent with the relation and changed terms. Assinafy applies certified
  changes in signing order. Check `apply_error` for a pending change. Use the
  link's timestamp to edit it. Null clears a pending change to a field. A null
  parent unlinks the amendment.
- `renew` needs the current term even with a new end date. The renewal period
  defaults to 12 months when unconfigured. Expired contracts can reopen.
  Terminated contracts cannot be renewed.
- `terminate` closes tracking and accepts an optional reason. Signing continues
  independently. Changes can trigger owner emails and webhooks.

The owner must be an active workspace member. Assinafy checks Brasília dates
hourly for notice periods, expiry warnings, expiration and automatic renewal.
Tracking pauses if the plan lapses. Owner emails follow account preferences.

Events deliver new `contract.activity` records while the client refreshes its
authorization and subscription. Root and amendment histories are separate.
Deduplicate events and read current terms before acting. An alert grants no
permission to renew, terminate or send another email.
