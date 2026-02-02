# Laravel for Ruby on Rails Developers: A Deep Dive

A comprehensive guide for Rails developers transitioning to Laravel, comparing frameworks side-by-side.

## Table of Contents

1. [Philosophy & Overview](#philosophy--overview)
2. [Project Structure](#project-structure)
3. [Routing](#routing)
4. [MVC Architecture](#mvc-architecture)
5. [Database & ORM](#database--orm)
6. [Migrations](#migrations)
7. [Authentication & Authorization](#authentication--authorization)
8. [Templating Engines](#templating-engines)
9. [Asset Pipeline](#asset-pipeline)
10. [Testing](#testing)
11. [CLI Tools](#cli-tools)
12. [Package Management](#package-management)
13. [Configuration](#configuration)
14. [Background Jobs](#background-jobs)
15. [Caching](#caching)
16. [Validation](#validation)
17. [API Development](#api-development)
18. [File Storage](#file-storage)
19. [Email](#email)
20. [Real-time Features](#real-time-features)

---

## Philosophy & Overview

### Ruby on Rails
- **Convention over Configuration**: Opinionated framework with strong conventions
- **DRY (Don't Repeat Yourself)**: Core principle
- **Language**: Ruby (dynamic, object-oriented)
- **Tagline**: "Optimized for programmer happiness"

### Laravel
- **Elegant syntax**: Focus on developer experience and readability
- **Modern PHP**: Leverages PHP 8.x features
- **Service Container**: Dependency injection at its core
- **Language**: PHP (dynamic, supports strong typing)
- **Tagline**: "The PHP Framework for Web Artisans"

---

## Project Structure

### Rails Directory Structure
```
my_app/
├── app/
│   ├── controllers/     # Controller files
│   ├── models/          # Model files
│   ├── views/           # View templates
│   ├── helpers/         # View helpers
│   ├── mailers/         # Email classes
│   └── jobs/            # Background jobs
├── config/              # Configuration files
├── db/                  # Database files (migrations, seeds)
├── lib/                 # Custom library code
├── public/              # Static files (images, css, js)
├── test/ or spec/       # Test files
└── Gemfile              # Dependency definitions
```

### Laravel Directory Structure
```
my_app/
├── app/                 # Core application code
│   ├── Http/            # HTTP layer (Controllers, Middleware, Requests)
│   │   ├── Controllers/ # Controller files
│   │   ├── Middleware/  # HTTP middleware (filters)
│   │   └── Requests/    # Form request validation classes
│   ├── Models/          # Eloquent model files
│   ├── Jobs/            # Queueable job classes
│   └── Mail/            # Mailable email classes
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
├── vendor/              # Composer dependencies (like node_modules)
├── .env                 # Environment variables (NOT committed)
├── .env.example         # Example environment file (committed)
├── artisan              # Command-line interface (like rails CLI)
└── composer.json        # Dependency definitions (like Gemfile)
```

### Key Differences & Explanations

| Aspect | Rails | Laravel | Notes |
|--------|-------|---------|-------|
| Controllers Location | `app/controllers/` | `app/Http/Controllers/` | Laravel groups HTTP-related classes |
| Views Location | `app/views/` | `resources/views/` | Laravel separates "resources" from app logic |
| Models Location | `app/models/` | `app/Models/` | Similar, but Laravel capitalizes Models |
| Routes Definition | `config/routes.rb` | `routes/web.php`, `routes/api.php` | Laravel separates web vs API routes |
| Migrations | `db/migrate/` | `database/migrations/` | Laravel has dedicated database folder |
| Static Assets | `public/` | `public/` (compiled) | Source files are in `resources/` |
| Environment Config | ENV vars or `credentials.yml.enc` | `.env` file | Laravel uses dotenv exclusively |
| Dependencies Folder | (none, uses gems) | `vendor/` | Laravel dependencies live in project |

### Important Laravel-Specific Folders

**`storage/` folder** - This is where Laravel writes files:
- `storage/app/` - File uploads and generated files
- `storage/framework/` - Framework cache, sessions, views
- `storage/logs/` - Application log files
- **Must be writable** by web server (chmod 775)

**`bootstrap/cache/` folder** - Laravel caches configuration here:
- Performance optimization
- **Must be writable** by web server

**`vendor/` folder** - All Composer dependencies:
- Like Rails gems, but stored locally in project
- Never commit this folder (use `.gitignore`)
- Run `composer install` to regenerate

---

## Routing

### Rails Routing

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # Resource routing - generates 7 RESTful routes
  resources :posts
  # This creates:
  # GET    /posts          -> posts#index
  # GET    /posts/new      -> posts#new
  # POST   /posts          -> posts#create
  # GET    /posts/:id      -> posts#show
  # GET    /posts/:id/edit -> posts#edit
  # PATCH  /posts/:id      -> posts#update
  # DELETE /posts/:id      -> posts#destroy
  
  # Custom routes
  get 'about', to: 'pages#about'
  
  # Root route
  root 'posts#index'
  
  # Nested resources
  resources :posts do
    resources :comments
  end
  
  # Namespaces
  namespace :admin do
    resources :users
  end
end
```

### Laravel Routing

```php
// routes/web.php
use App\Http\Controllers\PostController;
use App\Http\Controllers\PageController;

// Resource routing - generates 7 RESTful routes
Route::resource('posts', PostController::class);
// This creates:
// GET    /posts          -> PostController@index   (posts.index)
// GET    /posts/create   -> PostController@create  (posts.create)
// POST   /posts          -> PostController@store   (posts.store)
// GET    /posts/{post}   -> PostController@show    (posts.show)
// GET    /posts/{post}/edit -> PostController@edit (posts.edit)
// PUT    /posts/{post}   -> PostController@update  (posts.update)
// DELETE /posts/{post}   -> PostController@destroy (posts.destroy)

// Partial resource routes
Route::resource('posts', PostController::class)
    ->only(['index', 'show']);

Route::resource('posts', PostController::class)
    ->except(['create', 'store']);

// API resource (excludes create and edit)
Route::apiResource('posts', PostController::class);
// Creates: index, store, show, update, destroy (no create/edit methods)

// Custom routes with closures (YES, Laravel accepts functions!)
Route::get('/about', function () {
    return view('about');
});

// With controller action
Route::get('/about', [PageController::class, 'about']);

// Root route
Route::get('/', [PostController::class, 'index']);

// Nested resources
Route::resource('posts.comments', CommentController::class);
// GET    /posts/{post}/comments
// POST   /posts/{post}/comments
// GET    /posts/{post}/comments/{comment}
// etc.

// Route groups with prefix and namespace
Route::prefix('admin')->group(function () {
    Route::resource('users', Admin\UserController::class);
});

// Named routes
Route::get('/posts/{id}', [PostController::class, 'show'])
    ->name('posts.show');

// Multiple HTTP methods
Route::match(['get', 'post'], '/contact', [ContactController::class, 'handle']);
Route::any('/debug', function () {
    // Matches any HTTP verb
});
```

### Route Parameters

**Rails:**
```ruby
get 'posts/:id', to: 'posts#show'

# Optional parameters
get 'posts(/filter/:status)', to: 'posts#index'

# Constraints
get 'posts/:id', to: 'posts#show', constraints: { id: /\d+/ }
```

**Laravel:**
```php
// Required parameters
Route::get('/posts/{id}', [PostController::class, 'show']);

// Accessing in controller
public function show($id) {
    $post = Post::findOrFail($id);
}

// Optional parameters
Route::get('/posts/{status?}', function ($status = 'all') {
    return "Status: {$status}";
});

// Multiple parameters
Route::get('/posts/{category}/{slug}', [PostController::class, 'show']);

// With type constraints (regex)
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

### Closures vs Controllers

**Using Closures (Anonymous Functions):**
```php
// Simple route with closure
Route::get('/hello', function () {
    return 'Hello World';
});

// With parameters
Route::get('/greet/{name}', function ($name) {
    return "Hello, {$name}!";
});

// Returning views
Route::get('/dashboard', function () {
    return view('dashboard', ['user' => auth()->user()]);
});

// With dependency injection
Route::get('/posts', function (Request $request) {
    $posts = Post::all();
    return view('posts.index', compact('posts'));
});

// Using request data
Route::post('/contact', function (Request $request) {
    $name = $request->input('name');
    return "Thank you, {$name}!";
});
```

**Using Controllers (Recommended for complex logic):**
```php
// Array syntax (recommended)
Route::get('/posts', [PostController::class, 'index']);

// String syntax (older Laravel versions)
Route::get('/posts', 'PostController@index');

// Invokable controllers (single action)
Route::get('/export', ExportController::class);

// In controller:
class ExportController extends Controller
{
    public function __invoke()
    {
        // Handle export
    }
}
```

### Route Model Binding

**Rails:**
```ruby
# Implicit via find(params[:id])
def show
  @post = Post.find(params[:id])
end
```

**Laravel:**
```php
// Automatic model binding (by ID)
Route::get('/posts/{post}', function (Post $post) {
    return view('posts.show', compact('post'));
});
// Laravel automatically queries: Post::findOrFail($id)

// In controller
public function show(Post $post)
{
    return view('posts.show', compact('post'));
}

// Custom key binding (use slug instead of id)
Route::get('/posts/{post:slug}', function (Post $post) {
    return view('posts.show', compact('post'));
});
// Queries: Post::where('slug', $slug)->firstOrFail()

// Configure default key in model
class Post extends Model
{
    public function getRouteKeyName()
    {
        return 'slug'; // Now {post} will use slug
    }
}

// Explicit binding (in RouteServiceProvider)
Route::model('post', Post::class);

// Custom resolution logic
Route::bind('post', function ($value) {
    return Post::where('slug', $value)
        ->orWhere('id', $value)
        ->firstOrFail();
});

// Scoped bindings (for nested routes)
Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    return $post; // Automatically scoped to user
})->scopeBindings();
// Queries: $user->posts()->where('id', $post)->firstOrFail()
```

### Route Groups

**Rails:**
```ruby
namespace :admin do
  resources :posts
  resources :users
end

# With constraints
constraints(subdomain: 'api') do
  resources :posts
end
```

**Laravel:**
```php
// Group with prefix
Route::prefix('admin')->group(function () {
    Route::get('/users', [UserController::class, 'index']); 
    // URL: /admin/users
});

// Group with middleware
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::resource('posts', PostController::class);
});

// Group with namespace
Route::namespace('Admin')->group(function () {
    Route::get('/users', [UserController::class, 'index']);
});

// Combine multiple
Route::prefix('admin')
    ->middleware('auth')
    ->name('admin.')
    ->group(function () {
        Route::get('/posts', [PostController::class, 'index'])
            ->name('posts.index'); // Route name: admin.posts.index
    });

// Subdomain routing
Route::domain('{account}.example.com')->group(function () {
    Route::get('/user/{id}', function ($account, $id) {
        return "Account: {$account}, User: {$id}";
    });
});
```

### Route Listing & Inspection

**Rails:**
```bash
rails routes
rails routes -g posts  # Filter by pattern
rails routes -c posts  # Filter by controller
```

**Laravel:**
```bash
php artisan route:list
php artisan route:list --name=posts     # Filter by name
php artisan route:list --path=admin     # Filter by path
php artisan route:list --method=GET     # Filter by method

# Output example:
# GET|HEAD  posts ..................... posts.index › PostController@index
# POST      posts ..................... posts.store › PostController@store
# GET|HEAD  posts/create .............. posts.create › PostController@create
# GET|HEAD  posts/{post} .............. posts.show › PostController@show
# PUT|PATCH posts/{post} .............. posts.update › PostController@update
# DELETE    posts/{post} .............. posts.destroy › PostController@destroy
# GET|HEAD  posts/{post}/edit ......... posts.edit › PostController@edit
```

### Generating URLs from Routes

**Rails:**
```ruby
# Named route helpers
posts_path                    # /posts
post_path(@post)             # /posts/1
new_post_path                # /posts/new
edit_post_path(@post)        # /posts/1/edit

# URL helpers (with domain)
posts_url                    # http://example.com/posts
post_url(@post)              # http://example.com/posts/1

# With parameters
post_path(@post, format: :json)  # /posts/1.json
posts_path(status: 'published')  # /posts?status=published
```

**Laravel:**
```php
// Named routes (recommended)
route('posts.index')                     // /posts
route('posts.show', $post)              // /posts/1
route('posts.show', ['post' => 1])      // /posts/1

// With query parameters
route('posts.index', ['status' => 'published'])  
// /posts?status=published

// Full URL (with domain)
route('posts.index', [], true)
// or
url()->route('posts.index')

// Check if route exists
if (Route::has('posts.show')) {
    // Route exists
}

// Current route information
Route::current();           // Current route object
Route::currentRouteName();  // Route name
Route::currentRouteAction(); // Controller action

// In Blade templates
<a href="{{ route('posts.show', $post) }}">View Post</a>

// Generating URLs without named routes
url('/posts')               // /posts
url('/posts', ['query' => 'value'])  // /posts?query=value

// Action URLs (controller-based)
action([PostController::class, 'show'], ['post' => 1])
// /posts/1
```

### Rate Limiting

**Rails:**
```ruby
# Using rack-attack gem
class Rack::Attack
  throttle('req/ip', limit: 300, period: 5.minutes) do |req|
    req.ip
  end
end
```

**Laravel:**
```php
// Built-in rate limiting
// In routes/api.php (has rate limiting by default)
Route::middleware('throttle:60,1')->group(function () {
    Route::get('/posts', [PostController::class, 'index']);
});
// 60 requests per minute

// Custom rate limiter (in RouteServiceProvider)
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});

// Multiple limits
RateLimiter::for('api', function (Request $request) {
    return [
        Limit::perMinute(100),
        Limit::perHour(1000)->by($request->user()?->id),
    ];
});

// Use in routes
Route::middleware('throttle:api')->group(function () {
    Route::apiResource('posts', PostController::class);
});
```

---

## MVC Architecture

### Controllers

#### Rails Controller

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  before_action :set_post, only: [:show, :edit, :update, :destroy]
  before_action :authenticate_user!, except: [:index, :show]
  
  def index
    @posts = Post.all
  end
  
  def show
  end
  
  def new
    @post = Post.new
  end
  
  def create
    @post = Post.new(post_params)
    
    if @post.save
      redirect_to @post, notice: 'Post created successfully.'
    else
      render :new
    end
  end
  
  def update
    if @post.update(post_params)
      redirect_to @post, notice: 'Post updated successfully.'
    else
      render :edit
    end
  end
  
  def destroy
    @post.destroy
    redirect_to posts_url, notice: 'Post deleted successfully.'
  end
  
  private
  
  def set_post
    @post = Post.find(params[:id])
  end
  
  def post_params
    params.require(:post).permit(:title, :body)
  end
end
```

#### Laravel Controller

```php
// app/Http/Controllers/PostController.php
namespace App\Http\Controllers;

use App\Models\Post;
use App\Http\Requests\StorePostRequest;  // Custom validation class
use App\Http\Requests\UpdatePostRequest; // Custom validation class
use Illuminate\Http\Request;

class PostController extends Controller
{
    // Constructor - runs before any controller method
    public function __construct()
    {
        // Apply 'auth' middleware to all methods except index and show
        // Middleware = filters/callbacks that run before controller actions
        $this->middleware('auth')->except(['index', 'show']);
    }
    
    public function index()
    {
        // Fetch all posts from database
        $posts = Post::all();
        
        // Return a view with data
        // compact('posts') creates: ['posts' => $posts]
        return view('posts.index', compact('posts'));
        
        // Alternative syntax:
        // return view('posts.index', ['posts' => $posts]);
    }
    
    public function show(Post $post)  // Route Model Binding - auto-fetches Post by ID
    {
        // No need to do: $post = Post::findOrFail($id)
        // Laravel automatically injects the Post model
        return view('posts.show', compact('post'));
    }
    
    public function create()
    {
        // Just show the form - no data needed
        return view('posts.create');
    }
    
    public function store(StorePostRequest $request)
    {
        // $request->validated() returns only validated data
        // Validation happens automatically before this code runs
        $post = Post::create($request->validated());
        
        // Redirect to show page with flash message
        return redirect()
            ->route('posts.show', $post)  // Named route with parameter
            ->with('success', 'Post created successfully.');  // Flash message
    }
    
    public function edit(Post $post)
    {
        // Show edit form with existing post data
        return view('posts.edit', compact('post'));
    }
    
    public function update(UpdatePostRequest $request, Post $post)
    {
        // Update the post with validated data
        $post->update($request->validated());
        
        return redirect()
            ->route('posts.show', $post)
            ->with('success', 'Post updated successfully.');
    }
    
    public function destroy(Post $post)
    {
        // Delete the post
        $post->delete();
        
        return redirect()
            ->route('posts.index')
            ->with('success', 'Post deleted successfully.');
    }
}
```

**Key Laravel Controller Concepts:**

1. **`compact()` function**: PHP helper that creates an array from variable names
   ```php
   $posts = [1, 2, 3];
   compact('posts')  // Returns: ['posts' => [1, 2, 3]]
   ```

2. **Route Model Binding**: Automatically fetches models
   ```php
   public function show(Post $post)  // Laravel finds Post by route {post} parameter
   ```

3. **Form Requests**: Separate classes for validation (explained in Validation section)

4. **Method Chaining**: Laravel loves chainable methods
   ```php
   return redirect()->route('posts.index')->with('success', 'Done!');
   ```

### Models

#### Rails Model (ActiveRecord)

```ruby
# app/models/post.rb
class Post < ApplicationRecord
  # Associations
  belongs_to :user
  has_many :comments, dependent: :destroy
  has_many :tags, through: :post_tags
  
  # Validations
  validates :title, presence: true, length: { minimum: 5 }
  validates :body, presence: true
  validates :status, inclusion: { in: %w[draft published archived] }
  
  # Scopes
  scope :published, -> { where(status: 'published') }
  scope :recent, -> { order(created_at: :desc) }
  
  # Callbacks
  before_save :generate_slug
  after_create :notify_subscribers
  
  # Class methods
  def self.by_author(author)
    where(user: author)
  end
  
  # Instance methods
  def published?
    status == 'published'
  end
  
  private
  
  def generate_slug
    self.slug = title.parameterize
  end
  
  def notify_subscribers
    # Notification logic
  end
end
```

#### Laravel Model (Eloquent)

```php
// app/Models/Post.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;  // For test factories
use Illuminate\Database\Eloquent\SoftDeletes;           // For soft deletes
use Illuminate\Support\Str;                              // String helpers

class Post extends Model
{
    // Traits = mixins that add functionality
    use HasFactory;   // Adds factory() method for testing
    use SoftDeletes;  // Adds deleted_at column support
    
    /*
     * MASS ASSIGNMENT PROTECTION
     * Required for security - prevents users from updating unauthorized fields
     */
    
    // Option 1: Whitelist - ONLY these fields can be mass-assigned
    protected $fillable = ['title', 'body', 'status', 'user_id'];
    
    // Option 2: Blacklist - All fields EXCEPT these can be mass-assigned
    // protected $guarded = ['id', 'created_at', 'updated_at'];
    
    // Option 3: Disable protection (NOT RECOMMENDED for security)
    // protected $guarded = [];
    
    /*
     * ATTRIBUTE CASTING
     * Automatically converts database values to PHP types
     */
    protected $casts = [
        'published_at' => 'datetime',  // String → Carbon datetime object
        'is_featured' => 'boolean',     // 1/0 → true/false
        'metadata' => 'array',          // JSON string → PHP array
        'price' => 'decimal:2',         // String → decimal with 2 places
    ];
    
    // Example usage:
    // $post->published_at->format('Y-m-d')  // Carbon methods available
    // $post->is_featured === true           // Not 1 or '1'
    // $post->metadata['key']                // Access as array, not JSON string
    
    /*
     * RELATIONSHIPS
     * Define database relationships (like Rails associations)
     */
    public function user()
    {
        // This post belongs to one user
        // Expects 'user_id' column in posts table
        return $this->belongsTo(User::class);
    }
    
    public function comments()
    {
        // This post has many comments
        // Expects 'post_id' column in comments table
        return $this->hasMany(Comment::class);
    }
    
    public function tags()
    {
        // Many-to-many relationship
        // Expects 'post_tag' pivot table with 'post_id' and 'tag_id'
        return $this->belongsToMany(Tag::class);
    }
    
    /*
     * QUERY SCOPES
     * Reusable query constraints (like Rails scopes)
     */
    public function scopePublished($query)
    {
        // Usage: Post::published()->get()
        // The method name becomes the scope name (without 'scope' prefix)
        return $query->where('status', 'published');
    }
    
    public function scopeRecent($query)
    {
        // Usage: Post::recent()->get()
        return $query->orderBy('created_at', 'desc');
    }
    
    public function scopeByAuthor($query, $author)
    {
        // Usage: Post::byAuthor($user)->get()
        // Scopes can accept parameters
        return $query->where('user_id', $author->id);
    }
    
    /*
     * ACCESSORS (Getters)
     * Modify attribute values when retrieving from database
     * Format: get{AttributeName}Attribute
     */
    public function getTitleAttribute($value)
    {
        // Usage: $post->title (automatically called)
        // Capitalize first letter when reading
        return ucfirst($value);
    }
    
    public function getFullNameAttribute()
    {
        // Create computed attributes that don't exist in database
        // Usage: $post->full_name
        return "{$this->first_name} {$this->last_name}";
    }
    
    /*
     * MUTATORS (Setters)
     * Modify attribute values when saving to database
     * Format: set{AttributeName}Attribute
     */
    public function setTitleAttribute($value)
    {
        // Usage: $post->title = 'Something' (automatically called)
        // Convert to lowercase before saving
        $this->attributes['title'] = strtolower($value);
    }
    
    /*
     * MODEL EVENTS
     * Callbacks that run at specific points in model lifecycle
     */
    protected static function boot()
    {
        parent::boot();  // Always call parent
        
        // Before creating a new record
        static::creating(function ($post) {
            $post->slug = Str::slug($post->title);
        });
        
        // After creating a new record
        static::created(function ($post) {
            // Send notifications, log activity, etc.
        });
        
        // Other events: updating, updated, saving, saved, deleting, deleted
    }
    
    /*
     * CUSTOM METHODS
     * Regular instance methods for business logic
     */
    public function isPublished()
    {
        // Usage: $post->isPublished()
        return $this->status === 'published';
    }
    
    public function publish()
    {
        // Usage: $post->publish()
        $this->update([
            'status' => 'published',
            'published_at' => now(),
        ]);
    }
}
```

**Important Laravel Model Concepts Explained:**

1. **Mass Assignment Protection** (`$fillable` / `$guarded`)
   - **Why?** Security! Prevents users from updating fields they shouldn't
   - **Example:** Without protection, a user could submit `is_admin=1` in a form
   - **Use `$fillable`** for whitelisting (recommended for most cases)
   - **Use `$guarded`** for blacklisting (when you have many fillable fields)

2. **Traits** (`use HasFactory, SoftDeletes`)
   - PHP's way of code reuse (like Ruby mixins)
   - `HasFactory` - Enables `Post::factory()->create()` in tests
   - `SoftDeletes` - Adds `deleted_at` column, `delete()` sets timestamp instead of removing

3. **Attribute Casting** (`$casts`)
   - Automatically converts database strings to proper PHP types
   - Makes code cleaner: `$post->is_featured === true` vs checking `if ($post->is_featured == 1)`

4. **Static vs Instance Methods**
   - Static (`::`): `Post::find(1)`, `Post::published()->get()`
   - Instance (`->`): `$post->save()`, `$post->delete()`

---

## Database & ORM

### Critical Difference: Query Builder vs Immediate Execution

**Rails (ActiveRecord):**
```ruby
# Queries execute immediately (mostly)
posts = Post.where(status: 'published')  # Returns array-like relation
posts.each { |post| puts post.title }    # Works immediately
```

**Laravel (Eloquent):**
```php
// IMPORTANT: Queries are lazy! They return a Query Builder object
$posts = Post::where('status', 'published');  // NOT executed yet!
// $posts is a Query Builder object, NOT the results

// You MUST call ->get() to execute and fetch results
$posts = Post::where('status', 'published')->get();  // NOW it executes
// $posts is now a Collection of Post models

// Other execution methods:
Post::where('status', 'published')->first();  // Get first result
Post::where('status', 'published')->count();  // Get count only
Post::where('status', 'published')->exists(); // Check if any exist
```

**Why does Laravel need `->get()`?**
- **Performance**: Build complex queries without executing multiple times
- **Chainability**: Add conditions dynamically
- **Flexibility**: Choose execution method (get, first, count, etc.)

```php
// Example: Building queries conditionally
$query = Post::query();  // Start query builder

if ($status) {
    $query->where('status', $status);
}

if ($author) {
    $query->where('user_id', $author->id);
}

// Execute only when ready
$posts = $query->get();
```

### Query Comparison

| Operation | Rails (ActiveRecord) | Laravel (Eloquent) | Notes |
|-----------|---------------------|-------------------|-------|
| All records | `Post.all` | `Post::all()` | Laravel: `()` required (it's a method call) |
| Find by ID | `Post.find(1)` | `Post::find(1)` | Both return null if not found |
| Find or fail | `Post.find(1)` | `Post::findOrFail(1)` | Laravel has explicit method |
| First record | `Post.first` | `Post::first()` | Executes immediately |
| Where clause | `Post.where(status: 'published')` | `Post::where('status', 'published')->get()` | **Must call ->get()!** |
| Multiple conditions | `Post.where(status: 'published', featured: true)` | `Post::where('status', 'published')->where('featured', true)->get()` | Laravel chains methods |
| Or conditions | `Post.where(status: 'published').or(Post.where(featured: true))` | `Post::where('status', 'published')->orWhere('featured', true)->get()` | Laravel has `orWhere()` |
| Order | `Post.order(created_at: :desc)` | `Post::orderBy('created_at', 'desc')->get()` | Must specify 'asc' or 'desc' |
| Limit | `Post.limit(10)` | `Post::limit(10)->get()` or `Post::take(10)->get()` | `take()` is alias |
| Offset | `Post.offset(5)` | `Post::skip(5)->get()` or `Post::offset(5)->get()` | `skip()` is alias |
| Count | `Post.count` | `Post::count()` | Executes immediately (no ->get()) |
| Pluck | `Post.pluck(:title)` | `Post::pluck('title')` | Returns array, executes immediately |
| Distinct | `Post.distinct.pluck(:status)` | `Post::distinct()->pluck('status')` | Get unique values |
| Where Not | `Post.where.not(status: 'draft')` | `Post::where('status', '!=', 'draft')->get()` | Or use `whereNot()` |
| Where In | `Post.where(status: ['draft', 'published'])` | `Post::whereIn('status', ['draft', 'published'])->get()` | Array of values |
| Where Null | `Post.where(published_at: nil)` | `Post::whereNull('published_at')->get()` | Check for NULL |
| Where Not Null | `Post.where.not(published_at: nil)` | `Post::whereNotNull('published_at')->get()` | Check for NOT NULL |

### Advanced Queries

#### Rails

```ruby
# Eager loading (prevent N+1 queries)
@posts = Post.includes(:comments, :user).all

# Left joins
Post.left_joins(:comments)

# Aggregations
Post.group(:status).count
Post.average(:views)

# Raw SQL
Post.where("created_at > ?", 1.week.ago)
Post.find_by_sql("SELECT * FROM posts WHERE...")

# Subqueries
popular_tags = Tag.where("posts_count > 100")
Post.where(tag: popular_tags)
```

#### Laravel

```php
// Eager loading (prevent N+1 queries)
$posts = Post::with(['comments', 'user'])->get();
// Loads posts, then ALL related comments and users in just 3 queries total

// Eager loading with constraints
$posts = Post::with(['comments' => function ($query) {
    $query->where('approved', true)->orderBy('created_at', 'desc');
}])->get();

// Lazy eager loading (after fetching)
$posts = Post::all();
$posts->load('comments');  // Load comments for all posts

// Left joins
Post::leftJoin('comments', 'posts.id', '=', 'comments.post_id')->get();

// Aggregations
Post::groupBy('status')->count();
Post::avg('views');  // Average
Post::sum('views');  // Sum
Post::max('views');  // Maximum
Post::min('views');  // Minimum

// Group by with select
Post::select('status', DB::raw('count(*) as count'))
    ->groupBy('status')
    ->get();

// Raw SQL
Post::whereRaw('created_at > DATE_SUB(NOW(), INTERVAL 1 WEEK)')->get();
Post::selectRaw('COUNT(*) as post_count')->get();

// Completely raw query
$posts = DB::select('SELECT * FROM posts WHERE status = ?', ['published']);

// Subqueries
$popularTags = Tag::where('posts_count', '>', 100);
Post::whereIn('tag_id', $popularTags->pluck('id'))->get();

// Or using subquery callback
Post::whereIn('tag_id', function ($query) {
    $query->select('id')
          ->from('tags')
          ->where('posts_count', '>', 100);
})->get();

// Exists subquery
Post::whereExists(function ($query) {
    $query->select(DB::raw(1))
          ->from('comments')
          ->whereColumn('comments.post_id', 'posts.id');
})->get();
```

**Laravel Collections:**
After calling `->get()`, you get a Collection (not a plain array):

```php
$posts = Post::all();  // Returns Collection

// Collection methods (similar to Ruby Enumerable)
$posts->count();
$posts->first();
$posts->last();
$posts->map(fn($post) => $post->title);
$posts->filter(fn($post) => $post->isPublished());
$posts->pluck('title');
$posts->groupBy('status');
$posts->sortBy('created_at');
$posts->take(5);
$posts->each(fn($post) => $post->touch());

// Convert to array
$posts->toArray();

// Convert to JSON
$posts->toJson();
```

### Relationships

#### Rails Associations

```ruby
class User < ApplicationRecord
  has_many :posts
  has_many :comments
  has_one :profile
end

class Post < ApplicationRecord
  belongs_to :user
  has_many :comments
  has_and_belongs_to_many :tags
end
```

#### Laravel Relationships

```php
class User extends Model
{
    public function posts()
    {
        // User has many posts
        // Laravel expects 'user_id' column in posts table
        return $this->hasMany(Post::class);
        
        // Custom foreign key:
        // return $this->hasMany(Post::class, 'author_id');
        
        // Custom local key:
        // return $this->hasMany(Post::class, 'author_id', 'id');
    }
    
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }
    
    public function profile()
    {
        // User has one profile
        // Laravel expects 'user_id' column in profiles table
        return $this->hasOne(Profile::class);
    }
}

class Post extends Model
{
    public function user()
    {
        // Post belongs to user
        // Laravel expects 'user_id' column in posts table
        return $this->belongsTo(User::class);
        
        // Custom foreign key:
        // return $this->belongsTo(User::class, 'author_id');
    }
    
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }
    
    public function tags()
    {
        // Many-to-many relationship
        // Laravel expects 'post_tag' pivot table (alphabetical order)
        // with 'post_id' and 'tag_id' columns
        return $this->belongsToMany(Tag::class);
        
        // Custom pivot table name:
        // return $this->belongsToMany(Tag::class, 'post_tags');
        
        // Custom column names:
        // return $this->belongsToMany(Tag::class, 'post_tags', 'post_id', 'tag_id');
        
        // With pivot data (extra columns on pivot table):
        // return $this->belongsToMany(Tag::class)->withPivot('order', 'created_at');
        
        // With timestamps on pivot:
        // return $this->belongsToMany(Tag::class)->withTimestamps();
    }
}
```

**Using Relationships:**

```php
// Accessing relationships (same as Rails)
$user = User::find(1);
$user->posts;          // Returns Collection of posts
$user->posts()->get(); // Same thing (using query builder)
$user->profile;        // Returns single Profile model

// Relationship queries (add conditions)
$user->posts()->where('status', 'published')->get();
$user->posts()->orderBy('created_at', 'desc')->limit(5)->get();

// Count related models
$user->posts()->count();
$user->posts()->where('status', 'published')->count();

// Check if relationship exists
if ($user->posts()->exists()) {
    // User has posts
}

// Create related models
$user->posts()->create([
    'title' => 'New Post',
    'body' => 'Content',
]);

// Associate models (belongs_to)
$post = new Post(['title' => 'Test']);
$post->user()->associate($user);  // Sets user_id
$post->save();

// Dissociate
$post->user()->dissociate();  // Sets user_id = NULL
$post->save();

// Many-to-many: Attach/Detach
$post->tags()->attach($tag);      // Add relationship
$post->tags()->attach([1, 2, 3]); // Attach multiple
$post->tags()->detach($tag);      // Remove relationship
$post->tags()->sync([1, 2, 3]);   // Replace all relationships
$post->tags()->toggle([1, 2, 3]); // Add if missing, remove if exists

// With pivot data
$post->tags()->attach($tag, ['order' => 1, 'featured' => true]);

// Access pivot data
foreach ($post->tags as $tag) {
    echo $tag->pivot->order;
    echo $tag->pivot->featured;
}
```

**Eager Loading (N+1 Problem Solution):**

```php
// BAD: N+1 queries
$posts = Post::all();  // 1 query
foreach ($posts as $post) {
    echo $post->user->name;  // N queries (one per post)
}
// Total: 1 + N queries

// GOOD: Eager loading
$posts = Post::with('user')->get();  // 2 queries total
foreach ($posts as $post) {
    echo $post->user->name;  // No additional queries
}

// Multiple relationships
$posts = Post::with(['user', 'comments', 'tags'])->get();

// Nested relationships
$posts = Post::with('comments.user')->get();

// Conditional eager loading
$posts = Post::with(['comments' => function ($query) {
    $query->where('approved', true);
}])->get();
```

---

## Migrations

### Rails Migrations

```ruby
# Generate migration
rails generate migration CreatePosts

# db/migrate/20240101000000_create_posts.rb
class CreatePosts < ActiveRecord::Migration[7.0]
  def change
    create_table :posts do |t|
      t.string :title, null: false
      t.text :body
      t.string :status, default: 'draft'
      t.references :user, foreign_key: true
      t.integer :views_count, default: 0
      
      t.timestamps
    end
    
    add_index :posts, :status
    add_index :posts, :created_at
  end
end

# Adding a column
class AddSlugToPosts < ActiveRecord::Migration[7.0]
  def change
    add_column :posts, :slug, :string
    add_index :posts, :slug, unique: true
  end
end

# Run migrations
rails db:migrate
rails db:rollback
rails db:migrate:status
```

### Laravel Migrations

```php
// Generate migration
php artisan make:migration create_posts_table

// database/migrations/2024_01_01_000000_create_posts_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('body')->nullable();
            $table->string('status')->default('draft');
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->integer('views_count')->default(0);
            $table->timestamps();
            
            $table->index('status');
            $table->index('created_at');
        });
    }
    
    public function down()
    {
        Schema::dropIfExists('posts');
    }
};

// Adding a column
php artisan make:migration add_slug_to_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->string('slug')->unique()->after('title');
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->dropColumn('slug');
        });
    }
};

// Run migrations
php artisan migrate
php artisan migrate:rollback
php artisan migrate:status
php artisan migrate:fresh  // Drop all tables and re-migrate
php artisan migrate:refresh // Rollback and re-migrate
```

### Modifying Existing Columns (Laravel 9.32+)

**Important:** Laravel 9.32+ has native column modification support. For older versions, you needed `doctrine/dbal` package.

#### Renaming Columns

**Rails:**
```ruby
class RenameEmailToEmailAddress < ActiveRecord::Migration[7.0]
  def change
    rename_column :users, :email, :email_address
  end
end
```

**Laravel:**
```php
// Generate migration
php artisan make:migration rename_email_to_email_address_in_users_table

// In migration
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->renameColumn('email', 'email_address');
        });
    }
    
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->renameColumn('email_address', 'email');
        });
    }
};
```

#### Changing Column Types

**Rails:**
```ruby
class ChangePostsBodyToText < ActiveRecord::Migration[7.0]
  def change
    change_column :posts, :body, :text
  end
end
```

**Laravel:**
```php
// Scenario: Change 'body' column from VARCHAR(255) to TEXT
// 
// BEFORE (original migration):
// $table->string('body');  // VARCHAR(255)
//
// AFTER (what we want):
// $table->text('body');    // TEXT

php artisan make:migration change_body_type_in_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Change 'body' column from string(255) to text
            $table->text('body')->change();
            // ↑ This says: "Redefine 'body' column as TEXT type"
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Rollback: change back from text to string(255)
            $table->string('body')->change();
        });
    }
};

