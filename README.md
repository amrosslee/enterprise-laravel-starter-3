# Enterprise Laravel Starter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Enterprise Laravel Starter is a Laravel 13 application skeleton for a multi-company ERP-style workspace. It combines two Filament 5 administration panels with an Inertia 3 and React 19 web frontend, role-based access control, and authenticated account settings.

## Features

- **Admin panel** at `/admin` for platform-wide company, user, project, task, file, and comment resources.
- **Company panel** at `/company` for company-scoped projects, tasks, users, files, and comments.
- **Authentication** through Laravel Fortify and Filament, including password reset, email verification, 2FA, and passkeys.
- **Role and permission management** through Spatie Laravel Permission.
- **Company, project, task, file, and comment models** with Eloquent relationships and soft deletion where implemented.
- **Inertia/React settings screens** for profile, password and security, and appearance preferences.
- **TypeScript, Wayfinder, Tailwind CSS, and Vite** support for the frontend application.

> The invitation table and model are present, but invitation delivery and acceptance are not implemented. The schema is also documented in `ARCHITECTURE.md` as requiring additional hardening before use.

## Technology Stack

| Area | Technology |
| --- | --- |
| Runtime | PHP 8.3+ |
| Backend | Laravel 13.26.1 |
| Admin UI | Filament 5.7.6 |
| Frontend | React 19.2, TypeScript 5.7, Inertia.js 3.3 |
| Styling | Tailwind CSS 4.1, Radix UI, Lucide React |
| Build | Vite 8.0 |
| Authentication | Laravel Fortify 1.38, passkeys, 2FA |
| Authorization | Spatie Laravel Permission 8.3 |
| Database | MySQL 8.4 in Laravel Sail; other Laravel-supported databases may be used |
| Cache, queues, sessions | Configurable Laravel drivers; the example environment uses database-backed cache, jobs, and sessions |
| Testing | Pest 5.1, PHPUnit 12 |
| Static analysis | Larastan 3.10, PHPStan level 7 |
| Linting and formatting | Laravel Pint 1.30, ESLint 9, Prettier 3 |

## Architecture

- `app/Filament/Resources` — platform-wide Filament admin resources.
- `app/Filament/Company/Resources` — company-panel resources.
- `app/Http/Controllers` — conventional controllers and settings actions.
- `app/Models` — Eloquent entities and relationships.
- `app/Policies` — company and project authorization rules.
- `app/Enums` — application roles and permissions.
- `app/Providers/Filament` — `/admin` and `/company` panel configuration.
- `database/migrations` — schema for users, companies, projects, tasks, files, comments, invitations, jobs, cache, roles, and permissions.
- `resources/js/pages` — Inertia React pages.
- `resources/js/components` — reusable React and UI components.
- `routes/web.php` and `routes/settings.php` — application and settings routes.
- `tests/Feature` and `tests/Unit` — Pest tests.
- `ARCHITECTURE.md` — ERD, panel access flow, and implementation notes.

The two panels restrict access through `User::canAccessPanel()` and the corresponding policies. Platform administrators receive cross-company access; active company users must belong to a company and have an allowed company role.

## Prerequisites

Choose either a native PHP setup or Laravel Sail.

### Native

- PHP 8.3 or newer
- Composer 2
- Node.js and npm
- MySQL or another Laravel-supported database

### Docker

- Docker Engine or Docker Desktop
- Docker Compose
- Composer

The Sail configuration uses PHP 8.5, MySQL 8.4, Redis, and port 80 for the application by default.

## Installation

### Laravel Sail

```bash
git clone https://github.com/amrosslee/enterprise-laravel-starter-3.git
cd enterprise-laravel-starter-3

cp .env.example .env
composer install
npm install

# Optional: use http://localhost:8001 instead of the Sail default port 80
echo "APP_PORT=8001" >> .env
echo "VITE_PORT=5173" >> .env

./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
npm run build
```

If you set `APP_PORT=8001`, also set `APP_URL=http://localhost:8001` in `.env`.

### Native setup

Start MySQL and, if required by the selected drivers, Redis. Then run:

```bash
git clone https://github.com/amrosslee/enterprise-laravel-starter-3.git
cd enterprise-laravel-starter-3

cp .env.example .env
composer install
npm install
php artisan key:generate
php artisan migrate
npm run build
```

