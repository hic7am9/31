# Project memory

## Product intent & audience

- Arabic-language hospitality/booking management app (Vite + React): جدول عمل (work schedule) for apartments/شقق, with bookings, check-in/check-out, cleaning, undo history, and notifications. Internal staff audience.

## Brand personality & voice

- Arabic UI; assistant responds in Arabic with clear structured summaries of changes.

## Visual design & UX direction

- Work schedule table shows apartments in list and grid-card views; no calendar icons / next-booking markers anywhere (removed per user preference, incl. per-apartment calendar shortcut).
- Notifications: bell icon in top bar with count badge, check-ins only; summary/copy sheet includes a check-in section alone.
- Splash screen kept but must be brief (<1s); avoid double loading screens.

## Decisions, constraints & rationale

- Backend: Supabase. A missing config file caused `supabaseUrl is required` — restored from the GitHub repo; config must always be present.
- Performance fixes applied: queries fetch only active bookings + latest 500 archive records (not unbounded); apartment↔booking joins use an instant index/map instead of repeated linear search. Keep queries bounded in future work.
- Undo button/keyboard shortcut (Ctrl+Z) must always work, even while typing in input fields — deliberately.
- Notifications reduced to check-ins only; checkout-today and needs-cleaning lists removed from panel and badge counts.
- Security note: repo is public and contains Supabase keys — user advised to rotate them; treat them as exposed.
- Build verified passing after changes.

## Open questions & assumptions

- Project continued from an imported GitHub codebase; some repo details still partially unknown.
- Assumption: user may request further undo/notification tweaks; no per-apartment calendar access remains in schedule — confirm if needed elsewhere.
- Awaiting user feedback on whether startup/navigation speed is now acceptable.