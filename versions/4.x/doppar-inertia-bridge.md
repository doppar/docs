---
title: Inertia Bridge
description: Build single-page React, Vue and Svelte apps on Doppar routing and controllers with Inertia.js, including server-side rendering.
meta:
  - name: keywords
    content: inertia inertiajs spa ssr react vue svelte doppar framework
---

## Inertia Bridge

[Inertia.js](https://inertiajs.com) lets you build a single-page React, Vue or Svelte app while keeping routing, controllers, validation and authorization on the server. There is no client-side router and no API to build. A controller returns a page component and its props instead of an Odo view, and Inertia swaps pages in the browser without full reloads.

The Doppar Inertia Bridge is the server-side adapter for Inertia 3. It implements the full protocol: partial reloads, deferred, optional, merge and once props, validation errors, flash data, asset versioning, history encryption and server-side rendering (SSR).

## Installation

Run the frontend installer, choose React, Vue or Svelte, and answer `yes` when it asks whether you want to use Inertia. It then asks whether you want server-side rendering:

```bash
php pool frontend:install
```

The same questions are asked when you create a project with `composer create-project`, so a new application can start with Inertia without any manual step. With Inertia enabled, the installer:

- Installs this package with `composer require doppar/inertia-bridge` when it is not installed yet
- Registers `Doppar\InertiaBridge\InertiaLauncher` in the `launchers` array of `runtime/config/app.php`
- Generates `src/Http/Middleware/HandleInertiaRequests.php` and adds it to the `web` middleware group in `src/Http/Gateway.php`
- Adds the Inertia adapter and the `@inertiajs/vite` plugin to `package.json`
- Writes an entry file that boots `createInertiaApp` and resolves pages from `templates/client/js/Pages`
- Writes the root view `templates/views/app.odo.php`
- Turns the welcome page into the `Pages/Welcome` component rendered by `WelcomeController`
- Adds `INERTIA_SSR = false` to `env.toml` when you do not choose server-side rendering

If the package cannot be installed, for example without network access, the installer sets up the frontend without Inertia and tells you how to add it later.

`php pool frontend:uninstall` reverts all of it: it restores `app.php`, `Gateway.php`, `WelcomeController.php` and `env.toml` to their previous contents and runs `composer remove doppar/inertia-bridge` when the installer was the one that added the package.

Edits you make to those files after installing are kept: uninstall removes only the lines the installer added. If you changed one of those lines, uninstall leaves the file as it is, tells you where its original copy is saved, and keeps `doppar/inertia-bridge` installed until you remove the Inertia references yourself.

> **Note:** If the installer cannot patch one of these files, for example because you changed it heavily, it prints the step for you to do by hand.

### Manual setup

To add Inertia to an existing frontend without the installer, install the package:

```bash
composer require doppar/inertia-bridge
```

Register the launcher in `runtime/config/app.php`:

```php
'launchers' => [
    Doppar\InertiaBridge\InertiaLauncher::class,
],
```

Generate the middleware:

```bash
php pool inertia:middleware
```

Add it to the `web` group in `src/Http/Gateway.php`:

```php
protected array $middlewareGroups = [
    'web' => [
        // ...
        \App\Http\Middleware\HandleInertiaRequests::class,
    ],
];
```

Then create the [root view](#root-view), and in your entry file create the app with the adapter for your framework:

```js
import { createInertiaApp } from '@inertiajs/react';

createInertiaApp({
    pages: './Pages',
});
```

Add the `inertia()` plugin from `@inertiajs/vite` to `vite.config.js`, before Doppar's hot file plugin. It turns `pages: './Pages'` into lazy-loaded imports:

```js
import inertia from '@inertiajs/vite';

plugins: [
    react(),
    inertia({ ssr: false }),
    dopparHotFile(),
],
```

To change the defaults, publish the configuration file to `runtime/config/inertia.php`:

```bash
php pool vendor:publish --launcher="Doppar\InertiaBridge\InertiaLauncher"
```

## Root View

The first visit to your app is a full page load. Doppar renders the root view, which loads your assets and boots the page. Later visits only exchange JSON. The view is `app` by default and must output two directives: `#inertiaHead` in the `<head>` and `#inertia` in the `<body>`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="csrf-token" content="[[ csrf_token() ]]">
    <title inertia>[[ config('app.name') ]]</title>
    #vite('templates/client/js/main.jsx')
    #inertiaHead
</head>
<body>
    #inertia
</body>
</html>
```

`#inertia` outputs the page data in a `<script type="application/json">` tag followed by the element the app mounts on. When the page was server-side rendered, it outputs the rendered markup instead, and `#inertiaHead` outputs the head tags rendered with it. Pass an id to mount on another element:

```html
#inertia('admin')
```

To use another view, change `root_view` in the configuration, or call `setRootView` in your middleware:

```php
Inertia::setRootView('admin');
```

The props of the page are available to the root view as `$page['props']`, and you may pass extra view data as the third argument of `render`.

## Rendering Pages

Return `Inertia::render` from a controller, with the name of a component in `templates/client/js/Pages` and its props:

```php
use Doppar\InertiaBridge\Facades\Inertia;
use Phaseolies\Http\Response;
use Phaseolies\Support\Router\Attributes\Route;

class UserController extends Controller
{
    #[Route(uri: '/users', name: 'users.index')]
    public function index(): Response
    {
        return Inertia::render('Users/Index', [
            'users' => User::all(),
        ]);
    }
}
```

The `inertia` helper does the same:

```php
return inertia('Users/Index', ['users' => User::all()]);
```

The component receives the props as its own:

```jsx
export default function Index({ users }) {
    return users.map((user) => <p key={user.id}>{user.name}</p>);
}
```

Props are encoded the same way as a [JSON response](/versions/4.x/responses), so models, collections and paginators can be passed as they are. Only pass the data the page needs: everything in the props is visible in the page source.

### Props

A prop may be a plain value or a closure. A closure is only called when the prop is sent, and its dependencies are injected from the container. Keys with dots are expanded into nested props:

```php
return Inertia::render('Users/Show', [
    'user' => fn() => $user,
    'auth.user' => fn(Request $request) => $request->user(),
    'auth.permissions' => $permissions,
]);
```

The bridge also provides these prop types:

| Prop | Behaviour |
| --- | --- |
| `Inertia::optional(fn)` | Never sent on a visit. Only resolved when a partial reload asks for it. |
| `Inertia::defer(fn, $group)` | Left out of the first response. The client fetches it right after the page renders. Props in the same group are fetched together. |
| `Inertia::always($value)` | Always sent, even when a partial reload did not ask for it. |
| `Inertia::merge($value)` | Appended to the value the client already holds, instead of replacing it. |
| `Inertia::deepMerge($value)` | Merged into the client value recursively. |
| `Inertia::once(fn)` | Sent once. The client keeps it and is not sent it again on later visits. |

```php
return Inertia::render('Dashboard', [
    'stats' => Inertia::defer(fn() => Stats::summary()),
    'chart' => Inertia::defer(fn() => Stats::chart(), 'charts'),
    'activity' => Inertia::optional(fn() => Activity::latest()->get()),
]);
```

Merge props are useful for infinite scrolling. `matchOn` replaces items with the same key instead of appending duplicates, and `prepend` adds to the start. Pass a path to merge a nested array, such as the `data` of a paginator:

```php
'posts' => Inertia::merge(fn() => Post::paginate())->append('data', matchOn: 'id'),
'messages' => Inertia::merge($messages)->prepend(),
```

A client can ask to reset a merge prop, so the next response replaces it, with `router.reload({ reset: ['posts'] })`. Deferred and optional props can merge as well:

```php
'comments' => Inertia::defer(fn() => $post->comments)->merge(),
```

Once props suit data that rarely changes, such as a list of countries. The client stores them under their prop name, or under the key given to `as`, so pages that use the same key share them. `until` expires the stored copy and `fresh` forces the prop to be sent again:

```php
'countries' => Inertia::once(fn() => Country::all())->as('countries')->until(3600),
'plans' => Inertia::once(fn() => Plan::all())->fresh($plansChanged),
```

Merge, deferred and optional props can be made once props too, with `->once()`.

### Partial reloads

A client can reload only some props of the current page:

```js
router.reload({ only: ['users'] });
router.reload({ except: ['stats'] });
```

Only the requested props are resolved, so wrap expensive props in a closure. Nested props can be requested with dots, such as `only: ['auth.user']`. Props created with `Inertia::always` are sent with every partial reload.

## Shared Data

The `share` method of the generated middleware returns the props sent with every page:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth.user' => fn() => $request->user(),
        'app.name' => config('app.name'),
    ];
}
```

`parent::share` shares the validation `errors`, so keep it. You can also share data from anywhere during the request:

```php
Inertia::share('notifications', fn() => auth()->user()?->unreadNotifications);
```

The client receives shared props as regular props, and can read them on any page with `usePage().props`.

## Validation

Validate as usual. When validation fails, Doppar redirects back and the middleware sends the errors to the page as the `errors` prop. With `useForm`, they are available as `form.errors`:

```php
#[Route(uri: '/users', methods: ['POST'])]
public function store(Request $request): Response
{
    $request->sanitize([
        'name' => 'required|min:3',
        'email' => 'required|email',
    ]);

    User::create($request->only(['name', 'email']));

    return redirect('/users');
}
```

```jsx
const form = useForm({ name: '', email: '' });

