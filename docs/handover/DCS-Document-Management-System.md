# DCS Document Management System: Handover Document

Written: 2026-12-31. Audience: team lead.
Source: code, git history, `README.md`, `docs/`, project memory notes, and the DCS Leads Manager code.
The app was not run. No server was checked. `.env` files were not opened.

---

## Start here (first day)

1. **Do not start new work in this repository.** The features now live in DCS Leads Manager. Read `DCS-Leads-Manager.md` first.
2. For a document or NDA problem, look in Leads Manager: `packages/api/src/modules/docs/` and `packages/web/src/features/docs/`.
3. Read section 1 here to see what is not verified (old server, data copy).
4. Keep the old database, files and encryption key until those points are confirmed.
5. Run this old app only as a reference (section 14).

## How this connects to the other projects

| Project | Connection | Where to look |
|---|---|---|
| DCS Leads Manager | This app was merged into it under `modules/docs` (commit `dfb3926`). Before the merge, Leads Manager called this app over `/integrations/*` with `X-Integration-Key`. The merged version does not need that | Section 1 |
| LeadRadar | No direct connection found. LeadRadar sends leads to Leads Manager only | `LeadRadar.md` |

## 1. Current status (read this first)

**The features of this app were merged into DCS Leads Manager on 2026-11-23. New work happens there. This standalone repository has had no feature commit since that day.**

| Evidence | Detail |
|---|---|
| Merge commit | `dfb3926`, 2026-11-23 13:55 IST, "feat(docs): merge Document Management System into Leads Manager (#117)" in DCS Leads Manager. It is in the `develop` and `main` branches there |
| Last standalone work | `b90c18d`, 2026-11-23 10:54 IST, about 3 hours before the merge, on branch `feature/doc-portal` |
| Later commits here | Only automatic Dependabot dependency updates, on separate branches |
| New home of the code | API: `packages/api/src/modules/docs/`. Web: `packages/web/src/features/docs/`. Tables: the same ideas with the prefix `docs_` |
| Code comment in Leads | `modules/nda/nda.service.ts`: the Document Management System is "merged natively into Leads Manager" |
| Development after the merge | Continued in Leads: for example Zoho e-signature, NDA folder, bucket storage, two-step sign-in, document search (latest change to the docs module seen: 2026-12-25) |

**Not verified:**

- Whether the old standalone app is still running on its server or domain.
- Whether data was copied from the old database into the Leads database on the live server. I found no record of such a copy.
- Which Leads version is deployed now.

**Recommendation:** treat this repository as a frozen reference. Before shutting the old server down, confirm the two points above (old server, data copy) and keep a database and file backup plus the old encryption key.

### 1.1 What did not move as it was

| Standalone part | In Leads Manager |
|---|---|
| Own users, roles, sessions, Google login | Replaced by the Leads login and Leads roles. The docs module maps the Leads role to document permissions (`docPermissionsForRole`) |
| Server-to-server routes `/integrations/*` with `X-Integration-Key` | Not needed: Send NDA now works inside one app |
| Hash-chained `audit_logs` | Leads has its own audit log. A `docs_audit_history` table also exists |
| Tables | Renamed with `docs_` prefix |

`docs/MERGE_PLAN.md` in Leads (git-ignored draft) planned the **opposite direction** (move Leads into this app, in 10 gated phases). The commit that was made moved this app into Leads. So that plan is outdated.

---

## 2. What the app is

A private web app to store and send confidential legal and business documents: NDAs, mandates, engagement agreements, teasers, and other types that an admin creates.

| User | What they do |
|---|---|
| Company staff (company email domain) | Upload, organise, send documents, handle client comments |
| Admins | Manage users, document types, tags, signatures, read audit log |
| External clients | Open a secure link without an account, read the PDF, fill fields, comment or suggest changes |
| Leads Manager app (before the merge) | Asked this app to open a send screen, and read back what was sent |

## 3. Roles and permissions

Four roles: `SUPER_ADMIN`, `ADMIN`, `SENDER`, `VIEWER`. A user can have more than one role. Every protected route declares one permission. Deny is the default.

| Permission | SUPER_ADMIN | ADMIN | SENDER | VIEWER |
|---|---|---|---|---|
| `users:read` | yes | yes | - | - |
| `users:manage` | yes | yes | - | - |
| `users:roles` | yes | - | - | - |
| `doc_types:read` | yes | yes | yes | yes |
| `doc_types:manage` | yes | yes | - | - |
| `documents:read` | yes | yes | yes | yes |
| `documents:manage` | yes | yes | - | - |
| `documents:archive` | yes | - | - | - |
| `documents:legal_hold` | yes | - | - | - |
| `documents:review` | yes | yes | - | - |
| `signatures:manage` | yes | yes | - | - |
| `versions:create` | yes | yes | - | - |
| `versions:restore` | yes | yes | - | - |
| `versions:download` | yes | yes | yes | - |
| `email:send` | yes | yes | yes | - |
| `email:send_external` | yes | yes | yes | - |
| `email:read_own` | yes | yes | yes | - |
| `email:read_all` | yes | yes | - | - |
| `email:connect` | yes | yes | yes | - |
| `templates:read` | yes | yes | yes | - |
| `templates:manage` | yes | yes | - | - |
| `audit:read` | yes | yes | - | - |
| `audit:export` | yes | - | - | - |
| `reports:read` | yes | yes | - | - |

Extra rule per document (access rules): a `DENY` rule always wins. If an `ALLOW` rule exists, only the named users or roles pass. `SUPER_ADMIN` always passes. A blocked user gets "not found".

## 4. Features and how they work

### 4.1 Sign-in and users
- Email + password. Passwords are hashed with bcrypt. Lockout after wrong attempts.
- Google Workspace sign-in (added 2026-11-13). Optional. Normally invite-only. Since 2026-11-14 an auto-create option exists (`AUTH_GOOGLE_AUTO_PROVISION`), off by default.
- Short access token in browser memory, rotating refresh token in an httpOnly cookie. Reuse of an old refresh token ends the whole session family. Users can list and end sessions.
- Admins create users, set roles, reset passwords, deactivate. Users are never hard-deleted.

### 4.2 Document types and metadata
- Admins create types and their fields in the screen, without new code. Fields have a type, required flag, options, order.
- A type can also define "review fields": blanks that the client fills in on the review page.
- A helper script creates the two types `nda` and `teaser` (`seed:integration-types`).

### 4.3 Documents and versions
- Upload PDF files. Many files can be uploaded at once, each with its own name.
- Each new file is a new version. Old versions are not edited. "Restore" copies an old version into a new one.
- Search, filter by type or tag, move a document to another type.
- Archive and legal hold. **Delete does not remove data**: it sets the document to archived and inactive. A document on legal hold cannot be deleted.

### 4.4 File safety pipeline
1. File goes into quarantine, encrypted.
2. Background job scans it with ClamAV (if switched on) and checks the PDF for active content.
3. Only a clean file is moved to the clean area and can be used.
4. If the scanner is down, the job retries and the file stays `PENDING` (closed on failure).
5. On every read the SHA-256 checksum is checked.

### 4.5 Email sending
- Each employee connects their own Gmail. Only the `gmail.send` permission is asked.
- Templates with placeholders, preview, then send. A background job sends.
- A unique key per send stops double sending. If the result is not known, the status is `UNKNOWN`. It is never retried automatically; a person checks the Sent folder and records the result.
- Sent history is kept.

### 4.6 Client review (share links)
1. Staff email a secret link. It expires. No client account.
2. Client reads the PDF, leaves comments, suggests changes, or fills the named fields. Limit: 100 comments per link.
3. Staff accept or dismiss each item. Staff may change the wording before accepting.
4. When all items are answered and changes are accepted, the app writes them into a new version.
5. If the document has a **Word template** (`.docx` with `{{blanks}}`, added 2026-11-23), the app fills the Word file and makes a new PDF, so font and layout stay correct. Without a template it paints a white box over the old PDF text and writes the new text.
6. A saved signature image can be stamped on the PDF. It goes on last. This is an image stamp, **not** a legal e-signature.
7. Staff can send the final copy back, or email a one-off modified PDF that is not saved as a version.

Optional: open the PDF in a self-hosted Stirling-PDF editor. There is no automatic return; staff download and upload again.

### 4.7 Other screens
Dashboard and reports, audit log viewer with chain check, tags, account settings, command palette, keyboard shortcuts, dark/light theme.

## 5. Architecture

One application, split into modules ("modular monolith"), npm workspaces.

```
Browser (React) -> Nginx (TLS) -> API (Express, Node, TypeScript) -> PostgreSQL
                                     |-> encrypted files (local disk, or OCI/S3)
                                     |-> ClamAV        (virus scan, optional in dev)
                                     |-> Gmail API     (send mail)
                                     |-> Google login  (optional)
                                     |-> Stirling-PDF / LibreOffice (optional)
```

| Package | Content |
|---|---|
| `packages/shared` | Types, Zod validation, permissions, password rules |
| `packages/api` | Express API, Prisma, background job runner |
| `packages/web` | React 18, Vite, Tailwind 4, Radix, react-router |

