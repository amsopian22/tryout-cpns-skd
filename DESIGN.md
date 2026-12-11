# DESIGN.md: Persiapan SKD CPNS 2026

## Design Read & Dials

Reading this as: CAT CPNS SKD exam preparation suite and learning hub for Indonesian civil-service applicants, in a calm institutional archival-paper and cobalt-ink style, dial ENERGY 1 / RHYTHM 2 / MOTION 1.

- **ENERGY 1 (Calm):** Exam candidates need sustained reading focus across 100+ questions without promotional glare or neon distraction.
- **RHYTHM 2 (Consistent with intentional breaks):** A featured flagship portal row leads secondary portals, passing-grade benchmarks use a clean horizontal rule band, achievement analytics sit in a structured summary panel, and YouTube references combine a comparison table with a creator grid.
- **MOTION 1 (Hover and focus transitions only):** No continuous loops or entrance animations that compete with exam timers and reading comprehension.

## Visual Identity & Motif

- **Palette (2 core neutrals + 1 deliberate accent):**
  - Core surfaces (Light): `#f8fafc` ground (archival paper), `#ffffff` cards, `#f1f5f9` subtle panels, `#0f172a` ink, `#475569` secondary text.
  - Core surfaces (Dark): `#0b1120` ground, `#111827` cards, `#1e293b` subtle panels, `#f8fafc` ink, `#cbd5e1` secondary text.
  - Brand Header Base: `#0f172a` deep slate navy with crisp text `#ffffff` (replacing decorative blue-purple gradients).
  - Deliberate Accent: Institutional Cobalt (`#1d4ed8` primary / `#1e3a8a` strong in light mode; `#2563eb` / `#93c5fd` in dark mode). Used selectively on primary CTAs, active navigation/tab state, progress fills, and focus rings.
  - Semantic State Colors (functional states only, all WCAG AA `>= 4.5:1`): Pass/Correct (`#166534` on `#dcfce7`, solid `#15803d`), Flagged/Warning (`#92400e` on `#fffbeb`, solid `#b45309`), Reset/Error (`#b91c1c` on `#fef2f2`, solid `#b91c1c`).
- **Identity Motif:** A solid `3px` cobalt bottom rule on the top bar and a crisp `4px` cobalt left edge on active session/combo callouts, echoing official paper-to-CAT examination sheets.

## Rationale Locks (R-31)

- **Why this color system:** Restraining cards to slate paper + one cobalt accent prevents 6-color visual fatigue during multi-hour study while guaranteeing >= 4.5:1 text contrast in both Light and Dark themes.
- **Why this layout hierarchy:** `Portal SKD CPNS 2026 Lengkap` spans full width as the primary 880-question full-simulation entry, while topic banks (100/50 questions) sit below in a narrower responsive grid; passing grades sit in a lightweight horizontal benchmark strip rather than another heavy card box.
- **Why this typography:** Native system sans stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) loads instantaneously offline under strict CSP (`font-src 'self'`), stays readable across Android/desktop, and uses `tabular-nums` for exam timers and scores plus `clamp()` scaling across viewports.
- **Why this border-radius & elevation scale:** Four deliberate radius steps (`4px` progress bars, `8px` tags/inputs, `10px` buttons/controls, `14px` major cards) distinguish element roles without `999px` capsule spam; flat `1px` borders carry structure so elevation shadows are omitted from resting cards.
- **Why clean text & tabular labels replace emojis:** Removing decorative emojis and `→` CTA arrows keeps headings, badges, and buttons scannable like an authentic CAT BKN test interface.
