---
name: signing
description: Send, track, remind, download and verify Assinafy e-signatures through the Assinafy MCP tools. Use when the user wants a PDF or saved template signed, asks who has signed, wants a reminder sent, needs a signed (certificated) copy, wants a signed document verified, or manages Assinafy signer contacts, including cost previews, Email, WhatsApp, biometric ID and liveness, and ICP-Brasil digital certificate (A1/A3) signing. Also use for Assinafy contract terms, amendments, renewals and lifecycle reminders (gestão de contratos, aditivos, renovação and vencimento).
---

# Assinafy signing and contract flow

The Assinafy connector exposes 29 tools. Signing tools keep their individual operations; two CLM tools
group fixed read and write actions separately. Full request and response
payloads for every tool are in [references/tools.md](references/tools.md); read the
relevant section before building a non-trivial call.

## Connection

- One OAuth connection authorizes one Assinafy workspace. If a workspace tool returns
  `401` or the server needs authentication, ask the user to connect or re-authenticate
  Assinafy in their client's MCP or connector settings. Never ask for,
  accept or pass API keys, tokens or `account_id` overrides; the workspace comes from
  the grant.
- `assinafy_verify_document` is public and works before sign-in.
- For `403 insufficient_scope`, reconnect and approve the missing scopes. For
  `MfaSetupRequired`, complete MFA setup in Assinafy. For `InactiveWorkspaceMember`,
  contact a workspace owner.

## Pick the flow

