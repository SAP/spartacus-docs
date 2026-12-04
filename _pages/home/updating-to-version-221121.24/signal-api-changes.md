---
title: Signal Inputs, Outputs and Queries in Spartacus 221121.24
permalink: /signal-apis-221121-24/
---

Many Spartacus components now use signal inputs, signal queries and `output()`. The main changes for customer code are how you read inputs and queries, set inputs in tests, and use outputs with RxJS.

## Signal Inputs

Template input bindings keep their names and aliases. In TypeScript, call a migrated input to read its value. For example, `ConsentManagementFormComponent.disabled` changes from a property read to a signal read:

~~~ts
// Before
const wasDisabled = component.disabled;

// After
const isDisabled = component.disabled();
~~~

Signal inputs are read-only inside the component. To set one in a test, replace direct assignment with `ComponentRef.setInput()`:

~~~ts
fixture.componentRef.setInput('disabled', true);
fixture.detectChanges();
~~~

For an aliased input, pass its template binding name to `setInput()`. For application code, supply the value through the parent template's input binding.

If you extend a Spartacus component, an ordinary writable property cannot override a signal input of the same name. Adapt the subclass to the new declaration. Your own unrelated inputs can continue to use `@Input()`; Angular supports both input APIs in one component.

### Inputs Whose Value Is a Signal

Some inputs already accepted a signal before this release. After migration, the input signal wraps that value. For example, `SubscriptionProductUsageChargeComponent.product` accepts a `Signal<Product | undefined | null>`. Read the input and then the product signal:

~~~ts
const productSignal = component.product();
const product = productSignal();
// Equivalent: component.product()()
~~~

The parent still passes its product signal to `[product]`. Passing a plain product object would change the input contract.

### ngOnChanges Still Receives Input Changes

Signal inputs still appear in `SimpleChanges` passed to `ngOnChanges`. A signal migration does not make these hooks redundant.

For example, `ConsentManagementFormComponent` uses `changes.disabled` to restore checkbox focus after a disabled/enabled transition. `CartItemListRowComponent` uses `changes.quantityDisabled` to notify outlet children that the quantity control's disabled state changed.

Keep this behavior if you copy or override either hook. In tests, change the input with `setInput()` and run change detection so Angular calls the hook.

## Host Bindings

Update host expressions that read a migrated input to call the signal. For example, a customer component can bind its disabled class through host metadata:

~~~ts
host: {
  '[class.disabled]': 'disabled()',
}
~~~

Without the parentheses, the expression reads the signal function rather than its boolean value. Apply the same change to getters used by `@HostBinding`.

## Signal Queries

A query migrated to `viewChild()` or `contentChild()` is also read by calling it. For example, read the checkbox in `ConsentManagementFormComponent` with:

~~~ts
const checkbox = component.checkboxInput()?.nativeElement;
~~~

The optional query can return `undefined` before the element exists or when it is hidden by a conditional template. Keep the guard. Read required queries only after Angular has resolved them.

`viewChildren()` and `contentChildren()` return a signal containing an array, rather than a `QueryList`. Replace `.toArray()` with a call to the signal. To react to query changes, use `computed()` for derived values or `effect()` for side effects; a signal query has no `QueryList.changes` Observable.

## Public Outputs and RxJS

Many outputs change from `EventEmitter<T>` to `OutputEmitterRef<T>`. Template bindings such as `(loaded)="onLoaded($event)"` keep working, as do `.emit(value)` and `.subscribe(value => ...)` calls.

An `OutputEmitterRef` is not an RxJS Observable or Subject. Calls to `.pipe()`, `.next()`, `.complete()`, `.error()` or `.subscribe({ next: ... })` need changes.

### Convert an Output to an Observable

For example, `media.loaded.pipe(...)` no longer works. Convert the output with `outputToObservable()` before applying RxJS operators:

~~~ts
import { outputToObservable } from '@angular/core/rxjs-interop';
import { filter } from 'rxjs';

const loaded$ = outputToObservable(media.loaded).pipe(filter(Boolean));
~~~

Pass this Observable to code that expects an RxJS stream. Replace `.next(value)` on an output with `.emit(value)`, and use a callback for direct output subscriptions.

Update mocks and subclass output declarations too: an `EventEmitter` property cannot override a base property typed as `OutputEmitterRef`.

### Common Integration Points

| Class | Output | Target type |
| --- | --- | --- |
| MediaComponent | `loaded` | `OutputEmitterRef<Boolean>` |
| ProductViewComponent | `modeChange` | `OutputEmitterRef<ViewModes>` |
| StarRatingComponent | `change` | `OutputEmitterRef<number>` |
| CardComponent | `deleteCard`, `setDefaultCard`, `sendCard`, `editCard`, `cancelCard` | `OutputEmitterRef<number>` |
| PaginationComponent | `viewPageEvent` | `OutputEmitterRef<number>` |
| SortingComponent | `sortListEvent` | `EventEmitter<string>` |
| OutletDirective | `loaded` | `EventEmitter<boolean>` with asynchronous delivery |

`SortingComponent.sortListEvent` still uses `EventEmitter`. `OutletDirective.loaded` also keeps its asynchronous emitter: deferred-loading notifications run after the current change-detection pass. Preserve this timing if you override the directive.

### Subscription Lifecycle

Direct `.subscribe()` calls return an `OutputRefSubscription`, which has an `.unsubscribe()` method. Angular also removes these subscriptions when the component or directive that owns the output is destroyed. The Observable from `outputToObservable()` completes at that point.

If your code needs to call `.complete()` or `.error()` itself, keep a separate RxJS Subject for that stream.

## Migrating Customer Declarations

To convert your own declarations, you can run Angular's optional migrations:

~~~bash
npm exec -- ng generate @angular/core:signal-input-migration --path src
npm exec -- ng generate @angular/core:signal-queries-migration --path src
npm exec -- ng generate @angular/core:output-migration --path src
~~~

Run them one at a time and inspect each diff. Then build the application, type-check its specs, and test input changes and output subscriptions.
