---
title: Preparing an Application for the Angular 22 Upgrade
permalink: /preparing-upgrade-221121-24/
---

Start with a working application and a committed lockfile. Record the original Angular and `@spartacus/schematics` versions before changing packages; you may need them to recover an interrupted migration.

~~~bash
node --version
npm --version
npm ls --depth=0
~~~

## Choose the Upgrade Path

Use the rows that match your application. The dependency procedure is the same for CSR and SSR, but SSR has additional server configuration steps.

| Starting point | Path | Checks before continuing |
| --- | --- | --- |
| Spartacus 221121.21.0 with Angular 21 | Follow the [Angular 22 migration guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/migration.md %}). This is the directly tested customer upgrade path. | Prepare i18next, check Node compatibility and record the original schematics version. |
| Another Spartacus patch with Angular 21 | Use the same guide, checking the installed package's peer and engine requirements. | Earlier patches may require additional Spartacus migrations. Use your actual starting version. |
| Angular 19 or 20 | Update one Angular major at a time to Angular 21, following the [previous upgrade guide]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.7/migration.md %}). | Build and test each intermediate version before starting the Angular 22 update. |
| Root application still uses `bootstrapModule()` | Complete the standalone bootstrap modernization in the previous guide first. | Keep feature NgModules used to organize Spartacus providers and features. |
| CSR application | Complete dependency and customer-code migration, then validate in the browser. | Check custom templates and provider overrides. |
| SSR application using the application builder | Also follow [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}). | Check the server entrypoint, host/origin lists and hydration configuration. |
| Historical Angular Universal or custom webpack SSR setup | Review the custom builder and server integration before applying the SSR examples. | The direct customer upgrade check does not establish compatibility for every historical server setup. |
| Karma tests or a custom builder | Keep a builder and test runner compatible with Angular 22. | Do not copy options from the modern unit-test builder into a Karma target. Type-check the specs separately. |
| Modern Angular unit-test builder | Keep its associated build target configured in `angular.json`. | Adapt root TestBed providers and generated welcome-page assertions. |

The public API reference compares 221121.22.0 with the Angular 22 source. That comparison supplements the tested 221121.21.0 application upgrade; it does not replace validation of your own starting patch and customizations.

## Use Node Compatible With Both Versions

The target supports `^22.22.3 || ^24.15.0 || >=26.0.0`. The original release can have a narrower range. For example, Spartacus 221121.21.0 declares Node `^22.22.0`, so Node 26 is not a supported preparation runtime for that release.

For that starting version, use Node 22.22.3 or a newer 22.x patch during preparation and the upgrade. It satisfies both engine ranges. After the update, you can validate the application on another supported target runtime.

Check engine requirements in the installed package metadata. An `EBADENGINE` warning means the selected runtime is outside a declared range, even if a particular build happens to pass.

## Run the Local Angular CLI

The commands use `npm exec -- ng` to run the Angular CLI installed in the application. Run them from the workspace root, alongside `angular.json` and `package.json`. A global `ng` installation is not required.

For a new workspace, the installation guide uses `npx --package @angular/cli@22.3.0` to create it. After `cd my-storefront`, use the project's local CLI.

## Shell Conventions

Command blocks marked `bash` use Bash-compatible syntax, including variable assignment and backslash line continuation. Use Bash or zsh; on Windows, use an appropriate Bash environment such as Git Bash or WSL.

In PowerShell, assign the version with:

~~~powershell
$SPARTACUS_VERSION = '221121.24.0'
~~~

PowerShell does not use a backslash to continue commands. Enter a command on one line or use PowerShell's own continuation syntax. Environment variables also use a different form; the SSR guide includes a PowerShell example.

## Keep a Reproducible Starting Point

Run the existing production build and tests before updating. Keep the source, lockfile and results together so you can distinguish an upgrade regression from a pre-existing failure.

If the upgrade stops partway through, follow [Troubleshooting the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/troubleshooting.md %}) before repeating migration commands.
