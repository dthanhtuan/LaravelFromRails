# Authentication & Authorization

Quick reference for Laravel authentication and authorization, with Rails Devise comparisons.

---

## Quick Comparison: Rails Devise vs Laravel Breeze/Jetstream

| Feature | Rails (Devise) | Laravel (Breeze) | Laravel (Jetstream) |
|---------|----------------|------------------|---------------------|
| **Installation** | `gem 'devise'` | `composer require laravel/breeze --dev` | `composer require laravel/jetstream` |
| **Setup** | `rails g devise:install` | `php artisan breeze:install` | `php artisan jetstream:install` |
| **Login/Register** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Password Reset** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Email Verification** | ✅ Yes (addon) | ✅ Yes | ✅ Yes |
| **Remember Me** | ✅ Yes | ✅ Yes | ✅ Yes |
| **Two-Factor Auth** | ❌ No (addon) | ❌ No | ✅ Yes |
| **Profile Management** | ❌ No | ❌ No | ✅ Yes |
| **Team Management** | ❌ No | ❌ No | ✅ Yes (optional) |
| **API Tokens** | ❌ No (addon) | ❌ No | ✅ Yes (Sanctum) |
| **Complexity** | Medium | Simple | Advanced |
| **Best For** | Traditional apps | Beginners | Complex apps |

---

## Rails vs Laravel Comparison

| Rails (Devise) | Laravel |
|----------------|---------|
| `before_action :authenticate_user!` | `Route::middleware('auth')` |
| `current_user` | `auth()->user()` or `$request->user()` |
| `user_signed_in?` | `auth()->check()` |
| `sign_in(user)` | `Auth::login($user)` |
| `sign_out(user)` | `Auth::logout()` |
| Pundit / CanCanCan | Gates & Policies |
| `authorize @post` | `$this->authorize('update', $post)` |
| `policy(@post).update?` | `Gate::allows('update', $post)` |

---

## Installation Comparison

### Rails (Devise)

```ruby
# Gemfile
gem 'devise'

# Install
bundle install
rails generate devise:install
rails generate devise User
rails db:migrate

# Configure
# config/initializers/devise.rb
Devise.setup do |config|
  config.mailer_sender = 'noreply@example.com'
end
```

### Laravel Breeze (Simple - Recommended for Beginners)

```bash
# Install Breeze
composer require laravel/breeze --dev
php artisan breeze:install

# Choose stack: Blade, React, Vue, or API
# Install frontend dependencies
npm install && npm run dev

# Run migrations
php artisan migrate
```

**Breeze provides:**
- Login, registration, password reset
- Email verification
- Simple Blade templates (easy to customize)
- Minimal dependencies

### Laravel Jetstream (Advanced Features)

```bash
# Install Jetstream
composer require laravel/jetstream

# Install with Livewire or Inertia
php artisan jetstream:install livewire
# or
php artisan jetstream:install inertia

npm install && npm run dev
php artisan migrate
```

**Jetstream adds:**
- Profile management
- Two-factor authentication
- Team management (optional)
- API tokens (Sanctum)
- More polished UI

---

## Installation

### Laravel Breeze (Recommended for beginners)

```bash
# Install Breeze
composer require laravel/breeze --dev
php artisan breeze:install

# Install frontend dependencies
npm install && npm run dev

# Run migrations
php artisan migrate
```

Breeze provides:
- Login, registration, password reset
- Email verification
- Simple Blade templates (easy to customize)

### Laravel Jetstream (More features)

```bash
# Install Jetstream
composer require laravel/jetstream

# Install with Livewire or Inertia
php artisan jetstream:install livewire
# or
php artisan jetstream:install inertia

npm install && npm run dev
php artisan migrate
```

Jetstream adds:
- Profile management
- Two-factor authentication
- Team management
- API tokens (Sanctum)

---

## Authentication Middleware

### Protecting Routes

```php
// Single route
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('auth');

// Route group
Route::middleware(['auth'])->group(function () {
    Route::resource('posts', PostController::class);
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// In controller constructor
class PostController extends Controller
{
    public function __construct()
    {
        // Protect all methods
        $this->middleware('auth');
        
        // Except specific methods
        $this->middleware('auth')->except(['index', 'show']);
        
        // Only specific methods
        $this->middleware('auth')->only(['create', 'store', 'edit', 'update', 'destroy']);
    }
}
```

### Email Verification

```php
// Protect routes that require verified email
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// In User model (already included)
class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;
}
```

---

## Accessing Authenticated User

```php
// In controllers
$user = auth()->user();
$user = $request->user();
$userId = auth()->id();

// Check if authenticated
if (auth()->check()) {
    // User is logged in
}

if (auth()->guest()) {
    // User is NOT logged in
}

// In routes
Route::get('/profile', function () {
    return auth()->user();
})->middleware('auth');

// User relationships
$posts = auth()->user()->posts;
$post = auth()->user()->posts()->create($data);
```

### In Blade Templates

```blade
@auth
    <p>Welcome, {{ auth()->user()->name }}</p>
    <form method="POST" action="{{ route('logout') }}">
        @csrf
        <button type="submit">Logout</button>
    </form>
@endauth

@guest
    <a href="{{ route('login') }}">Login</a>
    <a href="{{ route('register') }}">Register</a>
@endguest

{{-- Specific guard --}}
@auth('admin')
    <p>Admin panel access</p>
@endauth
```

---

## Manual Authentication

### Login

