# Routes

Complete guide to routing in Laravel, with side-by-side Rails comparisons.

---

## Complete Routes File Comparison: Rails vs Laravel

### Rails Routes (config/routes.rb)

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # Root route
  root 'posts#index'
  
  # Resource routing - generates 7 RESTful routes
  resources :posts do
    # Nested resources
    resources :comments, only: [:create, :destroy]
    
    # Custom member routes (single record)
    member do
      post 'publish'
      post 'unpublish'
    end
    
    # Custom collection routes (all records)
    collection do
      get 'drafts'
      get 'published'
    end
  end
  
  # Custom routes
  get 'about', to: 'pages#about', as: 'about'
  get 'contact', to: 'pages#contact'
  post 'contact', to: 'pages#submit_contact'
  
  # Namespaced routes (for admin area)
  namespace :admin do
    resources :users
    resources :posts
  end
  
  # Constraints
  get 'posts/:id', to: 'posts#show', constraints: { id: /\d+/ }
  
  # Redirects
  get '/old-path', to: redirect('/new-path')
  
  # Authentication routes (if using Devise)
  devise_for :users
end
```

### Laravel Routes (routes/web.php)

```php
// routes/web.php
use App\Http\Controllers\PostController;
use App\Http\Controllers\PageController;
use App\Http\Controllers\CommentController;
use App\Http\Controllers\Admin\UserController as AdminUserController;
use Illuminate\Support\Facades\Route;

// Root route
Route::get('/', [PostController::class, 'index'])->name('home');

// Resource routing - generates 7 RESTful routes
Route::resource('posts', PostController::class);
// Creates routes: index, create, store, show, edit, update, destroy

// Resource with nested resources
Route::resource('posts.comments', CommentController::class)
    ->only(['store', 'destroy']);
// Creates: posts/{post}/comments (POST), posts/{post}/comments/{comment} (DELETE)

// Custom member routes (single record)
Route::post('/posts/{post}/publish', [PostController::class, 'publish'])
    ->name('posts.publish');
Route::post('/posts/{post}/unpublish', [PostController::class, 'unpublish'])
    ->name('posts.unpublish');

// Custom collection routes (all records)
Route::get('/posts/drafts', [PostController::class, 'drafts'])
    ->name('posts.drafts');
Route::get('/posts/published', [PostController::class, 'published'])
    ->name('posts.published');

// Custom routes
Route::get('/about', [PageController::class, 'about'])->name('about');
Route::get('/contact', [PageController::class, 'contact'])->name('contact');
Route::post('/contact', [PageController::class, 'submitContact'])->name('contact.submit');

// Namespaced/Prefixed routes (for admin area)
Route::prefix('admin')->name('admin.')->middleware('auth')->group(function () {
    Route::resource('users', AdminUserController::class);
    Route::resource('posts', Admin\PostController::class);
});

// Route with constraints
Route::get('/posts/{id}', [PostController::class, 'show'])
    ->where('id', '[0-9]+')
    ->name('posts.show');

// Redirects
Route::redirect('/old-path', '/new-path');
Route::redirect('/old-path', '/new-path', 301);  // Permanent redirect
Route::permanentRedirect('/old-url', '/new-url');

// Authentication routes (if using Breeze/Jetstream)
// These are automatically registered:
// Login: /login (GET, POST)
// Register: /register (GET, POST)
// Logout: /logout (POST)
// Password Reset: /forgot-password, /reset-password
```

---

## Rails vs Laravel Quick Comparison

| Rails | Laravel |
|-------|---------|
| `routes.rb` | `routes/web.php` or `routes/api.php` |
| `get 'posts', to: 'posts#index'` | `Route::get('/posts', [PostController::class, 'index'])` |
| `resources :posts` | `Route::resource('posts', PostController::class)` |
| `get 'posts/:id', to: 'posts#show', as: 'post'` | `Route::get('/posts/{id}', ...)->name('posts.show')` |
| `post_path(@post)` | `route('posts.show', $post)` |
| `namespace :admin` | `Route::prefix('admin')->group(...)` |

## Basic Routes

```php
// Closures (YES, they work!)
Route::get('/hello', function () {
    return 'Hello World';
});

