# Styling Guide — SLDS 1, Styling Hooks, and CSS Rules

## Contents

- [The styling hierarchy](#the-styling-hierarchy)
- [Color](#color)
- [Spacing — 4-pt grid](#spacing-4-pt-grid)
- [Typography (naming exception — read carefully)](#typography-naming-exception-read-carefully)
- [Radius & shadows (spot-check before use)](#radius-&-shadows-spot-check-before-use)
- [Layout utilities (grid)](#layout-utilities-grid)
- [Customizing base components: `--slds-c-*` hooks](#customizing-base-components-slds-c-hooks)
- [Shadow DOM CSS rules](#shadow-dom-css-rules)
- [When no hook exists](#when-no-hook-exists)
- [Validation (mandatory)](#validation-mandatory)


How to color, space, and type LWC components so they theme correctly and match native
Salesforce UI on **SLDS 1** (the design system behind current Lightning Experience
themes — not the newer SLDS 2 / Cosmos theme, which is opt-in and still rolling out).

This matters because the two versions don't support the same hooks:
[component styling hooks](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-css-slds1-slds2.html)
(`--slds-c-*`, one per base component) are fully supported in **SLDS 1 only** —
they are not yet supported in SLDS 2. That makes them the primary, most reliable
customization tool in this guide, not a fallback. Global hooks (`--slds-g-*`) are
also available under SLDS 1. Both families are documented per-component at
`v1.lightningdesignsystem.com/components/<name>/#Styling-Hooks-Overview` and in the
[v1 Global Styling Hooks guidance](https://v1.lightningdesignsystem.com/platforms/lightning/new-global-styling-hooks-guidance/) —
**check there before using any hook not listed below**, since exact values can drift
by release and this file was spot-checked, not line-by-line verified against a
current hooks index. Inventing hook names by pattern is the #1 styling failure of
LLM-written CSS.

**No dark mode on SLDS 1.** Dark mode ships with the SLDS 2 Cosmos theme only. Don't
build for it, don't reference it in comments, and don't let it justify a hook choice —
judge every hook purely on whether it renders correctly in the org's current (light)
SLDS 1 theme.

---

## The styling hierarchy

```
1. Base components as-is           ← most components need ZERO custom CSS
2. SLDS utility classes            ← spacing, grid, text, visibility (in markup)
3. Global styling hooks            ← var(--slds-g-*, fallback) in your custom CSS
4. Component styling hooks         ← --slds-c-* to re-theme a base component
5. Raw CSS values                  ← last resort, only where no hook/utility exists
```

### Hard rules

- **Never hardcode a color.** Every color = `var(--slds-g-color-…, fallback)`.
  Hooks track brand/theme changes made in Setup (Theme and Branding) automatically;
  a hardcoded hex doesn't.
- **Never override `.slds-*` classes** or base-component internals
  (`lightning-button { … }` selectors do nothing useful and break).
- **Never use deprecated `--lwc-*` tokens** as primary values — these predate the
  styling-hooks system and are deprecated regardless of SLDS version.
- **Never use `--slds-s-*` hooks** — private/internal to Salesforce.
- **Never reassign a `--slds-g-*` hook's value** — read them with `var()` only.
  (Setting `--slds-c-*` component hooks on a host IS the sanctioned customization path.)
- Custom classes get a prefix (`my-*` or component-specific); never generic names
  (`container`, `wrapper`) and never SLDS-lookalikes (`slds-card__custom`).
- No `!important`, no inline `style="…"` in templates, no
  `classList.add('slds-…')` DOM manipulation of SLDS classes from JS.

---

## Color

### The 85 / 5 / 10 rule

~85% of any view is neutral **surface** colors, ~5% **accent** (primary actions,
selection), ~10% **expressive palette** (data viz only). Agents overuse accent and
palette color — when in doubt, neutral.

### Pick by ROLE, then by number

Classify what the color is for, then use that family. **Every color hook ends in a
number** — unnumbered forms (`--slds-g-color-on-surface`) DO NOT EXIST.
Number = emphasis: `-1` low, `-2` medium, `-3` high.

| Role | Hook family | Reference value (spot-check against v1 blueprint) |
|---|---|---|
| Page/panel background | `--slds-g-color-surface-1..4` | surface-1: `#ffffff`; surface-2: `#f3f3f3` |
| Card/nested container bg | `--slds-g-color-surface-container-1..3` | container-1: `#ffffff` |
| Text/icons on surfaces | `--slds-g-color-on-surface-1..3` | on-surface-1 (muted): `#5c5c5c`; on-surface-2 (body): `#2e2e2e`; on-surface-3 (headings): `#03234d` |
| Brand/emphasis fg | `--slds-g-color-accent-1..3` | accent-1: `#066afe` |
| Brand action bg (buttons, selected) | `--slds-g-color-accent-container-1..3` | accent-container-1: `#066afe` |
| Text on accent bg | `--slds-g-color-on-accent-1..3` | on-accent-1: `#ffffff` |
| Borders/dividers | `--slds-g-color-border-1..2` | border-1: `#c9c9c9` |
| Accent borders (focus/selected) | `--slds-g-color-border-accent-1..3` | |
| Error | `--slds-g-color-error-1..*`, `error-container-*`, `on-error-*`, `border-error-1..2` | error-1: `#b60554` |
| Success | `--slds-g-color-success-*`, `success-container-*`, `on-success-*`, `border-success-1..2` | success-1: `#056764` |
| Warning | `--slds-g-color-warning-*`, `warning-container-*`, `on-warning-*`, `border-warning-1` | warning-1: `#8c4b02` |
| Info | `--slds-g-color-info-*`, `info-container-*`, `on-info-*` | |
| Disabled | `--slds-g-color-disabled-1..2`, `disabled-container-1..2`, `on-disabled-*` | |
| Inverse regions | `surface-inverse-*`, `surface-container-inverse-*`, `on-surface-inverse-*`, `border-inverse-1..2` | |
| Data viz / expressive ONLY | `--slds-g-color-palette-{blue,teal,green,red,orange,hot-orange,yellow,purple,violet,indigo,pink,cloud-blue,electric-blue,neutral}-{10..95}` | e.g. `--slds-g-color-palette-blue-50` |

These global color hooks render correctly under an SLDS 1 org theme, but confirm
against the [v1 Global Styling Hooks guidance](https://v1.lightningdesignsystem.com/platforms/lightning/new-global-styling-hooks-guidance/)
before relying on a hook not already used elsewhere in the codebase — this list
carries over from an earlier SLDS 2-labeled pass and hasn't been re-verified hook by
hook against the v1 site.

### Pairing is mandatory

A background from family X takes text from family on-X. Never mix (e.g. accent
background with on-surface text):

```css
/* ✅ card */
.my-panel {
    background: var(--slds-g-color-surface-container-1, #ffffff);
    color: var(--slds-g-color-on-surface-2, #2e2e2e);
    border: 1px solid var(--slds-g-color-border-1, #c9c9c9);
}
/* ✅ selected/emphasized chip */
.my-chip_selected {
    background: var(--slds-g-color-accent-container-1, #066afe);
    color: var(--slds-g-color-on-accent-1, #ffffff);
}
/* ❌ WRONG — invented unnumbered hook + hardcoded hover color */
.my-panel { color: var(--slds-g-color-on-surface); }
.my-panel:hover { background: #f0f0f0; }
```

---

## Spacing — 4-pt grid

In markup prefer utilities; in CSS use hooks.

| Hook | Value | Utility size name |
|---|---|---|
| `--slds-g-spacing-1` | 0.25rem / 4px | `xx-small` |
| `--slds-g-spacing-2` | 0.5rem / 8px | `x-small` |
| `--slds-g-spacing-3` | 0.75rem / 12px | `small` |
| `--slds-g-spacing-4` | 1rem / 16px | `medium` |
| `--slds-g-spacing-5` | 1.5rem / 24px | `large` |
| `--slds-g-spacing-6` | 2rem / 32px | `x-large` |
| `--slds-g-spacing-7` | 2.5rem / 40px | |
| `--slds-g-spacing-8` | 3rem / 48px | |
| `--slds-g-spacing-9..12` | 3.5 / 4 / 4.5 / 5rem | |

Utility classes: `slds-{m|p}-{around|top|bottom|left|right|vertical|horizontal}_{size}`
with sizes `none, xxx-small(2px), xx-small(4px), x-small(8px), small(12px),
medium(16px), large(24px), x-large(32px), xx-large(48px)`.

```html
<div class="slds-p-around_medium slds-m-bottom_small">…</div>
```

---

## Typography (naming exception — read carefully)

**Prefer text utility classes over font hooks for SLDS 1.** They're stable,
documented directly on the v1 site, and don't require verifying a hook name:
`slds-text-heading_large|medium|small`, `slds-text-body_regular|small`,
`slds-text-title`, `slds-text-color_weak|error|success`, `slds-truncate`,
`slds-line-clamp_x-small…` (2–5 lines).

If a component needs typography that isn't expressible with a utility class, global
font hooks exist, but their naming is a known LLM trap — font-size hooks do **NOT**
follow `font-size-N`:

- `--slds-g-font-size-base` — the only `font-size-*` hook (body-text size).
- `--slds-g-font-scale-neg-4 … neg-1, 1 … 10` — the numbered scale for everything else.
- ❌ `--slds-g-font-size-2`, `--slds-g-font-size-5` … **do not exist.**

**Before using any `--slds-g-font-scale-*` hook, confirm it in the [v1 Global
Styling Hooks guidance](https://v1.lightningdesignsystem.com/platforms/lightning/new-global-styling-hooks-guidance/)
or a component blueprint** — this specific hook family was not independently
re-verified against the v1 site during this rewrite (it carries over from an
SLDS 2-labeled source), so treat exact scale-step values as unconfirmed until you
check. `--slds-g-font-weight-*`, `--slds-g-font-family-base`, and
`--slds-g-font-lineheight-*` hooks also exist — verify the same way.

---

## Radius & shadows (spot-check before use)

| Hook | Value |
|---|---|
| `--slds-g-radius-border-1` | 0.25rem |
| `--slds-g-radius-border-2` | 0.5rem (standard card/control radius) |
| `--slds-g-radius-border-3` | 0.75rem |
| `--slds-g-radius-border-4` | 1.25rem |
| `--slds-g-radius-border-circle` | 100% |
| `--slds-g-radius-border-pill` | 15rem |
| `--slds-g-shadow-1..6` | elevation shadows (1 = card, 3–4 = overlays) |
| `--slds-g-shadow-outline-focus-1` | focus ring — use if you must restyle focus, never remove it |
| Directional: `--slds-g-shadow-{block,inline}-{start,end}-1..4` | docked panels/rails |

```css
.my-panel {
    border-radius: var(--slds-g-radius-border-2, 0.5rem);
    box-shadow: var(--slds-g-shadow-1, 0 2px 2px rgba(0,0,0,0.18));
}
```

---

## Layout utilities (grid)

```html
<div class="slds-grid slds-wrap slds-gutters">
    <div class="slds-col slds-size_1-of-1 slds-medium-size_1-of-2 slds-large-size_1-of-3">…</div>
</div>
```

- `slds-grid` (flex container), `slds-wrap`, `slds-gutters`, `slds-grid_vertical`,
  `slds-grid_align-center|spread|end`.
- Widths: `slds-size_1-of-1 … 1-of-12`, responsive prefixes
  `slds-small-size_*`, `slds-medium-size_*`, `slds-large-size_*` (mobile-first:
  base size applies to smallest screens).
- Or use `lightning-layout` components — same output; don't mix both in one region.

Other high-value utilities: `slds-hide` / `slds-show`, `slds-assistive-text`
(screen-reader-only — use this, NOT `slds-hidden`, for a11y text), `slds-truncate`
(+ `title`), `slds-is-relative` (spinner anchoring), `slds-border_top|bottom|…`,
`slds-theme_default|shade|inverse` (region tints).

---

## Customizing base components: `--slds-c-*` hooks

This is SLDS 1's signature customization mechanism — one documented hook set per
base component, precise enough to restyle a single control without touching its
internals. (SLDS 2 doesn't support component hooks yet, so lean on this heavily
while the org is on SLDS 1.)

To re-theme a base component (e.g. button colors in a special context), set its
**component hooks** on your host/container — never CSS-override its internals:

```css
/* ✅ sanctioned customization */
:host {
    --slds-c-button-brand-color-background: var(--slds-g-color-success-1, #056764);
}
/* ❌ forbidden — reaches into shadow DOM / SLDS classes */
lightning-button button { background: green; }
.slds-button_brand { background: green; }
```

Find a component's supported `--slds-c-*` hooks in its Component Library page
("Styling Hooks" section). If it isn't documented, it isn't supported.

---

## Shadow DOM CSS rules

| Selector | Verdict |
|---|---|
| `:host`, `:host(.state)` | ✅ component root styling |
| `.my-class` | ✅ auto-scoped to this component |
| `*` bare universal | ❌ use `:host *` if truly needed |
| `#some-id` | ❌ LWC rewrites ids at runtime |
| `c-child-component` | ❌ can't style children from parent CSS — pass state via `@api`, expose `--slds-c`-style custom props, or use `::part` if the child exposes parts |
| `:host-context()` | ❌ unsupported |
| `[lwc-xyz123]` compiler tokens | ❌ brittle, changes every build |

Styles do not cascade into child components. To let a parent influence your
component's look, define your own custom properties
(`var(--my-comp-gap, var(--slds-g-spacing-4, 1rem))`) as the API.

Dynamic styling from JS: compute a class string in a getter (`get rowClass()`), or
set custom properties (`this.template.host.style.setProperty('--my-x', v)`) — never
build `style="color:{c}"` template bindings (unsupported) and never toggle SLDS
classes from JS.

---

## When no hook exists

`transform`, `transition` timing (there are `--slds-g-duration-*` hooks for
duration), `z-index`, `cursor`, `overflow`, and specific dimensions
(`min-width: 7rem` for a label column) have no color-style hook equivalents.
Hardcoding those is acceptable when: (1) no hook or utility covers it, (2) a comment
marks it intentional, (3) it isn't a color.

```css
.my-field-label {
    /* no SLDS hook for label column width; intentional */
    min-width: 7rem;
}
```

---

## Validation (mandatory)

`@salesforce-ux/slds-linter` is built specifically for SLDS 2 migration rules (no
SLDS 1 mode, no version flag) — running it against SLDS 1 code will flag correct
`--slds-c-*` component-hook usage as violations. Don't use it here. Instead:

```bash
# Hunt for hardcoded values that should be hooks or utilities
grep -rnE '#[0-9a-fA-F]{3,6}\b|rgba?\(|[0-9]+px' path/to/component/*.css
```

Then eyeball every file against this checklist:

- every `var(--slds-g-*)` or `var(--slds-c-*)` has a fallback, and the hook is
  either in this file's tables or confirmed against the v1 site;
- no invented hook names — grep the component's Component Library "Styling Hooks"
  section if you're not sure one exists;
- every surface bg is paired with its on-* text hook;
- no `px` spacing that isn't on the 4-pt grid;
- zero hex/rgb/hsl in your CSS except inside `var()` fallbacks.

Also run Jest (`npm run test:unit`) and the full [checklist.md](checklist.md) before
calling a component done.
