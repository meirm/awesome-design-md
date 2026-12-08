---
version: "DESIGN.md Pro"
name: PolygonIA Analysis
analyzedBy: meirm (source-code analysis of the PolygonIA application)
license: "First-party analysis of CyborgFi's PolygonIA codebase (src/styles.css + src/temas). Internal use."
# Analyzed from the application source, not from a public marketing site. Keep the analyzedBy and license lines when copying or sharing this file.
description: "An analysis of PolygonIA's design language — a dense, operational intelligence workspace for CDR analysis on cool midnight-navy surfaces, where one bright cyan carries every action, IBM Plex Sans runs at a small 13px base, IBM Plex Mono renders every figure, controls keep sharp 2–4px corners, and a three-theme, two-scheme semantic token system (BigBrother, Aurora, Matrix — each in a light and a dark scheme) remaps the same vocabulary without touching layout."

colors:
  primary: "#00cee0"
  primary-foreground: "#020811"
  background: "#000717"
  foreground: "#eaf1f8"
  surface: "#031225"
  surface-2: "#061c34"
  card: "#021123"
  card-foreground: "#eaf1f8"
  popover: "#03152a"
  popover-foreground: "#eaf1f8"
  secondary: "#08243e"
  secondary-foreground: "#eaf1f8"
  muted: "#081d32"
  muted-foreground: "#98aec3"
  accent: "#002d4e"
  accent-foreground: "#eaf1f8"
  destructive: "#fc5852"
  destructive-foreground: "#faf7f3"
  border: "#1b3c5d"
  input: "#0a2741"
  ring: "#00cee0"
  sidebar: "#010d20"
  sidebar-foreground: "#d5dfea"
  sidebar-accent: "#001f3b"
  sidebar-border: "#193550"
  chart-1: "#00cee0"
  chart-2: "#f2af48"
  chart-3: "#ab81ef"
  chart-4: "#55c483"
  chart-5: "#ff645d"
  severidad-alta: "#fc5852"
  severidad-media: "#f2af48"
  severidad-baja: "#2cc3d2"
  anomalia: "#f2af48"
  evidence: "#9cb4cd"
  finding: "#49c1ea"
  conclusion: "#53cf95"
  recommendation: "#f2af48"
  status-active: "#4fcc92"
  status-blocked: "#ff645d"
  status-unknown: "#98a6b6"
  status-confirmed: "#00cdde"
  status-dismissed: "#6b7988"
  note-foreground: "#25170c"
  note-yellow: "#ffe891"
  note-pink: "#ffc8d7"
  note-blue: "#b8e5ff"
  note-green: "#c5f4bb"
  note-purple: "#e5d4ff"

typography:
  page-title:
    fontFamily: IBM Plex Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.24px
  heading-lg:
    fontFamily: IBM Plex Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  heading:
    fontFamily: IBM Plex Sans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.18px
  card-title:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0
  body:
    fontFamily: IBM Plex Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0
  body-emphasis:
    fontFamily: IBM Plex Sans
    fontSize: 13px
    fontWeight: 500
    lineHeight: 19px
    letterSpacing: 0
  caption:
    fontFamily: IBM Plex Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0
  micro-control:
    fontFamily: IBM Plex Sans
    fontSize: 11px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0
  cifra:
    fontFamily: IBM Plex Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0
    fontVariantNumeric: tabular-nums

rounded:
  none: "0px"
  xs: "0px"
  sm: "2px"
  md: "4px"
  lg: "4px"
  xl: "8px"
  2xl: "12px"
  full: "9999px"