// More examples with clear context:

// Example 1: Change integer to bigInteger
// BEFORE: $table->integer('views');
// AFTER:  $table->bigInteger('views');
Schema::table('posts', function (Blueprint $table) {
    $table->bigInteger('views')->change();  // Change integer → bigInteger
});

// Example 2: Change string length
// BEFORE: $table->string('title', 100);
// AFTER:  $table->string('title', 255);
Schema::table('posts', function (Blueprint $table) {
    $table->string('title', 255)->change();  // Change length: 100 → 255
});

// Example 3: Change decimal precision
// BEFORE: $table->decimal('price', 8, 2);
// AFTER:  $table->decimal('price', 10, 4);
Schema::table('products', function (Blueprint $table) {
    $table->decimal('price', 10, 4)->change();  // Change precision
});
```

#### Modifying Column Attributes

**What `->change()` does:** It applies the NEW definition to an existing column.

```php
// Example 1: Make existing column nullable
// BEFORE: $table->string('subtitle');              // NOT NULL
// AFTER:  $table->string('subtitle')->nullable();  // NULL allowed
Schema::table('posts', function (Blueprint $table) {
    $table->string('subtitle')->nullable()->change();
});

// Example 2: Add default value to existing column
// BEFORE: $table->integer('views');
// AFTER:  $table->integer('views')->default(0);
Schema::table('posts', function (Blueprint $table) {
    $table->integer('views')->default(0)->change();
});