<form onSubmit={(e) => { e.preventDefault(); form.post('/users'); }}>
    <input value={form.data.name} onChange={(e) => form.setData('name', e.target.value)} />
    {form.errors.name && <p>{form.errors.name}</p>}
</form>
```

Inertia requests are not treated as JSON requests by Doppar. A failed validation redirects back, and an error page such as a `404` is rendered as HTML, which Inertia shows in a modal during development. Each field has its first message. To send every message as a list, set `$withAllErrors` in your middleware:

```php
protected bool $withAllErrors = true;
```

When a page has several forms, give each one an error bag so their errors stay apart:

```js
form.post('/users', { errorBag: 'createUser' });
```

The errors are then sent as `errors.createUser.name`.

## Flash Data

Values flashed with `Inertia::flash` are sent to the next rendered page in its `flash` data, outside of its props, so they do not reappear when the user goes back in history:

```php
Inertia::flash('toast', 'User created.');

return redirect('/users');
```

```jsx
const { flash } = usePage();

flash.toast && <Toast message={flash.toast} />;
```

Regular [session flash messages](/versions/4.x/flash-message) work too. Pass them as props, or share them from your middleware.

## Redirects

Return a redirect as you would anywhere in Doppar. After a `PUT`, `PATCH` or `DELETE` request, the middleware changes a `302` redirect to `303`, so the browser follows it with a `GET`.

Use `Inertia::location` to send the browser to a page outside of Inertia, such as another site or a route that downloads a file. It does a full page visit:

```php
return Inertia::location('https://checkout.example.com/session/123');
```

A redirect to a URL with a fragment, such as `/docs#install`, is also followed as a full visit, so the browser keeps the fragment. To keep the current fragment across a redirect, call `Inertia::preserveFragment()` before redirecting.

