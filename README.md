# Laravel for Ruby on Rails Developers

## Overview

Complete documentation for Ruby on Rails developers transitioning to Laravel. Features **18 comprehensive cheatsheets** with side-by-side Rails vs Laravel comparisons.

**👉 [START HERE - Quick Start Guide](./cheatsheets/00-start-here.md)**

---

## Documentation Structure

### Comprehensive Cheatsheets

**[cheatsheets/](./cheatsheets/)** - 17 comprehensive reference guides

All cheatsheets include side-by-side Rails vs Laravel comparisons with complete working examples. Perfect for both learning and daily reference.

#### Core Concepts
| Cheatsheet | Description |
|------------|-------------|
| [01 - Syntax Differences](./cheatsheets/01-syntax-differences.md) | Ruby/Rails vs PHP/Laravel syntax |
| [02 - Models & Eloquent](./cheatsheets/02-models-eloquent.md) | ActiveRecord vs Eloquent ORM |
| [03 - Migrations](./cheatsheets/03-migrations.md) | Database migrations |
| [04 - Routes](./cheatsheets/04-routes.md) | Routing configuration |
| [05 - Blade Templates](./cheatsheets/05-blade-templates.md) | ERB vs Blade templates |
| [06 - Controllers](./cheatsheets/06-controllers.md) | Controller patterns |

#### Tools & Testing
| Cheatsheet | Description |
|------------|-------------|
| [07 - Artisan Commands](./cheatsheets/07-artisan-commands.md) | Rails CLI vs Artisan |
| [08 - Testing](./cheatsheets/08-testing.md) | RSpec/Minitest vs PHPUnit/Pest |
| [09 - Common Gotchas](./cheatsheets/09-common-gotchas.md) | Common mistakes & solutions |

#### Services & Infrastructure
| Cheatsheet | Description |
|------------|-------------|
| [10 - Helpful Facades](./cheatsheets/10-helpful-facades.md) | Cache, Storage, Mail, DB |
| [11 - Directory Structure](./cheatsheets/11-directory-structure.md) | Folder organization |
| [12 - Authentication](./cheatsheets/12-authentication.md) | Devise vs Breeze/Jetstream |
| [13 - Background Jobs](./cheatsheets/13-background-jobs.md) | ActiveJob vs Queues |

#### Advanced Topics
| Cheatsheet | Description |
|------------|-------------|
| [14 - API Development](./cheatsheets/14-api-development.md) | Rails API vs Laravel API |
| [15 - Asset Pipeline](./cheatsheets/15-asset-pipeline.md) | Sprockets vs Vite |
| [16 - Package Management](./cheatsheets/16-package-management.md) | Bundler vs Composer |
| [17 - Real-time Features](./cheatsheets/17-realtime.md) | ActionCable vs Broadcasting |

---

## Getting Started

### For New Laravel Developers

1. Begin with [Syntax Differences](./cheatsheets/01-syntax-differences.md) to understand PHP and Laravel syntax
2. Review [Common Gotchas](./cheatsheets/09-common-gotchas.md) to avoid typical mistakes
3. Study [Models & Eloquent](./cheatsheets/02-models-eloquent.md) - the most important difference from Rails
4. Read through cheatsheets 3-6 for core concepts
5. Reference other cheatsheets as you build your application

### For Experienced Laravel Developers

1. Use cheatsheets as daily reference for syntax lookups
2. Check Rails comparisons to help explain Laravel to Rails developers
3. Reference advanced cheatsheets (13-17) for complex features

### For Troubleshooting

1. Check [Common Gotchas](./cheatsheets/09-common-gotchas.md) first
2. Search relevant cheatsheet for your topic
3. Look at Rails vs Laravel comparisons to understand the difference

---

## Key Differences from Rails

### Query Execution

Laravel uses lazy query execution. Queries must be explicitly executed:

```php
// Incorrect - query not executed
$posts = Post::where('status', 'published');

// Correct - query executed with get()
$posts = Post::where('status', 'published')->get();
```

### Mass Assignment Protection

Models require explicit definition of fillable or guarded attributes:

```php
class Post extends Model {
    protected $fillable = ['title', 'body'];
}
```

### CSRF Protection

All forms require CSRF token inclusion:

```blade
<form method="POST" action="/posts">
    @csrf
    <input type="text" name="title">
    <button type="submit">Submit</button>
</form>
```

### Resource Routes

Single declaration creates seven RESTful routes:

```php
Route::resource('posts', PostController::class);
// Generates: index, create, store, show, edit, update, destroy
```

### Variable Syntax

PHP requires dollar sign prefix for all variables:

```php
$user = User::find(1);  // Correct
user = User::find(1);   // Syntax error
```

---

## Essential Commands

```bash
# Development server
php artisan serve

# Interactive REPL
php artisan tinker

# Database migrations
php artisan migrate

# Model generation with related files
php artisan make:model Post -mfsc
# Flags: -m (migration), -f (factory), -s (seeder), -c (controller)

# Route inspection
php artisan route:list

# Test execution
php artisan test

# Cache clearing
php artisan optimize:clear
```

---

## Recommended Learning Path

### Week 1: Foundation

- Project structure and organization
- Routing configuration
- Controller basics
- Blade templating

### Week 2: Database

- Eloquent ORM fundamentals
- Model relationships
- Database migrations
- Query building

### Week 3: Advanced Features

- Authentication and authorization
- Form validation
- Testing strategies
- API development

### Week 4: Production Readiness

- Caching strategies
- Background job processing
- File storage management
- Deployment preparation

---

## Frequently Asked Questions

### Why is `->get()` required in Laravel?

Laravel implements lazy query execution for performance optimization. Query builders construct SQL statements but do not execute them until an execution method (`get()`, `first()`, `count()`, etc.) is called.

### What is the `compact()` function?

The `compact()` function is a PHP helper that creates an associative array from variable names:

```php
$posts = Post::all();
compact('posts');  // Returns: ['posts' => $posts]
```

### Do routes accept closures?

Yes, routes accept both closures and controller method references:

```php
Route::get('/hello', function() { 
    return 'Hello World'; 
});

Route::get('/posts', [PostController::class, 'index']);
```

### What is the difference between `$fillable` and `$guarded`?

- `$fillable`: Whitelist approach - only specified attributes can be mass-assigned
- `$guarded`: Blacklist approach - all attributes except specified ones can be mass-assigned

---

## External Resources

- [Official Laravel Documentation](https://laravel.com/docs)
- [Laracasts Video Tutorials](https://laracasts.com)
- [Laravel News](https://laravel-news.com)

---

## Technical Specifications

- **Framework Version**: Laravel 10+
- **PHP Version**: 8.1+
- **Focus**: Modern Laravel best practices and conventions

---

## Contributing

Contributions to improve this documentation are welcome. Please ensure all examples are tested and follow Laravel conventions.