// Example 3: Remove nullable (make NOT NULL)
// BEFORE: $table->string('title')->nullable();
// AFTER:  $table->string('title');  // NOT NULL
Schema::table('posts', function (Blueprint $table) {
    $table->string('title')->nullable(false)->change();
    // Or simply: $table->string('title')->change();
});

// Example 4: Change multiple attributes at once
// BEFORE: string('status', 20), nullable, no default
// AFTER:  string('status', 50), NOT NULL, default='draft'
Schema::table('posts', function (Blueprint $table) {
    $table->string('status', 50)
          ->default('draft')
          ->nullable(false)
          ->change();
});
```

**Complete Real-World Example:**

```php
// Scenario: We created a 'posts' table with this:
Schema::create('posts', function (Blueprint $table) {
    $table->string('body');  // VARCHAR(255) - TOO SHORT!
    $table->integer('views'); // INT - might overflow
});

// Later, we realize we need changes:
php artisan make:migration improve_posts_table_columns

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Change 1: body is too short, change to TEXT
            // BEFORE: string (VARCHAR 255)
            // AFTER:  text (TEXT - unlimited)
            $table->text('body')->change();
            
            // Change 2: views might get very large
            // BEFORE: integer (INT, max ~2 billion)
            // AFTER:  bigInteger (BIGINT, much larger)
            $table->bigInteger('views')->change();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Rollback changes
            $table->string('body')->change();      // TEXT → VARCHAR(255)
            $table->integer('views')->change();    // BIGINT → INT
        });
    }
};
```

**Step-by-Step: What Happens**

```php
// 1. Original table has this column:
// Column: 'body', Type: VARCHAR(255), Nullable: NO

