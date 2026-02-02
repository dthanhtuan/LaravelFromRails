# Package Management

Quick reference for managing dependencies, comparing Bundler/Gemfile with Composer/composer.json.

---

## Complete Comparison: Rails Bundler vs Laravel Composer

### Rails (Bundler)

```ruby
# Gemfile
source 'https://rubygems.org'

ruby '3.2.0'

gem 'rails', '~> 7.0'
gem 'pg', '~> 1.1'
gem 'puma', '~> 5.0'

group :development, :test do
  gem 'rspec-rails', '~> 6.0'
  gem 'factory_bot_rails'
  gem 'faker'
end

group :development do
  gem 'web-console'
  gem 'listen'
end

group :test do
  gem 'capybara'
  gem 'selenium-webdriver'
end

group :production do
  gem 'rack-timeout'
end
```

```bash
# Install dependencies
bundle install

# Update all gems
bundle update

# Update specific gem
bundle update rails

# Add new gem
bundle add devise

# Remove gem
bundle remove devise

# Check outdated gems
bundle outdated

# Show installed gems
bundle list

# Execute with bundler context
bundle exec rails console
bundle exec rspec
```

### Laravel (Composer)

```json
// composer.json
{
    "name": "myapp/laravel",
    "type": "project",
    "require": {
        "php": "^8.1",
        "laravel/framework": "^10.0",
        "laravel/sanctum": "^3.2",
        "laravel/tinker": "^2.8"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9.1",
        "laravel/pint": "^1.0",
        "laravel/sail": "^1.18",
        "mockery/mockery": "^1.4.4",
        "nunomaduro/collision": "^7.0",
        "phpunit/phpunit": "^10.0",
        "spatie/laravel-ignition": "^2.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        }
    }
}
```

```bash
# Install dependencies
composer install

# Update all packages
composer update

# Update specific package
composer update laravel/framework

# Add new package
composer require laravel/breeze --dev

# Remove package
composer remove laravel/breeze

# Check outdated packages
composer outdated

# Show installed packages
composer show

# Regenerate autoloader
composer dump-autoload

# Validate composer.json
composer validate
```

---

## Quick Reference: Bundler → Composer

| Task | Rails (Bundler) | Laravel (Composer) |
|------|-----------------|-------------------|
| **Config File** | `Gemfile` | `composer.json` |
| **Lock File** | `Gemfile.lock` | `composer.lock` |
| **Install** | `bundle install` | `composer install` |
| **Update All** | `bundle update` | `composer update` |
| **Add Package** | `bundle add devise` | `composer require laravel/breeze` |
| **Remove Package** | `bundle remove devise` | `composer remove laravel/breeze` |
| **Dev Dependencies** | `group :development` | `require-dev` |
| **Outdated Packages** | `bundle outdated` | `composer outdated` |
| **List Packages** | `bundle list` | `composer show` |
| **Execute Command** | `bundle exec rails` | `php artisan` (no prefix needed) |
| **Autoloader** | Automatic | `composer dump-autoload` |
| **Package Registry** | RubyGems.org | Packagist.org |

---

## Dependency Groups

### Rails (Gemfile Groups)

```ruby
# Gemfile

# Available in all environments
gem 'rails'
gem 'pg'

# Development AND test
group :development, :test do
  gem 'rspec-rails'
  gem 'factory_bot_rails'
  gem 'faker'
end

# Development only
group :development do
  gem 'web-console'
  gem 'spring'
  gem 'rubocop'
end

# Test only
group :test do
  gem 'capybara'
  gem 'webdrivers'
  gem 'database_cleaner'
end

# Production only
group :production do
  gem 'rack-timeout'
  gem 'newrelic_rpm'
end
```

```bash
# Install without certain groups
bundle install --without production

# Install only certain groups
bundle install --only development test
```

### Laravel (composer.json)

```json
{
    "require": {
        "php": "^8.1",
        "laravel/framework": "^10.0",
        "laravel/sanctum": "^3.2"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9.1",
        "laravel/breeze": "^1.0",
        "laravel/pint": "^1.0",
        "phpunit/phpunit": "^10.0"
    }
}
```

```bash
# Install without dev dependencies (production)
composer install --no-dev

# Install with dev dependencies (development)
composer install

# Update only production dependencies
composer update --no-dev
```

---

## Version Constraints

### Rails (Gemfile)

```ruby
# Exact version
gem 'rails', '7.0.4'

# Pessimistic version (>= 7.0.0, < 7.1.0)
gem 'rails', '~> 7.0'

# Greater than or equal
gem 'rails', '>= 7.0'

# Range
gem 'rails', '>= 7.0', '< 8.0'

# Git repository
gem 'devise', git: 'https://github.com/heartcombo/devise.git'

# Local path (development)
gem 'my_gem', path: '../my_gem'

# Specific branch
gem 'devise', git: 'https://github.com/heartcombo/devise.git', branch: 'main'
```

### Laravel (composer.json)

```json
{
    "require": {
        "laravel/framework": "10.0.4",        // Exact version
        "laravel/sanctum": "^3.2",            // >= 3.2.0, < 4.0.0
        "laravel/tinker": "~2.8",             // >= 2.8.0, < 3.0.0
        "spatie/laravel-permission": ">=5.0", // Greater than or equal
        "vendor/package": ">=1.0 <2.0"        // Range
    }
}
```

