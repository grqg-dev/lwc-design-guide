# Anti-Patterns Catalog — What NOT To Do

## Contents

- [A. Template anti-patterns](#a-template-anti-patterns)
- [B. Reinventing the platform](#b-reinventing-the-platform)
- [C. JavaScript anti-patterns](#c-javascript-anti-patterns)
- [D. CSS anti-patterns](#d-css-anti-patterns)
- [E. Data access anti-patterns](#e-data-access-anti-patterns)
- [F. UX anti-patterns](#f-ux-anti-patterns)


The systematic mistakes seen in LLM-generated LWC, each with the wrong version and
the correction. **Run through this file as a self-review before finishing any
component.** Categories: [templates](#a-template-anti-patterns) ·
[reinvention](#b-reinventing-the-platform) · [JavaScript](#c-javascript-anti-patterns)
· [CSS](#d-css-anti-patterns) · [data](#e-data-access-anti-patterns) ·
[UX](#f-ux-anti-patterns).

---

## A. Template anti-patterns

LWC templates accept **only property/getter bindings** in `{…}`. Everything below
compiles to an error or silent breakage. (Complex template expressions are Beta in
API 66 / Spring '26 — until GA, treat all of these as forbidden.)

### A1. Expressions in bindings

```html
<!-- ❌ ALL INVALID -->
<p>Total: {price * quantity}</p>
<p>Hello, {firstName + ' ' + lastName}</p>
<p>{items.length} items</p>
<p>{name.toUpperCase()}</p>
<span>{count > 0 ? count : 'None'}</span>
<template lwc:if={status === 'active'}>…</template>
<template lwc:if={isAdmin && hasPermission}>…</template>
<template lwc:if={!isLoading}>…</template>
```

```javascript
// ✅ getters for every computed value
get total()      { return this.price * this.quantity; }
get fullName()   { return `${this.firstName} ${this.lastName}`; }
get itemCount()  { return this.items.length; }
get isActive()   { return this.status === 'active'; }
get canDelete()  { return this.isAdmin && this.hasPermission; }
get isReady()    { return !this.isLoading; }
```

### A2. Object/array literals in attributes

```html
<!-- ❌ INVALID -->
<c-child config={{ showHeader: true }}></c-child>
<lightning-datatable columns={[{label:'Name'}]}></lightning-datatable>
```

```javascript
// ✅ define in JS, bind the property
config = { showHeader: true };
columns = [{ label: 'Name', fieldName: 'Name' }];
```

### A3. Inline handler arguments / arrow functions

```html
<!-- ❌ INVALID -->
<button onclick={handleClick(item.id)}>…</button>
<button onclick={() => this.handleDelete(row)}>…</button>
<button onclick={handleClick.bind(this, item)}>…</button>
```

```html
<!-- ✅ data attributes + one handler -->
<button data-id={item.Id} onclick={handleClick}>…</button>
```

### A4. Framework transplants (React/Vue/Angular habits)

```html
<!-- ❌ none of these exist in LWC -->
<input v-model="name">                 <!-- Vue two-way binding -->
<input [(ngModel)]="name">             <!-- Angular -->
<div className="…">                    <!-- React attr name -->
<div style={{ color: textColor }}>     <!-- React style object -->
<template v-slot:header>…</template>   <!-- Vue slots -->
{items.map(item => <Row/>)}            <!-- JSX -->
<div onClick={handleClick}>            <!-- camelCase DOM events -->
```

```html
<!-- ✅ LWC equivalents -->
<lightning-input value={name} onchange={handleNameChange}></lightning-input>
<div class={computedClass}>…</div>
<span slot="header">…</span>
<template for:each={items} for:item="item">…</template>
<div onclick={handleClick}>…</div>
```

There is **no two-way binding**: render `value={name}`, update in `onchange`.
`lightning-*` components report values in `event.detail.value` (checkbox:
`event.target.checked`); raw HTML elements use `event.target.value`.

### A5. Iteration key mistakes

```html
<!-- ❌ missing key -->
<template for:each={items} for:item="item"><div>{item.name}</div></template>
<!-- ❌ index as key — breaks reorder/insert rendering -->
<template for:each={items} for:item="item" for:index="i"><div key={i}>…</div></template>
```

```html
<!-- ✅ stable unique id -->
<template for:each={items} for:item="item"><div key={item.Id}>{item.name}</div></template>
```

No id? Synthesize one **once** when building the array (`uniqueKey` field), not in
the template. Nested loops: distinct `for:item` names + globally unique compound keys.

### A6. Deprecated conditionals

```html
<!-- ❌ legacy -->
<template if:true={isLoading}>…</template>
<template if:false={isLoading}>…</template>
<!-- ✅ modern -->
<template lwc:if={isLoading}>…</template>
<template lwc:else>…</template>
```

### A7. Truthiness confusion

`lwc:if={stringValue}` is truthy for the string `"false"`; `0` is falsy even when a
legitimate count. Bind explicit boolean getters (`get hasItems() { return
this.count > 0; }`) instead of raw non-boolean values.

---

## B. Reinventing the platform

The highest-impact category. Each row is a real pattern observed in generated code.

| ❌ Observed | ✅ Correct |
|---|---|
| `<div class="dropdown">` + click handlers + a filtered `<ul>` | `lightning-combobox`, `lightning-button-menu`, or `lightning-record-picker` |
| Custom modal: fixed-position div + backdrop + own ESC handling | component extending `LightningModal` |
| `window.confirm('Are you sure?')` | `LightningConfirm.open({...})` |
| Custom toast div with setTimeout removal | `ShowToastEvent` / `LightningToast` |
| `<table>` + hand-written sort arrows + checkbox logic | `lightning-datatable` |
| Custom calendar grid for date entry | `lightning-input type="date"` |
| `<input type="file">` + FileReader + Apex base64 insert | `lightning-file-upload` |
| CSS toggle switch built from a checkbox | `lightning-input type="toggle"` |
| Apex `SOSL` endpoint + custom typeahead for record lookup | `lightning-record-picker` |
| Apex controller `getPicklistValues()` describing fields | `getPicklistValues` wire (uiObjectInfoApi) |
| Apex query for one record's fields | `@wire(getRecord)` / record-form components |
| `window.location.href = '/' + recordId` | `NavigationMixin` |
| `fetch('/services/data/…')` from component JS | LDS / GraphQL / Apex (client REST calls to own org are unsupported & break security) |
| Hand-rolled tab strip with active-class toggling | `lightning-tabset` |
| Custom star-rating/segmented control from divs | check base components + SLDS blueprints first (visual picker, radio group `type="button"`) |
| `moment.js`/`date-fns` for display formatting | `lightning-formatted-date-time` / `Intl` APIs |
| Custom CSS spinner keyframes | `lightning-spinner` |
| SVG copied inline for a standard glyph | `lightning-icon icon-name="utility:…"` |

Also in this category:

- **Inventing base components that don't exist** (`lightning-panel`,
  `lightning-menu`, `lightning-modal` as a tag, `lightning-toggle`,
  `lightning-datepicker`, `lightning-lookup`). If it's not in
  [component-dictionary.md](component-dictionary.md), it doesn't exist.
- **Inventing attributes**: check the component's docs page rather than guessing
  (e.g. `lightning-button` has no `size`; `lightning-card` has no `subtitle` attr —
  it's a slot-less design decision, use body text).
- **Inventing icon names** (`utility:trash`, `utility:gear`, `utility:pencil` —
  real names: `utility:delete`, `utility:settings`, `utility:edit`).

---

## C. JavaScript anti-patterns

### C1. Mutating @api input

```javascript
// ❌ mutates parent-owned data (and may throw on frozen proxies)
@api items;
addItem(x) { this.items.push(x); }
// ✅ private copy or event to parent
handleAdd(x) {
    this.dispatchEvent(new CustomEvent('additem', { detail: { item: { ...x } } }));
}
```

### C2. renderedCallback loops & DOM in constructor

```javascript
// ❌ infinite re-render
renderedCallback() { this.width = this.template.querySelector('div').offsetWidth; }
// ✅ guarded one-time init
renderedCallback() {
    if (this._measured) return;
    this._measured = true;
    this._width = this.template.querySelector('div').offsetWidth;
}
```

Never `this.template.querySelector` in `constructor`/`connectedCallback` for
rendered nodes — the shadow DOM isn't rendered yet.

### C3. Leaks — subscribe without unsubscribe

Every `addEventListener` on `window`/`document`, LMS/emp subscription,
`setInterval`, and observer needs its mirror in `disconnectedCallback`. Components
mount/unmount constantly in Lightning; a leaked listener fires on dead components.

### C4. Event contract violations

```javascript
// ❌ camelCase name, on-prefix, live object payload, max propagation "just in case"
this.dispatchEvent(new CustomEvent('onItemSelected', {
    detail: this.item, bubbles: true, composed: true }));
// ✅
this.dispatchEvent(new CustomEvent('itemselect', { detail: { ...this.item } }));
```

### C5. Swallowed async errors

```javascript
// ❌ .then with no catch; console.error as the only "handling"
save().then(() => this.refresh());
// ✅ try/catch + user-visible outcome + finally for busy flags
```

### C6. Direct cross-component reach

```javascript
// ❌ parent grubbing in child internals / document-wide queries
this.template.querySelector('c-child').items.push(x);
document.querySelector('c-other-widget');
// ✅ @api props/methods down, events up, LMS across
```

### C7. `@wire` with non-reactive params

```javascript
// ❌ evaluated once at class definition; never updates
@wire(getRecord, { recordId: this.recordId, fields: FIELDS }) account;
// ✅ reactive string syntax
@wire(getRecord, { recordId: '$recordId', fields: FIELDS }) account;
```

### C8. Stale-response race in imperative search

Guard against out-of-order async responses:

```javascript
async runSearch(term) {
    const seq = ++this._seq;
    const result = await search({ term });
    if (seq !== this._seq) return;   // a newer search superseded this one
    this.results = result;
}
```

### C9. `JSON.parse(JSON.stringify(x))` reflex & heavy getter recompute

Use `structuredClone` for deep copies; spread for shallow. Getters run on every
render — memoize genuinely expensive computations behind a cache key instead of
re-filtering/re-sorting 10k rows per keystroke.

---

## D. CSS anti-patterns

```css
/* ❌ hardcoded colors — breaks theming (brand/theme changes in Setup won't apply) */
.card { background:#fff; color:#333; border-color:#ddd; }
/* ✅ */
.card {
    background: var(--slds-g-color-surface-container-1, #ffffff);
    color: var(--slds-g-color-on-surface-2, #2e2e2e);
    border-color: var(--slds-g-color-border-1, #c9c9c9);
}

/* ❌ overriding SLDS / base component internals */
.slds-button_brand { background: purple; }
lightning-button button { border-radius: 0; }
/* ✅ sanctioned component hooks on your host */
:host { --slds-c-button-brand-color-background: var(--slds-g-color-accent-container-1, #066afe); }

/* ❌ invented hooks (compile fine, resolve to nothing) */
color: var(--slds-g-color-on-surface);      /* unnumbered form doesn't exist */
font-size: var(--slds-g-font-size-4);       /* only font-size-base exists   */
padding: var(--slds-g-spacing-medium);      /* scale is numeric             */
/* ✅ verified forms */
color: var(--slds-g-color-on-surface-2, #2e2e2e);
font-size: var(--slds-g-font-scale-2, 1rem);
padding: var(--slds-g-spacing-4, 1rem);

/* ❌ deprecated pre-hooks `--lwc-*` design tokens; id/type selectors; scope-token selectors */
color: var(--lwc-colorTextDefault);
#header { … }    c-my-child { … }    div[lwc-abc123] { … }
/* ❌ removing focus */
:focus { outline: none; }
/* ❌ !important arms race; magic spacing off-grid */
margin: 13px !important;
```

Also: no inline `style="…"` in templates; no `classList.add('slds-hide')` state
management from JS (bind a computed class instead); no `position: fixed` overlays
(they fight the Lightning shell — use LightningModal).

---

## E. Data access anti-patterns

| ❌ | Why it's wrong | ✅ |
|---|---|---|
| Apex without `with sharing`/`USER_MODE` behind an LWC | silently ignores record access & FLS | `with sharing` + `WITH USER_MODE` + `stripInaccessible` |
| `cacheable=true` on a method that does DML | deploy error or stale-cache bugs | cacheable only for pure reads |
| SOQL/DML inside loops server-side | governor limits | bulkize |
| Calling Apex for data LDS already has | cache misses, no auto-refresh across page | uiRecordApi / record forms |
| Polling with `setInterval` for updates | wasteful, leak-prone | `refreshApex` after actions; empApi for push |
| Storing `recordId` copies in multiple components & passing around stale versions | drift | derive from page context (`@api recordId`) everywhere |
| Ignoring `refreshApex` after imperative save | UI shows stale list | store wired result; `await refreshApex(this.wiredX)` post-save |
| Mutating wire data in place | proxies are read-only → runtime errors | clone, then modify |
| Hardcoded record type ids, user ids, URLs, picklist values | breaks across orgs | schema imports, uiObjectInfoApi, NavigationMixin, custom labels |

---

## F. UX anti-patterns

- Toast for a validation error (fix belongs inline on the field).
- Silent failure: catch block with only `console.error`.
- Spinner replacing the entire layout (jump), or no loading state at all.
- Blank region when a list is empty — always an explicit empty state.
- Two `variant="brand"` buttons side by side.
- "Click here", "Submit", "OK" as button labels; Title Case Everywhere.
- Icon-only buttons for app-specific actions nobody can guess.
- Custom colors carrying meaning with no icon/text (fails color-blind users).
- Modal for something a toast could say; confirm dialog for a reversible action;
  nested modals.
- Disabled buttons with no explanation (pair with helptext or validation message).
- Fixed pixel widths/heights that explode in narrow App Builder regions or mobile.
- Marketing-style visuals: gradients, big rounded hero cards, drop-shadow overload,
  emoji in labels. Lightning UI is quiet.
