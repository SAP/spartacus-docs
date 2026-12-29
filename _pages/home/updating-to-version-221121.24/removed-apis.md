---
title: Removed APIs in Spartacus 221121.24
permalink: /removed-apis-221121-24/
---

This release removes deprecated APIs and the EPD Visualization package. The cleanup migration adds `TODO:Spartacus` comments where it finds affected references; it does not replace that code for you.

Use the replacements below to update imports, custom subclasses and copied templates. The lookup includes older deprecated references that the migration still detects.

## Layout Configuration

Replace the static `layoutConfig` provider with a factory provider:

~~~ts
import { provideConfigFactory } from '@spartacus/core';
import { layoutConfigFactory } from '@spartacus/storefront';

providers: [provideConfigFactory(layoutConfigFactory)]
~~~

Keep your application's layout overrides registered alongside this provider.

## Removed Exports

| Removed export | Import path | Replacement |
| --- | --- | --- |
| `locationInitializedFactory` | `@spartacus/core` | For custom code that waits for stable configuration, use `lastValueFrom(configInitializer.getStable())`, where `configInitializer` is a `ConfigInitializerService`. |
| `layoutConfig` | `@spartacus/storefront` | `provideConfigFactory(layoutConfigFactory)` |
| `LayoutSections` | `@spartacus/storefront` | `string`; keep your existing section names and slot configuration. |
| `MergeCart` | `@spartacus/cart/base/core` | `MergeCartAndIncrementProcessesCount` |
| `newBudgetTableConfig` | `@spartacus/organization/administration/components` | `budgetTableConfig` |
| `newCostCenterTableConfig` | `@spartacus/organization/administration/components` | `costCenterTableConfig` |
| `newPermissionTableConfig` | `@spartacus/organization/administration/components` | `permisionTableConfig` |
| `newUnitsTableConfig` | `@spartacus/organization/administration/components` | `unitsTableConfig` |
| `newUserGroupTableConfig` | `@spartacus/organization/administration/components` | `userGroupTableConfig` |
| `newUserTableConfig` | `@spartacus/organization/administration/components` | `userTableConfig` |
| `FeatureConfigService` | `@spartacus/core` | Inject `FeatureToggles` and read the named toggle. |
| `FeatureLevelDirective` (`*cxFeatureLevel`) | `@spartacus/core` | `*cxFeature` with a named feature toggle. |
| `isFeatureLevel` | `@spartacus/core` | Named feature toggles. |
| `USE_AUTHORIZATION_CODE_FLOW_BY_DEFAULT` | `@spartacus/core` | The `authorizationCodeFlowByDefault` feature toggle. |

`lastValueFrom` is imported from `rxjs`. Spartacus already waits for stable configuration before initial navigation, so an additional provider registration for the removed factory can be deleted.

`permisionTableConfig` is the spelling of the exported API.

## Member Replacements

These replacements may require more than changing a name. For example, `context$` is an Observable, so code that previously read `context` must consume the stream.

