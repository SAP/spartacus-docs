---
title: Updating Spartacus to Release 221121.24
permalink: /updating-to-version-221121-24/
---

Spartacus 221121.24 requires Angular 22 and TypeScript 6. This release also changes constructor signatures and component APIs, removes deprecated APIs and EPD Visualization, and updates SSR configuration.

For a summary of the upgrade, see [Release Overview]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/release-overview.md %}). For changes to custom rendering and component code, see [Technical Changes]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}).

Use this guide to update an existing Angular 21 storefront. If your application uses an earlier Angular version, update to Angular 21 first. The [previous Spartacus upgrade guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.7/migration.md %}) describes the Angular 19 → 20 → 21 steps. For a new application, follow [Installing Spartacus with Angular 22]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/installation.md %}).

The commands below use `221121.24.0` as a release-version example. Replace it with the exact 221121.24.x patch available in your configured SAP package registry.

Run `npm exec -- ng` from the application workspace root to use its local CLI. The examples use Bash-compatible shell syntax; see [Preparing the Application]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/preparation.md %}) for Node compatibility, shell conventions and other starting configurations.

## Prepare the Application

1. Commit the working application, including its lockfile, and create an upgrade branch.
2. Run the production build and existing tests. This gives you a baseline for identifying upgrade regressions.
3. Check your installed versions with `npm ls --depth=0`.
4. Use Node supported by both the original and target packages. For a 221121.21.0 application, Node 22.22.3 or a newer 22.x patch satisfies both ranges. Check [Node Compatibility]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/preparation.md %}#use-node-compatible-with-both-versions) before using Node 24 or 26 during preparation.

See [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}) for compatible dependency versions and style changes.

## Prepare i18next for TypeScript 6

Older i18next declarations can fail when TypeScript is updated to version 6. If your application uses i18next 25, update it to `25.10.10` before the main upgrade. This version works with both TypeScript 5 and 6. Skip this step if you already use it or a newer compatible version.

For example, `25.10.10` satisfies the `i18next ^25.7.4` peer requirement in Spartacus 221121.21.0:

~~~bash
npm install i18next@25.10.10
~~~

Build and test the application after this change. The main upgrade below then updates i18next to version 27.

## Update Angular, Spartacus and Related Dependencies

Update Angular, Spartacus and Angular-dependent libraries in one command so npm can resolve their new peer requirements together.

Before running this example, remove any package that is not installed in your application:

~~~bash
SPARTACUS_VERSION=221121.24.0

npm exec -- ng update @angular/core@22.3.0 @angular/cli@22.3.0 \
  @ngrx/store@22.0.1 @ngrx/effects@22.0.1 @ngrx/router-store@22.0.1 \
  angular-oauth2-oidc@22.0.2 @ng-select/ng-select@24.2.1 \
  ngx-infinite-scroll@22.0.0 i18next@27.2.10 \
  i18next-http-backend@4.1.2 i18next-resources-to-backend@1.3.0 \
  @spartacus/schematics@$SPARTACUS_VERSION
~~~

Add these packages to the command if your application has them installed:

- SSR: `@angular/ssr@22.3.0` and `@angular/platform-server@22.3.0`.
- PWA schematic: `@angular/pwa@22.3.0`.
- CDK: `@angular/cdk@22.3.0`.

For other Angular-dependent libraries, select versions that support Angular 22.

ng-select 24.2.1 requires CDK. After the update, install CDK if it is missing from your application's direct dependencies:

~~~bash
npm install @angular/cdk@22.3.0
~~~

Updating `@spartacus/schematics` also updates the installed Spartacus packages. Check that they all use the selected patch in `package.json` and the lockfile. If npm reports a peer conflict, identify the incompatible library in the error and update it to a compatible version.

Compatible patch versions can resolve within the package ranges: specifying Angular 22.3.0 in the command does not pin every installed Angular package to exactly 22.3.0. Check the resolved versions in the lockfile.

