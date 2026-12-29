---
title: Overview of the Angular 22 Upgrade in Spartacus 221121.24
permalink: /angular22-release-overview-221121-24/
---

Spartacus 221121.24 updates the framework to Angular 22 and TypeScript 6. It adopts Angular's newer component and rendering APIs and removes deprecated Spartacus APIs. These changes affect applications that extend Spartacus classes, copy its templates or consume component APIs directly from TypeScript.

This page summarizes the Angular upgrade and its related changes. For the update procedure, see [Updating Spartacus to Release 221121.24]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}).

## What Changes

| Area | Change | Details |
| --- | --- | --- |
| Dependencies | Angular 22, TypeScript 6 and compatible versions of NgRx, ng-select, OAuth and i18next | [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}) |
| Dependency injection | Many framework classes use `inject()` instead of accepting dependencies in their constructors | [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}) |
| Inputs and queries | Many component fields become signals and must be called when read from TypeScript | [Signal Inputs, Outputs and Queries]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}) |
| Outputs | Many outputs expose `OutputEmitterRef` rather than EventEmitter; RxJS consumers need an adapter | [Public Outputs and RxJS]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}#public-outputs-and-rxjs) |
| Templates and rendering | Framework templates use built-in control flow, class bindings and self-closing component tags; dynamic creation uses component classes | [Technical Changes]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}) |
| Deprecated APIs | Removed constructor parameters, exports and component hooks need adaptation in custom code | [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) |
| EPD Visualization | The package and its integration are removed, with no replacement integration in this release | [EPD Visualization Retirement]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}#epd-visualization-retirement) |
| SSR | Angular host validation requires deployment configuration; the Angular migration preserves the previous incremental-hydration choice | [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}) |
| Styles and formatting | The default theme uses `santorini-updated`; configurator numeric input and CPQ currency formatting use `Intl.NumberFormat` | [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}) |
| Upgrade assistance | Fresh installation adds local AI guidance by default; using an assistant remains optional | [AI Assistant Guidance]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ai-guidance.md %}) |

## What the Update Does Automatically

The Spartacus schematics update installed packages, adapt supported subclass constructors, add development host settings to recognized SSR scripts, and mark references to removed APIs with `TODO:Spartacus` comments.

You still need to fix skipped constructors, replace removed APIs, adapt direct signal/output access and configure your deployment hosts. The [migration guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}) explains these steps.

## Which Angular Features Require a Separate Decision

You can continue to use decorator inputs and constructor injection in your own classes. Angular provides optional migrations for adopting signals, `inject()` and newer template syntax.

Angular 22 makes OnPush the default for new components. Its update migration preserves the previous eager strategy in existing components. Choosing OnPush for a customer component is a separate change; see [Change Detection]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}#change-detection).

The documented installation uses zone-based change detection. Moving an application to zoneless change detection requires separate validation of its components and dependencies.

For SSR applications, you can keep `withNoIncrementalHydration()` added by the Angular migration. To use hydration triggers in your own `@defer` blocks, enable incremental hydration as described in [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}).

## Before Deploying

Build and test the customized application after the automatic and manual changes. Include its browser flows, provider overrides and any SSR/PWA configuration. See [Validating the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}).
