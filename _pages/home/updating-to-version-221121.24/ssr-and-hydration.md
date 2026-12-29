---
title: SSR and Hydration in Spartacus 221121.24
permalink: /ssr-hydration-221121-24/
---

If your application uses SSR, update the allowed hosts in its server configuration and check its hydration providers. This page explains what the upgrade changes and when you need to take action.

## Angular Host Validation

Angular's `CommonEngine` validates the request's `Host` header. Set `NG_ALLOWED_HOSTS` to a comma-separated list of accepted hostnames. If this variable is set, it overrides the engine's `allowedHosts` option.

The Spartacus migration adds `NG_ALLOWED_HOSTS=localhost` to recognized `serve:ssr` and `serve:ssr:*` scripts unless they already set it. This value is for local development. For deployment, replace it with the hostnames your server receives:

~~~bash
NG_ALLOWED_HOSTS=store.example.com \
  node dist/my-storefront/server/server.mjs
~~~

Use hostnames without schemes or ports. Replace the example server path with your build output path. If your process manager starts the server directly, set the variable there instead of relying on an npm script.

New Spartacus server templates also read `SSR_ALLOWED_HOSTS` and add those hosts to the engine's `allowedHosts` option, alongside `localhost`. Setting `NG_ALLOWED_HOSTS` overrides that combined list; the two environment variables are not merged.

The inline environment assignment above is POSIX syntax. In PowerShell, set the environment variable before starting the server:

~~~powershell
$env:NG_ALLOWED_HOSTS = 'store.example.com'
node dist/my-storefront/server/server.mjs
~~~

### Where to Set the Allowed Hosts

Set `NG_ALLOWED_HOSTS` in the environment of the process that starts the SSR server. Which place applies depends on how you start it:

| How the server starts | Where to set `NG_ALLOWED_HOSTS` |
| --- | --- |
| npm script, such as `npm run serve:ssr` | In the script in `package.json`. |
| `node .../server.mjs` directly | In the same command or in the shell before it. |
| Docker, Kubernetes, PM2, systemd or another process manager | In the environment configuration of the container or service. |
| A hosting platform | In the platform's environment variable settings for the SSR application. |

An assignment inside an npm script takes precedence over the same variable set outside. For example, `NG_ALLOWED_HOSTS=store.example.com npm run serve:ssr` has no effect if the script itself contains `NG_ALLOWED_HOSTS=localhost`. Edit the script instead:

~~~json
"serve:ssr": "NG_ALLOWED_HOSTS=localhost,store.example.com node dist/my-storefront/server/server.mjs"
~~~

Include every hostname clients use to reach the server. Examples include the public domain, an internal hostname used by a load balancer or health check, and `localhost` for local tests. `localhost` and `127.0.0.1` are different hostnames; add both if you use both. A leading wildcard such as `*.example.com` allows all subdomains of `example.com`. Avoid `*`, which disables the check.

The inline `VAR=value command` syntax does not work in the Windows Command Prompt. Use PowerShell as shown above, or install the `cross-env` package and use it in the npm script:

~~~json
"serve:ssr": "cross-env NG_ALLOWED_HOSTS=localhost node dist/my-storefront/server/server.mjs"
~~~

### Recognizing a Rejected Host

When the request's hostname is not in the list, the server log contains an error similar to the following:

~~~text
ERROR: URL with hostname "127.0.0.1" is not allowed.Please provide a list of allowed hosts in the "allowedHosts" option in the "CommonEngine" constructor.
~~~

With the default Spartacus server, the response is `500 Internal Server Error`; custom error handling can return fallback HTML instead. To fix it, add the hostname from the message to `NG_ALLOWED_HOSTS` and restart the server.

## Trusted Proxy Origins

Behind a reverse proxy, the public origin may come from `X-Forwarded-Host` and `X-Forwarded-Proto`. Angular's host validation does not validate that forwarded origin. Configure Express `trust proxy` for your deployment's proxies and enable Spartacus origin validation.

In `server.ts`, register the middleware before your SSR rendering handler:

~~~ts
import { getOriginValidationMiddleware } from '@spartacus/setup/ssr';

server.use(
  getOriginValidationMiddleware({
    allowedOrigins: process.env['SSR_ALLOWED_ORIGINS'],
  })
);
~~~

~~~bash
NG_ALLOWED_HOSTS=store.example.com \
SSR_ALLOWED_ORIGINS=https://store.example.com \
  node dist/my-storefront/server/server.mjs
~~~

The lists have different formats: `NG_ALLOWED_HOSTS` contains hostnames, while `SSR_ALLOWED_ORIGINS` contains full origins including the protocol and any non-default port. For local development on port 4000, use `localhost` and `http://localhost:4000`, respectively.

Without an allowed-origin list, the middleware does not reject requests. See [Validating Trusted Origins in SSR]({{ site.baseurl }}{% link _pages/dev/ssr/validating-trusted-origins-in-ssr.md %}) for proxy configuration and matching rules.

## Existing Client Hydration