// 2. You run migration with:
$table->text('body')->change();

// 3. Laravel executes:
// ALTER TABLE posts MODIFY COLUMN body TEXT;

// 4. Result:
// Column: 'body', Type: TEXT, Nullable: NO
```

**Important Limitations:**

```php
// ❌ These CANNOT be changed with ->change()
// - Renaming while changing type (do separately)
// - Changing ENUM columns (drop and recreate instead)
// - Changing to/from certain types on some databases

// ✅ Workaround for complex changes: Drop and recreate
Schema::table('posts', function (Blueprint $table) {
    $table->dropColumn('status');
});

Schema::table('posts', function (Blueprint $table) {
    $table->enum('status', ['draft', 'published', 'archived'])
          ->default('draft');
});
```

### Managing Indexes

#### Adding Indexes

**Rails:**
```ruby
class AddIndexesToPosts < ActiveRecord::Migration[7.0]
  def change
    add_index :posts, :user_id
    add_index :posts, :slug, unique: true
    add_index :posts, [:user_id, :status]
  end
end
```

**Laravel:**
```php
php artisan make:migration add_indexes_to_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Simple index
            $table->index('user_id');
            
            // Unique index
            $table->unique('slug');
            
            // Composite index (multiple columns)
            $table->index(['user_id', 'status']);
            
            // Named index (for better control)
            $table->index('email', 'users_email_index');
            
            // Full-text index (MySQL/PostgreSQL)
            $table->fullText('body');
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->dropIndex(['user_id']);
            $table->dropUnique(['slug']);
            $table->dropIndex(['user_id', 'status']);
            
            // Or drop by index name
            $table->dropIndex('users_email_index');
        });
    }
};

// You can also add indexes during column creation
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('slug')->unique();  // Unique index
    $table->string('email')->index();  // Regular index
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();  // Foreign key
});
```

#### Removing Indexes

**Laravel:**
```php
Schema::table('posts', function (Blueprint $table) {
    // Drop index by column name(s)
    $table->dropIndex(['email']);           // Regular index
    $table->dropUnique(['slug']);           // Unique index
    $table->dropIndex(['user_id', 'status']); // Composite index
    
    // Drop index by index name
    $table->dropIndex('posts_email_index');
    
    // Drop foreign key
    $table->dropForeign(['user_id']);
    
    // Drop foreign key by constraint name
    $table->dropForeign('posts_user_id_foreign');
});
```

#### Renaming Indexes

**Laravel:**
```php
Schema::table('posts', function (Blueprint $table) {
    $table->renameIndex('old_index_name', 'new_index_name');
});
```

### Working with Foreign Keys

**Rails:**
```ruby
class AddUserRefToPosts < ActiveRecord::Migration[7.0]
  def change
    add_reference :posts, :user, foreign_key: true
  end
end
```

**Laravel:**
```php
// Modern way (Laravel 7+)
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained();
    // Creates: user_id column + foreign key to users.id
});

// With cascade delete
$table->foreignId('user_id')
      ->constrained()
      ->cascadeOnDelete();

// With cascade update
$table->foreignId('user_id')
      ->constrained()
      ->cascadeOnUpdate();

// Set null on delete
$table->foreignId('user_id')
      ->nullable()
      ->constrained()
      ->nullOnDelete();

// Custom table and column
$table->foreignId('author_id')
      ->constrained('users', 'id')
      ->onDelete('cascade');

// Old way (still works)
$table->unsignedBigInteger('user_id');
$table->foreign('user_id')
      ->references('id')
      ->on('users')
      ->onDelete('cascade');
```

**Dropping Foreign Keys:**
```php
Schema::table('posts', function (Blueprint $table) {
    // Drop foreign key constraint
    $table->dropForeign(['user_id']);
    
    // Drop the column as well
    $table->dropColumn('user_id');
    
    // Or drop foreign key by name
    $table->dropForeign('posts_user_id_foreign');
});

// Drop column with all its indexes/foreign keys
Schema::table('posts', function (Blueprint $table) {
    $table->dropConstrainedForeignId('user_id');
});
```

### Complete Migration Modification Examples

**Example 1: Restructuring a table**
```php
php artisan make:migration restructure_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Rename column
            $table->renameColumn('body', 'content');
            
            // Change column type
            $table->text('summary')->change();
            
            // Add new column
            $table->string('subtitle')->nullable()->after('title');
            
            // Add index
            $table->index('status');
            
            // Add foreign key
            $table->foreignId('category_id')
                  ->nullable()
                  ->constrained()
                  ->nullOnDelete();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->renameColumn('content', 'body');
            $table->string('summary', 255)->change();
            $table->dropColumn('subtitle');
            $table->dropIndex(['status']);
            $table->dropConstrainedForeignId('category_id');
        });
    }
};
```

**Example 2: Modifying multiple columns**
```php
php artisan make:migration update_users_table_structure

return new class extends Migration
{
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            // Change email length and make it unique
            $table->string('email', 320)->unique()->change();
            
            // Make name required (remove nullable)
            $table->string('name')->nullable(false)->change();
            
            // Change integer to big integer
            $table->bigInteger('points')->default(0)->change();
            
            // Add soft deletes
            $table->softDeletes();
            
            // Add timestamps if not exists
            if (!Schema::hasColumn('users', 'created_at')) {
                $table->timestamps();
            }
        });
    }
    
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            $table->string('email', 255)->change();
            $table->string('name')->nullable()->change();
            $table->integer('points')->default(0)->change();
            $table->dropSoftDeletes();
        });
    }
};
```

### Checking Column/Index Existence

**Laravel provides helper methods:**

```php
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    // Check if column exists before adding
    if (!Schema::hasColumn('posts', 'slug')) {
        $table->string('slug');
    }
    
    // Check if table exists
    if (Schema::hasTable('posts')) {
        // Do something
    }
    
    // Get all columns
    $columns = Schema::getColumnListing('posts');
    
    // Get column type
    $type = Schema::getColumnType('posts', 'title');
});
```

### Migration Best Practices

```php
// ✅ GOOD: Specific, descriptive migration names
php artisan make:migration add_published_at_to_posts_table
php artisan make:migration change_body_to_text_in_posts_table

// ❌ BAD: Vague names
php artisan make:migration update_posts
php artisan make:migration fix_stuff

// ✅ GOOD: Always implement down() for rollback
public function down()
{
    Schema::table('posts', function (Blueprint $table) {
        $table->dropColumn('published_at');
    });
}

// ✅ GOOD: Check existence before modifying
if (Schema::hasColumn('posts', 'old_name')) {
    $table->renameColumn('old_name', 'new_name');
}

// ✅ GOOD: Use transactions for data migrations
DB::transaction(function () {
    // Update data
    Post::where('status', 'old')->update(['status' => 'new']);
});

// ✅ GOOD: Batch operations for large datasets
Post::chunk(1000, function ($posts) {
    foreach ($posts as $post) {
        $post->update(['processed' => true]);
    }
});
```

### Column Types Comparison

| Rails | Laravel | Description |
|-------|---------|-------------|
| `t.string` | `$table->string()` | VARCHAR (255) |
| `t.text` | `$table->text()` | TEXT |
| `t.integer` | `$table->integer()` | INTEGER |
| `t.bigint` | `$table->bigInteger()` | BIGINT |
| `t.float` | `$table->float()` | FLOAT |
| `t.decimal` | `$table->decimal()` | DECIMAL |
| `t.boolean` | `$table->boolean()` | BOOLEAN |
| `t.date` | `$table->date()` | DATE |
| `t.datetime` | `$table->dateTime()` | DATETIME |
| `t.timestamp` | `$table->timestamp()` | TIMESTAMP |
| `t.timestamps` | `$table->timestamps()` | created_at & updated_at |
| `t.json` | `$table->json()` | JSON |
| `t.references :user` | `$table->foreignId('user_id')` | Foreign key |

---

## Authentication & Authorization

### Rails (Devise)

```ruby
# Gemfile
gem 'devise'

# Generate user model
rails generate devise:install
rails generate devise User

# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
end

# In controller
class PostsController < ApplicationController
  before_action :authenticate_user!, except: [:index, :show]
  
  def create
    @post = current_user.posts.create(post_params)
  end
end
```

### Laravel (Breeze/Jetstream)

```bash
# Install Laravel Breeze (simple authentication)
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
php artisan migrate

# Or Jetstream (more features)
composer require laravel/jetstream
php artisan jetstream:install livewire
```

```php
// In routes/web.php
Route::middleware(['auth'])->group(function () {
    Route::resource('posts', PostController::class);
});

// In controller
class PostController extends Controller
{
    public function __construct()
    {
        $this->middleware('auth')->except(['index', 'show']);
    }
    
    public function store(Request $request)
    {
        $post = auth()->user()->posts()->create($request->validated());
        // or
        $post = $request->user()->posts()->create($request->validated());
    }
}

// In views
@auth
    <p>Logged in as {{ auth()->user()->name }}</p>
@endauth

@guest
    <a href="{{ route('login') }}">Login</a>
@endguest
```

### Authorization

#### Rails (Pundit/CanCanCan)

```ruby
# Gemfile
gem 'pundit'

# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def update?
    user == record.user || user.admin?
  end
  
  def destroy?
    user == record.user || user.admin?
  end
end

# In controller
def update
  @post = Post.find(params[:id])
  authorize @post
  @post.update(post_params)
end
```

#### Laravel (Gates & Policies)

```php
// Generate policy
php artisan make:policy PostPolicy --model=Post

// app/Policies/PostPolicy.php
class PostPolicy
{
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }
    
    public function delete(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }
}

// In controller
public function update(Request $request, Post $post)
{
    $this->authorize('update', $post);
    $post->update($request->validated());
}

// Or in routes
Route::put('/posts/{post}', [PostController::class, 'update'])
    ->middleware('can:update,post');

// In views
@can('update', $post)
    <a href="{{ route('posts.edit', $post) }}">Edit</a>
@endcan
```

---

## Templating Engines

### Rails (ERB)

```erb
<!-- app/views/posts/index.html.erb -->
<h1>Posts</h1>

<% if @posts.any? %>
  <ul>
    <% @posts.each do |post| %>
      <li>
        <%= link_to post.title, post_path(post) %>
        <p><%= truncate(post.body, length: 100) %></p>
        
        <% if current_user&.id == post.user_id %>
          <%= link_to 'Edit', edit_post_path(post) %>
          <%= button_to 'Delete', post_path(post), method: :delete, 
              data: { confirm: 'Are you sure?' } %>
        <% end %>
      </li>
    <% end %>
  </ul>
