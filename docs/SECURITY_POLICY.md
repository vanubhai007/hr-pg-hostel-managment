# Security Policy — HR PG and Hostel

Status: requirements below are **Approved** ([`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §31–33); specific mechanisms are **Proposed** implementation detail, confirmed during Phase 01.

## 1. Authentication & Session Security

- Supabase Auth (email/password at launch). Sessions are short-lived, server-validated on every request; no long-lived client-trusted session claims for authorization decisions.
- Password policy and MFA rollout are decided in Phase 01 (MFA at minimum for Owner/Admin roles is recommended, not yet approved — raise with owner).
- Rate limiting on auth endpoints and on sensitive actions (payment creation, document access) to blunt brute-force and abuse.

## 2. Authorization

- Server-side authorization check on every mutation and every sensitive read, backed by the permission matrix in [`USER_PERMISSIONS.md`](./USER_PERMISSIONS.md).
- PostgreSQL Row Level Security on every branch-scoped and sensitive table, so a compromised or buggy API layer still cannot cross branch/role boundaries — defense in depth, not either/or.
- The UI hides/disables controls a user cannot use, purely for usability — this is never the enforcement mechanism.

## 3. Data Protection

- Encryption in transit (TLS, Vercel/Supabase default) and at rest (Supabase-managed disk encryption).
- Private Supabase Storage buckets for every document (KYC, agreements, bill photos); access only via short-lived signed URLs generated server-side after an authorization check, never via permanently public URLs.
- Input validation on every form/API boundary using shared schemas (`lib/shared/validation`), rejecting malformed or oversized input before it reaches a domain service.
- File upload validation: allowed MIME types and max size enforced server-side (not just by the `<input accept>` attribute), with content-type sniffing, not just trusting the filename extension.
- Standard web-vulnerability protections: parameterized queries only (Supabase client / query builder — no raw string-concatenated SQL), output encoding to prevent XSS, CSRF protection on state-changing requests, secure cookie flags (`HttpOnly`, `Secure`, `SameSite`).
- Secrets (service-role key, Drive service-account credentials, DB connection strings) live only in server-side environment variables — never in client bundles, never committed to Git. See [`.env.example`](../.env.example) for the variable names (no values).

## 4. KYC and Aadhaar Handling — Approved

- Minimum-necessary KYC: avoid collecting more than operationally required.
- Prefer a **masked Aadhaar** display (`customers.aadhaar_masked` stores only the last 4 digits) with the full document image stored as a private, access-logged file — full Aadhaar number is **not** a default required field (open decision D-11 in [`DECISIONS.md`](./DECISIONS.md): whether to capture the full number at all, pending legal/privacy review).
- Full Aadhaar numbers must never appear in: application logs, URLs, notification messages (SMS/WhatsApp/email), ordinary financial reports, or analytics. This is enforced by never passing the raw value to any logging, notification or reporting code path — only the masked value and the document reference are available to those layers.
- Document access (viewing/downloading a KYC file) is permission-gated (see [`USER_PERMISSIONS.md`](./USER_PERMISSIONS.md) §4) and recorded in `document_access_logs`.
- A documented consent, retention and deletion policy must exist and be owner-approved before any **real** customer identity document is processed in production (open decision D-11).
- **No real customer KYC data in development or automated testing** — seed/test data uses synthetic names, numbers and placeholder documents only.

## 5. Audit Logging — Approved

Logged events (user, action, entity type/ID, timestamp, branch, safe before/after values, reason where required): login activity; customer create/update; admission; bed allocation; room transfer; check-out; payment/income/expense entry; financial reversal; refund; settings change; permission change; sensitive-document access.

- Audit rows never contain raw KYC values or credentials — the audit-writing service redacts those fields before serializing before/after snapshots.
- `audit_logs` is append-only: no application role has `UPDATE`/`DELETE` grants on it, protecting it from tampering.
- Financial entries are never hard-deleted (see [`ACCOUNTING_RULES.md`](./ACCOUNTING_RULES.md)) — the audit trail and the journal history are each other's cross-check.

## 6. Backup and Recovery — Approved requirement, Proposed mechanism

- Scheduled, verified database backups with logged success/failure (`backup_logs`), secure storage, and periodic restore testing (minimum quarterly, logged).
- Backup coverage includes both database records and required private documents (Supabase Storage).
- A documented recovery strategy (RTO/RPO) is finalized with the owner before production go-live — open decision D-06 in [`DECISIONS.md`](./DECISIONS.md).
- Backup success is reported only after the backup is actually verified (checksum/size sanity, and periodic restore test) — never assumed from a job simply "completing."
- See [`ARCHITECTURE.md`](./ARCHITECTURE.md) §8 for the proposed mechanism (platform-managed backups + periodic independent logical export).

## 7. Google Drive Storage

- Daily Hisab PDFs are uploaded via a dedicated, narrowly-scoped service account to a specific shared Drive/folder — never to a publicly accessible folder or personal Drive.
- Drive storage is explicitly **not** a substitute for the database backup strategy above; it is a distribution/archival convenience for a derived report, not a source of truth.

## 8. Offline / Shared-Device Rules — Approved

- The PWA never reports an offline financial submission (payment, income, expense) as successful until it has actually synchronized with and been verified by the server.
- Sensitive customer documents are not cached by the client on shared/public devices (no persistent local caching of KYC images; signed URLs are short-lived and not stored).

## 9. Vulnerability Response

- Dependencies are kept current and checked against known-vulnerability advisories as part of each phase's build step.
- Any discovered vulnerability in shipped code is fixed directly, not worked around by disabling the security control that exposed it (spec §37 "never disable security controls to bypass bugs").

## 10. Open Items

[`DECISIONS.md`](./DECISIONS.md): D-06 (backup retention/RTO/RPO targets), D-11 (full-Aadhaar capture vs. masked-only policy and retention/deletion rules), D-12 (MFA requirement for Owner/Admin — recommended but not yet approved).