Angular 22 enables incremental hydration by default with `provideClientHydration()`. When updating from Angular 21, the official migration adds `withNoIncrementalHydration()` if the application had not enabled incremental hydration. This preserves its previous behavior. The Spartacus `add-ssr` generator adds the same opt-out to new applications, unless the application already configures incremental hydration.

An upgraded application can therefore contain:

~~~ts
import {
  provideClientHydration,
  withEventReplay,
  withNoHttpTransferCache,
  withNoIncrementalHydration,
} from '@angular/platform-browser';

provideClientHydration(
  withEventReplay(),
  withNoHttpTransferCache(),
  withNoIncrementalHydration()
);
~~~

You can leave this configuration in place. Ordinary hydration still reuses the server-rendered DOM. Regular `@defer` blocks, such as `@defer (on viewport)`, also keep working. You only need to remove the opt-out if you want to use incremental hydration triggers.

## Enabling Incremental Hydration After Updating

To enable incremental hydration, remove `withNoIncrementalHydration()` and its import. Keep the other options in your existing provider call:

~~~ts
provideClientHydration(
  withEventReplay(),
  withNoHttpTransferCache()
);
~~~

This provider belongs in the application's client configuration, typically `app.config.ts`. The new Spartacus SSR generator already uses this configuration.

Keep `withNoHttpTransferCache()`: Spartacus uses its own state transfer mechanism. Enabling incremental hydration does not require changing that setting.

## Using Defer Blocks

A regular `@defer` trigger controls when a component loads and renders on the client. A hydration trigger lets Angular render the block's content on the server and delay its hydration on the client.

For example, this customer component renders on the server and hydrates when the user interacts with it:

~~~html
@defer (hydrate on interaction) {
  <app-customer-recommendations />
}
~~~

Replace `app-customer-recommendations` with your own component. Incremental hydration must be enabled for `hydrate on interaction` to work. Simply enabling the provider does not add defer blocks to your application.

Check that the block's content appears in server HTML and that the first interaction is replayed after hydration. Also test navigation away from the page before the block hydrates.

See the Angular guides for [incremental hydration](https://angular.dev/guide/incremental-hydration) and [deferred loading](https://angular.dev/guide/templates/defer).

## Prerendering

Prerendering runs without an incoming HTTP request, so Spartacus cannot derive the storefront origin from request headers. The following recipe uses the application builder and the server files created by the Spartacus SSR generator.

### Configure the Build

In `angular.json`, add a `prerender` configuration under `projects.my-storefront.architect.build.configurations`. Keep the existing build options and production configuration:

~~~json
{
  "prerender": {
    "outputPath": "dist/my-storefront-prerender",
    "prerender": {
      "discoverRoutes": false,
      "routesFile": "prerender-routes.txt"
    }
  }
}
~~~

Use the project's actual name and `targets` instead of `architect` if that is how the workspace defines its build. This overrides the generated `prerender: false` for the selected build configuration; it does not require `outputMode`.

### List the Routes

Create `prerender-routes.txt` in the workspace root, with one route per line:

~~~text
/
/search/camera
/cart
/store-finder
~~~

Use URLs that match the application's site-context configuration. For example, include `/electronics-spa/en/USD` if those parameters appear in its URLs. The cart route in this example renders the anonymous page, not a signed-in customer's cart.

### Configure Server Rendering Routes

In `src/app/app.config.server.ts`, configure prerender mode and keep the existing client config and server module providers:

~~~ts
import {
  ApplicationConfig,
  importProvidersFrom,
  mergeApplicationConfig,
} from '@angular/core';
import {
  provideServerRendering,
  RenderMode,
  ServerRoute,
  withRoutes,
} from '@angular/ssr';
import { appConfig } from './app.config';
import { AppServerModule } from './app.module.server';

const serverRoutes: ServerRoute[] = [
  { path: '**', renderMode: RenderMode.Prerender },
];

const serverConfig: ApplicationConfig = {
  providers: [
    provideServerRendering(withRoutes(serverRoutes)),
    importProvidersFrom(AppServerModule),
  ],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
~~~

This recipe uses a wildcard prerender rule and an explicit route file to select pages at build time. If your application already has server route rules, merge the public-page prerender rules into that configuration. Routes requiring request or user context must retain their appropriate server/client rendering mode.

### Build and Check the Output

Set `SERVER_REQUEST_ORIGIN` to the public storefront origin and build with both configurations:

~~~bash
SERVER_REQUEST_ORIGIN=https://store.example.com \
  npm exec -- ng build my-storefront --configuration=production,prerender
~~~

The Commerce backend must be reachable from the build environment. Check `dist/my-storefront-prerender/prerendered-routes.json` for the expected routes. The rendered pages are under `dist/my-storefront-prerender/browser/`, for example `search/camera/index.html`. Confirm they contain storefront content and hydration markers, not only an empty root element.

For SAP Commerce Cloud deployment, keep the `build:ssr` script required by the manifest and point it at your application's build target.

For rejected hosts, origin mismatches and fallback responses, see [SSR Symptoms]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/troubleshooting.md %}#ssr-symptoms).

## Deployment Validation

Use the server built for deployment when running the SSR checks in [Validating the Upgrade]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/validation.md %}). A development server does not exercise the same request handling or build output.