API modules: `audit`, `document-types`, `documents`, `email`, `file-security`, `identity`, `integrations`, `jobs`, `reports`, `review`, `storage`, `tags`, `users`. Outside services sit behind "provider" folders, so they can be swapped.

## 6. Key decisions

Design decisions are in `docs/architecture/13_ADRS.md`. They are marked "Proposed until the team lead approves"; I found no record of approval.

| Decision | Reason | Date |
|---|---|---|
| Separate app, not a module inside Leads Manager (ADR-001) | Keep confidential documents away from the sales tool; smaller damage if one app is attacked | Design, early 2026-11. **Reversed 2026-11-23 by the merge.** The reason for the reversal is not written down |
| Modular monolith (ADR-002) | One deploy, little operations work | Design |
| Password + JWT first, Google later (ADR-003, revised by owner) | Start simple; Google added behind a provider interface | Google built 2026-11-13 |
| Short access token + rotating refresh (ADR-004) | Safer than a long token; pattern already proven in Leads | Design |
| Roles fixed in code + per-document rules (ADR-005) | Less to attack than editable permission tables | Design |
| Document types defined by admins, values stored as JSON (ADR-006) | New types need no deploy | Design |
| App-level AES-256-GCM encryption, one key per file (ADR-007) | Disk or cloud admins cannot read files; storage can be changed | Design |
| Storage interface, local first (ADR-008) | Move to OCI/S3 by settings only | Design |
| Virus scan and PDF check before use (ADR-009) | Do not publish unsafe files | Design |
| Gmail per employee, send-only (ADR-010) | Mail comes from the real person; least access | Design |
| `UNKNOWN` status, no auto-retry (ADR-011) | Never send a confidential file twice silently | Design |
| Hash-chained audit log (ADR-012) | Changes to history can be detected | Design |
| Job queue inside PostgreSQL (ADR-013) | No extra server (Redis etc.) | Design |
| No own e-signature cryptography (ADR-014) | Legal signing must use a provider | Design |
| PostgreSQL search, no Elasticsearch (ADR-015) | No second copy of confidential data | Design |
| PostgreSQL 14 baseline (ADR-017) | Matches available server; no Docker needed | Design |
| `SameSite=Lax` refresh cookie | `Strict` broke the return from Google login | 2026-11-14 |
| Contract for Leads Manager with `X-Integration-Key` | Send NDA/Teaser from Leads | 2026-11-19 |
| Client fills fixed named fields instead of free boxes | Cleaner, predictable edits | 2026-11-21 |
| Fill Word template instead of painting over PDF | Correct font, spacing, alignment | 2026-11-23 |
| Production branch is `feature/doc-portal`, not `main`; manual approval for any future auto deploy | Owner decision in project notes | 2026-11-17 |

## 7. Database

PostgreSQL 14+, extensions `citext` and `pg_trgm`, Prisma ORM. 26 tables, 287 columns, 13 migrations.

The tables below were generated by script from `packages/api/prisma/schema.prisma` on branch `feature/doc-portal` (commit `b90c18d`). CHECK rules and triggers are written by hand in the migrations and are listed after the tables.

### `audit_logs` (Prisma model `AuditLog`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | BigInt | no | PK; default `autoincrement()` |  |
| `occurred_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `actor_user_id` | String (Uuid) | yes |  |  |
| `actor_type` | String | no |  |  |
| `action` | String | no |  |  |
| `resource_type` | String | yes |  |  |
| `resource_id` | String | yes |  |  |
| `outcome` | String | no | default `"SUCCESS"` |  |
| `ip` | String | yes |  |  |
| `user_agent` | String | yes |  |  |
| `request_id` | String | yes |  |  |
| `details` | Json | no | default `"{}"` |  |
| `hash_version` | Int (SmallInt) | no | default `1` |  |
| `prev_hash` | String (Char(64)) | no | unique |  |
| `entry_hash` | String (Char(64)) | no | unique |  |

Indexes and compound keys: `@@index([resource_type, resource_id])`, `@@index([actor_user_id, occurred_at])`, `@@index([action, occurred_at])`, `@@index([occurred_at])`

### `users` (Prisma model `User`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `email` | String | no | unique | always lower-case (CHECK in SQL); domain enforced by the app (ALLOWED_EMAIL_DOMAIN) |
| `name` | String | no |  |  |
| `status` | String | no | default `"INVITED"` | INVITED \| ACTIVE \| DEACTIVATED (CHECK in SQL) |
| `created_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `last_login_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([created_by_id])`, `@@index([status])`

### `password_credentials` (Prisma model `PasswordCredential`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `user_id` | String (Uuid) | no | PK; FK to `users.id` (on delete Cascade) |  |
| `password_hash` | String | no |  | bcrypt; never returned by any API, never logged |
| `must_change_password` | Boolean | no | default `true` |  |
| `password_changed_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `failed_login_count` | Int | no | default `0` |  |
| `locked_until` | DateTime (Timestamptz(3)) | yes |  |  |
| `last_failed_at` | DateTime (Timestamptz(3)) | yes |  |  |

### `identity_accounts` (Prisma model `IdentityAccount`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `provider` | String | no |  | GOOGLE (CHECK in SQL; room for others later) |
| `subject` | String | no |  | the provider's stable "sub" claim; never the email, which can change at the provider |
| `user_id` | String (Uuid) | no | FK to `users.id` (on delete Cascade) |  |
| `email` | String | no |  | the verified email at the time of linking, kept for audit display only |
| `linked_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@unique([provider, subject])`, `@@index([user_id])`

### `user_roles` (Prisma model `UserRole`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `user_id` | String (Uuid) | no | FK to `users.id` (on delete Cascade) |  |
| `role` | String | no |  | SUPER_ADMIN \| ADMIN \| SENDER \| VIEWER (CHECK in SQL) |
| `granted_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `granted_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@id([user_id, role])`, `@@index([granted_by_id])`, `@@index([role])`

### `sessions` (Prisma model `Session`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `user_id` | String (Uuid) | no | FK to `users.id` (on delete Cascade) |  |
| `family_id` | String (Uuid) | no |  |  |
| `refresh_token_hash` | String | no | unique | sha-256 hex; the token itself is never stored |
| `auth_method` | String | no | default `"password"` |  |
| `auth_time` | DateTime (Timestamptz(3)) | no |  | last time the password was typed (re-authentication) |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `last_used_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `idle_expires_at` | DateTime (Timestamptz(3)) | no |  |  |
| `absolute_expires_at` | DateTime (Timestamptz(3)) | no |  |  |
| `revoked_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `revoked_reason` | String | yes |  | ROTATED \| LOGOUT \| DEACTIVATED \| PASSWORD_CHANGED \| ADMIN_REVOKED \| REUSE_DETECTED |
| `ip` | String | yes |  |  |
| `user_agent` | String | yes |  |  |

Indexes and compound keys: `@@index([user_id, revoked_at])`, `@@index([family_id])`

### `login_events` (Prisma model `LoginEvent`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | BigInt | no | PK; default `autoincrement()` |  |
| `user_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `email_attempted` | String | no |  |  |
| `method` | String | no | default `"password"` |  |
| `outcome` | String | no |  | SUCCESS \| FAILED_CREDENTIALS \| LOCKED \| DENIED_INACTIVE \| PASSWORD_CHANGED \| REAUTH \| REFRESH_REUSE |
| `ip` | String | yes |  |  |
| `user_agent` | String | yes |  |  |
| `request_id` | String | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([user_id, created_at])`, `@@index([created_at])`, `@@index([email_attempted, created_at])`