| User intent | Calls, in order |
|---|---|
| Send a new PDF to up to 10 people by email | `assinafy_send_pdf_for_signature` |
| Upload now, send later | `assinafy_upload_document` (optionally `assinafy_rename_document`) → later `assinafy_create_assignment` |
| Signing order, WhatsApp, biometric or certificate signers | `assinafy_upload_document` (new PDF) → `assinafy_list_signers` / `assinafy_create_signer` → `assinafy_create_assignment` |
| Send a signed copy to another contact | Use a template with a CopyReceiver role or set up [copy recipients](references/tools.md#copy-recipients) in Assinafy |
| Preview signing or reminder costs | Set `estimate_only: true` on the matching PDF, assignment, template or reminder tool; [cost preview rules](references/tools.md#cost-previews) |
| Let the user review before sending | `assinafy_review_signature_request` → send only after the user confirms |
| Place signature/initials/date/input fields on pages | `assinafy_place_fields`, or `assinafy_create_assignment` with `method: "collect"` and `entries` |
| Use a saved template | `assinafy_list_templates` → `assinafy_get_template` → `assinafy_list_fields` / `assinafy_validate_fields` → `assinafy_create_document_from_template` |
| "Has everyone signed?" | `assinafy_list_documents` → `assinafy_get_document`, or `assinafy_show_document` |
| "Tell me when it's signed" | Check the status on request. Use document events only when available. Never poll or promise a future notification without a subscription. |
| Remind a signer | `assinafy_get_document` (open request before its deadline, signer pending and notified in the active step) → `assinafy_resend_notification` |
| Find contracts or review upcoming renewals | `assinafy_browse_contracts`; read [contract management](references/tools.md#contract-management) |
| Set terms, link an amendment, renew or terminate | Read with `assinafy_browse_contracts`, then an authorized `assinafy_update_contract`; retain conflict guards |
| Watch contract notices or lifecycle changes | Subscribe to `contract.activity` when Events are available; Assinafy owns scheduled owner emails |
| Change or remove the deadline | `assinafy_set_assignment_expiration` |
| Signed copy | `assinafy_get_document` (status `certificated`, artifact present) → `assinafy_download_document` with `artifact: "certificated"` |
| Verify a signed document | `assinafy_verify_document` with the document's `verification_code` or printed signature hash, unchanged |
| Delete a document | `assinafy_get_document` → `assinafy_delete_document`, only on explicit request |

## Verification and notification channels

Set per signer in `assinafy_create_assignment`, `assinafy_create_document_from_template`,
`assinafy_review_signature_request` and `assinafy_place_fields`:

| `verification_method` | Requirements |
|---|---|
| `Email` (default) | Email address and Email notification |
| `Whatsapp` | `whatsapp_phone_number` (E.164), WhatsApp notification and paid plan |
| `DigitalCertificate` | `method: "virtual"`, ICP-Brasil A1/A3, matching CPF/CNPJ, separate signing step and Digital Certificate feature |
| `IdDocumentFaceMatchBasic` | Valid CPF, ID Document + Face Match feature, ID photos and liveness on Assinafy's signing page |

Use the API's cost preview for plan-specific costs, balances and blocking reasons;
null balances mean unlimited. Reminder previews use `total` and
`has_sufficient_credits`; signature previews use `total_credits` and
`has_sufficient_resources`. Estimates reserve no credits. A PDF preview uploads
and retains its document. Reuse that ID
with `assinafy_create_assignment` to send. Other previews create no records or
messages. `estimate_only` is not accepted by review or placement cards. After a
signature preview, pass its `total_credits` as `max_total_credits` on the send (cards too).
`409 CreditCeilingExceeded` means the price rose and nothing was charged: preview
again and ask before raising the cap.

Each signer takes exactly one compatible notification channel: Email verification
uses Email, Whatsapp uses Whatsapp, and certificate/biometric verification accepts
either. Omitted settings are inferred. The common PDF tool always uses Email;
other methods use the assignment or template flow.

For a ready template, give one entry per Signer role and include requested CopyReceiver
roles with a working email. Fill Editor roles only through `editor_fields`. Validate
each value, choosing exact `choices` for a `choice` field. Stop on any failed result. An inline
`full_name` and `email` contact is Email-only. WhatsApp, certificate and biometric
signing require an existing signer `id`; create or update the authorized contact
first. Signer-role steps are all-or-none and contiguous from 1, with a certificate
signer alone in its step. A template send returns the document as `uploaded` without
an assignment; check `assinafy_get_document` later and never assign it again.

Direct assignments and their cards can omit `copy_receivers` even on success.
When copies are required, stop before sending unless a suitable template is available.
Check the resulting assignment for every intended recipient. Report omissions without
resending or adding a signer.

`DigitalCertificate` requires a virtual assignment. Refuse
`assinafy_create_assignment` with any other `method`. Before
`assinafy_create_document_from_template`, inspect the selected template; placed
signer fields make it `collect`, so refuse a certificate signer (editor fields alone
are fine). Both tools reject their
cost-preview and send paths before writing or charging with the stable code
`digital_certificate_requires_virtual`.

Read the contact's `government_id` before certificate or biometric requests. If
missing, ask the user to save the CPF/CNPJ on the contact in Assinafy; the MCP does
not accept it, so never ask for one in chat. Biometrics requires a valid CPF; a
certificate requires the matching person's e-CPF or company's e-CNPJ. The human
completes certificate signing, ID photos and liveness on Assinafy's signing page;
never request or pass biometric data. Report a plan feature refusal instead of
repeating the call.

For a requested deadline, `assinafy_set_assignment_expiration` accepts an ISO 8601
date or date-time at least one hour ahead; a date means 23:59 UTC and a date-time
without an offset is UTC. Send `expires_at: null` only when the user asks to remove
the deadline. Likewise, clear a contact's email or WhatsApp number with `null` or
an empty string only when explicitly requested.

## Document status

`uploading` → `uploaded` → `metadata_processing` → `metadata_ready` →
`pending_signature` → `certificating` → `certificated`. Other states include `expired`,
`rejected_by_signer`, `rejected_by_user` and `failed`.

- `identity_verification_status: InReview` requires the account to review identity
  in Assinafy. Once all signers finish, that document waits at
  `pending_identity_review` until approval. Rejection cancels the document and
  notifies signers and copy recipients. Report the state and next step.
- All signatures can be in while status is still `pending_signature`, `certificating`
  or `pending_identity_review`. Download the signed PDF only at
  `certificated` with the `certificated` artifact listed.
- Deletion is allowed in `metadata_ready`, `expired`, `rejected_by_signer`, `rejected_by_user`,
  `failed`, `pending_signature` and `pending_identity_review`. In the last two states it
  cancels first and notifies signers and the owner. For cancellation alone, use Assinafy.
  The plugin cannot guarantee deletion only if unassigned. Never substitute a plain delete.
- `collect` needs `metadata_ready`. `virtual` also accepts `uploaded` and `metadata_processing`.
- An erased document can still verify. Report `erased_at` and explain the files are gone.
  Use the `pades` artifact when the user needs the original ICP-Brasil signatures.

## Rules

1. An explicit instruction to send, remind, change contract terms, renew, terminate or delete authorizes that action for the
   named recipients; do not ask again. Ask only when a recipient, template role or
   document match is missing or ambiguous.
2. Resolve names to IDs with the list and get tools and reuse IDs across turns. Do not ask the
   user for technical identifiers, and keep IDs and base64 out of replies.
   Follow returned pagination metadata; the API caps ordinary lists at 50 records.
3. Inspect before writing: never upload a document that already has an ID, never create
   a second assignment for a document that has one, and confirm a signer is pending
   before a reminder. Each invitation and reminder can consume credits.
   A reminder preview checks cost only. Wait at least two minutes between reminders.
   Check `notification_history`. Report `failed` with the reason, `sent` or `is_sent`
   as sent only, `delivered` as delivered and `opened` as a possible automated open.
4. Writes are not retried automatically and composite calls are not transactional. When
   a PDF send error names a retained `document_id`, inspect it and continue with
   `assinafy_create_assignment` only if it still needs an assignment. For a template,
   check the background result. Never create a second assignment or upload again.
5. For `file_base64`, encode the original PDF bytes (up to 25 MiB before encoding).
   Preserve the file exactly. If the client cannot send the file in one call, ask
   the user to upload it in Assinafy and continue with that document. For downloads,
   decode the file from `structuredContent` and provide it as an attachment when
   supported. Otherwise direct the user to the document in Assinafy. Never paste
   encoded files into the conversation.
6. You cannot sign, accept terms or enter verification codes for anyone. Signing links
   and codes in results are sensitive; never expose them, and use a document's
   `verification_code` only with `assinafy_verify_document`. Never disclose government IDs.
7. For approvals, automatic reminders, signing capacities, handoff, envelopes,
   template authoring, webhook configuration or account administration, use Assinafy.
   Never silently drop a requested condition or pass an unsupported REST option.

## Contract lifecycle

Read [contract management](references/tools.md#contract-management) before a CLM
write. Reuse the current `updated_at` and, for renewals, `term`. Never renew
terminated contracts. Expired contracts can be renewed. A conflict requires
a fresh read and review; a timeout requires inspecting current terms and activities.
For a signed amendment, set the delta on a separate document linked to the parent
and let Assinafy apply it after certification. Contract dates differ from signing
deadlines. Assinafy schedules owner notices and auto-renewal; Events report actual
activities while the client keeps its subscription refreshed. Read current terms
before acting on an alert, which grants no permission for another write or email.
