---
title: Preserving Specialized Dependencies During the Angular 22 Upgrade
permalink: /specialized-di-221121-24/
---

This example shows a catalog customization that used to pass a customer helper and view configuration to Spartacus constructors. It keeps the helper's provider identity and the original framework config while adapting the constructors to `inject()`.

## The Existing Customization

Assume the application has a `CustomerCatalogConfig` that copies the original `ViewConfig` and changes catalog defaults:

~~~ts
import { Injectable } from '@angular/core';
import { ViewConfig } from '@spartacus/storefront';

@Injectable({ providedIn: 'root' })
export class CustomerCatalogConfig extends ViewConfig {
  constructor(original: ViewConfig) {
    super();
    this.view = {
      ...original.view,
      defaultPageSize: 24,
      infiniteScroll: {
        ...original.view?.infiniteScroll,
        active: false,
      },
    };
  }
}
~~~

The application's listing helper previously forwarded the specialized config with its other dependencies:

~~~ts
constructor(
  productSearch: ProductSearchService,
  routing: RoutingService,
  activatedRoute: ActivatedRoute,
  currency: CurrencyService,
  language: LanguageService,
  router: Router,
  private readonly catalogConfig: CustomerCatalogConfig
) {
  super(
    productSearch,
    routing,
    activatedRoute,
    currency,
    language,
    router,
    catalogConfig
  );
}
~~~

Its component also forwarded the helper and config:

~~~ts
constructor(
  pageLayout: PageLayoutService,
  readonly catalog: CustomerProductListService,
  messages: GlobalMessageService,
  readonly catalogConfig: CustomerCatalogConfig
) {
  super(pageLayout, catalog, messages, catalogConfig);
}
~~~

Keep the application's existing policy logic, template and component imports while changing these constructors.

## Keep the Original Config Token

The following provider would create a dependency cycle:

~~~ts
// Do not use this provider for the config class shown above.
providers: [
  { provide: ViewConfig, useExisting: CustomerCatalogConfig },
]
~~~

`CustomerCatalogConfig` injects `ViewConfig` to obtain the original settings. Aliasing that token back to `CustomerCatalogConfig` makes the service resolve itself. Keep the original root `ViewConfig` provider.

## Adapt the Helper and Component

In the current `ProductListComponentService`, route criteria read `this.config` when the route stream is subscribed. The base creates the stream during construction but does not subscribe there. This allows this particular subclass to assign its specialized config after `super()`:

~~~ts
import { Injectable } from '@angular/core';
import { ProductListComponentService } from '@spartacus/storefront';
import { CustomerCatalogConfig } from './customer-catalog-config';

@Injectable({ providedIn: 'root' })
export class CustomerProductListService extends ProductListComponentService {
  constructor(private readonly catalogConfig: CustomerCatalogConfig) {
    super();
    this.config = catalogConfig;
  }
}
~~~

Retain the helper's existing overrides after this constructor. Register it for the framework token in the application's providers:

~~~ts
providers: [
  CustomerProductListService,
  {
    provide: ProductListComponentService,
    useExisting: CustomerProductListService,
  },
]
~~~

This makes the inherited component code and the customer code use the same helper instance. The component constructor becomes:

~~~ts
constructor(
  readonly catalog: CustomerProductListService,
  readonly catalogConfig: CustomerCatalogConfig
) {
  super();
  this.scrollConfig = catalogConfig;
}
~~~

`ProductListComponent` reads `scrollConfig` during `ngOnInit`, after this assignment. Keep its original dependency provider scope and the customer component's existing metadata and template.

## When Assigning After super() Is Too Late

This recipe is specific to the current listing helper and component. Base field initializers and the base constructor execute during `super()`. If they already read the original config, derive a value from it, or subscribe using it, assigning a field later will not undo that work.

For dependencies needed during base construction, configure the provider before creating the base. Resolve the original configuration through a separate token or appropriate parent injector if a specialized provider needs it. Match the application's existing provider scope rather than globally aliasing a config that reads the same token.

Also check field visibility: a private base field cannot be replaced through this subclass recipe.

## Validate the Customization

Check that both tokens resolve to the same helper instance, the root `ViewConfig` still resolves to the original config, and the listing component uses the specialized scroll config. Run the existing page-size, pagination, sorting and facet tests. A successful build alone does not verify those provider relationships.