// Controller actions
Route::get('/posts', [PostController::class, 'index']);
Route::post('/posts', [PostController::class, 'store']);

// Named routes
Route::get('/posts/{post}', [PostController::class, 'show'])
    ->name('posts.show');
```

## Resource Routes

```php
// Creates 7 RESTful routes
Route::resource('posts', PostController::class);

// Generated routes:
// GET    /posts          -> index
// GET    /posts/create   -> create
// POST   /posts          -> store
// GET    /posts/{post}   -> show
// GET    /posts/{post}/edit -> edit
// PUT    /posts/{post}   -> update
// DELETE /posts/{post}   -> destroy

// Partial resources
Route::resource('posts', PostController::class)
    ->only(['index', 'show']);

Route::resource('posts', PostController::class)
    ->except(['create', 'edit']);

// API resource (no create/edit)
Route::apiResource('posts', PostController::class);
```

## Route Parameters

```php
// Required parameter
Route::get('/posts/{id}', [PostController::class, 'show']);

// Accessing in controller
public function show($id) {
    $post = Post::findOrFail($id);
}

// Optional parameter
Route::get('/posts/{status?}', function ($status = 'all') {
    return "Status: $status";
});

// Multiple parameters
Route::get('/posts/{category}/{slug}', [PostController::class, 'show']);

// Constraints (regex)
Route::get('/posts/{id}', [PostController::class, 'show'])
    ->where('id', '[0-9]+');

Route::get('/posts/{slug}', [PostController::class, 'show'])
    ->where('slug', '[a-z-]+');

