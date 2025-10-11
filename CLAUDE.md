# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Laravel 12.32.5 application using PHP 8.2+ with Vite for asset compilation and Tailwind CSS 4.0 for styling. This is a learning/study project with SQLite as the database.

## Essential Commands

### Development
```bash
# Start full dev environment (server, queue, logs, vite)
composer dev

# Individual services
php artisan serve              # Development server (http://localhost:8000)
php artisan queue:listen --tries=1  # Queue worker
php artisan pail --timeout=0   # Real-time log tailing
npm run dev                    # Vite dev server with HMR

# Asset compilation
npm run build                  # Production build
```

### Testing
```bash
composer test                  # Run all tests (clears config first)
php artisan test               # Direct test runner
php artisan test --filter=ExampleTest  # Run specific test
php artisan test tests/Feature/ExampleTest.php  # Run specific file
php artisan test --parallel    # Parallel test execution
```

### Code Quality
```bash
php artisan pint               # Format code (Laravel Pint)
php artisan pint --test        # Check formatting without changes
```

### Database
```bash
php artisan migrate            # Run migrations
php artisan migrate:fresh      # Drop all tables and re-migrate
php artisan migrate:fresh --seed  # Re-migrate and seed
php artisan db:seed            # Run seeders
php artisan migrate:rollback   # Rollback last migration batch
```

### Cache Management
```bash
php artisan config:clear       # Clear config cache
php artisan config:cache       # Cache config files
php artisan route:clear        # Clear route cache
php artisan view:clear         # Clear compiled views
php artisan optimize:clear     # Clear all caches (config, route, view)
```

### Artisan Console
```bash
php artisan tinker             # Interactive REPL
php artisan list               # List all commands
php artisan make:controller UserController  # Generate controller
php artisan make:model Post -m  # Generate model with migration
php artisan make:middleware CheckAge  # Generate middleware
```

## Architecture

### Application Bootstrap
- **bootstrap/app.php**: Configures routing, middleware, and exception handling using Laravel 12's streamlined configuration
- Routes defined in `routes/web.php` (web) and `routes/console.php` (CLI commands)
- Built-in `/up` health check endpoint

### Configuration
- **config/**: All configuration files use environment variables from `.env`
- Default database: SQLite (`database/database.sqlite`)
- Session/cache/queue: All use database driver by default
- Mail: Logs to file in development (`MAIL_MAILER=log`)

### Directory Structure
- **app/Http/**: Controllers and middleware
- **app/Models/**: Eloquent models (uses `App\` namespace)
- **app/Providers/**: Service providers
- **database/migrations/**: Schema migrations
- **database/seeders/**: Database seeders
- **database/factories/**: Model factories for testing
- **resources/views/**: Blade templates
- **routes/**: Web and console routes
- **tests/Feature/**: Feature tests (HTTP, integration)
- **tests/Unit/**: Unit tests (isolated logic)

### Testing Environment
PHPUnit configured with isolated testing environment:
- Test database: `testing` (SQLite in-memory recommended)
- Cache/session: Array driver (no persistence)
- Queue: Sync driver (immediate execution)
- Mail: Array driver (captured, not sent)
- Fast bcrypt rounds: 4 (vs 12 in production)

### Frontend Stack
- Vite 7.x with Laravel Vite Plugin
- Tailwind CSS 4.0 with Vite integration
- Axios for HTTP requests
- HMR (Hot Module Replacement) during development

## Development Workflow

### Starting Fresh
1. `cp .env.example .env`
2. `php artisan key:generate`
3. `touch database/database.sqlite` (if using SQLite)
4. `php artisan migrate`
5. `composer dev` or run services individually

### Making Changes
1. Controllers: `php artisan make:controller` → Place in `app/Http/Controllers`
2. Models: `php artisan make:model -m` → Generates model + migration
3. Views: Create `.blade.php` files in `resources/views/`
4. Routes: Add to `routes/web.php` using `Route::get()`, etc.
5. Middleware: `php artisan make:middleware` → Register in `bootstrap/app.php`

### Before Committing
1. `php artisan pint` to format code
2. `composer test` to run test suite
3. `php artisan optimize:clear` if config/routes changed
4. Ensure `.env` is not committed (in `.gitignore`)

## Laravel 12 Specifics

This project uses Laravel 12's streamlined configuration:
- **Slimmer bootstrap/app.php**: Replaces traditional `app/Http/Kernel.php`
- **Config-first approach**: Middleware, routing, exceptions configured in bootstrap
- **Built-in health checks**: `/up` endpoint for monitoring
- **Enhanced developer experience**: Laravel Pail for log monitoring

When modifying middleware or route configuration, edit `bootstrap/app.php` instead of looking for `Kernel.php`.
