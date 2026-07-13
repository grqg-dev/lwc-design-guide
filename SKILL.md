---
name: lwc-design-guide
description: Reference guide for generating or reviewing Salesforce Lightning Web Components (LWC) that look and behave like native Salesforce UI on SLDS 1 (current Lightning Experience default, not the newer SLDS 2/Cosmos theme) — base components (lightning-*), SLDS 1 global + component styling hooks, LWC decorators/lifecycle/event patterns, and accessibility rules. Use ONLY when the user explicitly says "/lwc-design-guide" or explicitly asks to invoke this skill. Do NOT auto-trigger this skill on casual mentions of LWC, Salesforce, or SLDS elsewhere in conversation — it is invoke-only.
---

# LWC Design Guide

A self-contained reference for building Lightning Web Components that look and behave
like native Salesforce UI on **SLDS 1** — the design system behind current Lightning
Experience themes, not the newer opt-in SLDS 2 / Cosmos theme. Sources: Salesforce's
official [sf-skills](https://github.com/forcedotcom/sf-skills) agent skills
(`experience-lwc-generate`, `design-systems-slds-apply`, `design-systems-slds-validate`),
the [Lightning Component Reference](https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/components.html),
the [LWC Developer Guide](https://developer.salesforce.com/docs/platform/lwc/guide), and
the [SLDS 1 site](https://v1.lightningdesignsystem.com/).

**Why SLDS 1 specifically matters:** the two design-system versions don't support the
same styling hooks. Per Salesforce's [Compare SLDS Versions](https://developer.salesforce.com/docs/platform/lwc/guide/create-components-css-slds1-slds2.html)
doc, component-level styling hooks (`--slds-c-*`) are fully supported in SLDS 1 but
**not yet supported in SLDS 2** — so this guide leans on them as a primary tool, not
a last resort. Dark mode ships with SLDS 2's Cosmos theme only and has no SLDS 1
equivalent. See [references/styling-guide.md](references/styling-guide.md) for the
full breakdown; its hook tables were spot-checked against the SLDS 1 site during this
rewrite, not exhaustively re-verified line by line — confirm any hook not already
used elsewhere in the codebase before shipping it.

## How to use this guide

| File | Read when |
|------|-----------|
| **This file** | Always, first. Prime directive + decision trees. |
| [references/component-dictionary.md](references/component-dictionary.md) | Before writing ANY markup. Every `lightning-*` base component with a gist, when-to-use hints, and gotchas. Also platform modules (navigation, toast, modal, LDS…). |
| [references/ux-guidelines.md](references/ux-guidelines.md) | When deciding *which* pattern to use: modal vs popover vs toast, form layout, empty/loading/error states, button hierarchy, density. |
| [references/styling-guide.md](references/styling-guide.md) | Before writing ANY CSS. SLDS 1 global + component styling hooks, colors, spacing, typography, shadow-DOM CSS rules. |
| [references/code-patterns.md](references/code-patterns.md) | When writing component JavaScript: decorators, wire vs imperative, events, communication, lifecycle, validation. |
| [references/anti-patterns.md](references/anti-patterns.md) | Always, as a final self-review. Catalog of mistakes LLMs make in LWC, each with a wrong/right pair. |
| [references/checklist.md](references/checklist.md) | Before declaring a component done. |

Each reference file over 100 lines has a `## Contents` TOC right under its title — skim
that first to jump to the relevant section instead of reading the whole file.

## The Prime Directive

> **Never build what the platform already provides.**

The single most common failure mode when agents generate Salesforce UI is *cobbling
together custom HTML/CSS for things that already exist* as accessible, themed, tested
base components. A hand-rolled `<div>` dropdown is never acceptable when
`lightning-combobox` exists. Before writing any UI element, walk this hierarchy:

```
1. Lightning Base Component  (lightning-*)          ← check component-dictionary.md FIRST
2. Platform module           (lightning/modal, lightning/toast, LightningConfirm…)
3. SLDS Blueprint            (exact slds-* classes, correct structure + ARIA)
4. Custom markup styled ONLY with SLDS 1 styling hooks (var(--slds-g-*, fallback) or var(--slds-c-*, fallback))
```

Stop at the first level that satisfies the requirement. Only fall through when you have
confirmed (in component-dictionary.md) that no base component covers the need.

**Red flags that you are about to reinvent the platform** — if you catch yourself
writing any of these, stop and use the mapped component instead:

| You are writing… | Use instead |
|---|---|
| `<div>` + `onclick` acting as a button | `lightning-button` / `lightning-button-icon` |
| `<input>` / `<select>` / `<textarea>` raw HTML | `lightning-input` / `lightning-select` / `lightning-textarea` |
| A custom dropdown with a filtered list | `lightning-combobox` (static options) or `lightning-record-picker` (records) |
| An HTML `<table>` with sort arrows and checkboxes | `lightning-datatable` |
| A hand-built overlay with `slds-modal` markup | `LightningModal` (`lightning/modal`) |
| `window.alert()` / `window.confirm()` / `window.prompt()` | `LightningAlert` / `LightningConfirm` / `LightningPrompt` |
| A custom spinner GIF or CSS loader | `lightning-spinner` |
| Inline SVG icons or emoji as icons | `lightning-icon` (SLDS icon set) |
| A CRUD form querying fields via Apex | `lightning-record-form` / `lightning-record-edit-form` |
| `window.location.href = …` to navigate | `NavigationMixin` (`lightning/navigation`) |
| A custom toast/snackbar div | `ShowToastEvent` or `LightningToast` |
| A hand-rolled tab strip | `lightning-tabset` + `lightning-tab` |
| A media-query grid system in CSS | `lightning-layout` or SLDS grid utilities |
| Fetch/XHR to Salesforce REST from the client | LDS wire adapters, GraphQL wire adapter, or Apex |

## Decision tree: data access

```
Need to show/edit a single record's fields?
├─ Standard layout is fine        → lightning-record-form
├─ Custom layout, standard fields → lightning-record-edit-form / record-view-form
│                                    + lightning-input-field / output-field
├─ Need raw field values in JS    → @wire(getRecord) from lightning/uiRecordApi
Need lists / related records / filtering?
├─ Object supported by UI API     → GraphQL wire adapter (lightning/uiGraphQLApi)
├─ Complex query / aggregation    → Apex @AuraEnabled(cacheable=true) + @wire
Need to write data?
├─ Single record, simple          → record-form components (built-in save)
├─ Single record, LDS             → createRecord / updateRecord (lightning/uiRecordApi)
├─ Multiple records / logic / callouts → imperative Apex (NOT cacheable)
Need cross-component messaging on one page?
└─ Same parent → events up, @api down.  Different DOM trees → Lightning Message Service.
```

Details and code for each branch: [references/code-patterns.md](references/code-patterns.md).

## Decision tree: interrupting or informing the user

```
Result of a user action, transient, no reply needed     → Toast
Needs an explicit OK / Cancel decision                  → LightningConfirm (or LightningModal for rich content)
Blocking task with its own form or multi-field content  → LightningModal
Persistent condition on the page (config missing, etc.) → Scoped notification / inline alert markup
Contextual help on hover/focus                          → lightning-helptext (info bubble) or popover
Field validation problem                                → Inline on the field (never a toast)
```

Details: [references/ux-guidelines.md](references/ux-guidelines.md).

## High-signal rules (the 20 that matter most)

**Markup**
1. Base components first — see the Prime Directive above.
2. Templates bind **properties and getters only**. No arithmetic, ternaries, method
   calls, comparisons, `&&`/`||`, object literals, or template literals in `{…}`
   bindings. Put the logic in a JS getter. (Complex template expressions are Beta as of
   API 66 / Spring '26 — do not rely on them for production code.)
3. Use `lwc:if` / `lwc:elseif` / `lwc:else`. The old `if:true` / `if:false` are
   deprecated.
4. Every `for:each` row sets `key={item.Id}` — a **stable unique id, never the index**.
5. Event handlers take no arguments in markup: `onclick={handleClick}`. Pass row context
   via `data-*` attributes, read from `event.currentTarget.dataset`.

**JavaScript**
6. `@api` properties are read-only from the inside — never mutate them; copy to a
   private property instead.
7. `@track` only for objects/arrays you mutate in place. Primitives and reassigned
   objects are reactive without it. (Prefer immutable reassignment over @track.)
8. `@wire` for reactive reads; imperative calls for user-triggered actions and all DML.
   Wire parameters react via `'$prop'` string syntax.
9. Custom events: lowercase names without `on` prefix (`recordselect`, not
   `onRecordSelect`); default to `{ bubbles: false, composed: false }`; pass copies of
   objects in `detail`, never live references.
10. Clean up in `disconnectedCallback` everything you attached in `connectedCallback`
    (listeners, subscriptions, observers, timers).
11. Never touch the DOM in `constructor`; guard `renderedCallback` against re-render
    loops (never set reactive props there unconditionally).
12. Navigate with `NavigationMixin`, never `window.location`.

**Styling**
13. No hardcoded colors — every color is `var(--slds-g-color-…, fallback)`.
14. Never override `.slds-*` classes or base-component internals; use component
    styling hooks (`--slds-c-*` — SLDS 1's flagship per-component customization
    mechanism, not yet supported in SLDS 2) and custom-prefixed classes for your
    own markup.
15. Never invent hook names — hook families have irregular naming
    (`--slds-g-font-scale-2` exists, `--slds-g-font-size-2` does not; all color hooks
    end in a number). Use only hooks listed in [references/styling-guide.md](references/styling-guide.md),
    and confirm anything unfamiliar against the SLDS 1 site before shipping it.
16. Spacing via SLDS utilities (`slds-p-around_medium`, `slds-m-bottom_small`) or
    spacing hooks — no magic pixel values. No dark-mode styling — it doesn't exist
    on SLDS 1.

**Accessibility & UX**
17. Every `lightning-icon` gets `alternative-text` (empty string `""` if decorative);
    every icon-only button gets a label describing the **action**.
18. Every component handles all four states: loading, error, empty, success — with
    `lightning-spinner`, inline error text, and an empty state (see ux-guidelines.md).
19. Color is never the only signal — pair it with an icon or text.
20. Everything reachable and operable by keyboard; visible focus never removed.

## Validating output

`@salesforce-ux/slds-linter` is built exclusively for SLDS 2 migration rules (no
SLDS 1 mode) — running it here will flag correct `--slds-c-*` usage as violations.
Don't use it. Instead:

```bash
# Hunt for hardcoded values that should be hooks or utilities
grep -rnE '#[0-9a-fA-F]{3,6}\b|rgba?\(|[0-9]+px' path/to/component/*.css

# Jest unit tests
npm run test:unit

# Local preview with hot reload (needs an org connection)
sf lightning dev component   # or: sf lightning dev app / site
```

Then run the full [references/checklist.md](references/checklist.md).

## Looking up official docs

Every base component's canonical documentation and live examples:

```
https://developer.salesforce.com/docs/component-library/bundle/<component-name>/documentation
e.g. https://developer.salesforce.com/docs/component-library/bundle/lightning-datatable/documentation
```

SLDS 1 component blueprints and UX guidance: https://v1.lightningdesignsystem.com/
Working example components (official): https://github.com/trailheadapps/lwc-recipes
