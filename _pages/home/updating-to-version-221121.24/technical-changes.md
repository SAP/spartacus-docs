---
title: Technical Changes in Spartacus 221121.24
permalink: /technical-changes-221121-24/
---

This page describes changes relevant to custom components, subclasses and rendering code. Follow the [migration guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}) to update packages and run the schematics.

## Constructors, Inputs, Queries and Outputs

Many Spartacus constructors no longer accept their former dependency arguments. The base class now obtains those dependencies through `inject()`. Keep dependencies used by your own subclass, and register provider overrides for dependencies that the base injects. See [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}) for examples and cases the schematic skips.

Many inputs and queries become signals; read them with `component.member()`. Many outputs become `OutputEmitterRef`; convert them with `outputToObservable()` for RxJS composition. Template binding names and aliases remain the same. See [Signal Inputs, Outputs and Queries]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}) for direct access, tests and subclass adaptations.

## Change Detection

Angular 22 uses OnPush as the default for new components. Its `change-detection-eager` update migration adds `ChangeDetectionStrategy.Eager` where an existing component had no explicit strategy, and replaces explicit `ChangeDetectionStrategy.Default` with `Eager`. This preserves the previous eager behavior. Existing OnPush declarations remain OnPush.

Spartacus components keep their previous strategy as well. Framework components that previously relied on the default eager strategy now declare `ChangeDetectionStrategy.Eager` explicitly. When you extend one of them, keep its strategy unless you have verified that your template and its children work with OnPush.

When customizing a Spartacus OnPush component, make sure asynchronous state changes notify Angular. Reading a signal or an Observable through `async` in the template does this automatically. If a subscription assigns a plain property, call `markForCheck()` after the assignment:

~~~ts
this.subscription = this.status$.subscribe((status) => {
  this.status = status;
  this.changeDetectorRef.markForCheck();
});
~~~

This example assumes the component already provides `status$`, stores the subscription for cleanup and injects `ChangeDetectorRef`. Test custom initialization and asynchronous updates under the component's actual strategy.

The installation examples continue to use zone-based change detection. The Angular upgrade does not require a separate switch to zoneless mode.

## Other Angular Update Migrations

The Angular update also applies compatibility migrations to your application. Depending on the code and configuration it finds, the diff can include:

| Area | Automatic change |
| --- | --- |
| HTTP | Adds `withXhr()` to applicable `provideHttpClient()` calls involving `HttpXhrBackend`. |
| Guards | Adds the required third argument to detected `canMatch()` calls. |
| Template checking | Adds `strictTemplates: false` when the previous configuration did not set it. |
| Optional chaining | Adds compatibility wrappers to affected template expressions and adjusts related extended diagnostics. |
| Hydration | Adds `withNoIncrementalHydration()` when incremental hydration was not previously enabled. |

Read the migration log and inspect these changes before changing the corresponding settings yourself. The official [Angular update guide](https://angular.dev/update-guide?v=21.0-22.0&l=3) provides the Angular-specific requirements.

## App Initializers

Spartacus registers its application initializers with `provideAppInitializer()` instead of the deprecated `APP_INITIALIZER` provider objects. Exported initializer factories keep their signatures, and initializers still run in provider order. An application bootstrapped normally needs no change.

Each initializer now resolves its dependencies when it runs. If a unit test reads `APP_INITIALIZER` and calls a Spartacus initializer directly, call it inside `TestBed.runInInjectionContext(() => initializer())`; otherwise Angular throws `NG0203`.

## Framework Templates

Spartacus templates adopt `@if`, `@for` and `@switch`, ordinary class bindings, and self-closing tags for empty component elements. Customer templates using removed component fields still need manual changes.

When updating a copied template, keep its outlets, translations and projected content. For `@for`, use a stable identity that is unique among siblings when items are reconstructed during refreshes. For class bindings backed by objects or arrays, replace the object or array when its contents change.

Angular's optional template migrations are listed in the [migration guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}#optional-angular-migrations).

## Dynamic Component Creation

The following APIs use component classes (`Type<T>`) instead of component factories:

| API | Previous contract | New contract |
| --- | --- | --- |
| `OutletService` from `@spartacus/storefront` | Its default value type included `ComponentFactory<any>` | Accepts templates (`TemplateRef<any>`) or component classes (`Type<any>`) by default |
| `MessageRenderService.getComponent()` from `@spartacus/organization/administration/components` | Returned `ComponentFactory<any>` | Returns `Type<any>` |
| `DefaultComponentHandler` from `@spartacus/storefront` | Exposed the protected `getComponentFactory()` hook | Creates the mapped component class through `ViewContainerRef.createComponent()`; the factory hook is removed |

### Outlet Registration

Pass the component class directly to `OutletService.add()`. For example, register a customer notice before the storefront:

~~~ts
outletService.add(
  'cx-storefront',
  StorefrontNoticeComponent,
  OutletPosition.BEFORE
);
~~~

`outletService` is your injected `OutletService`, and `StorefrontNoticeComponent` is your Angular component. Import `OutletPosition` from `@spartacus/storefront`. Remove the factory-resolution code previously used for this registration. If your code retrieves or removes the registered value, use the same component class there too.

### Custom Rendering Services

If you override `MessageRenderService.getComponent()`, return a component class and update the return type to `Type<any>`. Create it with `ViewContainerRef.createComponent()`:

~~~ts
const componentRef = viewContainerRef.createComponent(componentType, {
  injector: messageInjector,
});
~~~

Here `componentType` is the class returned by `getComponent()`, and `messageInjector` is the injector returned by `getInjector()`. Keep that injector so the message receives its data and providers.

Import `Type` from `@angular/core` when declaring the new return type.

If a custom CMS handler overrides `getComponentFactory()`, move its component-creation customization to `launcher()` or implement `ComponentHandler`. Preserve the component injector, any `NgModuleRef` passed to the handler and component cleanup when the launcher subscription ends.

## LayoutSections Type Alias

`LayoutSections` is removed from `@spartacus/storefront`. It was equivalent to `string`. Replace imports and type annotations with `string`:

~~~ts
// Before
import type { LayoutSections } from '@spartacus/storefront';
let previousSection: LayoutSections;

// After
let section: string;
~~~

`LayoutSlotConfig` still accepts string section keys. Keep your existing section names, slot mappings and breakpoints.

## Custom Navigation Trees

`NavigationNode` adds an optional `uid` field. The default navigation service retains CMS node UIDs, and the navigation template uses them to track nodes across tree refreshes.

If your application supplies its own reconstructed navigation tree, provide a stable `uid` for each node, unique among its siblings. Nodes without a UID still work and are tracked by object identity. No new field is required in existing custom trees.

## Retired SSR Debug Option

Remove `debug` from `SsrOptimizationOptions`. The option had already stopped controlling SSR logs; removing it does not disable logging. Use the supported `logger` option for a custom `ExpressServerLogger` implementation.

For host validation, hydration and prerender settings, see [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}).

## Styles, Formatting and Removed Integrations

The default theme changes to `santorini-updated`. Configurator numeric input and CPQ currency formatting use `Intl.NumberFormat`. See [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}) for theme selection and locale behavior.

EPD Visualization and deprecated exports, methods and configuration are removed. See [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) for replacements and integration removal steps.
