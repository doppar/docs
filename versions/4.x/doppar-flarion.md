---
title: Flarion
description: Doppar flarion page
meta:
  - name: keywords
    content: flarion
---

## Flarion

Flarion provides a lightweight, stateless API authentication system for Doppar applications. It allows users to generate and manage multiple Personal Access Tokens (PATs) that can be used to authenticate requests from mobile applications, third-party clients, CLI tools, and other services that communicate with your API.

Each token is securely associated with a user and can be assigned specific abilities, allowing you to control exactly which operations the token is permitted to perform. Tokens can also have configurable expiration times, making it possible to implement fine-grained and time-limited access without relying on traditional cookies or session-based authentication.

Flarion is designed with security in mind throughout the token lifecycle. Tokens are generated using cryptographically secure random data, while an HMAC-SHA256 lookup hash is used for efficient token verification without storing the raw token in the database. The plain-text token is returned to the client only when it is created, allowing the client to store and use it for subsequent authenticated requests through the `Authorization: Bearer` header.

The authentication system also provides the tools needed to protect API routes, verify token abilities, revoke tokens, and manage token expiration. Its integration with Doppar's middleware and routing system makes it straightforward to apply authentication at the route, method, or controller level while keeping API authentication stateless and flexible.

## Security Analysis
When a token is issued, it’s never stored in plain text — only a secure lookup hash is saved. Incoming requests are verified via `HMAC` hashing algorithm and validated against defined abilities. Tokens can automatically expire, and each token’s permissions are strictly limited by its assigned scopes.

This approach offers simple, fast, and secure user authentication for APIs, CLI tools, or third-party integrations.

Doppar Flarion’s authentication system achieves enterprise-grade security, providing robust protection, auditable usage, and fine-grained access control for every token.
| Area                      | Status          | Description                                                                    |
| ------------------------- | --------------- | ------------------------------------------------------------------------------ |
| **Token generation**      | ✅ Secure        | Uses `random_bytes()` for cryptographically strong random data                 |
| **Token lookup**          | ✅ Secure        | Uses `HMAC-SHA256` with app key; prevents rainbow-table or brute-force lookups |
| **Token storage**         | ✅ Secure        | The actual token is never stored directly.                               |
| **Expiration**            | ✅ Configurable  | Tokens can automatically expire based on configuration                         |
| **Abilities**             | ✅ Scoped access | Fine-grained control using abilities array                                     |

## Installation
You may install Doppar Flarion via the `composer require` command:
```bash
composer require doppar/flarion
```

## Register Launcher
Next, register the Flarion launcher so that Doppar can initialize it properly. Open your `runtime/config/app.php` file and add the `FlarionLauncher` to the launchers array:
```php
'launchers' => [
    // Other launchers...
    \Doppar\Flarion\FlarionLauncher::class,
],
```
This step ensures that Doppar knows about Flarion and can load its functionality when the application boots.

## Publish Configuration
Now we need to publish the configuration files by running this pool command.
```bash
php pool vendor:publish --launcher="Doppar\Flarion\FlarionLauncher"
```

Now run migrate command to migrate `personal_access_token` table
```bash
php pool migrate
```

## Configure Token Actors

Flarion reads the models that may own tokens from the `actors` option in `runtime/config/flarion.php`. Each actor maps a name to an `Authable` model:

```php
'actors' => [
    'api' => [
        'model' => App\Models\User::class,
    ],
],

'default' => 'api',
```

Every configured model must extend `Phaseolies\Auth\Authable` and use the `Doppar\Flarion\Tokenable` trait. Flarion's personal access tokens remain stateless, so no session key is needed. The `default` actor is used when several actors share one model, or when a token is created without naming an actor.

## API Token Authentication
Flarion allows you to issue API tokens / personal access tokens that may be used to authenticate API requests to your application. When making requests using API tokens, the token should be included in the Authorization header as a `Bearer token`.

To begin issuing tokens for users, your User model should use the `Doppar\Flarion\Tokenable` trait:
```php
<?php

namespace App\Models;

use Phaseolies\Auth\Authable;
use Doppar\Flarion\Tokenable;

class User extends Authable
{
    use Tokenable;
}
```
To issue a token, you may use the createToken method. The `createToken` method returns a `Doppar\Flarion\NewAccessToken` instance.
```php
use Phaseolies\Support\Router\Attributes\Route;

class LoginController extends Controller
{
    #[Route(uri: 'create/token', name: 'login.api', methods: ['POST'])]
    public function createToken()
    {
        $token = $user->createToken('myToken');

        return ['token' => $token->plainTextToken];
    }
}
```