### `document_types` (Prisma model `DocumentType`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `key` | String | no | unique | slug generated from the name, immutable |
| `name` | String | no |  | unique case-insensitively (index in SQL) |
| `description` | String | yes |  |  |
| `allowed_mime_types` | String[] | no | default `["application/pdf"]` |  |
| `max_file_size_mb` | Int | no | default `25` |  |
| `retention_years` | Int | yes |  |  |
| `is_active` | Boolean | no | default `true` |  |
| `fields_version` | Int | no | default `1` | incremented on every field change |
| `review_fields_config` | Json | yes |  | This type's fixed client-review fields (reviewFields.ts's ReviewFieldDef[]), if any are configured -- set at runtime through the document-types admin API, never hardcoded by document type in source. |
| `created_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `updated_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([created_by_id])`, `@@index([updated_by_id])`, `@@index([is_active])`

### `document_type_fields` (Prisma model `DocumentTypeField`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_type_id` | String (Uuid) | no | FK to `document_types.id` (on delete Restrict) |  |
| `key` | String | no |  | immutable once the type has documents |
| `label` | String | no |  |  |
| `field_type` | String | no |  | TEXT \| TEXTAREA \| NUMBER \| DATE \| BOOLEAN \| SELECT \| MULTI_SELECT (CHECK in SQL) |
| `required` | Boolean | no | default `false` |  |
| `help_text` | String | yes |  |  |
| `placeholder` | String | yes |  |  |
| `default_value` | Json | yes |  |  |
| `options` | Json | yes |  | [{ value, label, isActive }]; options are deactivated, never removed |
| `validation` | Json | yes |  | per field type, see shared/metadata.ts |
| `searchable` | Boolean | no | default `false` |  |
| `display_order` | Int | no | default `0` |  |
| `is_active` | Boolean | no | default `true` |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@unique([document_type_id, key])`, `@@index([document_type_id, display_order])`

### `tags` (Prisma model `Tag`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `name` | String | no |  | unique case-insensitively (index in SQL) |
| `created_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([created_by_id])`

### `documents` (Prisma model `Document`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_type_id` | String (Uuid) | no | FK to `document_types.id` (on delete Restrict) |  |
| `name` | String | no |  |  |
| `description` | String | yes |  |  |
| `metadata` | Json | no | default `"{}"` |  |
| `fields_version` | Int | no | default `1` | version of the fields of the type that this metadata was validated against |
| `search_text` | String | no | default `""` | searchable metadata values, for trigram search |
| `is_active` | Boolean | no | default `false` | may only be true while a CLEAN current version exists (CHECK + trigger) |
| `archive_status` | String | no | default `"LIVE"` | LIVE \| ARCHIVED \| LEGAL_HOLD (CHECK in SQL) |
| `current_version_id` | String (Uuid) | yes | FK to `document_versions.id` (on delete Restrict) |  |
| `owner_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `created_by_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([document_type_id])`, `@@index([owner_id])`, `@@index([created_by_id])`, `@@index([current_version_id])`, `@@index([is_active, archive_status])`, `@@index([updated_at])`

### `document_versions` (Prisma model `DocumentVersion`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_id` | String (Uuid) | no | FK to `documents.id` (on delete Restrict) |  |
| `version_number` | Int | no |  |  |
| `storage_key` | String (Uuid) | no | unique | random; never derived from a filename |
| `original_filename` | String | no |  | display only, sanitised |
| `mime_type` | String | no |  |  |
| `size_bytes` | BigInt | no |  | plaintext size |
| `stored_size` | BigInt | no |  | ciphertext size |
| `sha256` | String (Char(64)) | no |  | of the plaintext, verified on every read |
| `encryption_key_id` | String | no |  |  |
| `wrapped_data_key` | Bytes | no |  |  |
| `scan_status` | String | no | default `"PENDING"` | PENDING \| CLEAN \| QUARANTINED \| REJECTED |
| `scan_details` | Json | yes |  |  |
| `scanned_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `change_note` | String | yes |  |  |
| `restored_from_version_id` | String (Uuid) | yes | FK to `document_versions.id` (on delete Restrict) |  |
| `uploaded_by_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@unique([document_id, version_number])`, `@@index([document_id])`, `@@index([uploaded_by_id])`, `@@index([restored_from_version_id])`, `@@index([scan_status])`

### `document_tags` (Prisma model `DocumentTag`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `document_id` | String (Uuid) | no | FK to `documents.id` (on delete Cascade) |  |
| `tag_id` | String (Uuid) | no | FK to `tags.id` (on delete Cascade) |  |

Indexes and compound keys: `@@id([document_id, tag_id])`, `@@index([tag_id])`

### `document_access_rules` (Prisma model `DocumentAccessRule`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_id` | String (Uuid) | no | FK to `documents.id` (on delete Cascade) |  |
| `subject_type` | String | no |  | USER \| ROLE |
| `user_id` | String (Uuid) | yes | FK to `users.id` (on delete Cascade) |  |
| `role` | String | yes |  |  |
| `permission` | String | no |  | VIEW \| SEND |
| `effect` | String | no |  | ALLOW \| DENY |
| `created_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([document_id])`, `@@index([user_id])`, `@@index([created_by_id])`

### `background_jobs` (Prisma model `BackgroundJob`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `type` | String | no |  |  |
| `payload` | Json | no |  | ids only, never file content or secrets |
| `dedupe_key` | String | no | unique | one row per business action; a repeated enqueue is a no-op |
| `status` | String | no | default `"PENDING"` | PENDING \| PROCESSING \| DONE \| DEAD |
| `attempts` | Int | no | default `0` |  |
| `last_error` | String | yes |  |  |
| `available_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `locked_until` | DateTime (Timestamptz(3)) | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `processed_at` | DateTime (Timestamptz(3)) | yes |  |  |

Indexes and compound keys: `@@index([status, available_at])`

### `email_templates` (Prisma model `EmailTemplate`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `name` | String | no |  | unique case-insensitively (index in SQL) |
| `subject` | String | no |  |  |
| `body` | String | no |  |  |
| `is_default` | Boolean | no | default `false` |  |
| `is_active` | Boolean | no | default `true` |  |
| `version` | Int | no | default `1` |  |
| `created_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `updated_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([created_by_id])`, `@@index([updated_by_id])`, `@@index([is_active])`

### `email_provider_connections` (Prisma model `EmailProviderConnection`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `user_id` | String (Uuid) | no | unique; FK to `users.id` (on delete Cascade) |  |
| `provider` | String | no | default `"gmail"` |  |
| `scopes` | String[] | no |  |  |
| `refresh_token_ciphertext` | Bytes | yes |  | AES-256-GCM; wiped on revoke |
| `key_id` | String | no |  |  |
| `status` | String | no | default `"ACTIVE"` | ACTIVE \| REVOKED \| ERROR |
| `connected_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `last_used_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `revoked_at` | DateTime (Timestamptz(3)) | yes |  |  |

### `email_oauth_states` (Prisma model `EmailOauthState`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `state_hash` | String | no | unique |  |
| `user_id` | String (Uuid) | no | FK to `users.id` (on delete Cascade) |  |
| `code_verifier_ciphertext` | Bytes | no |  |  |
| `key_id` | String | no |  |  |
| `expires_at` | DateTime (Timestamptz(3)) | no |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([user_id])`, `@@index([expires_at])`

### `email_messages` (Prisma model `EmailMessage`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `sender_user_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `connection_id` | String (Uuid) | yes | FK to `email_provider_connections.id` (on delete SetNull) |  |
| `idempotency_key` | String | no |  |  |
| `request_hash` | String (Char(64)) | no |  | same key + different content is refused |
| `subject` | String | no |  |  |
| `body_text` | String | no |  |  |
| `from_address` | String | no |  |  |
| `reply_to_address` | String | no |  |  |
| `status` | String | no | default `"QUEUED"` | QUEUED \| SENDING \| SENT \| FAILED \| UNKNOWN |
| `provider_message_id` | String | yes |  |  |
| `external_confirmed` | Boolean | no | default `false` |  |
| `error_code` | String | yes |  |  |
| `template_id` | String (Uuid) | yes | FK to `email_templates.id` (on delete SetNull) |  |
| `external_ref` | String | yes |  | Set only from a validated IntegrationHandoff.ref at send time (never trusted from client input directly); lets the Leads Manager app's sent-lookup endpoint find what it asked to have sent. |
| `sent_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@unique([sender_user_id, idempotency_key])`, `@@index([sender_user_id, created_at])`, `@@index([connection_id])`, `@@index([template_id])`, `@@index([status])`, `@@index([created_at])`, `@@index([external_ref])`

### `email_recipients` (Prisma model `EmailRecipient`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `message_id` | String (Uuid) | no | FK to `email_messages.id` (on delete Restrict) |  |
| `kind` | String | no |  | TO \| CC \| BCC |
| `address` | String | no |  |  |
| `domain` | String | no |  |  |
| `is_external` | Boolean | no |  |  |

Indexes and compound keys: `@@unique([message_id, kind, address])`, `@@index([message_id])`, `@@index([address])`, `@@index([domain])`

### `email_attachments` (Prisma model `EmailAttachment`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `message_id` | String (Uuid) | no | FK to `email_messages.id` (on delete Restrict) |  |
| `document_id` | String (Uuid) | no | FK to `documents.id` (on delete Restrict) |  |
| `version_id` | String (Uuid) | no | FK to `document_versions.id` (on delete Restrict) |  |
| `sha256_at_send` | String (Char(64)) | no |  |  |
| `filename_sent` | String | no |  |  |
| `size_bytes` | BigInt | no |  |  |

Indexes and compound keys: `@@unique([message_id, version_id])`, `@@index([message_id])`, `@@index([document_id])`, `@@index([version_id])`

### `document_share_links` (Prisma model `DocumentShareLink`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_id` | String (Uuid) | no | FK to `documents.id` (on delete Restrict) |  |
| `version_id` | String (Uuid) | no | FK to `document_versions.id` (on delete Restrict) | the version snapshot shown to the client |
| `token_hash` | String (Char(64)) | no | unique |  |
| `created_by_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `recipient_email` | String | no |  |  |
| `status` | String | no | default `"SENT"` | SENT\|VIEWED\|COMMENTED\|ACCEPTED\|DISMISSED\|REVOKED\|FAILED (CHECK in SQL) |
| `previous_link_id` | String (Uuid) | yes | FK to `document_share_links.id` (on delete SetNull) |  |
| `initial_email_message_id` | String (Uuid) | yes | FK to `email_messages.id` (on delete SetNull) |  |
| `viewed_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `expires_at` | DateTime (Timestamptz(3)) | no |  |  |
| `revoked_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([document_id])`, `@@index([created_by_id])`, `@@index([status])`, `@@index([expires_at])`

