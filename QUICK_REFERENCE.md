# Laravel for Rails Developers: Quick Reference

A cheat sheet for Rails developers working with Laravel.

## Essential Differences

| Concept | Rails | Laravel |
|---------|-------|---------|
| **Variables** | `post` | `$post` (needs `$` prefix) |
| **Static calls** | `Post.all` | `Post::all()` |
| **Instance calls** | `@post.save` | `$post->save()` |
| **String concat** | `"Hello #{name}"` | `"Hello {$name}"` or `"Hello " . $name` |
| **Arrays** | `[1, 2, 3]` | `[1, 2, 3]` (same!) |
| **Hashes** | `{key: 'value'}` | `['key' => 'value']` |
| **Nil** | `nil` | `null` |
| **Console** | `rails console` | `php artisan tinker` |

## Models (Eloquent)

```php
// MUST call ->get() to execute queries!
Post::where('status', 'published')->get()  // ✅ Returns Collection
Post::where('status', 'published')         // ❌ Returns Query Builder

// Mass assignment protection REQUIRED
protected $fillable = ['title', 'body'];   // Whitelist
protected $guarded = ['id'];                // Blacklist

// Relationships
$post->user                                 // Access relationship
$post->comments()->where('approved', true)->get()  // Query relationship
$user->posts()->create([...])               // Create related model

// Always use ::
Post::all()        // ✅ Static method
$post->save()      // ✅ Instance method
```

## Migrations

```php
// Create table
php artisan make:migration create_posts_table

// Add column
php artisan make:migration add_slug_to_posts_table

// Modify existing columns (Laravel 9.32+)
php artisan make:migration change_body_to_text_in_posts_table

Schema::table('posts', function (Blueprint $table) {
    // Rename column
    $table->renameColumn('old_name', 'new_name');
    
    // Change column type (redefines the column)
    // BEFORE: $table->string('body');  // VARCHAR(255)
    // AFTER:
    $table->text('body')->change();     // Now TEXT type
    
    // Make column nullable
    // BEFORE: $table->string('subtitle');
    // AFTER:
    $table->string('subtitle')->nullable()->change();
    
    // Add default value
    // BEFORE: $table->integer('views');
    // AFTER:
    $table->integer('views')->default(0)->change();
    
    // Change multiple attributes
    // BEFORE: string('title', 100), nullable
    // AFTER:  string('title', 255), NOT NULL, default
    $table->string('title', 255)
          ->default('Untitled')
          ->nullable(false)
          ->change();
    
    // Add index
    $table->index('status');
    $table->unique('slug');
    $table->index(['user_id', 'status']);  // Composite
    
    // Drop index
    $table->dropIndex(['status']);
    $table->dropUnique(['slug']);
    
    // Foreign key (modern way)
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    
    // Drop foreign key
    $table->dropForeign(['user_id']);
    $table->dropConstrainedForeignId('user_id');  // Drop column too
});

// Check before modifying
if (Schema::hasColumn('posts', 'old_column')) {
    // Modify
}

// What ->change() means:
// "Apply this NEW definition to the existing column"
```

## Controllers

```php
// Route Model Binding (automatic!)
public function show(Post $post) {
    // Laravel auto-fetches Post by ID from route parameter
}

// compact() creates array from variable names
$posts = Post::all();
return view('posts.index', compact('posts'));
// Same as: ['posts' => $posts]

// Redirect with flash
return redirect()->route('posts.index')->with('success', 'Done!');
```

## Blade Templates

```blade
{{-- Output (escaped) --}}
{{ $post->title }}

{{-- Output (unescaped) --}}
{!! $htmlContent !!}

{{-- Control structures --}}
@if($condition)
    ...
@elseif($other)
    ...
@else
    ...
@endif

@foreach($posts as $post)
    {{ $post->title }}
@endforeach

@forelse($posts as $post)
    {{ $post->title }}
@empty
    <p>No posts</p>
@endforelse

{{-- CSRF token (REQUIRED for forms!) --}}
<form method="POST">
    @csrf
    @method('PUT')  {{-- For PUT/PATCH/DELETE --}}
</form>

{{-- Display validation errors --}}
@error('title')
    <div>{{ $message }}</div>
@enderror

{{-- Check authentication --}}
@auth
    <p>Logged in</p>
@endauth

@guest
    <a href="/login">Login</a>
@endguest

{{-- Check authorization --}}
@can('update', $post)
    <a href="/posts/{{ $post->id }}/edit">Edit</a>
@endcan

{{-- Layouts --}}
@extends('layouts.app')
@section('content')
    ...
@endsection
```

