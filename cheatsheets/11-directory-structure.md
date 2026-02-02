# Directory Structure

Quick reference for Laravel's directory structure, with Rails comparisons.

---

## Complete Comparison: Rails vs Laravel

### Rails Directory Structure
```
rails_app/
├── app/
│   ├── controllers/     # Controller files
│   ├── models/          # Model files
│   ├── views/           # View templates (ERB)
│   ├── helpers/         # View helpers
│   ├── mailers/         # Email classes
│   ├── jobs/            # Background jobs
│   └── assets/          # Asset pipeline (older Rails)
├── config/              # Configuration files
│   ├── routes.rb        # Route definitions
│   ├── database.yml     # Database config
│   └── environments/    # Environment-specific config
├── db/                  # Database files
│   ├── migrate/         # Migrations
│   └── seeds.rb         # Seed data
├── lib/                 # Custom library code
├── public/              # Static files, compiled assets
├── test/ or spec/       # Test files
├── tmp/                 # Temporary files, cache
├── vendor/              # Third-party code
└── Gemfile              # Dependency definitions
```

### Laravel Directory Structure
```
laravel_app/
├── app/                 # Core application code
│   ├── Http/            # HTTP layer
│   │   ├── Controllers/ # Controller files
│   │   ├── Middleware/  # HTTP middleware (filters)
│   │   └── Requests/    # Form request validation
│   ├── Models/          # Eloquent model files
│   ├── Jobs/            # Queueable job classes
│   ├── Mail/            # Mailable email classes
│   └── Providers/       # Service providers
├── config/              # Configuration files
│   ├── app.php          # Application settings
│   ├── database.php     # Database connections
│   └── ...              # Other config files
├── database/            # Database related files
│   ├── migrations/      # Database migration files
│   ├── seeders/         # Database seeder classes
│   └── factories/       # Model factory definitions
├── public/              # Web server document root
│   ├── index.php        # Application entry point
│   └── ...              # Public assets (after build)
├── resources/           # Raw, uncompiled assets and views
│   ├── views/           # Blade template files
│   ├── css/             # CSS source files
│   └── js/              # JavaScript source files
├── routes/              # Route definition files
│   ├── web.php          # Web routes (session, CSRF)
│   ├── api.php          # API routes (stateless)
│   └── console.php      # Console commands
├── storage/             # Generated files (logs, cache, uploads)
│   ├── app/             # Application generated files
│   ├── framework/       # Framework generated files
│   └── logs/            # Application logs
├── tests/               # Automated tests
│   ├── Feature/         # Feature/integration tests
│   └── Unit/            # Unit tests
├── vendor/              # Composer dependencies
├── .env                 # Environment variables (NOT committed)
├── artisan              # Command-line interface
└── composer.json        # Dependency definitions
```

---

## Key Differences Table

| Aspect | Rails | Laravel | Notes |
|--------|-------|---------|-------|
| **Controllers** | `app/controllers/` | `app/Http/Controllers/` | Laravel groups HTTP-related classes |
| **Views** | `app/views/` | `resources/views/` | Laravel separates "resources" from app logic |
| **Models** | `app/models/` | `app/Models/` | Similar, but Laravel capitalizes Models |
| **Routes** | `config/routes.rb` | `routes/web.php`, `routes/api.php` | Laravel separates web vs API routes |
| **Migrations** | `db/migrate/` | `database/migrations/` | Laravel has dedicated database folder |
| **Tests** | `test/` or `spec/` | `tests/` | Laravel separates Feature/Unit |
| **Factories** | `spec/factories/` or `test/factories/` | `database/factories/` | Part of database structure |
| **Static Assets** | `public/` | `public/` (compiled only) | Laravel source files in `resources/` |
| **Temp Files** | `tmp/` | `storage/` | Laravel requires write permissions |
| **Config** | `.env` or `credentials.yml.enc` | `.env` file | Laravel uses dotenv exclusively |
| **Dependencies** | System gems | `vendor/` folder | Laravel keeps in project |
| **CLI** | `rails` | `artisan` | Similar functionality |

---

## Root Directory

```
laravel-app/
├── app/                # Application code
├── bootstrap/          # Framework bootstrap
├── config/             # Configuration files
├── database/           # Migrations, factories, seeders
├── public/             # Web server document root
├── resources/          # Views, raw assets
├── routes/             # Route definitions
├── storage/            # Generated files, logs, cache
├── tests/              # Tests
└── vendor/             # Composer dependencies
```

