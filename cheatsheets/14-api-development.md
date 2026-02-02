# API Development

Quick reference for building APIs, comparing Rails API mode with Laravel API development.

---

## Complete Comparison: Rails vs Laravel API

### Rails API Mode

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

# config/routes.rb
namespace :api do
  namespace :v1 do
    resources :posts
  end
end
```

### Laravel API

```php
// Routes in routes/api.php (automatically prefixed with /api)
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
```

---

## Quick Reference: Rails → Laravel

| Feature | Rails | Laravel |
|---------|-------|---------|
| **New API Project** | `rails new myapi --api` | Regular Laravel (use `routes/api.php`) |
| **API Routes** | `namespace :api { resources :posts }` | `Route::apiResource('posts', PostController)` |
| **Route File** | `config/routes.rb` | `routes/api.php` |
| **URL Prefix** | Manual (`/api/v1`) | Auto (`/api`, configurable) |
| **Controller** | `Api::V1::PostsController` | `app/Http/Controllers/Api/PostController` |
| **Serializer** | ActiveModel::Serializers or Jbuilder | API Resources |
| **Authentication** | Devise Token Auth | Sanctum / Passport |
| **Rate Limiting** | rack-attack gem | Built-in throttle middleware |
| **CORS** | rack-cors gem | Built-in CORS support |

---

## API Resources (Serializers)

### Rails (ActiveModel::Serializers)

```ruby
# Gemfile
gem 'active_model_serializers'

# app/serializers/post_serializer.rb
class PostSerializer < ActiveModel::Serializer
  attributes :id, :title, :body, :created_at
  
  belongs_to :user
  has_many :comments
  
  def created_at
    object.created_at.strftime('%Y-%m-%d')
  end
end

# Usage (automatic)
render json: @post  # Uses PostSerializer
render json: @posts  # Uses PostSerializer for each
```

### Rails (Jbuilder - Default)

```ruby
# app/views/api/v1/posts/index.json.jbuilder
json.array! @posts do |post|
  json.id post.id
  json.title post.title
  json.body post.body
  json.created_at post.created_at
  
  json.user do
    json.id post.user.id
    json.name post.user.name
  end
  
  json.comments post.comments do |comment|
    json.id comment.id
    json.body comment.body
  end
end
```

### Laravel (API Resources)

```php
// Generate resource
php artisan make:resource PostResource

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
            'created_at' => $this->created_at->format('Y-m-d'),
            'user' => new UserResource($this->whenLoaded('user')),
            'comments' => CommentResource::collection($this->whenLoaded('comments')),
        ];
    }
}

// Usage in controller
return new PostResource($post);
return PostResource::collection($posts);
```

---

## API Authentication

### Rails (Devise Token Auth)

```ruby
# Gemfile
gem 'devise_token_auth'

# Install
rails generate devise_token_auth:install User auth

# config/routes.rb
mount_devise_token_auth_for 'User', at: 'auth'

namespace :api do
  namespace :v1 do
    resources :posts, only: [:index, :show]
    
    authenticate :user do
      resources :posts, only: [:create, :update, :destroy]
    end
  end
end

# Headers required:
# access-token
# client
# uid
```

### Laravel (Sanctum - Recommended)

```bash
# Install
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

```php
// app/Models/User.php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}

// routes/api.php
Route::post('/login', [AuthController::class, 'login']);

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);
});

// app/Http/Controllers/AuthController.php
public function login(Request $request)
{
    $credentials = $request->validate([
        'email' => 'required|email',
        'password' => 'required',
    ]);
    
    if (!Auth::attempt($credentials)) {
        return response()->json(['message' => 'Invalid credentials'], 401);
    }
    
    $user = Auth::user();
    $token = $user->createToken('api-token')->plainTextToken;
    
    return response()->json([
        'user' => $user,
        'token' => $token,
    ]);
}

// Client usage:
// Authorization: Bearer {token}
```

### Laravel (Passport - OAuth2)

```bash
# Install
composer require laravel/passport
php artisan migrate
php artisan passport:install
```

```php
// config/auth.php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],

// routes/api.php
Route::middleware('auth:api')->group(function () {
    Route::apiResource('posts', PostController::class);
});
```

---

## Validation

### Rails

```ruby
class PostsController < ApplicationController
  def create
    @post = Post.new(post_params)
    
    if @post.save
      render json: @post, status: :created
    else
      render json: { errors: @post.errors.full_messages }, 
             status: :unprocessable_entity
    end
  end
  
  private
  
  def post_params
    params.require(:post).permit(:title, :body)
  end
end
```

### Laravel (Form Requests)

```bash
# Generate request
php artisan make:request StorePostRequest
```

```php
// app/Http/Requests/StorePostRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StorePostRequest extends FormRequest
{
    public function authorize()
    {
        return true;  // Or add authorization logic
    }
    
    public function rules()
    {
        return [
            'title' => 'required|string|min:5|max:255',
            'body' => 'required|string|min:10',
        ];
    }
    
    public function messages()
    {
        return [
            'title.required' => 'Post title is required',
            'title.min' => 'Title must be at least 5 characters',
        ];
    }
}

// Controller (automatic validation)
public function store(StorePostRequest $request)
{
    $post = Post::create($request->validated());
    return new PostResource($post);
}

// Validation errors automatically return 422 with JSON errors
```