## Routes

```php
// Resource routes (creates 7 routes)
Route::resource('posts', PostController::class);

// Closures (YES, they work!)
Route::get('/hello', function () {
    return 'Hello World';
});

// Named routes
Route::get('/posts/{post}', [PostController::class, 'show'])->name('posts.show');

// Generate URL from named route
route('posts.show', $post)
route('posts.index')

// Route groups
Route::middleware('auth')->group(function () {
    Route::resource('posts', PostController::class);
});
```

## Artisan Commands

```bash
# Create everything for a model
php artisan make:model Post -mfsc
# -m = migration, -f = factory, -s = seeder, -c = controller

# Database
php artisan migrate
php artisan migrate:fresh --seed    # Drop all, re-migrate, seed
php artisan migrate:rollback

# Tinker (REPL)
php artisan tinker
>>> $user = User::find(1)
>>> $posts = Post::all()

# Clear caches
php artisan optimize:clear

# Routes
php artisan route:list

# Testing
php artisan test
```

## Testing

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    use RefreshDatabase;  // Resets database for each test
    
    public function test_user_can_create_post()
    {
        $user = User::factory()->create();
        
        $this->actingAs($user)             // Authenticate as user
            ->post('/posts', [
                'title' => 'Test',
                'body' => 'Content',
            ])
            ->assertRedirect()              // Assert redirected
            ->assertStatus(302);            // Assert status code
            
        $this->assertDatabaseHas('posts', ['title' => 'Test']);
    }
}

// Factories
Post::factory()->create()           // Create and save to DB
Post::factory()->make()             // Create but don't save
Post::factory()->count(5)->create() // Create 5 posts
```

## Common Gotchas

❌ **Forgot ->get()**
```php
$posts = Post::where('status', 'published');  // Query Builder object
foreach ($posts as $post) // Won't work!
```

✅ **Remember ->get()**
```php
$posts = Post::where('status', 'published')->get();  // Collection
foreach ($posts as $post) // Works!
```

❌ **No mass assignment protection**
```php
class Post extends Model {} // Will throw MassAssignmentException
```

✅ **Add $fillable or $guarded**
```php
class Post extends Model {
    protected $fillable = ['title', 'body'];
}
```

❌ **Forgot CSRF in forms**
```html
<form method="POST">
    <!-- Will get 419 error -->
</form>
```

✅ **Add @csrf**
```blade
<form method="POST">
    @csrf
    <!-- Now works -->
</form>
```

❌ **Forgot $ in templates**
```blade
{{ post->title }}  <!-- Won't work -->
```

✅ **Use $ prefix**
```blade
{{ $post->title }}  <!-- Works -->
```

## Helpful Facades

```php
// Database
DB::table('posts')->where('id', 1)->get()

// Cache
Cache::get('key')
Cache::put('key', 'value', 3600)
Cache::remember('posts', 3600, fn() => Post::all())

// Storage
Storage::put('file.txt', 'content')
Storage::get('file.txt')
Storage::exists('file.txt')

// Mail
Mail::to($user)->send(new WelcomeEmail($user))

// Log
Log::info('Message')
Log::error('Error occurred')

// Request
request()->input('name')
request()->has('name')
request()->user()  // Current user
```

## Directory Quick Reference

```
app/
├── Http/Controllers/     # Controllers
├── Models/               # Models
├── Jobs/                 # Background jobs
└── Mail/                 # Email classes

resources/
├── views/                # Blade templates
├── css/                  # CSS source files
└── js/                   # JavaScript source files

routes/
├── web.php               # Web routes (has sessions, CSRF)
└── api.php               # API routes (stateless)

database/
├── migrations/           # Database migrations
├── factories/            # Test factories
└── seeders/              # Database seeders

tests/
├── Feature/              # Integration tests
└── Unit/                 # Unit tests

storage/                  # Must be writable (775)
vendor/                   # Dependencies (never commit)
.env                      # Environment config (never commit)
```

## Resources

- **Official Docs**: https://laravel.com/docs
- **Laracasts**: https://laracasts.com (video tutorials)
- **Main Guide**: See `LARAVEL_FOR_RAILS_DEVELOPERS.md`

## Remember

1. **Queries need ->get()** (except find, count, exists, pluck)
2. **Models need $fillable or $guarded** for mass assignment
3. **Forms need @csrf** for POST/PUT/DELETE
4. **Variables need $** in PHP/Blade
5. **Static :: vs instance ->**
6. **Route::resource() creates 7 routes**
7. **php artisan tinker** is your friend
8. **RefreshDatabase** for tests
