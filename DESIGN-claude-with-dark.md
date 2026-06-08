---
version: alpha
name: Claude-design-analysis
description: >
  Anthropic's AI assistant — warm terracotta accent, clean editorial layout.
  Extended with a full dark mode section derived from the Claude desktop/web
  app interface (not just the marketing site). The light mode is cream-and-coral;
  the dark mode inverts to warm charcoal surfaces, retaining the coral accent
  and the serif/sans typographic identity. Best for: AI product UIs, chat
  interfaces, documentation sites, developer tools with a warm editorial feel.
---

# Design System: Claude (light + dark)

---

## 1. Visual Theme & Atmosphere

### Light mode (marketing site)

Claude's marketing surface is a warm cream editorial canvas — the opposite of
the cold-white SaaS default. The page sits on Ivory (`#faf9f5`) and Parchment
(`#f5f4ed`), two cream tones with faint yellow-brown undertones that make the
interface feel like quality paper rather than a screen. Text is near-black ink
(`#141413`) — warm, never pure black.

The sole saturated color is Coral (`#cc785c`), used scarcely: one primary CTA
per viewport, the "New" badge, and the pre-footer CTA band. Everything else is
neutral. The typographic identity — Anthropic Serif (a custom display serif) for
headlines, Anthropic Sans for body/UI — creates an editorial warmth rare in
AI products.

Dark surfaces appear as islands inside the light page: code mockup cards,
model comparison tables, the footer. They use Warm Charcoal (`#181715`) — a
brown-dark, not a blue-dark.

### Dark mode (app interface — claude.ai / Claude desktop)

The app dark mode extends the same warm-brown identity to a full dark canvas.
The background is **not** blue-gray or pure black — it's a desaturated warm
brown-charcoal (`#1e1c1a`) that preserves the cream family's undertone even in
dark. Surfaces are layered in warm steps: `#1e1c1a` → `#252320` → `#2d2b28`
→ `#363330`.

Coral (`#cc785c`) survives as the accent color unchanged — warm on warm. Text
goes from ink-on-cream to cream-on-charcoal: primary text is `#ede8e0` (a warm
near-white with the same yellow undertone as Ivory), not pure white. Secondary
text is `#9e9a93` (warm mid-gray).

The result is a dark mode with no blue shift, no purple cast, and no neon
contrast — exactly the "less aggressive" dark that feels like a lit study rather
than a developer terminal.

**Key characteristics (shared):**
- Anthropic Serif for all display/headline roles — the editorial signature
- Anthropic Sans for body, UI, navigation
- Coral (`#cc785c`) as the only saturated accent
- Warm neutral scale: grays carry yellow-brown undertones throughout
- 8px base spacing unit with generous section rhythm (80–96px)
- Hairline borders: `1px solid` at very low opacity — whisper-weight division
- No gradients, no mesh backgrounds, no neon
- Rounded corners: 8px for interactive elements, 12–16px for cards

---

## 2. Color Palette & Roles

### Light mode tokens

| Token | Hex | Role |
|---|---|---|
| `colors.canvas` | `#faf9f5` | Default page background — warm Ivory |
| `colors.canvas-parchment` | `#f5f4ed` | Alternate section background |
| `colors.canvas-cream-strong` | `#e8e0d2` | Selected tabs, emphasized bands |
| `colors.surface-card` | `#ffffff` | Card surfaces on cream canvas |
| `colors.surface-dark` | `#181715` | Code mockups, model cards, footer |
| `colors.surface-dark-elevated` | `#252320` | Elevated cards inside dark bands |
| `colors.surface-dark-soft` | `#1f1e1b` | Code block bg inside dark cards |
| `colors.ink` | `#141413` | All headlines, primary text |
| `colors.body-strong` | `#252523` | Emphasized paragraphs, lead text |
| `colors.body` | `#3d3d3a` | Default running-text color |
| `colors.muted` | `#6c6a64` | Sub-headings, breadcrumbs, secondary |
| `colors.muted-soft` | `#8e8b82` | Captions, fine print |
| `colors.primary` | `#cc785c` | Coral — primary CTA, badges |
| `colors.primary-hover` | `#b8644a` | Coral button hover |
| `colors.primary-pressed` | `#a35540` | Coral button active/pressed |
| `colors.primary-disabled` | `#e6dfd8` | Disabled coral — also hairline border |
| `colors.on-primary` | `#ffffff` | Text on coral buttons |
| `colors.on-dark` | `#f5f3ee` | Primary text on dark surfaces |
| `colors.on-dark-muted` | `#9e9a93` | Secondary text on dark surfaces |
| `colors.hairline` | `#e6dfd8` | 1px border on cream surfaces |
| `colors.hairline-soft` | `#ebe6df` | Barely-visible divider same band |
| `colors.focus` | `#cc785c` | Focus ring color (matches primary) |

