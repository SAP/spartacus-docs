---
title: Troubleshooting the Angular 22 Upgrade
permalink: /troubleshooting-upgrade-221121-24/
---

Use this page when package installation, migration, compilation or application validation fails. Keep the command output and the current diff before attempting recovery.

## Interrupted Package Updates or Migrations

An update can install the new packages and then fail during migrations. Repeating the original `npm exec -- ng update` command does not guarantee that skipped migrations run again: the installed package version is already new.

1. Record the original schematics version, the version now installed, the failed command and the last migration that completed.
2. Inspect `package.json` and the lockfile. If they describe a consistent target installation, use `npm ci` to restore it. If they disagree, recover a matching pair from your checkpoint before reinstalling.
3. Inspect the migration diff and log to identify which changes were applied. Keep manual adaptations separately so a recovery does not lose them.
4. Choose either a restart from the pre-upgrade checkpoint or a targeted migration replay. Do not repeat every migration without checking the existing changes.

Installing packages with `npm install` does not run Angular or Spartacus update migrations.

### Replay a Specific Spartacus Migration

Once the target packages are installed, you can run a missing migration without updating dependencies. For example:

~~~bash
npm exec -- ng update @spartacus/schematics --migrate-only \
  --name=12-migration-v221121_24-deprecated-api-cleanup
~~~

Choose the migration name from the installed package's `src/migrations/migrations.json`. The example runs the removed-API review migration; it does not replay Angular migrations or constructor migration.

### Replay a Version Range

If several migrations were skipped, use the recorded starting version and the installed target patch. This example covers the directly tested .21.0 → .24.0 range:

~~~bash
npm exec -- ng update @spartacus/schematics --migrate-only \
  --from=221121.21.0 --to=221121.24.0
~~~

The range can include migrations already applied. Inspect their effects and any manual changes before replaying them. Run from a clean Git checkpoint, review the resulting diff, and build and test afterward. Use your actual versions rather than copying this range unchanged.

For a failed Angular migration, select `@angular/core` or the relevant Angular package and its own version range. Replaying Spartacus migrations does not repair a skipped Angular migration.

## Compiler and Runtime Errors

| Symptom | What to check |
| --- | --- |
| `TS2554` on `super(...)` or `new Service(...)` | The base constructor may no longer accept DI arguments. Check the migration warning and follow [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}). |
| `NG0203` after constructing a class with `new` | The class uses `inject()` outside an injection context. Use Angular DI or `TestBed.runInInjectionContext()` with its dependency providers. |
| `NG0201` for `Store` in a generated root test | Include the application providers in TestBed. See [Root Component Tests]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}#root-component-tests). |
| `NG0200` after aliasing a framework config to a customer config | The customer config may inject the original token and now resolve to itself. See the [specialized configuration example]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}#specialized-configuration-without-a-circular-provider). |
| `TS2353` for a retired feature toggle, such as `enablePasswordExpiredErrorTranslation` | Remove the retired key from feature configuration and custom checks. |
| `TS2339` for `pipe`, `next` or `complete` on an output | The output is an `OutputEmitterRef`. Use `outputToObservable()` for RxJS and `emit()` to emit. |
| A menu, dialog or toggle no longer reacts, but the build passes | Customer code may read a migrated member without calling it, for example `!navigation.isOpen`. See [Reads That Still Compile]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}#reads-that-still-compile). |
| Assignment to a read-only signal input | Supply the input through a binding or `ComponentRef.setInput()`. Keep writable application state in a separate field or signal. |
| A signal read returns another function instead of the product | The input may itself accept a signal. Read both layers; see [Inputs Whose Value Is a Signal]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %}#inputs-whose-value-is-a-signal). |
| `NG0956` reports recreation of a collection | Check `@for` tracking keys. Use stable, unique identities and verify that refreshes preserve focus and open state. |
| Components without an explicit strategy did not receive `ChangeDetectionStrategy.Eager` | The Angular `change-detection-eager` migration processes only projects whose tsconfig files are referenced by build or test targets in `angular.json`. Check the workspace configuration, or add `changeDetection: ChangeDetectionStrategy.Eager` to the remaining components. See [Change Detection]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}#change-detection). |
| npm reports a peer dependency conflict | Identify the incompatible library and align its version with Angular 22. See [Dependencies and Styles]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/dependencies-and-styles.md %}). |

## SSR Symptoms

| Symptom | What to check |
| --- | --- |
| Resolved origin is rejected with `400 Bad Request` | Check `SSR_ALLOWED_ORIGINS`, protocol, port and the Express `trust proxy` configuration. |
| `500` with `URL with hostname "..." is not allowed` in the server log | Add that hostname to `NG_ALLOWED_HOSTS` where the server process starts. An assignment inside an npm script overrides a value set outside it. See [Where to Set the Allowed Hosts]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}#where-to-set-the-allowed-hosts). |
| Forwarded origin is accepted but Angular rejects the raw host | Add the actual host received by the engine to `NG_ALLOWED_HOSTS`. Depending on error handling, this can produce an error response or fallback HTML. |
| Request through `127.0.0.1` fails while `localhost` works | They are different hostnames. Allow the one used by the request. |
| Response is `200` but contains only an application shell | Inspect server logs for backend/render failures or timeouts. Confirm that the response contains Commerce content before treating it as successful SSR. |

Status codes can depend on custom server error handlers. See [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}) for host/origin configuration and a prerender recipe.

## Warnings and Build Failures

A bundle larger than `maximumWarning` produces a warning. Exceeding `maximumError` fails the build. Compare the bundle with the pre-upgrade build and keep your application's budget policy when investigating a change.

Likewise, a passing browser test does not make a tracking warning irrelevant. Check `NG0956` against the actual collection, especially where DOM replacement could lose focus or menu state.
