# User Roles and Permissions — HR PG and Hostel

Status: four roles are **Approved** ([`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §29). The granular permission codes and the exact matrix below are **Proposed**, to be refined as each module is built, but the model — permissions configurable independently of role names, enforced server/DB-side — is approved and non-negotiable.

## 1. Model

- `roles` are named containers (Owner, Admin, Manager, Staff by default, `is_system = true`); an organization may add custom roles later without code changes.
- `permissions` are fine-grained, stable codes (e.g. `payments.create`, `reports.financial.view`), grouped by module.
- `role_permissions` maps roles to permissions — editable by an Owner/Admin from **More → User Management**, so permissions are not hardcoded to role names in application logic.
- `user_branches` scopes which branches a given user (other than Owner) may act on at all, independent of what permissions they hold.
- Enforcement is **always** server-side (every Server Action/Route Handler checks `has_permission(user, code)` and branch scope before touching data) **and** DB-side (RLS policies reference the same `role_permissions`/`user_branches` tables) — never UI-only (hidden/disabled buttons are a UX convenience, not a security control).

## 2. Role Summaries (Approved scope)

| Role | Scope |
|---|---|
| **Owner** | All branches; full accounting; manage users/permissions; business settings; all financial reports; backups; authorized financial corrections; audit logs. |
| **Admin** | Assigned operational/administrative functions; permitted branches; approved customer/property functions; financial functions per configured permissions. |
| **Manager** | Assigned branches; admissions; rent collection; income/expense entry; check-outs; maintenance; permitted branch reports. |
| **Staff** | Only specifically assigned functions; routine entries; limited customer info; no unrestricted financial reports; no unrestricted KYC access; no unrestricted deletion/reversal rights. |

## 3. Permission Matrix (Proposed baseline — adjustable per organization)

Legend: ✅ default-on · ➖ configurable (off by default) · ❌ never (not offered even as a toggle, by design).

| Module / Action | Owner | Admin | Manager | Staff |
|---|---|---|---|---|
| **Property** |
| View branches/rooms/beds | ✅ | ✅ | ✅ (own branches) | ✅ (own branches) |
| Create/edit branch | ✅ | ➖ | ❌ | ❌ |
| Create/edit floor, room, bed | ✅ | ✅ | ➖ | ❌ |
| Delete room/bed (only if no active allocation) | ✅ | ➖ | ❌ | ❌ |
| **Customers** |
| View customer list/profile (own branch) | ✅ | ✅ | ✅ | ✅ |
| View full KYC / Aadhaar document | ✅ | ➖ | ➖ | ❌ |
| Create inquiry / booking | ✅ | ✅ | ✅ | ✅ |
| Create admission | ✅ | ✅ | ✅ | ➖ |
| Room/branch transfer | ✅ | ✅ | ✅ | ❌ |
| Check-out / settlement | ✅ | ✅ | ✅ | ❌ |
| **Accounts** |
| Collect rent / record payment | ✅ | ✅ | ✅ | ✅ |
| Record income / expense | ✅ | ✅ | ✅ | ➖ |
| View ledgers (own branch) | ✅ | ✅ | ✅ | ➖ |
| View consolidated / cross-branch ledgers | ✅ | ➖ | ❌ | ❌ |
| Financial reversal / correction | ✅ | ➖ (requires confirm) | ❌ | ❌ |
| Refund processing | ✅ | ➖ (requires confirm) | ➖ (requires confirm) | ❌ |
| Lock/unlock financial period | ✅ | ➖ | ❌ | ❌ |
| **Reports** |
| Operational reports (own branch) | ✅ | ✅ | ✅ | ➖ |
| Financial reports (own branch) | ✅ | ✅ | ➖ | ❌ |
| Consolidated / all-branch reports | ✅ | ➖ | ❌ | ❌ |
| Export PDF/Excel | ✅ | ✅ | ✅ | ➖ |
| **Staff / Vendors / Inventory / Maintenance** |
| Manage staff, attendance, salary | ✅ | ➖ | ➖ (own branch) | ❌ |
| Manage vendors / property owners | ✅ | ➖ | ➖ | ❌ |
| Manage inventory / assets | ✅ | ➖ | ➖ (own branch) | ➖ (stock movement entry only) |
| Log / assign complaints | ✅ | ✅ | ✅ | ✅ (log only) |
| **Administration** |
| Manage users & permissions | ✅ | ➖ (scoped, never self-elevate) | ❌ | ❌ |
| Manage application settings | ✅ | ➖ | ❌ | ❌ |
| View audit logs | ✅ | ➖ | ❌ | ❌ |
| Manage backups / restore | ✅ | ❌ | ❌ | ❌ |

Notes:
- "➖" means the Owner/Admin can toggle it on for a given role or individual user via the permission matrix UI — it is never hardcoded as always-off, except the ❌ rows, which are structurally excluded (e.g. Staff never gets backup/restore, regardless of configuration, because that action is Owner-only by design, not by a togglable permission).
- An Admin can never grant themselves or another Admin a permission they do not already hold (no self-elevation), enforced server-side.

## 4. Sensitive-Data Access Rules (Approved)

- Full KYC/Aadhaar documents: access requires the `customers.kyc.view` permission (off by default for Staff) and every access is written to `document_access_logs` (spec §31–32).
- Audit logs themselves never contain KYC values or credentials — only safe before/after values (see [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) §2.7).

## 5. Branch Scoping

- Owner implicitly has every branch.
- Admin/Manager/Staff are explicitly granted branches via `user_branches`; a user with no row for a branch cannot see or act on that branch's data at all, at both the API layer and via RLS — not merely filtered out of a dropdown.

## 6. Open Items

The exact permission-code list (module-by-module) is finalized as each module's Phase is implemented, since a permission for a feature that doesn't exist yet has nothing to enforce. This document is updated at the end of each phase to add that phase's real permission codes, per the Development Rules in [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §37.
