---
version: alpha
name: lala-admin
description: A neutral, data-dense admin design system for back-office UIs (forms, tables, charts, modals). The system anchors on a warm off-white canvas (#f5f5f0) with Pretendard sans throughout — no product shell branding in the catalog layer. Brand voltage comes from a dual-action model — green save/action (#5ec284) for form commits, blue accent (#0080ec) for list CTAs and links — plus AG Grid Quartz tables with 12px rounded chrome. Form patterns use horizontal label/control rows (220px label column, #f5f5f0 label fill) inside 12px bordered cards. Danger delete uses coral-red (#f75e54) with #fff0ef hover fill. Chart palette reuses accent blue and action green with lime secondary tones.

colors:
  canvas: "#f5f5f0"
  surface: "#ffffff"
  surface-label: "#f5f5f0"
  surface-sidebar: "#ffffff"
  surface-alt: "#fafaf6"
  ink: "#1a1e2d"
  ink-title: "#062a3a"
  ink-secondary: "#4b5375"
  ink-muted: "#7d829b"
  ink-placeholder: "#aeb4c9"
  ink-disabled: "#4b5375"
  on-inverse: "#ffffff"
  palette-muted: "#cad979"
  accent: "#0080ec"
  action: "#5ec284"
  action-modal: "#1a1a1a"
  border: "rgba(0, 0, 0, 0.15)"
  border-strong: "rgba(0, 0, 0, 0.25)"
  danger: "#f75e54"
  danger-bg: "#fff0ef"
  success: "#5ec284"
  chart-1: "#0080ec"
  chart-2: "#5ec284"
  chart-3: "#cad979"
  chart-4: "#96cf7b"
  focus-ring: "rgba(0, 128, 236, 0.35)"
  overlay: "rgba(26, 26, 26, 0.72)"

typography:
  page-title:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.5px
  section-title:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  body-md:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-lg:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.1px
  label-md:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  button-lg:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.1px
  button-md:
    fontFamily: "Pretendard, Arial, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.1px

rounded:
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  pill: 999px

spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px
  4xl: 48px
  screen-gap: 48px
  form-row-min: 64px
  label-col: "min(220px, 42%)"

components:
  button-save:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-inverse}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    height: 48px
    minWidth: 160px
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-inverse}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    height: 40px
  button-modal-primary:
    backgroundColor: "{colors.action-modal}"
    textColor: "{colors.on-inverse}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    height: 48px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-secondary}"
    borderColor: "{colors.border-strong}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    height: 48px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
    borderColor: "{colors.danger}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    height: 48px
  button-danger-hover:
    backgroundColor: "{colors.danger-bg}"
    textColor: "{colors.danger}"
    borderColor: "{colors.danger}"
  text-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    height: 40px
    padding: "10px 12px"
    borderColor: "{colors.border}"
  textarea-wrap:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.border}"
    rounded: "{rounded.xs}"
    minHeight: 128px
  form-card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.border}"
    rounded: "{rounded.md}"
  form-label-cell:
    backgroundColor: "{colors.surface-label}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.label-md}"
    width: "{spacing.label-col}"
  data-table-chrome:
    backgroundColor: "{colors.surface}"
    borderColor: "#e1e4ef"
    rounded: "{rounded.md}"
    headerBackground: "{colors.surface-label}"
    headerText: "{colors.ink-muted}"
  catalog-nav-item-active:
    borderLeftColor: "{colors.accent}"
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
  search-field:
    backgroundColor: "{colors.surface}"
    borderColor: "#e1e4ef"
    rounded: "{rounded.sm}"
    height: 48px
    width: 320px
  badge-pill:
    backgroundColor: "{colors.surface-label}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
  modal-overlay:
    backgroundColor: "{colors.overlay}"
  stat-card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.border}"
    rounded: "{rounded.lg}"
---

## Overview

Lala Admin is a **portable Layer-1 design system** for data-heavy admin UIs (forms, tables, charts, modals, catalogs). It is intentionally **not** a product app shell — no branded sidebar routes, no domain copy. The catalog organizes components by name (Button, FormGrid, DataTable) so multiple projects can share CSS tokens and patterns.