## app/ Directory

**Your main application code lives here.**

```
app/
├── Console/            # Artisan commands
│   └── Kernel.php      # Command scheduler
├── Exceptions/         # Exception handlers
│   └── Handler.php     # Global exception handling
├── Http/               # HTTP layer
│   ├── Controllers/    # Controllers
│   ├── Middleware/     # Middleware
│   └── Requests/       # Form requests (validation)
├── Models/             # Eloquent models
│   └── User.php
└── Providers/          # Service providers
    ├── AppServiceProvider.php
    ├── AuthServiceProvider.php
    └── RouteServiceProvider.php
```

### app/Http/Controllers/

Your controller classes go here.

```php
app/Http/Controllers/
├── Controller.php           # Base controller
├── PostController.php       # Resource controller
└── Api/                     # API controllers
    └── PostController.php
```

### app/Models/

Your Eloquent models go here.

```php
app/Models/
├── User.php
├── Post.php
└── Comment.php
```

### app/Http/Middleware/

Custom middleware for HTTP requests.

```php
app/Http/Middleware/
├── Authenticate.php
├── EnsureEmailIsVerified.php
└── CheckAge.php  # Your custom middleware
```

## bootstrap/ Directory

**Framework startup files. Don't modify unless you know what you're doing.**

```
bootstrap/
├── app.php           # Framework bootstrapping
└── cache/            # Framework cached files
```

## config/ Directory

**All configuration files.**

```
config/
├── app.php           # App config (name, timezone, locale)
├── auth.php          # Authentication config
├── cache.php         # Cache config
├── database.php      # Database connections
├── filesystems.php   # Storage disks
├── logging.php       # Logging config
├── mail.php          # Email config
├── queue.php         # Queue config
└── session.php       # Session config
```

**Important:** Never put sensitive data here. Use `.env` file instead.

## database/ Directory

**Database migrations, factories, and seeders.**

```
database/
├── factories/          # Model factories for testing
│   └── UserFactory.php
├── migrations/         # Database migrations
│   ├── 2014_10_12_000000_create_users_table.php
│   └── 2024_01_15_000000_create_posts_table.php
└── seeders/           # Database seeders
    └── DatabaseSeeder.php
```

## public/ Directory

**Web server document root. Publicly accessible files.**

```
public/
├── index.php          # Entry point for all requests
├── favicon.ico
├── robots.txt
├── .htaccess          # Apache configuration
└── storage/           # Symlink to storage/app/public
```

**Important:** 
- This is the ONLY directory accessible from the web
- Never put sensitive files here
- Compiled assets (CSS, JS) go here

## resources/ Directory

**Views and raw (uncompiled) assets.**

```
resources/
├── css/               # Raw CSS (before Vite/Mix)
│   └── app.css
├── js/                # Raw JavaScript (before Vite/Mix)
│   └── app.js
└── views/             # Blade templates
    ├── layouts/
    │   └── app.blade.php
    ├── posts/
    │   ├── index.blade.php
    │   ├── show.blade.php
    │   └── create.blade.php
    └── welcome.blade.php
```

## routes/ Directory

**Route definitions.**

```
routes/
├── web.php            # Web routes (session, CSRF)
├── api.php            # API routes (stateless)
├── console.php        # Artisan commands
└── channels.php       # Broadcasting channels
```

**Key differences:**
- `web.php` = Full web middleware (sessions, CSRF, cookies)
- `api.php` = Stateless API, no session/CSRF, returns JSON
- `console.php` = CLI commands
- `channels.php` = WebSocket/broadcasting

## storage/ Directory

**Generated files, logs, cache. Needs write permissions.**

```
storage/
├── app/               # Application files
│   ├── public/        # Publicly accessible files
│   └── private/       # Private files
├── framework/         # Framework cache
│   ├── cache/
│   ├── sessions/
│   └── views/         # Compiled Blade templates
└── logs/              # Application logs
    └── laravel.log
```

**Permissions:**
```bash
chmod -R 775 storage
chmod -R 775 bootstrap/cache
```

**Important:**
- `storage/app/public` needs symlink: `php artisan storage:link`
- Never commit `storage/` contents to Git (except `.gitignore`)

## tests/ Directory

**Test files.**