```json
// Git repository
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/vendor/package.git"
        }
    ],
    "require": {
        "vendor/package": "dev-main"
    }
}

// Local path (development)
{
    "repositories": [
        {
            "type": "path",
            "url": "../my-package"
        }
    ],
    "require": {
        "vendor/my-package": "@dev"
    }
}
```

---

## Autoloading

### Rails

```ruby
# Automatic with Zeitwerk (Rails 6+)
# Files in app/ are automatically loaded

# config/application.rb
config.autoload_paths << Rails.root.join('lib')
config.eager_load_paths << Rails.root.join('lib')

# No manual require needed:
# app/models/user.rb → User class available everywhere
```

### Laravel

```json
// composer.json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        },
        "files": [
            "app/helpers.php"
        ]
    }
}
```

```bash
# Regenerate autoloader after changes
composer dump-autoload

# Optimized autoloader (production)
composer dump-autoload -o
```

```php
// Usage (automatic with PSR-4)
// app/Models/User.php → App\Models\User
use App\Models\User;

$user = new User();
```

---

## Scripts / Hooks

### Rails (Rakefile)

```ruby
# Rakefile or lib/tasks/custom.rake
namespace :deploy do
  desc "Clear application cache"
  task :clear_cache => :environment do
    Rails.cache.clear
    puts "Cache cleared!"
  end
end

# Run with
# rake deploy:clear_cache
```

### Laravel (composer.json)

```json
{
    "scripts": {
        "post-install-cmd": [
            "@php artisan key:generate --ansi",
            "@php artisan storage:link"
        ],
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ],
        "post-autoload-dump": [
            "Illuminate\\Foundation\\ComposerScripts::postAutoloadDump",
            "@php artisan package:discover --ansi"
        ],
        "clear": [
            "@php artisan cache:clear",
            "@php artisan config:clear",
            "@php artisan route:clear",
            "@php artisan view:clear"
        ]
    }
}
```

```bash
# Run custom script
composer run-script clear

# Or just
composer clear
```

---

## Popular Packages Comparison

| Purpose | Rails Gem | Laravel Package |
|---------|-----------|-----------------|
| **Authentication** | devise | laravel/breeze, laravel/jetstream |
| **Authorization** | pundit, cancancan | Laravel Policies/Gates |
| **API Authentication** | devise_token_auth | laravel/sanctum, laravel/passport |
| **Testing** | rspec-rails | phpunit (built-in) |
| **Factories** | factory_bot_rails | Laravel Factories (built-in) |
| **Fake Data** | faker | fakerphp/faker |
| **Pagination** | kaminari, will_paginate | Laravel Pagination (built-in) |
| **File Uploads** | carrierwave, paperclip | Laravel Storage (built-in) |
| **Background Jobs** | sidekiq | Laravel Queues (built-in) |
| **Debugging** | pry, byebug | laravel/telescope, barryvdh/laravel-debugbar |
| **Code Quality** | rubocop | laravel/pint, squizlabs/php_codesniffer |
| **Admin Panel** | activeadmin, rails_admin | laravel/nova (paid), backpack |
| **Search** | ransack, searchkick | laravel/scout, algolia/algoliasearch-laravel |
| **State Machine** | aasm | spatie/laravel-model-states |
| **Permissions** | pundit, cancancan | spatie/laravel-permission |
| **Soft Deletes** | paranoia | Laravel (built-in) |
| **Slugs** | friendly_id | spatie/laravel-sluggable |
| **Tags** | acts-as-taggable-on | spatie/laravel-tags |
| **Money** | money-rails | brick/money, money/money |
| **Cron Jobs** | whenever | Laravel Task Scheduler (built-in) |

---

## Configuration

### Rails

```ruby
# Gemfile
source 'https://rubygems.org'

# Use specific gem source
source 'https://my-private-registry.com' do
  gem 'private_gem'
end

# Gemfile.lock
# Auto-generated, commit to Git
# Contains exact versions of all dependencies
```

### Laravel

```json
// composer.json
{
    "repositories": [
        {
            "type": "composer",
            "url": "https://my-private-registry.com"
        }
    ]
}

// composer.lock
// Auto-generated, commit to Git
// Contains exact versions of all dependencies
```

---

## Common Workflows

### Installing New Project

**Rails:**
```bash
git clone repo
cd repo
bundle install
rails db:create db:migrate db:seed
rails server
```

**Laravel:**
```bash
git clone repo
cd repo
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

### Updating Dependencies

**Rails:**
```bash
bundle update
git add Gemfile.lock
git commit -m "Update dependencies"
```

**Laravel:**
```bash
composer update
git add composer.lock
git commit -m "Update dependencies"
```

### Production Deployment

**Rails:**
```bash
bundle install --deployment --without development test
bundle exec rails assets:precompile
```

**Laravel:**
```bash
composer install --no-dev --optimize-autoloader
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## Remember

1. **`Gemfile` = `composer.json`** - dependency definitions
2. **`Gemfile.lock` = `composer.lock`** - exact versions (commit both!)
3. **`bundle install` = `composer install`** - install dependencies
4. **`bundle exec` not needed** for Laravel (no command pollution)
5. **`require` = production**, **`require-dev` = development/test**
6. **Composer autoloading** requires `composer dump-autoload` after file changes
7. **Rails autoloading** is automatic with Zeitwerk
8. **Both lock files** should be committed to version control
9. **Packagist.org** (Composer) = RubyGems.org (Bundler)
10. **Many features** in Laravel are built-in, while Rails uses gems