### `document_review_comments` (Prisma model `DocumentReviewComment`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `share_link_id` | String (Uuid) | no | FK to `document_share_links.id` (on delete Restrict) |  |
| `kind` | String | no | default `"COMMENT"` | COMMENT\|CHANGE (CHECK in SQL) |
| `page_number` | Int | no |  |  |
| `x_pct` | Float | no |  |  |
| `y_pct` | Float | no |  |  |
| `box_w_pct` | Float | yes |  | CHANGE only: the box around the text to replace, as a fraction of the page; (xPct, yPct) is its top-left corner. |
| `box_h_pct` | Float | yes |  |  |
| `original_text` | String | yes |  |  |
| `replacement_text` | String | yes |  |  |
| `edited_replacement_text` | String | yes |  | Set only if staff adjusted the client's wording at accept time; when present, this is what actually gets written into the PDF instead of `replacementText` -- the client's own submission is never overwritten. |
| `field_key` | String | yes |  | Set only when this CHANGE came from the fixed named-field form (reviewFields.ts), not a legacy freeform box. Null for the free-text "1% fallback" COMMENT and for any older freeform CHANGE rows. |
| `stamp_positions` | Json | yes |  | Snapshotted at submission time from reviewFields.ts: every page/x/y/w/h box this field's value gets stamped into (a field may appear more than once in the document). Null means "use the single box above" (the legacy freeform path). A later edit to reviewFields.ts never retroactively changes an already-submitted request. |
| `body` | String | no |  |  |
| `status` | String | no | default `"OPEN"` | OPEN\|ACCEPTED\|DISMISSED (CHECK in SQL) |
| `resolved_by_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |
| `resolved_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `resolution_note` | String | yes |  |  |
| `resulting_version_id` | String (Uuid) | yes | FK to `document_versions.id` (on delete Restrict) |  |
| `client_ip` | String | yes |  |  |
| `user_agent` | String | yes |  |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([share_link_id])`, `@@index([status])`, `@@index([kind])`

### `signature_assets` (Prisma model `SignatureAsset`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `label` | String | no |  |  |
| `storage_key` | String (Uuid) | no | unique |  |
| `mime_type` | String | no | default `"image/jpeg"` |  |
| `size_bytes` | BigInt | no |  |  |
| `stored_size` | BigInt | no |  |  |
| `sha256` | String (Char(64)) | no |  |  |
| `encryption_key_id` | String | no |  |  |
| `wrapped_data_key` | Bytes | no |  |  |
| `page_number` | Int | no |  |  |
| `x_pt` | Float | no |  |  |
| `y_pt` | Float | no |  |  |
| `width_pt` | Float | no |  |  |
| `height_pt` | Float | no |  |  |
| `is_active` | Boolean | no | default `true` |  |
| `is_default` | Boolean | no | default `false` |  |
| `created_by_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |

Indexes and compound keys: `@@index([is_active])`

### `integration_handoffs` (Prisma model `IntegrationHandoff`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `to_address` | String | no |  |  |
| `document_type_key` | String | no |  | one of the two integration-contract keys (CHECK in SQL) |
| `document_id` | String (Uuid) | yes | FK to `documents.id` (on delete Restrict) |  |
| `ref` | String | no |  | Leads Manager's own reference for this send; 1..100 chars (CHECK in SQL) |
| `requested_by` | String | no |  | 1..200 chars (CHECK in SQL) |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `expires_at` | DateTime (Timestamptz(3)) | no |  |  |
| `used_at` | DateTime (Timestamptz(3)) | yes |  |  |
| `used_by_user_id` | String (Uuid) | yes | FK to `users.id` (on delete SetNull) |  |

Indexes and compound keys: `@@index([expires_at])`, `@@index([document_id])`, `@@index([used_by_user_id])`

### `document_templates` (Prisma model `DocumentTemplate`)

| Column | Type | Null | Key / default / link | Note in schema |
|---|---|---|---|---|
| `id` | String (Uuid) | no | PK; default `uuid()` |  |
| `document_id` | String (Uuid) | no | unique; FK to `documents.id` (on delete Cascade) |  |
| `filename` | String | no |  |  |
| `storage_key` | String (Uuid) | no | unique |  |
| `size_bytes` | BigInt | no |  |  |
| `stored_size` | BigInt | no |  |  |
| `sha256` | String (Char(64)) | no |  |  |
| `encryption_key_id` | String | no |  |  |
| `wrapped_data_key` | Bytes | no |  |  |
| `blanks` | String[] | no |  | the {{blanks}} found in the file when it was uploaded |
| `uploaded_by_id` | String (Uuid) | no | FK to `users.id` (on delete Restrict) |  |
| `created_at` | DateTime (Timestamptz(3)) | no | default `now()` |  |
| `updated_at` | DateTime (Timestamptz(3)) | no | auto-updated |  |

Indexes and compound keys: `@@index([uploaded_by_id])`

### 7.1 Rules that exist only in the migration SQL

| Migration folder | CHECK constraints | Triggers | Partial indexes |
|---|---|---|---|
| `20261112100000_init_audit` | `audit_logs_actor_type_check`, `audit_logs_outcome_check`, `audit_logs_action_check`, `audit_logs_prev_hash_check`, `audit_logs_entry_hash_check`, `audit_logs_hash_version_check` | `audit_logs_no_update_delete`, `audit_logs_no_truncate` | - |
| `20261112110000_auth_users_sessions` | `users_email_lowercase_check`, `users_status_check`, `users_name_length_check`, `password_credentials_failed_count_check`, `password_credentials_hash_check`, `user_roles_role_check`, `sessions_expiry_check`, `sessions_revoked_reason_check`, `sessions_revoked_pair_check`, `login_events_outcome_check` | - | - |
| `20261112120000_document_types_tags` | `document_types_key_check`, `document_types_name_length_check`, `document_types_max_size_check`, `document_types_retention_check`, `document_types_mime_check`, `document_types_fields_version_check`, `document_type_fields_key_check`, `document_type_fields_type_check`, `document_type_fields_label_check`, `document_type_fields_options_check`, `tags_name_length_check` | - | - |
| `20261112130000_documents_versions_jobs` | `documents_name_length_check`, `documents_archive_status_check`, `documents_active_needs_current_version_check`, `documents_archived_not_active_check`, `document_versions_number_check`, `document_versions_scan_status_check`, `document_versions_scan_pair_check`, `document_versions_sha256_check`, `document_versions_sizes_check`, `document_versions_mime_check`, `document_versions_filename_check`, `document_access_rules_subject_check`, `document_access_rules_permission_check`, `document_access_rules_effect_check`, `background_jobs_status_check`, `background_jobs_attempts_check`, `background_jobs_type_check` | `documents_current_version_guard`, `document_versions_guard` | - |
| `20261112140000_email` | `email_templates_name_length_check`, `email_templates_subject_check`, `email_templates_body_check`, `email_templates_version_check`, `email_provider_connections_provider_check`, `email_provider_connections_status_check`, `email_provider_connections_scope_check`, `email_provider_connections_token_check`, `email_messages_status_check`, `email_messages_from_equals_reply_to_check`, `email_messages_subject_check`, `email_messages_hash_check`, `email_messages_sent_pair_check`, `email_recipients_kind_check`, `email_recipients_address_check`, `email_recipients_domain_check`, `email_attachments_sha256_check`, `email_attachments_size_check` | `email_messages_guard`, `email_recipients_immutable`, `email_attachments_immutable` | `email_templates_single_default_key` |
| `20261113090000_identity_accounts` | `identity_accounts_provider_check`, `identity_accounts_subject_length_check`, `login_events_outcome_check` | - | - |
| `20261118100000_review_comments` | `document_share_links_status_check`, `document_share_links_token_hash_check`, `document_share_links_recipient_email_check`, `document_review_comments_status_check`, `document_review_comments_page_check`, `document_review_comments_pct_check`, `document_review_comments_body_length_check`, `document_review_comments_resolution_pair_check`, `signature_assets_mime_check`, `signature_assets_label_length_check`, `signature_assets_sha256_check`, `signature_assets_sizes_check`, `signature_assets_page_check`, `signature_assets_geometry_check`, `audit_logs_actor_type_check` | `document_share_links_guard` | `document_review_comments_one_open_per_link`, `signature_assets_one_default` |
| `20261118140000_review_changes` | `document_review_comments_kind_check`, `document_review_comments_original_text_check`, `document_review_comments_shape_check` | - | - |
| `20261119100000_integration_handoffs` | `integration_handoffs_document_type_key_check`, `integration_handoffs_ref_length_check`, `integration_handoffs_requested_by_length_check`, `integration_handoffs_used_consistency_check` | - | - |
| `20261119140000_comment_edited_replacement` | `document_review_comments_edited_replacement_text_check` | - | - |
| `20261121120000_review_field_positions` | `document_review_comments_field_key_check` | - | - |
| `20261121130000_document_type_review_fields_config` | - | - | - |
| `20261123100000_document_templates` | - | - | - |

