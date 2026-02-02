# 🚀 Start Here - Laravel for Rails Developers

Welcome! This guide will help you transition from Ruby on Rails to Laravel.

## 📖 What You'll Find Here

**17 comprehensive cheatsheets** with side-by-side Rails vs Laravel comparisons. Each cheatsheet shows you how to do the same thing in both frameworks.

---

## 🎯 Your Learning Path

### Week 1: Fundamentals (Must Read!)

**Day 1-2: Syntax & Basics**
1. [01 - Syntax Differences](./01-syntax-differences.md) - PHP vs Ruby syntax
2. [09 - Common Gotchas](./09-common-gotchas.md) - Avoid these mistakes!

**Day 3-5: Core Concepts**
3. [02 - Models & Eloquent](./02-models-eloquent.md) - ⭐ Most important! ActiveRecord vs Eloquent
4. [03 - Migrations](./03-migrations.md) - Database migrations
5. [04 - Routes](./04-routes.md) - Routing system
6. [05 - Blade Templates](./05-blade-templates.md) - ERB vs Blade
7. [06 - Controllers](./06-controllers.md) - Controller patterns

### Week 2: Development Tools

8. [07 - Artisan Commands](./07-artisan-commands.md) - CLI tools
9. [08 - Testing](./08-testing.md) - PHPUnit vs RSpec
10. [11 - Directory Structure](./11-directory-structure.md) - Where files go

### Week 3: Essential Services

11. [10 - Helpful Facades](./10-helpful-facades.md) - Cache, Storage, Mail
12. [12 - Authentication](./12-authentication.md) - Devise vs Breeze
13. [13 - Background Jobs](./13-background-jobs.md) - ActiveJob vs Queues

### Week 4: Advanced Topics

14. [14 - API Development](./14-api-development.md) - Building APIs
15. [15 - Asset Pipeline](./15-asset-pipeline.md) - CSS/JS compilation
16. [16 - Package Management](./16-package-management.md) - Gems vs Packages
17. [17 - Real-time Features](./17-realtime.md) - WebSockets

---

## ⚡ Quick Start (15 minutes)

If you just need to start coding NOW:

1. **Read these 3 critical sections:**
   - [Common Gotchas](./09-common-gotchas.md) - Avoid the top 15 mistakes
   - [Models: The ->get() Rule](./02-models-eloquent.md#basic-crud-operations) - Why queries need ->get()
   - [Controllers: Route Model Binding](./06-controllers.md) - Auto-fetch models

2. **Bookmark for reference:**
   - [Artisan Commands](./07-artisan-commands.md) - Your daily CLI companion
   - [Blade Templates](./05-blade-templates.md) - Template syntax

3. **Start building!** Reference other cheatsheets as needed.

---

## 🔥 Most Common Questions

### "Why do I need ->get()?"
```php
// ❌ WRONG - Only creates query, doesn't execute
$posts = Post::where('status', 'published');

// ✅ CORRECT - Executes query and returns results
$posts = Post::where('status', 'published')->get();
```
Read: [02 - Models & Eloquent](./02-models-eloquent.md)

### "What's $fillable?"
```php
// Required for security - prevents mass assignment
protected $fillable = ['title', 'body'];
```
Read: [02 - Models & Eloquent](./02-models-eloquent.md#mass-assignment-protection)

### "Where do I put CSRF token?"
```blade
<form method="POST">
    @csrf  <!-- Required for all POST/PUT/DELETE -->
</form>
```
Read: [09 - Common Gotchas](./09-common-gotchas.md#3-forgot-csrf-token-in-forms)

### "How do I see all routes?"
```bash
php artisan route:list
```
Read: [07 - Artisan Commands](./07-artisan-commands.md)

---

## 📋 Rails → Laravel Quick Reference

| I want to... | Rails | Laravel |
|--------------|-------|---------|
| Start server | `rails server` | `php artisan serve` |
| Console | `rails console` | `php artisan tinker` |
| Run migrations | `rails db:migrate` | `php artisan migrate` |
| Create model | `rails g model Post` | `php artisan make:model Post -mfsc` |
| All posts | `Post.all` | `Post::all()` |
| Where query | `Post.where(...)` | `Post::where(...)->get()` |
| Current user | `current_user` | `auth()->user()` |
| Redirect | `redirect_to posts_path` | `redirect()->route('posts.index')` |
| Flash message | `redirect_to posts_path, notice: '...'` | `redirect()->with('success', '...')` |

---

## 💡 Pro Tips

1. **Laravel uses lazy query execution** - Always add `->get()` to execute queries
2. **Mass assignment is protected by default** - Define `$fillable` in models
3. **CSRF is mandatory** - Add `@csrf` to all forms
4. **Route Model Binding is magic** - Type-hint models in controllers
5. **Artisan is powerful** - Use `php artisan` for everything
6. **Facades are convenient** - `Cache::`, `Storage::`, `Mail::`, etc.

---

## 🎓 Learning Philosophy

Each cheatsheet follows this pattern:

1. **Complete Rails example** ← What you know
2. **Complete Laravel equivalent** ← What you need to learn
3. **Side-by-side comparison** ← See the differences
4. **Real-world examples** ← Practical usage
5. **Remember section** ← Key takeaways

This means you can:
- ✅ Learn by comparison (fastest way!)
- ✅ Use as quick reference while coding
- ✅ Understand WHY Laravel does things differently

---

## �� Next Steps

1. **Start with Week 1 cheatsheets** (01-06)
2. **Build a small CRUD app** to practice
3. **Reference cheatsheets** as you code
4. **Join Laravel community** for help

---

## 📚 Additional Resources

- [Laravel Documentation](https://laravel.com/docs) - Official docs
- [Laracasts](https://laracasts.com) - Video tutorials
- [Laravel News](https://laravel-news.com) - Stay updated

---

**Ready to start?** → Go to [01 - Syntax Differences](./01-syntax-differences.md)

**Need quick help?** → Go to [09 - Common Gotchas](./09-common-gotchas.md)

**Building an app?** → Use [cheatsheets/README.md](./README.md) for task-based lookup

---

Good luck! You'll love Laravel. 🎉
