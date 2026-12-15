# Changelog

All notable changes to this project are documented here, phase by phase. Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [Phase 00] — 2026-12-15 — Architecture and Project Planning

### Added
- Project documentation structure under `docs/`: `MASTER_SPECIFICATION.md`, `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `BUSINESS_RULES.md`, `ACCOUNTING_RULES.md`, `UI_DESIGN_SYSTEM.md`, `USER_PERMISSIONS.md`, `SECURITY_POLICY.md`, `DEVELOPMENT_ROADMAP.md`, `TESTING_CHECKLIST.md`, `DECISIONS.md`, `PROJECT_STATUS.md`.
- Root project files: `CLAUDE.md`, `README.md`, `.env.example`.
- Proposed technology stack, application folder structure, module dependency map, API architecture, multilingual architecture, automation/Google Drive strategy, backup strategy, and indicative hosting cost categories.
- Full database ERD (mermaid, by domain) and data dictionary covering ~50 proposed tables across Organization/Property, Customers/Operations, Rent/Payments, Accounting, Staff/Vendors, Inventory/Maintenance, and Security/Automation.
- Business rules for rent calculation/billing (monthly/daily/manual), security deposits, notice periods, admission, transfer and check-out workflows.
- Double-entry accounting architecture: chart of accounts, the approved posting-rule table, additional proposed posting scenarios, and two worked examples.
- "Royal Executive" UI design system detail (colour tokens, typography, components, accessibility, responsive rules).
- Role/permission matrix for Owner, Admin, Manager, Staff.
- Security policy covering authentication, authorization, data protection, KYC/Aadhaar handling, audit logging, backup/recovery, and offline/shared-device rules.
- Phase 00–09 development roadmap with per-phase deliverables and exit criteria.
- Acceptance testing checklist expanding the 27 mandatory scenarios into checkable items.
- Decisions log with 12 open business/technical decisions (D-01…D-12) and 6 identified technical risks (R-1…R-6).

### Notes
- No application code, dependencies, or infrastructure were created in this phase — the repository was empty at the start of Phase 00, and the master specification calls for documentation only when that is the case.
- Phase 01 does not begin until the project owner approves this phase's deliverables and the open decisions relevant to it.
