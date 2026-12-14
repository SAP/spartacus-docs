---
title: Validating an Upgrade to Spartacus 221121.24
permalink: /validating-upgrade-221121-24/
---

Run these checks after resolving compiler errors and `TODO:Spartacus` migration comments. Compare the results with your working application before the upgrade.

## Dependency and Build Checks

~~~bash
npm ci
npm ls --depth=0
npm exec -- ng build --configuration production
npm exec -- ng test --watch=false
npm audit
~~~

`npm ci` should reproduce the installation from the updated lockfile. `npm ls` should show the selected Spartacus patch without invalid or missing peers. The production build and existing tests should pass with your normal budgets and thresholds. Investigate vulnerabilities reported by `npm audit`.

Some test runners transpile specs without type-checking them. A test can therefore pass even if it calls a constructor with removed arguments. Run your project's spec type check as well. For a project using `tsconfig.spec.json`:

~~~bash
npx tsc -p tsconfig.spec.json --noEmit
~~~

If TypeScript cannot find test globals or custom matchers, add the test runner's type declarations to that spec configuration.

## Root Component Tests

After `npm exec -- ng add` replaces Angular's welcome template, the generated welcome-page tests no longer match the application. Include the application providers in TestBed and assert that the storefront root renders.

For a fresh Angular 22 application using the generated `App` class:

~~~ts
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { App } from './app.component';
import { appConfig } from './app.config';

describe('Configured storefront application', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [App],
      providers: [...appConfig.providers, provideHttpClientTesting()],
    }).compileComponents();
  });

  it('creates the application', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });

  it('renders the storefront root', () => {
    const fixture = TestBed.createComponent(App);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('cx-storefront')).toBeTruthy();
  });
});
~~~

Adjust the imports if your root class or files have different names. This example only checks application creation and the root element. Tests that exercise Commerce data still need mocked backend responses and assertions for the expected content.

## Customized Classes

For classes affected by the `inject()` migration, check that:

- Remaining `super()` arguments match the base constructor.
- Customer dependencies and initialization are still present.
- Inherited methods use your custom provider implementation where configured.
- Skipped constructor overloads and indirect subclasses have been adapted manually.

See [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}) for examples.

If a specialized dependency reads the original framework config, use the [catalog DI example]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/specialized-di.md %}) to check provider cycles and initialization timing.

## Signal and Output Behavior

Test the components you customized:

- Change signal inputs through bindings or `setInput()`, and check dependent `ngOnChanges` behavior.
- Show and hide elements used by queries, and check that optional queries are handled.
- Exercise RxJS output subscriptions after converting them with `outputToObservable()`.
- Destroy components and check that their output subscriptions stop receiving events.
- If you override deferred outlet loading, verify that `(loaded)` handlers can update bound state without a change-detection error.

## Browser Scenarios

Run your existing browser tests and check the following flows where your application supports them:

- Homepage content, media and navigation.
- Search, facets, sorting, pagination and product pages.
- Cart quantity changes, checkout and sign-in redirects.
- Custom templates, branding and responsive layouts.
- Keyboard navigation, focus restoration and opening/closing dialogs.
- B2B, product configuration and payment flows against your test backend.

Check the browser console for runtime errors, especially on pages with migrated templates.

## SSR and Prerender Checks

For SSR applications, start the production server and check that:

1. The response HTML contains storefront content before client JavaScript runs.
2. The browser hydrates without DOM mismatch errors or a visible page replacement.
3. The first click on an interaction-hydrated block is handled after hydration, if you use those blocks.
4. Accepted hosts and forwarded origins succeed; unlisted ones are rejected. An accepted request still succeeds after a rejected request.
5. Redirects, backend errors and render timeouts use your configured response/fallback behavior.
6. If you render personalized content, different user sessions cannot receive each other's cached content.
7. Prerendered routes contain the expected storefront HTML, if prerendering is enabled.

See [SSR and Hydration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/ssr-and-hydration.md %}) for the required configuration.

## PWA Updates

If your application uses a service worker, test an update between two production builds:

1. Serve build A and open the application so the worker installs it.
2. Deploy build B to the same origin while that browser tab remains open.
3. Wait for `VERSION_READY`, use the application's update/reload flow, and confirm the browser loads build B.
4. Go offline and reload. Check that the application shell and other assets configured for caching still load.

An offline shell does not guarantee that Commerce data is available offline. Test any offline data caching implemented by your application separately.

For failed commands, compiler errors and SSR fallback responses, see [Troubleshooting the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/troubleshooting.md %}).