The base atmosphere is a **warm off-white canvas** (`{colors.canvas}` — #f5f5f0) with **Pretendard** sans at 14px body density. Page titles run 40px / 700 with -0.5px tracking. The system feels operational: forms, grids, charts, modals — not marketing.

Brand voltage comes from a **dual-action color model**:
1. **Action green** (`{colors.action}` — #5ec284) — Save buttons, success, chart-2
2. **Accent blue** (`{colors.accent}` — #0080ec) — Add CTAs, active nav, links, chart-1

**Danger coral** (`{colors.danger}` — #f75e54) is reserved for Delete — outline default, `{colors.danger-bg}` (#fff0ef) on hover.

**Key Characteristics:**
- Warm canvas + white surfaces; borders use `{colors.border}` rgba black 15%, not cool gray hairlines
- Horizontal **FormGrid** — label column left (#f5f5f0), control column right, 64px row min-height
- **AG Grid Quartz** data tables — `.lala-data-table` + `.lala-ag-grid`, 12px outer radius, muted header #7d829b
- Three button intents: Save (green), Add (blue), Modal confirm (near-black)
- Component catalog shell — 260px doc nav + independent scroll main area
- CSS-only portable layer — `--lala-*` tokens, `.lala-*` classes, no React package required

## Colors

### Canvas & Surface
- **Canvas** (`{colors.canvas}` — #f5f5f0): Page/catalog background floor
- **Surface** (`{colors.surface}` — #ffffff): Cards, inputs, sidebar, table chrome
- **Surface Label** (`{colors.surface-label}` — #f5f5f0): FormGrid label column fill
- **Surface Alt** (`{colors.surface-alt}` — #fafaf6): Subtle band variation

### Text (UI typography — separate from palette swatch `palette-muted`)
- **Ink** (`{colors.ink}` — #1a1e2d): Body, table cells, control text
- **Ink Title** (`{colors.ink-title}` — #062a3a): Brand-level title accent (legacy save intent)
- **Ink Secondary** (`{colors.ink-secondary}` — #4b5375): Secondary buttons, chart axis helpers
- **Ink Muted** (`{colors.ink-muted}` — #7d829b): Form labels, table headers, captions
- **Ink Placeholder** (`{colors.ink-placeholder}` — #aeb4c9): Input/textarea placeholder, italic

### Brand Palette (catalog swatches)
- **Accent** (`{colors.accent}` — #0080ec): Links, Add button, active catalog nav
- **Action** (`{colors.action}` — #5ec284): Save button, success semantic
- **Palette Muted** (`{colors.palette-muted}` — #cad979): Decorative/chart-3 lime — not `{colors.ink-muted}`

### Semantic
- **Danger** (`{colors.danger}` — #f75e54): Delete border/text
- **Danger BG** (`{colors.danger-bg}` — #fff0ef): Delete hover fill
- **Success** (`{colors.success}` — #5ec284): Same as action green

### Charts
- **Chart 1** — `{colors.chart-1}` #0080ec (accent blue)
- **Chart 2** — `{colors.chart-2}` #5ec284 (action green)
- **Chart 3** — `{colors.chart-3}` #cad979 (palette muted)
- **Chart 4** — `{colors.chart-4}` #96cf7b (soft green)

## Typography

### Font Family
**Pretendard** (CDN) with `Arial, Helvetica, sans-serif` fallback. Single sans stack for all UI — no display/body split.

### Hierarchy

| Token | Size | Weight | Line Height | Use |
|---|---|---|---|---|
| `{typography.page-title}` | 40px | 700 | 1.3 | Screen h1, catalog section titles |
| `{typography.section-title}` | 24px | 700 | 1.3 | Sub-section heads |
| `{typography.body-lg}` | 16px | 400 | 1.5 | Search field input, comfortable forms |
| `{typography.body-md}` | 14px | 400 | 1.5 | Default body, inputs, table cells |
| `{typography.label-md}` | 14px | 500 | 1.5 | FormGrid labels |
| `{typography.caption}` | 12px | 500 | 1.3 | Textarea counter, badge micro |
| `{typography.button-lg}` | 16px | 500 | 1.0 | Save, Cancel, Delete, Modal |
| `{typography.button-md}` | 14px | 500 | 1.0 | Add, Upload, inline actions |

### Principles
- Placeholders are **italic** at `{colors.ink-placeholder}`
- DB read-only values use `.lala-control-text` — never fake disabled inputs
- Page title letter-spacing `-0.5px`; button labels `-0.1px`

## Layout

### Spacing System
- **Base unit:** 4px
- **Tokens:** `{spacing.xs}` 4 · `{spacing.sm}` 8 · `{spacing.md}` 12 · `{spacing.lg}` 16 · `{spacing.xl}` 20 · `{spacing.2xl}` 24 · `{spacing.3xl}` 32 · `{spacing.4xl}` 48
- **Screen gap:** `{spacing.screen-gap}` (48px) between major blocks
- **Form control padding:** 4px vertical × 16px horizontal inside `.lala-form-control` (matches all field types)
- **Form row min-height:** `{spacing.form-row-min}` (64px) for single-line rows; multiline rows stretch textarea to fill

### Grid & Shell
- **Catalog nav width:** 260px, independent vertical scroll
- **Content max:** 960px catalog sections; stacked forms up to 1114px
- **Label column:** `min(220px, 42%)` in FormGrid
- **Search field:** 320×48px, 8px radius

### Whitespace Philosophy
Operational density over editorial air. Form rows are compact (64px). Data tables and charts get the vertical space. Catalog preview cards use 32px internal padding.

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| Flat | Border only `{colors.border}` | Form cards, inputs, tables |
| Preview card | 1px border + white fill | Catalog component demos |
| Modal | `{colors.overlay}` + sheet shadow | Bottom sheet / dialog |
| Segment track | `#f5f5f0` inset pill | Segmented tabs |

Shadows are minimal (`{colors.focus-ring}` on focus). Depth comes from surface contrast (canvas vs white card), not drop shadows.

## Shapes

| Token | Value | Use |
|---|---|---|
| `{rounded.xs}` | 6px | Inputs, textarea, small buttons |
| `{rounded.sm}` | 8px | Buttons, search field |
| `{rounded.md}` | 12px | Form cards, data table outer chrome |
| `{rounded.lg}` | 16px | Simple HTML tables, stat cards |
| `{rounded.pill}` | 999px | Badges, status pills |

## Components

### Buttons

**`button-save`** — `{colors.action}` green fill, white text, 48px height, `{rounded.sm}`. Form footer primary.

**`button-accent`** — `{colors.accent}` blue fill, white text, 40px height. List toolbar Add actions.

**`button-modal-primary`** — `{colors.action-modal}` near-black, 48px. Modal confirm.

**`button-secondary`** — White fill, `{colors.border-strong}` border, `{colors.ink-secondary}` text. Cancel.

**`button-danger`** — White fill, `{colors.danger}` border + text. Hover → `{colors.danger-bg}` background. Delete only.

**`button-upload` / `button-xs`** — 40px / 32px secondary variants for inline actions.

### FormGrid

**`form-card`** — `{rounded.md}` bordered card, overflow hidden.

**`form-label-cell`** — Left column, `{colors.surface-label}` background, `{colors.ink-muted}` 14px/500.

**`form-control`** — Right column, 4×16px padding; children (input, select, textarea-wrap) width 100%.

**`text-input`** — 40px height, `{rounded.xs}`, placeholder italic.

**`textarea-wrap`** — Flex column, fills multiline row height; inner textarea 12px padding; counter 12px bottom-right.

**`select-wrap`** — 40px native select with chevron area, no default appearance.

### DataTable (AG Grid)

**`data-table-chrome`** — `.lala-data-table.lala-ag-grid.ag-theme-quartz`. Outer 12px radius, header `{colors.ink-muted}`, cell padding 11×16×14, wrapText + autoHeight default. Pagination centered; page size left; summary right.

**`table-panel`** — List toolbar pattern: Total count (accent blue) + 320px search field + grid below.

### Navigation & Tabs

**`catalog-nav-item-active`** — 3px left `{colors.accent}` bar, canvas background.

**Line tabs** — 2px underline active state.

**Segmented tabs** — `{colors.surface-label}` track, white active pill with shadow.

### Feedback

**`modal-overlay`** — `{colors.overlay}` 72% black.

**Badges / status pills** — Muted label background or signed accent blue tint.

### Charts

Bar, stacked bar, line, donut — Chart.js in preview; colors from `{colors.chart-1}` through `{colors.chart-4}` tokens.

## Do / Don't

### Do
- Use `{colors.ink-muted}` for form labels and table headers — not `{colors.palette-muted}`
- Keep Save on `{colors.action}` green and Add on `{colors.accent}` blue — don't merge intents
- Use `.lala-control-text` for read-only DB values
- Apply `wrapText` + `autoHeight` on AG Grid columns by default
- Keep form control outer padding identical for input, select, and textarea (4×16px)

### Don't
- Don't put product routes or domain column names in the design system layer
- Don't use `{colors.palette-muted}` (#cad979) for UI muted text — it's a chart/decorative swatch
- Don't fake read-only data with disabled inputs
- Don't use fixed `rowHeight` on AG Grid when text wraps
- Don't mix `--lala-color-text-muted` and palette muted in the same semantic role

## Responsive Behavior

| Breakpoint | Changes |
|---|---|
| ≤720px | FormGrid rows stack label above control |
| ≤768px | Catalog nav stacks above content; nav max-height 42dvh |

Touch targets: Save/Cancel/Delete at 48px height; Add at 40px minimum.

## File Map

| Path | Role |
|---|---|
| `admin/tokens/semantic.css` | `--lala-*` CSS variables |
| `admin/css/*.css` | Component styles |
| `admin/preview/index.html` | Component catalog |
| `admin/patterns/admin-ui-common.md` | Layer 1 guidelines |

## Usage (local)

From project root:

```bash
cd admin/preview && python3 -m http.server 8765
```

Point your AI assistant at this `DESIGN.md` + `admin/tokens/semantic.css` for UI work. Install pattern (if published to getdesign):

```bash
npx getdesign@latest add lala-admin
```

## Known Gaps

- No React component package yet — CSS + HTML catalog only
- AG Grid requires CDN (v35) in preview
- Product app shell (branded sidebar, routes) is Layer 2 — out of scope
- `admin-ui-common.md` token table may lag `semantic.css` — prefer this file and semantic.css as source of truth
- Animation timings not tokenized
- Dark mode not defined

## Iteration Guide

1. Change palette in `semantic.css` core block — never overwrite Text tokens with palette swatches
2. One component per CSS file; catalog section in `preview/index.html`
3. Reference `{token.refs}` in docs; implement as `--lala-*` in CSS
4. Data table styles: `data-table.css` (outer chrome) + `ag-grid.css` (Quartz overrides)
5. When adding colors, separate **UI text muted** from **palette decorative muted**
