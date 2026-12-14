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

### Reads That Still Compile

Reading a signal input without calling it does not always cause a build error. A signal is a function, and a function is always truthy. These checks compile, but their result no longer depends on the value:

~~~ts
if (!this.navigation.isOpen) { ... }      // never runs
const css = component.flyout ? 'a' : 'b'; // always 'a'
~~~

For example, a customer directive injected `NavigationUIComponent` and checked `!this.navigation.isOpen` in a document `keydown` listener. After the upgrade, the check was always `false`, so the directive handled every Escape key press and no dialog on the page closed. The build, unit tests and type-checks passed.

The `14-migration-v221121_24-signal-member-access` migration updates such reads when it can tell the Spartacus class from the file:

- `this.member` and `super.member` in a class that extends a Spartacus class,
- `this.field.member`, where the field is typed with a Spartacus class or created with `inject()`, `viewChild()` or `contentChild()`,
- variables and parameters typed with a Spartacus class, `TestBed.inject()` results, and `ComponentFixture<T>.componentInstance`.

It changes reads to calls, and `x.member = value` to `x.member.set(value)` for `model()` members. It adds a `TODO:Spartacus` comment to assignments to read-only inputs and queries, and to subclasses whose own template reads a migrated member. It does not change signals passed to `toObservable()`.

The `ng update` output shows the migration as `Updating access to members that became signals...`. To run it again, for example after merging more code, commit your work and run:

~~~bash
npm exec -- ng update @spartacus/schematics --migrate-only --name=14-migration-v221121_24-signal-member-access
~~~

Review the result with `git diff`.

The migration cannot see the type in other cases. Review these yourself:

- subclasses of your own classes that extend Spartacus classes,
- `any`-typed or untyped references, for example `DebugElement.componentInstance` or `ComponentRef.instance`,
- your own templates.

The `signal-input-output-query` rows in the [public API change table]({{ site.baseurl }}/assets/downloads/221121.24/public-api-changes.csv) list the changed members. To find the remaining cases, run ESLint once with the type-aware `@typescript-eslint/no-unnecessary-condition` rule. It reports conditions on functions that are always truthy. Without ESLint, search your `.ts` and `.html` files for the member names that are not followed by `(`, `.set` or `.update`. Then test the interactions that depend on these values, such as menus, dialogs, Escape handling and focus.

The `spartacus-major-upgrade` skill contains the same checklist for an AI assistant. See [AI Guidance]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ai-guidance.md %}).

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

### Inputs That the Component Also Updates

Some inputs are also changed by the component itself, for example when a tab, menu or card toggles its own state. These inputs use `model()` instead of `input()`. A model is a writable signal:

~~~ts
// Before
this.isOpen = true;
const open = this.isOpen;

// After
this.isOpen.set(true);
const open = this.isOpen();
~~~

Each model also adds an output named after the input with a `Change` suffix, such as `isOpenChange`. Existing one-way bindings like `[isOpen]="value"` keep working. You can use the two-way form `[(isOpen)]="value"` if the parent needs the component's updates.

| Class | Model inputs |
| --- | --- |
| TabComponent | `tabs` |
| MessageComponent | `showBody` |
| NavigationUIComponent | `isOpen` |
| PageSlotComponent | `hasComponents` |
| CardComponent | `editMode`, `isDefault` |
| ViewComponent | `position` |
| StarRatingComponent | `rating` |
| FocusDirective, LockFocusDirective, TrapFocusDirective, AutoFocusDirective and other keyboard focus directives | `tabindex` |
| AddToCartComponent | `showQuantity`, `pickupStore` |
| CartItemListComponent | `readonly`, `hasHeader`, `options`, `promotionLocation` |
| OrderConfirmationShippingComponent | `showItemList` |
| ConsignmentTrackingComponent | `consignment` |
| DisableInfoComponent | `displayInfoConfig` |
| PickupInStoreOrderConsignmentContainerComponent | `pointOfService$` |
| PickUpItemsDetailsComponent | `showEdit`, `itemsDetails` |
| ProductImageZoomDialogComponent | `galleryIndex` |
| ProductVariantStyleIconsComponent | `variants` |
| OpfCheckoutTermsAndConditionsAlertComponent | `isVisible` |

The keyboard focus directives inherit `tabindex` from their common base class. In a subclass, replace `this.tabindex = value` with `this.tabindex.set(value)`.

If you open a dialog component through `LaunchDialogService` and set an input on its instance, call `set()` on the model. For example, use `instance.galleryIndex.set(index)` for `ProductImageZoomDialogComponent`.

In tests, set a model input with `setInput()`, just like a read-only signal input.

## Host Bindings

Update host expressions that read a migrated input to call the signal. For example, a customer component can bind its disabled class through host metadata:

~~~ts
host: {
  '[class.disabled]': 'disabled()',
}
~~~

Without the parentheses, the expression reads the signal function rather than its boolean value. Apply the same change to getters used by `@HostBinding`.

Spartacus moved some of its own host bindings from `@HostBinding` on an input to the `host` metadata of the component or directive. The rendered classes, attributes and style properties are unchanged:

| Class | Input | Host binding |
| --- | --- | --- |
| NavigationUIComponent | `flyout`, `isOpen` | `class.flyout`, `class.is-open` |
| PageSlotComponent | `isPageFold`, `hasComponents` | `class.page-fold`, `class.has-components` |
| ItemCounterComponent | `readonly` | `class.readonly` |
| ViewComponent | `position` | `attr.position`, `style.--cx-view-position` |
| StarRatingComponent | `disabled`, `rating` | `attr.disabled`, `style.--star-fill` |
| Keyboard focus directives | `tabindex` | `attr.tabindex` |

If a subclass redeclared one of these inputs with `@Input() @HostBinding(...)`, remove the redeclaration. The base class already applies the host binding. If you need a different value, add your own `host` binding or `@HostBinding` getter that reads the signal, for example `this.isOpen()`.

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