## 8. API overview

Base path `/api/v1`. Health check: `GET /healthz` (outside the base path, no login). 90 routes, listed by script from the route files. Browser calls that change data need a CSRF token.

| Method | Path (under `/api/v1`) | Who may call | Module |
|---|---|---|---|
| GET | `/csrf` | public | app |
| GET | `/audit` | `audit:read` | audit |
| POST | `/audit/verify` | `audit:export` | audit |
| GET | `/document-types` | `doc_types:read` | documentTypes |
| GET | `/document-types/:id` | `doc_types:read` | documentTypes |
| POST | `/document-types` | `doc_types:manage` | documentTypes |
| PATCH | `/document-types/:id` | `doc_types:manage` | documentTypes |
| DELETE | `/document-types/:id` | `doc_types:manage` | documentTypes |
| POST | `/document-types/:id/fields` | `doc_types:manage` | documentTypes |
| PUT | `/document-types/:id/fields/order` | `doc_types:manage` | documentTypes |
| PATCH | `/document-types/:id/fields/:fieldId` | `doc_types:manage` | documentTypes |
| GET | `/documents` | `documents:read` | documents |
| POST | `/documents` | `documents:manage` | documents |
| GET | `/documents/:id` | `documents:read` | documents |
| PATCH | `/documents/:id` | `documents:manage` | documents |
| DELETE | `/documents/:id` | `documents:manage` | documents |
| POST | `/documents/:id/activate` | `documents:manage` | documents |
| POST | `/documents/:id/deactivate` | `documents:manage` | documents |
| POST | `/documents/:id/archive` | `documents:archive` + password again | documents |
| POST | `/documents/:id/unarchive` | `documents:archive` + password again | documents |
| POST | `/documents/:id/legal-hold` | `documents:legal_hold` + password again | documents |
| POST | `/documents/:id/legal-hold/release` | `documents:legal_hold` + password again | documents |
| GET | `/documents/:id/access-rules` | `documents:manage` | documents |
| PUT | `/documents/:id/access-rules` | `documents:manage` + password again | documents |
| POST | `/documents/:id/versions` | `versions:create` | documents |
| POST | `/documents/:id/versions/:vid/promote` | `documents:manage` | documents |
| POST | `/documents/:id/versions/:vid/restore` | `versions:restore` | documents |
| GET | `/documents/:id/versions/:vid/content` | `versions:download` | documents |
| GET | `/email/connection` | `email:connect` | email |
| POST | `/email/connection/start` | `email:connect` | email |
| GET | `/email/connection/callback` | public (no login) | email |
| DELETE | `/email/connection` | `email:connect` | email |
| GET | `/email-templates` | `templates:read` | email |
| POST | `/email-templates` | `templates:manage` | email |
| PATCH | `/email-templates/:id` | `templates:manage` | email |
| POST | `/email/drafts` | `email:send` | email |
| POST | `/email/messages` | `email:send` | email |
| GET | `/email/messages` | `email:read_own` | email |
| GET | `/email/messages/:id` | `email:read_own` | email |
| POST | `/email/messages/:id/resolve` | `email:read_own` | email |
| GET | `/auth/google/start` | public (no login) | googleAuth |
| GET | `/auth/google/callback` | public (no login) | googleAuth |
| POST | `/auth/login` | public (no login) | identity |
| POST | `/auth/refresh` | public (no login) | identity |
| POST | `/auth/logout` | public (no login) | identity |
| GET | `/auth/me` | any signed-in user | identity |
| POST | `/auth/change-password` | any signed-in user | identity |
| POST | `/auth/reauth` | any signed-in user | identity |
| POST | `/auth/logout-all` | any signed-in user | identity |
| GET | `/auth/sessions` | any signed-in user | identity |
| DELETE | `/auth/sessions` | any signed-in user | identity |
| DELETE | `/auth/sessions/:id` | any signed-in user | identity |
| POST | `/integrations/handoffs` | public (no login) | integrations |
| GET | `/integrations/documents` | public (no login) | integrations |
| POST | `/integrations/sent-lookup` | public (no login) | integrations |
| GET | `/email/handoffs/:id` | `email:send` | integrations |
| GET | `/reports/summary` | `reports:read` | reports |
| GET | `/documents/:id/review-template` | `documents:review` | documentTemplate |
| POST | `/documents/:id/review-template` | `documents:manage` | documentTemplate |
| DELETE | `/documents/:id/review-template` | `documents:manage` | documentTemplate |
| POST | `/documents/:id/share-links` | `email:send_external` | review |
| GET | `/documents/:id/share-links` | `documents:read` | review |
| GET | `/documents/:id/review-comments` | `documents:review` | review |
| POST | `/review-comments/:commentId/accept` | `documents:review` | review |
| POST | `/documents/:id/review/apply-changes` | `documents:review` + password again | review |
| POST | `/documents/:id/review/incorporate-changes` | `documents:review` + password again | review |
| POST | `/documents/:id/review/stirling-link` | `documents:manage` | review |
| POST | `/documents/:id/review/send-modified-copy` | `email:send_external` | review |
| POST | `/documents/:id/review/stamp-signature` | `documents:review` + password again | review |
| POST | `/review-comments/:commentId/dismiss` | `documents:review` | review |
| GET | `/public/review/:token` | public (no login) | review |
| GET | `/public/review/:token/content` | public (no login) | review |
| POST | `/public/review/:token/comments` | public (no login) | review |
| POST | `/public/review/:token/comments/batch` | public (no login) | review |
| POST | `/public/review/:token/fields` | public (no login) | review |
| POST | `/signature-assets` | `signatures:manage` + password again | signatureAssets |
| GET | `/signature-assets` | `documents:review` | signatureAssets |
| POST | `/signature-assets/:id/set-default` | `signatures:manage` + password again | signatureAssets |
| POST | `/signature-assets/:id/deactivate` | `signatures:manage` | signatureAssets |
| GET | `/tags` | `documents:read` | tags |
| POST | `/tags` | `documents:manage` | tags |
| PATCH | `/tags/:id` | `documents:manage` | tags |
| DELETE | `/tags/:id` | `documents:manage` | tags |
| GET | `/users` | `users:read` | users |
| GET | `/users/:id` | `users:read` | users |
| POST | `/users` | `users:manage` + password again | users |
| PATCH | `/users/:id/status` | `users:manage` + password again | users |
| PUT | `/users/:id/roles` | `users:roles` + password again | users |
| POST | `/users/:id/reset-password` | `users:manage` + password again | users |
| POST | `/users/:id/revoke-sessions` | `users:manage` + password again | users |

## 9. Background jobs

A runner inside the API process reads the table `background_jobs`. One job at a time, row lock, lease time, retry with growing delay (5s, 10s, 20s, up to 1 hour), then status `DEAD`.

| Job type | Work |
|---|---|
| `scan_file` | Virus scan and PDF check of a new version. Final failure is written to the audit log |
| `send_email` | Send one email |
| `notify_review_comment` | Tell staff about a client comment |

There is no separate cron job in the code.

## 10. Integrations

| Service | Use | Needed? |
|---|---|---|
| Google OpenID Connect | Sign-in | Optional |
| Gmail API (`gmail.send`) | Send from the employee's mailbox. Redirect path `/api/v1/email/connection/callback` | Needed for sending |
| ClamAV (port 3310) | Virus scan | Recommended; the production check refuses it switched off |
| Stirling-PDF | PDF editor, Word to PDF | Optional |
| LibreOffice | Word to PDF | Optional |
| OCI Object Storage / S3 | File storage instead of local disk | Optional |
| DCS Leads Manager | `POST /integrations/handoffs`, `GET /integrations/documents`, `POST /integrations/sent-lookup` with header `X-Integration-Key` | Before the merge only |

## 11. Environment variables (names only)

Read from the root `.env`. Values already set in the process win. The API stops at start if a required value is missing or wrong.