spacing:
  page-margin: "clamp(16px, 32px, 6vw) per side"
  page-rhythm: 24px
  section-gap: 24px
  card-gap: 12px
  card-padding: 20px
  card-padding-lg: 24px
  sidebar-width: 256px
  sidebar-width-icon: 48px
  topbar-height: 72px
  control-height: 36px
  control-height-sm: 32px
  fab-reserve: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 36px
    shadow: "0 1px 2px rgb(0 0 0 / 0.3)"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-foreground}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.md}"
    padding: 0 12px
    height: 32px
  button-outline:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 36px
    border: "1px solid {colors.input}"
  button-destructive:
    backgroundColor: "{colors.destructive}"
    textColor: "{colors.destructive-foreground}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.md}"
    padding: 0 16px
    height: 36px
  button-icon:
    backgroundColor: "transparent"
    textColor: "{colors.muted-foreground}"
    rounded: "{rounded.md}"
    size: 36px
  panel-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.card-foreground}"
    rounded: "{rounded.xl}"
    padding: 20px
    border: "1px solid {colors.border}"
  query-tile:
    backgroundColor: "{colors.card}"
    textColor: "{colors.card-foreground}"
    rounded: "{rounded.xl}"
    padding: 20px
    border: "1px solid {colors.border}"
    hover: "border-color {colors.primary}, background {colors.primary} 5%"
  input:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 0 12px
    height: 36px
    border: "1px solid {colors.input}"
  input-search:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 0 8px
    height: 32px
    border: "1px solid {colors.input}"
  select:
    backgroundColor: "{colors.popover}"
    textColor: "{colors.popover-foreground}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    height: 32px
  badge:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-foreground}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 2px 10px
    height: 20px
  topbar:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
    height: 72px
    position: sticky
  sidebar-nav:
    backgroundColor: "{colors.sidebar}"
    textColor: "{colors.sidebar-foreground}"
    width: 256px
  sidebar-item:
    textColor: "{colors.sidebar-foreground}"
    rounded: "{rounded.md}"
    padding: 6px 12px
    height: 32px
  sidebar-item-active:
    backgroundColor: "{colors.sidebar-accent}"
    textColor: "{colors.sidebar-foreground}"
    rounded: "{rounded.md}"
    padding: 6px 12px
    height: 32px
  wordmark:
    textColor: "{colors.foreground} + {colors.primary}"
    typography: "{typography.body-emphasis}"
    pattern: "POLYGON in foreground, IA in primary"
  copiloto-fab:
    backgroundColor: "{colors.card}"
    textColor: "{colors.foreground}"
    rounded: "{rounded.full}"
    height: 48px
    border: "1px solid {colors.primary} 40%"
    shadow: "0 8px 16px rgb(0 0 0 / 0.4)"
  copiloto-panel:
    backgroundColor: "{colors.card}"
    textColor: "{colors.card-foreground}"
    rounded: "{rounded.xl}"
    width: 416px
    height: 608px
    shadow: "0 25px 50px rgb(0 0 0 / 0.5)"
  table-row:
    backgroundColor: "transparent"
    textColor: "{colors.foreground}"
    typography: "{typography.caption}"
    padding: 8px 12px
    divider: "1px solid {colors.border}"
  map-layer-toggle:
    backgroundColor: "{colors.card}"
    textColor: "{colors.muted-foreground}"
    typography: "{typography.micro-control}"
    rounded: "6px"
    height: 30px
    shadow: "0 1px 4px rgb(0 0 0 / 0.24)"
  map-zoom-button:
    backgroundColor: "{colors.popover}"
    textColor: "{colors.popover-foreground}"
    rounded: "6px"
    size: 38px
  sticky-note:
    backgroundColor: "{colors.note-yellow}"
    textColor: "{colors.note-foreground}"
    rounded: "{rounded.sm}"
    shadow: "0 8px 16px rgb(0 0 0 / 0.25)"
    border: "1px solid rgb(0 0 0 / 10%)"
---

## Overview

PolygonIA is an operational intelligence workspace — a dense, dark, tool-first application for call-detail-record (CDR) acquisition, analysis, and enrichment, not a marketing site. The shell is fixed and quiet: a sticky 72px top bar, a persistent 256px left navigation rail, and a working canvas that fills the rest. Everything reads as an instrument panel: compact controls, hairline navy borders, tabular figures, and a 13px body size chosen for "densidad operativa" — operational density — over comfort.

Color is deliberately single-accent. Surfaces form a cool midnight-navy family (near-black `#000717` ground, slightly lifted cards and popovers, one `#061c34` raised surface), borders are a lighter navy hairline, and one bright cyan (`{colors.primary}` — `#00cee0`) carries every action: primary buttons, focus rings, links, active states, chart lead series, and the "IA" half of the wordmark. Warmth exists only as semantic signal — red for destructive and severity-high, amber for severity-medium and recommendations, green for conclusions and active status.

The distinctive architectural fact: the interface is built entirely on **semantic tokens, not fixed colors**. The same vocabulary (`--background`, `--card`, `--primary`, `--muted-foreground`…) is remapped at runtime by a three-theme, two-scheme engine (BigBrother baseline, Aurora, Matrix — each with a `claro` and an `oscuro` scheme) loaded from JSON files — layout, spacing, and componentry never change. `text-2xs`-style micro labels, mono figures, and small 2–4px corner radii keep the language precise and instrument-like across all themes.