// Multiple constraints
Route::get('/users/{id}/{name}', function ($id, $name) {
    //
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);

// Global constraints (in RouteServiceProvider)
Route::pattern('id', '[0-9]+');
```

## Route Model Binding

### Implicit Binding

```php
// Automatic binding by ID
Route::get('/posts/{post}', function (Post $post) {
    return $post; // Laravel auto-fetches Post::findOrFail($id)
});

// In controller
public function show(Post $post) {
    // $post is already fetched!
    return view('posts.show', compact('post'));
}

// Binding by custom key (slug)
Route::get('/posts/{post:slug}', function (Post $post) {
    return $post; // Finds by slug instead of id
});

// In Model - define default route key
public function getRouteKeyName()
{
    return 'slug'; // Now all bindings use slug by default
}
```

### Scoped Bindings

```php
// Nested resources with scoped binding
Route::get('/posts/{post}/comments/{comment}', function (Post $post, Comment $comment) {
    // Ensures comment belongs to post
    // Equivalent to: $post->comments()->findOrFail($comment->id)
})->scopeBindings();

// In routes file
Route::get('/users/{user}/posts/{post:slug}', ...)
    ->scopeBindings();
```

### Custom Resolution

```php
// In RouteServiceProvider
public function boot()
{
    Route::bind('post', function ($value) {
        return Post::where('slug', $value)
            ->orWhere('id', $value)
            ->firstOrFail();
    });
}
```

## Route Groups

```php
// Middleware
Route::middleware(['auth', 'verified'])->group(function () {
    Route::resource('posts', PostController::class);
});

// Prefix
Route::prefix('admin')->group(function () {
    Route::get('/users', ...); // /admin/users
    Route::get('/posts', ...); // /admin/posts
});

// Named routes prefix
Route::name('admin.')->group(function () {
    Route::get('/posts', ...)->name('posts'); // Route name: admin.posts
});

// Namespace (for organizing controllers)
Route::namespace('Admin')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// Domain routing (multi-tenant)
Route::domain('{account}.example.com')->group(function () {
    Route::get('/', function ($account) {
        // Handle subdomain
    });
});

// Combined
Route::prefix('admin')
    ->middleware('auth')
    ->name('admin.')
    ->group(function () {
        Route::resource('posts', PostController::class);
        Route::resource('users', UserController::class);
    });

// Nested groups
Route::middleware('auth')->group(function () {
    Route::prefix('admin')->group(function () {
        // /admin routes with auth
    });
});
```

## Generating URLs

```php
// Named routes (recommended)
route('posts.index')              // /posts
route('posts.show', $post)        // /posts/1
route('posts.show', ['post' => 1]) // /posts/1

// With query parameters
route('posts.index', ['status' => 'published'])
// /posts?status=published

// Check if route exists
if (Route::has('posts.show')) {
    // Route exists
}

// Current route name
if (request()->routeIs('posts.*')) {
    // Current route starts with 'posts.'
}

// In Blade templates
<a href="{{ route('posts.show', $post) }}">View</a>
<a href="{{ route('posts.index', ['status' => 'published']) }}">Published</a>

// Check active route
<li class="{{ request()->routeIs('posts.index') ? 'active' : '' }}">

// URL generation (without route names)
url('/posts')                     // http://example.com/posts
url('/posts', [1])                // http://example.com/posts/1

// Secure URL
secure_url('/posts')              // https://example.com/posts
```

## Listing Routes

```bash
# All routes
php artisan route:list

# Filter by name
php artisan route:list --name=posts

# Filter by path
php artisan route:list --path=admin

# Filter by method
php artisan route:list --method=GET

# Show middleware
php artisan route:list --columns=uri,name,middleware

# Reverse sort
php artisan route:list --reverse
```

## Common Patterns

```php
// Redirect
Route::redirect('/old-url', '/new-url');
Route::redirect('/old-url', '/new-url', 301);

// Permanent redirect
Route::permanentRedirect('/old-url', '/new-url');

// View (no controller needed)
Route::view('/welcome', 'welcome');
Route::view('/welcome', 'welcome', ['name' => 'Laravel']);

// Multiple HTTP methods
Route::match(['get', 'post'], '/contact', [ContactController::class, 'handle']);
Route::any('/debug', function () {
    // Matches any HTTP verb (GET, POST, PUT, etc.)
});

// Fallback (404 handler)
Route::fallback(function () {
    return view('errors.404');
});

// Invokable controllers (single action)
Route::get('/export', ExportController::class);

// In controller:
class ExportController extends Controller
{
    public function __invoke()
    {
        // Handle export logic
    }
}
```

## Rate Limiting

```php
// In routes/api.php or routes/web.php
Route::middleware('throttle:60,1')->group(function () {
    // 60 requests per minute
    Route::get('/api/posts', [PostController::class, 'index']);
});

// Different limits for authenticated vs guest users
Route::middleware('throttle:rate_limit')->group(function () {
    Route::get('/api/posts', [PostController::class, 'index']);
});

// In RouteServiceProvider
protected function configureRateLimiting()
{
    RateLimiter::for('api', function (Request $request) {
        return $request->user()
            ? Limit::perMinute(100)  // Authenticated users
            : Limit::perMinute(10);   // Guest users
    });
    
    // Named rate limiter
    RateLimiter::for('uploads', function (Request $request) {
        return Limit::perMinute(10)->by($request->user()->id);
    });
}

// Usage
Route::middleware('throttle:uploads')->post('/upload', ...);
```

## Remember

1. **Resource routes create 7 RESTful routes** (index, create, store, show, edit, update, destroy)
2. **Named routes make URL changes easier** - use `route()` helper everywhere
3. **Route Model Binding auto-fetches models** - type-hint models in controller methods
4. **Use `route()` helper to generate URLs** - never hardcode URLs
5. **Group routes by middleware/prefix** - keeps routes organized
6. **Scoped bindings ensure child belongs to parent** - use `->scopeBindings()`
7. **Routes in `web.php` have sessions/CSRF**, routes in `api.php` are stateless
8. **Rate limiting protects from abuse** - use throttle middleware
