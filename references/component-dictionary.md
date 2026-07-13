# Base Component Dictionary

## Contents

- [Actions & menus](#actions-&-menus)
- [Containers & layout](#containers-&-layout)
- [Visual](#visual)
- [Inputs](#inputs)
- [Record forms (LDS)](#record-forms-lds)
- [Navigation components](#navigation-components)
- [Alerts, toasts & prompts](#alerts,-toasts-&-prompts)
- [Formatted output](#formatted-output)
- [Progress & loading](#progress-&-loading)
- [Tables & trees](#tables-&-trees)
- [Patterns with NO base component (use SLDS blueprint markup)](#patterns-with-no-base-component-use-slds-blueprint-markup)
- [Platform modules (`lightning/*`)](#platform-modules-lightning/)
- [Scoped `@salesforce/*` imports](#scoped-salesforce/-imports)


Every Lightning base component in the `lightning` namespace, with a gist, when to
use it, when **not** to, and gotchas. Roster verified against the official
[Lightning Component Reference](https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/components.html)
(July 2026).

**Rule zero: if a component exists in this file, you do not build your own version of it.**

Official docs + live examples for any entry:
`https://developer.salesforce.com/docs/component-library/bundle/<name>/documentation`

Contents:
[Actions & menus](#actions--menus) ·
[Containers & layout](#containers--layout) ·
[Visual](#visual) ·
[Inputs](#inputs) ·
[Record forms (LDS)](#record-forms-lds) ·
[Navigation components](#navigation-components) ·
[Alerts, toasts & prompts](#alerts-toasts--prompts) ·
[Formatted output](#formatted-output) ·
[Progress & loading](#progress--loading) ·
[Tables & trees](#tables--trees) ·
[Patterns with NO base component](#patterns-with-no-base-component-use-slds-blueprint-markup) ·
[Platform modules](#platform-modules-lightning) ·
[Scoped imports](#scoped-salesforce-imports)

---

## Actions & menus

### lightning-button
**Gist:** The standard button — text label, optional icon, five variants.
**Use for:** Every textual action trigger.
**Don't:** Style a `<div>`/`<a>` as a button; don't use raw `<button>` with SLDS classes.
**Hints:**
- `variant`: `brand` (primary — max one per view), `neutral` (default/secondary),
  `destructive` (deletes), `destructive-text` (lower-emphasis delete), `success`, `base` (link-style).
- `icon-name="utility:add"` + `icon-position` for icon+text.
- Set `type="submit"` inside `lightning-record-edit-form` to trigger save.
- Disable while an async action is in flight to prevent double submits.

```html
<lightning-button variant="brand" label="Save" onclick={handleSave} disabled={isSaving}>
</lightning-button>
```

### lightning-button-icon
**Gist:** Icon-only button (utility icon).
**Use for:** Compact actions: close ✕, edit ✎, refresh, overflow rows.
**Don't:** Use for the primary action of a screen (icon-only is low affordance).
**Hints:** `alternative-text` is **mandatory** and describes the action ("Close dialog",
not "X icon"). Add `title` for the hover tooltip. `variant="bare"` for chromeless.

### lightning-button-icon-stateful
**Gist:** Icon button that stays pressed/unpressed (`selected` attribute).
**Use for:** Toggles like like/favorite/mute in toolbars.
**Hints:** You manage `selected` yourself in the click handler; announces state via `aria-pressed`.

### lightning-button-stateful
**Gist:** Text button with three label states (`label-when-off/on/hover`).
**Use for:** Follow/Following, Subscribe/Subscribed.
**Hints:** Set `state={isFollowing}`; provide all three labels or it looks broken on hover.

### lightning-button-group
**Gist:** Visually joins related buttons into one segmented control.
**Use for:** A row of related actions (e.g. Edit | Delete | Clone), view switchers.
**Don't:** Group unrelated actions; don't nest non-button content.
**Hints:** Children must be `lightning-button`, `lightning-button-icon`,
`lightning-button-menu`, or `lightning-button-stateful`. Overflow pattern = last child
is a `lightning-button-menu` with the extra actions.

### lightning-button-menu
**Gist:** Dropdown menu button (the ▾ menu). THE way to do action menus.
**Use for:** Overflow/row actions, "more actions" menus.
**Don't:** Hand-roll a dropdown out of divs — this is the #1 reinvention offender.
**Hints:** Children are `lightning-menu-item` (+ `lightning-menu-divider`,
`lightning-menu-subheader`). Listen for `onselect`, read `event.detail.value`.
`menu-alignment="right"` (or `auto`) prevents viewport clipping; `variant="border-filled"`
for toolbar look; `alternative-text` required.

```html
<lightning-button-menu alternative-text="More actions" menu-alignment="right" onselect={handleMenuSelect}>
    <lightning-menu-item value="edit" label="Edit"></lightning-menu-item>
    <lightning-menu-item value="delete" label="Delete"></lightning-menu-item>
</lightning-button-menu>
```

### lightning-menu-item / lightning-menu-divider / lightning-menu-subheader
**Gist:** Children of `lightning-button-menu`: entries, separators, section headers.
**Hints:** `lightning-menu-item` supports `checked` (for checkable menus), `icon-name`,
`href` (link behavior), `disabled`. Set `value` — that's what `onselect` returns.

### lightning-click-to-dial
**Gist:** Renders a phone number that dials via Open CTI / Voice when clicked.
**Use for:** Phone fields in consoles with telephony.
**Hints:** Only active when a CTI implementation is present; degrades to plain text otherwise.

### lightning-flow
**Gist:** Embeds and launches a screen flow inside your component.
**Use for:** Reusing declarative flow logic in custom UI.
**Hints:** Set `flow-api-name` and `flow-input-variables`; handle `onstatuschange`
(`event.detail.status === 'FINISHED'`) to close/redirect.

---

## Containers & layout

### lightning-card
**Gist:** The standard content container: title, icon, actions slot, footer slot.
**Use for:** Any block of related content on a record page / app page.
**Don't:** Rebuild with `slds-card` divs; don't nest cards inside cards.
**Hints:** `title` attr for plain text or `<span slot="title">` for rich; `icon-name`
shows the entity icon; `<div slot="actions">` for header buttons; `<div slot="footer">`.
Body content needs its own padding: wrap in `slds-p-horizontal_medium` (card body is flush).

```html
<lightning-card title="Open Cases" icon-name="standard:case">
    <lightning-button slot="actions" label="New" onclick={handleNew}></lightning-button>
    <div class="slds-p-horizontal_medium">…body…</div>
    <p slot="footer">Updated {lastRefreshed}</p>
</lightning-card>
```

### lightning-layout / lightning-layout-item
**Gist:** Responsive flexbox grid as components (wraps the SLDS grid).
**Use for:** Page/section structure without writing grid CSS.
**Don't:** Write custom media queries for basic column layouts.
**Hints:** On `lightning-layout`: `multiple-rows`, `horizontal-align`, `vertical-align`,
`pull-to-boundary`. On items: `size` (1–12 of 12), responsive `small-device-size` /
`medium-device-size` / `large-device-size`, `padding="around-small"`, `flexibility="auto"`.
Equivalent SLDS utility classes (`slds-grid`/`slds-col`/`slds-size_*`) are equally
acceptable — pick one style per component and stay consistent.

```html
<lightning-layout multiple-rows>
    <lightning-layout-item size="12" medium-device-size="6" padding="around-small">…</lightning-layout-item>
    <lightning-layout-item size="12" medium-device-size="6" padding="around-small">…</lightning-layout-item>
</lightning-layout>
```

### lightning-tabset / lightning-tab
**Gist:** Accessible tab strip + panels.
**Use for:** Switching between peer content views in one region.
**Don't:** Hand-roll `role="tablist"` markup — keyboard/ARIA is done for you.
**Hints:** `variant`: `standard`, `scoped` (boxed, for nested regions), `vertical`.
Tab content is lazy: rendered first time its tab activates (and stays rendered).
`onactive` on `lightning-tab` for load-on-demand. Keep to ~6 tabs or fewer — when
tabs don't fit, the component collapses extras into a "More" overflow menu on its own.

### lightning-accordion / lightning-accordion-section
**Gist:** Vertical stack of expandable sections.
**Use for:** Long grouped content where users need one/few groups at a time.
**Don't:** Use for 2 short sections (just show them); don't use as navigation.
**Hints:** `allow-multiple-sections-open` on the accordion; `active-section-name`
controls the open one; each section needs a unique `name`. `onsectiontoggle` to react.

### lightning-tile
**Gist:** Compact record summary: linked title + detail rows, optional media/avatar.
**Use for:** Record items in list/grid layouts less heavy than cards.
**Hints:** Put it inside `slds-has-dividers_around-space` lists; `type="media"` with an
avatar in the `media` slot; `actions` attr renders an overflow menu (fires `onactiontriggered`).

### lightning-carousel / lightning-carousel-image
**Gist:** Auto-scrolling image slides with indicators.
**Use for:** A small set (2–5) of promotional images. Rare in admin UIs.
**Don't:** Use for data or as primary navigation.
**Hints:** `disable-auto-scroll` respects users; each `lightning-carousel-image` takes
`src`, `header`, `description`, `href`.

### lightning-modal-header / lightning-modal-body / lightning-modal-footer
**Gist:** Structural children used inside a `LightningModal` component (see
[lightning/modal](#lightningmodal) below). There is **no** `<lightning-modal>` tag.
**Hints:** Header takes `label` (the title). Put action buttons in the footer,
primary action on the right.

### lightning-quick-action-panel
**Gist:** Standard header/footer chrome for **quick action** LWCs (headless or screen).
**Use for:** Components invoked as object quick actions so they match standard action UI.
**Hints:** Use with `lightning/actions` (`CloseActionScreenEvent`) to close the action.

---

## Visual

### lightning-icon
**Gist:** Renders an SLDS icon (utility / standard / action / custom / doctype sprite).
**Use for:** All iconography.
**Don't:** Inline your own SVGs or use emoji; don't guess icon names — verify the icon
exists at https://www.lightningdesignsystem.com/icons/.
**Hints:** `icon-name="utility:success"`; `alternative-text` mandatory (use `""` only
when purely decorative next to visible text); `size`: `xx-small`→`large`; `variant`:
`inverse`, `success`, `warning`, `error` (utility icons only).
Category cheat: **utility** = UI affordances, **standard** = Salesforce objects,
**action** = round action icons, **doctype** = file types.

### lightning-badge
**Gist:** Small static label chip.
**Use for:** Counts, statuses, tags (non-interactive).
**Don't:** Use as a button/filter (that's `lightning-pill` or a button); don't rely on
color alone for status meaning — the label text carries it.
**Hints:** `icon-name` optional. Custom colors via `--slds-c-badge-*` hooks, not CSS overrides.

### lightning-pill / lightning-pill-container
**Gist:** Removable token (label + ✕), e.g. applied filters, multi-select selections.
**Use for:** User-removable selections.
**Don't:** Use for static labels (that's a badge).
**Hints:** Handle `onremove` — removal does NOT happen automatically; you update the list.
`lightning-pill-container` lays out many pills + `onitemremove` with `event.detail.index`.
`has-error` shows a warning pill.

### lightning-avatar
**Gist:** User/record image with automatic fallback chain.
**Use for:** People/entity identity next to content.
**Hints:** Fallback order: `src` → `initials` + `fallback-icon-name` (e.g.
`standard:account`). `variant="circle"` for people, square for records.

### lightning-helptext
**Gist:** The little ⓘ that shows a tooltip popover on hover/focus.
**Use for:** Short field-level explanations.
**Don't:** Build a custom tooltip; don't put critical info only in a tooltip.
**Hints:** `content` is plain text. For inputs, prefer the `field-level-help`
attribute on `lightning-input` (renders the same thing, correctly placed).

### lightning-empty-state
**Gist:** Standard "nothing here" display (illustration + heading + body).
**Use for:** Empty lists/search results, first-run states.
**Don't:** Show a blank region or a lone "No data" string.
**Hints:** Newer component — if unavailable in your org's API version, use
`lightning-illustration` or the SLDS illustration blueprint with heading + guidance text
+ a call-to-action button.

### lightning-illustration
**Gist:** SLDS illustration images for empty/error states.
**Hints:** Pair with a short heading ("No results") and one help sentence, optional CTA.

### lightning-dynamic-icon
**Gist:** Small animated icons (`ellie`, `eq`, `score`, `strength`, `trend`, `waffle`).
**Use for:** Live-status flourishes (typing indicator, playing audio).
**Don't:** Use instead of `lightning-spinner` for loading.

### lightning-map
**Gist:** Google map with markers, optional list of locations.
**Use for:** Displaying addresses/geolocations.
**Hints:** `map-markers` array (each: `location` + `title`/`description`);
`markers-title`; single marker → auto-centered. No API key needed. Counts toward
Google Maps allocation; renders in an iframe (no custom styling inside).

---

## Inputs

> All input components share the constraint-validation API: `checkValidity()`,
> `reportValidity()`, `setCustomValidity(msg)`, `validity`. They render their own
> label, required asterisk, help text, and error message — never wrap them in your
> own `<label>` or error div. See [code-patterns.md](code-patterns.md#form-validation)
> for the standard validate-all-then-submit pattern.

### lightning-input
**Gist:** The workhorse single-line input. `type` variants: `text` (default), `number`,
`email`, `password`, `tel`, `url`, `search`, `date`, `datetime`, `time`, `checkbox`,
`toggle`, `file`, `color`, and more.
**Use for:** Nearly every scalar user entry.
**Don't:** Use raw `<input>`; don't build custom date pickers (type="date" gives you the
SLDS calendar, localized); don't build a custom toggle (type="toggle").
**Hints:**
- Value in handlers: `event.target.value` — except checkbox/toggle → `event.target.checked`.
- `onchange` fires per keystroke in LWC (unlike DOM change) — debounce searches (~300 ms).
- Built-in validation attrs: `required`, `min`, `max`, `step`, `pattern`, `max-length`,
  plus `message-when-*` overrides for friendly errors.
- `field-level-help` renders the ⓘ helptext. `variant="label-hidden"` still requires
  `label` (used for assistive tech).
- `type="search"` shows the magnifier + clear ✕; `type="number"` supports
  `formatter="currency|percent"`.

```html
<lightning-input type="email" label="Work Email" required value={email}
    message-when-value-missing="Enter an email so we can reach you"
    onchange={handleEmailChange}>
</lightning-input>
```

### lightning-textarea
**Gist:** Multi-line plain text with counter support.
**Hints:** `max-length` + built-in messages; auto-grows only via CSS `--slds-c-textarea-sizing-min-height`-style hooks; value via `event.target.value`.

### lightning-select
**Gist:** Native HTML `<select>` with SLDS skin.
**Use for:** Simple picklists, mobile-heavy contexts (native picker), long lists where
type-ahead isn't needed.
**Don't:** Use when you need type-ahead/search — that's combobox or record-picker.
**Hints:** Options are `<option>` children in the template (one of the few base
components using light-DOM-style children), or bind a generated list.

### lightning-combobox
**Gist:** SLDS dropdown (read-only input + picklist). Single select from static options.
**Use for:** Picklist-style choices from a fixed, known list.
**Don't:** Use for record lookup (→ `lightning-record-picker`); don't feed it thousands
of options; it does NOT support free text entry or true multi-select.
**Hints:** `options=[{label, value}]` built in JS (never inline in template);
`onchange` → `event.detail.value`. For picklist values of a field, wire
`getPicklistValues` from `lightning/uiObjectInfoApi` instead of hardcoding.

### lightning-radio-group
**Gist:** Single choice among few (2–5) always-visible options.
**Use for:** Short mutually-exclusive choices the user should see at a glance.
**Don't:** Use for >5 options (combobox) or binary on/off (checkbox/toggle).
**Hints:** `type="button"` renders as a segmented button group. `options` array +
`value`; `onchange` → `event.detail.value`.

### lightning-checkbox-group
**Gist:** Multi-select among few always-visible options.
**Hints:** `value` is an **array** of selected values; `onchange` → `event.detail.value` (array).

### lightning-dual-listbox
**Gist:** The "move items between Available/Selected columns" control.
**Use for:** Multi-select from medium lists (10–100) where reviewing and reordering
the selection matters (users can reorder the Selected column unless you set
`disable-reordering`).
**Don't:** Use for a handful of options (checkbox group) or huge lists (search UI).
**Hints:** `options`, `value` (array), `required-options` (locked-in values);
`min`/`max` selection counts; `onchange` → `event.detail.value`.

### lightning-record-picker
**Gist:** Record lookup with type-ahead search against any UI-API-supported object.
**Use for:** "Find a Contact/Account/…" — any single-record selection.
**Don't:** Build a custom search-as-you-type Apex lookup — this replaces that pattern.
**Hints:** `object-api-name` required; `filter` (matching criteria) and
`display-info` (secondary field) customize results; `onchange` →
`event.detail.recordId`; `onerror` for failures. Single-select only — for multi,
collect picks into pills yourself. Requires API ≥ 59.

```html
<lightning-record-picker label="Contact" placeholder="Search Contacts…"
    object-api-name="Contact" onchange={handleContactChange}>
</lightning-record-picker>
```

### lightning-file-upload
**Gist:** Managed file upload → ContentDocument, with drag-and-drop, progress, multi-file.
**Use for:** Attaching files to a record.
**Don't:** Build a custom `<input type="file">` + Apex base64 pipeline for ordinary
attachments.
**Hints:** `record-id` to attach; `accept` array of extensions; `onuploadfinished` →
`event.detail.files` (each has `documentId`). Guest/community use needs setup
(unauthenticated uploads org perm).

### lightning-input-rich-text
**Gist:** Rich text (HTML) editor with SLDS toolbar.
**Use for:** Formatted long text (descriptions, emails).
**Hints:** `formats` controls toolbar; value is HTML — display with
`lightning-formatted-rich-text`; sanitization is handled but still treat as HTML.
`lightning-rich-text-toolbar-button(-group)` add custom toolbar buttons.

### lightning-slider
**Gist:** Numeric input via drag handle.
**Use for:** Imprecise bounded values (percent, rating).
**Don't:** Use when exact entry matters (use `lightning-input type="number"`).
**Hints:** `min`/`max`/`step`; `onchange` → `event.detail.value`.

### lightning-input-address / lightning-input-name / lightning-input-location
**Gist:** Compound inputs for address (with optional Google autocomplete via
`show-address-lookup`), person name parts, and geolocation lat/long.
**Hints:** Values are per-subfield attributes (`street`, `city`, … / `first-name`,
`last-name`, …); `onchange` returns all parts in `event.detail`. Prefer these over
five separate inputs whenever the data is a real compound field.

---

## Record forms (LDS)

> These use Lightning Data Service: no Apex, no SOQL, FLS/CRUD respected
> automatically, shared cache with the rest of the page. **Default to these for
> single-record CRUD.** Decision: `record-form` (fastest, standard layout) →
> `record-edit-form`/`record-view-form` (custom layout, standard field widgets) →
> `uiRecordApi` wires (fully custom UI).

### lightning-record-form
**Gist:** Whole create/view/edit form in one tag — fields or full layout, built-in
edit pencils, save/cancel, error handling.
**Use for:** Standard-looking record forms with minimal code.
**Don't:** Fight it for custom layouts/conditional logic — switch to record-edit-form.
**Hints:** `mode`: `view` (inline-edit pencils), `edit`, `readonly`.
`layout-type="Full|Compact"` OR explicit `fields={fieldArray}` (import refs from
`@salesforce/schema/Object.Field`). `columns="2"`. Events: `onsuccess`
(`event.detail.id`), `onerror`. Omit `record-id` + provide `object-api-name` → create form.

```javascript
import NAME from '@salesforce/schema/Account.Name';
import INDUSTRY from '@salesforce/schema/Account.Industry';
fields = [NAME, INDUSTRY];
```
```html
<lightning-record-form record-id={recordId} object-api-name="Account"
    fields={fields} columns="2" mode="view" onsuccess={handleSuccess}>
</lightning-record-form>
```

### lightning-record-edit-form + lightning-input-field
**Gist:** Editable record form where YOU control layout; each field is an
`lightning-input-field` that renders the right widget for the field type
(picklist, lookup, date…) automatically.
**Use for:** Custom-layout create/edit with standard field behavior.
**Don't:** Mix `lightning-input` into it expecting auto-save — only
`lightning-input-field` participates in submit. Don't hand-build picklist/lookup
widgets for real record fields.
**Hints:** Submit via `<lightning-button type="submit">`; intercept with `onsubmit`
(`event.preventDefault()`, mutate `event.detail.fields`, then
`this.template.querySelector('lightning-record-edit-form').submit(fields)`).
Include `<lightning-messages>` for form-level errors. `onsuccess` → saved record.
Prepopulate on create: `value` on individual `lightning-input-field`s.

### lightning-record-view-form + lightning-output-field
**Gist:** Read-only counterpart; output fields format themselves per field type.
**Hints:** Zero-code display of any field incl. compound/reference fields with
correct locale formatting.

---

## Navigation components

### lightning-breadcrumbs / lightning-breadcrumb
**Gist:** Hierarchy trail ("Accounts > Acme > Contacts").
**Hints:** Each `lightning-breadcrumb` takes `label` + `href` or `onclick` (use
NavigationMixin `GenerateUrl` for real URLs so middle-click works).

### lightning-vertical-navigation (+ -item, -item-badge, -item-icon)
**Gist:** Left-rail navigation list with sections.
**Use for:** Settings pages, filter rails, multi-view containers.
**Hints:** `selected-item` + `onselect` (detail: item `name`); wrap items in
`lightning-vertical-navigation-section` with a `label`. `-item-badge` shows counts,
`-item-icon` adds icons.

> Programmatic navigation (records, tabs, URLs, web pages) is **not** a component —
> use [`lightning/navigation`](#lightningnavigation) below.

---

## Alerts, toasts & prompts

### ShowToastEvent (`lightning/platformShowToastEvent`)
**Gist:** Fire-and-forget notification banner, auto-dismisses. The default feedback
for completed actions in Lightning Experience.
**Use for:** "Saved", "3 records updated", recoverable failures of background actions.
**Don't:** Use for validation errors (inline on the field), for critical must-read info
(modal/confirm), or for information users need to reference later.
**Hints:** `variant`: `success` / `error` / `warning` / `info`; `mode`: `dismissible`
(default), `sticky` (stays), `pester` (no close ✕ — avoid). Keep `title` ≤ ~5 words;
`message` supports `{0}` placeholders with `messageData` links.

```javascript
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
this.dispatchEvent(new ShowToastEvent({ title: 'Account saved', variant: 'success' }));
```

### LightningToast (`lightning/toast`) + lightning-toast-container
**Gist:** Newer imperative toast API — works in LWR/Experience sites where
ShowToastEvent doesn't.
**Hints:** `Toast.show({ label, message, variant, mode }, this)`. Outside Lightning
Experience, add `<lightning-toast-container>` once at app root to host the toasts.

### LightningAlert / LightningConfirm / LightningPrompt (`lightning/alert|confirm|prompt`)
**Gist:** Modal replacements for `window.alert/confirm/prompt` (which are blocked or
unreliable in Lightning's sandboxed iframes).
**Use for:** "Are you sure?" confirmations (`LightningConfirm`), blocking notices
(`LightningAlert`), one-string input (`LightningPrompt`).
**Don't:** Ever call `window.alert/confirm/prompt`.
**Hints:** All are async static calls:

```javascript
import LightningConfirm from 'lightning/confirm';
const ok = await LightningConfirm.open({
    message: 'Delete 3 selected records? This can\'t be undone.',
    label: 'Delete records',          // modal title
    theme: 'warning'
});
if (ok) { … }
```

### LightningModal (`lightning/modal`)
**Gist:** THE modal API. You create a separate component extending `LightningModal`
(not LightningElement), compose it from `lightning-modal-header/body/footer`, and
open it imperatively. Focus trap, ESC, stacking, ARIA all handled.
**Use for:** Any dialog with real content: forms, wizards, detail previews.
**Don't:** Hand-roll `slds-modal` + backdrop markup with your own focus management —
only do that if `lightning/modal` is genuinely unavailable in the target context.
**Hints:**

```javascript
// myModal.js
import LightningModal from 'lightning/modal';
export default class MyModal extends LightningModal {
    @api content;                       // pass data in via .open({ ... })
    handleDone() { this.close('saved'); }  // value returned to opener
}
```
```html
<!-- myModal.html -->
<template>
    <lightning-modal-header label="Edit contact"></lightning-modal-header>
    <lightning-modal-body>{content}</lightning-modal-body>
    <lightning-modal-footer>
        <lightning-button label="Cancel" onclick={handleCancel}></lightning-button>
        <lightning-button variant="brand" label="Save" onclick={handleDone}
            class="slds-m-left_x-small"></lightning-button>
    </lightning-modal-footer>
</template>
```
```javascript
// opener
import MyModal from 'c/myModal';
const result = await MyModal.open({ size: 'small', content: this.row });
```
Sizes: `small`, `medium` (default), `large`, `full`. `disableClose` for unsaved-changes
guarding (then call `this.close()` yourself).

---

## Formatted output

Use these instead of manual `toLocaleString()` / string mangling — they localize per
user settings automatically.

| Component | Gist / hints |
|---|---|
| `lightning-formatted-text` | Plain text; `linkify` turns URLs/emails into links. Safe default for user content. |
| `lightning-formatted-rich-text` | Renders sanitized HTML (pairs with `lightning-input-rich-text`). |
| `lightning-formatted-number` | Decimals, `format-style="currency|percent"`, `currency-code`. Locale-aware separators. |
| `lightning-formatted-date-time` | Date/time with `year/month/day/hour/minute` display options + `time-zone`. Feed it ISO strings or epoch ms. |
| `lightning-formatted-time` | Time-only values (e.g. `"14:30:00.000"`). |
| `lightning-relative-date-time` | "3 hours ago" / "in 2 days"; auto-updates. Use in feeds/lists; pair with exact date in a `title`. |
| `lightning-formatted-email` | `mailto:` link with proper icon/behavior; `hide-icon` available. |
| `lightning-formatted-phone` | `tel:` link, formats NANP numbers. |
| `lightning-formatted-url` | Clickable link; `label`, `target`. Use for user-provided URLs (adds protocol handling). |
| `lightning-formatted-address` | Multi-line address, optional map link (`show-static-map`). |
| `lightning-formatted-name` | Locale-ordered person names from parts. |
| `lightning-formatted-location` | Lat/long pair display. |

---

## Progress & loading

### lightning-spinner
**Gist:** The loading indicator.
**Use for:** Any wait state within a region.
**Don't:** Use a custom CSS loader; don't blank the whole region (spinner overlays
existing content: give the container `position: relative` or `slds-is-relative`).
**Hints:** `alternative-text="Loading"` required; `size`: `x-small`→`large`;
`variant="brand"`. Show it via `lwc:if={isLoading}` over the region, not instead of it,
to avoid layout jumps.

### lightning-progress-bar
**Gist:** Determinate horizontal bar (0–100).
**Use for:** Known-duration/quantity progress (upload %, records processed).
**Don't:** Use for unknown waits (spinner) or steps (progress-indicator).

### lightning-progress-ring
**Gist:** Compact circular percent indicator; `variant="warning|expired"` for time-remaining semantics.

### lightning-progress-indicator + lightning-progress-step
**Gist:** Step tracker for wizards. `type="base"` (dots/bar) or `type="path"`
(chevron Path like Opportunity stages).
**Use for:** Multi-step flows — set `current-step` to the step `value`.
**Hints:** `has-error` marks the current step failed. Path type is for stage
progression, base type for wizards.

---

## Tables & trees

### lightning-datatable
**Gist:** Full-featured data grid: typed columns, sorting, row selection, inline edit,
row actions, infinite loading, virtualization.
**Use for:** Any tabular record data.
**Don't:** Hand-build `<table>` markup for interactive data; don't use datatable for
2-column label/value display (use description lists or output fields).
**Hints:**
- `key-field="Id"` is mandatory and must be unique.
- `columns` defined in JS. Column `type`s: `text`, `number`, `currency`, `percent`,
  `date`, `date-local`, `boolean`, `email`, `phone`, `url`, `action`, `button`,
  `button-icon`, plus custom types via subclassing.
- `data` must be plain flat objects — flatten lookups
  (`row.AccountName = row.Account?.Name`) before assigning; spread wire data
  (`[...data]` / deep-copy) since wire results are read-only.
- Sorting is YOUR job: set `sortable: true` on columns, handle `onsort`, sort a copy
  of the data, set `sorted-by`/`sorted-direction`.
- Row actions: column `{ type: 'action', typeAttributes: { rowActions } }`, handle
  `onrowaction` (`event.detail.action.name`, `event.detail.row`).
- Inline edit: `editable: true` columns + `ondraftvaluechange`/`onsave` +
  `draft-values`; call `updateRecord` then `refreshApex`, then clear drafts.
- Large lists: `enable-infinite-loading` + `onloadmore`.
- `hide-checkbox-column` unless you actually support bulk actions.
- URL column pattern: `{ label:'Name', fieldName:'recordUrl', type:'url', typeAttributes:{ label:{ fieldName:'Name' }, target:'_self' } }`.

### lightning-tree
**Gist:** Expandable hierarchy list (navigation-style).
**Hints:** `items` = nested `{label, name, items[], expanded}`; `onselect` → `event.detail.name`. Levels load all at once — for lazy loading manage `items` yourself on toggle.

### lightning-tree-grid
**Gist:** Datatable + expandable parent/child rows.
**Use for:** Hierarchical tabular data (account hierarchies, BOM).
**Hints:** Children nest under `_children`; `ontoggle` for lazy-loading children;
shares column definitions with datatable (no inline edit).

---

## Patterns with NO base component (use SLDS blueprint markup)

For these, copy the exact class structure + ARIA from the SLDS blueprint page —
do not improvise structure or invent class names.
Blueprints: `https://www.lightningdesignsystem.com/components/<name>/`

| Pattern | Blueprint | Notes |
|---|---|---|
| Page header (title + meta + actions bar) | `page-headers` | `slds-page-header` structure; use on app/home pages. |
| Alert banner (page-level system issue) | `alert` | `role="alert"`, theme classes `slds-alert_warning|error|offline`. |
| Scoped notification (inline region notice) | `scoped-notifications` | For in-card info/error blocks with icon. |
| Popover (rich anchored overlay) | `popovers` | Needs your own focus/dismiss handling; prefer helptext/menu/modal first. |
| Tooltip (custom, non-helptext) | `tooltips` | Prefer `lightning-helptext` or `title`. |
| Expandable section | `expandable-section` | `slds-section` + button header; or use accordion. |
| Docked form footer (sticky Save/Cancel) | `docked-form-footer` | For long edit forms. |
| Visual picker (selectable tiles) | `visual-picker` | Radio/checkbox semantics under the hood — keep the real inputs. |
| Activity timeline | `activity-timeline` | Chronological feed with icons. |
| Split view / master-detail rail | `split-view` | Console-style list + detail. |
| Welcome mat / onboarding overlay | `welcome-mat` | Rare; prefer in-app guidance features. |
| Global header/nav, app launcher | — | Never rebuild; these belong to the Lightning shell. |

---

## Platform modules (`lightning/*`)

Import these instead of using browser APIs or writing Apex plumbing.

### lightning/navigation
**Gist:** `NavigationMixin` — all page transitions.
**Hints:** `this[NavigationMixin.Navigate](pageReference)`;
`this[NavigationMixin.GenerateUrl]` for hrefs (so users can middle-click).
Page reference types: `standard__recordPage`, `standard__objectPage` (list/new —
`state.defaultFieldValues`), `standard__navItemPage`, `standard__webPage`,
`standard__component`. **Never `window.location` / `window.open` for in-app targets.**

### lightning/uiRecordApi
**Gist:** LDS record CRUD + cache: `getRecord`, `getFieldValue`, `getRecords`,
`createRecord`, `updateRecord`, `deleteRecord`, `getRecordCreateDefaults`,
`notifyRecordUpdateAvailable`.
**Hints:** `updateRecord` refreshes every LDS consumer of that record on the page —
this is why LDS beats Apex for single records. Import field refs from
`@salesforce/schema/…`, don't use raw strings.

### lightning/uiObjectInfoApi
**Gist:** `getObjectInfo` (labels, fields, record types), `getPicklistValues`,
`getPicklistValuesByRecordType`.
**Hints:** THE way to populate comboboxes with real picklist values (respects record
type + translations). Needs a `recordTypeId` — default one comes from `getObjectInfo`.

### lightning/uiListsApi & lightning/uiRelatedListApi
**Gist:** Wire adapters for list views (`getListRecordsByName`) and related lists
(`getRelatedListRecords`, `getRelatedListCount`).
**Hints:** Prefer over Apex for standard related-list data.

### GraphQL wire adapter (`lightning/uiGraphQLApi`)
**Gist:** `gql` queries against UI API objects with filtering, ordering,
cursor pagination — reactive and LDS-cached.
**Use when:** Lists with client-driven filters and no aggregate logic — removes the
need for a query Apex controller. (Mutations arrived GA with API 66 / Spring '26 in
the newer `lightning/graphql` module — verify org version before using.)

### @salesforce/apex (+ `@salesforce/apex/Class.method`)
**Gist:** `refreshApex(wiredResult)` to re-query a wired Apex result; import Apex
methods for `@wire` or imperative calls.
**Hints:** `cacheable=true` methods are wire-able and cached client-side;
DML methods must NOT be cacheable and are called imperatively. Full patterns in
[code-patterns.md](code-patterns.md).

### lightning/messageService (LMS)
**Gist:** Pub/sub across the page — between LWCs anywhere in the DOM, Aura, and
Visualforce.
**Use when:** Components do NOT share a template ancestor. Same parent? Use
events/@api instead.
**Hints:** `subscribe` in `connectedCallback`, `unsubscribe` in
`disconnectedCallback`, `APPLICATION_SCOPE` only when subscribers live outside the
active region. Message channel is metadata (`*.messageChannel-meta.xml`).

### lightning/refresh
**Gist:** `RefreshEvent` — ask standard record-page regions to refetch after your
component changes data outside LDS.

### lightning/platformResourceLoader
**Gist:** `loadScript` / `loadStyle` for static resources (chart libs etc.).
**Hints:** Load once in `renderedCallback` behind a guard flag; scripts run in
Lightning Web Security sandbox.

### lightning/platformWorkspaceApi
**Gist:** Console tab control (open/close/focus/label tabs). Check
`IsConsoleNavigation` wire before using.

### lightning/empApi
**Gist:** Subscribe to Platform Events / CDC / PushTopics from LWC.
**Hints:** `subscribe` returns a promise with the subscription; always `unsubscribe`
in `disconnectedCallback`; `onError` handler mandatory in production code.

### lightning/flowSupport
**Gist:** Events for components embedded IN flow screens:
`FlowNavigationNextEvent`, `FlowAttributeChangeEvent`, etc.
**Hints:** Only fire these when actually inside a flow; expose inputs/outputs via
`@api` + `targetConfig` in the meta XML.

### lightning/actions
**Gist:** For LWC quick actions: `CloseActionScreenEvent` closes the action panel.

### Others (use when relevant)
`lightning/pageReferenceUtils` (encode/decode default field values for create pages),
`lightning/logger` (structured logging to Event Monitoring), `lightning/mediaUtils`
(image compression on upload), `lightning/userConsentCookie` (consent state),
`lightning/confirm|alert|prompt|modal|toast` (covered above).

---

## Scoped `@salesforce/*` imports

| Import | Gives you |
|---|---|
| `@salesforce/schema/Object.Field` | Type-safe object/field references for LDS + record forms. Always prefer over string literals — survives renames, validates at deploy. |
| `@salesforce/apex/Class.method` | Apex method for wire/imperative use. |
| `@salesforce/label/c.My_Label` | Custom Label (translatable UI text). Use for all user-visible strings in packaged/multi-lang apps. |
| `@salesforce/resourceUrl/name` | Static resource URL (use with platformResourceLoader). |
| `@salesforce/user/Id`, `@salesforce/user/isGuest` | Current user id / guest check. |
| `@salesforce/userPermission/*`, `@salesforce/customPermission/*` | Permission checks for conditional UI. |
| `@salesforce/client/formFactor` | `Large`/`Medium`/`Small` — adapt layout for mobile. |
| `@salesforce/i18n/*` | Locale, currency, timezone, dir (RTL). |

**Never** hardcode ids, labels, URLs, or locale formats that one of these provides.
