# Code Patterns — LWC JavaScript & Bundle Mechanics

## Contents

- [Bundle anatomy & naming](#bundle-anatomy-&-naming)
- [Decorators](#decorators)
- [Data access](#data-access)
- [Events & component communication](#events-&-component-communication)
- [Templates](#templates)
- [Lifecycle](#lifecycle)
- [Form validation (custom forms)](#form-validation-custom-forms)
- [Search-as-you-type (debounce)](#search-as-you-type-debounce)
- [Navigation](#navigation)
- [Jest tests (minimum viable suite)](#jest-tests-minimum-viable-suite)


Canonical implementations for the situations that come up in every component.
Copy these shapes; don't improvise variants.

---

## Bundle anatomy & naming

```
myComponent/
├── myComponent.js            ← class MyComponent extends LightningElement
├── myComponent.html          ← <template>…</template>
├── myComponent.css           ← optional, auto-scoped
├── myComponent.js-meta.xml   ← targets + design-time properties
└── __tests__/myComponent.test.js
```

- Folder/file: camelCase (`accountList`); markup tag: kebab with namespace
  (`<c-account-list>`); class: PascalCase.
- JS properties camelCase → template attributes kebab-case
  (`itemName` → `item-name`). Don't start property names with `on`, `aria`, `data`,
  or use reserved words `slot`, `part`, `is`.
- Custom event names: all-lowercase, no `on` prefix, no hyphens
  (dispatch `recordselect`, listen `onrecordselect`).
- One component = one job. Compose pages from small components; hierarchy ≤ 3–4 levels.

Meta XML — expose only what's needed:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>63.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordPage</target>
        <target>lightning__AppPage</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordPage">
            <property name="title" type="String" default="Related Items" label="Card Title"/>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

On record pages, declare `recordId`/`objectApiName` as plain `@api` properties —
the page injects them.

---

## Decorators

### @api — public contract

- Never mutate an `@api` value inside the component. Copy to private state.
- Getter/setter pair: decorate **the getter only**, always define both.
- Public methods: `@api focus() { … }` for parent-invoked behavior.

```javascript
// ✅ react to incoming prop + keep private working copy
_items = [];
@api
get items() { return this._items; }
set items(value) {
    this._items = value ? [...value] : [];   // defensive copy
}
```

### @track — almost never

Primitives and reassigned objects/arrays are reactive without it. `@track` is only
for in-place mutation of object/array internals — and the better fix is immutable
updates:

```javascript
// ✅ preferred: immutable update, no @track needed
this.filters = { ...this.filters, city: value };
this.rows = [...this.rows, newRow];
this.rows = this.rows.map(r => r.Id === id ? { ...r, done: true } : r);
```

### @wire — reactive reads

Parameters react via the `'$prop'` string form; wire re-invokes when that prop
changes. `$prop` must be a class property (or getter) — expressions don't work.

---

## Data access

### Decision table

| Need | Use |
|---|---|
| Show/edit one record, standard widgets | `lightning-record-form` / `record-edit-form` (no JS data code at all) |
| Field values in JS logic | `@wire(getRecord)` + `getFieldValue` |
| List with filters, related records | GraphQL wire adapter |
| Complex query, aggregation, cross-object logic | Apex `@AuraEnabled(cacheable=true)` + `@wire` |
| Create/update/delete one record | `createRecord`/`updateRecord`/`deleteRecord` (uiRecordApi) |
| Bulk DML, callouts, transactions | imperative Apex (non-cacheable) |

### Wire to LDS (single record)

```javascript
import { LightningElement, api, wire } from 'lwc';
import { getRecord, getFieldValue } from 'lightning/uiRecordApi';
import NAME_FIELD from '@salesforce/schema/Account.Name';
import INDUSTRY_FIELD from '@salesforce/schema/Account.Industry';

const FIELDS = [NAME_FIELD, INDUSTRY_FIELD];

export default class AccountCard extends LightningElement {
    @api recordId;

    @wire(getRecord, { recordId: '$recordId', fields: FIELDS })
    account;

    get name()      { return getFieldValue(this.account.data, NAME_FIELD); }
    get isLoading() { return !this.account.data && !this.account.error; }
}
```

### Wire to Apex — ALWAYS store the result for refreshApex

```javascript
import getContacts from '@salesforce/apex/ContactController.getContacts';
import { refreshApex } from '@salesforce/apex';

wiredContactsResult;           // full wire result, kept for refresh
contacts;
errorText;

@wire(getContacts, { accountId: '$recordId' })
wiredContacts(result) {
    this.wiredContactsResult = result;
    const { data, error } = result;
    if (data) {
        this.contacts = data;
        this.errorText = undefined;
    } else if (error) {
        this.errorText = reduceErrors(error);
        this.contacts = undefined;
    }
}

async handleRefresh() {
    await refreshApex(this.wiredContactsResult);
}
```

Wire results are **immutable** — clone before sorting/mutating:
`const rows = [...data];` or `structuredClone(data)` for deep changes.

### Imperative Apex — user actions & DML

```javascript
import saveItems from '@salesforce/apex/ItemController.saveItems';

isSaving = false;

async handleSave() {
    if (!this.validateForm()) return;
    this.isSaving = true;
    try {
        await saveItems({ items: this.draftItems });
        this.dispatchEvent(new ShowToastEvent({ title: 'Items saved', variant: 'success' }));
        this.dispatchEvent(new CustomEvent('saved'));
    } catch (error) {
        this.errorText = reduceErrors(error);
    } finally {
        this.isSaving = false;
    }
}
```

Wire vs imperative in one line: **@wire for "show me data that tracks parameters";
imperative for "do this now because the user asked."** All DML is imperative; a
method used by `@wire` must be `cacheable=true` (and therefore free of DML).

### Apex controller shape (server side)

```apex
public with sharing class ContactController {
    @AuraEnabled(cacheable=true)
    public static List<Contact> getContacts(Id accountId) {
        return [SELECT Id, Name, Email FROM Contact
                WHERE AccountId = :accountId
                WITH USER_MODE ORDER BY Name LIMIT 200];
    }

    @AuraEnabled
    public static void saveItems(List<Item__c> items) {
        try {
            SObjectAccessDecision d = Security.stripInaccessible(AccessType.UPSERTABLE, items);
            upsert d.getRecords();
        } catch (Exception e) {
            throw new AuraHandledException(e.getMessage());
        }
    }
}
```

`with sharing` + `WITH USER_MODE` (or `WITH SECURITY_ENFORCED`) + `stripInaccessible`
for DML + `AuraHandledException` for user-readable errors. Escape user input in
dynamic SOQL with `String.escapeSingleQuotes`.

### Error reducer (shared util — use everywhere)

```javascript
// c/utils or inline
export function reduceErrors(errors) {
    if (!Array.isArray(errors)) errors = [errors];
    return errors
        .filter(Boolean)
        .map(e =>
            Array.isArray(e.body) ? e.body.map(b => b.message).join(', ')
            : e.body?.pageErrors?.length ? e.body.pageErrors.map(p => p.message).join(', ')
            : e.body?.message ? e.body.message
            : e.message ? e.message
            : JSON.stringify(e))
        .join('; ');
}
```

---

## Events & component communication

### Dispatching (child → parent)

```javascript
// minimal propagation by default — bubbles/composed both false
this.dispatchEvent(new CustomEvent('select', {
    detail: { recordId: this.recordId }        // primitives or COPIES only
}));
// object payload: pass a copy so the parent can't mutate your state
this.dispatchEvent(new CustomEvent('change', { detail: { ...this.formData } }));
```

`{ bubbles: true, composed: true }` only when a distant ancestor genuinely must see
it — it leaks through every boundary and collides with other components' handlers.

### Handling (parent)

```html
<c-account-list onselect={handleSelect}></c-account-list>
```

```javascript
handleSelect(event) { this.selectedId = event.detail.recordId; }
```

### Row context without inline args

Templates cannot call `handleClick(item.id)`. Use data attributes:

```html
<template for:each={items} for:item="item">
    <lightning-button key={item.Id} label={item.Name}
        data-id={item.Id} onclick={handleItemClick}></lightning-button>
</template>
```

```javascript
handleItemClick(event) {
    const id = event.currentTarget.dataset.id;   // currentTarget, not target
}
```

(`event.target` can be an inner element after retargeting; `currentTarget` is the
element the handler was attached to. Dataset values are always strings — parse numbers.)

### Sibling components — parent as mediator

State lives in the parent. Child A fires event up; parent updates state; Child B
receives via `@api`. Do NOT reach across with `querySelector` into siblings, and do
not use LMS for two components that share a parent.

### Parent → child commands

```javascript
this.template.querySelector('c-child-widget').reset();   // @api method on child
```

Use for imperative verbs (focus/reset/open); use `@api` properties for state.

### Lightning Message Service — different DOM trees only

```javascript
import { subscribe, unsubscribe, publish, MessageContext } from 'lightning/messageService';
import RECORD_SELECTED from '@salesforce/messageChannel/RecordSelected__c';

@wire(MessageContext) messageContext;
subscription;

connectedCallback() {
    this.subscription = subscribe(this.messageContext, RECORD_SELECTED,
        (msg) => this.handleMessage(msg));
}
disconnectedCallback() { unsubscribe(this.subscription); this.subscription = null; }

notify(recordId) { publish(this.messageContext, RECORD_SELECTED, { recordId }); }
```

---

## Templates

### Conditionals — lwc:if chain

```html
<template lwc:if={isLoading}>…spinner…</template>
<template lwc:elseif={errorText}>…error…</template>
<template lwc:elseif={hasRows}>…data…</template>
<template lwc:else>…empty state…</template>
```

Never `if:true`/`if:false` (deprecated). Branch conditions are **getters**, not
expressions. A single view-state getter keeps branches mutually exclusive:

```javascript
get hasRows() { return !!this.rows?.length; }
```

### Lists

```html
<template for:each={rows} for:item="row">
    <c-row-card key={row.Id} row={row}></c-row-card>
</template>
```

- `key` = stable unique id. Never `for:index` as key, never `Name`.
- Need first/last/index styling? `iterator:it={rows}` → `it.value`, `it.index`,
  `it.first`, `it.last` (key on `it.value.Id`).
- Precompute per-row derived values (css class, formatted fields) into the array in
  a getter — templates can't compute per-item.

```javascript
get decoratedRows() {
    return (this.rows ?? []).map(r => ({
        ...r,
        rowClass: r.Id === this.selectedId ? 'my-row my-row_selected' : 'my-row'
    }));
}
```

### Multiple templates for genuinely different layouts

```javascript
import viewTpl from './widget.html';
import editTpl from './widgetEdit.html';
render() { return this.isEditing ? editTpl : viewTpl; }
```

### Dynamic components (API 55+/60+ contexts)

`<lwc:component lwc:is={componentConstructor}>` with a constructor loaded via
`import()`. Use for pluggable regions only — static composition is always clearer.

---

## Lifecycle

| Hook | Do | Don't |
|---|---|---|
| `constructor()` | super(); init simple fields | touch DOM, access @api values |
| `connectedCallback()` | subscribe (LMS/emp), kick off imperative loads, addEventListener on window | heavy sync work; forget that it runs again on re-insert |
| `renderedCallback()` | one-time DOM integrations behind a `_initialized` flag; loadScript/loadStyle guarded | set reactive props unconditionally (**infinite render loop**), query DOM every render |
| `disconnectedCallback()` | undo EVERYTHING from connectedCallback: unsubscribe, removeEventListener, clearTimeout/Interval, observer.disconnect() | start async work |
| `errorCallback(error, stack)` | on boundary components: log + swap to error UI | swallow errors silently |

```javascript
_initialized = false;
async renderedCallback() {
    if (this._initialized) return;
    this._initialized = true;
    await loadScript(this, CHART_JS);
    this.initChart();
}
```

---

## Form validation (custom forms)

```javascript
validateForm() {
    const inputs = [
        ...this.template.querySelectorAll('lightning-input, lightning-combobox, lightning-textarea')
    ];
    const allValid = inputs.reduce((ok, input) => {
        input.reportValidity();                 // shows the message
        return ok && input.checkValidity();
    }, true);
    if (!allValid) {
        inputs.find(i => !i.checkValidity())?.focus();
    }
    return allValid;
}
```

Cross-field/server rules:

```javascript
const input = this.template.querySelector('[data-id="endDate"]');
input.setCustomValidity(this.endBeforeStart ? 'End date must be after start date' : '');
input.reportValidity();
```

Always clear (`setCustomValidity('')`) when valid, or the field sticks invalid.

---

## Search-as-you-type (debounce)

```javascript
_searchTimeout;
handleSearchChange(event) {
    const term = event.target.value;
    clearTimeout(this._searchTimeout);
    this._searchTimeout = setTimeout(() => {
        this.searchTerm = term;               // reactive → re-fires @wire
    }, 300);
}
disconnectedCallback() { clearTimeout(this._searchTimeout); }
```

---

## Navigation

```javascript
import { NavigationMixin } from 'lightning/navigation';

export default class Nav extends NavigationMixin(LightningElement) {
    openRecord(recordId) {
        this[NavigationMixin.Navigate]({
            type: 'standard__recordPage',
            attributes: { recordId, actionName: 'view' }
        });
    }
    newCaseWithDefaults() {
        this[NavigationMixin.Navigate]({
            type: 'standard__objectPage',
            attributes: { objectApiName: 'Case', actionName: 'new' },
            state: { defaultFieldValues: 'Subject=Follow-up,Priority=High' }
        });
    }
    async linkFor(recordId) {   // for <a href> so middle-click works
        return this[NavigationMixin.GenerateUrl]({
            type: 'standard__recordPage',
            attributes: { recordId, actionName: 'view' }
        });
    }
}
```

---

## Jest tests (minimum viable suite)

Per component: renders with data / error path / empty path / event dispatch /
user interaction. Async rendering = `await` microtasks between act and assert.

```javascript
import { createElement } from 'lwc';
import AccountList from 'c/accountList';
import getAccounts from '@salesforce/apex/AccountController.getAccounts';

jest.mock('@salesforce/apex/AccountController.getAccounts',
    () => ({ default: jest.fn() }), { virtual: true });

const flushPromises = () => new Promise(setImmediate);

describe('c-account-list', () => {
    afterEach(() => {
        while (document.body.firstChild) document.body.removeChild(document.body.firstChild);
        jest.clearAllMocks();
    });

    it('renders rows from apex', async () => {
        getAccounts.mockResolvedValue([{ Id: '1', Name: 'Acme' }]);
        const el = createElement('c-account-list', { is: AccountList });
        document.body.appendChild(el);
        await flushPromises();
        expect(el.shadowRoot.querySelectorAll('c-row-card').length).toBe(1);
    });

    it('dispatches select with recordId', async () => {
        getAccounts.mockResolvedValue([{ Id: '1', Name: 'Acme' }]);
        const el = createElement('c-account-list', { is: AccountList });
        const handler = jest.fn();
        el.addEventListener('select', handler);
        document.body.appendChild(el);
        await flushPromises();
        el.shadowRoot.querySelector('[data-id="1"]').click();
        expect(handler.mock.calls[0][0].detail.recordId).toBe('1');
    });
});
```

Wire adapters: mock with `@salesforce/sfdx-lwc-jest`'s `createTestWireAdapter`
(configured via `jest.config.js` moduleNameMapper) and `emit()` data/error in tests.