The committed Composer `setup` script performs installation, environment setup, key generation, migrations, npm installation, and a production asset build:

```bash
composer run setup
```

## Environment Configuration

Start with `.env.example` and never commit `.env` or real credentials.

Important example settings:

- `APP_NAME=ERP`
- `APP_URL=http://localhost:8001`
- `DB_CONNECTION=mysql`, `DB_HOST=mysql`, `DB_PORT=3306`
- `SESSION_DRIVER=database`
- `QUEUE_CONNECTION=database`
- `CACHE_STORE=database`
- `FILESYSTEM_DISK=local`
- `MAIL_MAILER=log`

The example database host (`mysql`) and Redis host (`redis`) are intended for Laravel Sail. For a native setup, use the host names or addresses for your local database and Redis services, for example `DB_HOST=127.0.0.1`.

If `CACHE_STORE`, `SESSION_DRIVER`, or `QUEUE_CONNECTION` use database-backed drivers, ensure the matching migrations have been run. Use `php artisan migrate` before starting the application.

To configure email delivery, update `MAIL_*` values in `.env` and use a real mail transport instead of `MAIL_MAILER=log` when sending messages.

## Development

Start the full Laravel development process:

```bash
composer run dev
```

To run only the Vite development server:

```bash
npm run dev
```

To run the Laravel application separately:

```bash
php artisan serve
```

Filament resources are available at:

- `http://localhost:8001/admin`
- `http://localhost:8001/company`

Adjust the host and port if the application is configured differently.

## Routes

There is currently no dedicated API route file. The main HTTP entry points are web routes and Filament-generated routes.

| Route | Purpose |
| --- | --- |
| `/` | Redirects to the Filament admin login |
| `/admin/*` | Platform administration resources and authentication |
| `/company/*` | Company-scoped administration resources and authentication |
| `/settings/profile` | Profile editing |
| `/settings/security` | Password and two-factor security settings |
| `/settings/appearance` | Appearance preferences |
| `/.well-known/passkey-endpoints` | Passkey discovery endpoints |

Inspect all registered routes with:

```bash
php artisan route:list
```

## Testing and Quality Checks

Run the full Composer quality pipeline:

```bash
composer run test
```

This clears configuration, checks PHP formatting, runs Larastan, and executes the Pest/PHPUnit suite.

Run tests directly:

```bash
php artisan test
# or
php artisan test --compact
```

Run the frontend checks:

```bash
npm run lint:check
npm run format:check
npm run types:check
```

Apply formatting:

```bash
composer run lint
npm run lint
npm run format
```

PHPStan static analysis can be run with:

```bash
composer run types:check
```

The repository's combined CI-style check is:

```bash
composer run ci:check
```

## Production Build

Build frontend assets:

```bash
npm run build
```

Build client and SSR assets:

```bash
npm run build:ssr
```

Before deployment:

```bash
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
npm run build
```

Set `APP_ENV=production`, `APP_DEBUG=false`, a real `APP_URL`, and production database, cache, queue, session, filesystem, and mail settings.

## Known Caveats

- `.env.example` uses Sail-oriented `mysql` and `redis` host names and sets `APP_URL=http://localhost:8001`; native setups and port overrides require matching environment values.
- The Sail setup maps port 80 by default. Set `APP_PORT` and `APP_URL` consistently for a different host port.
- Database-backed cache, session, and queue drivers require their migrations.
- The invitation flow is scaffolded but not implemented.
- No top-level `LICENSE` file is currently committed. `composer.json` declares `MIT`; add or publish a LICENSE file if one is required for distribution.
- The repository currently has no dedicated seed workflow documented. Use migrations and factories as needed, and avoid assuming demo data is created automatically.

## Contributing

1. Create a focused branch from the active branch.
2. Follow the existing Laravel, Filament, Pest, React, and TypeScript conventions.
3. Add or update Pest tests for behavior changes.
4. Run `composer run ci:check` before submitting a pull request.
5. Do not commit `.env`, credentials, generated secrets, local database files, or unrelated dependencies.

## Repository

- Repository: <https://github.com/amrosslee/enterprise-laravel-starter-3>
- Author: Amr Saleh
- License: MIT, as declared in `composer.json`