You may access all of the user's tokens using the tokens Entity relationship provided by the `Doppar\Flarion\Tokenable` trait:
```php
foreach ($user->tokens as $token) {
    // ...
}
```

## Token Prefix

Set a prefix to make your tokens easy to recognize, for example by secret scanners that look for leaked credentials:

```toml
FLARION_TOKEN_PREFIX = "doppar_"
```

The prefix is part of every new token, such as `doppar_4f1c...`. Tokens issued before you set or change the prefix keep working.

## Token Sources

By default Flarion reads the token only from the `Authorization: Bearer` header. Use the `token_sources` option in `runtime/config/flarion.php` to accept it from other places. Sources are checked in the order listed, and the first token found is used:

```php
'token_sources' => ['header', 'input', 'cookie'],
```

| Source | Reads | Notes |
| ------ | ----- | ----- |
| `header` | `Authorization: Bearer <token>` | Recommended. Enabled by default. |
| `input` | `api_token` in the request body or query string | For clients that cannot set headers, such as `EventSource` or WebSocket handshakes. Prefer the body: query strings leak into server logs, browser history and `Referer` headers. |
| `cookie` | `api_token` cookie | Browsers send cookies automatically, so add your own CSRF protection to state-changing routes. |

## Multiple Token Actors

An application often has more than one kind of API client, such as customers and administrators. Declare each one as an actor in `runtime/config/flarion.php`:

```php
'actors' => [
    'api' => [
        'model' => App\Models\User::class,
    ],
    'admin' => [
        'model' => App\Models\Admin::class,
    ],
],
```

Add the `Tokenable` trait to each model, then create tokens as usual. Flarion records which actor a token belongs to:

```php
$user->createToken('mobile');       // issued for the "api" actor
$admin->createToken('dashboard');   // issued for the "admin" actor
```

A token only authenticates as the actor it was issued for. An `admin` with id `5` and a `user` with id `5` never share tokens, and `$admin->tokens` only returns tokens issued to that admin.

When two actors share one model, the `default` actor is used. To choose another, override `tokenActor` on the model:

```php
class Customer extends Authable
{
    use Tokenable;

    public function tokenActor(): string
    {
        return 'storefront';
    }
}
```

Creating a token for a model that has no configured actor throws an `InvalidArgumentException`. Tokens whose actor is later removed from the configuration, or whose owner has been deleted, stop authenticating and receive a `401` response.

### Restricting Routes to an Actor

By default `auth-api` accepts a valid token from any configured actor. Pass one or more `actor=` parameters to restrict a route:

```php
Route::get('orders', [OrderController::class, 'index'])
    ->middleware('auth-api:actor=admin');

// Allow either actor
Route::get('profile', [ProfileController::class, 'show'])
    ->middleware('auth-api:actor=api,actor=admin');
```

Actor restrictions can be combined with an ability. A token from another actor receives a `403` response:

```php
Route::post('orders', [OrderController::class, 'store'])
    ->middleware('auth-api:actor=admin,orders:write');
```

> The `#[Middleware(AuthenticateApi::class)]` attribute does not accept parameters. To restrict by actor, use the `auth-api` alias in `middleware: [...]` on `#[Route]`, or on a facade route.

Inside a request, `$request->user()` returns the model that owns the token. To find out which actor it belongs to, call `tokenActor()` on that model, or `currentAccessToken()->actor`.

## Rotate Tokens

Use `rotateToken` to replace an existing token while preserving its name, abilities, and expiration time. The old token is deleted after the replacement is created, so it can no longer authenticate requests:

```php
$oldToken = $user->tokens()->where('id', $tokenId)->first();

$newToken = $user->rotateToken($oldToken);

return ['token' => $newToken->plainTextToken];
```

The token must belong to the user and be issued for the same actor. Flarion throws an `InvalidArgumentException` when a token owned by another user is supplied. The method accepts a `Doppar\Flarion\PersonalAccessToken` instance, such as the result of `tokens()` or `currentAccessToken()`.

## Token Abilities
Flarion allows you to assign "abilities" to tokens. Abilities serve a similar purpose as OAuth's "scopes". You may pass an array of string `abilities` as the third argument to the `createToken` method:
```php
$user->createToken('token-name', null, ['post-update'])->plainTextToken;
```
When handling an incoming request authenticated by Flarion, you may determine if the token has a given ability using the middleware and tokenCan method:
```php
#[Route(uri: 'token_scope', middleware: ['auth-api:post-update'])]
public function update()
{
    if ($request->user()->tokenCan('post-update')) {
        // ...
    }
}
```
Or if you are working with `Facades` based routing, then you can do it as follows:
```php
Route::post('token_scope', [PostController::class, 'update'])
    ->middleware('auth-api:post-update');
```

