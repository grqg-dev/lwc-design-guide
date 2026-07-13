# UX Guidelines for Native-Feeling Salesforce Components

## Contents

- [1. Look like the platform, not like a website](#1-look-like-the-platform,-not-like-a-website)
- [2. Page & region anatomy](#2-page-&-region-anatomy)
- [3. Button hierarchy & placement](#3-button-hierarchy-&-placement)
- [4. Choosing a feedback pattern](#4-choosing-a-feedback-pattern)
- [5. The four states — every data component renders all of them](#5-the-four-states-every-data-component-renders-all-of-them)
- [6. Forms](#6-forms)
- [7. Lists & tables](#7-lists-&-tables)
- [8. Icons](#8-icons)
- [9. Density, spacing, and type rhythm](#9-density,-spacing,-and-type-rhythm)
- [10. Accessibility as UX (the parts agents skip)](#10-accessibility-as-ux-the-parts-agents-skip)
- [11. Writing UI text](#11-writing-ui-text)


How to make choices that read as "built by Salesforce" — pattern selection, layout
rhythm, feedback, and states. Component mechanics live in
[component-dictionary.md](component-dictionary.md); these are the *judgment calls*.

---

## 1. Look like the platform, not like a website

Lightning Experience users live in a dense, consistent UI all day. A component feels
native when it:

- uses **SLDS type scale and spacing** (13px base font, 4-pt spacing grid) — no
  oversized hero text, no 60px padding, no marketing whitespace;
- uses the **standard color economy** — ~85% neutral surfaces, ~5% brand/accent
  (one primary action), ~10% expressive (data viz only). If your component is
  colorful, it's wrong;
- puts content in **cards** on record/app pages, with the entity icon and a plain
  title — not free-floating panels with custom headers;
- uses **sentence case** for everything except product names ("New case", not
  "New Case" or "NEW CASE") — labels short, no exclamation marks, no chatty copy;
- **never animates** beyond what base components do themselves. No fades, slides,
  bounces, or custom transitions;
- respects the user's **display density** setting — which happens automatically if
  you use base components and SLDS spacing utilities, and breaks if you hardcode sizes.

## 2. Page & region anatomy

```
Record page region / App page
└── lightning-card  (title + standard:object icon + actions slot)
    ├── body: slds-p-horizontal_medium
    │   ├── content (layout grid, datatable, form fields, …)
    │   └── states: loading / error / empty / data  ← ALL FOUR, always
    └── footer slot: "View all" style links only
```

- One card = one job. Two unrelated features = two components.
- Card header actions: max 2 buttons, or 1 button + overflow menu
  (`lightning-button-menu`). More than that belongs inside the body.
- Don't put page-level headers (`slds-page-header`) inside cards; that blueprint is
  for full-page/app-tab layouts.
- Component width is controlled by the page (App Builder region) — build fluid,
  never fix widths in px. Test in narrow (300px sidebar) and wide regions.
- Mobile: check `@salesforce/client/formFactor`; datatables and multi-column grids
  need a stacked alternative on `Small`.

## 3. Button hierarchy & placement

| Emphasis | Variant | Rules |
|---|---|---|
| Primary | `brand` | **One per view/section.** The action the user came to do. |
| Secondary | `neutral` | Everything else. |
| Destructive | `destructive` | Delete/remove. Always confirm irreversible ones (LightningConfirm). |
| Tertiary/inline | `base` | Link-like: "View all", "Show more". |

- Button order in modals/forms: **Cancel (neutral) on the left, primary on the right.**
- Verb-first labels: "Save", "Delete 3 items", "New case" — never "OK", "Yes", "Click here".
- Icon-only buttons only for universally recognized actions (✕ close, ✎ edit, ⟳ refresh)
  and always with `alternative-text` + `title`.
- Don't stack buttons vertically in desktop layouts; group with
  `lightning-button-group` when related.

## 4. Choosing a feedback pattern

| Situation | Pattern | Why |
|---|---|---|
| Action succeeded ("Saved") | Toast, `success`, dismissible | Transient, no decision needed |
| Background/bulk action failed but recoverable | Toast, `error`, `sticky` | Must be seen, but not blocking |
| Field input invalid | **Inline on the field** (`reportValidity`, `setCustomValidity`) | Error belongs where the fix is. NEVER a toast for validation. |
| Whole form failed to submit | Inline scoped notification at top of form + per-field errors | User needs a persistent summary while fixing |
| Irreversible action ("Delete?") | `LightningConfirm` (theme `warning`) | Explicit decision required |
| Must-read blocking info | `LightningAlert` | Rare — reserve for real stops |
| Complex interaction (form, wizard, preview) | `LightningModal` | Own workspace, keeps page context |
| Persistent page-level condition (offline, missing config) | Alert banner blueprint at top of region | Stays until resolved |
| Passive extra context | `lightning-helptext` / `field-level-help` | Discoverable, not intrusive |

Toast copy: title = outcome ("Account created"), message = only if it adds facts
(record name, count, link via `messageData`). No "Success!" titles with the outcome
buried in the message.

## 5. The four states — every data component renders all of them

**Loading.** `lightning-spinner` overlaying the region (`slds-is-relative` container),
with existing content still visible on refresh. For first load of list-heavy UIs,
prefer SLDS stencils/skeletons only if already used nearby; a spinner is always
acceptable. Never an empty white box.

**Error.** Friendly summary + what to do next, plus retry when possible. Show the raw
message small/expandable, never a raw JSON dump. Reduce LDS/Apex error shapes with a
shared `reduceErrors` helper (see code-patterns.md). Never fail silently and never
`console.log` as the only handling.

**Empty.** `lightning-empty-state` (or illustration + text): say *why* it's empty and
*what to do about it* ("No contacts match your filters. Try clearing filters."),
CTA button when the fix is one action. An empty datatable body with headers floating
over nothing is not an empty state.

**Data.** The happy path — with counts where useful ("12 items"), and pagination or
infinite loading past ~50 rows.

State selection in the template — one getter-driven block, mutually exclusive:

```html
<template lwc:if={isLoading}> <lightning-spinner alternative-text="Loading"></lightning-spinner> </template>
<template lwc:elseif={errorText}> <c-inline-error text={errorText} onretry={handleRetry}></c-inline-error> </template>
<template lwc:elseif={isEmpty}> <lightning-empty-state …></lightning-empty-state> </template>
<template lwc:else> …data… </template>
```

## 6. Forms

- **Field order:** most important first; group related fields; one column for ≤5
  fields or narrow regions, two columns max on desktop (`columns="2"` /
  `lightning-layout`). Never three.
- **Labels always visible.** `variant="label-hidden"` only when an adjacent visible
  label exists (e.g. datatable inline edit); placeholder text is NOT a label.
- **Required:** set `required` (renders the red asterisk) and write a specific
  `message-when-value-missing`. Don't mark everything required.
- **Defaults:** prefill what you know (current user, today, record context via
  `defaultFieldValues`), never make users re-enter known context.
- **Validation timing:** validate a field on blur/change; validate the form on
  submit with the query-all-inputs pattern; **focus the first invalid field** after a
  failed submit.
- **Picklists:** real field values via `getPicklistValues` — never hardcode a copy
  of an org's picklist.
- **Save behavior:** disable the submit button while saving (spinner in-region),
  toast on success, and either close (modal) or navigate/reset intentionally. Warn
  before discarding dirty state (`LightningConfirm`).
- **Real records:** default to `lightning-record-form` / `record-edit-form` so field
  types, FLS, and help text come from metadata instead of re-implementation.

## 7. Lists & tables

| Data shape | Use |
|---|---|
| Many rows × several typed columns, sorting/selection/actions | `lightning-datatable` |
| Hierarchical rows | `lightning-tree-grid` |
| Few items, one entity per row with title + 2–3 details | `lightning-tile` list or SLDS `slds-has-dividers` list |
| Label/value pairs for one record | `lightning-record-view-form` / SLDS description list |
| Cross-object browse with visual identity | Tiles/cards in a `lightning-layout` grid |

Datatable judgment:
- Columns: only what users act on — 4–7 desktop columns; first column = record name
  as a link (url column type) to the record page.
- Checkbox column only if bulk actions exist (`hide-checkbox-column` otherwise).
- Row-level actions in the action column overflow menu, not a row of icon buttons.
- Past ~50 rows: paginate or `enable-infinite-loading`; past ~10 columns: rethink
  the screen.

## 8. Icons

- Utility icons for UI affordances, standard icons for object identity (card
  headers, tiles, avatarless entities). Never mix categories decoratively.
- Verify the icon name exists (lightningdesignsystem.com/icons). Common safe picks:
  `utility:add`, `utility:close`, `utility:check`, `utility:chevronright`,
  `utility:search`, `utility:refresh`, `utility:warning`, `utility:error`,
  `utility:info`, `utility:success`, `utility:edit`, `utility:delete`,
  `utility:settings`, `utility:download`.
- Icon + color must agree with meaning (`utility:error` + error color). Meaning
  must ALSO be present as text — color/icon alone never carries it.

## 9. Density, spacing, and type rhythm

- Spacing steps only: 4 / 8 / 12 / 16 / 24 / 32 px via `slds-p-*` / `slds-m-*`
  utilities (`xx-small`→`x-large`). Related items get small gaps, sections get
  `medium`/`large`. If you're typing `margin: 13px`, stop.
- Type: `slds-text-heading_small|medium|large` for headings,
  `slds-text-body_regular|small`, `slds-text-title` (uppercase section label),
  `slds-text-color_weak` for secondary text. Don't invent font sizes for emphasis —
  use weight and the weak color.
- Truncate, don't wrap, in dense rows: `slds-truncate` **with `title`** so the full
  value survives.
- Alignment: numbers right-aligned in tables, text left-aligned; never center body text.

## 10. Accessibility as UX (the parts agents skip)

- Focus: after opening a modal → first focusable inside; after closing → back to the
  trigger (LightningModal handles both); after deleting a list item → next item.
- Announce async results to screen readers: `aria-live="polite"` region for counts
  ("12 results"), `role="alert"` for errors. Toasts announce themselves.
- Keyboard: anything clickable is a real `button`/link or has `tabindex="0"` +
  Enter/Space handling; arrow keys within composite widgets (menus, tabs — free if
  you use base components).
- Contrast: SLDS hooks guarantee it; hardcoded grays (`#999` on white) are how you
  fail WCAG. 4.5:1 body text, 3:1 large text.
- Test: tab through the whole component; everything reachable, visible focus ring at
  every stop, no traps.

## 11. Writing UI text

- Sentence case everywhere (headings, buttons, labels, menu items).
- Concrete verbs, object included when ambiguous: "Delete 3 files", "New contact".
- Errors: what happened + how to fix, in that order, no codes first, no blame
  ("Enter a date after today", not "Invalid input!").
- Empty states: reason + next step, one sentence each.
- No jargon leaks: users see "record", "list view", "related list" — not "SObject",
  "DML", "query".
- Translatable apps: all strings via `@salesforce/label/*`, never concatenate
  sentence fragments around variables.
