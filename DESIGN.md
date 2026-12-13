# DESIGN.md: Persiapan SKD CPNS 2026

## Design Read & Dials

Reading this as: CAT CPNS SKD exam preparation suite and learning hub for Indonesian civil-service applicants, in a calm institutional archival-paper and cobalt-ink style, dial ENERGY 1 / RHYTHM 2 / MOTION 1.

- **ENERGY 1 (Calm):** Exam candidates need sustained reading focus across 100+ questions without promotional glare or neon distraction.
- **RHYTHM 2 (Consistent with intentional breaks):** The hub alternates a bordered active-session/quick-start band, a lightweight 3-step horizontal study path strip, grouped portal rows (2-column tryouts led by a featured flagship entry, 3-column subtest banks, full-width horizontal numerik focus banner), an architectural horizontal-rule Passing Grade & Kisi-Kisi strip, a structured achievement analytics card, and a YouTube reference table + creator grid.
- **MOTION 1 (Hover and focus transitions only):** No continuous loops or entrance animations that compete with exam timers and reading comprehension. Smooth scrolling respects `prefers-reduced-motion: reduce`.

## Visual Identity & Motif

- **Palette (2 core neutrals + 1 deliberate accent):**
  - Core surfaces (Light): `#f8fafc` ground (archival paper), `#ffffff` cards, `#f1f5f9` subtle panels, `#eff6ff` cobalt tint (`--tag-bg`), `#0f172a` ink, `#475569` secondary text.
  - Core surfaces (Dark): `#0b1120` ground, `#111827` cards, `#1e293b` subtle panels, `#172554` cobalt tint (`--tag-bg`), `#f8fafc` ink, `#cbd5e1` secondary text.
  - Brand Header Base: `#0f172a` deep slate navy (`#090e1a` in dark mode) with crisp text `#ffffff` (replacing decorative blue-purple gradients).
  - Deliberate Accent: Institutional Cobalt (`#1d4ed8` primary / `#1e3a8a` strong in light mode; `#2563eb` / `#93c5fd` in dark mode). Used selectively on primary CTAs, active navigation/tab state, progress fills, and `3px` `:focus-visible` outlines.
  - Semantic State Colors (functional states only, all WCAG AA `>= 4.5:1` in Light and Dark):
    - Pass/Correct: Light `#166534` on `#dcfce7` (border `#15803d`); Dark `#bbf7d0` on `#052e16` (border `#22c55e`).
    - Flagged/Ragu-Ragu: Light `#92400e` on `#fffbeb` (border `#b45309`); Dark `#fde68a` on `#451a03` (border `#d97706`). Never use hardcoded inline `#fff` backgrounds on flag buttons.
    - Reset/Error/YouTube CTA: Light `#b91c1c` on `#fef2f2` (border `#b91c1c`); Dark `#fecaca` on `#450a0a` (border `#f87171`); solid hover background `--danger-solid: #b91c1c` with `#ffffff` text (`6.47:1` in both themes).
- **Identity Motif:** A solid `3px` cobalt bottom rule on the top bar and a crisp `4px` cobalt left edge on active session, featured portal, and combo callouts, echoing official paper-to-CAT examination sheets.

## Canonical SKD CPNS 2026 Taxonomy

All 7 portals display consistent official CPNS 2026 labels while preserving existing `localStorage` achievement keys (`skd2026_ach_v1`):

- **TWK** (30 soal, PG Min. 65 / Maks 150, +5 / 0): `Nasionalisme`, `Integritas`, `Bela Negara`, `Pilar Negara` (Pancasila, UUD 1945, NKRI, Bhinneka Tunggal Ika), `Bahasa Negara`.
- **TIU** (35 soal, PG Min. 80 / Maks 175, +5 / 0):
  - `Verbal`: Analogi, Silogisme, Analitis & Pemahaman Informasi (termasuk Penalaran Induktif).
  - `Numerik`: Berhitung, Deret, Perbandingan Kuantitatif, Soal Cerita, Kecukupan Data.
  - `Figural`: Analogi, Serial, Penalaran Matriks 3x3.
- **TKP** (45 soal, PG Min. 166 / Maks 225, skor 1-5): `Pelayanan Publik`, `Jejaring Kerja`, `Sosial Budaya`, `TIK & Keamanan Informasi`, `Profesionalisme`, `Anti-Radikalisme`.

## Shared Quiz CAT & Hub UX Conventions

To make all 6 quiz portals and `index.html` feel like one cohesive CAT BKN preparation suite:

1. **Keyboard Shortcuts (Quiz Portals):** `A`-`E` or `1`-`5` to pick an option, `ArrowLeft` / `ArrowRight` to move between questions, and `F` to toggle `Ragu-Ragu` (strictly guarded when focus is in an input/textarea/select or when a modal is open). Display a compact shortcut hint on desktop viewports.
2. **Tandai Ragu-Ragu & Nav Grid Filters:** Persist per-question `flagged` state in `localStorage`; provide nav-grid filter pills (`Semua`, `Belum Dijawab`, `Ragu-Ragu`, plus quick `TWK` / `TIU` / `TKP` jumps on 110-soal tryout portals) with live counts and clear empty states.
3. **Finish Confirmation:** Confirm before ending a quiz/tryout whenever unanswered or flagged items remain, showing exact counts (`Dijawab`, `Belum Dijawab`, `Ragu-Ragu`).
4. **Mode Belajar vs Mode Ujian (Tryout Portals):** Mode Belajar locks and shows explanation immediately; Mode Ujian mirrors CAT BKN (allows changing answers before clicking Selesai Ujian) and provides a full post-exam Review Pembahasan filterable by Semua / Salah / Subtes.
5. **Cross-Portal State & Theme Sync:** Theme (`skd2026_theme_v1`), resume metadata (`skd2026_last_v1`), portal progress (`skd2026_*_v1`), and achievements (`skd2026_ach_v1`) stay synced across `storage`, `pageshow`, and `visibilitychange` events.
6. **Accessibility Baseline:** Skip-to-content link, unbroken heading hierarchy (`h1` -> `h2` -> `h3`), `role="progressbar"` on progress tracks, `>= 44px` touch targets, `3px` `:focus-visible` rings, crisp SVG readability in Light & Dark modes, and zero horizontal overflow down to `375px`.

## Rationale Locks (R-31)

- **Why this color system:** Restraining cards to slate paper + one cobalt accent prevents 6-color visual fatigue during multi-hour study while guaranteeing `>= 4.5:1` text and hover contrast in both Light and Dark themes.
- **Why this layout hierarchy:** Grouping portals into `Simulasi Tryout CAT 110 Soal` (led by `Portal SKD CPNS 2026 Lengkap`), `Latihan per Subtes (Bank 100 Soal)`, and `Fokus Materi Numerik` (full-width horizontal banner) eliminates orphaned grid slots and clarifies where each candidate should start alongside the 3-step `Alur Belajar Disarankan` strip.
- **Why this typography:** Native system sans stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) loads instantaneously offline under strict CSP (`font-src 'self'`), stays readable across Android/desktop, and uses `tabular-nums` for exam timers and scores plus `clamp()` scaling across viewports.
- **Why this border-radius & elevation scale:** Four deliberate radius steps (`4px` progress bars, `8px` tags/inputs, `10px` buttons/controls, `14px` major cards) distinguish element roles without `999px` capsule spam; flat `1px` borders carry structure so elevation shadows are omitted from resting cards.
- **Why clean text & tabular labels replace emojis:** Removing decorative emojis and `->` CTA arrows keeps headings, badges, and buttons scannable like an authentic CAT BKN test interface.