## Asset Versioning

When you deploy new assets, clients with the page still open run the old ones. The middleware compares the version the client sends with the current one, and when they differ it makes the client reload the page in full. By default the version is a hash of the Vite manifest in `public/build`. Override `version` in your middleware to use something else:

```php
public function version(Request $request): ?string
{
    return config('app.version');
}
```

## History Encryption

Inertia keeps each page's props in the browser history, so the back button works without a request. To keep sensitive pages from being read from history after logout, enable encryption for every page in the configuration, or for a single request:

```php
Inertia::encryptHistory();
```

Then clear the history when the user logs out:

```php
Inertia::clearHistory();

return redirect('/login');
```

History encryption uses the browser's `crypto.subtle` API, which is only available over HTTPS.

## CSRF Protection

Nothing to set up. The [CSRF middleware](/versions/4.x/csrf-protection) sends the token in the `XSRF-TOKEN` cookie, and Inertia sends it back in the `X-XSRF-TOKEN` header, which Doppar accepts. The cookie is sent once a token exists. The root view creates it with its `csrf-token` meta tag.

## Server-Side Rendering

With SSR, the first visit to a page is rendered to HTML on the server, so the page shows before the JavaScript loads and search engines see its content. The browser then takes over (hydrates) the page as usual.

Answer `yes` to server-side rendering in `php pool frontend:install`, or set it up yourself. Set the `ssr` option of the Vite plugin to your entry file, which renders on both sides:

```js
inertia({ ssr: 'templates/client/js/main.jsx' }),
```

Then build the SSR bundle along with the client assets:

```json
"build": "vite build && vite build --ssr --outDir storage/framework/ssr"
```

### Development

There is nothing to start. While `npm run dev` runs, pages are rendered by the Vite dev server, and component changes apply on reload.

### Production

Build the assets and the bundle, then start the SSR server with Node:

```bash
npm run build
php pool inertia:start-ssr
```

The server listens on `127.0.0.1:13714` by default. It stops when the command stops, so run it under a process monitor such as Supervisor:

```ini
[program:inertia-ssr]
command=php /var/www/app/pool inertia:start-ssr
directory=/var/www/app
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/app/storage/logs/ssr.log
stopwaitsecs=10
```

Restart it after each deploy, so it loads the new bundle:

```bash
php pool inertia:stop-ssr
```

Supervisor starts it again. Check whether it runs with:

```bash
php pool inertia:check-ssr
```

To run the bundle with another runtime, such as Bun, pass `--runtime=bun` or set `INERTIA_SSR_RUNTIME`.

### Failures

SSR never takes a page down. If the SSR server is not running or a component fails to render, the page is served with client-side rendering, and the failure is logged: a warning when the server is unreachable, an error with the component and the message when a render fails.

SSR is only attempted while the bundle exists, so an app that never built one makes no request to the SSR server. When the SSR server runs on another host, set `INERTIA_SSR_URL` and set `bundle` to `null` in the configuration. Set `INERTIA_SSR = false` in `env.toml` to turn SSR off. The installer does this for you when you do not choose SSR, because the Vite dev server only renders pages when the `inertia()` plugin has an SSR entry.

Components that render on the server cannot use `window` or `document` while rendering. Access them in effects, or in `onMounted` and `onMount` hooks.

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `root_view` | `app` | The Odo view rendered on full page visits |
| `ssr.enabled` | `INERTIA_SSR`, `true` | Render pages on the server |
| `ssr.url` | `INERTIA_SSR_URL`, `http://127.0.0.1:13714` | The SSR server address |
| `ssr.bundle` | `storage/framework/ssr/main.js` | The SSR bundle. SSR is attempted while it exists. `null` always attempts it |
| `ssr.runtime` | `INERTIA_SSR_RUNTIME`, `node` | The runtime `inertia:start-ssr` runs the bundle with |
| `ssr.timeout` | `5` | Seconds to wait for a render before falling back to the client |
| `history.encrypt` | `INERTIA_ENCRYPT_HISTORY`, `false` | Encrypt the history state of every page |

## Commands

| Command | Description |
| --- | --- |
| `php pool inertia:middleware` | Create the Inertia middleware. Pass a name to use another class name |
| `php pool inertia:start-ssr` | Start the SSR server |
| `php pool inertia:stop-ssr` | Stop the SSR server |
| `php pool inertia:check-ssr` | Check whether the SSR server is running |