```php
use Illuminate\Support\Facades\Auth;

// Attempt login
if (Auth::attempt(['email' => $email, 'password' => $password])) {
    // Authentication successful
    return redirect()->intended('dashboard');
}

// With "remember me"
Auth::attempt($credentials, $remember = true);

// Login specific user instance
Auth::login($user);
Auth::loginUsingId(1);

// Login for single request (no session)
Auth::once($credentials);
```

### Logout

```php
// Logout current user
Auth::logout();

// Invalidate session and regenerate token
$request->session()->invalidate();
$request->session()->regenerateToken();

// Complete logout (typical pattern)
public function logout(Request $request)
{
    Auth::logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();
    
    return redirect('/');
}
```

### Guards

```php
// Use different guard
Auth::guard('admin')->attempt($credentials);
Auth::guard('api')->user();

// Check guard
if (Auth::guard('admin')->check()) {
    // Admin is authenticated
}

// In routes
Route::middleware('auth:admin')->group(function () {
    // Admin routes
});
```

---

## Authorization (Policies & Gates)

### Creating Policies

```bash
# Generate policy for model
php artisan make:policy PostPolicy --model=Post

# Generate blank policy
php artisan make:policy AdminPolicy
```

### Policy Example

```php
// app/Policies/PostPolicy.php
namespace App\Policies;

use App\Models\User;
use App\Models\Post;

class PostPolicy
{
    // View any posts
    public function viewAny(User $user)
    {
        return true;
    }
    
    // View single post
    public function view(?User $user, Post $post)
    {
        return $post->published || $user?->id === $post->user_id;
    }
    
    // Create post
    public function create(User $user)
    {
        return $user->email_verified_at !== null;
    }
    
    // Update post
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id;
    }
    
    // Delete post
    public function delete(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }
    
    // Restore soft-deleted post
    public function restore(User $user, Post $post)
    {
        return $user->isAdmin();
    }
}
```

### Using Policies in Controllers

```php
class PostController extends Controller
{
    public function update(Request $request, Post $post)
    {
        // Throws 403 if unauthorized
        $this->authorize('update', $post);
        
        $post->update($request->validated());
        return redirect()->route('posts.show', $post);
    }
    
    public function destroy(Post $post)
    {
        $this->authorize('delete', $post);
        
        $post->delete();
        return redirect()->route('posts.index');
    }
    
    // Check without throwing exception
    public function edit(Post $post)
    {
        if (Gate::denies('update', $post)) {
            abort(403);
        }
        
        return view('posts.edit', compact('post'));
    }
}
```

### Using Policies in Routes

```php
// Middleware
Route::put('/posts/{post}', [PostController::class, 'update'])
    ->middleware('can:update,post');

Route::delete('/posts/{post}', [PostController::class, 'destroy'])
    ->middleware('can:delete,post');

// Resource controller with authorization
Route::resource('posts', PostController::class)
    ->middleware('can:update,post')->only(['edit', 'update']);
```

### Using Policies in Blade

```blade
@can('update', $post)
    <a href="{{ route('posts.edit', $post) }}">Edit</a>
@endcan

@cannot('update', $post)
    <p>You cannot edit this post.</p>
@endcannot

@canany(['update', 'delete'], $post)
    <div class="post-actions">
        @can('update', $post)
            <a href="{{ route('posts.edit', $post) }}">Edit</a>
        @endcan
        
        @can('delete', $post)
            <form method="POST" action="{{ route('posts.destroy', $post) }}">
                @csrf
                @method('DELETE')
                <button type="submit">Delete</button>
            </form>
        @endcan
    </div>
@endcanany
```

---

## Gates (Simple Authorization)

```php
// Define in AuthServiceProvider
use Illuminate\Support\Facades\Gate;

public function boot()
{
    // Simple gate
    Gate::define('update-post', function (User $user, Post $post) {
        return $user->id === $post->user_id;
    });
    
    // Admin gate
    Gate::define('admin', function (User $user) {
        return $user->is_admin;
    });
    
    // Before hook (runs before all gates)
    Gate::before(function (User $user) {
        if ($user->isSuperAdmin()) {
            return true;  // Allow everything
        }
    });
}

// Using gates
if (Gate::allows('update-post', $post)) {
    // User can update post
}

if (Gate::denies('admin')) {
    abort(403);
}

// In controllers
Gate::authorize('update-post', $post);

// In Blade
@can('admin')
    <a href="{{ route('admin.dashboard') }}">Admin Panel</a>
@endcan
```

---

## Password Hashing

```php
use Illuminate\Support\Facades\Hash;

// Hash password
$hashedPassword = Hash::make('password123');

// Verify password
if (Hash::check('password123', $hashedPassword)) {
    // Password matches
}

// Check if needs rehashing
if (Hash::needsRehash($hashedPassword)) {
    $hashedPassword = Hash::make('password123');
}

// In User model (automatic hashing)
protected function casts(): array
{
    return [
        'password' => 'hashed',
    ];
}
```

---

## Remember

1. **Use Breeze for simple auth**, Jetstream for advanced features
2. **Protect routes with `auth` middleware**
3. **Access user with `auth()->user()` or `$request->user()`**
4. **Policies for model authorization**, Gates for simple checks
5. **Use `$this->authorize()` in controllers** for automatic 403 responses
6. **Check permissions in Blade with `@can`**
7. **Never store plain passwords** - Laravel auto-hashes with `password` cast
8. **Email verification with `verified` middleware**
