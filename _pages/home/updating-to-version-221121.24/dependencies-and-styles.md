---
title: Dependencies and Styles in Spartacus 221121.24
permalink: /dependencies-styles-221121-24/
---

Use these dependency versions when updating to Spartacus 221121.24. Check the peer requirements in your selected Spartacus patch if you choose different versions.

## Compatible Ecosystem Versions

| Dependency | Version used for this upgrade |
| --- | --- |
| Angular core, CLI, CDK, forms, router and platform packages | `22.3.0` |
| `@angular/ssr` and `@angular/pwa` | `22.3.0` |
| TypeScript | `6.0.3` |
| NgRx store, effects and router-store | `22.0.1` |
| `@ng-select/ng-select` | `24.2.1` |
| `angular-oauth2-oidc` | `22.0.2` |
| `ngx-infinite-scroll` | `22.0.0` |
| i18next | `27.2.10` |
| i18next-http-backend | `4.1.2` |
| i18next-resources-to-backend | `1.3.0` |
| RxJS | `7.8.x` |

Angular 22 requires TypeScript `>=6.0 <6.1`. Other Angular-dependent libraries in your application must also support Angular 22.

ng-select requires `@angular/cdk` as a direct application dependency. Keep CDK and installed SSR/PWA packages on the same Angular version.

The [upgrade guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}) explains the i18next preparation step and provides the combined update command.

## Build and Test Configuration

The Spartacus repository now uses `@angular/build`. This does not require you to change your application's builder. If you want to switch to the application builder, use the [official Angular migration](https://angular.dev/tools/cli/build-system-migration).

If you change the test builder, update its options in `angular.json`. The modern Angular unit-test builder reads assets and styles from its associated build target; options copied from a Karma target may not be supported.

Keep dependencies required by your own builders and imports, even if they are no longer used in the Spartacus repository. For test setup and spec type checking, see [Validating the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}).

## Default Theme

The default Sass theme changes to `santorini-updated`. Applications that use the default Spartacus styles can therefore look different after the update. Check your branding and custom styles against the new default variables.

To keep the previous Santorini theme, use this theme entrypoint:

~~~scss
@import '@spartacus/styles/theme-santorini';
~~~

Replace the existing default Spartacus style entrypoint with this import rather than loading both. Keep custom variable overrides before the theme import and custom component styles after it.

## Retired EPD Styles and Integration

EPD Visualization is removed. If you used it, remove its Sass imports as well as the package and Angular integration.

See [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) for the removal steps.

## Numeric and Currency Formatting

Product configurator numeric input and CPQ price formatting now use `Intl.NumberFormat` and the locale support built into the browser or Node runtime. These formatters no longer require Angular locale registration. Keep that registration if other parts of your application still need it.

Locale tags such as `en_US` are normalized to `en-US`. Unsupported or malformed locales fall back to English and produce a development warning. Numeric inputs use Latin digits with the locale's grouping and decimal separators. Currency display uses narrow symbols and the currency's fraction digits; for example, JPY has no decimal places.

Test numeric entry and displayed prices for each locale and currency your storefront supports.

## Feature Configuration

`enablePasswordExpiredErrorTranslation` is removed. Delete this key from feature configuration and custom feature checks. Test the expired-password login flow if your application customized it.
