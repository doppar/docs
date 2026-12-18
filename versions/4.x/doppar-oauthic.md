---
title: Doppar OAuthic
description: Socialite-style OAuth 2.0 authentication package for Doppar
meta:
  - name: keywords
    content: OAuth, OAuth2, Socialite, Authentication, PHP, Doppar
---

## OAuthic

Doppar OAuthic is a modern, extensible authentication package that simplifies OAuth 2.0 integration in Doppar Framework. In addition to traditional, form-based authentication, Doppar OAuthic offers a clean, convenient interface for authenticating users via popular OAuth providers such as `Google`, `GitHub`, and `LinkedIn`. It also supports custom drivers, giving you full control over provider integrations.

Whether you're building a microservice, a SaaS product, or integrating with social platforms, Doppar OAuthic makes OAuth 2.0 secure, consistent, and easy to implement.

## Features

- **OAuth 2.0 Authentication** – Simple integration with major providers
- **Extensible Driver System** – Supports custom providers with ease
- **Customizable Flow** – Fine-tune redirect URLs, token exchange, and user info
- **State Verification** – Every sign-in is tied to the session that started it

## Installation

To get started with `OAuthic`, use the composer package manager to add the package to your doppar project's dependencies:

```bash
composer require doppar/oauthic
```

## Configuration
Before using Doppar OAuthic, you'll need to define the credentials for the OAuth providers your application intends to use. These credentials are typically obtained by registering your application with each provider's developer portal (e.g., Google Cloud Console, GitHub Developer Settings, or LinkedIn Developer Portal).

#### Creating the Configuration File
Doppar OAuthic does not come with a pre-generated config file out of the box. You must manually create a configuration file at
`runtime/config/oauthic.php`.

This file should return an associative array of your provider settings, where each key corresponds to a supported provider (e.g., google, github, linkedin). Below is an example structure using environment variables for sensitive credentials:
```php
<?php

return [
    'google' => [
        'client_id' => env('GOOGLE_CLIENT_ID'),
        'client_secret' => env('GOOGLE_CLIENT_SECRET'),
        'redirect' => env('GOOGLE_REDIRECT_URI'),
    ],
    'github' => [
        'client_id' => env('GITHUB_CLIENT_ID'),
        'client_secret' => env('GITHUB_CLIENT_SECRET'),
        'redirect' => env('GITHUB_REDIRECT_URI'),
    ],
    'linkedin' => [
        'client_id' => env('LINKEDIN_CLIENT_ID'),
        'client_secret' => env('LINKEDIN_CLIENT_SECRET'),
        'redirect' => env('LINKEDIN_REDIRECT_URI'),
    ]
];
```
> `Note:` The configuration keys (google, github, linkedin, etc.) must match the driver name you pass to `OAuthic::driver()` in your application.

Need support for custom drivers? Simply add another key with your own identifier, and provide the necessary OAuth credentials in the same format.

## Authentication
Doppar OAuthic provides a simple and fluent API for authenticating users with OAuth 2.0 providers such as GitHub, Google, and LinkedIn. The process typically involves two routes:

- Redirecting the user to the provider's authorization page
- Handling the callback and retrieving the authenticated user's details

### Redirect to the OAuth Provider
You initiate the OAuth flow by redirecting the user to the provider's login/consent screen:
```php
<?php

namespace App\Http\Controllers;

use Phaseolies\Support\Router\Attributes\Route;
use Doppar\OAuthic\OAuthic;

class OAuthController extends Controller
{
    #[Route(uri: 'redirect', name: 'oauth.redirect')]
    public function redirect()
    {
        return redirect(OAuthic::driver('github')->redirect());
    }
}
```

### Handle the Callback and Retrieve User Info
After the user authenticates and approves access, the provider will redirect them back to your application. You can then retrieve the authenticated user's details:

```php
<?php

use Doppar\OAuthic\OAuthic;
use Phaseolies\Support\Facades\Auth;

class OAuthController extends Controller
{
    #[Route(uri: 'callback', name: 'oauth.callback')]
    public function callback()
    {
        $provider = OAuthic::driver('github')->user();

        $provider->getId();       // Provider user ID
        $provider->getName();     // Full name
        $provider->getEmail();    // Email address
        $provider->getAvatar();   // Profile picture URL
        $provider->getRaw();      // Values above plus every field the provider returned
        $provider->getProviderName(); // "github"

        // Save or Update the user

        // Now login
        Auth::login($user);
    }
}
```

> `Note:` `getEmail()` returns `null` when the provider shares no email address, or says the address is not verified. Check for it before you look up or create a user by email.