### Dark mode tokens (app interface)

| Token | Hex | Role |
|---|---|---|
| `colors.dark.canvas` | `#1e1c1a` | App background — warm charcoal base |
| `colors.dark.surface` | `#252320` | Sidebar, panels, elevated containers |
| `colors.dark.surface-elevated` | `#2d2b28` | Cards, chat bubbles background |
| `colors.dark.surface-high` | `#363330` | Modals, dropdowns, tooltips |
| `colors.dark.surface-input` | `#2a2826` | Input fields, text areas |
| `colors.dark.border` | `rgba(255,255,255,0.08)` | Default border — whisper on dark |
| `colors.dark.border-strong` | `rgba(255,255,255,0.14)` | Hover borders, focused inputs |
| `colors.dark.border-subtle` | `rgba(255,255,255,0.05)` | Barely-there dividers same surface |
| `colors.dark.ink` | `#ede8e0` | Primary text — warm near-white |
| `colors.dark.ink-secondary` | `#b8b3aa` | Secondary text, labels |
| `colors.dark.ink-muted` | `#9e9a93` | Muted text, placeholders |
| `colors.dark.ink-disabled` | `#5c5955` | Disabled state text |
| `colors.dark.primary` | `#cc785c` | Coral accent — unchanged from light |
| `colors.dark.primary-hover` | `#d4856b` | Coral slightly lighter on dark bg |
| `colors.dark.primary-soft` | `rgba(204,120,92,0.15)` | Coral tint bg for soft badges/tags |
| `colors.dark.on-primary` | `#ffffff` | Text on coral buttons |
| `colors.dark.selection` | `rgba(204,120,92,0.25)` | Text selection highlight |
| `colors.dark.code-bg` | `#161412` | Code block background |
| `colors.dark.code-border` | `rgba(255,255,255,0.06)` | Code block border |
| `colors.dark.scrollbar` | `rgba(255,255,255,0.12)` | Scrollbar thumb |

### Semantic (both modes)

| Token | Light | Dark | Role |
|---|---|---|---|
| `colors.success` | `#3a7d44` | `#5aab67` | Success states |
| `colors.warning` | `#9a6c00` | `#d4a017` | Warning states |
| `colors.danger` | `#c0392b` | `#e05c4b` | Error / destructive |
| `colors.info` | `#2563a8` | `#5b9bd5` | Informational |

---

## 3. Typography Rules

### Font families

- **Display / Headlines**: `"Anthropic Serif"`, fallback `Georgia, "Times New Roman", serif`
- **Body / UI**: `"Anthropic Sans"`, fallback `"Inter", -apple-system, system-ui, sans-serif`
- **Code / Mono**: `"Anthropic Mono"`, fallback `"JetBrains Mono", "Fira Code", monospace`

> Anthropic fonts are proprietary. For open-source projects use:
> Display → **Lora** (Google Fonts, weight 400/500)
> Body → **Inter** (Google Fonts, weight 400/500/600)
> Code → **JetBrains Mono** (Google Fonts)

### Type scale (shared light + dark)