| Name | Purpose |
|---|---|
| `NODE_ENV` | development, production or test |
| `APP_COMPANY_NAME` | company name shown in the web app |
| `API_HOST` | API listen address |
| `API_PORT` | API port |
| `WEB_HOST` | web dev/preview server address |
| `WEB_PORT` | web dev/preview server port |
| `APP_PUBLIC_URL` | public address; used in links and OAuth redirect addresses |
| `TRUST_PROXY` | number of reverse proxies in front |
| `APP_TIMEZONE` | time zone for dates |
| `REQUEST_BODY_LIMIT_KB` | JSON body size limit |
| `DATABASE_URL` | PostgreSQL connection (secret) |
| `DATABASE_URL_TEST` | test database (secret); name must end in `_test` |
| `CORS_ORIGIN` | allowed browser origins |
| `CSP_REPORT_URI` | where the browser reports CSP errors |
| `CSRF_SECRET` | signs CSRF tokens and Google login state (secret) |
| `COOKIE_SECURE` | send cookies only over HTTPS |
| `ALLOWED_EMAIL_DOMAIN` | company email domain allowed |
| `BCRYPT_COST` | password hash strength |
| `LOGIN_MAX_FAILED_ATTEMPTS` | wrong passwords before lockout |
| `LOGIN_LOCKOUT_MINUTES` | lockout length |
| `JWT_ACCESS_SECRET` | signs access tokens (secret) |
| `ACCESS_TOKEN_TTL` | access token life |
| `REFRESH_TOKEN_IDLE_TIMEOUT_MINUTES` | session idle timeout |
| `SESSION_ABSOLUTE_TIMEOUT_HOURS` | session maximum life |
| `REFRESH_COOKIE_NAME` | name of the refresh cookie |
| `REAUTH_MAX_AGE_SECONDS` | how long a password confirmation counts |
| `TEMPORARY_PASSWORD_MAX_HOURS` | temporary password life |
| `AUTH_PASSWORD_LOGIN_ENABLED` | password login on/off |
| `AUTH_GOOGLE_LOGIN_ENABLED` | Google login on/off |
| `AUTH_GOOGLE_AUTO_PROVISION` | create users automatically at first Google login |
| `AUTH_GOOGLE_DEFAULT_ROLE` | role of an auto-created user |
| `GOOGLE_LOGIN_ENABLED` | second name for the Google on/off switch |
| `GOOGLE_AUTO_PROVISION` | second name for auto-create |
| `GOOGLE_AUTO_PROVISION_DEFAULT_ROLE` | second name for default role |
| `ALLOWED_GOOGLE_DOMAINS` | extra allowed domains |
| `GOOGLE_CLIENT_ID` | Google login client |
| `GOOGLE_CLIENT_SECRET` | Google login client secret (secret) |
| `GOOGLE_REDIRECT_URI` | override of Google login callback |
| `SEED_SUPER_ADMIN_EMAIL` | first admin (setup script only) |
| `SEED_SUPER_ADMIN_NAME` | first admin name (setup only) |
| `SEED_SUPER_ADMIN_PASSWORD` | first admin password (secret, setup only) |
| `SEED_TEAM_USERS` | team list for `seed:team` |
| `SEED_TEAM_PASSWORD` | starting password for `seed:team` (secret) |
| `STORAGE_DRIVER` | `local`, `oci` or `s3` |
| `STORAGE_LOCAL_ROOT` | folder for clean files |
| `STORAGE_QUARANTINE_ROOT` | folder for files not yet scanned |
| `STORAGE_MAX_FILE_SIZE_MB` | upload limit |
| `STORAGE_ALLOWED_MIME_TYPES` | allowed file types |
| `OCI_REGION` | Oracle storage region |
| `OCI_NAMESPACE` | Oracle namespace |
| `OCI_BUCKET_NAME` | Oracle bucket |
| `OCI_S3_ENDPOINT` | Oracle S3 endpoint |
| `OCI_ACCESS_KEY_ID` | Oracle access key (secret) |
| `OCI_SECRET_ACCESS_KEY` | Oracle secret key (secret) |
| `S3_ENDPOINT` | S3/MinIO address |
| `S3_REGION` | S3 region |
| `S3_BUCKET_NAME` | S3 bucket |
| `S3_ACCESS_KEY_ID` | S3 access key (secret) |
| `S3_SECRET_ACCESS_KEY` | S3 secret key (secret) |
| `S3_FORCE_PATH_STYLE` | S3 path style |
| `FILE_ENCRYPTION_MASTER_KEY` | master key for files (secret). Lost key = files lost |
| `FILE_ENCRYPTION_KEY_ID` | version label of the master key |
| `FILE_ENCRYPTION_PREVIOUS_KEYS` | old keys, read only (secret) |
| `MALWARE_SCAN_ENABLED` | virus scan on/off |
| `CLAMAV_HOST` | ClamAV host |
| `CLAMAV_PORT` | ClamAV port |
| `CLAMAV_TIMEOUT_MS` | scan timeout |
| `PDF_ACTIVE_CONTENT_POLICY` | `block` or `flag` PDFs with scripts |
| `GMAIL_OAUTH_CLIENT_ID` | Gmail sending client |
| `GMAIL_OAUTH_CLIENT_SECRET` | Gmail client secret (secret) |
| `GMAIL_OAUTH_REDIRECT_URI` | override of Gmail callback |
| `EMAIL_TOKEN_ENCRYPTION_KEY` | encrypts stored Gmail tokens (secret) |
| `EMAIL_MAX_ATTACHMENT_TOTAL_MB` | attachment size limit |
| `JOBS_ENABLED` | run background jobs |
| `JOBS_MAX_ATTEMPTS` | retries before a job is DEAD |
| `JOBS_LEASE_MS` | job lock time |
| `JOBS_POLL_INTERVAL_MS` | how often the queue is read |
| `RATE_LIMIT_WINDOW_MINUTES` | rate limit setting |
| `RATE_LIMIT_API_MAX_PER_IP` | rate limit setting |
| `RATE_LIMIT_LOGIN_MAX` | rate limit setting |
| `RATE_LIMIT_REFRESH_MAX` | rate limit setting |
| `RATE_LIMIT_UPLOAD_MAX_PER_HOUR` | rate limit setting |
| `RATE_LIMIT_DOWNLOAD_MAX_PER_HOUR` | rate limit setting |
| `RATE_LIMIT_SEND_MAX_PER_HOUR` | rate limit setting |
| `RATE_LIMIT_PUBLIC_REVIEW_MAX_PER_HOUR` | rate limit setting |
| `RATE_LIMIT_PUBLIC_COMMENT_MAX_PER_HOUR` | rate limit setting |
| `LOG_LEVEL` | log detail |
| `INTEGRATION_API_KEY` | key the Leads Manager sent to this app (secret) |
| `INTEGRATION_HANDOFF_MINUTES` | life of a send hand-off |
| `RATE_LIMIT_INTEGRATION_MAX_PER_HOUR` | rate limit setting |
| `EMAIL_TEST_MODE_ALLOWLIST` | testing: mail may go only to these addresses |
| `STIRLING_PDF_URL` | optional Stirling-PDF editor |
| `STIRLING_PDF_API_KEY` | its key (secret) |
| `DOCX_PDF_CONVERTER` | `stirling` or `libreoffice` (Word to PDF) |
| `LIBREOFFICE_BIN` | LibreOffice program path |
| `DOCX_CONVERT_TIMEOUT_MS` | conversion timeout |
| `PDF_USE_CUSTOM_FONT` | font choice when stamping PDF text (read directly in `pdfStamp.service.ts`) |
| `VITE_API_TARGET` | web dev proxy target override |

## 12. Deployment

**How it was deployed (from project notes, 2026-11-17, may be outdated):** by hand over SSH on a server: `git pull`, `npm ci`, Prisma generate, `npm run build`, PM2 restart. Branch: `feature/doc-portal`. Nginx in front. No server check was done for this document.

| Topic | Detail |
|---|---|
| Nginx example | `packages/web/nginx.example.conf`: HTTPS, security headers, 30 MB upload limit, API on `127.0.0.1:7800`, extra rate limit on sign-in (the `limit_req_zone` line must be added to `nginx.conf`) |
| Migrations | `npm run prisma:deploy`. Never `migrate reset` or `db push` on the real database. Back up first |
| Automatic deploy | Planned (GitHub Actions with manual approval). The file `deploy.yml` does **not** exist |
| Backups (design) | Nightly database and file backup, off the server; master keys stored separately; restore test every 3 months. I found no proof this was set up |
| Master key rotation | README section 10 describes it. I did not find the re-wrap task it mentions in the code scripts |

## 13. Security

### 13.1 Measures in the code
- Every route declares who may call it; tests check permissions.
- Password policy, bcrypt, lockout, rate limits, forced password change, password again for sensitive actions.
- Short JWT, rotating hashed refresh tokens, idle and absolute timeout.
- CSRF token, explicit CORS origins, security headers and strict CSP.
- Zod validation of input; Prisma queries. CI blocks `RawUnsafe` SQL.
- Encrypted files (per-file key), checksum check, quarantine, virus scan, PDF active-content block.
- Gmail tokens stored encrypted; removed when a user is deactivated.
- Audit log: hash chain, database triggers block update, delete and truncate.
- Share links: random token, only its hash stored, expiry, comment limit, same "not found" answer for every failure.
- Logs hide secrets. CI runs `npm audit`, gitleaks, semgrep (report only).

### 13.2 Open issues and limits

Not listed in this public copy. Ask the previous owner for the private copy.

## 14. Run and test locally

Needs: Node (20 or newer; README says 24), npm, PostgreSQL 14+, optional ClamAV.

1. Create two databases: `dcs_docs` and `dcs_docs_test`.
2. Copy `.env.example` to `.env` and fill it. Create each secret with `openssl rand -base64 32`. For local work without ClamAV set `MALWARE_SCAN_ENABLED=false`.
3. `npm ci`
4. `npm run prisma:deploy` then `npm run prisma:generate -w packages/api`
5. Create the first admin: set `SEED_SUPER_ADMIN_EMAIL`, then `npm run bootstrap:admin -w packages/api`
6. `npm run dev` (API `http://127.0.0.1:7800`, web `http://127.0.0.1:7801`)

