# Laravel Cheatsheets for Rails Developers

Quick reference guides for Laravel concepts, organized by topic with side-by-side Rails comparisons.

## 📚 All 17 Cheatsheets

### Part 1: Syntax & Basics
- **[01 - Syntax Differences](./01-syntax-differences.md)**  
  Rails vs Laravel syntax comparison. Variable prefixes, method calls, arrays, string interpolation, and common mistakes.

### Part 2: Core Framework Concepts
- **[02 - Models & Eloquent](./02-models-eloquent.md)**  
  Eloquent ORM vs ActiveRecord. Complete comparison with CRUD operations, relationships, mass assignment, and scopes.

- **[03 - Migrations](./03-migrations.md)**  
  Laravel migrations vs Rails migrations. Creating, modifying, and rolling back database changes with BEFORE/AFTER examples.

- **[04 - Routes](./04-routes.md)**  
  Laravel routing vs Rails routes.rb. Resource routes, parameters, groups, middleware, and URL generation.

- **[05 - Blade Templates](./05-blade-templates.md)**  
  Blade templating vs ERB. Directives, layouts, components, and control structures side-by-side.

- **[06 - Controllers](./06-controllers.md)**  
  Laravel controllers vs Rails controllers. Resource controllers, validation, responses, and dependency injection.

### Part 3: CLI & Development Tools
- **[07 - Artisan Commands](./07-artisan-commands.md)**  
  Artisan vs Rails CLI. Complete command comparison for generators, migrations, testing, and server management.

- **[08 - Testing](./08-testing.md)**  
  PHPUnit/Pest vs RSpec/Minitest. Testing patterns, factories, HTTP testing, and authentication comparison.

### Part 4: Common Patterns & Gotchas
- **[09 - Common Gotchas](./09-common-gotchas.md)**  
  Mistakes Rails developers make in Laravel and how to fix them. Critical errors with examples.

- **[10 - Helpful Facades](./10-helpful-facades.md)**  
  Laravel facades with Rails equivalents. Cache, Storage, Mail, DB, Hash, Log, Queue, and more.

- **[11 - Directory Structure](./11-directory-structure.md)**  
  Laravel vs Rails directory structure. Complete folder comparison with explanations.

- **[12 - Authentication & Authorization](./12-authentication.md)**  
  Devise vs Breeze/Jetstream. Pundit/CanCanCan vs Gates/Policies with complete feature comparison.

### Part 5: Advanced Features
- **[13 - Background Jobs](./13-background-jobs.md)**  
  ActiveJob/Sidekiq vs Laravel Queues. Job creation, dispatching, workers, and monitoring.

- **[14 - API Development](./14-api-development.md)**  
  Rails API mode vs Laravel API. Resources, authentication (Sanctum/Passport), validation, and testing.

- **[15 - Asset Pipeline](./15-asset-pipeline.md)**  
  Sprockets/Webpacker vs Vite/Mix. CSS/JS compilation, frameworks (React/Vue), and deployment.

- **[16 - Package Management](./16-package-management.md)**  
  Bundler/Gemfile vs Composer/composer.json. Complete dependency management comparison.

- **[17 - Real-time Features](./17-realtime.md)**  
  ActionCable vs Laravel Broadcasting. WebSockets, presence channels, and chat examples.

---

## 🎯 How to Use These Cheatsheets

### By Experience Level

**Rails Developers New to Laravel:**
1. Start with [01 - Syntax Differences](./01-syntax-differences.md) - critical for avoiding syntax errors
2. Read [09 - Common Gotchas](./09-common-gotchas.md) - prevent common mistakes
3. Review [02 - Models & Eloquent](./02-models-eloquent.md) - understand the ORM differences
4. Reference other cheatsheets as needed for specific features

**Intermediate Laravel Users:**
- Keep relevant cheatsheets open while coding
- Use as quick syntax reference
- Compare Rails patterns with Laravel equivalents

**Quick Lookups:**
- Ctrl+F to search within cheatsheets
- Each cheatsheet has a "Remember" section at the end
- Quick reference tables show Rails → Laravel mappings

### By Task

| What You're Doing | Cheatsheet to Reference |
|-------------------|-------------------------|
| Writing models | 02 - Models & Eloquent |
| Database changes | 03 - Migrations |
| Defining routes | 04 - Routes |
| Creating views | 05 - Blade Templates |
| Building controllers | 06 - Controllers |
| Running commands | 07 - Artisan Commands |
| Writing tests | 08 - Testing |
| Debugging errors | 09 - Common Gotchas |
| Using Cache/Storage/Mail | 10 - Helpful Facades |
| Finding files | 11 - Directory Structure |
| User authentication | 12 - Authentication |
| Background processing | 13 - Background Jobs |
| Building APIs | 14 - API Development |
| Managing assets | 15 - Asset Pipeline |
| Installing packages | 16 - Package Management |
| Real-time features | 17 - Real-time Features |

---

## 📖 Complement with Main Guide

These cheatsheets are designed for **quick reference**. For comprehensive explanations and deeper understanding, see:

- **[LARAVEL_FOR_RAILS_DEVELOPERS.md](../LARAVEL_FOR_RAILS_DEVELOPERS.md)** - Main guide with detailed comparisons, examples, and best practices

---

## 🔗 Quick Links to Common Issues

**Most Common Needs:**
- [Forgot `->get()`?](./09-common-gotchas.md#1-forgot-get) - The #1 mistake
- [Mass assignment error?](./09-common-gotchas.md#2-no-mass-assignment-protection)
- [419 CSRF error?](./09-common-gotchas.md#3-forgot-csrf-token-in-forms)
- [What routes does `Route::resource()` create?](./04-routes.md#resource-routes)
- [How do I change column type?](./03-migrations.md#modifying-columns)
- [Testing HTTP requests?](./08-testing.md#http-testing)
- [Rails commands → Laravel commands?](./07-artisan-commands.md)
- [Devise → Breeze comparison?](./12-authentication.md)
- [ActionCable → Broadcasting?](./17-realtime.md)

---

## 📊 Cheatsheet Categories

### 🎨 Frontend & Templates
- 05 - Blade Templates
- 15 - Asset Pipeline

### 🗄️ Database & Models
- 02 - Models & Eloquent
- 03 - Migrations

### 🔌 HTTP & APIs
- 04 - Routes
- 06 - Controllers
- 14 - API Development

### 🔒 Security & Auth
- 12 - Authentication & Authorization
- 09 - Common Gotchas (CSRF section)

### ⚙️ Background & Real-time
- 13 - Background Jobs
- 17 - Real-time Features

### 🛠️ Developer Tools
- 07 - Artisan Commands
- 08 - Testing
- 10 - Helpful Facades
- 11 - Directory Structure
- 16 - Package Management

### 🚀 Getting Started
- 01 - Syntax Differences
- 09 - Common Gotchas

---

## 💡 Pro Tips

1. **Bookmark this page** and the [Common Gotchas](./09-common-gotchas.md) cheatsheet
2. **Keep relevant cheatsheets open** in separate tabs while coding
3. **Search quickly** with Ctrl+F within each cheatsheet
4. **Check "Remember" sections** at the end of each cheatsheet for key takeaways
5. **Compare side-by-side** - each cheatsheet shows Rails vs Laravel examples
6. **Start simple** - use basic Laravel features before exploring advanced patterns

---

**Happy coding! 🚀** These cheatsheets will save you hours of debugging and searching through documentation.