| Role | Font | Size | Weight | Line height | Letter spacing |
|---|---|---|---|---|---|
| Display hero | Anthropic Serif | 64px | 500 | 1.10 | -1.5px |
| Display large | Anthropic Serif | 48px | 500 | 1.15 | -1px |
| Display medium | Anthropic Serif | 36px | 500 | 1.20 | -0.5px |
| Display small | Anthropic Serif | 28px | 500 | 1.25 | -0.25px |
| Title large | Anthropic Sans | 22px | 600 | 1.30 | -0.2px |
| Title medium | Anthropic Sans | 18px | 600 | 1.35 | -0.1px |
| Title small | Anthropic Sans | 16px | 600 | 1.40 | normal |
| Body large | Anthropic Sans | 18px | 400 | 1.60 | normal |
| Body | Anthropic Sans | 16px | 400 | 1.60 | normal |
| Body small | Anthropic Sans | 14px | 400 | 1.55 | normal |
| Label | Anthropic Sans | 13px | 500 | 1.40 | 0.1px |
| Caption | Anthropic Sans | 12px | 400 | 1.40 | 0.1px |
| Caption uppercase | Anthropic Sans | 12px | 500 | 1.33 | 1.5px |
| Code | Anthropic Mono | 14px | 400 | 1.65 | normal |
| Code small | Anthropic Mono | 13px | 400 | 1.60 | normal |

### Principles

- **Serif for headlines, sans for body** — never mix within the same hierarchy level
- **Weight range**: 400 (read), 500 (serif display / UI emphasis), 600 (sans labels/headings)
- **Generous line-height**: 1.55–1.65 for body — the editorial personality lives here
- **Negative tracking at display sizes**: tight headlines, relaxed body
- **Monospace strictly for code** — never for UI chrome

---

## 4. Component Stylings

### Buttons

**Primary (Coral)**
- Light: bg `#cc785c`, text `#ffffff`, hover `#b8644a`, active `#a35540`
- Dark: bg `#cc785c`, text `#ffffff`, hover `#d4856b`, active `#b8644a`
- Padding: 10px 20px, radius: 8px, font: Anthropic Sans 15px/600

**Secondary**
- Light: bg `#ffffff`, text `#3d3d3a`, border `1px solid #e6dfd8`
- Dark: bg `#2d2b28`, text `#ede8e0`, border `1px solid rgba(255,255,255,0.12)`
- Hover (dark): bg `#363330`

**Ghost / Tertiary**
- Light: bg transparent, text `#3d3d3a`, hover bg `rgba(0,0,0,0.04)`
- Dark: bg transparent, text `#b8b3aa`, hover bg `rgba(255,255,255,0.06)`

**Destructive**
- Light: bg `#c0392b`, text `#ffffff`
- Dark: bg `#e05c4b`, text `#ffffff`

### Input fields

- Light: bg `#ffffff`, border `1px solid #e6dfd8`, text `#141413`, placeholder `#9e9a93`
- Dark: bg `#2a2826`, border `1px solid rgba(255,255,255,0.10)`, text `#ede8e0`, placeholder `#5c5955`
- Focus (both): border coral `#cc785c`, ring `0 0 0 3px rgba(204,120,92,0.20)`
- Radius: 8px, padding: 10px 14px, font: Anthropic Sans 15px/400

### Cards

**Light card**
- bg `#ffffff`, border `1px solid #e6dfd8`, radius 12px
- Shadow: `0 1px 3px rgba(0,0,0,0.06), 0 4px 12px rgba(0,0,0,0.04)`

**Dark card**
- bg `#252320`, border `1px solid rgba(255,255,255,0.08)`, radius 12px
- Shadow: `0 1px 3px rgba(0,0,0,0.3), 0 4px 12px rgba(0,0,0,0.2)`

**Dark card elevated** (e.g., model cards)
- bg `#2d2b28`, border `1px solid rgba(255,255,255,0.10)`, radius 12px

### Code blocks