| Command | Use |
|---|---|
| `npm run check` / `npm run check:prod` | "Doctor": 8-stage readiness check |
| `npm run typecheck` | Type check |
| `npm run build` | Build |
| `npm test` | API tests (resets only the `_test` database) |
| `npm run test -w packages/web` | Web tests |
| `npm run audit:verify` | Check the audit chain |

I did not run any of these, so current test results are unknown.

## Troubleshooting

For the merged version, use the Troubleshooting table in `DCS-Leads-Manager.md`. The rows below are for this standalone app.

| Symptom | Likely cause | Where to look / command |
|---|---|---|
| A change made here does not appear in the team's app | The team uses DCS Leads Manager | Make the change there (`modules/docs`) |
| API stops at start | A required setting is missing or wrong | Start-up message, then `npm run check` or `npm run check:prod` |
| Production start refuses `MALWARE_SCAN_ENABLED=false` | Virus scan is required in production | Run ClamAV (port 3310) and set it to `true` |
| Uploaded file or email stays waiting, or a job is `DEAD` | ClamAV or Gmail failed, or `JOBS_ENABLED` is off | Table `background_jobs` (section 9), API log |
| Upload fails with `413` | File or Nginx size limit | `STORAGE_MAX_FILE_SIZE_MB`, document type limit, Nginx `client_max_body_size` |
| Old files cannot be opened | Encryption master key changed or lost | Restore `FILE_ENCRYPTION_MASTER_KEY`; old keys go in `FILE_ENCRYPTION_PREVIOUS_KEYS` |
| Tests refuse to run | Test database missing or its name does not end in `_test` | `DATABASE_URL_TEST` |

## 15. Pending work and open questions

Only if the standalone app is kept alive (not recommended):

- Decide the fate of the old server, its data, its domain and its keys (section 1).
- Automatic deploy workflow, secrets and GitHub approval environment.
- Fix the CI branch trigger; review Dependabot branches.
- Open questions from `docs/architecture/14_OPEN_QUESTIONS.md`: who may send externally, retention periods and legal hold owner, hosting and key vault, backup owner, e-signature provider, legal review of data location, incident contact.
- Planned but not built here: approvals, watermarks, webhooks, legal e-signature (e-signature was later built in Leads).

## 16. Notes on old documents