| Removed member | Import path | What to use |
| --- | --- | --- |
| `SiteContextRoutesHandler.init` | `@spartacus/core` | `initOnce()` |
| `OutletContextData.context` | `@spartacus/storefront` | `context$` |
| `CartItemListComponent.setLoading` | `@spartacus/cart/base/components` | Set `cartIsLoading`. |
| `ProductScrollComponent.setConfig` | `@spartacus/storefront` | Set `scrollConfig`. |
| `ProductIntroComponent.areReviewsAvailable$` | `@spartacus/storefront` | Read `averageRating` from the product. |
| `CheckoutDeliveryAddressComponent.getCardRole` | `@spartacus/checkout/base/components` | Use the `role` on the generated card data, as in the current component template. |
| `OrderHistoryService.getQueryParams` | `@spartacus/order/core` | Query parameter handling is in `OrderHistoryComponent.getQueryParams()`. |
| `OrderHistoryFacade.getQueryParams` | `@spartacus/order/root` | Query parameter handling is in `OrderHistoryComponent.getQueryParams()`. |
| `ConfiguratorAttributeProductCardComponentOptions.attributeId` | `@spartacus/product-configurator/rulebased` | Pass the `attribute` object and use `getAttributeCode(attribute)` for its code. |
| `ConfiguratorAttributeProductCardComponentOptions.attributeLabel` | `@spartacus/product-configurator/rulebased` | `attribute.label` |
| `ConfiguratorAttributeProductCardComponentOptions.attributeName` | `@spartacus/product-configurator/rulebased` | `attribute.name` |
| `ConfiguratorConflictAndErrorMessagesComponent.configuration$` | `@spartacus/product-configurator/rulebased` | `messages$` |
| `ConfiguratorGroupTitleComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorOverviewFilterButtonComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorOverviewFormComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorOverviewSidebarComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorProductTitleComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorTabBarComponent.ghostStyle` | `@spartacus/product-configurator/rulebased` | Use the component's loading template. |
| `ConfiguratorProductTitleComponent.product$` | `@spartacus/product-configurator/rulebased` | Read `product` from values emitted by `productTitleData$`. |
| `ConfiguratorOverviewMenuComponent.VARIANT_CONFIG_OVERVIEW_NAVIGATION_SLOT` | `@spartacus/product-configurator/rulebased` | Override `getHostPageSlot()` to customize host slot resolution. |
| `StoreFinderService.getStoreLatitude` | `@spartacus/storefinder/core` | `StoreLocationService.getStoreLatitude()` |
| `StoreFinderService.getStoreLongitude` | `@spartacus/storefinder/core` | `StoreLocationService.getStoreLongitude()` |
| `StoreFinderService.getDirections` | `@spartacus/storefinder/core` | `StoreLocationService.getDirections()` |
| `StoreFinderFacade.getStoreLatitude` | `@spartacus/storefinder/root` | `StoreLocationService.getStoreLatitude()` |
| `StoreFinderFacade.getStoreLongitude` | `@spartacus/storefinder/root` | `StoreLocationService.getStoreLongitude()` |
| `StoreFinderFacade.getDirections` | `@spartacus/storefinder/root` | `StoreLocationService.getDirections()` |
| `ToggleLinkCellComponent.restoreFocus` | `@spartacus/organization/administration/components` | Focus handling now uses `focusUnitLink()`. Check keyboard behavior in custom overrides. |
| `DefaultComponentHandler.getComponentFactory` | `@spartacus/storefront` | Use class-based creation in a custom `launcher()` or `ComponentHandler`. See [Dynamic Component Creation]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}#dynamic-component-creation). |

## Other Component and Configuration Removals

For these removals, update the customization that used the old member. Remove calls to deleted base methods, including `super.ngOnInit()`, while keeping your own initialization. Compare copied templates with the current component template.

| Class or configuration | Removed members | Import path |
| --- | --- | --- |
| `SsrOptimizationOptions` | `debug` | `@spartacus/setup/ssr` |
| `TabParagraphContainerComponent` | `activeTabNum`, `ariaLabel`, `children`, `tabTitleParams`, `select`, `ngOnInit`, `getTitleParams` | `@spartacus/storefront` |
| `SiteContextSelectorComponent` | `siteContextService` | `@spartacus/storefront` |
| `FacetComponent` | `toggleGroup` | `@spartacus/storefront` |
| `CheckoutPaymentFormComponent` | `useExtractedBillingAddressComponent` | `@spartacus/checkout/base/components` |
| `QuoteLinksComponent` | `isShowDownloadProposalButtonFeatureEnabled` | `@spartacus/quote/components` |
| `SubscriptionBillingListComponent` | `billsDateFilterForm`, `onFilterDateChange`, `onResetFilterDate`, `onDateFilterSubmit` | `@spartacus/subscription-billing/components` |
| `OpfCheckoutPaymentAndReviewComponent` | `opfBaseFacade` | `@spartacus/opf/checkout/components` |
| `S4ServiceOrderDetailActionsComponent` | `displayActions$`, `checkServiceStatus` | `@spartacus/s4-service/order` |

Changes that affect copied templates include:

- `TabParagraphContainerComponent` now renders through `cx-tab`, with `tabs$` and `tabConfig$`. Update custom tab selection and header markup to that structure. Title parameters are collected through `tabCompLoaded(componentRef, componentId)`; remove calls to `getTitleParams()`.
- `CheckoutPaymentFormComponent` renders `cx-checkout-billing-address-form` directly. Remove conditions that read `useExtractedBillingAddressComponent`.
- `QuoteLinksComponent` displays the download link when `hasAttachment()` is true. Remove the old feature-enabled check from custom templates.
- `SubscriptionBillingListComponent` uses the date-range dialog, `onDateRangeSelection()` and `onResetDateRange()`. Adapt custom date-filter controls to that flow.

## Removed OPF cartId Options

Remove `cartId` from objects passed to the following APIs. Update custom payment scripts that read those options. This removal does not apply to every `cartId` field in OPF: other APIs, such as `getCart(cartId)`, still accept it.

| API | Import path |
| --- | --- |
| `OpfSharedPaymentSubmitOptions.cartId` | `@spartacus/opf/global-functions/core` |
| `OpfSharedPaymentSubmitCompleteOptions.cartId` | `@spartacus/opf/global-functions/core` |
| `OpfPaymentGlobalMethods.submit.options.cartId` | `@spartacus/opf/payment/root` |
| `OpfPaymentGlobalMethods.submitComplete.options.cartId` | `@spartacus/opf/payment/root` |
| `OpfPaymentGlobalMethods.submitCompleteRedirect.options.cartId` | `@spartacus/opf/payment/root` |
| `OpfPaymentConfig.cartId` | `@spartacus/opf/payment/root` |
| `ApplePaySessionVerificationRequest.cartId` | `@spartacus/opf/quick-buy/root` |

## EPD Visualization Retirement

The entire `@spartacus/epd-visualization` package is removed. There is no replacement integration in this release. If your application used it:

1. Remove the package from dependencies.
2. Remove its imports, modules, providers and configuration.
3. Remove its Sass imports and translation configuration.
4. Remove its feature registration and CMS component mappings. Update CMS pages that still include visualization components.

All exports from these entrypoints are removed:

| Entrypoint | Removed functionality |
| --- | --- |
| `@spartacus/epd-visualization` | Package module and feature setup |
| `@spartacus/epd-visualization/assets` | Translations and translation chunk configuration |
| `@spartacus/epd-visualization/components` | Viewer, toolbar and visual-picking components |
| `@spartacus/epd-visualization/core` | Adapters, connectors and services |
| `@spartacus/epd-visualization/root` | Configuration, models and feature providers |
| `@spartacus/epd-visualization/epd-visualization-api` | Visualization API adapters |

## Feature Configuration

Remove `enablePasswordExpiredErrorTranslation` from feature configuration and custom checks. Expired-password errors now use the `httpHandlers.badRequest.password_expired` translation key without that flag. Check custom translations or error handlers that relied on it.

Feature levels are removed. The `13-migration-v221121_24-remove-feature-level` migration removes `features.level` from Spartacus config providers, including the `provideConfig(<FeaturesConfig>{ features: { level } })` block that `ng add` generated. Remove any `features.level` that is set in other ways and stop passing a level to `FeaturesConfigModule.forRoot()`. A string value in `features`, such as `consignmentTracking: '1.2'`, no longer enables a feature; use `true` or `false`.

`*cxFeature` reads named toggles from `FeatureToggles`. If you still provide a toggle with `provideConfig({ features: { ... } })`, move it to `provideFeatureToggles()`; otherwise `*cxFeature` ignores it. Keys that are not feature toggles, such as `consignmentTracking`, are still read from `features`.

Remove the `a11yFocusIndicatorContrast` and `a11yPrimaryColorContrast` toggles. Their styles had already been removed, so they had no effect. Remove them from `provideFeatureToggles()` and from custom checks; the build reports remaining keys.

## References Missed by the Migration

The migration comments are a starting point. Check custom templates, namespace imports and dynamically accessed members as well. The constructor and cleanup data shipped in `@spartacus/schematics/src/migrations/221121_24/` can help you identify additional affected references.

For constructor changes, see [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}). For input, query and output changes, see [Signal Inputs, Outputs and Queries]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}).
