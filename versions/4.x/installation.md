---
title: Installations
description: Doppar installations page
meta:
  - name: keywords
    content: installations
---

  - [Installation](#installation)
  - [Requirements](#requirements)
  - [Environment Setup](#environment-setup)
  - [Creating an Application](#creating-an-application)
    - [Frontend Setup](#frontend-setup)
    - [Initial Configuration](#initial-configuration)
    - [Databases and Migrations](#databases-and-migrations)
  - [IDE Support](#ide-support)
  - [What's Next?](#whats-next)


## Installation

Before you can start building with **Doppar**, ensure your local development environment is properly configured. This guide will walk you through installing the necessary dependencies and creating your first Doppar application.

## Requirements

To get started with Doppar, you’ll need:

- **[PHP 8.5](https://www.php.net/releases/8.5/en.php) or higher**
- **[Composer](https://getcomposer.org/download/)** (PHP dependency manager)
- **[Node.js](https://nodejs.org/) and npm** if you plan to use Doppar's frontend installer with React, Vue, Svelte, Tailwind, Bootstrap, or Vite

>  Doppar is built on modern PHP features and requires `PHP 8.5+` to run correctly. Please make sure you're running the correct version before proceeding.

## Environment Setup

If you don’t already have **PHP** and **Composer** installed, you can quickly set them up using the platform-specific instructions below.

:::tabs
== macOS
```bash
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```
== Linux
```bash
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```
== Windows (PowerShell)
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```
:::

These scripts will install `PHP 8.5` along with Composer in a reliable and clean manner. Always verify installation success by running:

```bash
php -v
composer -v
```

## Creating an Application

After you have installed PHP, Composer, you're ready to create a new Doppar application. Run the following command to create a new Doppar application:
```bash
composer create-project doppar/doppar doppar-app
```

Once the skeleton has been installed, Doppar will guide you through its frontend setup step automatically. The installer opens a dedicated frontend onboarding flow and asks whether you want Doppar to prepare a client stack for the application.

## Frontend Setup

When the install flow starts, Doppar asks whether you need a frontend setup. If you answer `yes`, the framework continues with an interactive wizard that can scaffold a complete Vite-powered frontend pipeline for your project.

The installer can prepare:

- `React`, `Vue`, `Svelte`, or `Vanilla JavaScript`
- `Tailwind`, `Bootstrap`, or no CSS framework
- Optional `TypeScript`
- Optional [Inertia](/versions/4.x/doppar-inertia-bridge) with server-side rendering, for `React`, `Vue` and `Svelte`
- Odo layout integration
- Vite configuration and production build output
- A ready-to-use `templates/client` directory

If you answer `no`, Doppar skips the frontend scaffolding and keeps the default server-rendered welcome flow intact.

You can always run the installer later if you skipped it during application creation:
```bash
php pool frontend:install
```

If you want Doppar to scaffold the frontend and install the Node dependencies in the same run, use:
```bash
php pool frontend:install --install
```

If frontend files already exist and you want Doppar to regenerate them, use the force option:
```bash
php pool frontend:install --force
```

You can also combine both options when you want to fully rebuild the scaffold and reinstall dependencies:
```bash
php pool frontend:install --force --install
```

Use `--force` carefully. It allows Doppar to overwrite existing generated frontend files such as the client entrypoints, layout shell, Vite config, and related scaffold artifacts.

If you want to remove the generated frontend scaffold later, use:
```bash
php pool frontend:uninstall
```

Uninstall restores the files the installer changed, but keeps any edits you made to them afterwards. Running `frontend:install --force` more than once is safe: Doppar keeps the record of your first install, so uninstall still returns the application to how it was before any of them.

If you also want Doppar to remove `node_modules` during uninstall, use:
```bash
php pool frontend:uninstall --clean-node-modules
```

## Starting the Local Development Server
Once the application has been created, you can start Doppar's local development server using the `server:start` console command.

Navigate to your project directory
```bash
cd doppar-app
```
Start the server. Default port (foreground mode). Runs on the default port 8000 if available.
```bash
php pool server:start
```

If you enabled a client framework during installation, start the Vite development server in a separate terminal:
```bash
npm install

npm run dev
```

Then open your Doppar application in the browser. Doppar will load the frontend entry through the Odo layout automatically.

### Custom port (foreground mode)
Runs on the specified port if available. If the port is in use, the system will automatically increment the port number until a free one is found (up to 10 attempts).
```bash
php pool server:start 8080
```

### Background mode with default port
Starts the server in the background using the default port.
```bash
php pool server:start --background
```
Or use the shorthand:
```bash
php pool server:start --bg
```

### Background mode with custom port
Starts the server in the background using the specified port.
```bash
php pool server:start 9000 --background
```

Or shorthand:
```bash
php pool server:start 9000 --bg
```

### Stop the server running in the background
Stops all servers that were started with `--background` or `--bg`.
```bash
php pool server:stop
```
Stops a server on a specific port.
```bash
php pool server:stop 9000
```

## Initial Configuration

All configuration settings for the Doppar framework are located in the **config** directory at the root of your application. Each file in this directory is neatly organized by responsibility and fully commented, making it easy to understand and customize the behavior of your application.

Doppar is designed to work with minimal configuration right out of the box. You can begin building your application immediately after installation. However, it's a good idea to explore the `runtime/config/app.php` file, as it contains several key settings such as the application name, environment, url, timezone, and locale—which you may want to tailor to match your project’s requirements.

Feel free to browse through the configuration files and adjust the settings to suit your development and deployment needs. With Doppar, flexibility and clarity in configuration are built-in.

## Environment-Based Configuration
In Doppar, many configuration values are designed to adapt depending on the environment in which your application is running—whether it's a local development machine, staging server, or a live production system.

To support this flexibility, Doppar uses an **env.toml** file located at the root of your project. This file allows you to define environment-specific settings such as the database connection, application URL, debug mode, mail credentials, and more — written in TOML, so values keep their real type (`APP_DEBUG = false` is an actual boolean, `DB_PORT = 3306` an actual integer, not strings).

Each environment (local, production, etc.) can have its own **env.toml** file with unique values. This approach makes it easy to manage different configurations without modifying your core configuration files.

<div class="doppar-alert doppar-alert-danger">
Remember: Never commit your env.toml file to version control.
Environment files often contain sensitive information like API keys, database passwords, and encryption secrets. Keeping them out of your repository helps protect your application from security breaches.
</div>

By separating environment settings from your codebase, Doppar ensures a clean, secure, and maintainable way to manage configuration across different deployment stages.

## Databases and Migrations

Once your Doppar application is up and running, you’ll likely want to connect it to a database to start storing and retrieving data. By default, Doppar is preconfigured to use `SQLite`, offering a lightweight and fast setup.

Doppar support only `MySQL`, `SQLite` and `PostgreSQL`. Simply update the relevant `**DB_**` variables in your **`env.toml`** file to match your database credentials:
```toml
DB_CONNECTION = "sqlite"
# DB_HOST = "127.0.0.1"
# DB_PORT = 3306
# DB_DATABASE = "doppar"
# DB_USERNAME = "root"
# DB_PASSWORD = ""
```
Once your **env.toml** file is configured, you can create and modify your database schema using Doppar’s powerful migration system. Migrations let you version-control your database changes and keep your schema consistent across environments.

To run migrations:
```bash
php pool migrate
```
> 💡 Doppar migrations are stored in the `schema/migrations` directory You can create a new migration. See details about [migration](/versions/4.x/migrations)

## IDE Support
Doppar works seamlessly with any code editor or IDE, so you're free to choose the development environment that best fits your workflow.

However, to get the most out of Doppar’s developer experience, we recommend using an IDE with strong PHP and framework-specific support. Here are a few popular choices:
- PhpStorm offers outstanding PHP intelligence and Doppar compatibility right out of the box
- Visual Studio Code is a lightweight and powerful editor, widely used in the PHP community

Whether you're using Vim, Sublime Text, Emacs, or another editor, Doppar keeps things simple. All configuration, routing, and services follow clean, readable standards that don’t lock you into a specific IDE. No matter what tools you prefer, Doppar is built to offer a fast, intuitive, and flexible development experience—enhanced by editor support but never dependent on it.

## What's Next?
Now that you have created your Doppar application, you may be wondering what to learn next. First, we strongly recommend becoming familiar with how Doppar works by reading the following documentation:

- [Launchers](/versions/4.x/launchers)
- [Container](/versions/4.x/container)
- [Facades](/versions/4.x/facades)
- [Configuration](/versions/4.x/configuration)
- [Directory Structure](/versions/4.x/directory-structure)
- [System Architecture](/versions/4.x/architecture-concept)
- [Request Lifecycle](/versions/4.x/request-lifecycle)

How you want to use Doppar will also dictate the next steps on your journey.