<% else %>
  <p>No posts found.</p>
<% end %>

<!-- Partials -->
<%= render 'shared/header' %>
<%= render partial: 'post', collection: @posts %>

<!-- Layouts -->
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
  <head>
    <title><%= yield :title %></title>
    <%= csrf_meta_tags %>
    <%= stylesheet_link_tag 'application' %>
  </head>
  <body>
    <%= yield %>
  </body>
</html>
```

### Laravel (Blade)

```blade
{{-- resources/views/posts/index.blade.php --}}
<h1>Posts</h1>

@if($posts->count() > 0)
    <ul>
        @foreach($posts as $post)
            <li>
                <a href="{{ route('posts.show', $post) }}">
                    {{ $post->title }}
                </a>
                <p>{{ Str::limit($post->body, 100) }}</p>
                
                @can('update', $post)
                    <a href="{{ route('posts.edit', $post) }}">Edit</a>
                @endcan
                
                @can('delete', $post)
                    <form action="{{ route('posts.destroy', $post) }}" 
                          method="POST" style="display: inline;">
                        @csrf
                        @method('DELETE')
                        <button type="submit" 
                                onclick="return confirm('Are you sure?')">
                            Delete
                        </button>
                    </form>
                @endcan
            </li>
        @endforeach
    </ul>
@else
    <p>No posts found.</p>
@endif

{{-- Partials/Components --}}
@include('shared.header')
@each('partials.post', $posts, 'post')

{{-- Layouts --}}
{{-- resources/views/layouts/app.blade.php --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body>
    @yield('content')
    
    {{-- Or using slots --}}
    {{ $slot }}
</body>
</html>

{{-- Using layout --}}
@extends('layouts.app')

@section('title', 'Posts')

@section('content')
    <h1>Posts</h1>
@endsection
```

### Template Syntax Comparison

| Feature | Rails (ERB) | Laravel (Blade) | Explanation |
|---------|-------------|-----------------|-------------|
| Output escaped | `<%= value %>` | `{{ $value }}` | Auto-escapes HTML (XSS protection) |
| Output unescaped | `<%== value %>` or `raw(value)` | `{!! $value !!}` | Raw HTML output (dangerous!) |
| Code execution | `<% code %>` | `@php code @endphp` | Execute code without output |
| If statement | `<% if condition %>` | `@if($condition)` | Conditional rendering |
| Else | `<% else %>` | `@else` | Alternative branch |
| End if | `<% end %>` | `@endif` | Close if block |
| Loop | `<% @items.each do |item| %>` | `@foreach($items as $item)` | Iterate over collection |
| End loop | `<% end %>` | `@endforeach` | Close loop |
| Include partial | `<%= render 'partial' %>` | `@include('partial')` | Include another view |
| Comments | `<%# comment %>` | `{{-- comment --}}` | Comments (not in HTML) |

### Blade Directives Explained

**Important Note:** In PHP, variables require `$` prefix: `$post`, `$user`, `$posts`

```blade
{{-- 1. OUTPUTTING DATA --}}

{{-- Escaped output (SAFE - use by default) --}}
{{ $post->title }}
{{ $user->name }}

{{-- Unescaped output (DANGEROUS - only for trusted HTML) --}}
{!! $htmlContent !!}

{{-- With default value if null --}}
{{ $post->title ?? 'No Title' }}

{{-- JSON output --}}
<script>
    var posts = @json($posts);  // Converts to JavaScript object
</script>

{{-- 2. CONTROL STRUCTURES --}}

{{-- If statements --}}
@if($posts->count() > 0)
    <p>We have posts!</p>
@elseif($posts->count() == 0)
    <p>No posts yet.</p>
@else
    <p>Something went wrong.</p>
@endif

{{-- Unless (opposite of if) --}}
@unless($user->isPremium())
    <p>Upgrade to premium!</p>
@endunless

{{-- Check if variable exists and is true --}}
@isset($post)
    <p>Post exists</p>
@endisset

{{-- Check if variable is empty --}}
@empty($posts)
    <p>No posts available</p>
@endempty

{{-- Authentication checks --}}
@auth
    <p>Welcome, {{ auth()->user()->name }}</p>
@endauth

@guest
    <a href="{{ route('login') }}">Login</a>
@endguest

{{-- Authorization checks --}}
@can('update', $post)
    <a href="{{ route('posts.edit', $post) }}">Edit</a>
@endcan

@cannot('delete', $post)
    <p>You cannot delete this post</p>
@endcannot

{{-- 3. LOOPS --}}

{{-- Foreach loop --}}
@foreach($posts as $post)
    <p>{{ $post->title }}</p>
@endforeach

{{-- With fallback if empty --}}
@forelse($posts as $post)
    <li>{{ $post->title }}</li>
@empty
    <li>No posts found</li>
@endforelse

{{-- For loop --}}
@for($i = 0; $i < 10; $i++)
    <p>Number {{ $i }}</p>
@endfor

{{-- While loop --}}
@while($condition)
    <p>Looping...</p>
@endwhile

{{-- Loop variable (like Rails' each_with_index) --}}
@foreach($posts as $post)
    <p>
        Iteration: {{ $loop->iteration }} (1-based)
        Index: {{ $loop->index }} (0-based)
        First: {{ $loop->first ? 'Yes' : 'No' }}
        Last: {{ $loop->last ? 'Yes' : 'No' }}
        Count: {{ $loop->count }}
    </p>
@endforeach

{{-- Break and continue --}}
@foreach($posts as $post)
    @if($post->isDraft())
        @continue
    @endif
    
    @if($loop->iteration > 10)
        @break
    @endif
    
    <p>{{ $post->title }}</p>
@endforeach

{{-- 4. INCLUDING VIEWS --}}

{{-- Simple include --}}
@include('partials.header')

{{-- Include with data --}}
@include('partials.post', ['post' => $post])

{{-- Include if exists --}}
@includeIf('partials.admin', ['user' => $user])

{{-- Include when condition is true --}}
@includeWhen($user->isAdmin(), 'partials.admin-menu')

{{-- First existing view --}}
@includeFirst(['partials.custom', 'partials.default'])

{{-- Loop and include --}}
@each('partials.post', $posts, 'post')
{{-- Same as: @foreach($posts as $post) @include('partials.post') @endforeach --}}

{{-- 5. LAYOUTS --}}

{{-- Define a layout (resources/views/layouts/app.blade.php) --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Default Title')</title>
</head>
<body>
    <nav>@yield('navigation')</nav>
    
    <main>
        @yield('content')
    </main>
    
    <footer>
        @section('footer')
            <p>Default Footer</p>
        @show
    </footer>
</body>
</html>

{{-- Use the layout in a view --}}
@extends('layouts.app')

@section('title', 'Posts Page')

@section('content')
    <h1>Posts</h1>
    <ul>
        @foreach($posts as $post)
            <li>{{ $post->title }}</li>
        @endforeach
    </ul>
@endsection

@section('footer')
    @parent  {{-- Include parent section content --}}
    <p>Additional footer content</p>
@endsection

{{-- 6. COMPONENTS (Laravel 7+) --}}

{{-- Create component: php artisan make:component Alert --}}

{{-- Use component --}}
<x-alert type="success" message="Post created!" />

{{-- Component with slots --}}
<x-card>
    <x-slot name="title">
        My Card Title
    </x-slot>
    
    This is the main content
</x-card>

{{-- 7. FORMS & CSRF --}}

<form method="POST" action="{{ route('posts.store') }}">
    @csrf  {{-- REQUIRED for POST/PUT/DELETE - generates hidden CSRF token --}}
    
    <input type="text" name="title" value="{{ old('title') }}">
    
    {{-- Display validation errors --}}
    @error('title')
        <div class="error">{{ $message }}</div>
    @enderror
    
    <button type="submit">Submit</button>
</form>

{{-- Method spoofing (for PUT, PATCH, DELETE) --}}
<form method="POST" action="{{ route('posts.update', $post) }}">
    @csrf
    @method('PUT')  {{-- Spoofs PUT request (HTML forms only support GET/POST) --}}
    ...
</form>

{{-- 8. STACKS (for adding scripts/styles from any view) --}}

{{-- In layout --}}
<head>
    @stack('styles')
</head>
<body>
    @stack('scripts')
</body>

{{-- In any view --}}
@push('styles')
    <link rel="stylesheet" href="/custom.css">
@endpush

@push('scripts')
    <script src="/custom.js"></script>
@endpush

{{-- 9. RAW PHP (avoid if possible) --}}
@php
    $count = count($posts);
    $total = $count * 2;
@endphp

{{-- 10. DISPLAYING FLASH MESSAGES --}}

@if(session('success'))
    <div class="alert alert-success">
        {{ session('success') }}
    </div>
@endif

@if(session('error'))
    <div class="alert alert-danger">
        {{ session('error') }}
    </div>
@endif
```

**Key Blade Concepts:**

1. **Dot notation for views**: `@include('folder.subfolder.view')` maps to `resources/views/folder/subfolder/view.blade.php`

2. **All variables from controller are available**: If you pass `compact('posts', 'user')`, both `$posts` and `$user` are available in Blade

3. **Blade compiles to PHP**: Blade templates are compiled to plain PHP and cached for performance

4. **`old()` helper**: Repopulates form fields after validation errors
   ```blade
   <input type="text" name="title" value="{{ old('title') }}">
   ```

5. **Route helpers**:
   ```blade
   {{ route('posts.show', $post) }}  {{-- Named route --}}
   {{ url('/posts') }}               {{-- URL helper --}}
   {{ asset('images/logo.png') }}    {{-- Public asset --}}
   ```

---

## Asset Pipeline

### Rails (Sprockets/Webpacker)

```ruby
# Gemfile
gem 'sprockets-rails'  # or
gem 'webpacker'        # Rails 6+

# app/assets/stylesheets/application.css
/*
 *= require_tree .
 *= require_self
 */

# app/assets/javascripts/application.js
//= require rails-ujs
//= require turbolinks
//= require_tree .

# In views
<%= stylesheet_link_tag 'application' %>
<%= javascript_include_tag 'application' %>
```

### Laravel (Vite/Mix)

```javascript
// vite.config.js (Laravel 9+)
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
});

// package.json
{
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    }
}
```

```blade
{{-- In views --}}
@vite(['resources/css/app.css', 'resources/js/app.js'])

{{-- For older Laravel Mix --}}
<link rel="stylesheet" href="{{ mix('css/app.css') }}">
<script src="{{ mix('js/app.js') }}"></script>
```

```bash
# Development
npm run dev

# Production build
npm run build
```

---

## Testing

### Rails (RSpec/Minitest)

```ruby
# spec/models/post_spec.rb
RSpec.describe Post, type: :model do
  describe 'associations' do
    it { should belong_to(:user) }
    it { should have_many(:comments) }
  end
  
  describe 'validations' do
    it { should validate_presence_of(:title) }
    it { should validate_length_of(:title).is_at_least(5) }
  end
  
  describe '#published?' do
    it 'returns true for published posts' do
      post = create(:post, status: 'published')
      expect(post.published?).to be true
    end
  end
end

# spec/requests/posts_spec.rb
RSpec.describe 'Posts', type: :request do
  describe 'GET /posts' do
    it 'returns a successful response' do
      get posts_path
      expect(response).to have_http_status(:success)
    end
  end
  
  describe 'POST /posts' do
    context 'with valid parameters' do
      it 'creates a new post' do
        expect {
          post posts_path, params: { post: { title: 'Test', body: 'Content' } }
        }.to change(Post, :count).by(1)
      end
    end
  end
end

# Run tests
rspec
rspec spec/models
```

### Laravel (PHPUnit/Pest)

```php
// tests/Unit/PostTest.php
namespace Tests\Unit;

use Tests\TestCase;
use App\Models\Post;
use App\Models\User;

class PostTest extends TestCase
{
    public function test_post_belongs_to_user()
    {
        // Post::factory()->create() creates a Post AND related User automatically
        // Factory is defined in database/factories/PostFactory.php
        $post = Post::factory()->create();
        
        // Assert that $post->user returns a User instance
        $this->assertInstanceOf(User::class, $post->user);
    }
    
    public function test_is_published_returns_true_for_published_posts()
    {
        // Create post with specific status
        // ['status' => 'published'] overrides factory default
        $post = Post::factory()->create(['status' => 'published']);
        
        // Test the isPublished() method
        $this->assertTrue($post->isPublished());
    }
}

// tests/Feature/PostTest.php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    // RefreshDatabase trait: Resets database before each test
    // Uses migrations to create fresh database
    // Wraps each test in a transaction and rolls back after
    use RefreshDatabase;
    
    public function test_index_page_displays_posts()
    {
        // Make GET request to /posts
        $response = $this->get('/posts');
        
        // Assert response status is 200
        $response->assertStatus(200);
        
        // Other assertions:
        // $response->assertOk();               // Same as 200
        // $response->assertNotFound();         // 404
        // $response->assertForbidden();        // 403
        // $response->assertRedirect();         // 302
        // $response->assertSee('Text');        // Check HTML contains text
        // $response->assertViewIs('posts.index');  // Check which view rendered
        // $response->assertViewHas('posts');   // Check view has variable
    }
    
    public function test_authenticated_user_can_create_post()
    {
        // Create a user
        $user = User::factory()->create();
        
        // Act as this user (sets auth()->user())
        // Then make POST request
        $response = $this->actingAs($user)->post('/posts', [
            'title' => 'Test Post',
            'body' => 'Test content',
        ]);
        
        // Assert redirected (HTTP 302)
        $response->assertRedirect();
        
        // Assert database has the new post
        $this->assertDatabaseHas('posts', [
            'title' => 'Test Post',
            'user_id' => $user->id,
        ]);
        
        // Other database assertions:
        // $this->assertDatabaseMissing('posts', ['title' => 'X']);
        // $this->assertDatabaseCount('posts', 1);
    }
    
    public function test_guest_cannot_create_post()
    {
        // No actingAs() = guest user
        $response = $this->post('/posts', [
            'title' => 'Test',
            'body' => 'Content',
        ]);
        
        // Should redirect to login
        $response->assertRedirect('/login');
    }
    
    public function test_validation_errors_are_returned()
    {
        $user = User::factory()->create();
        
        // Send invalid data (missing title)
        $response = $this->actingAs($user)->post('/posts', [
            'body' => 'Content without title',
        ]);
        
        // Assert validation error for 'title' field
        $response->assertSessionHasErrors(['title']);
        
        // Assert specific error message
        $response->assertSessionHasErrors([
            'title' => 'The title field is required.'
        ]);
    }
}
```

**Laravel Testing Explained:**

1. **`RefreshDatabase` trait**:
   - Runs all migrations before testing
   - Resets database between tests
   - Uses transactions for speed (rolled back after each test)
   - Alternative: `DatabaseMigrations` (slower, drops/recreates tables)

2. **Factories**:
   ```php
   // Create one model
   $post = Post::factory()->create();
   
   // Create with custom attributes
   $post = Post::factory()->create(['title' => 'Custom']);
   
   // Create multiple
   $posts = Post::factory()->count(5)->create();
   
   // Make without saving to database
   $post = Post::factory()->make();
   
   // With relationships
   $post = Post::factory()
       ->for(User::factory())  // belongsTo
       ->has(Comment::factory()->count(3))  // hasMany
       ->create();
   ```

3. **HTTP Testing**:
   ```php
   // GET request
   $response = $this->get('/posts');
   
   // POST request
   $response = $this->post('/posts', ['title' => 'Test']);
   
   // PUT/PATCH request
   $response = $this->put('/posts/1', ['title' => 'Updated']);
   
   // DELETE request
   $response = $this->delete('/posts/1');
   
   // With headers
   $response = $this->withHeaders([
       'Accept' => 'application/json',
   ])->get('/api/posts');
   
   // Follow redirects
   $response = $this->followingRedirects()->post('/posts', $data);
   ```

4. **Authentication in Tests**:
   ```php
   // Act as specific user
   $this->actingAs($user);
   
   // Act as user with API token (Sanctum)
   $this->actingAs($user, 'api');
   
   // Check guest state
   $this->assertGuest();
   
   // Check authenticated
   $this->assertAuthenticated();
   ```

```php
// Using Pest (alternative syntax)
// tests/Feature/PostTest.php
use App\Models\User;
use App\Models\Post;

// Pest has cleaner, more readable syntax
it('displays posts on index page', function () {
    $response = $this->get('/posts');
    $response->assertStatus(200);
});

it('allows authenticated user to create post', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [
            'title' => 'Test Post',
            'body' => 'Test content',
        ])
        ->assertRedirect();
        
    // Pest has cleaner expectations
    expect(Post::where('title', 'Test Post')->exists())->toBeTrue();
    expect(Post::count())->toBe(1);
});

// Pest supports datasets for testing multiple scenarios
it('validates required fields', function ($field) {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [$field => ''])
        ->assertSessionHasErrors($field);
})->with(['title', 'body']);  // Run test for both fields

// Pest has lifecycle hooks
beforeEach(function () {
    // Runs before each test
    $this->user = User::factory()->create();
});

afterEach(function () {
    // Runs after each test
});
```

```bash
# Run tests
php artisan test                  # All tests (prettier output than phpunit)
php artisan test --filter PostTest  # Specific test class
php artisan test tests/Feature    # Specific directory

# Using PHPUnit directly
./vendor/bin/phpunit              # All tests
./vendor/bin/phpunit --filter test_index_page  # Specific test

# Using Pest
./vendor/bin/pest                 # All tests
./vendor/bin/pest --filter="displays posts"  # By name

# Coverage
php artisan test --coverage
./vendor/bin/phpunit --coverage-html coverage

# Parallel testing (faster)
php artisan test --parallel
```
// Using Pest (alternative syntax)
// tests/Feature/PostTest.php
use App\Models\User;

it('displays posts on index page', function () {
    $response = $this->get('/posts');
    $response->assertStatus(200);
});

it('allows authenticated user to create post', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [
            'title' => 'Test Post',
            'body' => 'Test content',
        ])
        ->assertRedirect();
        
    expect(Post::where('title', 'Test Post')->exists())->toBeTrue();
});
```

```bash
# Run tests
php artisan test
php artisan test --filter PostTest
./vendor/bin/phpunit
./vendor/bin/pest
```

### Test Factories

**Rails (FactoryBot):**
```ruby
# spec/factories/posts.rb
FactoryBot.define do
  factory :post do
    title { Faker::Lorem.sentence }
    body { Faker::Lorem.paragraph }
    status { 'draft' }
    association :user
    
    trait :published do
      status { 'published' }
    end
  end
