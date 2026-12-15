# UI Design System — "Royal Executive"

Status: **Approved** theme identity and colours (from [`MASTER_SPECIFICATION.md`](./MASTER_SPECIFICATION.md) §3); component/token implementation below is **Proposed**, built on Tailwind CSS + shadcn/ui per [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## 1. Identity

Premium, professional, restrained. Clean and consistent layout; minimal animation; no heavy gradients or decoration; consistent spacing/typography; accessible contrast; responsive mobile/tablet/desktop; fast; reusable components; consistent forms, tables, buttons, navigation.

## 2. Colour Tokens

| Token | Hex | Usage |
|---|---|---|
| `color-navy` (Midnight Navy) | `#16243D` | Sidebar, primary navigation, primary text |
| `color-gold` (Champagne Gold) | `#C6A66B` | Primary action buttons, selected navigation (paired with dark text for contrast) |
| `color-pearl` (Pearl White) | `#F8F9FC` | App background |
| `color-surface` | `#FFFFFF` / `#F8F9FC` | Cards |
| `color-success` | semantic green, accessible contrast | Status only, never the sole signal |
| `color-warning` | semantic amber | " |
| `color-error` | semantic red | " |
| `color-info` | semantic blue | " |

**Rule:** semantic colours are used only where operationally necessary (statuses, alerts); information is never conveyed by colour alone — every status also carries an icon or text label (important for colour-blind accessibility and for the occupancy/bed-status grid, which is colour **and** label coded).

Gold-on-dark-text pairing is verified for WCAG AA contrast before being used for button labels; where contrast fails, button text uses Midnight Navy rather than white on gold.

## 3. Typography

- Primary font: **Plus Jakarta Sans** (Latin).
- Compatible Gujarati font (e.g. a Noto Sans Gujarati–class family) and Devanagari font (e.g. a Noto Sans Devanagari–class family), selected and verified for PDF-embedding in the Phase 01 spike referenced in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §6.
- Type scale (proposed): `text-xs 12` / `sm 14` / `base 16` / `lg 18` / `xl 20` / `2xl 24` / `3xl 30` — used consistently via Tailwind config, never ad hoc pixel values in components.
- Numerals (money, dates) use tabular figures for table alignment.

## 4. Layout

- Sidebar (Midnight Navy) holds the six top-level sections (Dashboard, Property, Customers, Accounts, Reports, More) — collapses to a bottom nav or drawer on mobile.
- Header: branch selector, global search, language switcher, quick actions, user menu, notifications.
- Content area: Pearl White background, white/Pearl cards with consistent padding (`p-4`/`p-6`) and radius.
- Consistent spacing scale (4px base unit: 4/8/12/16/24/32/48).
- Grid breakpoints: mobile (<640px, single column, bottom nav), tablet (640–1024px, collapsible sidebar), desktop (≥1024px, persistent sidebar).

## 5. Core Components (shadcn/ui, themed)

| Component | Usage notes |
|---|---|
| Button | Primary = Gold fill / Navy text; Secondary = Navy outline; Destructive = semantic error colour, requires confirm step for reversal/refund actions |
| Data table | Server-side pagination/sort/filter always; sticky header; row actions menu; empty/loading/error states standardized |
| Form | Label above field, inline validation message below, required-field marker, consistent field spacing; multi-step forms (admission) keep state across steps and across a language switch |
| Card / Stat tile | Used for dashboard metrics; each links to its underlying filtered list per spec §21 |
| Status badge | Colour + icon + text label, never colour alone |
| Bed/Room grid | Visual availability screen: colour-+-icon coded by status (Vacant/Occupied/Reserved/Maintenance/Inactive), click opens a detail panel |
| Modal/Sheet | Used for quick actions (Collect Rent, Add Expense) to avoid full navigation |
| Toast | Non-blocking confirmation of save/error, auto-dismiss, always paired with an accessible live-region announcement |
| Language switcher | Header-level, persists preference, never discards unsaved form state (see [`ARCHITECTURE.md`](./ARCHITECTURE.md) §6) |

## 6. Accessibility

- Minimum AA contrast for all text/background pairs, verified for both brand colours against Pearl White and Midnight Navy.
- All interactive elements keyboard-reachable and labeled (no icon-only buttons without `aria-label`).
- Forms: associated labels, error messages linked via `aria-describedby`.
- No information conveyed by colour alone (status badges, bed grid, charts in dashboard/reports — see dataviz guidance for any charts added in later phases).

## 7. Performance

- Server-side filtering/pagination for every list (never "load all, filter in browser" — spec §34).
- Route-level code splitting; heavy report/export code loaded on demand.
- Images/icons optimized; Lucide icons tree-shaken.
- Skeleton loading states for tables/cards rather than full-page spinners.

## 8. Responsive Rules

- Admission screen: three sections render as a single scrollable flow on mobile, a tabbed or wizard layout optional on desktop — but it must remain usable as "single-screen admission" per spec §34, not a multi-page wizard that increases clicks.
- Tables degrade to stacked cards below the tablet breakpoint for the most frequently used lists (customers, rent charges, payments).
- Bed/room availability grid reflows from a dense grid (desktop) to a scrollable list grouped by floor (mobile).

## 9. Do Not

- No ERP branding anywhere.
- No excessive gradients, drop shadows, or decorative illustration.
- No animation beyond subtle, short transitions (hover/focus states, toast enter/exit) — no looping or attention-grabbing motion.
- No dense, unlabeled icon-only navigation.
