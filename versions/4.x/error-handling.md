---
title: Error Handling
description: Doppar Error Handling page
meta:
  - name: keywords
    content: Error Handling
---

## Error Handling
Error handling is a crucial aspect of web application development. It not only allows you to catch and handle potential errors gracefully but also ensures that users receive meaningful feedback when something goes wrong. In the Doppar framework, managing HTTP errors is seamless and allows you to customize responses to provide a better user experience.

Whether it’s handling unexpected server errors, invalid page requests, or custom HTTP responses, Doppar provides a flexible and intuitive system for managing these issues. By using tools like the `abort()` function, custom error pages, and HTTP status codes, you can ensure that your application responds in a way that makes sense for your users.

In this section, we'll explore how to handle HTTP exceptions, use custom error pages, and configure meaningful responses to various errors in Doppar.
## HTTP Exceptions
To handle error showing in browser is important. Now assume you want to redirect user a 404 page or showing any HTTP status page error. You can use `Phaseolies\Support\Facades\Abort` class or `abort` global helper function.
```php
use Phaseolies\Support\Facades\Abort;

Abort::abort(404);
```

Using `abort()` global helper function
```php
abort(404);
```
This will show the user 404 error page. You can also use `abort_if` to add extra condition.

```php
abort_if(auth()->id() === 1, 404);
```

## abort() with custom message and headers
You can pass your custom error message and headers as the second and third arguments in abort() function as follows
```php
abort(500, 'Server Error' , ['Header Key' => 'Header Value']);
```

This will throw `500` errors with `Server Error` client message including your providing headers.

## Custom HTTP Error Pages
If you want to use a custom error page, you need to create your error view file inside the `templates/views/errors` directory. For example, to create a custom 404 error page, you would name the file `404.Odo.php`, where `404` represents the HTTP status code. Once created, Doppar will automatically use your custom error page for the corresponding status code.

## Debug Error Pages
When `APP_DEBUG` is `true`, an unhandled exception in a web request shows an interactive debug page instead of your error view, with the failing source code, the stack trace, request and route details and a copyable Markdown report. Uncaught exceptions in the console are printed in color with the source around the failing line. Both are rendered by `doppar/faultline`, the error handling package that ships with Doppar.

## JSON Error Responses
AJAX requests and requests to `/api/*` routes get their errors as JSON, whether or not debug mode is on. While `APP_DEBUG` is `true`, the response also contains the file, line and stack trace of the exception.

## Custom Error Handlers
Doppar picks an error handler for each of three contexts: `cli` for the console, `json` for AJAX and API requests, and `web` for every other request. You can replace the handler of a context with `ErrorHandlerFactory::extend()`, usually from the `register()` method of a launcher:

```php
use App\Exceptions\SlackErrorHandler;
use Doppar\Faultline\Factory\ErrorHandlerFactory;

public function register(): void
{
    ErrorHandlerFactory::extend('web', SlackErrorHandler::class);
}
```

The handler must implement `Doppar\Faultline\Contracts\ErrorHandlerInterface`. To keep the default behavior and change only part of it, extend the default handler for that context: `Doppar\Faultline\Handlers\WebErrorHandler`, `JsonErrorHandler` or `CliErrorHandler`. For example, a `web` handler that overrides `renderDebug()` changes only the debug page and keeps your production error views.

Handlers registered by a launcher take effect once the launchers have run. An exception thrown earlier, while the environment or configuration is loading, is rendered by the default handler.
