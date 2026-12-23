---
title: Authentications
description: Doppar authentications page
meta:
  - name: keywords
    content: authentications, logout other devices, browser sessions, auth.session middleware, remember me, two-factor authentication
---

## Authentication
Authentication is a fundamental part of building secure web applications. It provides a reliable way to identify users, manage authenticated sessions, and control access to protected areas of your application. Doppar provides a complete authentication system that simplifies these common requirements while giving developers the flexibility to customize authentication flows to fit their application.

With [Foyer](/versions/4.x/doppar-foyer), Doppar can generate the routes, pages, and middleware needed to get started with user authentication. The framework itself provides a convenient Auth facade and auth() helper for handling common authentication operations such as verifying credentials, logging users in and out, retrieving the currently authenticated user, and managing persistent sessions with "Remember Me".

Authentication can be configured around one or multiple user types through Doppar's actor-based authentication system. Multiple actors allow applications to independently authenticate different types of users, such as regular users and administrators, while keeping their sessions, cookies, and authentication state isolated from one another.

For applications that require an additional layer of account protection, Doppar also provides built-in Two-Factor Authentication (2FA) support based on TOTP. This allows you to integrate authenticator apps, recovery codes, QR-code provisioning, and verification into your existing authentication workflow.

## Generate Scaffolding
To generate the authentication system, install [Doppar Foyer](/versions/4.x/doppar-foyer) and [register its launcher](/versions/4.x/doppar-foyer#register-launcher). Then run the following command in your terminal:
```bash
php pool auth:install
```
This adds a complete authentication system to your application, with pages in Ripple, React, Vue or Svelte:

- Login, registration and logout
- Password reset and email verification
- Two-factor authentication with recovery codes
- A dashboard to manage the profile, the password and the logged-in devices
- Middleware for route protection

## Model Configuration
The `runtime/config/auth.php` file in Doppar defines the actors and Entity models used for authentication.

By default, Doppar uses the `App\Models\User` model under an actor named `web`. However, if your application requires custom authentication logic or uses different user-related models (e.g., `Admin`, `Customer`, or `Member`), you can add additional actors accordingly.
```php
<?php

return [
    /*
    |--------------------------------------------------------------------------
    | Default Authentication Actor
    |--------------------------------------------------------------------------
    |
    | The actor that is used when calling Auth:: or auth() without specifying
    | an explicit actor name.
    |
    */
    'default' => 'web',

    /*
    |--------------------------------------------------------------------------
    | Authentication Actors
    |--------------------------------------------------------------------------
    |
    | Define every actor your application needs. Keep "session_key" values
    | unique across actors to prevent session collisions.
    |
    */
    'actors' => [

        'web' => [
            'model'       => App\Models\User::class,
            'session_key' => 'user',
        ],
    ],
];
```

## Custom Login Functionality
Doppar's authentication system allows you to easily verify user credentials and establish a login session. Doppar provides `Phaseolies\Support\Facades\Auth` to create authentication functionalitis. Call the `try()` method and pass in the validated credentials. This will check if the credentials match an existing user and log them in if successful.
```php
<?php

namespace App\Http\Controllers\Auth;

use Phaseolies\Http\Request;
use Phaseolies\Support\Facades\Auth;
use App\Http\Controllers\Controller;

class LoginController extends Controller
{
    public function login(Request $request)
    {
        $request->sanitize([
            'email' => 'required|email|min:2|max:100',
            'password' => 'required|min:2|max:20',
        ]);

        if (Auth::try($request->passed())) {
            // User is logged in
        }
    }
}
```

## Auth Via Remember Me
If you want to create auth using remember me, then you just need to pass, true as the second parameter in try method like
```php
if (Auth::try($request->passed(), true)) {
    // User is logged in
}
```

## Auth using login()
In addition to logging in users with credentials, Doppar allows you to authenticate a user directly using a user object. This is useful in cases such as after user registration, social login, or admin impersonation features.
```php
if (Auth::login($user)) {
    // User is logged in
}
```
In this example:
- The login() method accepts a valid user object.
- It sets the user as the currently authenticated user and establishes a session.

This approach bypasses credential checking since you're explicitly assigning the user object.

You can also use login() via remember_token by passing true as the second argument.
```php
if (Auth::login($user, true)) {
    // User is logged in with remember_token token
}
```
## Auth using loginUsingId()
The `loginUsingId()` method allows you to log in a user by their primary key (usually the id). This is particularly useful when you already know the user's ID and want to authenticate them directly—without querying for the full user object first.

This method also creates a persistent login by storing the user's session.

```php
if (Auth::loginUsingId($user->id)) {
    // User is logged in
}
```

## Auth using onceUsingId()
This method logs in a user for a single request only, meaning authentication is not stored in the session or cookies.
```php
if (Auth::onceUsingId(1)) {
    // User is logged in
}
```

## Custom Authentication Key
In some applications, authentication is not based on `email` but instead uses a mobile number or username. By default, Doppar uses `email` and `password` for authentication. However, you can change this behavior by overriding the `getAuthKeyName()` method in your User model.
```php
/**
 * Get the authentication key name used for identifying the user.
 *
 * @return string
 */
public function getAuthKeyName(): string
{
    return "username";
}
```
Now, instead of logging in with an `email`, Doppar will use the `username` field for authentication.

## Logout
To destroy user session, simply call logout function.

```php
<?php

namespace App\Http\Controllers\Auth;

use Phaseolies\Http\Request;
use Phaseolies\Support\Facades\Auth;
use App\Http\Controllers\Controller;

class LoginController extends Controller
{
    public function logout()
    {
        Auth::logout();
    }
}
```

## Logging Out Other Devices
A user who suspects their account is in use somewhere else, or who just changed their password, can sign out of every other browser and device while staying signed in on the current one. Ask for their current password to confirm, then call `logoutOtherDevices()`:

```php
<?php

namespace App\Http\Controllers;

use Phaseolies\Http\Request;
use Phaseolies\Support\Facades\Auth;

class SecurityController extends Controller
{
    public function logoutOtherDevices(Request $request)
    {
        if (!Auth::logoutOtherDevices($request->password)) {
            return back()->withErrors(['password' => 'The password is incorrect.']);
        }

        return back()->with('status', 'You have been signed out of your other devices.');
    }
}
```

`logoutOtherDevices()` returns `false` when no user is signed in or the password is wrong, and changes nothing in that case. Otherwise it:

- **Re-hashes the password.** The password itself does not change, but every other session was signed in with the old hash, so it is no longer accepted.
- **Replaces the remember-me token.** Other devices cannot sign back in from their remember-me cookie. If the current device holds a valid remember-me cookie, it gets a new one and stays remembered. A cookie that is invalid or out of date is removed instead, so it never earns a new token.
- **Keeps the current device signed in.**
- **Deletes the other sessions immediately** when you use the [database session driver](/versions/4.x/session#database-driver), which records the user of each session.

### Checking Sessions on Every Request
With the `file` and `cookie` drivers, the other devices' sessions still exist after `logoutOtherDevices()`. They are signed out the next time they make a request, by the `AuthenticateSession` middleware. Register it in the `web` middleware group of `src/Http/Gateway.php`, so it runs before `auth`:

```php
public $middlewareGroups = [
    'web' => [
        \Phaseolies\Middleware\CsrfTokenMiddleware::class,
        \Phaseolies\Middleware\AuthenticateSession::class,
    ],
    'api' => [],
];
```

The middleware compares the password the session was signed in with to the user's current password. A session that no longer matches is signed out, and the request carries on as a guest, so the `auth` middleware of a protected route sends it to the login page.

This also signs a user out of their other devices whenever their password changes, for example after a password reset. The device that changed the password stays signed in when it saves the new password through the model, with `save()` or `update()`, on any instance of the user, including when a model hook hashes the new password before it is written. Its other requests that are running at the same time stay signed in too, and so does the device when a surrounding database transaction rolls the change back.

If you change the password with a query instead, which bypasses the model, call `refreshSessionFingerprint()` after the change to keep the current device signed in. It reads the user's password from the database. Another request of this device that checks the session between the query and that call can still be signed out, so prefer the model:

```php
User::where('id', auth()->id())
    ->update([
        'password' => Hash::make($request->password)
    ]);

auth()->refreshSessionFingerprint();
```

The middleware does not read the password from the database by itself. A password that changed there while a request was running may have been changed by another device that is signing this one out, and the middleware must not keep this device signed in.

The middleware identifies the password a session was signed in with by a fingerprint keyed with your `APP_KEY`. Changing `APP_KEY` therefore signs every session out on routes that use the middleware, just as it already makes encrypted cookies, including remember-me cookies, unreadable.

> **Note:** The middleware is optional with the `database` driver, which deletes the other sessions immediately. Registering it anyway also covers password changes made outside `logoutOtherDevices()`.

Sessions that were signed in before the middleware was registered do not record which password they were signed in with, so registering it signs them out on their next request. Only the sign-in ends: the rest of the session's data, such as a shopping cart, is kept. A device with a valid remember-me cookie is signed straight back in, so only users who did not choose "Remember Me" have to sign in again. A remember-me cookie that `logoutOtherDevices()` has replaced does not sign the device back in.

When the same user is signed in to several actors on one device, for example `web` and `admin`, `logoutOtherDevices()` on any of them keeps all of them signed in on this device, including an actor that is signed in only by its remember-me cookie. Other requests of this device that are running at the same time stay signed in too.

> **Note:** Keeping running requests signed in needs a session driver that stores sessions on the server: `file` or `database`. With the `cookie` driver the session lives in the browser, so a request already on its way with the old cookie cannot see the new fingerprint and is signed out.

A remember-me cookie that is out of date, for example because the user chose "Remember Me" on another device since, signs out only the device that sends it. The user's other devices are not affected.

### Listing a User's Devices
With the `database` driver, `sessions()` returns the devices the signed-in user is currently signed in on, most recently active first:

```php
$sessions = auth()->sessions();

// [
//     ['ip_address' => '203.0.113.9', 'user_agent' => 'Mozilla/5.0 ...', 'last_activity' => 1730700000, 'is_current' => true],
//     ['ip_address' => '198.51.100.4', 'user_agent' => 'Mozilla/5.0 ...', 'last_activity' => 1730690000, 'is_current' => false],
// ]
```

Session IDs are never returned, because a session ID is enough to act as the user. With other drivers, `sessions()` returns an empty array.

```html
#foreach (auth()->sessions() as $session)
    <li>
        [[ $session['user_agent'] ?? 'Unknown device' ]] · [[ $session['ip_address'] ]]
        #if ($session['is_current']) (this device) #endif
    </li>
#endforeach
```

### Other Actors
The database driver records the user of the **default** actor only. For any other actor, `logoutOtherDevices()` still re-hashes the password and replaces the remember-me token, and the `AuthenticateSession` middleware signs the other devices out, but no session is deleted immediately and `sessions()` is empty. Apply the middleware to such an actor's routes with its name:

```php
#[Route(uri: 'admin/dashboard', middleware: ['is_admin', 'auth.session:admin'])]
```

after registering the alias in `src/Http/Gateway.php`:

```php
'auth.session' => \Phaseolies\Middleware\AuthenticateSession::class,
```

Here `is_admin` stands for your own middleware that checks `Auth::actor('admin')->check()`. `auth.session` only signs out a stale session, it does not block guests, and the default `auth` middleware accepts a user of **any** actor. The last middleware in the list runs first, see [Middleware Order](middleware#middleware-order).

### Custom Password and Remember Token Columns
`logoutOtherDevices()` writes the password and remember token columns directly, so it works even when they are not in the model's `$creatable` list, and model hooks do not run. If your users table names them differently, override these methods on your model:

```php
public function getAuthPasswordName(): string
{
    return 'password_hash';
}

public function getRememberTokenName(): string
{
    return 'remember_me_token';
}
```

`getAuthPassword()` and `getRememberToken()` read these attributes, so overriding the name methods is enough. If your model overrides `getAuthPassword()` to read the password from another attribute, override `getAuthPasswordName()` to name that attribute as well. Otherwise `logoutOtherDevices()` throws a `LogicException` before writing anything, so it never writes the new hash to the wrong column.

## Get Authenticated User Data
To get the current authenticated user data, Doppar has `Auth::user()` method and `auth()` helper. Simply call

Using the Auth facade
```php
use Phaseolies\Support\Facades\Auth;

Auth::user();
```

Using the `auth()` helper
```php
auth()->user();
```

From the current request instance
```php
$request->user();
```

Using the `request()` helper
```php
request()->user();
```

Alternatively, using `auth()` directly from request
```php
request()->auth();
```
Each of these methods returns the current authenticated user object, allowing you to access properties like `$user->name`, `$user->email`, etc.

## Multi Actor Authentication
Doppar supports multiple authentication actors, allowing different user types — such as regular users and administrators — to be authenticated independently within the same request. Each actor maintains its own session, remember-me cookie, and user cache, so logging out of one actor never affects another.

This is useful for applications that have:
- A public-facing user area and a separate admin panel
- Multiple user roles stored in different database tables
- API consumers and web users authenticated differently

### Configuring Actors
Open `runtime/config/auth.php` and declare each actor under the `actors` key. Every actor requires a `model` (the Entity class) and a `session_key` (a unique string used to store the user's ID in the session).
```php
<?php

return [
    /*
    |--------------------------------------------------------------------------
    | Default Authentication Actor
    |--------------------------------------------------------------------------
    |
    | The actor that is used when calling Auth:: or auth() without specifying
    | an explicit actor name.
    |
    */
    'default' => 'web',

    /*
    |--------------------------------------------------------------------------
    | Authentication Actors
    |--------------------------------------------------------------------------
    |
    | Define every actor your application needs. Keep "session_key" values
    | unique across actors to prevent session collisions.
    |
    */
    'actors' => [

        'web' => [
            'model'       => App\Models\User::class,
            'session_key' => 'user',
        ],

        'admin' => [
            'model'       => App\Models\Admin::class,
            'session_key' => 'admin_user',
        ],

    ],
];
```

You can add as many actors as your application needs. Each actor is fully isolated — its own session slot, its own remember-me cookie, and its own user cache.
### Using Actors
Doppar gives you three equivalent ways to target an actor. All of them resolve the same underlying instance — use whichever reads most naturally in context.

Default actor (web) — all three are equivalent
```php
Auth::check();

auth()->check();

auth('web')->check();
```

Named actor via helper shorthand
```php
auth('admin')->check();
```

Named actor via the Auth facade — explicit fluent form
```php
Auth::actor('admin')->check();

Auth::actor('admin')->user();

Auth::actor('admin')->user()->name;
```

Named actor via helper and facade are identical
```php
auth('admin')->user()->name;

Auth::actor('admin')->user()->name;
```

All authentication methods (try, `login`, `loginUsingId`, `onceUsingId`, `check`, `user`, `id`, `logout`, `viaRemember`, `can` etc.) are available on every actor.

### Multi Actor Login
Attempt login on the admin actor:

```php
if (auth('admin')->try($request->passed())) {
    return redirect()->route('admin.dashboard');
}
```

Or Log in a user object on the admin actor:
```php
auth('admin')->login($adminUser);
```

Now you can get the admin actor's authenticated user:
```php
$admin = auth('admin')->user();
Auth::actor('admin')->user();
```

### Actor-Scoped Sessions and Cookies
Each actor writes its state to separate, namespaced session keys and cookies so that actors can never interfere with one another:
| Concern | Web actor | Admin actor |
|---|---|---|
| Session user ID | `user` | `admin_user` |
| User cache | `cache_auth_web` | `cache_auth_admin` |
| Via-remember flag | `auth_via_remember_web` | `auth_via_remember_admin` |
| Remember-me cookie | `remember_doppar_web_<hash>` | `remember_doppar_admin_<hash>` |
| 2FA pending user | `2fa_web_user_id` | `2fa_admin_user_id` |
| 2FA remember flag | `2fa_web_remember` | `2fa_admin_remember` |
| Password fingerprint | `password_hash_web` | `password_hash_admin` |

### Logging Out of a Specific Actor
Log out of the admin actor only — web actor session is untouched

```php
auth('admin')->logout();
```

Or via the Auth facade:

```php
Auth::actor('admin')->logout();
```

## Multi Actor Login Example
Here is a complete example of an admin login controller using a dedicated actor:
```php
<?php

namespace App\Http\Controllers\Admin\Auth;

use Phaseolies\Http\Request;
use App\Http\Controllers\Controller;

class AdminLoginController extends Controller
{
    public function login(Request $request)
    {
        $request->sanitize([
            'email'    => 'required|email|min:2|max:100',
            'password' => 'required|min:2|max:20',
        ]);

        $remember = (bool) $request->input('remember');

        if (auth('admin')->try($request->passed(), $remember)) {
            return redirect()->route('admin.dashboard');
        }

        return back()->withErrors(['email' => 'Invalid admin credentials.']);
    }

    public function logout()
    {
        Auth::actor('admin')->logout();
    }
}
```

## Two Factor Authentication
Doppar Framework provides a robust, secure, and developer-friendly implementation of Two-Factor Authentication (2FA) to enhance user account protection. Built on top of industry standards such as `TOTP (Time-Based One-Time Password Algorithm)`, this module allows seamless integration of 2FA into any user-based application using the framework.

- Secure TOTP secret generation using Base32 encoding.
- QR code provisioning URI generation, allowing users to easily set up 2FA with authenticator apps like Google Authenticator, Microsoft Authenticator, or Authy.
- Encryption of secrets and recovery codes using the framework's built-in Crypt facade for at-rest security.
- Recovery code management, including automatic validation and regeneration.
- Clock abstraction via `Psr\Clock\ClockInterface` to ensure consistent TOTP timing, testability, and future extensibility.
- Custom verification logic that supports both OTP and backup codes.
- Full integration with the framework's Auth system, ensuring smooth 2FA flows during login.

This system is designed with flexibility and developer ergonomics in mind. You can easily extend, override, or integrate this trait into your authentication workflow while relying on secure defaults.

In the sections that follow, we’ll explore how to enable, disable, verify, and customize 2FA for users within your Doppar-powered application.

### Activating Two-Factor Authentication
Before initiating two-factor verification, it’s essential to determine whether the user has 2FA enabled. This check helps ensure that only users with an active 2FA configuration are prompted to complete the additional authentication step. The following example demonstrates how to conditionally redirect users to the 2FA verification page after a successful login.
```php
if (Auth::enableTwoFactorAuth()) {
    // Activated Two-Factor Authentication
}
```
By performing this check, you can maintain a secure and user-aware authentication flow that integrates seamlessly with the rest of your application.

### Disable Two-Factor Authentication
When a user no longer wishes to use two-factor authentication, or during account recovery scenarios, the 2FA credentials can be removed from their account securely. The `disableTwoFactorAuth()` method clears both the encrypted secret and recovery codes associated with the current authenticated user.

Here’s how to disable 2FA:
```php
Auth::disableTwoFactorAuth();
```

This method will:
- Remove the user's TOTP secret
- Remove any existing recovery codes
- Persist the changes to the database

Use this action in settings or security management screens where users can manage their authentication preferences.

### Verify Two-Factor Authentication Code
The `verifyTwoFactorCode(string $code)` method is responsible for validating a user’s Time-based One-Time Password (TOTP) during the two-factor authentication process. This ensures that the submitted code matches the one generated from the user's encrypted secret using the current time window.

This method is typically used after a user submits their 2FA code during login.
```php
if (Auth::verifyTwoFactorCode($request->code)) {
    // Code is valid, complete login
}

// Submitted code is invalid
```

It also returns `false` when no login is waiting for a code, for example because the session expired. `completeTwoFactorLogin()` does the same, so send the user back to the login page in that case.

Key Points:
- The method decrypts the user's stored TOTP secret.
- It uses the current time (via ClockInterface) to verify the provided code.
- Accepts a small time window drift for better UX (e.g., ±30 seconds).
- Returns true if the code is valid, otherwise false.

Use this method as part of your 2FA verification controller or middleware to authenticate users securely.

### Verify Recovery Code
The `verifyRecoveryCode($user, $code)` method allows users to authenticate using one of their previously generated 2FA recovery codes. This is especially useful when the user loses access to their TOTP device (e.g., phone or authenticator app).
```php
if (Auth::verifyRecoveryCode($user, $request->code)) {
    // Recovery code is valid, complete login
}

// Recovery code is invalid
```

How it Works:
- Checks if the user has recovery codes stored.
- Decrypts and compares each recovery code (case-insensitive and whitespace-trimmed) with the user’s input.
- If a match is found:
  - The code is consumed (removed from the list).
  - The updated list is re-encrypted and saved.
  - Returns true for successful verification.
- If no match is found, or no codes exist, returns false.

> Security Note: Each recovery code is single-use by design to prevent replay attacks. Once a code is used, it is permanently removed from the user's account.

### Generate New Recovery Codes
The `generateNewRecoveryCodes()` method creates a fresh set of backup recovery codes for the currently authenticated user. These codes provide an alternative way to access the account if the user loses access to their two-factor authentication device.
```php
$recoveryCodes = Auth::generateNewRecoveryCodes();

// Display or provide these codes securely to the user
foreach ($recoveryCodes as $code) {
    //
}
```
Recovery codes are one-time use only and should be stored securely by the user. Generating new codes invalidates all previously issued codes.

### Determine 2FA Status
The `hasTwoFactorEnabled($user)` method determines whether a given user currently has two-factor authentication enabled by checking the presence of their encrypted 2FA secret.
```php
if (Auth::hasTwoFactorEnabled($user)) {
    // 2FA is enabled for this user
} else {
    // 2FA is not enabled
}
```

### Complete Two-Factor Authentication 
The `completeTwoFactorLogin()` method finalizes the 2FA login process after successful verification of the one-time password or recovery code. It authenticates the user into the application and manages session state accordingly.
```php
if (Auth::completeTwoFactorLogin()) {
    // User is fully authenticated, redirect to dashboard
}
```

This method is typically called immediately after verifying a valid 2FA code to establish a fully authenticated user session.

> **Note:** API requests that use tokens skip the two-factor challenge when they call `Auth::try()` or `Auth::login()`. API requests with a session, such as those of [Flarion's SPA authentication](/versions/4.x/doppar-flarion#spa-authentication), must complete it.

### 2FA with "Remember Me"
This example demonstrates how to perform user authentication with optional "remember me" functionality and enforce two-factor authentication if enabled.
```php
if (Auth::try($request->passed(), $remember)) {
    if (Auth::hasTwoFactorEnabled($user)) {
        // Redirect to 2FA verification if enabled
    }

    // Successful login without 2FA
}
```
`Auth::try()` attempts to authenticate the user with the provided credentials and optionally sets a persistent login cookie if `$remember` is true. This approach ensures that users with two-factor authentication enabled are required to complete the additional security step while still supporting “remember me” for convenience.

### Generate QR Code
The `generateTwoFactorQrCode(string $qrCodeUrl)` method generates a QR code image that encodes the TOTP provisioning URI. This QR code can be scanned by authenticator apps (such as Google Authenticator or Authy) to set up two-factor authentication for the user’s account.
```php
$qrCodeSvg = Auth::generateTwoFactorQrCode($totp->getProvisioningUri());

// Output or embed $qrCodeSvg in your view for the user to scan
```

Generates the QR code as an SVG markup string by default, ensuring high-quality scalable graphics. This method is essential for presenting users with a simple way to enroll their authenticator apps during the 2FA setup process.