Or you can did the same job like
```php
if ($request->user()->tokenCan('post-update')) {
    // ...
}
```

## Check Multiple Abilities
You can also check for multiple abilities by joining them with an ampersand (&). The token must have all listed abilities to pass the check:
```php
Route::post('token_scope', [PostController::class, 'update'])
    ->middleware('auth-api:post-update&post-another');
```
Each ability must exactly match one of the abilities assigned to the token. If any of the specified abilities are missing from the token, the request will be rejected with a `unauthorized` response.

## Protecting Routes
To ensure that all incoming API requests are authenticated, you should apply the Flarion authentication guard to any protected routes in your application — typically inside your `runtime/routes/api.php` file.

Flarion handles stateless authentication using API tokens, so every request must include a valid token in the Authorization header. This makes it perfect for mobile apps, external clients, or any token-driven access. Your own single page application can use the session instead, see [SPA Authentication](#spa-authentication).

First register the flarion middleware inside your `App\Http\Kernel.php` file inside `api` array.
```php
public array $routeMiddleware = [
    'api' => [
        'auth-api' => \Doppar\Flarion\Http\Middleware\AuthenticateApi::class,
    ]
];
```

Now you can use `auth-api` middleware to protect your route.
```php
use Phaseolies\Http\Request;

#[Route(uri: 'store/product', middleware: ['auth-api'])]
public function store(Request $request)
{
    // Protected route
}
```

You can directly add `auth-api` middleware to your route in the following way. This approach provides a cleaner and more declarative way to assign middleware.

Example of method-level middleware
```php
<?php

namespace App\Http\Controllers\API;

use Phaseolies\Middleware\Attributes\Middleware;
use Phaseolies\Http\Request;
use Doppar\Flarion\Http\Middleware\AuthenticateApi;
use App\Http\Controllers\Controller;

class UserController extends Controller
{
    #[Middleware(AuthenticateApi::class)]
    public function getUser(Request $request)
    {

    }
}
```

Doppar supports attribute-based routing, allowing you to define routes directly above your controller methods for cleaner, more expressive code.
```php
use Phaseolies\Support\Router\Attributes\Route;

#[Route(uri: 'api/user', middleware:['auth-api'])]
public function getUser(Request $request)
{
   return $request->user();
}
```
This approach eliminates the need for traditional route files and keeps your route definitions close to their logic, improving readability and maintainability by using one line of code.

You can also apply middleware globally to all methods within a controller by placing the `#[Middleware(...)]` attribute above the class declaration:

Example of class-level middleware
```php
<?php

namespace App\Http\Controllers\API;

use Phaseolies\Middleware\Attributes\Middleware;
use Phaseolies\Http\Request;
use Doppar\Flarion\Http\Middleware\AuthenticateApi;
use App\Http\Controllers\Controller;

#[Middleware(AuthenticateApi::class)]
class UserController extends Controller
{
   //
}
```

## SPA Authentication
A single page application that you own does not need API tokens. Flarion can authenticate it with Doppar's session cookie, so there is no token to store in the browser, and state-changing requests are protected against CSRF. Mobile apps and third-party clients keep using tokens on the same routes.

A request is authenticated by the session only when all of this is true:

- It comes from a trusted domain, according to its `Origin` header, or its `Referer` header when there is no `Origin`
- It passes [CSRF verification](/versions/4.x/csrf-protection)
- It does not send a token. A request that sends one is authenticated by that token alone, and an invalid token is rejected even if a session exists

> **Note:** The frontend and the API must share a registrable domain, such as `app.example.com` and `api.example.com`, so that the browser sends the cookies. Doppar does not send CORS headers itself. If they are on different origins, configure CORS with credentials in your web server, or serve both through one origin. A development server such as Vite can proxy `/api` and `/flarion`.

### Register the Stateful Middleware
Add `EnsureFrontendRequestsAreStateful` to the `api` group in `App\Http\Gateway`. The last middleware of a group runs first, so keep it at the end of the list:

```php
public $middlewareGroups = [
    'web' => [
        \Phaseolies\Middleware\CsrfTokenMiddleware::class,
    ],
    'api' => [
        \Doppar\Flarion\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
    ],
];
```

Keep `api/*` in the `stateless` option of `runtime/config/session.php`. The middleware turns the session on only for requests of your frontend, and every other API request stays stateless.

### Configure Trusted Domains
The domain that serves the API is always trusted. List any other domain of your frontend in `env.toml`, separated by commas. Include the port when it is not the default one, and use `*` as a wildcard:

```toml
FLARION_STATEFUL_DOMAINS = "localhost:5173,*.example.com"
```

If the frontend and the API are on different subdomains, share the cookies between them as well:

```toml
SESSION_DOMAIN = ".example.com"
```

These options are in `runtime/config/flarion.php`:

| Option | Default | Description |
| ------ | ------- | ----------- |
| `stateful` | `FLARION_STATEFUL_DOMAINS` | Domains whose requests may use the session |
| `session_actors` | `['web']` | Actors of `runtime/config/auth.php` whose session is accepted, tried in order. Their model must also be listed in `actors` and use the `Tokenable` trait |
| `csrf_cookie_uri` | `/flarion/csrf-cookie` | Route that sends the `XSRF-TOKEN` cookie. Set it to `null` to leave it out |

### Sign In
Use the `Auth` facade in an API route, as you would on a web page:

```php
Route::post('login', [SpaLoginController::class, 'login']);
Route::post('logout', [SpaLoginController::class, 'logout'])->middleware('auth-api');
```

```php
use Phaseolies\Http\Request;
use Phaseolies\Support\Facades\Auth;

class SpaLoginController extends Controller
{
    public function login(Request $request)
    {
        $credentials = ['email' => $request->email, 'password' => $request->password];

        if (!Auth::try($credentials)) {
            return response()->json(['message' => 'Invalid credentials.'], 422);
        }

        return response()->json(['two_factor' => !Auth::check()]);
    }

    public function logout()
    {
        Auth::logout();

        return response()->noContent();
    }
}
```

On the frontend, request the CSRF cookie once before signing in. Axios then sends it back in the `X-XSRF-TOKEN` header:

```js
axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;

await axios.get('/flarion/csrf-cookie');
await axios.post('/api/login', { email, password });

const { data } = await axios.get('/api/user');
```

A request with a missing or expired CSRF token gets a `419` response. Request the cookie again and retry.

> **Note:** A catch-all route in `runtime/routes/web.php`, such as `Route::get('*', ...)`, is matched before the routes of packages. Register the CSRF route above it: `Route::get('/flarion/csrf-cookie', [\Doppar\Flarion\Http\Controllers\CsrfCookieController::class, 'show'])`.

### Protect Routes
Protect routes with the same `auth-api` middleware as before. It accepts both tokens and the session:

```php
Route::get('user', [UserController::class, 'show'])->middleware('auth-api');
```

For a user authenticated by the session:

- `tokenCan()` returns `true` for every ability, and `auth-api:post-update` lets the request through. Check what the user may do with your own authorization rules
- `currentAccessToken()` returns `null`
- `auth-api:actor=admin` is still enforced, using the actor whose model matches the user

### Two-Factor Authentication
When a user with two-factor authentication signs in from the SPA, `Auth::try()` returns `true`, but the user stays signed out until the challenge is complete. Verify the code in another API route with `Auth::verifyTwoFactorCode()`, then call `Auth::completeTwoFactorLogin()`. See [Two Factor Authentication](/versions/4.x/authentication#two-factor-authentication).

## Revoking Tokens
You may "revoke" tokens by deleting them from your database using the tokens relationship that is provided by the `Doppar\Flarion\Tokenable` trait:

Revoke all tokens
```php
$request->user()->tokens()->delete();
```

Revoke the token that was used to authenticate the current request
```php
$request->user()->currentAccessToken()?->delete();
```

It is `null` when the request was authenticated by a [session](#spa-authentication).

Revoke a specific token
```php
$request->user()->tokens()->where('id', $tokenId)->delete();
```

## Token Expiration
By default, Flarion tokens never expire and may only be invalidated by revoking the token. However, if you would like to configure an expiration time for your application's API tokens, you may do so via the expiration configuration option defined in your application's `runtime/config/flarion` configuration file. This configuration option defines the number of minutes until an issued token will be considered expired:
```php
'expiration' => 5,
```
This means all tokens will expire 5 minutes after creation unless otherwise specified.

If you would like to specify the expiration time of each token independently, you may do so by providing the expiration time as the second argument to the `createToken` method. You can override the global setting when generating a token:

```php
$user->createToken('token-name',  now()->addMinutes(5))->plainTextToken;
```
In this example, the token will expire 5 minutes from the current time, regardless of the global config.