end

# Usage
post = create(:post)
published_post = create(:post, :published)
posts = create_list(:post, 5)
```

**Laravel (Factories):**
```php
// Generate factory
php artisan make:factory PostFactory --model=Post

// database/factories/PostFactory.php
namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class PostFactory extends Factory
{
    // Define default attributes
    public function definition()
    {
        return [
            'title' => fake()->sentence(),      // fake() = Faker instance
            'body' => fake()->paragraph(),
            'status' => 'draft',
            'user_id' => User::factory(),       // Create related user
            'views_count' => fake()->numberBetween(0, 1000),
        ];
    }
    
    // State methods (like Rails traits)
    public function published()
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'published',
            'published_at' => now(),
        ]);
    }
    
    public function draft()
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'draft',
            'published_at' => null,
        ]);
    }
    
    // Can chain multiple states
    public function featured()
    {
        return $this->state(fn (array $attributes) => [
            'is_featured' => true,
        ]);
    }
}

// Usage in tests
$post = Post::factory()->create();
// Creates: Post + User (from user_id relationship)

// With specific attributes
$post = Post::factory()->create([
    'title' => 'Custom Title',
]);

// Using states
$publishedPost = Post::factory()->published()->create();
$featuredPost = Post::factory()->published()->featured()->create();

// Create multiple
$posts = Post::factory()->count(5)->create();

// Make without saving (like build in FactoryBot)
$post = Post::factory()->make();  // Not saved to database

// Make multiple
$posts = Post::factory()->count(5)->make();

// With relationships
$post = Post::factory()
    ->for(User::factory())  // Specify user manually
    ->create();

// Has many relationship
$user = User::factory()
    ->has(Post::factory()->count(3))  // Create user with 3 posts
    ->create();

// Alternative syntax for has
$user = User::factory()
    ->hasPosts(3)  // Same as has(Post::factory()->count(3))
    ->create();

// Many-to-many
$post = Post::factory()
    ->hasAttached(
        Tag::factory()->count(3),
        ['created_at' => now()]  // Pivot attributes
    )
    ->create();

// Complex nesting
$user = User::factory()
    ->has(
        Post::factory()
            ->count(3)
            ->published()
            ->has(Comment::factory()->count(2))
    )
    ->create();
// Creates: 1 User → 3 Published Posts → 6 Comments (2 per post)
```

**Faker Methods** (available in factories):

```php
fake()->name()                    // John Doe
fake()->email()                   // john@example.com
fake()->sentence()                // Lorem ipsum dolor sit.
fake()->paragraph()               // Full paragraph
fake()->text(200)                 // 200 characters
fake()->numberBetween(1, 100)     // Random number
fake()->randomElement(['a', 'b']) // Random from array
fake()->boolean()                 // true or false
fake()->date()                    // 2024-01-15
fake()->dateTime()                // DateTime object
fake()->url()                     // https://example.com
fake()->imageUrl()                // https://via.placeholder.com/640x480
```

---

## CLI Tools

### Rails Commands

```bash
# New project
rails new myapp

# Server
rails server
rails s -p 3001

# Console
rails console
rails c

# Database
rails db:create
rails db:migrate
rails db:seed
rails db:reset

# Generators
rails generate model Post title:string body:text
rails generate controller Posts index show
rails generate scaffold Post title:string body:text
rails generate migration AddSlugToPosts slug:string

# Routes
rails routes
rails routes -g posts

# Cache
rails cache:clear

# Testing
rails test
rspec
```

### Laravel Artisan Commands

```bash
# New project
composer create-project laravel/laravel myapp
# Or with Laravel installer:
laravel new myapp

# Server
php artisan serve                 # Starts on http://localhost:8000
php artisan serve --port=8001     # Custom port
php artisan serve --host=0.0.0.0  # Allow external connections

# Console (Tinker) - Interactive REPL
php artisan tinker

# In tinker:
>>> $user = User::find(1)          # Fetch user
>>> $user->name                    # Access properties
>>> $posts = Post::all()           # Query models
>>> $post = Post::factory()->create()  # Create test data
>>> exit                           # Exit tinker

# Database
php artisan migrate                # Run pending migrations
php artisan migrate:fresh          # Drop all tables and re-migrate
php artisan migrate:fresh --seed   # Drop, migrate, and seed
php artisan migrate:rollback       # Rollback last batch
php artisan migrate:rollback --step=2  # Rollback 2 batches
php artisan migrate:reset          # Rollback all
php artisan migrate:refresh        # Rollback all and re-migrate
php artisan migrate:status         # Show migration status
php artisan db:seed                # Run seeders
php artisan db:seed --class=PostSeeder  # Run specific seeder

# Generators
php artisan make:model Post        # Model only
php artisan make:model Post -m     # Model + migration
php artisan make:model Post -mfsc  # Model + migration, factory, seeder, controller

# Flag meanings:
# -m = migration
# -f = factory
# -s = seeder
# -c = controller (basic)
# -r = resource controller (7 RESTful methods)
# -a = all (mfsc)

php artisan make:controller PostController           # Empty controller
php artisan make:controller PostController --resource # Resource controller
php artisan make:controller PostController --api     # API resource
php artisan make:controller PostController --model=Post  # With model binding

php artisan make:migration create_posts_table        # Create table
php artisan make:migration add_slug_to_posts_table   # Modify table

php artisan make:factory PostFactory --model=Post    # Factory
php artisan make:seeder PostSeeder                   # Seeder
php artisan make:request StorePostRequest            # Form request
php artisan make:policy PostPolicy --model=Post      # Policy
php artisan make:middleware CheckAge                 # Middleware
php artisan make:command SendEmails                  # Console command
php artisan make:job ProcessPodcast                  # Queue job
php artisan make:event OrderShipped                  # Event
php artisan make:listener SendShipmentNotification   # Event listener
php artisan make:mail OrderShipped                   # Mailable
php artisan make:notification InvoicePaid            # Notification
php artisan make:resource PostResource               # API resource

# Routes
php artisan route:list                    # All routes
php artisan route:list --name=posts       # Filter by name
php artisan route:list --path=api         # Filter by path
php artisan route:list --method=GET       # Filter by HTTP method
php artisan route:list --except-vendor    # Exclude vendor routes

# Cache management
php artisan cache:clear          # Clear application cache
php artisan config:clear         # Clear config cache
php artisan route:clear          # Clear route cache
php artisan view:clear           # Clear compiled views

# Caching (for production)
php artisan config:cache         # Cache config (faster loading)
php artisan route:cache          # Cache routes (faster routing)
php artisan view:cache           # Pre-compile views
php artisan optimize             # Run all optimizations

