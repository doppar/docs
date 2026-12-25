---
title: Upgrade Guide
description: A step-by-step guide for upgrading a Doppar 3.x application to Doppar 4.x
meta:
  - name: keywords
    content: upgrade guide, doppar 4.x, migration, launchers, breaking changes
---

  - [Upgrade Guide](#upgrade-guide)
  - [Estimated Upgrade Time](#estimated-upgrade-time)
  - [PHP 8.5 Required](#php-85-required)
  - [Application Skeleton Moved](#application-skeleton-moved)
  - [Service Providers Became Launchers](#service-providers-became-launchers)
  - [Path Helpers Renamed](#path-helpers-renamed)
  - [Attribute Imports Moved](#attribute-imports-moved)
  - [`#[CastToDate]` Was Removed](#casttodate-was-removed)
  - [HTTP Kernel Renamed to Gateway](#http-kernel-renamed-to-gateway)
  - [`vendor:publish` Flag Renamed](#vendorpublish-flag-renamed)
  - [Environment File Converted to TOML](#environment-file-converted-to-toml)
  - [Mail Transport Switched to Symfony Mailer](#mail-transport-switched-to-symfony-mailer)
  - [Checklist](#checklist)
  - [Upgrading Within 4.9: Request and Response Changes](#upgrading-within-49-request-and-response-changes)
  - [Upgrading Within 4.9: Query Builder Input Validation](#upgrading-within-49-query-builder-input-validation)
  - [Upgrading to 4.10: Database Facade](#upgrading-to-410-database-facade)
  - [Upgrading to 4.11: Error Handling Moved to Faultline](#upgrading-to-411-error-handling-moved-to-faultline)
  - [Upgrading Within 4.11: Uploads, Validation and Cookies](#upgrading-within-411-uploads-validation-and-cookies)
  - [Upgrading to 4.12: Foyer and Package Discovery](#upgrading-to-412-foyer-and-package-discovery)
  - [Upgrading to 4.13: Query Builders](#upgrading-to-413-query-builders)
  - [Upgrading to Queue 4.3: Monitoring Tables](#upgrading-to-queue-43-monitoring-tables)

## Upgrade Guide

This page is a focused, task-oriented walkthrough for moving an existing Doppar 3.x application to 4.x. It pulls the breaking changes out of the [4.x release notes](/versions/4.x/releases) and orders them the way you'll actually touch them in a real codebase — runtime first, then structure, then call sites.

Most of what's below is mechanical: a rename, a move, or a namespace swap that doesn't change how your application *behaves*, only where things live and what they're called. The one exception is the `.env` → `env.toml` switch — that one does change behavior, since environment values go from being untyped strings to real booleans, integers, and floats.

## Estimated Upgrade Time

**~30 minutes**, depending on how many providers, attribute imports, and custom mail drivers your project has. Budget more time if you have third-party packages that publish assets or config, since those need their own 4.x-compatible release.

## PHP 8.5 Required

Nothing else on this page matters until your runtime is on **PHP 8.5+**. Doppar 4.x has no compatibility shim for 8.3 or 8.4.

```bash
php -v
# PHP 8.5.0 (cli) or newer
```

Upgrade PHP first, in isolation, and confirm your existing 3.x app still boots before you touch any application code.

## Application Skeleton Moved

The project root was reorganized so that application code, views, and database resources each get their own top-level directory instead of sharing `app/` and `resources/`.

| Move | From | To |
| --- | --- | --- |
| Application source | `app/` | `src/` |
| Providers | `app/Providers/` | `src/Launchers/` |
| Views & language files | `resources/` | `templates/` |
| Migrations & seeders | `database/` | `schema/` (and `seeds/` → `seeders/`) |
| Config | `config/` | `runtime/config/` |
| Routes | `routes/` | `runtime/routes/` |
| Bootstrapping | `bootstrap/` | `runtime/app.php` |

Do this move as its own commit, before renaming anything inside the moved files — a pure `git mv` pass is easy to review, a combined move-and-rewrite is not. See [Directory Structure](/versions/4.x/directory-structure) for what belongs where.

## Service Providers Became Launchers

`Phaseolies\Providers\ServiceProvider` no longer exists. Every provider becomes a **launcher**, and `boot()` becomes `launch()`:

```php
// 3.x — src/Providers/AppServiceProvider.php (before the move)
namespace App\Providers;

use Phaseolies\Providers\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void { /* ... */ }
    public function boot(): void { /* ... */ }
}
```

```php
// 4.x — src/Launchers/AppLauncher.php
namespace App\Launchers;

use Phaseolies\Launchers\ServiceLauncher;

class AppLauncher extends ServiceLauncher
{
    public function register(): void { /* ... */ }
    public function launch(): void { /* ... */ }
}
```

`register()` keeps doing exactly what it did before — container bindings only. `launch()` is where everything that depended on other services being ready now goes (routes, views, migrations, translations, console commands). Update the `launchers` array in `runtime/config/app.php` to point at the renamed classes once you're done.

If a provider only registers bindings and never touched `boot()`, look at whether it qualifies as a **ghostable launcher** — see [Launchers](/versions/4.x/launchers) for the lazy-registration contract.

## Path Helpers Renamed

Two globals were renamed to match the new directory names. There's no deprecated alias — a leftover call to either old name throws a fatal error under 4.x.

| 3.x | 4.x |
| --- | --- |
| `resource_path()` | `template_path()` |
| `database_path()` | `schema_path()` |

Grep your codebase for both before you consider this step done:

```bash
grep -rn "resource_path(\|database_path(" src/
```

## Attribute Imports Moved

Every attribute Doppar ships used to live under one flat namespace. In 4.x each attribute sits next to the subsystem it belongs to — same name, same behavior, different `use` line.

| Attribute | 3.x import | 4.x import |
| --- | --- | --- |
| `#[Bind]` | `Phaseolies\Utilities\Attributes\Bind` | `Phaseolies\DI\Attributes\Bind` |
| `#[Resolver]` | `Phaseolies\Utilities\Attributes\Resolver` | `Phaseolies\DI\Attributes\Resolver` |
| `#[Transaction]` | `Phaseolies\Utilities\Attributes\Transaction` | `Phaseolies\Database\Attributes\Transaction` |
| `#[Model]` | `Phaseolies\Utilities\Attributes\Model` | `Phaseolies\Database\Entity\Attributes\Model` |
| `#[BindPayload]` | `Phaseolies\Utilities\Attributes\BindPayload` | `Phaseolies\Http\Requests\Attributes\BindPayload` |
| `#[Middleware]` | `Phaseolies\Utilities\Attributes\Middleware` | `Phaseolies\Middleware\Attributes\Middleware` |
| `#[Route]` | `Phaseolies\Utilities\Attributes\Route` | `Phaseolies\Support\Router\Attributes\Route` |
| `#[Mapper]` | `Phaseolies\Utilities\Attributes\Mapper` | `Phaseolies\Support\Router\Attributes\Mapper` |
| `#[Throttle]` | `Phaseolies\Utilities\Attributes\Throttle` | `Phaseolies\Support\Router\Attributes\Throttle` |

This only touches the `use` statement at the top of each file — the attribute itself is unchanged, so a find-and-replace across your controllers, models, and middleware is sufficient.

## `#[CastToDate]` Was Removed

`Phaseolies\Utilities\Attributes\CastToDate` has no 4.x replacement — it wasn't moved, it was dropped. If a 3.x model used it to format `$timeStamps` as a date instead of a datetime, remove both the import and the attribute from that model before upgrading; there's nothing to swap it for.

## HTTP Kernel Renamed to Gateway

`App\Http\Kernel` is now `App\Http\Gateway`, and it must implement `Phaseolies\Http\Contracts\GatewayInterface`. This isn't just a rename — `Router` no longer extends class directly. It depends on the interface and resolves `Gateway` through the container, so the framework never references application code by name.

```php
// 3.x — src/Http/Kernel.php
namespace App\Http;

use Phaseolies\Middleware\Middleware;

class Kernel extends Middleware
{
    public array $middleware = [/* ... */];
    public $middlewareGroups = [/* ... */];
    public array $routeMiddleware = [/* ... */];
}
```

```php
// 4.x — src/Http/Gateway.php
namespace App\Http;

use Phaseolies\Middleware\Middleware;
use Phaseolies\Http\Contracts\GatewayInterface;

class Gateway extends Middleware implements GatewayInterface
{
    public array $middleware = [/* ... */];
    public $middlewareGroups = [/* ... */];
    public array $routeMiddleware = [/* ... */];

    public function getGlobalMiddleware(): array
    {
        return $this->middleware;
    }

    public function getMiddlewareGroups(): array
    {
        return $this->middlewareGroups;
    }

    public function getRouteMiddleware(): array
    {
        return $this->routeMiddleware;
    }
}
```

Rename the file and class, add the `implements GatewayInterface` clause, and add the three getter methods — your existing `$middleware`, `$middlewareGroups`, and `$routeMiddleware` arrays don't change. The framework finds your class by convention (`App\Http\Gateway`), so no additional wiring is required.

## `vendor:publish` Flag Renamed

Because publishable assets now live inside launchers, the identifying flag on `vendor:publish` changed:

```bash
# 3.x
php pool vendor:publish --provider="Vendor\PackageName\PackageServiceProvider"

# 4.x
php pool vendor:publish --launcher="Vendor\PackageName\PackageLauncher"
```

If you maintain a package for Doppar, this is a breaking change for your own consumers — update your install docs and any setup scripts that shell out to `vendor:publish`.

## Mail Transport Switched to Symfony Mailer

`phpmailer/phpmailer` is gone; Doppar 4.x sends mail through [Symfony Mailer](https://symfony.com/doc/current/mailer.html) instead. Your `Mailable` classes are unaffected — `subject()`, `content()`, and `attachment()` keep the same contract.

```json
// composer.json
// 3.x
"require": { "phpmailer/phpmailer": "^6.9" }

// 4.x
"require": { "symfony/mailer": "^8.1" }
```

Three things to check in `runtime/config/mail.php` and your codebase:

- The `qmail` and PHP `mail()` mailers are gone. Move to `smtp`, `sendmail`, or a DSN provider bridge — a single `MAILER_DSN` environment variable can now replace a whole block of host/port/credential settings.
- A custom `MailDriverInterface` implementation needs rewriting against Symfony's `TransportInterface`.
- CC/BCC recipients now genuinely reach the SMTP envelope. If a test or integration asserted on the old PHPMailer behavior, expect it to need updating.

See [Mail](/versions/4.x/mail) for the full `runtime/config/mail.php` reference.

## Environment File Converted to TOML

`.env`/`.env.example` are gone; Doppar 4.x reads `env.toml`/`env.toml.example` instead. This isn't just a rename — `.env` only ever produced strings (`APP_DEBUG=false` was the string `"false"`, and `(bool) "false"` is `true` in PHP), while `env.toml` gives you real types: `APP_DEBUG = false` is an actual boolean, `DB_PORT = 3306` an actual integer.

```bash
# 3.x — .env
APP_NAME="Doppar"
APP_ENV=local
APP_DEBUG=false
DB_PORT=3306
```

```toml
# 4.x — env.toml
APP_NAME = "Doppar"
APP_ENV = "local"
APP_DEBUG = false
DB_PORT = 3306
```

Converting means, for every line:

- Quote every string value — TOML doesn't accept a bare unquoted `local` the way `.env` does.
- Write booleans and numbers bare, not quoted — `APP_DEBUG = false`, not `APP_DEBUG = "false"`. The quoted form is a non-empty string, which PHP treats as truthy, silently defeating the whole point of the switch.
- Flatten any `${VAR}` interpolation (a `phpdotenv` feature) into a literal value — TOML has no variable substitution.
- Keep it flat. TOML supports `[section]` tables, but every `env()` call site expects a flat key — a nested table in `env.toml` throws rather than being silently misread.

Update `.gitignore` too: `.env` → `env.toml`, `!.env.example` → `!env.toml.example`.

If `env.toml` doesn't exist at all, Doppar boots fine and relies entirely on real OS/server environment variables — useful for containers that inject configuration directly.

## Checklist

Work through these in order — each step assumes the previous one is already done, and each is independently testable.

1. Upgrade the runtime to PHP 8.5+.
2. Move the skeleton: `app/` → `src/`, `database/` → `schema/`, `resources/` → `templates/`, `config/` → `runtime/config/`, `routes/` → `runtime/routes/`, fold `bootstrap/` into `runtime/app.php`.
3. Convert every provider to a launcher and update `runtime/config/app.php`.
4. Replace `resource_path()` / `database_path()` call sites.
5. Update attribute `use` imports and remove any `#[CastToDate]` usage.
6. Rename `src/Http/Kernel.php` to `Gateway.php`, implement `GatewayInterface`, and add the three getter methods.
7. Update `vendor:publish --provider=` to `--launcher=` anywhere it's referenced.
8. Convert `.env`/`.env.example` to `env.toml`/`env.toml.example` — quote strings, write booleans/numbers bare, flatten any `${VAR}` interpolation, and update `.gitignore`.
9. Swap the mail transport dependency and update `runtime/config/mail.php`.
10. Run the full test suite, paying particular attention to anything that asserted on mail delivery behavior.

> Do this on a dedicated branch. The steps are mechanical but touch nearly every file in the project — keeping it separate from feature work makes the diff reviewable.

For the full list of what's new in 4.x beyond these breaking changes, see the [Release Notes](/versions/4.x/releases).

## Upgrading Within 4.9: Request and Response Changes

Doppar 4.9 fixes a number of inconsistencies in the HTTP request and response layer. Most applications need no changes. Review the items below if your code relies on any of them.

### HEAD requests are routed to GET routes

A `HEAD` request to a path that only has a `GET` route used to return `404`. It is now handled by the `GET` route, with that route's middleware, and returns headers only. Uptime monitors, link checkers and proxies that probe pages with `HEAD` will now get the real status (for example `200`, or a `302` to the login page for protected routes). An explicit `Route::head()` route still takes precedence. See [HEAD Requests](/versions/4.x/routing#head-requests).

### Method overrides only apply to POST requests

The `_method` field and the `X-HTTP-Method-Override` header are now only honoured on real `POST` requests. Before, they applied to any method, so a plain link such as `GET /posts/1?_method=DELETE` reached the `DELETE` route. On API routes, which have no CSRF check, a link or `<img>` tag could trigger it. HTML forms already send these overrides with `method="POST"`, so they keep working. If a client sends an override on a non-`POST` request, switch it to `POST` or send the real method directly.

A `_method` override is also only read from the request body, not the query string. `POST /posts/1?_method=DELETE` is now handled as `POST`, and a bad value there such as `?_method=garbage` no longer causes a `400`. Send `_method` as a form field, or use the `X-HTTP-Method-Override` header. A query-string `_method` is no longer part of `all()`/`input()`, but `$request->query->get('_method')` still returns it.

### API errors are always JSON

An HTTP exception on an API route (`/api/*`) or an AJAX request now always gets a JSON error body, matching `abort()`. Before, the bundled HTML error page was sent instead whenever a view existed for that status.

### Client IP and scheme now honor trusted proxies

`ip()`, `ips()` and `scheme()` now use the same proxy-aware logic as `getClientIp()`, `getClientIps()` and `getScheme()`. Previously they always returned `REMOTE_ADDR` and the raw `HTTPS` server value, even when [trusted proxies](/versions/4.x/trust-proxies) were configured.

If your application runs behind a trusted proxy, `ip()` now returns the real client address instead of the proxy's. Check any code that stores, rate-limits on, or allow-lists IPs.

`ips()` now returns the same list as `getClientIps()`, with trusted proxies removed. It is ordered from most to least trusted: the first element is the closest address that isn't a trusted proxy (what `ip()` returns), and the last is the originating client as reported by the forwarding headers.

```php
// Behind a trusted proxy, with X-Forwarded-For: 203.0.113.1
$request->ip();  // before: "10.0.0.5" (proxy)   now: "203.0.113.1"
$request->ips(); // now: ["203.0.113.1"]

// With X-Forwarded-For: 203.0.113.1, 198.51.100.2 (198.51.100.2 is not trusted)
$request->ip();  // "198.51.100.2" — the closest untrusted hop
$request->ips(); // ["198.51.100.2", "203.0.113.1"]
```

If a trusted proxy sends a `Forwarded` header and an `X-Forwarded-*` header that disagree, the first IP lookup throws `Phaseolies\Http\Exceptions\ConflictingHeadersException`, a `400 Bad Request`. Later lookups on the same request return the connecting address, so error pages and logs still work. Before, this case threw a generic `\Exception`, and later lookups returned `0.0.0.0`.

### `response()` serializes models and `JsonSerializable` objects as JSON

`response($value)` now applies the same rules as returning `$value` from a route. Entity models and other `JsonSerializable` objects produce a JSON response with `Content-Type: application/json`. Before, they were cast to a string and sent as `text/html`.

Returning an object that implements only `Stringable` from a route now sends its string value. Before, it was JSON-encoded. See [Returning Arrays and Objects](/versions/4.x/responses#returning-arrays-and-objects) for the full rules.

### `response()->redirect()` returns a `RedirectResponse`

It now returns `Phaseolies\Http\Response\RedirectResponse` with a standard HTML redirect body, the same as `redirect()->to()`. Before, it returned a plain `Response` with an empty body. Code that asserted on an empty body needs updating.

### Request input

- `input()` called without a key now returns all input. Before, it returned `null`.
- The public `$request->input` property, an internal cache, was removed. Use `input()` or `all()` instead.
- `all()` is now typed `array` (it was `?array`). It never returned `null` in practice.
- `failed()` no longer accepts an `$excludeKeys` argument. It always returned every validation error, and still does.

### Request body parsing

- A JSON request with an empty body is now treated as having no body. Before, it failed with a `500` error.
- A JSON body that decodes to a scalar (for example `"text"` or `42`) is ignored. Before, it failed with a `500` error.
- A request with malformed JSON now gets a `400 Bad Request` response (JSON for API routes, the bundled `400` error page for web routes). Before, it crashed with an empty `500` response, because the error handler failed while re-reading the body.
- An unsupported method or method override (an `X-HTTP-Method-Override` header or `_method` field such as `BOGUS`, or a non-string such as `_method[]=PUT`) now gets a `400 Bad Request` too. Before, it crashed with an empty `500`. `getMethod()` now returns the real request method for such requests, and throws `BadRequestHttpException` instead of `InvalidArgumentException` when it meets an invalid value.
- If you need the underlying error for either case, call `$request->getMalformedRequestError()`.
- `application/x-www-form-urlencoded` bodies now keep query-string parameters on every method, including regular form `POST`s, matching how JSON bodies were already handled. For example, posting `name=d` to `/save?page=2` now gives `all() === ['name' => 'd', 'page' => '2']`. Before, `page` was dropped. If a body field and a query parameter share a name, the body value wins.
- Numeric field names keep their keys. Posting `10=a&20=b` now gives `[10 => 'a', 20 => 'b']`. Before, the form-body fix above re-indexed and duplicated them as `['a', 'b', 'a', 'b']`. `merge()` keeps numeric keys too.

### Response API

- `setException()` now requires a `Throwable` or `null`.
- `withHeaders()` now accepts a `HeaderBag` as well as an array, and returns `static`.
- `text()` now updates the status text along with the status code, so `text('...', 404)` sends `404 Not Found` instead of `404 OK`.
- `StreamedResponse` and `BinaryFileResponse` now guard `setBody()` instead of the unused `setContent()`/`getContent()` methods, which were removed. Passing a string to `setBody()` on either throws a `LogicException`.

### Removed classes, methods and constants

| Removed | Use instead |
| --- | --- |
| `Phaseolies\Http\Response\BaseJsonResponse` | `Phaseolies\Http\Response\JsonResponse` |
| `StreamedResponse::DEFAULT_ENCODING_OPTIONS` | `JsonResponse::DEFAULT_ENCODING_OPTIONS` or `StreamedJsonResponse::DEFAULT_ENCODING_OPTIONS` |
| `Response::headers_send()` | Nothing. It was an internal helper |
| `Request::initializeHeaders()`, `prepareRequestUri()`, `prepareBaseUrl()`, `preparePathInfo()` | Nothing. They were protected and never called |
| `Request::isValidRequest()` | Nothing. It was no longer called, and its rule that a proxied request must carry *every* trusted header would reject legitimate traffic. Use `isFromTrustedProxy()` to check whether a request came through a trusted proxy |

### JSON output respects `jsonSerialize()`

JSON responses now call an object's own `jsonSerialize()`, including for models inside a collection (`return User::all()`) and for loaded relations (`$user->posts`, `$post->author`). Before, models were converted with `toArray()`, which skipped a custom `jsonSerialize()` and could expose fields it was meant to hide. A model's own `toArray()` still shapes its JSON. Calling `toArray()` directly still serializes relations with their `toArray()`. Models that don't override `jsonSerialize()` produce exactly the same JSON as before.

### Error views

Bundled error pages (`404`, `500`, and so on) are now resolved relative to the framework package rather than a hard-coded `vendor/doppar/framework` path. Your own views in `templates/views/errors/{status}.odo.php` still take precedence. In setups where the framework isn't installed under `vendor/doppar/framework` (for example a path repository), `abort()` now renders the bundled pages instead of a bare exception. To find the view used for a status, call `Response::resolveErrorView($status)`.

## Upgrading Within 4.9: Entity Builder Write Validation

Doppar 4.9 validates every column name that the Entity Builder writes into an `INSERT` or `UPDATE` statement. Before, the keys of the array you passed to `insert()`, `update()` and similar methods went into the SQL unchanged, so code such as `User::query()->where('id', $id)->update($request->all())` let a crafted request key inject SQL. Most applications need no changes. Review the items below if your code relies on any of them.

### Write column names must be plain identifiers

Column names passed to `insert()`, `insertMany()`, `update()`, `upsert()` (columns, unique keys and update columns), `increment()`/`decrement()` (the column and the extra columns), and pivot data for `link()`/`relate()` must match `[A-Za-z_][A-Za-z0-9_]*`. Anything else throws an `InvalidArgumentException`. That includes table-qualified names such as `posts.title`, which SQLite and PostgreSQL already refused in `SET`. Write plain column names.

### Empty writes throw

`insert([])` and `update([])` now throw an `InvalidArgumentException`. On a model query, `update([])` used to update only `updated_at`. If you relied on that to touch rows, pass the column explicitly: `->update(['updated_at' => now()])`.

### Bulk rows must have the same columns

`insertMany()` and `upsert()` now reject a row that has a column the first row doesn't, as well as a row missing one. `upsert()` used to write `NULL` for a missing column. The error names the column. `insertMany()` also rejects a chunk size of zero or less. It checks every row before writing anything and inserts multiple chunks in one transaction, so a bad row or a database error in a later chunk no longer leaves the earlier chunks written.

### Upsert update columns must be in the data

Every column in `upsert()`'s third argument must appear in the records you pass. Before, a column missing from the records was reset to `NULL` or its default on every matching row, or the query failed, depending on the database. On models with timestamps, `updated_at` is still allowed because Doppar adds it.

### Pivot data cannot change the relationship keys

Pivot data passed to `link()` or `relate()` may no longer contain the relationship's foreign key or related key (for example `post_id` and `tag_id`). Before, `$post->tags()->link([3], ['post_id' => 99])` linked tag 3 to post 99 instead of `$post`. `relate()` checks all pivot data before it unlinks anything, so a rejected call leaves the existing links in place.

## Upgrading Within 4.9: Query Builder Input Validation

Doppar 4.9 also validates operators, JSON paths, table names and column names that the query builders put into SQL. These values often come from a request. Before, `User::query()->where('price', $request->op, $value)` let a crafted operator such as `= 0 OR 1=1 --` inject SQL, and `whereJson('meta', '$.'.$request->key, $value)` did the same through the JSON path on MySQL and PostgreSQL. Invalid values now throw an `InvalidArgumentException`. Most applications need no changes. Review the items below if your code relies on any of them.

### Aggregates only accept column names

`sum()`, `avg()`, `min()`, `max()`, `variance()`, `stdDev()` and `groupConcat()` now require a column name, optionally table-qualified (`price` or `products.price`). An expression such as `sum('price * quantity')` used to work and now throws. Move the expression to `selectRaw()`:

```php
// Before
Product::query()->sum('price * quantity');

// After
Product::query()
    ->selectRaw('SUM(price * quantity) as total')
    ->first()
    ->total;
```

The `groupConcat()` separator may no longer contain single quotes, backslashes or NUL bytes.

### WHERE operators must be known operators

The operator passed to `where()`, `orWhere()`, `whereDate()`, `whereMonth()`, `whereYear()`, `whereDay()` and `whereTime()` must be a standard SQL comparison operator, such as `=`, `!=`, `<>`, `<`, `>=`, `LIKE`, `NOT LIKE`, `ILIKE`, `REGEXP`, `IS NOT` or `IS DISTINCT FROM`. Operators are matched case-insensitively and normalized, so `not like` becomes `NOT LIKE`. Anything else throws. If you pass an operator that comes from a request, it can no longer inject SQL. Still check it against the operators you want to allow, because users could otherwise pick any valid one.

### JSON queries validate the column and path

`whereJson()` and `jsonContains()` require the column to be a valid column name. On MySQL the JSON path is now bound as a parameter. On PostgreSQL each key in the path is bound, and the path must be made of dot-separated keys, such as `$.profile.status`. Paths with array indexes (`$.tags[0]`) are rejected on PostgreSQL. They did not work there before either.

This also fixes nested PostgreSQL paths compared to a string. `whereJson('meta', '$.profile.status', 'active')` used to produce invalid SQL on PostgreSQL and now works.

### Join arguments are validated

`join()` now checks every argument. The table must be a table name, optionally schema-qualified or aliased (`posts`, `posts as p`, `posts p`). Both columns must be column names. The operator must be one of `=`, `<`, `>`, `<=`, `>=`, `<>` or `!=`, and the join type one of `inner`, `left`, `right`, `cross`, `full`, `left outer`, `right outer` or `full outer`. To join on an expression, write the whole query with `DB::query()` instead.

### Query helpers validate columns and aliases

- `wherePattern()` only accepts `LIKE`, `NOT LIKE`, `ILIKE`, `NOT ILIKE`, `REGEXP`, `NOT REGEXP`, `RLIKE`, `NOT RLIKE`, `GLOB`, `NOT GLOB`, `SIMILAR TO` and `NOT SIMILAR TO` as the pattern type.
- `iLike()`, `toDictionary()`, `toDiff()`, `toRatio()`, `firstLastInWindow()`, `movingDifference()` and `movingAverage()` require column names, so you can no longer pass an expression in place of a column.
- The alias argument of `toDiff()`, `toRatio()`, `transformBy()`, `firstLastInWindow()`, `movingDifference()` and `movingAverage()` must be a plain name made of letters, digits and underscores, not starting with a digit.

### `select()` is unchanged

`select()` still accepts raw expressions such as `'COUNT(*) as count'`, so never pass user input to it. The same applies to `selectRaw()`, `whereRaw()`, `orderByRaw()`, `groupByRaw()` and `DB::sql()`.

## Upgrading to 4.10: Frontend Installer

Doppar 4.10 adds [Inertia](/versions/4.x/doppar-inertia-bridge) to `php pool frontend:install` and removes its HTMX option. Applications that already have a frontend keep working without changes.

### The HTMX option was removed

`frontend:install` no longer asks whether you want HTMX, so it no longer adds `htmx.org` to `package.json` or imports it in the client bootstrap file. An application scaffolded with HTMX keeps both, and `frontend:uninstall` still removes them. To add HTMX to a new scaffold, install it yourself:

```bash
npm install htmx.org
```

Then import it in `templates/client/js/bootstrap.js` (or `bootstrap.ts`):

```js
import 'htmx.org';
```

### Installer method signatures changed

This only affects applications that extend `Phaseolies\Console\Commands\FrontendInstallCommand`. The `$htmx` parameter was removed from two protected methods, and `packageJson()` gained Inertia parameters in its place:

| Method | 4.9 | 4.10 |
| --- | --- | --- |
| `packageJson()` | `($framework, $cssStack, $typescript, $htmx)` | `($framework, $cssStack, $typescript, $inertia = false, $ssr = false)` |
| `bootstrapFile()` | `($cssStack, $typescript, $htmx)` | `($cssStack, $typescript)` |

Update overrides to the new signatures, and drop the HTMX argument from calls. A call that still passes `true` as the fourth argument of `packageJson()` now enables Inertia instead of HTMX.

### Built chunks are loaded relative to the build

The generated `vite.config.js` now sets `base` to `'./'` for production builds, so code-split chunks are loaded relative to the bundle that imports them. Before, they were requested from `/assets/...` and returned `404`. To fix an existing application, change `defineConfig` in `vite.config.js`:

```js
export default defineConfig(({ command }) => ({
    base: command === 'build' ? './' : '/',
    // ...
}));
```

### Inertia requests are not treated as JSON requests

Doppar answers AJAX and API requests with JSON, for example for validation errors and error pages. Inertia requests are sent with `X-Requested-With: XMLHttpRequest` too, but they are now excluded, because Inertia expects a redirect back on failed validation and HTML error pages. The check is available as [`$request->prefersJsonResponse()`](/versions/4.x/requests#checking-if-the-request-prefers-a-json-response).

## Upgrading to 4.10: Database Facade

### `DB::query()` always returns a list of rows

When exactly one row matched, `DB::query()` used to return that row itself, so `DB::query(...)->name` worked, but looping over the result walked the columns of the row. It now always returns a collection of rows, whatever the number of rows. Read a single row with `first()`:

```php
$user = DB::query('SELECT * FROM users WHERE id = ?', [1])->first();

$user['name'];
```

`first()` returns `null` when no row matches. Code that already loops over the result, or calls `map()`, `count()` and other collection methods on it, now behaves the same for one row as for many.

### `getConnection()` and `view()` use the chosen connection

`DB::connection('reporting')->getConnection()` and `DB::connection('reporting')->view(...)` used to run on the default connection. They now use the chosen connection, like every other `DB` method. Both are now instance methods, so a direct static call such as `Database::view('vw_users')` fails. Call them through the facade or the `db()` helper:

```php
DB::view('vw_users');
db()->connection('reporting')->getConnection();
```

## Upgrading to 4.11: Error Handling Moved to Faultline

The `Phaseolies\Error` namespace was removed. Error handling now lives in the `doppar/faultline` package, which `doppar/framework` requires, so it is installed with the framework and needs no registration. The error pages, JSON error responses and console output are unchanged.

### Update the `BeforeExceptionHandler` import

Every application has `src/Http/Exceptions/BeforeExceptionHandler.php`, and it implements the error handler contract. Change its import:

```php
// 4.10
use Phaseolies\Error\Contracts\ErrorHandlerInterface;

// 4.11
use Doppar\Faultline\Contracts\ErrorHandlerInterface;
```

The application fails to compile this class until the import is changed, so do this before deploying.

### Renamed classes

Update any other import of these classes:

| 4.10 | 4.11 |
| --- | --- |
| `Phaseolies\Error\Contracts\ErrorHandlerInterface` | `Doppar\Faultline\Contracts\ErrorHandlerInterface` |
| `Phaseolies\Error\ErrorHandler` | `Doppar\Faultline\ErrorHandler` |
| `Phaseolies\Error\Factory\ErrorHandlerFactory` | `Doppar\Faultline\Factory\ErrorHandlerFactory` |
| `Phaseolies\Error\Handlers\WebErrorHandler` | `Doppar\Faultline\Handlers\WebErrorHandler` |
| `Phaseolies\Error\Handlers\JsonErrorHandler` | `Doppar\Faultline\Handlers\JsonErrorHandler` |
| `Phaseolies\Error\Handlers\CliErrorHandler` | `Doppar\Faultline\Handlers\CliErrorHandler` |
| `Phaseolies\Error\WebErrorRenderer` | `Doppar\Faultline\WebErrorRenderer` |
| `Phaseolies\Error\JsonErrorRenderer` | `Doppar\Faultline\JsonErrorRenderer` |
| `Phaseolies\Error\Traces\Frame` | `Doppar\Faultline\Traces\Frame` |
| `Phaseolies\Error\Utils\Highlighter` | `Doppar\Faultline\Utils\Highlighter` |
| `Phaseolies\Error\Utils\PathResolver` | `Doppar\Faultline\Utils\PathResolver` |
| `Phaseolies\Error\Utils\ExceptionMarkdownReport` | `Doppar\Faultline\Utils\ExceptionMarkdownReport` |

Every class keeps its sub-namespace, so a project-wide search and replace of `Phaseolies\Error\` with `Doppar\Faultline\` updates all of them.

### Packages

Update Doppar packages to their 4.11-compatible releases. Doppar Insight and Ripple import these classes, so older releases of them fail on 4.11.

## Upgrading Within 4.11: Uploads, Validation and Cookies

### `max` without a unit is in kilobytes for files

`max:2048` on an uploaded file now means 2048 KB, as documented. Before, it meant 2048 bytes. If you wrote a byte count, such as `max:2097152`, the limit is now 1024 times larger: change it to `max:2M` or `max:2097152B`. Text fields are not affected.

### A field is either a file or a value

Before, uploading a file under the name of a text field skipped the rules of that field. Now `email`, `in`, `min`, `unique` and the other value rules are always applied to the value, and a file does not satisfy them. Remove value rules such as `min` and `size` from file fields: they never applied to files, and an upload now fails `required` on such a field.

A text value sent to a field with `image`, `mimes`, `dimensions` or a `max` with a unit now fails.

### `unique` throws when its query fails

`unique` passed when the query failed, for example because the column does not exist. It now throws the `PDOException`.

### Cookie values are encoded once

`cookie()->store()` encoded values twice, so `cookie()->get()` returned `a%20b` for a stored `a b`. It now returns the value you stored. Remove any `rawurldecode()` you added around `cookie()->get()`. Cookies that were stored before the upgrade keep the old encoding until they are stored again.

`cookie()->all()` no longer takes a `$decodeValues` argument.

### Generated upload names are longer

`generateUniqueName()` and `$file->store()` now add 16 random characters, so files with the same name uploaded in the same second no longer overwrite each other. A name looks like `1765800000_9f86d081884c7d65_image.jpg`.

### Flarion tokens keep their own expiration

In Doppar Flarion, the expiration passed to `createToken()` now takes precedence over the global `expiration` setting. Before, the global setting replaced it.

### `create()` and `save()` no longer write to a row chosen by the input

`fill()`, `create()` and `updateOrCreate()` accepted a primary key from the data, so `User::create($request->all())` with an `id` in the request updated that user instead of adding one. Now:

- `fill()` and `create()` skip the primary key unless it is listed in `$creatable`.
- `save()` on a new model always inserts a row. If `$creatable` lists the key and that key already exists, it throws a `PDOException`.
- `save()`, `update()` and `delete()` on a loaded model always use the row it was loaded from.

Code that updated a row without loading it must change:
```php
// Before: updated user 5. Now: inserts a new user.
$user = new User();
$user->id = 5;
$user->name = 'Jane';
$user->save();

// Use instead
User::where('id', 5)->update(['name' => 'Jane']);
```

A primary key set in a `before_created` hook, such as a UUID, is now saved even when it is not in `$creatable`.

## Upgrading to 4.12: Foyer and Package Discovery

### `make:auth` was removed

`php pool make:auth` is no longer part of the framework. Use [Doppar Foyer](/versions/4.x/doppar-foyer) to add login, registration, two-factor authentication and an account dashboard. The authentication question of `php pool package:install` now installs Foyer too.

Applications that already use the files from `make:auth` keep working, because those files belong to the application.

### Launchers of packages are found automatically

Doppar now loads the launchers of installed packages [without listing them](/versions/4.x/launchers#package-discovery) in `runtime/config/app.php`. Nothing has to change in your application: a launcher that is still listed is loaded once, where you list it.

To clean up, update your Doppar packages first, because older releases do not name their launcher yet. Then remove their launchers from the `launchers` array. `php pool package:discover` shows which packages were found.

If you installed a package but left its launcher out on purpose, add the package to `extra.doppar.dont-discover` in your `composer.json`.

## Upgrading to 4.13: Query Builders

`DB::bucket()` and the entity builder now share one base class, so a query behaves the same in both. Most applications need no changes.

### Reading a query no longer changes it

`first()` used to leave `LIMIT 1` on the query. On `DB::bucket()`, `count()` and `paginate()` also replaced its columns, order or limit. The query now stays as you wrote it. If you call `first()` and then `get()` on the same query, add `limit(1)` yourself when you want only one row.

### `orWhere()` with `null` matches empty values

On `DB::bucket()`, `orWhere('deleted_at', null)` compared the column with `= NULL`, which never matches. It now checks `IS NULL`, as `where()` already did, so such a query can return more rows than before.

### Aggregates ignore order, limit and offset

`sum()`, `avg()`, `min()`, `max()` and `groupConcat()` now ignore the order, limit and offset of a query without `groupBy()`. An offset used to give `0`, and an order failed on PostgreSQL. `groupConcat()` returns the joined text, and `min()` and `max()` return text and dates as they are instead of a number.

### `upsert()` keeps `created_at` and other columns

A model's `upsert()` used to overwrite `created_at` on existing rows. It now changes only `updated_at`, unless your records contain `created_at`. When the records contain only the unique columns, existing rows are left alone. Before, this reset their other columns on PostgreSQL and failed on MySQL and SQLite.

### `update()` and `delete()` respect order, limit, offset and joins

`update()`, `delete()`, `increment()` and `decrement()` used to ignore these clauses and could change every matching row. They now change only the rows the query would return. Check any write that carries a leftover `limit()` or `join()`.

### Relationship conditions apply everywhere

Conditions, order and limits written inside a relationship method used to be lost in some cases when the relation was embedded, counted or checked with `present()` and `absent()`. They now always apply. A `limit()` in an embedded relation counts per parent, so `limit(2)` gives every post its own two comments.

### Embedded counts are no longer changes of the model

A value loaded with `embedCount()` was listed in `getDirtyAttributes()`, and disappeared from the model after `save()`. It is no longer a change, and stays on the model. Temporal snapshots now store only the columns of the table.

### `embedCount()` uses its callback for a list of relations

`embedCount(['posts', 'comments'], $callback)` used to ignore the callback and count every record. The callback now applies to each relation in the list that has none of its own.

### Relationship checks inside a self-relation

When a model is related to itself, a check nested in the callback looked at the outer record. For example, `present('staff', fn($query) => $query->present('posts'))` returned users who had staff and posts themselves. It now returns users whose staff have posts.

### `groupBy()` uses every column you pass

`groupBy('user_id', 'status')` used to ignore every column after the first, without an error. It now groups by all of them, so such a query can return more rows. Remove the extra columns to keep the old result.

### Related models follow the connection of their parent

When a related model is declared on the same connection as its parent, it is now read from the connection the parent was read from. Before, `User::query('tenant')` loaded its relations from the default database.

### `upsert()` with ignored errors updates existing rows

With `ignoreErrors` set to `true`, SQLite and PostgreSQL skipped existing rows, while MySQL updated them. All three now update the columns you list.

### `stdDev()` and `variance()` are the same on every database

PostgreSQL returned the sample deviation and variance. It now returns the population values, as MySQL and SQLite do, so results on PostgreSQL are slightly smaller.

### `whereJson()` matches the same rows on every database

On PostgreSQL and SQLite, `whereJson()` compared text. It now checks whether the value is contained at the path, as MySQL does, so `'5'` no longer matches the number `5`.

### `isset()` works on model attributes

`isset($user->name)` and `empty($user->name)` used to treat every attribute as missing. Check code that relied on this, such as a hook with `if (isset($this->price))`, because its body now runs.

### Saving a row read without its key throws

A model read with a `select()` that leaves out the primary key was inserted again by `save()`. It now throws a `LogicException`. Add the key to the `select()`.

### Temporal queries are read-only

Aggregates such as `Contract::at($date)->count()` read the live table, and `delete()` or `update()` changed it. Aggregates now read the snapshots, and writes throw a `LogicException`. Joins, `groupBy()` and `orderByRaw()` also throw instead of being ignored.

### Values that cannot be stored as JSON throw

Array, object and collection casts and temporal snapshots saved an empty value when the data was not valid UTF-8. They now throw a `JsonException`.

### `InteractsWithBuilderAggregateFucntion` was removed

This affects you only if you used the trait in your own class. Use `InteractsWithAggregateFucntion`, or extend `Phaseolies\Database\Entity\Query\BaseBuilder`.

## Upgrading to Queue 4.3: Monitoring Tables

This applies only if you use the [Doppar Queue](/versions/4.x/doppar-queue) package.

### Publish the new migrations

Queue 4.3 adds the `queue_workers` and `queue_controls` tables, and an index on `queue_jobs` that keeps workers fast when many jobs are waiting. Publish the migrations and run them:

```bash
php pool vendor:publish --launcher="Doppar\Queue\QueueLauncher"
php pool migrate
```

Files you already published are not overwritten. Until you migrate, workers keep running jobs, but [monitoring and control](/versions/4.x/doppar-queue#monitoring-and-control) is not available on the `database` connection. The `redis` connection needs no migration.

On a very large `queue_jobs` table, creating the index can block new jobs for a moment, so run the migration at a quiet time.

### `failed()` receives a different exception for jobs with a timeout

A job with a `timeout` runs in its own process. Its `failed()` method now receives a `JobProcessException` with the real message, class and trace, instead of a general "exited with code 1" error. Use `JobProcessException::classOf($exception)` to [check the original class](/versions/4.x/doppar-queue#per-job-execution-timeouts).

### `catch()` of a job chain runs once

The `catch()` callback of a chain used to run on every failed attempt, even when a retry succeeded. It now runs once, when a job has used up its attempts.