---

## Pagination

### Rails

```ruby
# Gemfile
gem 'kaminari'  # or 'will_paginate'

# Controller
def index
  @posts = Post.page(params[:page]).per(20)
  render json: @posts, meta: pagination_meta(@posts)
end

private

def pagination_meta(collection)
  {
    current_page: collection.current_page,
    total_pages: collection.total_pages,
    total_count: collection.total_count
  }
end
```

### Laravel

```php
// Controller
public function index()
{
    $posts = Post::paginate(20);
    return PostResource::collection($posts);
}

// Response automatically includes:
// {
//   "data": [...],
//   "links": {...},
//   "meta": {
//     "current_page": 1,
//     "total": 100,
//     "per_page": 20,
//     ...
//   }
// }

// Custom pagination
$posts = Post::paginate(20, ['id', 'title']);
$posts = Post::simplePaginate(20);  // Lighter, no total count
```

---

## Rate Limiting

### Rails (rack-attack)

```ruby
# Gemfile
gem 'rack-attack'

# config/application.rb
config.middleware.use Rack::Attack

# config/initializers/rack_attack.rb
Rack::Attack.throttle('api/ip', limit: 60, period: 1.minute) do |req|
  req.ip if req.path.start_with?('/api')
end
```

### Laravel (Built-in)

```php
// routes/api.php
Route::middleware('throttle:60,1')->group(function () {
    Route::apiResource('posts', PostController::class);
});

// Or in controller
public function __construct()
{
    $this->middleware('throttle:60,1');
}

// Custom rate limiter (app/Providers/RouteServiceProvider.php)
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});
```

---

## CORS (Cross-Origin Resource Sharing)

### Rails (rack-cors)

```ruby
# Gemfile
gem 'rack-cors'

# config/initializers/cors.rb
Rails.application.config.middleware.insert_before 0, Rack::Cors do
  allow do
    origins '*'
    resource '*',
      headers: :any,
      methods: [:get, :post, :put, :patch, :delete, :options, :head]
  end
end
```

### Laravel (Built-in)

```php
// config/cors.php (already configured)
return [
    'paths' => ['api/*'],
    'allowed_methods' => ['*'],
    'allowed_origins' => ['*'],
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => 0,
    'supports_credentials' => false,
];

// Or in .env
SANCTUM_STATEFUL_DOMAINS=localhost:3000,myapp.com
```

---

## Error Handling

### Rails

```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::API
  rescue_from ActiveRecord::RecordNotFound, with: :not_found
  rescue_from ActiveRecord::RecordInvalid, with: :unprocessable_entity
  
  private
  
  def not_found(exception)
    render json: { error: exception.message }, status: :not_found
  end
  
  def unprocessable_entity(exception)
    render json: { errors: exception.record.errors }, status: :unprocessable_entity
  end
end
```

### Laravel

```php
// app/Exceptions/Handler.php
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Validation\ValidationException;

public function register()
{
    $this->renderable(function (ModelNotFoundException $e, $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Resource not found'
            ], 404);
        }
    });
    
    $this->renderable(function (ValidationException $e, $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Validation failed',
                'errors' => $e->errors()
            ], 422);
        }
    });
}
```

---

## Testing APIs

### Rails (RSpec)

```ruby
RSpec.describe 'Posts API', type: :request do
  describe 'GET /api/v1/posts' do
    it 'returns all posts' do
      create_list(:post, 3)
      
      get '/api/v1/posts'
      
      expect(response).to have_http_status(:ok)
      expect(JSON.parse(response.body).size).to eq(3)
    end
  end
  
  describe 'POST /api/v1/posts' do
    it 'creates a new post' do
      post_params = { post: { title: 'Test', body: 'Content' } }
      
      post '/api/v1/posts', params: post_params
      
      expect(response).to have_http_status(:created)
      expect(Post.count).to eq(1)
    end
  end
end
```

### Laravel (PHPUnit)

```php
public function test_returns_all_posts()
{
    Post::factory()->count(3)->create();
    
    $response = $this->getJson('/api/v1/posts');
    
    $response->assertStatus(200)
             ->assertJsonCount(3, 'data');
}

public function test_creates_new_post()
{
    $data = [
        'title' => 'Test Post',
        'body' => 'Test content',
    ];
    
    $response = $this->postJson('/api/v1/posts', $data);
    
    $response->assertStatus(201)
             ->assertJsonPath('data.title', 'Test Post');
    
    $this->assertDatabaseHas('posts', ['title' => 'Test Post']);
}
```

---

## Remember

1. **Rails `--api`** creates API-only app, Laravel uses `routes/api.php`
2. **API Resources** (Laravel) = Serializers (Rails)
3. **Sanctum** (Laravel) for simple token auth = Devise Token Auth (Rails)
4. **Passport** (Laravel) for OAuth2 = Doorkeeper (Rails)
5. **`apiResource`** creates routes without `create`/`edit` (no forms)
6. **Both frameworks** auto-return JSON for API routes
7. **Rate limiting** built into Laravel, requires gem in Rails
8. **CORS** built into Laravel, requires gem in Rails
9. **Form Requests** (Laravel) = Strong Parameters (Rails)
10. **Test with `getJson`/`postJson`** in Laravel, `get`/`post` in Rails