# Clear all caches and optimizations
php artisan optimize:clear

# Queue workers
php artisan queue:work                    # Start queue worker
php artisan queue:work --queue=high,default  # Multiple queues
php artisan queue:listen                  # Auto-reload on code changes
php artisan queue:restart                 # Restart all workers
php artisan queue:failed                  # List failed jobs
php artisan queue:retry all               # Retry all failed jobs

# Testing
php artisan test                          # Run all tests
php artisan test --filter PostTest        # Specific test
php artisan test --parallel               # Parallel execution
php artisan test --coverage              # Show coverage

# List all artisan commands
php artisan list

# Get help for a command
php artisan help migrate
php artisan make:model --help

# Environment
php artisan env                           # Show current environment
php artisan about                         # Show app information

# Maintenance mode
php artisan down                          # Enable maintenance mode
php artisan down --secret="my-secret"     # With bypass token
php artisan up                            # Disable maintenance mode

# Generate app key (important!)
php artisan key:generate                  # Sets APP_KEY in .env

# Storage
php artisan storage:link                  # Create symbolic link
# Links storage/app/public → public/storage
```

### Creating Custom Commands

**Rails:**
```ruby
# lib/tasks/custom.rake
namespace :posts do
  desc "Publish scheduled posts"
  task publish_scheduled: :environment do
    Post.scheduled.each do |post|
      post.publish! if post.scheduled_for <= Time.now
    end
  end
end

# Run with
rails posts:publish_scheduled
```

**Laravel:**
```php
// Generate command
php artisan make:command PublishScheduledPosts

// app/Console/Commands/PublishScheduledPosts.php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Post;

class PublishScheduledPosts extends Command
{
    // Command signature (how to call it)
    protected $signature = 'posts:publish-scheduled
                           {--dry-run : Run without making changes}';
    
    // Command description
    protected $description = 'Publish scheduled posts';
    
    // Execute the command
    public function handle()
    {
        // Get option
        $dryRun = $this->option('dry-run');
        
        $posts = Post::where('status', 'scheduled')
            ->where('scheduled_at', '<=', now())
            ->get();
        
        if ($dryRun) {
            $this->info("Would publish {$posts->count()} posts");
            return 0;
        }
        
        foreach ($posts as $post) {
            $post->publish();
            $this->line("Published: {$post->title}");
        }
        
        $this->info("Published {$posts->count()} posts");
        
        // Return 0 = success, >0 = error
        return 0;
    }
}

// Command features:
// $this->ask('What is your name?');
// $this->confirm('Continue?');
// $this->choice('Pick one', ['A', 'B', 'C']);
// $this->info('Information');
// $this->error('Error occurred');
// $this->warn('Warning');
// $this->table(['ID', 'Name'], $data);
// $this->progressBar($items);

// Run with
php artisan posts:publish-scheduled
php artisan posts:publish-scheduled --dry-run
```

---

## Package Management

### Rails (Bundler)

```ruby
# Gemfile
source 'https://rubygems.org'

gem 'rails', '~> 7.0'
gem 'pg'
gem 'puma'

group :development, :test do
  gem 'rspec-rails'
  gem 'factory_bot_rails'
end

group :development do
  gem 'web-console'
  gem 'listen'
end
```

```bash
bundle install
bundle update
bundle add devise
bundle remove devise
```

### Laravel (Composer)

```json
// composer.json
{
    "require": {
        "php": "^8.1",
        "laravel/framework": "^10.0",
        "laravel/sanctum": "^3.0"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0",
        "laravel/pint": "^1.0"
    }
}
```

```bash
composer install
composer update
composer require laravel/breeze --dev
composer remove laravel/breeze
composer dump-autoload
```

---

## Configuration

### Rails

```ruby
# config/application.rb
module MyApp
  class Application < Rails::Application
    config.load_defaults 7.0
    config.time_zone = 'Eastern Time (US & Canada)'
    config.eager_load_paths << Rails.root.join('extras')
  end
end

# config/environments/production.rb
Rails.application.configure do
  config.cache_classes = true
  config.eager_load = true
  config.consider_all_requests_local = false
end

# Environment variables
# .env or config/credentials.yml.enc
API_KEY=secret_key

# Access in code
ENV['API_KEY']
Rails.application.credentials.api_key
```

### Laravel

```php
// config/app.php
return [
    'name' => env('APP_NAME', 'Laravel'),
    'env' => env('APP_ENV', 'production'),
    'debug' => env('APP_DEBUG', false),
    'timezone' => 'America/New_York',
    'locale' => 'en',
];

// .env file
APP_NAME=MyApp
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp
DB_USERNAME=root
DB_PASSWORD=

# Access in code
config('app.name')
env('APP_NAME')

# Custom config files
// config/services.php
return [
    'stripe' => [
        'key' => env('STRIPE_KEY'),
        'secret' => env('STRIPE_SECRET'),
    ],
];

// Access
config('services.stripe.key')
```

---

## Background Jobs

### Rails (ActiveJob with Sidekiq)

```ruby
# Gemfile
gem 'sidekiq'

# app/jobs/process_post_job.rb
class ProcessPostJob < ApplicationJob
  queue_as :default
  
  def perform(post_id)
    post = Post.find(post_id)
    # Process post
  end
end

# Enqueue job
ProcessPostJob.perform_later(post.id)
ProcessPostJob.set(wait: 1.hour).perform_later(post.id)
ProcessPostJob.set(wait_until: Date.tomorrow.noon).perform_later(post.id)

# config/application.rb
config.active_job.queue_adapter = :sidekiq

# Start worker
bundle exec sidekiq
```

### Laravel (Queues)

```php
// Generate job
php artisan make:job ProcessPost

// app/Jobs/ProcessPost.php
namespace App\Jobs;

use App\Models\Post;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class ProcessPost implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function __construct(
        public Post $post
    ) {}
    
    public function handle()
    {
        // Process post
    }
}

// Dispatch job
ProcessPost::dispatch($post);
ProcessPost::dispatch($post)->delay(now()->addHour());
ProcessPost::dispatch($post)->onQueue('processing');

// .env
QUEUE_CONNECTION=redis

// Start worker
php artisan queue:work
php artisan queue:work --queue=high,default
```

---

## Caching

### Rails

```ruby
# Cache a value
Rails.cache.fetch('posts', expires_in: 1.hour) do
  Post.all.to_a
end

# Write to cache
Rails.cache.write('key', 'value', expires_in: 1.hour)

# Read from cache
Rails.cache.read('key')

# Delete from cache
Rails.cache.delete('key')

# Fragment caching in views
<% cache @post do %>
  <%= render @post %>
<% end %>

# Low-level caching
<% cache ['posts', Post.maximum(:updated_at)] do %>
  <% @posts.each do |post| %>
    <%= render post %>
  <% end %>
<% end %>
```

### Laravel

```php
// Cache a value
$posts = Cache::remember('posts', 3600, function () {
    return Post::all();
});

// Store in cache
Cache::put('key', 'value', 3600);
Cache::put('key', 'value', now()->addHour());

// Retrieve from cache
$value = Cache::get('key');
$value = Cache::get('key', 'default');

// Check if exists
if (Cache::has('key')) {
    //
}

// Delete from cache
Cache::forget('key');
Cache::flush(); // Clear all

// Cache tags (Redis/Memcached only)
Cache::tags(['posts', 'featured'])->put('key', 'value', 3600);
Cache::tags(['posts', 'featured'])->flush();

// In views (not built-in, but can use packages)
// Or cache in controller before passing to view
```

---

## Validation

### Rails

```ruby
class Post < ApplicationRecord
  validates :title, presence: true, length: { minimum: 5, maximum: 100 }
  validates :body, presence: true
  validates :status, inclusion: { in: %w[draft published archived] }
  validates :slug, uniqueness: true
  validates :email, format: { with: URI::MailTo::EMAIL_REGEXP }
  
  # Custom validation
  validate :title_cannot_be_offensive
  
  private
  
  def title_cannot_be_offensive
    if title.present? && title.downcase.include?('offensive')
      errors.add(:title, "cannot contain offensive words")
    end
  end
end

# In controller
def create
  @post = Post.new(post_params)
  
  if @post.save
    redirect_to @post, notice: 'Success'
  else
    render :new
  end
end

# Display errors in views
<% if @post.errors.any? %>
  <div class="errors">
    <ul>
      <% @post.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </div>
<% end %>
```

### Laravel

```php
// Model validation (using Form Requests)
// php artisan make:request StorePostRequest

// app/Http/Requests/StorePostRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StorePostRequest extends FormRequest
{
    public function authorize()
    {
        return true;
    }
    
    public function rules()
    {
        return [
            'title' => ['required', 'string', 'min:5', 'max:100'],
            'body' => ['required', 'string'],
            'status' => ['required', Rule::in(['draft', 'published', 'archived'])],
            'slug' => ['required', 'unique:posts,slug'],
            'email' => ['required', 'email'],
        ];
    }
    
    public function messages()
    {
        return [
            'title.required' => 'The post title is required.',
            'title.min' => 'The title must be at least 5 characters.',
        ];
    }
}

// In controller
public function store(StorePostRequest $request)
{
    $post = Post::create($request->validated());
    return redirect()->route('posts.show', $post);
}

// Or inline validation
public function store(Request $request)
{
    $validated = $request->validate([
        'title' => 'required|string|min:5|max:100',
        'body' => 'required',
        'status' => 'in:draft,published,archived',
    ]);
    
    Post::create($validated);
}

// Custom validation
$request->validate([
    'title' => [
        'required',
        function ($attribute, $value, $fail) {
            if (str_contains(strtolower($value), 'offensive')) {
                $fail('The title cannot contain offensive words.');
            }
        },
    ],
]);

// Display errors in views
@if($errors->any())
    <div class="errors">
        <ul>
            @foreach($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

@error('title')
    <div class="error">{{ $message }}</div>
@enderror
```

---

## API Development

### Rails API

```ruby
# Generate API-only app
rails new myapi --api

# app/controllers/api/v1/posts_controller.rb
module Api
  module V1
    class PostsController < ApplicationController
      def index
        @posts = Post.all
        render json: @posts
      end
      
      def show
        @post = Post.find(params[:id])
        render json: @post
      end
      
      def create
        @post = Post.new(post_params)
        
        if @post.save
          render json: @post, status: :created
        else
          render json: { errors: @post.errors }, status: :unprocessable_entity
        end
      end
      
      private
      
      def post_params
        params.require(:post).permit(:title, :body)
      end
    end
  end
end

# Custom serializers (with active_model_serializers gem)
class PostSerializer < ActiveModel::Serializer
  attributes :id, :title, :body, :created_at
  belongs_to :user
  has_many :comments
end

# Routes
namespace :api do
  namespace :v1 do
    resources :posts
  end
end
```

### Laravel API

```php
// Routes in routes/api.php
use App\Http\Controllers\Api\PostController;

Route::prefix('v1')->group(function () {
    Route::apiResource('posts', PostController::class);
});

// app/Http/Controllers/Api/PostController.php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Post;
use App\Http\Requests\StorePostRequest;
use App\Http\Resources\PostResource;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index()
    {
        $posts = Post::all();
        return PostResource::collection($posts);
    }
    
    public function show(Post $post)
    {
        return new PostResource($post);
    }
    
    public function store(StorePostRequest $request)
    {
        $post = Post::create($request->validated());
        return new PostResource($post);
    }
    
    public function update(StorePostRequest $request, Post $post)
    {
        $post->update($request->validated());
        return new PostResource($post);
    }
    
    public function destroy(Post $post)
    {
        $post->delete();
        return response()->json(null, 204);
    }
}

// API Resources (similar to serializers)
// php artisan make:resource PostResource

// app/Http/Resources/PostResource.php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
            'created_at' => $this->created_at,
            'user' => new UserResource($this->whenLoaded('user')),
            'comments' => CommentResource::collection($this->whenLoaded('comments')),
        ];
    }
}
```

### API Authentication

**Rails (Devise Token Auth):**
```ruby
# Gemfile
gem 'devise_token_auth'

# Generate
rails generate devise_token_auth:install User auth

# Protected routes
namespace :api do
  namespace :v1 do
    resources :posts, only: [:index, :show]
    
    authenticate :user do
      resources :posts, only: [:create, :update, :destroy]
    end
  end
end
```

**Laravel (Sanctum):**
```php
// Install
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate

// app/Models/User.php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}

// Issue token
$token = $user->createToken('token-name')->plainTextToken;

// Protect routes
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);
});

// In controller
$user = $request->user();
```

---

## File Storage

### Rails (ActiveStorage)

```ruby
# Install
rails active_storage:install
rails db:migrate

