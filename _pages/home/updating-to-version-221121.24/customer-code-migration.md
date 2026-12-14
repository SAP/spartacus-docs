---
title: Migrating Customer Code to Spartacus 221121.24
permalink: /customer-code-migration-221121-24/
---

Many Spartacus classes now obtain their dependencies with Angular's `inject()` function. Their constructors no longer accept those dependencies as arguments. If you extend one of these classes or instantiate it in a test, update the constructor call.

## Constructor Signatures

A customer subclass of `ProductService` could previously pass `Store` and `ProductLoadingService` to the base constructor:

~~~ts
constructor(
  store: Store<StateWithProduct>,
  loading: ProductLoadingService,
  protected analytics: CustomerAnalytics
) {
  super(store, loading);
  this.analytics.initialize();
}
~~~

`ProductService` now injects both dependencies itself. Remove the arguments passed to `super()`, but keep the customer's analytics dependency and initialization:

~~~ts
constructor(protected analytics: CustomerAnalytics) {
  super();
  this.analytics.initialize();
}
~~~

`CustomerAnalytics` is an example of an application-owned service. Keep any constructor parameter that your own code still uses.

## Automatic Constructor Migration

The Spartacus update migration removes obsolete parameters and `super()` arguments when it can identify the imported base class and match the old dependencies in order. It checks their types and import paths so an unrelated class with the same name is not treated as a Spartacus dependency.

The migration supports named import aliases and multiple direct subclasses in one file. It preserves parameter properties and parameters used by customer code. After it runs, check the diff for each customized constructor and read any warnings in the migration log.

## Manual Review Cases

The migration may leave the following patterns unchanged. Check them manually:

- Constructor overload signatures.
- Indirect inheritance through a customer base.
- Customer barrels and namespace base imports.
- Expressions or reordered arguments in `super(...)`.
- Dependencies typed as a customer subclass rather than the original framework type.
- Forwarded parameters decorated with `@Inject`, `@Self`, `@SkipSelf` or other scope/token selectors.
- Dependency types whose original import cannot be resolved.

For overloaded constructors, the schematic logs a warning and leaves the class unchanged. Update every overload and the implementation together. A remaining `TS2554: Expected 0 arguments` error often identifies a `super()` or `new` call that still passes removed arguments.

### Indirect Customer Inheritance

Do not remove arguments from every `super()` call in an inheritance chain. An intermediate customer base may still require its own dependencies:

~~~ts
@Injectable()
class CustomerProductBase extends ProductService {
  constructor(protected analytics: CustomerAnalytics) {
    super();
    this.analytics.initialize();
  }
}

@Injectable()
class CustomerCatalogService extends CustomerProductBase {
  constructor(
    analytics: CustomerAnalytics,
    protected policy: CustomerCatalogPolicy
  ) {
    super(analytics);
    this.policy.initialize();
  }
}
~~~

Here `CustomerProductBase` calls the parameterless Spartacus constructor, but `CustomerCatalogService` still passes `analytics` to its customer base.

### Custom Dependency Providers

If you previously passed a custom loading service to `ProductService`, removing that argument is only part of the change. The base now injects the `ProductLoadingService` token. Register your custom implementation for that token:

~~~ts
providers: [
  CustomerProductLoadingService,
  {
    provide: ProductLoadingService,
    useExisting: CustomerProductLoadingService,
  },
]
~~~

`useExisting` makes both tokens resolve to the same instance. Place these providers in the injector that creates your customized service. A provider in a child component cannot replace a dependency already injected into a root service.

If the old parameter used `@Inject`, `@Self` or `@SkipSelf`, check which injector and instance it selected. Configure the new provider to preserve that behavior and test that inherited methods call your custom implementation.

### Specialized Configuration Without a Circular Provider

A specialized config can itself depend on the original framework config. Aliasing the framework token back to that specialized service can create a circular dependency. See [Preserving Specialized Dependencies]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/specialized-di.md %}) for a catalog helper/component example and the cases where assigning a field after `super()` is too late.

### Abstract Organization Item Services

A class extending the abstract organization `ItemService` directly must implement `currentItemService` and `formService` for its entity. For a unit item base, declare the dependencies as follows:

~~~ts
abstract class CustomerUnitItemBase extends ItemService<B2BUnit> {
  protected currentItemService = inject(CurrentUnitService);
  protected formService = inject(UnitFormService);
}
~~~

Import `inject` from `@angular/core`, `B2BUnit` from `@spartacus/core`, and `ItemService`, `CurrentUnitService` and `UnitFormService` from `@spartacus/organization/administration/components`. Keep the entity operations implemented by your concrete service. A subclass of the concrete `UnitItemService` inherits the dependency fields and does not need to declare them again.

## Direct Construction in Tests

A plain `new ProductService()` call now fails because `inject()` needs an Angular injection context. In a unit test, register the dependency mocks with TestBed and let it create the service:

~~~ts
TestBed.configureTestingModule({
  providers: [
    ProductService,
    { provide: Store, useValue: storeMock },
    { provide: ProductLoadingService, useValue: loadingMock },
  ],
});

const productService = TestBed.inject(ProductService);
~~~

`storeMock` and `loadingMock` are your existing test doubles. For a custom class that still accepts an argument, create it inside the configured injection context:

~~~ts
const service = TestBed.runInInjectionContext(
  () => new CustomerProductService(analytics)
);
~~~

This example assumes `CustomerProductService` retains an `analytics` constructor parameter. TestBed must also provide the tokens injected by its Spartacus base.

Use Angular fixtures for components and directives. Also type-check your specs: a test runner that only transpiles TypeScript can pass a test containing an invalid constructor call.

## Customer Lifecycle Overrides

If a base lifecycle method was removed, delete calls such as `super.ngOnInit()` from your override. Keep the initialization or cleanup implemented by your own class.

See [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) for the affected members.
