# DESIGN.md: My Bank

## 1. Identity & Visual Direction
- **App name:** My Bank (Personal Savings Book, IDR).
- **UI language:** natural English; Rupiah format (`Intl.NumberFormat('id-ID')`).
- **Mood:** calm, mature, tidy, focused on readable money figures. White and clean, with teal and warm amber.
- **Anti-slop principles:**
  - No neon purple or blue gradients, no heavy glassmorphism or blur, no unnecessary bouncing animation.
  - No pale uppercase eyebrow text above page titles, and no identical icon boxes on every KPI card.
  - Every visual element must help read the balance or budget, or record a transaction.
  - Avoid duplicated information (for example, the month picker appears only once where it is relevant).

## 2. Typography (Offline, System Sans-Serif)
No external or CDN fonts, so text stays sharp and works offline.

```css
--font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

- **Money figures (required):** `font-variant-numeric: tabular-nums;` on all Rupiah amounts, tables, charts, and percentages.
- **Fluid sizes:**
  - Page title: `clamp(1.375rem, 2.5vw, 1.75rem)`, weight `700`, letter-spacing `-0.02em`.
  - `Available Balance`: `clamp(1.75rem, 5vw, 2.5rem)`, weight `700`, line-height `1.1`.
  - Companion KPI figures: `clamp(1.125rem, 2.5vw, 1.375rem)`, weight `600`.
  - Body and labels: `0.9375rem` (15px) on phones. Inputs at least `16px` to prevent iOS Safari auto-zoom.
  - Secondary text and captions: at least `0.8125rem` (13px).

## 3. Colour Palette & Themes (Default: `Light`)
All colours are CSS variables on `:root` (Light) and `[data-theme="dark"]` (plus `@media (prefers-color-scheme: dark)` for `system`).

### Light
```css
:root {
  --bg-canvas: #FFFFFF;          /* clean white */
  --bg-surface: #FFFFFF;         /* cards and modals */
  --bg-surface-muted: #F1F2F4;   /* hover, secondary input, progress track */
  --bg-sidebar: #FFFFFF;         /* sidebar and bottom bar */
  --text-sidebar: #17232B;
  --text-sidebar-muted: #4D5E69;
  --sidebar-active-bg: #E3F2F0;  /* soft teal */
  --sidebar-active-text: #135F5A;

  --text-primary: #17232B;
  --text-secondary: #4D5E69;
  --border-subtle: #E6E8EB;

  --accent-primary: #1D7A74;     /* teal: income, safe, primary button */
  --accent-primary-soft: #E3F2F0;
  --accent-warning: #B8822E;     /* amber: budget 80% to 100% */
  --accent-warning-soft: #FBF1DF;
  --accent-warning-text: #8A5F1C; /* darker amber for text and bars, passes contrast on white */
  --accent-danger: #B8423A;      /* brick red: expense, over budget */
  --accent-danger-soft: #FBEAE8;
}
```

### Dark (layered, not pure black)
```css
[data-theme="dark"] {
  --bg-canvas: #0F1A22;
  --bg-surface: #172630;
  --bg-surface-muted: #203340;
  --bg-sidebar: #0B141A;
  --text-sidebar: #E4ECF1;
  --text-sidebar-muted: #8FA4B2;
  --sidebar-active-bg: #143331;
  --sidebar-active-text: #7FD6CC;

  --text-primary: #EDF2F5;
  --text-secondary: #A2B3BE;
  --border-subtle: #2A3D4A;

  --accent-primary: #38B2A6;
  --accent-primary-soft: #143331;
  --accent-warning: #E0AB56;
  --accent-warning-soft: #332917;
  --accent-danger: #E06C65;
  --accent-danger-soft: #361C1B;
}
```

## 4. Layout & Responsive Navigation
- **Five sections (per `spec.md`):** `Home`, `Transactions`, `Goals`, `Loans`, `Settings`.
- **Desktop (`>= 768px`):**
  - Fixed left sidebar (`240px`) with the **My Bank** brand, five menu items, and a green-dot `Saved on this device` indicator at the bottom.
  - Main content with `max-width: 1120px` and generous padding (`24px` to `32px`).
- **Phone (`< 768px`, including iPhone 17):**
  - Bottom bar: `Home`, `Transactions`, `+`, `Goals`, `Loans`. `Settings` opens from the icon at the top right of Home and closes with `×`. Use `padding-bottom: env(safe-area-inset-bottom);`.
  - **`+` button:** centre of the bottom bar (`56x56px`, `--accent-primary`). Tap for a new transaction, hold for goal and loan options.
  - No horizontal scrolling from `360px` up.

## 5. Components & Density
- **Radius:** cards `14px`, buttons and inputs `10px`, chips `999px`.
- **Shadow:** thin (`0 1px 3px rgba(15, 26, 34, 0.06)`); prefer `1px solid var(--border-subtle)`.
- **Touch targets:** at least `44px x 44px` for all buttons, menu items, loan checkboxes, and actions.
- **Motion:** CSS and the View Transitions API only, no libraries or bouncing. All off with Reduce Motion.
- **Home Screen icon:** embedded in `index.html` as a data URI.
- **Rupiah figures** never break across lines; cards wrap instead.
- **`Available Balance` card (Home):** soft teal background.
  - One large figure (red if negative).
  - Just below it, two short lines: `Locked savings: Rp ...` and `Active loans: Rp ...`.
- **Reversible loan checklist (`Loans`):**
  - A newly ticked item in `Active` stays in place, struck through, with a `Marked as paid` badge.
  - An unticked item in `Paid` stays temporarily with a `Marked as unpaid` badge.
  - A bottom toast (above the bar on phones) lasts about 6 seconds with a high-contrast **Undo** button.

## 6. Charts (Pure SVG, Rupiah Friendly)
- **Donut (spending breakdown):**
  - The centre shows a **shortened** total (for example `Rp 2.7M` or `Rp 450K`).
  - Legend beside it (desktop) or below (phone) with **full category name, percentage, and full Rupiah amount**.
- **Bar chart (income vs expenses, last 6 months):**
  - Two bars per month: income (`--accent-primary`) and expenses (`--accent-warning` or `--accent-danger`).
  - Short Rupiah labels on the Y axis (`0`, `500K`, `2M`).
  - A friendly empty state when there is no data.

## 7. Quality Checklist (iOS & Accessibility)
- All inputs have at least `font-size: 16px`.
- Visible keyboard focus (`outline: 2px solid var(--accent-primary)`).
- Primary and secondary text stay readable in both light and dark modes.
