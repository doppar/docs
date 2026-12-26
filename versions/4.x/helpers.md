---
title: Helpers
description: Doppar Helpers page
meta:
  - name: keywords
    content: Helpers
---

## Helpers
Doppar offers a rich set of global helper functions designed to streamline common tasks throughout your application. These helpers encapsulate repetitive logic and provide a more expressive, readable syntax for tasks like working with arrays, strings, URLs, paths, and more.

While many of these functions are used internally by the framework itself, they are fully accessible within your application and can significantly simplify your code when used appropriately.

From accessing configuration values to generating routes and handling authentication, Doppar's helpers make your development workflow faster and cleaner.

## Core Helpers
[`db()`](#db), [`throttle()`](#throttle), [`env()`](#env), [`app_debug()`](#appdebug), [`app()`](#app), [`defer()`](#defer), [`resolve()`](#resolve), [`ddd()`](#ddd), [`auth()`](#auth), [`is_auth()`](#isauth), [`config()`](#config), [`cache()`](#cache), [`cookie()`](#cookie), [`csrf_token()`](#csrftoken), [`bcrypt()`](#bcrypt), [`encrypt()`](#encrypt), [`decrypt()`](#decrypt), [`trans()`](#trans), [`__()`](#trans), [`lang()`](#lang), [`now()`](#now), [`paginator()`](#paginator), [`old()`](#old), [`fake()`](#fake), [`route()`](#route), [`session()`](#session), [`url()`](#url), [`request()`](#request), [`response()`](#response), [`view()`](#view), [`redirect()`](#redirect), [`back()`](#back), [`tap()`](#tap), [`with()`](#with), [`blank()`](#blank), [`filled()`](#filled), [`rescue()`](#rescue), [`retry()`](#retry), [`benchmark()`](#benchmark), [`signal()`](#signal), [`execution()`](#execution)

## Path Helpers

[`base_path()`](#basepath), [`base_url()`](#baseurl), [`storage_path()`](#storagepath), [`public_path()`](#publicpath), [`template_path()`](#templatepath), [`client_path()`](#clientpath), [`lang_path()`](#langpath), [`config_path()`](#configpath), [`schema_path()`](#schemapath)

## URL Helpers

[`current_url()`](#currenturl), [`current_domain()`](#currentdomain), [`is_subdomain()`](#issubdomain), [`extract_subdomain()`](#extractsubdomain)

## Utility Helpers

[`enqueue()`](#enqueue), [`vite()`](#vite), [`vite_asset()`](#viteasset), [`abort()`](#abort), [`abort_if()`](#abortif), [`delete_folder_recursively()`](#deletefolderrecursively), [`uuid()`](#uuid), [`class_basename()`](#classbasename)

## Logging Helpers

[`info()`](#log-helpers), [`warning()`](#log-helpers), [`error()`](#log-helpers), [`alert()`](#log-helpers), [`notice()`](#log-helpers), [`emergency()`](#log-helpers), [`critical()`](#log-helpers), [`debug()`](#log-helpers)

## Collection Helper

[`collect()`](#collect)

## String Helpers

[`mask()`](#mask), [`truncate()`](#truncate), [`snake()`](#snake), [`camel()`](#camel), [`random()`](#random), [`isPalindrome()`](#ispalindrome), [`countWord()`](#countword), [`title()`](#title), [`slug()`](#slug), [`contains()`](#contains), [`limitWords()`](#limitwords), [`startsWith()`](#startswith), [`endsWith()`](#endswith), [`studly()`](#studly), [`reverse()`](#reverse), [`substr()`](#substr), [`len()`](#len), [`is()`](#is), [`toUpper()`](#toupper), [`suffixAppend()`](#suffixappend), [`removeSuffix()`](#removesuffix), [`urlHarmonize()`](#urlharmonize), [`after()`](#after), [`before()`](#before), [`between()`](#between), [`isJson()`](#isjson)

### db()
The `db()` function in Doppar provides access to the database instance configured for your application. It allows you to interact with your database collections, buckets, or tables using a simple and fluent API.
```php
db()->bucket('post')->get();
```

### throttle()
The `throttle()` helper provides a simple interface to your `RateLimiter` service for controlling request rates, especially useful when interacting with cloud-based LLMs or API request. It helps prevent abuse and manage API usage efficiently.

```php
use Doppar\AI\Agent;
use Doppar\AI\AgentFactory\Agent\OpenAI;

$key = 'ai-agent-' . auth()->id();

if (throttle()->tooManyAttempts($key, 10)) {
    $seconds = throttle()->availableIn($key);
    return response()->json([
        'error' => "Too many requests. Try again in {$seconds} seconds."
    ], 429);
}

throttle()->hit($key, 60); // 10 requests per minute

$response = Agent::using(OpenAI::class)
    ->withKey(env('OPENAI_API_KEY'))
    ->model('gpt-4')
    ->prompt($userInput)
    ->send();
```

Use this `throttle()` helper method any where in doppar application.

### env()
The `env()` function in Doppar is used to retrieve environment variables from the application's configuration. It allows you to define environment-specific settings in an `env.toml` file and access them throughout your application, keeping their real type — a TOML boolean or number comes back as an actual `bool`/`int`, not a string. If the specified variable is not found, you can provide a default value as a fallback.
```php
$databaseHost = env('DB_HOST', 'localhost');
```
In this example, `DB_HOST` is fetched from the environment file, and if it's not set, 'localhost' is returned as the default.

### app_debug()
The `app_debug()` function tells whether debugging is on. It reads `APP_DEBUG` and always returns a real `bool`. Use it instead of `env('APP_DEBUG')`, because a server environment variable arrives as a string, and the string `"false"` counts as true in PHP.
```php
if (app_debug()) {
    $payload['trace'] = $exception->getTraceAsString();
}
```

### app()
The `app()` function provides access to the service container instance in thouht it return the Application instance of Doppar. It can be used to resolve dependencies, retrieve bound services, or access the container itself.

`app()` returns the global Application instance.
```php
$app = app();
```
But if your pass a class like this, then this will fetch an instance of Logger
```php
$logger = app(Logger::class);
```

You can Resolve a service with parameters as well

```php
$service = app(MyService::class, ['param1' => 'value']);
```
This retrieves `MyService` while passing custom parameters. This function simplifies dependency injection, making it easier to manage and access services within the application.

### defer()
The `defer()` function registers a callback that runs when the current request, console command or queue job ends. Callbacks run in reverse order, so the last one registered runs first. See [Defer](/versions/4.x/defer).
```php
$path = storage_path('export.csv');

defer(fn() => @unlink($path));
```

### signal()
The `signal()` function gives access to the signal bus. With no argument it returns the bus, and with a signal object it emits that signal. Signals that carry `#[DeliverOnSettle]` wait for the open database transaction to commit. See [Signals](/versions/4.x/signals).
```php
signal(new InvoicePaid($invoice->id));

signal()->on(InvoicePaid::class, SendReceipt::class);
```

### execution()
The `execution()` function returns the execution service, the accessor for the context of the request, console command, or job that is currently running. It exposes the context id, type, and metadata, and lets you stamp new metadata onto it. It is the same service the `Execution` facade proxies. See [`Execution Context`](/versions/4.x/execution-context).
```php
execution()->id();                        // "9f2c41e07b1d3a58"
execution()->type();                      // "request"
execution()->get('path');                 // "/orders/10"

execution()->stamp(['tenant' => 'acme']);
```

### resolve()
The `resolve()` function is a global helper provided by Doppar to retrieve an instance of a class or service from the service container. It’s a convenient shorthand for calling `app()->make()`.

#### Signature
```php
resolve(string $name, array $parameters = []): mixed
```

#### Basic Example
```php
use App\Services\PaymentService;

$paymentService = resolve(PaymentService::class);

$paymentService->charge(100);
```
Here, PaymentService will be automatically instantiated by the container, and any dependencies it needs will be resolved and injected.

#### Example With Parameters
If your class constructor requires parameters that aren’t container-resolvable, you can pass them manually:
```php
use App\Services\ReportService;

$reportService = resolve(ReportService::class, [
    'reportType' => 'monthly',
    'userId' => 42,
]);
```

### url()
The `url()` function is a convenient helper for creating a new instance of the UrlGenerator class, which is responsible for handling urls in Doppar. By calling this function, you can easily manage urls.
```php
$url = url('/home');

// http://example.com/home
```

You can use this `url()` as an object like
```php
 return url()
    ->to('/profile')
    // you can pass here array also like ['foo' => 'bar', 'baz' => 'qux']
    ->withQuery('foo=bar&baz=qux') 
    ->withFragment('about')
    ->withSignature(3600)
    ->setSecure(true)
    ->make();

// it will generate url like that
// http://example.com/profile?foo=bar&baz=qux&expires=1742923201&signature=2cd1656d3557f64a433de7dcb01abbb64c2dc9daa85983b8dad88f8ac732a935#about
```

You can also generate url by passing parameters like
```php
url()->to('profile')->make(); // http://example.com/profile

url('profile', ['id' => 123]); // http://example.com/profile?id=123
```

### request()
The `request()` function is a convenient helper for creating a new instance of the Request class, which is responsible for handling HTTP requests in Doppar. By calling this function, you can easily access the incoming request data, such as GET, POST parameters, headers, cookies, and more.
```php
$request = request();
```
This returns a new instance of the Request class, allowing you to interact with the current HTTP request. To access the request data, such as retrieving a query parameter:

```php
$name = request()->input('name', 'default');
$name = request()->get('name', 'default');
$name = request()->name ?? 'default';
$name = request('name', 'default');
```

It works as an object or a function.This function simplifies the process of working with HTTP requests by providing direct access to the request object, streamlining data retrieval and manipulation.


### response()
The `response()` function in Doppar is a helper used to generate and return HTTP response instances. It provides a flexible way to create a response, whether it’s with content or just an empty response, and allows setting the HTTP status code and headers.
```php
return response('Hello, World!', 200, ['Content-Type' => 'text/plain']);
```
Create a response without content (just a status and headers):
```php
return response(null, 404);
```
Create a response factory when no arguments are passed:
```php
$responseFactory = response();
```
If no arguments are passed, the function returns a ResponseFactory instance, which can be used to generate responses later.

### view()
The `view()` function in Doppar is a helper used to render a view with the given data and return a response containing the rendered content. It simplifies the process of rendering views and sending them as HTTP responses, while also allowing you to add custom headers if needed.
```php
return view('home', ['name' => 'John']);
```
This renders the home view, passing the data array ['name' => 'John'] to the view and returning a response with the rendered content. as third parameters, it accept headers also
```php
return view('welcome', ['user' => 'Alice'], ['X-Custom-Header' => 'Value']);
```
This function provides a simple way to return rendered views as HTTP responses, while also giving you the flexibility to set custom headers and pass data to the views.

### redirect()
The `redirect()` function in Doppar is a helper for creating and returning HTTP redirects. It simplifies the process of redirecting the user to a different URL, optionally with a specific HTTP status code, headers, and security (HTTPS) settings.
```php
return redirect('/home');
```
Redirect with headers and security (HTTPS):
```php
return redirect('/profile', 302, ['X-Redirect-Notice' => 'Redirecting...'], true);
```
Get the redirect instance without redirection (factory usage):
```php
$redirect = redirect();
```
If no arguments are provided, it returns the RedirectResponse instance, which can be used to perform redirects later. This helper function streamlines the process of handling HTTP redirects in doppar application, providing flexibility for status codes, headers, and security options.

### back()
The `back()` function in Doppar is a helper used to create a redirect response to the previous location (the referring page), which is commonly used for scenarios like redirecting a user back after a form submission or an action that requires them to return to where they were.
```php
return back();
```
This redirects the user back to the previous location using the default status code (302). A RedirectResponse instance, which will redirect the user either to the previous location or the fallback location.

Redirect back with default 302 status
```php
return back();
```

Redirect back with a custom status code and headers
```php
return back(301, ['Cache-Control' => 'no-store']);
```

Redirect back with a fallback URL if the referer is not available
```php
return back(302, [], '/home');
```
### session()
The `session()` function in Doppar is a helper used to interact with the session data. It provides a convenient way to retrieve, set, or manage session data. This helper simplifies working with sessions by abstracting some of the underlying complexities and making session data access more straightforward.
```php
$value = session('user_id');
```
This retrieves the value stored in the session under the key 'user_id'. 
```php
// Retrieve session value for 'user_id'
$userId = session('user_id');

// Set session value for 'user_id'
session(['user_id' => 123]);

// Retrieve session value with a default fallback
$username = session('user_name', 'Guest');

// Store multiple session values at once
session(['user_id' => 123, 'user_name' => 'John']);

// Access the entire session instance
$session = session();
```

You can also store array data in session like
```php
session([
    'user_id' => 123,
    'username' => 'doppar',
    'is_admin' => true
]);

$userId = session('user_id');
```

### cookie()
The `cookie()` function is a helper designed to interact with HTTP cookies in Doppar. It allows you to retrieve, create, and manage cookies within your application. Cookies are used to store small pieces of data on the user's browser, such as session identifiers, authentication tokens, or user preferences.
#### Example
```php
// Access the entire cookie instance
$cookie = cookie();

// Store cookie values
cookie()->store('cookie_name', 'cookie_value');

// Get cookie value
cookie()->get('cookie_name', 'default');
```

### csrf_token()
The `csrf_token()` function is a helper designed to fetch the CSRF (Cross-Site Request Forgery) token from the session. CSRF tokens are used to protect forms from malicious attacks by ensuring that the request originates from the intended user and not from a potential attacker.
```php
$token = csrf_token();
```

### ddd()
The `ddd()` function is a debugging helper that works like `dd()` (dump and die), but with one key difference: it cleans all active output buffers before dumping. This ensures that no previously buffered output interferes with the debug output, making it especially useful when debugging in contexts where buffering might otherwise hide or distort the
```php
ddd($user);
```
This will clear all output buffers, dump the given variables, and immediately stop script execution.

### bcrypt()
The `bcrypt()` function is a helper designed to hash a plain text password using the Bcrypt hashing algorithm. This function is commonly used in authentication systems to store passwords securely by converting them into a hashed value that cannot be easily reversed.
```php
$hashedPassword = bcrypt('myPlainTextPassword');
```
### encrypt()
The `encrypt()` function encrypts a value with your application key. Use it for data you need to read again later. For passwords, use `bcrypt()`. See [Encryption](/versions/4.x/encryption).
```php
$encrypted = encrypt('Hello World');
```

### decrypt()
The `decrypt()` function reads a value that was encrypted with `encrypt()`. It returns `false` when the value was changed or was encrypted with another key.
```php
$message = decrypt($encrypted);
```

### trans()
The `trans()` function returns a translated line for the current locale. The first part of the key is the language file and the rest is the key inside it. The second argument replaces the placeholders, and the third selects another locale. `__()` is a shorter name for the same function. See [Localization](/versions/4.x/localization).
```php
$message = trans('messages.welcome', ['version' => '4.13']);
```

### lang()
The `lang()` function returns the translator itself. Use it when you need more than one line of text, such as the current locale.
```php
$locale = lang()->getLocale();
```

### now()
The `now()` function returns the current date and time as a Carbon instance. You can pass a timezone. See [Datetime](/versions/4.x/datetime).
```php
$expiresAt = now()->addDays(7);

$dhakaTime = now('Asia/Dhaka');
```

### paginator()
The `paginator()` function builds the page links for the result of `paginate()` or `browse()`. Use it in a template. See [Pagination](/versions/4.x/entity-orm#pagination).
```html
[[! paginator($posts)->links() !]]
```

### old()
The `old()` function is a helper used to retrieve the old input value for a given key from the session. This is particularly useful in scenarios like form validation, where you want to repopulate form fields with the user's previously entered data after a validation failure.
```php
$value = old('email');
```
This will return the previously entered value for the input field with the key `email`, or null if no old value is found.
#### Example
```html
<input type="text" name="email" value="[[ old('email') ]]">
```
If the user previously entered `mahedi` and the form was submitted with errors, the input field will be repopulated with `mahedi` after the validation failure.

### fake()
The `fake()` function is a helper designed to create and return an instance of the Faker generator, which is used to generate fake data. This can be particularly useful for seeding a database with random data, testing, or generating sample data for development purposes.
```php
$faker = fake();
$name = $faker->name;
$email = $faker->email;
```
### route()
The `route()` function is a helper used to generate a full URL for a named route. It allows you to easily create links to specific routes in your application based on their name and any parameters they might require.
```php
$url = route('route.name', ['parameter1' => 'value1']);
```
This will return the full URL for the named route route.name, replacing any required parameters with the provided values.
#### Example
```php
// If you have a route named 'file' with a parameter 'id'
Route::get('/file/1', [FileController::class, 'index'])->name('file');

$url = route('file',1);
// The result might be something like 'http://example.com/file/1'
```

### config()
The `config()` function is a helper used to retrieve configuration values by key. It allows you to access values from the configuration files in your application, providing a centralized way to manage various settings.
```php
$value = config('app.name');
```
This retrieves the value associated with the `app.name` configuration key.
#### Example
If you have a configuration file `config/app.php` with the following content:
```php
return [
    'name' => 'My Application',
    'env' => 'local',
    'timezone' => 'UTC',
];
```
You can retrieve the value like this:
```php
$timezone = config('app.timezone', 'America/New_York'); // 'UTC'
```
If the key doesn’t exist, the default value is returned.

### cache()
The `cache()` function gives access to the cache. With no argument it returns the cache store, with a key it reads that item, and with an array it stores the items for the given number of seconds. See [Caching](/versions/4.x/caching).
```php
cache(['username' => 'Alice'], 60);

$username = cache('username', 'Guest');
```

### auth()
The `auth()` function gives access to authentication. With no argument it works with the default actor, and with a name it works with that actor. See [Authentication](/versions/4.x/authentication).
```php
$user = auth()->user();

$admin = auth('admin')->user();
```

### is_auth()
The `is_auth()` function is a helper used to check if a user is authenticated (i.e., logged in). It allows you to easily determine whether the current user has been authenticated through the application's authentication system.
```php
if (is_auth()) {
    // The user is logged in
}
```

### tap()
The `tap()` helper function allows you to perform actions on a value (typically a model instance) while always returning that value. This is especially useful when you want to execute side effects (like updates, logging, or mutations) without breaking method chaining or needing temporary variables.
```php
$tag = tap(
    Tag::find(1),
    function ($tag) {
        $tag->update([
            'name' => 'Aliba'
        ]);
    }
);

return $tag; // Returns the updated model instance
```

This pattern ensures that you can modify a value and still work with the original object without needing an extra line for returning it.

### with()
The `with()` helper passes a value through a callback and returns the callback's result. Unlike `tap()`, which always returns the original value, `with()` returns whatever the callback returns. If no callback is given, the value is returned unchanged.
```php
$total = with($order, fn($order) => $order->price * $order->quantity);

with(5);                      // 5
with(5, fn($n) => $n * 2);    // 10
```

### blank()
The `blank()` helper determines if a value is "blank". It is a safer alternative to `empty()`, because `0`, `0.0`, `'0'` and `false` are **not** blank.

The following are blank: `null`, empty or whitespace-only strings, empty arrays and empty `Countable` objects.
```php
blank('');            // true
blank('   ');         // true
blank(null);          // true
blank([]);            // true

blank('a');           // false
blank(0);             // false
blank('0');           // false
blank(false);         // false
```

### filled()
The `filled()` helper is the inverse of `blank()`.
```php
if (filled($request->input('name'))) {
    // name was provided
}

filled('');           // false
filled(0);            // true
```

### rescue()
The `rescue()` helper runs a callback and returns a default value if it throws, instead of letting the exception bubble up. The exception is written to the log unless you pass `report: false`.
```php
$config = rescue(fn() => json_decode($raw, flags: JSON_THROW_ON_ERROR), []);
```

The default can also be a closure. It receives the exception, and its return value is used.
```php
$price = rescue(
    fn() => $api->fetchPrice($sku),
    fn(Throwable $e) => $cachedPrice
);

// Do not log the exception
$value = rescue(fn() => risky(), 'fallback', report: false);
```
Only use `rescue()` for work where a fallback is genuinely acceptable, since it swallows the failure.

### retry()
The `retry()` helper runs a callback up to a given number of attempts and retries when it throws. If every attempt fails, the last exception is rethrown. The callback receives the current attempt number, starting at 1.

Parameters
- **times:** The maximum number of attempts. Must be at least 1.
- **callback:** The work to run. Receives the attempt number.
- **sleepMs:** Milliseconds to wait between attempts, or a closure that receives the attempt number and returns the delay (for backoff). Defaults to `0`.
- **when (optional):** A callback that receives the exception. Return `false` to stop retrying and rethrow immediately.

```php
$response = retry(3, fn() => $client->post($url, $payload), 200);

// Exponential backoff: 100ms, 200ms, 400ms
$response = retry(4, fn($attempt) => $client->get($url), fn($attempt) => 100 * (2 ** ($attempt - 1)));

// Only retry on timeouts
$response = retry(
    5,
    fn() => $client->get($url),
    500,
    fn(Throwable $e) => $e instanceof TimeoutException
);
```
This is especially useful inside `chunk()` / `chunkById()` callbacks that call external services.

### benchmark()
The `benchmark()` helper runs a callback once and reports how long it took and how much memory it used. It returns an array:

| Key | Description |
| --- | --- |
| `result` | The value returned by your callback |
| `time_ms` | Elapsed time in milliseconds |
| `memory_bytes` | Change in memory usage after the callback ran |
| `peak_memory_bytes` | Peak additional memory used while the callback ran |

```php
$report = benchmark(function () {
    User::query()->chunk(500, fn($users) => null);
});

echo "{$report['time_ms']} ms, peak {$report['peak_memory_bytes']} bytes";
```
It is handy for comparing approaches, for example `chunk()` against `cursor()` on a large table. Any exception thrown by the callback is not caught.

### base_path()
The `base_path()` function is a helper used to retrieve the base path of the application, with an optional path appended to it. It provides an easy way to get the root directory of your application, and optionally append additional subdirectories or files to the base path.
```php
$basePath = base_path();
// /var/www/html/doppar

$fullPath = base_path('storage/logs');
// /var/www/html/doppar/storage/logs
```
### base_url()
The `base_url()` function is a helper that retrieves the base URL of the application, with an optional path appended to it. This function is used to generate the full URL to your application, considering both the environment (e.g., local development, production) and any given subpath.
```php
$baseUrl = base_url();
// http://example.com

$fullUrl = base_url('images/logo.png');
// http://example.com/images/logo.png
```

### storage_path()
The `storage_path()` function is a helper that retrieves the storage path of the application, with an optional path appended to it. This function is used to generate the full path to the storage directory of your application, allowing you to easily access or store files in a consistent manner.
```php
// Get the base storage path
$storagePath = storage_path();

// Get the full storage path with a specific subdirectory or file
$fullPath = storage_path('uploads/images/logo.png');
```

### public_path()
The `public_path()` function is a helper that retrieves the public path of the application, with the option to append a specific path to it. This function is useful for determining the full path to the public directory of your application, enabling easier access to publicly accessible resources, such as assets, uploaded files, and other public files.
```php
// Get the base public path
$publicPath = public_path();

// Get the full public path with a specific subdirectory or file
$fullPath = public_path('images/logo.png');
```

### template_path()
The `template_path()` function is a helper that retrieves the application's template path, with an optional ability to append a specific subdirectory or file path. This function is particularly useful when dealing with application templates such as views, language files, and configuration files that are stored in the templates directory.
```php
// Get the base template path
$templatePath = template_path();

// Get the full resources path with a specific subdirectory or file
$fullPath = template_path('views/layouts/app.odo.php');
```

### client_path()
The `client_path()` function returns the path of `templates/client`, the directory that holds your frontend source files.
```php
$entry = client_path('js/app.js');
// /var/www/html/doppar/templates/client/js/app.js
```

### lang_path()
The `lang_path()` function returns the path of `templates/lang`, the directory that holds your language files.
```php
$messages = lang_path('en/messages.php');
// /var/www/html/doppar/templates/lang/en/messages.php
```

### config_path()
The `config_path()` function is a helper that retrieves the configuration path of the application, with an optional path appended to it. This function is used to generate the full path to the configuration directory of your application, allowing you to easily access or store configuration files in a consistent manner.
```php
// Get the base config path
$configPath = config_path();

// Get the full config path with a specific subdirectory or file
$fullPath = config_path('app.php');
```

### schema_path()
The `schema_path()` function is a helper designed to retrieve the application's schema path, with the ability to append a specific subdirectory or file path if necessary. This function is particularly useful for accessing the schema configuration, migration files, and other database-related files that are stored within the schema directory.
```php
// Get the base schema path
$schemaPath = schema_path();

// Get the full database path with a specific subdirectory or file
$fullPath = schema_path('migrations/');
```
### current_url()
The `current_url()` function returns the full URL of the current request, with its query string.
```php
$url = current_url();
// https://acme.example.com/dashboard?page=2
```

### current_domain()
The `current_domain()` function returns the host of the current request, without the scheme or path. A port is kept when it is not the standard one.
```php
$domain = current_domain();
// acme.example.com
```

### is_subdomain()
The `is_subdomain()` function checks whether the current request came to a subdomain of the given domain.
```php
if (is_subdomain('example.com')) {
    return redirect('/dashboard');
}
```

### extract_subdomain()
The `extract_subdomain()` function returns the subdomain of the current request, or `null` when there is none. It is useful for finding the tenant in a multi-tenant application.
```php
$tenant = extract_subdomain('example.com');
// acme
```

### enqueue()
The `enqueue()` function is a helper designed to generate the URL for assets (such as CSS, JavaScript, images, etc.) located in the public directory of the application. This function allows you to generate a full URL for assets, either with or without a secure (HTTPS) scheme, depending on the provided parameters.
```php
// Generate the URL for a public asset (e.g., CSS, JS, image)
$assetUrl = enqueue('assets/css/styles.css');

// Generate the URL for a public asset with a secure (HTTPS) scheme
$secureAssetUrl = enqueue('assets/js/app.js', true);
```
Generating a Secure (HTTPS) URL for a JavaScript File: If you want to load a JavaScript file over HTTPS:
```php
$jsUrl = enqueue('assets/js/app.js', true);
```

### vite()
The `vite()` function returns the script and style tags for one or more Vite entry files. It uses the development server while that is running, and the built files otherwise. In a template, the `#vite` directive does the same.
```html
[[! vite(['templates/client/js/app.js']) !]]
```

### vite_asset()
The `vite_asset()` function returns the URL of a single file that Vite handles, such as an image. It throws a `RuntimeException` when the file is not part of the build.
```html
<img src="[[ vite_asset('templates/client/images/logo.png') ]]" alt="Logo">
```

### abort()
The `abort()` function is a helper that allows you to immediately stop the current request and return an HTTP response with a specific status code and an optional message. This is particularly useful for handling error scenarios or preventing further processing when a certain condition is met.
```php
// Abort with a 404 Not Found status and an optional message
abort(404, 'Page not found');

// Abort with a 500 Internal Server Error status and a custom message
abort(500, 'Something went wrong on the server');
```
### abort_if()
The `abort_if()` function is a helper designed to automatically abort the request and send a specific HTTP status code with an optional message when a condition is true. It provides a shorthand way to handle conditional error situations and terminate the request early if a specific condition is met.
```php
// Abort the request if a condition is true
abort_if($userNotAuthenticated, 401, 'Unauthorized access');

// Abort the request if a file does not exist
abort_if(!file_exists($filePath), 404, 'File not found');
```

## Log Helpers
These are helper functions designed to simplify logging at different levels of severity. They utilize Doppar's built-in Log facade to log messages with various log levels. Each function accepts a payload (which can be any type of data) and logs it accordingly at the specified level.
```php
info('This is an info message.'); // Logs as info
warning('This is a warning message.'); // Logs as warning
error('This is an error message.'); // Logs as error
alert('This is an alert message.'); // Logs as alert
notice('This is a notice message.'); // Logs as notice
emergency('This is an emergency message.'); // Logs as emergency
critical('This is a critical message.'); // Logs as critical
debug('This is a debug message.'); // Logs as debug
```
### collect()
The `collect()` function is a helper designed to create a new instance of a Doppar Collection. It simplifies the process of creating and working with collections in your application. Collections allow you to work with arrays in a more expressive and fluent way, providing additional methods for filtering, transforming, and manipulating data.
```php
$collection = collect([1, 2, 3, 4]);
// Returns a Collection instance containing [1, 2, 3, 4]

$emptyCollection = collect(); // Returns an empty []
```

See some basic example of collection, how you can use it

### filter()
The `filter()` method allows you to filter a collection based on a given condition.

```php
$collection = collect([1, 2, 3, 4, 5, 6]);

// Filter to get only even numbers
$evenNumbers = $collection->filter(function ($value) {
    return $value % 2 === 0;
});

return $evenNumbers; // [2,4,6]
```
### map()
The map() method allows you to transform each item in the collection using a callback function.
```php
$collection = collect([1, 2, 3, 4]);

// Multiply each number by 2
$doubledNumbers = $collection->map(function ($value) {
    return $value * 2;
});

return $doubledNumbers;
```
### first()
The first() method retrieves the first item in the collection.
```php
// Create a collection of numbers
$collection = collect([10, 20, 30, 40]);

// Get the first item
$firstItem = $collection->first();

echo $firstItem; // Output: 10
```

See more example from [collection](https://doppar.com/versions/4.x/collections)

### delete_folder_recursively()
The `delete_folder_recursively()` function is a helper designed to delete a folder and all its contents, including subfolders and files. It performs a recursive deletion, ensuring that every file and folder inside the target folder is deleted before the folder itself is removed.
```php
// Delete a folder and its contents recursively
$result = delete_folder_recursively('/path/to/folder');
// Returns true on success, false on failure
```
### uuid()
The `uuid()` function is a helper designed to generate a UUID v4 (Universally Unique Identifier), which is a random 128-bit value represented as a string. UUIDs are commonly used for generating unique identifiers in distributed systems, databases, and APIs.

Generate a UUID v4 string
```php
$uuid = str()->uuid();
```
Using helper function
```php
$uuid = uuid();
// "f47ac10b-58cc-4372-a567-0e02b2c3d479"
```

### class_basename()
The `class_basename()` function returns the name of a class without its namespace. It accepts a class name or an object.
```php
$name = class_basename(App\Models\User::class);
// User
```

## String Helper function
Doppar provides a collection of global string helper functions in PHP. While many of these functions are integral to the framework’s internal operations, they are also available for use in your own projects whenever they prove usefull. All the string function, you can access it via global `str()` function or you can use `Phaseolies\Support\Facades\Str` facades

### mask()
The `mask()` function is a helper designed to mask parts of a given string while keeping a specified number of characters visible at the start and the end. This can be useful for hiding sensitive information (like credit card numbers, emails, or phone numbers) while displaying a portion of it for the user to verify.

Mask a credit card number except for the last four digits
```php
use Phaseolies\Support\Facades\Str;

$maskedCard = str()->mask('1234 5678 9876 5432', 4, 4, '*');
$maskedCard = Str::mask('1234 5678 9876 5432', 4, 4, '*');
```

Mask a phone number except for the first three and last four digits
```php
$maskedPhone = str()->mask('123-456-7890', 3, 4, '#');
$maskedPhone = Str::mask('123-456-7890', 3, 4, '#');
```
### Example
Masking Credit Card Numbers: To display only the last 4 digits of a credit card number for security reasons, you can use the mask() function:
```php
$maskedCard = str()->mask('1234 5678 9876 5432', 4, 4);
// Output: 1234***********5432
```
Masking Phone Numbers: For masking a phone number except for the first 3 and last 4 digits:
```php
$maskedPhone = str()->mask('123-456-7890', 3, 4, '#');
// Output: 123#####7890
```
Masking Email Addresses: To hide part of an email address except for the first and last characters:
```php
$maskedEmail = str()->mask('john.doe@example.com', 1, 1);
// Output: j******************m
```

### truncate()
The `truncate()` function is a helper designed to truncate a string to a specified maximum length. If the string exceeds this length, it appends a suffix (such as ellipsis ...) to indicate that the string has been shortened.
```php
$shortDescription = str()->truncate('This is a long description that should be shortened for previews.', 30, '... Read More');
$shortDescription = Str::truncate('This is a long description that should be shortened for previews.', 30, '... Read More');
// Output: "This is a long description tha... Read More"
```
### snake()
The `snake()` function is a helper designed to convert a camelCase string into a `snake_case` string. This is useful when you need to transform variable names, keys, or identifiers from camelCase (often used in programming) into `snake_case` (commonly used in database column names or URL routing).

Convert a camelCase string to `snake_case`
```php
$snakeString = str()->snake('camelCaseString');
// Output: 'camel_case_string'
```
### camel()
The `camel()` function is a helper designed to convert a `snake_case` string into a camelCase string. This is useful when you need to transform variable names, keys, or identifiers from `snake_case` (commonly used in databases or file names) into camelCase (often used in programming languages like JavaScript and PHP for variable names).

Convert a snake_case string to `camelCase`
```php
$camelString = str()->camel('snake_case_string');
// Output: 'snakeCaseString'
```

### random()
The `random()` function is a helper designed to generate a random alphanumeric string of a specified length. This is useful when you need to generate secure random tokens, passwords, or unique identifiers.

Generate a random alphanumeric string of default length 10
```php
$randomString = str()->random();
// Output: 'a1B2c3D4e5'
```

Generate a random alphanumeric string of a custom length (e.g., 8)
```php
$randomString = str()->random(8);
// Output: 'Xy7GzH8Q'
```
### isPalindrome()
The `isPalindrome()` function is a helper designed to check whether a given string is a palindrome. A palindrome is a word, phrase, or sequence that reads the same backward as forward (ignoring spaces, punctuation, and capitalization).

Check if a string is a palindrome
```php
$isPalindrome = str()->isPalindrome('racecar'); // Output: true
```

### countWord()
The `countWord()` function is a helper designed to count the number of words in a given string. This is useful when you need to determine the word count of a sentence, paragraph, or any text input.

Count the number of words in a string
```php
$wordCount = str()->countWord('This is a test sentence.'); // Output: 5
```

Count the number of words in a string with punctuation
```php
$wordCount = str()->countWord('Hello, world!'); // Output: 2
```

### title()
The `title()` function is a helper designed to convert a given string into title case, where the first letter of each word is capitalized, and the rest of the letters are in lowercase. This is commonly used for formatting titles or headings.

Convert a string to title case
```php
$title = str()->title("hello world"); // Returns "Hello World"
```

### slug()
The `slug()` function is a helper designed to generate a URL-friendly slug from a given string. A slug is typically used in URLs, where spaces and special characters are replaced with hyphens (or another separator), and all letters are converted to lowercase.

Generate a URL-friendly slug
```php
$slug = str()->slug("Hello World!"); // Returns "hello-world"
```

The word separator used in the slug. By default, this is a hyphen (-), but you can specify another separator if needed.
```php
$slug = str()->slug("Hello World!", '_'); // Returns "hello_world"
```

### contains()
The `contains()` function is a helper designed to check if a given string (the haystack) contains another string (the needle), performing a case-insensitive search.

Check if a string contains another string (case-insensitive)
```php
$contains = str()->contains("Hello World", "world"); // Returns true
```
### limitWords()
The `limitWords()` function is a helper designed to limit the number of words in a string. If the string contains more words than the specified limit, the function truncates the string and appends an optional ending suffix (such as ...).

Limit the number of words in a string
```php
$truncatedString = str()->limitWords("This is a test string", 3);
// Returns "This is a..."
```

The function returns the truncated string with a specified number of words and the optional suffix. If the string has fewer words than the specified limit, it remains unchanged.
```php
$truncatedString = str()->limitWords("This is a test string", 3);
// Returns "This is a..."

$truncatedString = str()->limitWords("Hello there, how are you?", 2, '...more');
// Returns "Hello there,...more"
```

### startsWith()
The `startsWith()` function is a helper designed to check if a given string (the haystack) starts with another string (the needle). This check is case-sensitive.
```php
$startsWith = str()->startsWith("Hello World", "Hello");
// Returns true

$startsWith = str()->startsWith("Hello World", "world");
// Returns false (case-sensitive)
```

### endsWith()
The `endsWith()` function is a helper designed to check if a given string (the haystack) ends with another string (the needle). This check is case-sensitive.
```php
$endsWith = str()->endsWith("Hello World", "World");
// Returns true

$endsWith = str()->endsWith("Hello World", "world");
// Returns false (case-sensitive)
```

### studly()
The `studly()` function is a helper designed to convert a given string into StudlyCase (also known as PascalCase), where the first letter of each word is capitalized, and there are no spaces or underscores between words.
```php
$studlyString = str()->studly("hello_world");
// Returns "HelloWorld"

$studlyString = str()->studly("convert_this_string_to_studly_case");
// Returns "ConvertThisStringToStudlyCase"
```

### reverse()
The reverse() function is a helper designed to reverse the characters in a given string while correctly handling multi-byte characters (such as characters in non-Latin alphabets or special symbols). This ensures that characters are reversed properly, without corrupting multi-byte sequences.
```php
$reversedString = str()->reverse("Hello World");
// Returns "dlroW olleH"
```

### after()
The `after()` function returns the portion of a string that appears after the first occurrence of a given substring.
```php
$text = "Hello, world!";
$result = str()->after($text, "Hello, ");
// Returns: "world!"
```
If the search term is not found, the original string is returned. If $search is an empty string, the full `$subject` is returned unchanged.

### before()
The `before()` function returns the portion of a string that appears before the first occurrence of a given substring.
```php
$text = "Hello, world!";
$result = str()->before($text, ", world!");
// Returns: "Hello"
```

If the search term is not found, the original string is returned. If $search is an empty string, the full `$subject` is returned unchanged.

### between()
The `between()` function extracts the substring between two specified values — the first occurrence of `$from` and the last occurrence of `$to` after it.
```php
$text = "Welcome [John] to Doppar!";
$result = str()->between($text, "[", "]");
// Returns: "John"
```

### isJson()
The `isJson()` function checks whether a given string is a valid JSON structure. It returns true if the string can be successfully parsed as JSON, and false otherwise.
```php
$jsonString = '{"name": "Alice", "age": 25}';
$result = str()->isJson($jsonString);
// Returns: true

$invalidString = "{name: Alice, age: 25}";
$result = str()->isJson($invalidString);
// Returns: false
```


### substr()
The `substr()` function returns part of a string. It counts characters and not bytes, so it is safe for any language.
```php
$part = str()->substr('Hello World', 0, 5);
// Returns "Hello"
```

### len()
The `len()` function returns the number of characters in a string.
```php
$length = str()->len('Doppar');
// Returns 6
```

### is()
The `is()` function checks whether a string matches a pattern. In the pattern, `*` stands for any text.
```php
$matches = str()->is('admin/*', 'admin/users');
// Returns true
```

### toUpper()
The `toUpper()` function changes a string to uppercase.
```php
$upper = str()->toUpper('doppar');
// Returns "DOPPAR"
```

### suffixAppend()
The `suffixAppend()` function adds a suffix and makes the first letter uppercase. A string that already ends with the suffix is returned unchanged.
```php
$class = str()->suffixAppend('user', 'Controller');
// Returns "UserController"
```

### removeSuffix()
The `removeSuffix()` function removes a suffix from the end of a string. A string that does not end with it is returned unchanged.
```php
$name = str()->removeSuffix('UserController', 'Controller');
// Returns "User"
```

### urlHarmonize()
The `urlHarmonize()` function changes every backslash in a path to a forward slash.
```php
$url = str()->urlHarmonize('images\\logo.png');
// Returns "images/logo.png"
```
