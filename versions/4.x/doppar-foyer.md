---
title: Foyer
description: Add login, registration, password reset, two-factor authentication and an account dashboard to a Doppar application, with Ripple, React, Vue or Svelte pages.
meta:
  - name: keywords
    content: foyer authentication scaffolding login registration two-factor recovery codes password reset email verification dashboard ripple inertia react vue svelte
---

## Foyer

Foyer gives a Doppar application everything around the login: registration, login, password reset, email verification, two-factor authentication with recovery codes, and a dashboard where people manage their profile, their password and the devices they are logged in on.

You choose how the pages are built. With **Ripple** they are Odo templates and PHP components, and need no Node.js or build step. With **Inertia** they are written in **React**, **Vue** or **Svelte** with TypeScript. All four look the same and work the same, because they share one stylesheet and the same PHP classes for everything that matters to security.

Foyer is an installer, not a dependency you have to work around. It writes the code into your application, where you can read it, change it and test it. Nothing in your application refers to the package afterwards, and updates to Foyer never change what you already have.

## Installation
You may install Foyer via the composer require command:
```bash
composer require doppar/foyer
```

### Register Launcher
Next, register the Foyer launcher so that Doppar knows its command. Open your `runtime/config/app.php` file and add the `FoyerLauncher` to the launchers array:
```php
'launchers' => [
    // Other launchers
    \Doppar\Foyer\FoyerLauncher::class,
],
```

### Run the Installer
Now run the installer. It asks whether you want Ripple or Inertia, which frontend framework to use with Inertia, and whether people have to confirm their email address:
```bash
php pool auth:install
```

It installs Ripple or the [Inertia Bridge](/versions/4.x/doppar-inertia-bridge) when your application does not have it yet, and offers to run the migrations and to build the pages. When it is done, start the server and open `/register`.

To skip the questions, for example in a script, name the pages you want:
```bash
php pool auth:install vue --verify-email --no-interaction
```

Without questions the installer does not run the migrations or build the pages. It tells you which commands are left.

| Argument or option | Description |
| --- | --- |
| `stack` | `ripple`, `react`, `vue` or `svelte` |
| `--verify-email` | Ask people to confirm their email address |
| `--force` | Overwrite files that already exist |

