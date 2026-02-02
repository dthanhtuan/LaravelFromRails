# Common Gotchas

Quick reference for common mistakes Rails developers make when learning Laravel.

## 1. Forgot ->get()

❌ **WRONG**
```php
$posts = Post::where('status', 'published');
foreach ($posts as $post) {
    echo $post->title;  // Won't work!
}
```

✅ **CORRECT**
```php
$posts = Post::where('status', 'published')->get();
foreach ($posts as $post) {
    echo $post->title;  // Works!
}
```

**Why:** Laravel uses lazy loading. Queries don't execute until you call `->get()`, `->first()`, `->count()`, etc.

---

## 2. No Mass Assignment Protection

❌ **WRONG**
```php
class Post extends Model {
    // No $fillable or $guarded
}

Post::create($request->all());  // MassAssignmentException!
```

✅ **CORRECT**
```php
class Post extends Model {
    protected $fillable = ['title', 'body', 'status'];
}

Post::create($request->validated());  // Works!
```

**Why:** Security. Without protection, users could modify any column (like `is_admin`).

---

## 3. Forgot CSRF Token in Forms

❌ **WRONG**
```blade
<form method="POST" action="/posts">
    <input type="text" name="title">
    <button type="submit">Submit</button>
</form>
<!-- 419 Page Expired error! -->
```

✅ **CORRECT**
```blade
<form method="POST" action="/posts">
    @csrf
    <input type="text" name="title">
    <button type="submit">Submit</button>
</form>
```

**Why:** Laravel's CSRF protection requires a token for all POST/PUT/DELETE requests.

---

## 4. Forgot $ in Blade Templates

❌ **WRONG**
```blade
<h1>{{ post->title }}</h1>
```

✅ **CORRECT**
```blade
<h1>{{ $post->title }}</h1>
```

**Why:** PHP requires `$` prefix for variables.

---

## 5. Used . Instead of ::

❌ **WRONG**
```php
$posts = Post.all();  // Parse error!
```

✅ **CORRECT**
```php
$posts = Post::all();  // Works!
```

**Why:** PHP uses `::` for static methods, `->` for instance methods.

---

## 6. Forgot @method for PUT/DELETE

❌ **WRONG**
```blade
<form method="PUT" action="/posts/1">
    @csrf
    <!-- Won't work! -->
</form>
```

✅ **CORRECT**
```blade
<form method="POST" action="/posts/1">
    @csrf
    @method('PUT')
    <!-- Works! -->
</form>
```

**Why:** HTML forms only support GET and POST. `@method('PUT')` spoofs the method.

---

## 7. Forgot () on Method Calls

❌ **WRONG**
```php
$posts = Post::all;  // Error!
$count = $posts->count;  // Returns method, not result
```

✅ **CORRECT**
```php
$posts = Post::all();  // Works!
$count = $posts->count();  // Returns number
```

**Why:** PHP requires `()` for method calls, even with no arguments.

---

## 8. Used => Instead of -> 

❌ **WRONG**
```php
$post => title = 'Test';  // Parse error!
```

✅ **CORRECT**
```php
$post->title = 'Test';  // Works!
```

**Why:** `=>` is for arrays (`['key' => 'value']`), `->` is for objects.

---

## 9. Returned View from API Route

❌ **WRONG**
```php
// routes/api.php
Route::get('/posts', function () {
    return view('posts.index');  // Wrong!
});
```

✅ **CORRECT**
```php
// routes/api.php
Route::get('/posts', function () {
    return Post::all();  // Returns JSON
});
```

**Why:** API routes should return JSON, not HTML views.

---

## 10. Forgot to Run npm install

❌ **WRONG**
```bash
composer install
php artisan serve
# Vite not found error!
```

✅ **CORRECT**
```bash
composer install
npm install       # Install JS dependencies
npm run dev       # Compile assets
php artisan serve
```

**Why:** Laravel uses npm for frontend assets (Vite/Mix).

---

## 11. Forgot php artisan key:generate

❌ **WRONG**
```bash
composer create-project laravel/laravel myapp
cd myapp
php artisan serve
# "No application encryption key" error!
```

✅ **CORRECT**
```bash
composer create-project laravel/laravel myapp
cd myapp
php artisan key:generate  # Sets APP_KEY in .env
php artisan serve
```

**Why:** Laravel needs APP_KEY for encryption. Run this for every new project.

---

## 12. Forgot storage:link for File Uploads

❌ **WRONG**
```php
Storage::disk('public')->put('avatar.jpg', $file);
// Can't access from browser!
```

✅ **CORRECT**
```bash
php artisan storage:link
```

```php
Storage::disk('public')->put('avatar.jpg', $file);
// Now accessible at /storage/avatar.jpg
```

**Why:** Laravel stores public files in `storage/app/public`, but web server looks in `public/`. The symlink connects them.

---

## 13. Used Relationships as Methods Instead of Properties

❌ **WRONG**
```php
@foreach($post->comments() as $comment)
    {{ $comment->body }}
@endforeach
<!-- Returns query builder, not comments! -->
```

✅ **CORRECT**
```php
@foreach($post->comments as $comment)
    {{ $comment->body }}
@endforeach
<!-- Access as property for results -->
```

**Why:** `->comments` (property) = get results, `->comments()` (method) = query builder.

---

## 14. Assumed Empty Array is Truthy

❌ **WRONG**
```php
$items = [];
if ($items) {
    echo "Has items";  // Won't execute!
}
```

✅ **CORRECT**
```php
$items = [];
if (count($items) > 0) {
    echo "Has items";
}
// Or
if (!empty($items)) {
    echo "Has items";
}
```

**Why:** In PHP, empty arrays are falsy (unlike Ruby).

---

## 15. Forgot to Import Classes

❌ **WRONG**
```php
class PostController extends Controller {
    public function index() {
        $posts = Post::all();  // Class 'Post' not found!
    }
}
```

✅ **CORRECT**
```php
use App\Models\Post;

class PostController extends Controller {
    public function index() {
        $posts = Post::all();  // Works!
    }
}
```

**Why:** PHP requires explicit imports. IDEs usually add these automatically.

---

## Quick Checklist

Before you debug, check:
- [ ] Used `->get()` on queries?
- [ ] Added `$fillable` to model?
- [ ] Included `@csrf` in forms?
- [ ] Used `$` for variables in Blade?
- [ ] Used `::` for static methods?
- [ ] Added `()` to method calls?
- [ ] Ran `npm install` and `npm run dev`?
- [ ] Ran `php artisan key:generate`?
- [ ] Imported classes with `use`?
- [ ] Created `storage` symlink for uploads?

## Remember

1. **Queries are lazy** - use `->get()`
2. **Security first** - add `$fillable`
3. **CSRF protection** - add `@csrf`
4. **PHP syntax** - `$`, `::`, `->`, `()`
5. **Empty arrays are falsy** in PHP
6. **Import classes** with `use`