| Document | Warning |
|---|---|
| `docs/architecture/00_SUMMARY.md` | Says "design only, no code". Outdated |
| `docs/SECURITY-PLAN.md` | Says "awaiting approval". The Google login was built |
| `docs/SECURITY-CHECKLIST.md` | Results are from about 2026-11-13; may be outdated |
| `AGENTS.md`, `GEMINI.md` | Commit number counter is outdated (commits reached #46) |
| Leads `docs/MERGE_PLAN.md` | Plans the other merge direction. Outdated |

Team habit recorded in the project notes: never commit or push without the owner's clear permission.

## Handover files

Settings examples (names only; copy to `.env` and fill in):

- `.env.example`

Documents added for handover or kept in the repository:

- `docs/handover/DCS-Document-Management-System.md`

## Appendix: the full settings example (.env.example)

Copy of the file in the repository. It holds names and example values only, never real keys.

```bash
# ==============================================================================
# DCS Document Management & Distribution Platform - Environment Configuration
# ==============================================================================
# Copy this file to `.env` (never commit `.env` to git).
#
# Sections below clearly distinguish between:
#   1. MANDATORY CORE REQUIREMENTS  --> The API and Web app refuse to start without these.
#   2. GOOGLE OAUTH: LOGIN (SSO)     --> Google Workspace sign-in via OIDC.
#   3. GOOGLE OAUTH: GMAIL DISPATCH  --> Sending documents from individual user mailboxes.
#   4. PRODUCTION & OPTIONAL         --> Settings for live server deployment and tests.
#   5. LEADS MANAGER INTEGRATION     --> Server-to-server hand-offs from the sister Leads app.
# ==============================================================================


# ==============================================================================
# 1. MANDATORY CORE REQUIREMENTS (The app WILL NOT RUN without these)
# ==============================================================================

# ---- Database (PostgreSQL 14+) ----
# Must be a valid PostgreSQL connection string. The database must exist and user must have full schema rights.
DATABASE_URL=postgresql://USER:PASSWORD@127.0.0.1:5432/dcs_docs

# ---- Secrets (Cryptographic Keys) ----
# CSRF and JWT secrets: Generate high-entropy keys with `openssl rand -base64 48` (minimum 32 characters).
CSRF_SECRET=REPLACE_WITH_MIN_32_CHAR_SECRET_openssl_rand_base64_48
JWT_ACCESS_SECRET=REPLACE_WITH_MIN_32_CHAR_SECRET_openssl_rand_base64_48

# Envelope encryption master key: Encrypts every stored file at rest.
# Must be EXACTLY 32 random bytes, base64 encoded. Generate with: `openssl rand -base64 32`
# WARNING: Keep a secure offline backup! Losing this key makes all stored files unrecoverable.
FILE_ENCRYPTION_MASTER_KEY=REPLACE_WITH_EXACTLY_32_BYTE_BASE64_KEY

# Email token encryption key: Encrypts user OAuth refresh tokens at rest.
# Must be EXACTLY 32 random bytes, base64 encoded, and MUST DIFFER from the file encryption key.
EMAIL_TOKEN_ENCRYPTION_KEY=REPLACE_WITH_DIFFERENT_32_BYTE_BASE64_KEY

# ---- Storage Directories (Local disk driver) ----
# Absolute paths outside the git repository; created with strict permissions.
# On Linux: e.g. /var/lib/dcs-docs/storage and /var/lib/dcs-docs/quarantine (chmod 0700).
# On Windows: e.g. D:/DCS-Docs-Data/storage and D:/DCS-Docs-Data/quarantine.
STORAGE_LOCAL_ROOT=/var/lib/dcs-docs/storage
STORAGE_QUARANTINE_ROOT=/var/lib/dcs-docs/quarantine

# ---- Network Ports and Hosts ----
# The API, Vite web server, and CORS all read these dynamically.
API_HOST=127.0.0.1
API_PORT=7800
WEB_HOST=127.0.0.1
WEB_PORT=7801

# ---- Organization & Branding ----
# Organization / Company display name used across UI headers, page titles, and outbound document emails.
APP_COMPANY_NAME=DeCircle Solar

# ---- Company Domain ----
# Only emails belonging to this organization domain are permitted to register or sign in.
ALLOWED_EMAIL_DOMAIN=decirclesolar.com

# ---- Malware Scanning Policy ----
# Set to `false` for offline local development without ClamAV.
# Must be set to `true` on production servers (connects to ClamAV daemon on 127.0.0.1:3310).
MALWARE_SCAN_ENABLED=false


# ==============================================================================
# 2. GOOGLE OAUTH: WORKSPACE SIGN-IN (OIDC Single Sign-On Login)
# ==============================================================================
# Allows employees to sign in to the DCS Portal using their Google Workspace account.
# 1. In Google Cloud Console (APIs & Services > Credentials), create an OAuth 2.0 Web Application client.
# 2. Add Authorized Redirect URI: http://127.0.0.1:7801/api/v1/auth/google/callback
#    (In production: https://<APP_PUBLIC_URL>/api/v1/auth/google/callback)
# 3. Enable AUTH_GOOGLE_LOGIN_ENABLED=true and paste the Client ID and Secret below.

# Enables or disables the "Sign in with Google" button on the login screen (default: false)
AUTH_GOOGLE_LOGIN_ENABLED=false
GOOGLE_LOGIN_ENABLED=false

# Automatically create accounts for first-time Google sign-ins from allowed domains (default: false).
# When true, employees do not need pre-inviting; they start with the default role.
# Supported RBAC roles for new accounts:
#   - VIEWER: Read-only access to documents and document types (safest default)
#   - SENDER: Read documents and dispatch documents via Gmail mailbox
#   - ADMIN:  Full administrative management (users, doc types, docs, email)
# Note: SUPER_ADMIN is reserved for primary owners and cannot be auto-provisioned.
GOOGLE_AUTO_PROVISION=true
GOOGLE_AUTO_PROVISION_DEFAULT_ROLE=VIEWER

# Allows standard email + password login alongside Google sign-in (default: true).
# Set to false to require Google Workspace login exclusively.
AUTH_PASSWORD_LOGIN_ENABLED=true

# Google OAuth 2.0 Web Client credentials (from Google Cloud Console)
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Optional: explicitly override the callback URI. Defaults to <WEB origin>/api/v1/auth/google/callback
# GOOGLE_REDIRECT_URI=http://127.0.0.1:7801/api/v1/auth/google/callback


# ==============================================================================
# 3. GOOGLE OAUTH: GMAIL DISPATCH (Sending Documents via User Mailbox)
# ==============================================================================
# Allows users to link their corporate Gmail account to send documents (NDAs, contracts)
# directly from their own mailbox. Uses strictly the scoped `gmail.send` permission.
# 1. In Google Cloud Console, enable the Gmail API.
# 2. Create an OAuth 2.0 Client ID for Web Applications.
# 3. Add Authorized Redirect URI: http://127.0.0.1:7801/api/v1/email/connection/callback
#    (In production: https://<APP_PUBLIC_URL>/api/v1/email/connection/callback)
# Note: You can reuse the same Client ID / Secret as above if both redirect URIs are registered.

GMAIL_OAUTH_CLIENT_ID=your-gmail-client-id.apps.googleusercontent.com
GMAIL_OAUTH_CLIENT_SECRET=your-gmail-client-secret

# Optional: explicitly override redirect URI. Defaults to <WEB origin>/api/v1/email/connection/callback
# GMAIL_OAUTH_REDIRECT_URI=http://127.0.0.1:7801/api/v1/email/connection/callback


# ==============================================================================
# 4. OPTIONAL, TESTING & PRODUCTION SETTINGS
# ==============================================================================

# Database used exclusively for automated test suites (vitest). The name MUST end in `_test`.
DATABASE_URL_TEST=postgresql://USER:PASSWORD@127.0.0.1:5432/dcs_docs_test

# Initial Super Administrator bootstrap credentials (used by: npm run bootstrap:admin -w packages/api)
SEED_SUPER_ADMIN_EMAIL=admin@decirclesolar.com
SEED_SUPER_ADMIN_NAME=Administrator
# SEED_SUPER_ADMIN_PASSWORD=SecurePassword#2026 (only for non-interactive setup; remove afterwards)

# Extra invited users (used by: npm run seed:team -w packages/api). Format: "email:name:role,email:name:role,..."
# SEED_TEAM_USERS=alice@decirclesolar.com:Alice:SENDER,bob@decirclesolar.com:Bob:SUPER_ADMIN
# SEED_TEAM_PASSWORD=SecurePassword#2026 (remove both afterwards; requires an existing SUPER_ADMIN already on the database)

# ---- Production Server Deployment Settings ----
# NODE_ENV=production
# APP_PUBLIC_URL=https://docs.decirclesolar.com # Public HTTPS URL; CORS and OAuth callbacks derive from it
# TRUST_PROXY=1                                 # Number of reverse proxies (Nginx/ALB) in front
# CORS_ORIGIN=https://docs.decirclesolar.com    # Explicit allowed web origins (no wildcard * in prod)
# CLAMAV_HOST=127.0.0.1
# CLAMAV_PORT=3310
# LOG_LEVEL=info


# ==============================================================================
# 5. LEADS MANAGER INTEGRATION (leads.decirclesolar.com -> this app)
# ==============================================================================
# Lets the sister "DCS Leads Manager" app create a hand-off (who to email, NDA or Teaser), send the person here
# with it, and later look up what was actually sent. Unset/empty: every /api/v1/integrations/* route answers 503.

# Shared secret sent as the X-Integration-Key header. Generate with: openssl rand -base64 24 (16+ characters).
# INTEGRATION_API_KEY=REPLACE_WITH_16_PLUS_CHAR_SHARED_SECRET

# How long a hand-off stays usable before the person must ask Leads Manager to click Send again (default: 60).
# INTEGRATION_HANDOFF_MINUTES=60

# Per-IP hourly cap on the integration routes (default: 120).
# RATE_LIMIT_INTEGRATION_MAX_PER_HOUR=120

# Testing only: comma-separated addresses. When set, EVERY outbound email (hand-off or not) may only go to one
# of these, so a test/staging server can never reach a real client by accident. Leave unset in production.
# EMAIL_TEST_MODE_ALLOWLIST=you@decirclesolar.com,teammate@decirclesolar.com


# ==============================================================================
# 6. STIRLING-PDF (optional full PDF editor, opened in a new tab)
# ==============================================================================
# A self-hosted instance of the open-source Stirling-PDF toolkit (https://github.com/Stirling-Tools/Stirling-PDF).
# This app never talks to it server-side and never uploads a document to it automatically: staff download the
# current version here, edit it themselves in the Stirling-PDF tab, then upload the result back as a new version
# through the normal "Upload new version" flow. Unset/empty: the "Open in PDF editor" button is hidden.
#
# Run it locally first (requires Docker Desktop); the -e flag below enables its own login screen, which matters
# because NDAs and other client documents may pass through this tool and it must not sit open with no login,
# especially if the container is ever reachable from outside this machine:
#   docker run -d --name stirling-pdf -p 8081:8080 -e SECURITY_ENABLELOGIN=true stirlingtools/stirling-pdf:latest
# STIRLING_PDF_URL=http://127.0.0.1:8081
#
# API key (read by the API server, not the browser): sign into Stirling-PDF, then Settings > Preferences > API
# Keys > generate. Lets our backend push the current document straight into Stirling-PDF's storage and hand
# back a share link, instead of staff manually uploading the file themselves.
# STIRLING_PDF_API_KEY=REPLACE_WITH_STIRLING_PDF_PERSONAL_API_KEY

# Word template to PDF (the professional way to fill an agreement). Upload the agreement as a Word file with blanks like
# {{counterparty_name}} on its document page; the app fills the blanks and turns the Word file into a PDF, so the new words
# have the same font, size and spacing as the rest. This setting says WHO turns Word into PDF:
#   stirling     = the Stirling-PDF server above (needs STIRLING_PDF_URL and STIRLING_PDF_API_KEY)
#   libreoffice  = LibreOffice installed on this server (sudo apt install libreoffice-writer fonts-liberation fonts-crosextra-carlito)
# Leave unset to keep the older "paint a white box over the PDF" way.
# DOCX_PDF_CONVERTER=stirling
# The LibreOffice program (only for libreoffice). Default: soffice
# LIBREOFFICE_BIN=soffice
# The longest one conversion may take, in milliseconds. Default: 60000
# DOCX_CONVERT_TIMEOUT_MS=60000

# ================================================================ Other settings
# Optional. The value shown is the default in packages/api/src/config/envSchema.ts; read that file for allowed values.
# APP_TIMEZONE=Asia/Kolkata
# REQUEST_BODY_LIMIT_KB=100
# CSP_REPORT_URI=
# COOKIE_SECURE=
# BCRYPT_COST=12
# LOGIN_MAX_FAILED_ATTEMPTS=5
# LOGIN_LOCKOUT_MINUTES=15
# ACCESS_TOKEN_TTL=10m
# REFRESH_TOKEN_IDLE_TIMEOUT_MINUTES=480
# SESSION_ABSOLUTE_TIMEOUT_HOURS=12
# REFRESH_COOKIE_NAME=dcs_docs_refresh
# REAUTH_MAX_AGE_SECONDS=300
# TEMPORARY_PASSWORD_MAX_HOURS=
# AUTH_GOOGLE_AUTO_PROVISION=false
# AUTH_GOOGLE_DEFAULT_ROLE=VIEWER
# ALLOWED_GOOGLE_DOMAINS=
# STORAGE_DRIVER=local
# STORAGE_MAX_FILE_SIZE_MB=25
# STORAGE_ALLOWED_MIME_TYPES=application/pdf
# OCI_REGION=
# OCI_NAMESPACE=
# OCI_BUCKET_NAME=
# OCI_S3_ENDPOINT=
# OCI_ACCESS_KEY_ID=
# OCI_SECRET_ACCESS_KEY=
# S3_ENDPOINT=
# S3_REGION=
# S3_BUCKET_NAME=
# S3_ACCESS_KEY_ID=
# S3_SECRET_ACCESS_KEY=
# S3_FORCE_PATH_STYLE=false
# FILE_ENCRYPTION_KEY_ID=
# FILE_ENCRYPTION_PREVIOUS_KEYS=
# CLAMAV_TIMEOUT_MS=60000
# PDF_ACTIVE_CONTENT_POLICY=block
# EMAIL_MAX_ATTACHMENT_TOTAL_MB=20
# JOBS_ENABLED=true
# JOBS_MAX_ATTEMPTS=8
# JOBS_LEASE_MS=60000
# JOBS_POLL_INTERVAL_MS=2000
# RATE_LIMIT_WINDOW_MINUTES=15
# RATE_LIMIT_API_MAX_PER_IP=600
# RATE_LIMIT_LOGIN_MAX=20
# RATE_LIMIT_REFRESH_MAX=120
# RATE_LIMIT_UPLOAD_MAX_PER_HOUR=30
# RATE_LIMIT_DOWNLOAD_MAX_PER_HOUR=100
# RATE_LIMIT_SEND_MAX_PER_HOUR=50
# RATE_LIMIT_PUBLIC_REVIEW_MAX_PER_HOUR=60
# RATE_LIMIT_PUBLIC_COMMENT_MAX_PER_HOUR=5
# Web build and dev server
# VITE_ALLOWED_EMAIL_DOMAIN=
# VITE_COMPANY_NAME=
# VITE_APP_PUBLIC_URL=
# VITE_AUTH_GOOGLE_LOGIN_ENABLED=
# VITE_AUTH_PASSWORD_LOGIN_ENABLED=
# VITE_STIRLING_PDF_URL=
# VITE_API_TARGET=
# PDF_USE_CUSTOM_FONT=
```