```
tests/
├── Feature/           # Integration tests (HTTP)
│   └── PostTest.php
├── Unit/              # Unit tests (isolated)
│   └── PostModelTest.php
├── TestCase.php       # Base test class
└── CreatesApplication.php
```

**Run tests:**
```bash
php artisan test
php artisan test tests/Feature
php artisan test --filter PostTest
```

## vendor/ Directory

**Composer dependencies. Never modify!**

```
vendor/
├── laravel/
│   └── framework/
├── symfony/
└── autoload.php       # Composer autoloader
```

**Important:**
- Never commit `vendor/` to Git
- Regenerate with `composer install`

## Root Files

```
.env                   # Environment variables (NEVER commit)
.env.example           # Example environment file
.gitignore             # Git ignore rules
artisan                # Artisan CLI entry point
composer.json          # PHP dependencies
composer.lock          # Locked PHP versions
package.json           # JavaScript dependencies
package-lock.json      # Locked JavaScript versions
phpunit.xml            # PHPUnit configuration
vite.config.js         # Vite configuration (assets)
```

## .env File

**Environment-specific configuration.**

```ini
APP_NAME=Laravel
APP_ENV=local           # local, production, staging
APP_KEY=base64:...      # Run: php artisan key:generate
APP_DEBUG=true          # false in production!
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025
```

**Important:**
- NEVER commit `.env` to Git
- Copy `.env.example` to `.env` for new projects
- Run `php artisan key:generate` to set `APP_KEY`
- Set `APP_DEBUG=false` in production

## Permissions

```bash
# After cloning project
chmod -R 775 storage
chmod -R 775 bootstrap/cache

# Create storage symlink
php artisan storage:link
```

## Common Paths

```php
// In code
app_path()              // app/
base_path()             // /
config_path()           // config/
database_path()         // database/
public_path()           // public/
resource_path()         // resources/
storage_path()          // storage/

// Storage
storage_path('app/file.txt')          // storage/app/file.txt
storage_path('logs/laravel.log')      // storage/logs/laravel.log

// Public
public_path('css/app.css')            // public/css/app.css
```

## Quick Reference

| Directory | Purpose | Commit to Git? | Needs Write? | Rails Equivalent |
|-----------|---------|----------------|--------------|------------------|
| `app/` | Your code | ✅ Yes | ❌ No | `app/` |
| `config/` | Config files | ✅ Yes | ❌ No | `config/` |
| `database/` | Migrations, factories | ✅ Yes | ❌ No | `db/` + `spec/factories/` |
| `public/` | Web root | ✅ Yes (except compiled assets) | ❌ No | `public/` |
| `resources/` | Views, raw assets | ✅ Yes | ❌ No | `app/views/` + `app/assets/` |
| `routes/` | Routes | ✅ Yes | ❌ No | `config/routes.rb` |
| `storage/` | Generated files | ❌ No | ✅ Yes (775) | `tmp/` |
| `tests/` | Tests | ✅ Yes | ❌ No | `test/` or `spec/` |
| `vendor/` | Dependencies | ❌ No | ❌ No | System gems |
| `.env` | Secrets | ❌ **NEVER** | ❌ No | `.env` or `credentials.yml.enc` |
| `.env.example` | Example env | ✅ Yes | ❌ No | `.env.example` |

---

## Remember

1. **`app/`** = your code (like Rails `app/`)
2. **`config/`** = config, but use `.env` for secrets (like Rails)
3. **`resources/views/`** = Blade templates (Rails: `app/views/`)
4. **`routes/web.php`** = web routes with sessions (Rails: `config/routes.rb`)
5. **`routes/api.php`** = API routes, no CSRF (Rails: namespaced routes)
6. **`storage/`** needs write permissions (775) (Rails: `tmp/`)
7. **`public/`** = web root, only publicly accessible folder (same as Rails)
8. **`.env`** = NEVER commit to Git (same as Rails)
9. **`vendor/`** = never modify, regenerate with `composer install` (Rails: system gems)
10. **Run `php artisan storage:link`** for public file uploads (Rails: use ActiveStorage configuration)
11. **`database/migrations/`** = Rails `db/migrate/`
12. **`database/factories/`** = Rails `spec/factories/` or `test/factories/`
13. **`tests/Feature/`** = Rails request/integration tests
14. **`tests/Unit/`** = Rails model/unit tests