**Key Characteristics:**
- Midnight-navy surface ladder (`{colors.background}` → `{colors.card}` → `{colors.surface}` → `{colors.surface-2}`) with `{colors.border}` hairlines instead of shadows.
- One cyan action color (`{colors.primary}`) for buttons, rings, links, and active nav; nothing else competes.
- 13px IBM Plex Sans base with IBM Plex Mono + `tabular-nums` for every number, identifier, and measurement.
- Sharp controls: 2–4px radii on buttons, inputs, badges; 8px on cards and panels; `full` only on the Copiloto launcher.
- Dense data patterns: hairline-divided tables, 12px captions, severity/status/evidence semantic colors with fixed meaning.
- Floating layer: cyan-bordered Copiloto assistant button bottom-right, pastel sticky notes, dark-tinted Leaflet maps.

## Colors

All values are the baseline **BigBrother** theme (`:root` in `src/styles.css`, oklch converted to hex). Every token below is semantic: themes swap the values, never the names.

### Brand & Accent
- **Cyan Action** (`{colors.primary}` — #00cee0): primary buttons, the "IA" in the wordmark, focus rings (`{colors.ring}` is the same), links, active map toggles, chart-1, confirmed status.
- **Ink on Cyan** (`{colors.primary-foreground}` — #020811): label on primary buttons.
- **Deep Cobalt Accent** (`{colors.accent}` — #002d4e): hover/selected fill for ghost buttons, menu items, and select options.
- **Signal Red** (`{colors.destructive}` — #fc5852): destructive buttons, severity-high, blocked status, form errors.

### Surface
- **Midnight Ground** (`{colors.background}` — #000717): the page, the top bar, outline buttons, inputs.
- **Card Navy** (`{colors.card}` — #021123): cards, Copiloto panel, map layer toggles, tooltips.
- **Popover Navy** (`{colors.popover}` — #03152a): dropdowns, selects, native `option` surfaces, Leaflet zoom bar.
- **Raised Surface** (`{colors.surface}` — #031225) and **Surface 2** (`{colors.surface-2}` — #061c34): secondary fills and embedded panels.
- **Muted Fill** (`{colors.muted}` — #081d32): skeleton blocks, secondary chips, hovered rows.
- **Sidebar Night** (`{colors.sidebar}` — #010d20): the navigation rail, one step darker than the ground.
- **Hairline Border** (`{colors.border}` — #1b3c5d): card outlines, table dividers, control borders; `{colors.sidebar-border}` (#193550) on the rail.
- **Input Well** (`{colors.input}` — #0a2741): input and outline-button borders.

### Text
- **Frost Ink** (`{colors.foreground}` — #eaf1f8): headings and primary text; `#d5dfea` (`{colors.sidebar-foreground}`) on the rail.
- **Slate Mist** (`{colors.muted-foreground}` — #98aec3): descriptions, labels, meta, inactive icons — the workhorse secondary text.

### Semantic Signal (fixed meaning, all themes)
- **Severity**: alta `{colors.severidad-alta}` #fc5852, media `{colors.severidad-media}` #f2af48, baja `{colors.severidad-baja}` #2cc3d2; anomaly `{colors.anomalia}` #f2af48.
- **Evidence lifecycle** (whitepaper §6): evidence `{colors.evidence}` #9cb4cd → finding `{colors.finding}` #49c1ea → conclusion `{colors.conclusion}` #53cf95 → recommendation `{colors.recommendation}` #f2af48.
- **Operational status**: active #4fcc92, blocked #ff645d, unknown #98a6b6, confirmed #00cdde, dismissed #6b7988.
- **Charts / graph network series**: chart-1..5 = cyan #00cee0, amber #f2af48, violet #ab81ef, green #55c483, red #ff645d (also the `red-1..5` relationship-graph palette).
- **Sticky-note pastels** (light fills, dark `#25170c` ink): yellow #ffe891, pink #ffc8d7, blue #b8e5ff, green #c5f4bb, purple #e5d4ff.

## Typography

### Font Family
IBM Plex Sans for everything human (weights 400–700 loaded), IBM Plex Mono for everything numeric: figures, identifiers, coordinates, scale bars, timestamps. The `cifra` utility (`font-mono` + `tabular-nums`) is the rule for any data column; `<table>` sets `font-variant-numeric: tabular-nums` globally. Body base is **13px / 1.45** — smaller than the web default, tuned for dense tables. `h1–h3` get a tight `-0.01em` tracking.

### Hierarchy

| Token | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| `{typography.page-title}` | 24px | 600 | 32px | -0.24px | Page h1 ("New query", analysis titles) |
| `{typography.heading-lg}` | 20px | 600 | 28px | -0.2px | Large section headers, dialog titles |
| `{typography.heading}` | 18px | 600 | 28px | -0.18px | Compact page h1 ("Cases"), panel headers |
| `{typography.card-title}` | 14px | 600 | 20px | 0 | Card and dialog titles |
| `{typography.body}` | 13px | 400 | 19px | 0 | Base body, descriptions, buttons |
| `{typography.body-emphasis}` | 13px | 500 | 19px | 0 | Button labels, table names, emphasis |
| `{typography.caption}` | 12px | 400 | 16px | 0 | Meta, table cells, badges, filter labels |
| `{typography.micro-control}` | 11px | 700 | 16px | 0 | Map layer toggles, scale bars (always bold) |
| `{typography.cifra}` | 13px | 400 | 19px | 0 | Mono figures: counts, IDs, coordinates, tabular |

### Principles
The scale is intentionally compressed: `text-xs` (12px) is the single most used size in the codebase, `text-sm` (14px) second, and display sizes stop at 24px. Weight does the hierarchy work (400 → 500 → 600; 700 only in micro controls), not size. Mono is never decorative — it means "this is a measured value." Small text carries status color, not size changes.

### Note on Font Substitutes
IBM Plex Sans and IBM Plex Mono are free Google Fonts; no substitution needed. Of the three themes only Aurora swaps the stack: it declares Ubuntu for sans, then `Source Sans 3`, then IBM Plex Sans — Ubuntu is not bundled with the app, so on a machine without it Aurora renders in IBM Plex Sans. BigBrother and Matrix keep IBM Plex Sans/Mono; Matrix scales the whole type scale to 0.95×.

## Layout

### Spacing System
4px base grid. Page rhythm is `space-y-6` (24px) between blocks; cards gap 12–16px; card padding 20px (query tiles) or 24px (default card body). Icon sizes: 16px inline, 24px on feature tiles.

### Shell & Container
Fixed app shell: **72px sticky top bar** (`z-40`) with logo, POLYGON/IA wordmark, folder breadcrumb, notification bell, user dropdown; **256px left sidebar** (18rem mobile, 48px icon-collapsed) that stays open across navigation — the user's toggle choice persists. Main content is `flex-1 min-w-0` beside the rail.

Pages use one of two containers:
- **Working pages** — `contenedor-pagina`: full available width minus `{spacing.page-margin}` per side, clamped so narrow viewports keep at least 16px.
- **Text/report pages** — `max-w-5xl` (1024px) centered, `px-4 py-6`.

Content reserves ~96px bottom padding for the floating Copiloto button.

### Whitespace Philosophy
Density wins. Tables and lists run hairline-to-hairline with 8px row padding; cards pack 20px padding; vertical rhythm is a uniform 24px. Whitespace is a cost, spent only between functional groups. The one indulgence: a restrained radial cyan/accent wash on the analysis workspace background (`.analisis-page`), kept under 13% opacity.

### Responsive Strategy
Single app layout, not separate mobile pages: sidebar collapses to an overlay drawer; grids step down (`sm:grid-cols-2` → `xl:grid-cols-5` on the query launcher; three-column stat rows on small screens); label text hides before icons do. Leaflet maps consume full viewport in fullscreen transport; embedded graphs keep fixed canvas height.

## Elevation & Depth

The baseline theme is nearly flat: hierarchy comes from the navy surface ladder and hairline borders, not shadows. Default card shadow is a whisper (`0 1px 2px`). Real depth marks the floating layer only:
- **Copiloto launcher** — `0 8px 16px rgb(0 0 0 / 0.4)`.
- **Copiloto panel, dialogs** — `0 25px 50px rgb(0 0 0 / 0.5)`.
- **Map tooltips/event cards** — `0 6px 18px rgb(0 0 0 / 0.45)`.
- **Map controls** — `0 1px 4px rgb(0 0 0 / 0.24)`.

Theme token `profundidad.shadow` (sm/md/lg) belongs to the scheme, not the theme: each light scheme softens shadows (`0 1px 2px` / `0 3px 10px` / `0 10px 24px` at 7–12% opacity in BigBrother claro, Aurora claro and Matrix claro) while its dark sibling keeps deep, near-black shadows. Page-level decoration is rare and always pointer-events-none: Aurora claro lays a restrained red-dodge wash behind the canvas. Popover backdrops are a flat `oklch(0 0 0 / 0.6)`.

## Shapes

### Border Radius Scale
Baseline `--radius` is 0.25rem (4px):
- **Controls** (`{rounded.md}` buttons/inputs/badges): 2–4px — deliberately sharp, instrument-like.
- **Cards, panels, dialogs** (`{rounded.xl}`): 8px.
- **Map controls**: 6px.
- **Copiloto launcher, avatars** (`{rounded.full}`): pill — the only fully round element.
- Sticky notes: 2px with a 1px dark ring.

Themes retune the same scale through `forma.radius`, which is identity and therefore identical in both schemes: Matrix drops to 2px (near-square), Aurora rises to 6px, BigBrother keeps 4px.

### Map Geometry
Leaflet tiles are desaturated and inverted for dark themes (`grayscale(100%) invert(100%) brightness(72%)`), event markers sit in 6px tooltip cards, and measurement labels are mono 11px with a 1px primary border.

## Components

### Buttons
**`button-primary`** — the one cyan action per view.
- `{colors.primary}` fill, `{colors.primary-foreground}` label in `{typography.body-emphasis}`, `{rounded.md}`, h36 × p16, whisper shadow; hover darkens fill 10%.

**`button-secondary`** / **`button-outline`** — secondary actions and toolbar pairs.
- Secondary: `{colors.secondary}` fill, h32. Outline: `{colors.background}` fill with 1px `{colors.input}` border; hover switches to `{colors.accent}` fill.

**`button-destructive`** — delete/danger confirmations.
- `{colors.destructive}` fill, white label, h36.

**`button-icon`** — toolbar squares, 36px (32px `icon-sm`), ghost fill, 1px ring on focus-visible. Icons are Lucide, 16px, `currentColor`.

### Cards & Containers
**`panel-card`** — the default evidence/result container.
- `{colors.card}` fill, 1px `{colors.border}`, `{rounded.xl}`, 20–24px padding, near-flat shadow. Title `{typography.card-title}`, description `{typography.body}` in `{colors.muted-foreground}`.

**`query-tile`** — the query launcher grid (CellTowers, Geofence, …).
- Same construction, icon 24px in `{colors.primary}`, `mt-4` label, `{typography.body}` description; hover: border → `{colors.primary}`, background gains 5% primary.

**`table-row`** — result tables and record lists.
- Transparent fill, `{typography.caption}` cells, 8–12px row padding, 1px `{colors.border}` dividers (`divide-y`), tabular figures in mono. List views toggle to icon-grid via a segmented control.

**`badge`** — status/severity chips.
- `{colors.secondary}` (or semantic fill), 12px semibold, `{rounded.md}`, 2px/10px padding. Status color always carries meaning; never decorative.

### Inputs & Forms
**`input`** / **`input-search`** — 36px standard, 32px compact search.
- `{colors.background}` well, 1px `{colors.input}` border, `{rounded.md}`, focus → 2px `{colors.ring}`. Native selects forced to `{colors.popover}` so UA dropdowns match the theme; date/time pickers inverted for dark.

**`select`** — filters and sorters, 32px, popover-colored.

### Navigation
**`topbar`** — 72px sticky bar.
- `{colors.background}` fill, logo image + wordmark: **POLYGON** in `{colors.foreground}`, **IA** in `{colors.primary}`. Right: notifications bell, user dropdown with initials avatar. A breadcrumb bar for the active case integrates below.

**`sidebar-nav`** — 256px persistent rail.
- `{colors.sidebar}` fill, 1px `{colors.sidebar-border}` right rule; groups (Queries, Investigation, Tools, Management) as 11px uppercase-ish labels with Lucide icons; `sidebar-item` 32px rows, active = `{colors.sidebar-accent}` fill. Menu state persists per browser profile.

**`copiloto-fab`** — the signature floating assistant button.
- Fixed bottom-right 20px, h48 `{rounded.full}` pill, `{colors.card}` fill, 1px `{colors.primary} 40%` border, cyan icon; opens `copiloto-panel` — 416 × 608px card with `0 25px 50px` shadow.

**`sticky-note`** — analyst scratch notes floating over the canvas.
- Pastel fills (`{colors.note-yellow}`…`{colors.note-purple}`), `#25170c` ink, 2px radius, ring + shadow, 12px dots for drag/close controls.

**`map-layer-toggle`** — segmented map control.
- `{colors.card}` strip, 30px buttons, 11px bold labels, active = `{colors.primary}` fill with dark label; zoom buttons 38px squares; scale line mono 11px on `{colors.card}` 88%.

### Theme Variants
The token engine remaps the entire palette at runtime (user > site > baseline precedence; themes are validated JSON in `src/temas/`). Three themes, each shipping **both schemes** — `claro` and `oscuro` — and declaring every colour key in each (58 keys; every palette is gated to WCAG AA by the theme test suite). Identity (type, spacing scale, radius, motion) lives at theme level and never varies by scheme; only color and shadows (`profundidad`) do.

**Mode** — `claro` / `oscuro` / `sistema` — is the user's choice, independent of the theme. The account menu carries a segmented **Sun / Moon / Monitor** row (Light / Dark / System) above a **Theme ▸** submenu listing the three themes; Preferences offers the same pair as radio cards. `sistema` (the default) follows the OS `prefers-color-scheme` live, without a reload. The resolved scheme is written as `data-esquema` on `<html>` beside `data-tema`; scheme-specific CSS keys on those two attributes, never on a `.dark` class.

| Theme | Scheme | Ground | Primary | Type | Radius | Character |
|---|---|---|---|---|---|---|
| **BigBrother** (baseline) | dark (`oscuro`) | #000717 navy | #00cee0 cyan | IBM Plex Sans/Mono | 4px | The default instrument panel; identical to `:root`, the no-JS floor |
| **BigBrother** (baseline) | light (`claro`) | #f2f5f9 cool paper | #117780 darkened cyan | IBM Plex Sans/Mono | 4px | Paper counterpart: navy ink #0d1c2a, white cards, soft 7–12% navy shadows |
| **Aurora** | light (`claro`) | #f8f3f8 mauve paper | #b13e06 Yaru orange | Ubuntu (IBM Plex Sans fallback) | 6px | Ubuntu-brand warmth, aubergine signals, aubergine map tint, red-dodge wash |
| **Aurora** | dark (`oscuro`) | #160b15 aubergine | #fc8a61 Yaru orange | Ubuntu (IBM Plex Sans fallback) | 6px | Yaru Dark: aubergine surfaces, orange actions, dark ink on filled buttons |
| **Matrix** | dark (`oscuro`) | #030b04 black-green | #6fc884 phosphor green | IBM Plex Sans/Mono at 0.95× | 2px | Terminal green; charts and signals in a green band around 150° |
| **Matrix** | light (`claro`) | #edf6ee pale green paper | #0b6d32 darkened phosphor | IBM Plex Sans/Mono at 0.95× | 2px | Paper terminal: green ink #255d34 on pale green paper, grey-green borders |

## Do's and Don'ts

### Do
- Use semantic token names (`{colors.primary}`, `{colors.card}`, `{colors.muted-foreground}`) — the value changes per theme; the meaning never does.
- Keep exactly one cyan primary action per view; everything else is secondary/outline/ghost.
- Render every number, identifier, coordinate, and timestamp in `{typography.cifra}` (mono + tabular-nums).
- Preserve the severity/status/evidence color semantics exactly — they encode investigative meaning, not decoration.
- Build on the fixed shell: 72px top bar, 256px persistent rail, `contenedor-pagina` working width, bottom reserve for the Copiloto pill.
- Separate rows and cards with 1px `{colors.border}` hairlines; reserve shadows for the floating layer.
- Keep the 13px base and compressed type scale; let weight and status color carry hierarchy.

### Don't
- Don't hard-code hex values or introduce a second accent hue — themes will break.
- Don't grow controls past 36px (32 compact) or round controls past 4px; this is a density-first instrument.
- Don't use shadows or gradients for in-canvas hierarchy; the navy surface ladder and hairlines do that.
- Don't set body text above 14px or display text above 24px.
- Don't use mono type for prose, or sans for measured figures.
- Don't tint maps or charts with ad-hoc colors — map tiles take the theme's grayscale/invert recipe, charts use chart-1..5 in order.
- Don't add decorative motion; transitions are 150ms color/box-shadow only.