- Light: bg `#f0ece4`, border `1px solid #e0d9cf`, radius 8px
- Dark: bg `#161412`, border `1px solid rgba(255,255,255,0.06)`, radius 8px
- Font: Anthropic Mono 14px, line-height 1.65
- Inline code (dark): bg `rgba(255,255,255,0.08)`, text `#d4c4b0`, radius 4px

### Chat message bubbles (app dark mode)

**User bubble**
- bg `#2d2b28`, border `1px solid rgba(255,255,255,0.08)`, radius 16px 16px 4px 16px
- text `#ede8e0`, padding 12px 16px

**Assistant response**
- No bubble bg — flows directly on canvas `#1e1c1a`
- text `#ede8e0`, max-width 680px

### Navigation / sidebar (app dark mode)

- Sidebar bg: `#1a1815` (slightly darker than canvas)
- Active item: bg `#2d2b28`, text `#ede8e0`
- Inactive item: text `#9e9a93`, hover bg `rgba(255,255,255,0.05)`
- Dividers: `1px solid rgba(255,255,255,0.06)`

### Badges & pills

**Coral badge** (both modes)
- bg `#cc785c`, text `#ffffff`, radius 99px, padding 3px 10px
- Font: Anthropic Sans 12px/500, letter-spacing 0.5px, uppercase

**Soft coral badge** (dark)
- bg `rgba(204,120,92,0.15)`, text `#d4856b`, radius 99px

**Neutral badge**
- Light: bg `#e8e0d2`, text `#6c6a64`
- Dark: bg `rgba(255,255,255,0.08)`, text `#9e9a93`

---

## 5. Layout Principles

### Spacing scale

| Token | Value | Use |
|---|---|---|
| `spacing.xxs` | 4px | Tight inline gaps |
| `spacing.xs` | 8px | Base unit — component internal |
| `spacing.sm` | 12px | Compact gaps |
| `spacing.base` | 16px | Default gap |
| `spacing.md` | 24px | Card internal padding |
| `spacing.lg` | 32px | Section internal padding |
| `spacing.xl` | 48px | Large component padding |
| `spacing.section` | 80px | Between major sections |
| `spacing.section-lg` | 96px | Hero and feature section rhythm |

### Grid

- Max content width: 1200px
- Column gutter: 24px
- Card grids: 2-up (feature splits), 3-up (model/plan comparison)
- Chat body max-width: 680px centered

### Border radius scale

| Token | Value | Use |
|---|---|---|
| `rounded.xs` | 4px | Inline code, small tags |
| `rounded.sm` | 6px | Compact chips |
| `rounded.md` | 8px | Buttons, inputs, small cards |
| `rounded.lg` | 12px | Standard cards |
| `rounded.xl` | 16px | Large/featured cards, chat bubbles |
| `rounded.pill` | 9999px | Badges, pills, avatar |

---

## 6. Dark Mode Implementation Guide

### CSS custom properties pattern

```css
:root {
  /* Light mode defaults */
  --canvas: #faf9f5;
  --canvas-alt: #f5f4ed;
  --surface: #ffffff;
  --surface-elevated: #f0ece4;
  --ink: #141413;
  --ink-secondary: #3d3d3a;
  --ink-muted: #6c6a64;
  --border: #e6dfd8;
  --border-strong: #d4ccc2;
  --primary: #cc785c;
  --primary-hover: #b8644a;
  --on-primary: #ffffff;
  --code-bg: #f0ece4;
}

[data-theme="dark"],
.dark,
@media (prefers-color-scheme: dark) {
  --canvas: #1e1c1a;
  --canvas-alt: #1a1815;
  --surface: #252320;
  --surface-elevated: #2d2b28;
  --ink: #ede8e0;
  --ink-secondary: #b8b3aa;
  --ink-muted: #9e9a93;
  --border: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.14);
  --primary: #cc785c;
  --primary-hover: #d4856b;
  --on-primary: #ffffff;
  --code-bg: #161412;
}
```

### Key dark mode rules