Follow the official [Angular 21 to 22 update guide](https://angular.dev/update-guide?v=21.0-22.0&l=3) for Angular-specific changes.

Angular's update migration preserves eager change detection in existing components by adding or renaming the strategy to `ChangeDetectionStrategy.Eager`. This is separate from choosing OnPush for your own components. See [Change Detection]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}#change-detection).

## Complete the Spartacus Migrations

`npm exec -- ng update` runs these Spartacus migrations automatically. Some changes still need your attention:

| Migration | Automatic change | What you need to do |
| --- | --- | --- |
| `10-migration-v221121_24-add-ng-allowed-hosts` | Adds `NG_ALLOWED_HOSTS=localhost` to recognized SSR serve scripts | Replace the development value with your deployment hosts. Check custom server commands separately. |
| `11-migration-v221121_24-constructor-deprecations` | Removes obsolete arguments from supported customer constructors and `super()` calls | Fix skipped subclasses and verify custom dependency providers. |
| `12-migration-v221121_24-deprecated-api-cleanup` | Adds `TODO:Spartacus` comments at references to removed APIs | Replace the affected code and remove EPD Visualization configuration if present. |
| `13-migration-v221121_24-remove-feature-level` | Removes `features.level` from Spartacus config providers, such as the `provideConfig(<FeaturesConfig>{ features: { level } })` block generated by `ng add` | Remove `features.level` that is set in other ways, for example through a variable or a factory. |
| `14-migration-v221121_24-signal-member-access` | Calls Spartacus members that became signals, such as `this.navigation.isOpen` → `this.navigation.isOpen()`, and changes assignments to `model()` members to `.set()` | Resolve its comments on writes to read-only inputs and on subclass templates. Check other access paths; see [Reads That Still Compile]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}#reads-that-still-compile). |

Read the migration log and search your application for `TODO:Spartacus`. Use [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}) for constructor changes and [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) for replacements.

For a large customization, filter the [downloadable API index]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/api-reference.md %}) by import path, class and member to find relevant declaration changes.

Also update TypeScript code that reads component inputs or queries, or consumes outputs through RxJS. These are public API changes even when template bindings still work. See [Signal Inputs, Outputs and Queries]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}).

If installation or a migration stops with an error, use [Troubleshooting the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/troubleshooting.md %}) before repeating the update. A second update command may skip migrations after the package version has already changed.

## Optional Angular Migrations

`npm exec -- ng update` runs Angular's required update migrations. The following generate migrations are optional tools for modernizing your own code. You do not need to convert all customer components to signals to use Spartacus 221121.24.

| Change | Command |
| --- | --- |
| Constructor DI → `inject()` | `npm exec -- ng generate @angular/core:inject --path src` |
| Decorator inputs → signal inputs | `npm exec -- ng generate @angular/core:signal-input-migration --path src` |
| Decorator queries → signal queries | `npm exec -- ng generate @angular/core:signal-queries-migration --path src` |
| EventEmitter outputs → `output()` | `npm exec -- ng generate @angular/core:output-migration --path src` |
| Structural directives → built-in control flow | `npm exec -- ng generate @angular/core:control-flow` |
| `ngClass` → class bindings | `npm exec -- ng generate @angular/core:ngclass-to-class` |
| Empty component elements → self-closing tags | `npm exec -- ng generate @angular/core:self-closing-tag` |
| Replace RouterTestingModule | `npm exec -- ng generate @angular/core:router-testing-module-migration` |

Run one migration at a time, inspect its diff, then build and test before continuing. Inputs with setters, internal writes or subclass overrides may need manual changes. After template migrations, check conditional CSS classes and projected content. After the router test migration, run the affected tests.

## SSR and Hydration

If your application uses SSR, configure its deployment hosts and check the hydration providers. Angular's update migration can add `withNoIncrementalHydration()` to preserve the previous hydration behavior. You can leave that option in place; enabling incremental hydration is a separate choice.

See [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}) for server configuration, enabling incremental hydration, customer `@defer` blocks and prerendering.

## AI-Assisted Upgrade Guidance

Using an assistant is optional. Fresh installation defaults to adding `@spartacus/skills` and local guidance files. When the skills update migration runs, it can also refresh guidance already installed in the application. See [AI Assistant Guidance]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ai-guidance.md %}) for the defaults, prompts, copied files and tool selection.

## Complete the Upgrade

Follow [Validating the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}) after resolving compiler errors and migration comments. Include browser checks for the features and customizations your application uses.
