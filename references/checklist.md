# Pre-Ship Checklist

Run top to bottom before calling a component done. Every unchecked box is a defect.

## 1. Component selection
- [ ] No hand-rolled UI where a base component exists ([component-dictionary.md](component-dictionary.md))
- [ ] No invented components, attributes, hooks, or icon names — everything verified against docs
- [ ] Custom markup (if any) follows the SLDS blueprint for that pattern, classes + ARIA intact
- [ ] Component targets declared correctly in `js-meta.xml`; App Builder properties exposed where useful

## 2. Templates
- [ ] Only property/getter bindings — zero expressions, ternaries, method calls in `{…}`
- [ ] `lwc:if/elseif/else` (no `if:true`), branches driven by boolean getters
- [ ] Every `for:each` has `key={item.Id}` (stable id, never index)
- [ ] Handlers argument-free; row context via `data-*` + `currentTarget.dataset`
- [ ] No inline `style=`; classes computed in getters when dynamic

## 3. JavaScript
- [ ] `@api` never mutated; copies dispatched in event payloads
- [ ] Wire params use `'$prop'`; wired Apex results stored for `refreshApex`
- [ ] All DML/user actions imperative with try/catch/finally + busy flag
- [ ] Every listener/subscription/timer/observer cleaned up in `disconnectedCallback`
- [ ] `renderedCallback` guarded; no DOM access in constructor
- [ ] Events: lowercase names, minimal propagation, documented `detail` shape
- [ ] Navigation via NavigationMixin; strings via labels where translation matters

## 4. States & UX
- [ ] Loading (spinner over region), error (friendly + retry), empty (reason + next step), data — all four render
- [ ] One `brand` button max; Cancel-left/primary-right; verb-first sentence-case labels
- [ ] Feedback pattern matches the table in [ux-guidelines.md](ux-guidelines.md) (toast ≠ validation)
- [ ] Validation inline on fields, first invalid field focused on failed submit
- [ ] Works in a narrow region and on mobile form factor (no fixed widths)

## 5. Styling
- [ ] `grep -rnE '#[0-9a-fA-F]{3,6}\b|rgba?\(|[0-9]+px' <path>/*.css` → nothing outside `var()` fallbacks (do NOT use `slds-linter` — it's SLDS 2-only and will flag correct SLDS 1 `--slds-c-*` usage as violations)
- [ ] No hardcoded colors anywhere; every hook has a fallback; hooks exist in [styling-guide.md](styling-guide.md) tables or were confirmed against the SLDS 1 site
- [ ] Surface/on-surface (and accent/on-accent) correctly paired
- [ ] Spacing on the 4-pt grid via utilities/hooks; no `!important`; no `.slds-*` overrides
- [ ] Focus outline intact everywhere

## 6. Accessibility
- [ ] Full keyboard pass: everything reachable/operable, visible focus, no traps
- [ ] Icons: `alternative-text` (or `""` decorative); icon-only buttons labeled with the action
- [ ] Async updates announced (`aria-live` polite for results, `role="alert"` for errors)
- [ ] Meaning never conveyed by color alone; contrast from SLDS hooks, not custom grays
- [ ] Modals: focus in on open, restored on close (free with LightningModal)

## 7. Security & data
- [ ] Apex: `with sharing`, `WITH USER_MODE`/`SECURITY_ENFORCED`, `stripInaccessible` for DML, `AuraHandledException` messages
- [ ] No client-side REST calls to the org; no secrets/ids/URLs hardcoded
- [ ] `cacheable=true` only on pure reads; inputs escaped in dynamic SOQL

## 8. Tests
- [ ] Jest: renders-with-data, error path, empty path, event dispatch, interaction — all green
- [ ] DOM cleanup in `afterEach`; async assertions await microtasks
- [ ] Manually exercised in-app (local dev server or scratch org): happy path + one failure path
