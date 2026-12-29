---
title: Installing Spartacus 221121.24 with Angular 22
permalink: /installing-spartacus-221121-24/
---

Use this guide to create a new Angular 22 storefront with Spartacus 221121.24. Before you start, configure npm access to the SAP registry that provides your Spartacus packages.

The examples use `221121.24.0` as the release version. Select the exact 221121.24.x patch available through your registry.

The command blocks use Bash-compatible shell syntax. After creating the workspace, `npm exec -- ng` runs its local Angular CLI; you do not need a global `ng` installation. See [Shell Conventions]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/preparation.md %}#shell-conventions) for Windows/PowerShell.

## Prerequisites

| Dependency | Compatible version |
| --- | --- |
| Node.js | `^22.22.3 \|\| ^24.15.0 \|\| >=26.0.0` |
| Angular core and CLI | `22.3.0` |
| TypeScript | `6.0.3`, within Angular's `>=6.0 <6.1` range |
| npm | A version compatible with the selected Node runtime |

For the remaining ecosystem versions, see [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}).

## Create the Angular Application

Create an application with SCSS, routing and zone-based change detection:

~~~bash
npx --package @angular/cli@22.3.0 ng new my-storefront \
  --style=scss --routing --ssr=false --zoneless=false \
  --file-name-style-guide=2016

cd my-storefront
~~~

`--zoneless=false` selects the zone-based configuration used for this installation. `--file-name-style-guide=2016` keeps filenames such as `app.component.ts`; the generated root class can still be named `App`.

## Install Spartacus

Choose one of the following installation commands. For an interactive installation, run:

~~~bash
SPARTACUS_VERSION=221121.24.0
npm exec -- ng add @spartacus/schematics@$SPARTACUS_VERSION
~~~

Enter your SAP Commerce backend URL, base site, currency and language, and select the features your storefront needs. The schematic installs the packages, configures providers and feature modules, and replaces the root template with `cx-storefront`.

Alternatively, supply the settings on the command line. This example uses the Electronics base site; replace the URL with your backend:

~~~bash
SPARTACUS_VERSION=221121.24.0
npm exec -- ng add @spartacus/schematics@$SPARTACUS_VERSION \
  --base-url=https://commerce.example.com \
  --base-site=electronics-spa --currency=USD --language=en \
  --interactive=false
~~~

Without an explicit feature selection, the non-interactive command installs these defaults:

- Cart, WishList, Checkout, Order, Import-Export, Saved-Cart and Quick-Order.
- User-Account and User-Profile.
- Image-Zoom, Product-Variants and Store-Finder.
- ASM, ASM-Customer-360, SmartEdit and Personalization.

It also installs local AI guidance by default. See [AI Assistant Guidance]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ai-guidance.md %}) for tool selection and an installation without those files.

### Explicit B2B Feature Selection

For a non-interactive B2B setup, use the following instead of the `npm exec -- ng add` commands above. Installing schematics first lets Angular CLI load the generator's array options, including repeated `--features` flags:

~~~bash
SPARTACUS_VERSION=221121.24.0
npm install --save-dev @spartacus/schematics@$SPARTACUS_VERSION
npm exec -- ng generate @spartacus/schematics:add-spartacus \
  --base-url=https://commerce.example.com --base-site=powertools-spa \
  --currency=USD --language=en \
  --features=Cart --features=User-Account --features=User-Profile \
  --features=Order --features=Checkout-B2B --features=Administration \
  --features=Order-Approval --features=Bulk-Pricing \
  --ai-tools=agents --interactive=false
~~~

Replace the backend and base site with your B2B settings. The backend must support the selected features and have the application's OAuth redirect URI configured. Required dependent features are added by the generator.

Ensure that the application declares the CDK dependency required by ng-select:

~~~bash
npm install @angular/cdk@22.3.0
~~~

## Set Up SSR

If the application needs SSR, run this generator after installing Spartacus:

~~~bash
npm exec -- ng generate @spartacus/schematics:add-ssr \
  --project=my-storefront \
  --base-url=https://commerce.example.com \
  --interactive=false
~~~

The generator creates the server files and configures Angular SSR, the Spartacus rendering engine and build/serve scripts. The generated commands are in `package.json`, with their build targets in `angular.json`.

The generator adds `provideClientHydration(withEventReplay(), withNoHttpTransferCache(), withNoIncrementalHydration())` to `app.config.ts`. Incremental hydration therefore stays disabled, as in applications updated from Angular 21. To enable it, see [Enabling Incremental Hydration After Updating]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}#enabling-incremental-hydration-after-updating).

Before deploying, set the allowed hosts and origins as described in [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}).

## Set Up PWA

If the application needs a service worker, add Angular PWA support:

~~~bash
npm exec -- ng add @angular/pwa@22.3.0 --project=my-storefront
~~~

This creates the service-worker configuration. Test updates and offline reloads using production builds; see the PWA checks in [Validating the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}).

## Build and Test

Before running tests, replace the Angular welcome-page assertions with storefront assertions and add the application providers to TestBed. See [Root Component Tests]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}#root-component-tests).

~~~bash
npm ls --depth=0
npm exec -- ng build --configuration production
npm exec -- ng test --watch=false
npm audit
~~~

Start the application and check that it loads content from the configured Commerce site. Test the features you selected, including SSR or PWA if enabled.