### Routes
The routes are `#[Route]` attributes on the controllers, so there is no route file to load. List them with `php pool route:list`. If you cache your routes, run `php pool route:cache` again after you change one. See [Attribute Based Routing](/versions/4.x/routing#attribute-based-routing).

### Existing Applications
Foyer checks your application before it writes anything. If a file it wants to create already exists with other contents, or if your application already has a page at `/login`, it stops, tells you why and changes nothing.

When a file it needs to extend looks different from a new application, such as `Gateway.php` or `vite.config.js`, the installer leaves that file alone and tells you what to add by hand.

The migration stores the email addresses of existing users in lowercase, because people may log in with any mix of capitals. An address is left as it is when its lowercase form belongs to another user.

### Removing the Package
The package is only needed to run the installer. When you are done, remove `FoyerLauncher` from `runtime/config/app.php` and then remove the package:
```bash
composer remove doppar/foyer
```

## What You Get
The installer adds these pages:

| Page | What it does |
| --- | --- |
| `/login` | Log in, with "Keep me logged in" |
| `/login/two-factor` | Enter a code from an authenticator app, or a recovery code |
| `/register` | Create an account |
| `/forgot-password` | Ask for a link to choose a new password |
| `/reset-password/{token}` | Choose a new password |
| `/verify-email` | Confirm an email address |
| `/dashboard` | The account at a glance |
| `/profile` | Change the name and email address |
| `/security` | Two-factor authentication, recovery codes, password and logged-in devices |

The code is in these places:

| Path | Contents |
| --- | --- |
| `src/Auth` | The rules: logging in, two-factor authentication, password reset, limits |
| `src/Models/Concerns/HasAccount.php` | What the installer adds to your `User` model |
| `src/Http/Controllers/Auth`, `src/Http/Controllers/Account` | The controllers, with the routes in their `#[Route]` attributes |
| `src/Ripple`, `templates/views/foyer` | The Ripple components and their templates |
| `templates/client/foyer` | The React, Vue or Svelte pages |
| `runtime/config/foyer.php` | The settings |
| `tests/Feature/Auth` | Tests for all of the above |

## Configuration
The settings are in `runtime/config/foyer.php`:

| Option | Default | Description |
| --- | --- | --- |
| `home` | `/dashboard` | Where people arrive after they log in |
| `registration` | `FOYER_REGISTRATION`, `true` | Whether visitors can create an account |
| `verify_email` | `FOYER_VERIFY_EMAIL`, `false` | Whether people have to confirm their email address |
| `logo` | `/logo.png` | The image above the login forms and in the sidebar |
| `appearance` | `light` | `light`, `dark`, or `system` to follow the device |
| `navigation` | | The links in the sidebar, which quick search finds too |

### Sessions
The list of logged-in devices needs sessions in the database, so the installer sets `SESSION_DRIVER = "database"` in `env.toml` and creates the `sessions` table. It also adds the `AuthenticateSession` middleware to the `web` group, which logs out the other devices of a user when their password changes. You can read more about it in [Authentication](/versions/4.x/authentication).

### Email
Password reset and email verification send links by email, so set the `MAIL_*` values in `env.toml`. The links start with `APP_URL`, which has to be the address you open your application at, with its port. If you run `php pool server:start 8081`, for example, set it to `http://localhost:8081`.

For port 465 set `MAIL_ENCRYPTION` to `ssl`. Other ports, such as 587 and 2525, use `tls`. After you change `env.toml`, run `php pool config:clear` and restart `php pool server:start`, because a running server keeps the settings it started with.

While `APP_ENV` is `local`, a link that cannot be sent is written to the log, so you can try everything without a mail server.

## Protecting Pages
Use the `auth` middleware for pages that need a login. Add `verified` for pages that also need a confirmed email address. In a list of middleware the last one runs first, so `auth` comes after `verified`:
```php
#[Route('/invoices', name: 'invoices', middleware: ['verified', 'auth'])]
public function index(): Response
```

Without email verification, `verified` lets every user through, so you can turn the setting on later without changing your routes.

## Adding a Page
New pages can use the same layout as the dashboard. First add a link for the page to `navigation` in `runtime/config/foyer.php`:
```php
'items' => [
    ['label' => 'Dashboard', 'href' => '/dashboard', 'icon' => 'house'],
    ['label' => 'Invoices', 'href' => '/invoices', 'icon' => 'file-text'],
],
```

These icons are included: `house`, `user`, `users`, `shield-check`, `shield-slash`, `key`, `sign-out`, `arrow-square-out`, `caret-up-down`, `magnifying-glass`, `sidebar-simple`, `desktop`, `device-mobile`, `envelope`, `gear`, `bell`, `credit-card`, `file-text`, `chart-line`, `image`, `folder` and `calendar`. You can add more to `icons.json`, as the path of an icon that is drawn on a 256 by 256 grid.

### With Ripple
Create a component that extends `AccountPage`. It checks the login on every request the component makes, and gives you `$this->user()` and `$this->toast()`:
```php
<?php

namespace App\Ripple\Account;

use Doppar\Ripple\Attributes\Layout;
use Doppar\Ripple\Attributes\Title;

#[Layout('foyer.layouts.account')]
#[Title('Invoices')]
class Invoices extends AccountPage
{
    /**
     * Render the component
     *
     * @return mixed
     */
    public function render(): mixed
    {
        return view('foyer.account.invoices');
    }
}
```

Then create its template in `templates/views/foyer/account/invoices.odo.php`:
```html
<div>
    <div class="fy-heading">
        <div>
            <h1>Invoices</h1>
            <p>What you have paid so far.</p>
        </div>
    </div>
    <section class="fy-card fy-card--padded">
        <p>No invoices yet.</p>
    </section>
</div>
```

And add a method with a route to `src/Http/Controllers/Account/PageController.php`:
```php
#[Route('/invoices', name: 'invoices', middleware: ['verified', 'auth'])]
public function invoices(): Response
{
    return Ripple::renderPage(Invoices::class);
}
```

### With Inertia
Return the page from a controller, with a name that starts with `account/`. Add the `foyer` middleware to its route, which shares the navigation and the user with the page:
```php
#[Route('/invoices', name: 'invoices', middleware: ['verified', 'auth', 'foyer'])]
public function index(): Response
{
    return Inertia::render('account/invoices');
}
```

Then create the page in `templates/client/foyer/pages/account`. This is `invoices.tsx` for React, and the components have the same names in Vue and Svelte:
```tsx
import { Head } from '@inertiajs/react';
import PageHeader from '../../components/page-header';
import Section from '../../components/section';

export default function Invoices() {
    return (
        <>
            <Head title="Invoices" />
            <PageHeader title="Invoices" description="What you have paid so far." />
            <Section title="All invoices">
                <p>No invoices yet.</p>
            </Section>
        </>
    );
}
```

To show a message in the corner after a change, flash it before you redirect:
```php
Inertia::flash('toast', ['title' => 'Invoice paid']);
```

If the rest of your application uses Inertia too, use a normal `<a>` for links between its pages and the pages of Foyer, not the `Link` component. They are two separate apps in the browser.

## Changing the Design
The pages show the Doppar logo that comes with a new application, `public/logo.png`. Replace that file, or set `logo` in `runtime/config/foyer.php` to another image. In dark mode the stylesheet turns the dark letters of the logo light. If your logo already works on a dark background, set `--fy-logo-dark` to `none` at the top of `foyer.css`.

The design is one stylesheet, `foyer.css`, in `public/foyer` for Ripple and in `templates/client/foyer` for Inertia. Its colors, for light and dark, are variables at the top of the file. All of its classes start with `fy-`, so it does not get in the way of your own styles, and you can use it next to Tailwind or any other CSS.

## Security
These rules are the same for all pages, and the generated tests cover them:

- The answer to a failed login is the same for a wrong password and an unknown address. The same goes for asking for a password reset link.
- After five failed logins or codes there is a pause of a minute.
- Two-factor authentication is on once a code proves that the authenticator app works. Each code works once.
- Of the recovery codes only hashes are stored. The secret of the authenticator app is encrypted.
- A password reset link works once and for one hour, and logs out every device.
- Changing the email address, the password or two-factor authentication needs the current password.
- Changing the email address makes earlier password reset links useless, and the new address has to be confirmed.

## Testing
The installer adds tests to your application. They use their own database, cache and mailbox, and never those of your application. The database is SQLite, so they need the `pdo_sqlite` extension:
```bash
vendor/bin/phpunit tests/Feature/Auth
```