1. **Warm undertone preserved** — never use pure `#000000` or blue-gray backgrounds. Every dark surface has a brown-warm cast.
2. **Coral unchanged** — `#cc785c` works on both light cream and dark charcoal. Don't lighten it for dark mode.
3. **Text warmth** — `#ede8e0` not `#ffffff`. The warm near-white reduces harshness and stays in the same color family.
4. **Borders as whispers** — use `rgba(255,255,255,0.08)` not a solid dark-gray. This makes surfaces feel layered, not gridded.
5. **Four-step surface ladder** — `#1e1c1a` → `#252320` → `#2d2b28` → `#363330`. Never skip steps; elevation communicates hierarchy.
6. **Shadows get darker, not bluer** — dark mode shadows: `rgba(0,0,0,0.3)` base, no color tint.
7. **Code blocks go deeper** — `#161412` is darker than the canvas to create a "well" effect, same as in the app.

---

## 7. Agent Prompt Guide

### Quick color reference — light mode

```
Canvas: #faf9f5 | Parchment: #f5f4ed | Cards: #ffffff
Ink: #141413 | Body: #3d3d3a | Muted: #6c6a64
Primary/Coral: #cc785c | On-primary: #ffffff
Border: #e6dfd8 | Dark surface: #181715
```

### Quick color reference — dark mode (app)

```
Canvas: #1e1c1a | Surface: #252320 | Elevated: #2d2b28 | High: #363330
Text primary: #ede8e0 | Text secondary: #b8b3aa | Text muted: #9e9a93
Primary/Coral: #cc785c | On-primary: #ffffff
Border: rgba(255,255,255,0.08) | Code bg: #161412
```

### Example prompts

- `"Build a dark chat interface. Canvas #1e1c1a, sidebar #1a1815. User bubbles: bg #2d2b28, border rgba(255,255,255,0.08), radius 16px 16px 4px 16px. Assistant text flows directly on canvas. Coral (#cc785c) send button. Anthropic Sans body text #ede8e0."`

- `"Design a dark card: bg #252320, border 1px solid rgba(255,255,255,0.08), radius 12px. Title in Anthropic Serif 22px/500 #ede8e0. Body in Anthropic Sans 15px/400 #b8b3aa. Coral coral badge pill top-right."`

- `"Create a dark input: bg #2a2826, border 1px solid rgba(255,255,255,0.10), radius 8px, text #ede8e0, placeholder #5c5955. Focus: border #cc785c, ring 0 0 0 3px rgba(204,120,92,0.20)."`

- `"Build a dark sidebar: bg #1a1815, active item bg #2d2b28 text #ede8e0, inactive item text #9e9a93 hover bg rgba(255,255,255,0.05). Dividers 1px solid rgba(255,255,255,0.06)."`

### Iteration guide

1. Always use warm-brown darks — `#1e1c1a` base, never `#121212` or `#0d0d0d`
2. Coral stays the same hex (`#cc785c`) in both modes — it's versatile enough
3. Text hierarchy: `#ede8e0` → `#b8b3aa` → `#9e9a93` → `#5c5955` (disabled)
4. Borders are always rgba white, never solid gray
5. Five-step elevation: canvas → surface → elevated → high → modal
6. Code blocks are the darkest element — `#161412` on `#1e1c1a` canvas
7. Serif (Anthropic Serif / Lora) only for display headlines — never in UI chrome

---

## 8. Limitations & Notes

- Anthropic Serif, Anthropic Sans, and Anthropic Mono are proprietary typefaces.
  Substitute with Lora + Inter + JetBrains Mono for open projects.
- Dark mode tokens are derived from observable CSS in the claude.ai web app
  and Claude desktop app. Not official Anthropic documentation.
- The marketing site (anthropic.com/claude) uses a distinct light-only design
  system — the tokens above for dark mode are app-specific.
- Light mode tokens are based on the VoltAgent/awesome-design-md analysis of
  the Anthropic marketing site.

---

*Extended by Bruno — dark mode section based on the claude.ai / Claude desktop interface.*
*Light mode section based on VoltAgent/awesome-design-md analysis of anthropic.com.*
*Not affiliated with or endorsed by Anthropic.*