### State Verification
`redirect()` creates a random `state`, keeps it in the session and adds it to the provider's URL. When the provider sends the user back, `user()` compares the two and throws an `InvalidStateException` when they do not match. This stops an attacker from signing somebody else in with a link of their own. Each state works only once.

The redirect and the callback must therefore share a session. Always send the user to the URL returned by `redirect()`, as `getAuthUrl()` alone carries no state. Keep the session cookie's `same_site` option at `lax`, because with `strict` the browser does not send the cookie when the provider redirects back.

### Handling Failures
When the user cancels, the state does not match, or the provider refuses the request, `user()` throws an `AuthException`. `InvalidStateException` extends it, so one `catch` covers every case:

```php
use Doppar\OAuthic\OAuthic;
use Doppar\OAuthic\Exceptions\AuthException;

try {
    $provider = OAuthic::driver('github')->user();
} catch (AuthException $e) {
    return redirect('/login')->withError('We could not sign you in. Please try again.');
}
```

## Stateless Mode
The `stateless()` method disables session-based state verification. This is useful for APIs and applications that do not rely on cookie-based sessions. Call it on both steps:
```php
use Doppar\OAuthic\OAuthic;

$url = OAuthic::driver('github')->stateless()->redirect();

$provider = OAuthic::driver('github')->stateless()->user();
```

> `Warning:` Without the state, OAuthic cannot tell who started the sign-in. Use stateless mode only when your client creates and checks a `state` itself.

## Custom Provider Integration
Doppar OAuthic is built to be extensible, allowing you to register and authenticate with any custom OAuth 2.0 provider. Whether you're integrating with an internal SSO service or a third-party identity provider not officially supported, you can define your own driver.

### Registering Custom Provider
To register your custom provider class, use the `OAuthic::extend()` method. A common place to do this is within your `App\Providers\AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Phaseolies\Providers\ServiceProvider;
use Doppar\OAuthic\OAuthic;
use App\OAuth\Providers\CustomProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot(): void
    {
        OAuthic::extend('custom', CustomProvider::class);
    }
}
```
Once registered, you can use your driver just like the built-in ones:
```php
OAuthic::driver('custom')->redirect();
```

Make sure to add your custom provider’s credentials to `runtime/config/oauthic.php`:
```php
'custom' => [
    'client_id' => env('CUSTOM_CLIENT_ID'),
    'client_secret' => env('CUSTOM_CLIENT_SECRET'),
    'redirect' => env('CUSTOM_REDIRECT_URI'),
],
```

## Custom Provider Class
Your custom provider class should extend `Doppar\OAuthic\Drivers\AbstractProvider`, which defines the structure and base functionality for all OAuth drivers. By extending this class, you gain access to shared behavior such as handling access tokens, managing scopes, and preparing HTTP requests using the built-in Axios client.

State verification works for custom providers as well: return the authorization URL without a `state`, and `redirect()` adds it. The authorization code is exchanged with a form-encoded `grant_type=authorization_code` request. Override `getTokenFields()` or `getTokenHeaders()` if your provider expects something else; with a JSON `Content-Type` header the fields are sent as JSON.

To support a fully functional OAuth 2.0 flow, your custom provider must implement the following methods:
```php
<?php

namespace App\OAuth\Providers;

use Doppar\OAuthic\User;
use Doppar\OAuthic\Drivers\AbstractProvider;

class CustomProvider extends AbstractProvider
{
    /**
     * Separator used when joining multiple scopes.
     *
     * @var string
     */
    protected string $scopeSeparator = " ";

    /**
     * Get the Custom authorization URL to redirect the user to.
     *
     * @return string
     */
    #[\Override]
    public function getAuthUrl(): string
    {
        //
    }

    /**
     * Get the Custom token endpoint URL.
     *
     * @return string
     */
    #[\Override]
    public function getTokenUrl(): string
    {
        //
    }

    /**
     * Fetch the authenticated user's data from Custom using the access token.
     *
     * @param string $token
     * @return array
     */
    #[\Override]
    public function getUserByToken(#[\SensitiveParameter] string $token): array
    {
        return $this->getWithToken('https://sso.example.com/userinfo', $token);
    }

    /**
     * Map the raw Custom user array to a standardized User object.
     *
     * @param array $user
     * @return \Doppar\OAuthic\User
     */
    #[\Override]
    public function mapUserToObject(array $user): User
    {
        return new User([
            //
        ]);
    }
}
```

`getWithToken()` sends the access token as a `Bearer` header, returns the decoded JSON and throws an `AuthException` when the request fails. Prefer it over calling `Axios` directly, because `Axios` keeps the headers of a request and would send the user's token along with later requests.

By following this structure, you ensure that your custom provider integrates seamlessly with the rest of Doppar OAuthic and behaves just like the built-in drivers (google, github, linkedin).