# Models
class User < ApplicationRecord
  has_one_attached :avatar
  has_many_attached :photos
end

# Upload in forms
<%= form.file_field :avatar %>

# Controller
def create
  @user = User.create(user_params)
end

private

def user_params
  params.require(:user).permit(:name, :avatar)
end

# Display in views
<%= image_tag @user.avatar if @user.avatar.attached? %>

# Storage configuration (config/storage.yml)
local:
  service: Disk
  root: <%= Rails.root.join("storage") %>

amazon:
  service: S3
  access_key_id: <%= ENV['AWS_ACCESS_KEY_ID'] %>
  secret_access_key: <%= ENV['AWS_SECRET_ACCESS_KEY'] %>
  region: us-east-1
  bucket: your-bucket
```

### Laravel (Storage)

```php
// Models
use Illuminate\Database\Eloquent\Casts\Attribute;

class User extends Model
{
    // Using attribute casting
    protected function avatar(): Attribute
    {
        return Attribute::make(
            get: fn ($value) => $value ? Storage::url($value) : null,
        );
    }
}

// Upload in controllers
public function store(Request $request)
{
    $request->validate([
        'avatar' => 'required|image|max:2048',
    ]);
    
    $path = $request->file('avatar')->store('avatars', 'public');
    
    $user = User::create([
        'name' => $request->name,
        'avatar' => $path,
    ]);
}

// Forms
<form method="POST" enctype="multipart/form-data">
    @csrf
    <input type="file" name="avatar">
</form>

// Display in views
@if($user->avatar)
    <img src="{{ Storage::url($user->avatar) }}" alt="Avatar">
@endif

// Or using asset() for public disk
<img src="{{ asset('storage/' . $user->avatar) }}" alt="Avatar">

// Storage configuration (config/filesystems.php)
'disks' => [
    'local' => [
        'driver' => 'local',
        'root' => storage_path('app'),
    ],
    
    'public' => [
        'driver' => 'local',
        'root' => storage_path('app/public'),
        'url' => env('APP_URL').'/storage',
        'visibility' => 'public',
    ],
    
    's3' => [
        'driver' => 's3',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION'),
        'bucket' => env('AWS_BUCKET'),
    ],
],

// Create symbolic link for public disk
php artisan storage:link

// File operations
Storage::put('file.txt', 'Contents');
Storage::get('file.txt');
Storage::delete('file.txt');
Storage::exists('file.txt');
Storage::disk('s3')->put('file.txt', 'Contents');
```

---

## Email

### Rails (ActionMailer)

```ruby
# Generate mailer
rails generate mailer UserMailer

# app/mailers/user_mailer.rb
class UserMailer < ApplicationMailer
  default from: 'notifications@example.com'
  
  def welcome_email(user)
    @user = user
    @url  = 'http://example.com/login'
    mail(to: @user.email, subject: 'Welcome to My App')
  end
end

# app/views/user_mailer/welcome_email.html.erb
<h1>Welcome <%= @user.name %>!</h1>
<p>
  You have successfully signed up.
  <%= link_to "Login", @url %>
</p>

# Send email
UserMailer.welcome_email(@user).deliver_now
UserMailer.welcome_email(@user).deliver_later

# Configuration (config/environments/production.rb)
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: 'smtp.gmail.com',
  port: 587,
  user_name: ENV['GMAIL_USERNAME'],
  password: ENV['GMAIL_PASSWORD'],
  authentication: 'plain',
  enable_starttls_auto: true
}
```

### Laravel (Mail)

```php
// Generate mailable
php artisan make:mail WelcomeEmail

// app/Mail/WelcomeEmail.php
namespace App\Mail;

use App\Models\User;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class WelcomeEmail extends Mailable
{
    use Queueable, SerializesModels;
    
    public function __construct(
        public User $user,
    ) {}
    
    public function build()
    {
        return $this->from('notifications@example.com')
                    ->subject('Welcome to My App')
                    ->view('emails.welcome')
                    ->with([
                        'url' => 'http://example.com/login',
                    ]);
    }
}

// resources/views/emails/welcome.blade.php
<h1>Welcome {{ $user->name }}!</h1>
<p>
    You have successfully signed up.
    <a href="{{ $url }}">Login</a>
</p>

// Send email
use Illuminate\Support\Facades\Mail;

Mail::to($user->email)->send(new WelcomeEmail($user));

// Queue email
Mail::to($user->email)->queue(new WelcomeEmail($user));

// Configuration (.env)
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=notifications@example.com
MAIL_FROM_NAME="${APP_NAME}"
```

---

## Real-time Features

### Rails (ActionCable)

```ruby
# Generate channel
rails generate channel Notifications

# app/channels/notifications_channel.rb
class NotificationsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "notifications:#{current_user.id}"
  end
  
  def unsubscribed
    # Cleanup
  end
end

# Broadcast to channel
ActionCable.server.broadcast(
  "notifications:#{user.id}",
  { message: 'New notification', data: notification }
)

# JavaScript (app/javascript/channels/notifications_channel.js)
import consumer from "./consumer"

consumer.subscriptions.create("NotificationsChannel", {
  connected() {
    // Called when connected
  },
  
  disconnected() {
    // Called when disconnected
  },
  
  received(data) {
    // Called when data received
    console.log(data);
  }
});
```

### Laravel (Broadcasting with Pusher/Redis)

```php
// Install Pusher
composer require pusher/pusher-php-server

// .env
BROADCAST_DRIVER=pusher
PUSHER_APP_ID=your-app-id
PUSHER_APP_KEY=your-app-key
PUSHER_APP_SECRET=your-app-secret
PUSHER_APP_CLUSTER=mt1

// Generate event
php artisan make:event NewNotification

// app/Events/NewNotification.php
namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class NewNotification implements ShouldBroadcast
{
    use InteractsWithSockets, SerializesModels;
    
    public function __construct(
        public $notification,
        public $userId,
    ) {}
    
    public function broadcastOn()
    {
        return new Channel('notifications.' . $this->userId);
    }
    
    public function broadcastWith()
    {
        return [
            'message' => 'New notification',
            'data' => $this->notification,
        ];
    }
}

// Broadcast event
event(new NewNotification($notification, $user->id));

// JavaScript (using Laravel Echo)
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: process.env.MIX_PUSHER_APP_KEY,
    cluster: process.env.MIX_PUSHER_APP_CLUSTER,
});

Echo.channel(`notifications.${userId}`)
    .listen('NewNotification', (e) => {
        console.log(e);
    });
```

---

## Common Patterns & Idioms

### Service Objects

**Rails:**
```ruby
# app/services/create_post_service.rb
class CreatePostService
  def initialize(user, params)
    @user = user
    @params = params
  end
  
  def call
    post = @user.posts.build(@params)
    
    if post.save
      NotifySubscribersJob.perform_later(post.id)
      Result.success(post)
    else
      Result.failure(post.errors)
    end
  end
end

# Usage
result = CreatePostService.new(current_user, post_params).call
if result.success?
  redirect_to result.value
else
  @post = Post.new(post_params)
  @post.errors.merge!(result.errors)
  render :new
end
```

**Laravel:**
```php
// app/Services/CreatePostService.php
namespace App\Services;

use App\Models\Post;
use App\Models\User;
use App\Jobs\NotifySubscribers;

class CreatePostService
{
    public function execute(User $user, array $data): Post
    {
        $post = $user->posts()->create($data);
        
        NotifySubscribers::dispatch($post);
        
        return $post;
    }
}

// Usage in controller
public function store(StorePostRequest $request, CreatePostService $service)
{
    $post = $service->execute($request->user(), $request->validated());
    
    return redirect()
        ->route('posts.show', $post)
        ->with('success', 'Post created!');
}
```

### Scopes

**Rails:**
```ruby
class Post < ApplicationRecord
  scope :published, -> { where(status: 'published') }
  scope :recent, -> { order(created_at: :desc) }
  scope :by_author, ->(author) { where(user: author) }
  
  # Chaining
  scope :popular, -> { where('views_count > ?', 1000) }
end

# Usage
Post.published.recent.limit(10)
Post.by_author(user).popular
```

**Laravel:**
```php
class Post extends Model
{
    public function scopePublished($query)
    {
        return $query->where('status', 'published');
    }
    
    public function scopeRecent($query)
    {
        return $query->orderBy('created_at', 'desc');
    }
    
    public function scopeByAuthor($query, $author)
    {
        return $query->where('user_id', $author->id);
    }
    
    public function scopePopular($query)
    {
        return $query->where('views_count', '>', 1000);
    }
}

// Usage
Post::published()->recent()->limit(10)->get();
Post::byAuthor($user)->popular()->get();
```

---

## Deployment

### Rails

```bash
# Precompile assets
RAILS_ENV=production rails assets:precompile

# Run migrations
RAILS_ENV=production rails db:migrate

# Start production server
RAILS_ENV=production rails server

# Or with Puma
bundle exec puma -C config/puma.rb

# Common deployment platforms
# - Heroku: git push heroku main
# - Capistrano for traditional deployments
# - Docker containers
```

### Laravel

```bash
# Optimize for production
composer install --optimize-autoloader --no-dev
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Run migrations
php artisan migrate --force

# Build assets
npm run build

# Start server (for production, use Apache/Nginx + PHP-FPM)
# Or Laravel Octane for high performance
composer require laravel/octane
php artisan octane:install
php artisan octane:start

# Common deployment platforms
# - Laravel Forge (managed deployment)
# - Laravel Vapor (serverless)
# - Docker containers
# - Traditional VPS with Nginx/Apache
```

---

## Key Differences Summary

| Feature | Rails | Laravel |
|---------|-------|---------|
| **Language** | Ruby | PHP |
| **Package Manager** | Bundler (Gemfile) | Composer (composer.json) |
| **ORM** | ActiveRecord | Eloquent |
| **Template Engine** | ERB | Blade |
| **Asset Pipeline** | Sprockets/Webpacker | Vite/Mix |
| **CLI** | Rails CLI | Artisan |
| **Testing** | RSpec/Minitest | PHPUnit/Pest |
| **Real-time** | ActionCable | Broadcasting (Pusher/Redis) |
| **Background Jobs** | ActiveJob + Sidekiq | Queues (Redis/Database) |
| **Interactive Console** | `rails console` | `php artisan tinker` |
| **Convention** | Very opinionated | Flexible with conventions |
| **Service Container** | Not built-in | Core feature (DI) |
| **Facades** | Not a pattern | Common pattern |
| **Type System** | Dynamic | Gradual (PHP 8+) |

---

## Learning Resources

### Laravel Documentation
- Official Documentation: https://laravel.com/docs
- Laracasts (video tutorials): https://laracasts.com
- Laravel News: https://laravel-news.com

### Community Packages
- **Spatie**: High-quality Laravel packages (permissions, media library, etc.)
- **Laravel Debugbar**: Development debugging tool
- **Laravel IDE Helper**: Better IDE autocomplete
- **Laravel Telescope**: Application debugging assistant

### Best Practices
- Follow PSR standards for PHP code
- Use Form Requests for validation
- Leverage service containers for dependency injection
- Use Eloquent relationships efficiently
- Implement caching strategically
- Write tests (Feature + Unit)
- Use database transactions for data integrity
- Implement proper error handling

---

## Migration Tips for Rails Developers

1. **Embrace PHP 8+ features**: Modern PHP has come a long way with type hints, attributes, named arguments, etc.

2. **Dependency Injection**: Laravel's service container is powerful - use it instead of global state

3. **Blade is not ERB**: While similar, Blade compiles to plain PHP and has different directives

4. **No autoloading magic**: Use `composer dump-autoload` when adding new classes

5. **Eloquent vs ActiveRecord**: Very similar but with some syntax differences (mainly method chaining)

6. **Middleware vs Filters**: Laravel uses middleware (similar to Rack), not before/after filters

7. **Service Providers**: Laravel's way of bootstrapping - similar to Rails initializers

8. **Facades**: Static-looking syntax that resolves from service container

9. **Collections**: Laravel's fluent collection methods are similar to Ruby's Enumerable

10. **Artisan Tinker**: Your new best friend (like `rails console`)

---

## Conclusion

Both Laravel and Rails are excellent frameworks with similar philosophies. As a Rails developer, you'll find Laravel familiar yet distinctly different. The core MVC concepts translate well, but Laravel's PHP foundation and service container architecture provide a different approach to solving web development problems.

The key is to embrace PHP's type system, Laravel's dependency injection, and the framework's elegant syntax while leveraging your Rails experience with conventions, testing, and clean architecture.

Happy coding! 🚀
