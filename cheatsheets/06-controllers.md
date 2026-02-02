# Controllers

Complete guide to Laravel controllers, with side-by-side Rails comparisons.

---

## Complete Controller Comparison: Rails vs Laravel

### Rails Controller

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  # Callbacks (run before/after actions)
  before_action :set_post, only: [:show, :edit, :update, :destroy]
  before_action :authenticate_user!, except: [:index, :show]
  before_action :authorize_user!, only: [:edit, :update, :destroy]
  
  # GET /posts
  def index
    @posts = Post.includes(:user)
                 .where(status: 'published')
                 .order(created_at: :desc)
                 .page(params[:page])
  end
  
  # GET /posts/:id
  def show
    # @post set by before_action
    @comments = @post.comments.approved
  end
  
  # GET /posts/new
  def new
    @post = Post.new
  end
  
  # POST /posts
  def create
    @post = current_user.posts.new(post_params)
    
    if @post.save
      redirect_to @post, notice: 'Post created successfully.'
    else
      render :new, status: :unprocessable_entity
    end
  end
  
  # GET /posts/:id/edit
  def edit
    # @post set by before_action
  end
  
  # PATCH/PUT /posts/:id
  def update
    if @post.update(post_params)
      redirect_to @post, notice: 'Post updated successfully.'
    else
      render :edit, status: :unprocessable_entity
    end
  end
  
  # DELETE /posts/:id
  def destroy
    @post.destroy
    redirect_to posts_url, notice: 'Post deleted successfully.'
  end
  
  private
  
  def set_post
    @post = Post.find(params[:id])
  end
  
  def authorize_user!
    unless @post.user == current_user || current_user.admin?
      redirect_to root_path, alert: 'Not authorized'
    end
  end
  
  def post_params
    params.require(:post).permit(:title, :body, :status)
  end
end
```

### Laravel Controller

```php
// app/Http/Controllers/PostController.php
namespace App\Http\Controllers;

use App\Models\Post;
use App\Http\Requests\StorePostRequest;   // Form Request for validation
use App\Http\Requests\UpdatePostRequest;  // Form Request for validation
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Constructor - middleware applied to all or specific methods
     */
    public function __construct()
    {
        // Apply auth middleware to all except index and show
        $this->middleware('auth')->except(['index', 'show']);
        
        // Apply specific middleware to certain methods
        $this->middleware('verified')->only(['create', 'store']);
    }
    
    /**
     * Display a listing of posts
     * GET /posts
     */
    public function index()
    {
        // Eager load relationships, filter, order, paginate
        $posts = Post::with('user')  // Eager load to prevent N+1
                    ->where('status', 'published')
                    ->orderBy('created_at', 'desc')
                    ->paginate(15);
        
        // Return view with data
        // compact('posts') creates: ['posts' => $posts]
        return view('posts.index', compact('posts'));
    }
    
    /**
     * Display a single post
     * GET /posts/{post}
     * 
     * Route Model Binding: Laravel automatically injects Post model
     */
    public function show(Post $post)
    {
        // $post is already fetched! No need to do Post::findOrFail()
        
        // Load comments separately (could also eager load in route)
        $comments = $post->comments()->approved()->get();
        
        return view('posts.show', compact('post', 'comments'));
    }
    
    /**
     * Show form for creating new post
     * GET /posts/create
     */
    public function create()
    {
        // Just return the form view
        return view('posts.create');
    }
    
    /**
     * Store a newly created post
     * POST /posts
     * 
     * Type-hinting StorePostRequest automatically validates
     */
    public function store(StorePostRequest $request)
    {
        // Validation happens automatically before this code runs
        // If validation fails, user is redirected back with errors
        
        // Create post for authenticated user
        $post = auth()->user()->posts()->create($request->validated());
        // Or: $post = $request->user()->posts()->create($request->validated());
        
        // Redirect to show page with flash message
        return redirect()
            ->route('posts.show', $post)  // Named route with parameter
            ->with('success', 'Post created successfully.');
    }
    
    /**
     * Show form for editing post
     * GET /posts/{post}/edit
     */
    public function edit(Post $post)
    {
        // Check authorization
        $this->authorize('update', $post);
        
        return view('posts.edit', compact('post'));
    }
    
    /**
     * Update the specified post
     * PUT/PATCH /posts/{post}
     */
    public function update(UpdatePostRequest $request, Post $post)
    {
        // Check authorization
        $this->authorize('update', $post);
        
        // Update with validated data
        $post->update($request->validated());
        
        return redirect()
            ->route('posts.show', $post)
            ->with('success', 'Post updated successfully.');
    }
    
    /**
     * Remove the specified post
     * DELETE /posts/{post}
     */
    public function destroy(Post $post)
    {
        // Check authorization
        $this->authorize('delete', $post);
        
        // Delete the post
        $post->delete();
        
        return redirect()
            ->route('posts.index')
            ->with('success', 'Post deleted successfully.');
    }
}
```

---

## Key Differences Explained

### 1. Route Model Binding vs Manual Fetching

**Rails:**
```ruby
# Must manually fetch the record
def show
  @post = Post.find(params[:id])  # Can raise RecordNotFound
end
```

**Laravel:**
```php
// Automatic model injection (Route Model Binding)
public function show(Post $post)
{
    // $post is already fetched by Laravel!
    // Laravel does: Post::findOrFail($id) automatically
}

// Manual fetching (if not using binding)
public function show($id)
{
    $post = Post::findOrFail($id);  // Throws 404 if not found
    // or
    $post = Post::find($id);  // Returns null if not found
}
```

### 2. Validation - Strong Params vs Form Requests

**Rails:**
```ruby
# In controller
private

def post_params
  # Strong parameters - whitelist allowed fields
  params.require(:post).permit(:title, :body, :status)
end

def create
  @post = Post.new(post_params)
  
  # Validation in model
  if @post.save
    redirect_to @post
  else
    render :new
  end
end
```

**Laravel:**
```php
// Option 1: Form Request (RECOMMENDED - cleaner)
// php artisan make:request StorePostRequest

// app/Http/Requests/StorePostRequest.php
class StorePostRequest extends FormRequest
{
    public function authorize()
    {
        return true;  // or check permissions
    }
    
    public function rules()
    {
        return [
            'title' => 'required|string|min:5|max:255',
            'body' => 'required|string',
            'status' => 'required|in:draft,published',
        ];
    }
}

// In controller
public function store(StorePostRequest $request)
{
    // Validation happens automatically!
    // If fails, user redirected back with errors
    
    $post = Post::create($request->validated());
    return redirect()->route('posts.show', $post);
}

// Option 2: Inline validation (simpler, less reusable)
public function store(Request $request)
{
    $validated = $request->validate([
        'title' => 'required|string|max:255',
        'body' => 'required|string',
    ]);
    
    $post = Post::create($validated);
    return redirect()->route('posts.show', $post);
}
```

### 3. Instance Variables vs Local Variables

**Rails:**
```ruby
# Instance variables (@) are automatically available in views
def index
  @posts = Post.all  # Available in view
  @user = current_user  # Available in view
end
```

**Laravel:**
```php
// Local variables ($) must be explicitly passed to views
public function index()
{
    $posts = Post::all();  // NOT automatically available in view
    $user = auth()->user();
    
    // Must pass to view explicitly
    return view('posts.index', compact('posts', 'user'));
    // Or: return view('posts.index', ['posts' => $posts, 'user' => $user]);
}
```

### 4. Flash Messages

**Rails:**
```ruby
redirect_to @post, notice: 'Created!'
redirect_to @post, alert: 'Error!'
flash[:custom] = 'Message'
```

**Laravel:**
```php
return redirect()->route('posts.show', $post)
    ->with('success', 'Created!');
    
return redirect()->back()
    ->with('error', 'Error!');
    
session()->flash('custom', 'Message');
```

---

## Basic Controller

```php
namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index()
    {
        $posts = Post::all();
        return view('posts.index', compact('posts'));
    }
    
    public function show(Post $post)  // Route Model Binding
    {
        return view('posts.show', compact('post'));
    }
}
```

## Resource Controller

```bash
# Generate resource controller
php artisan make:controller PostController --resource
```

```php
class PostController extends Controller
{
    public function index()    // GET /posts
    public function create()   // GET /posts/create
    public function store()    // POST /posts
    public function show()     // GET /posts/{post}
    public function edit()     // GET /posts/{post}/edit
    public function update()   // PUT /posts/{post}
    public function destroy()  // DELETE /posts/{post}
}
```

## Route Model Binding

```php
// Laravel auto-fetches the model
public function show(Post $post)
{
    // No need for: $post = Post::findOrFail($id)
    // $post is already loaded!
    return view('posts.show', compact('post'));
}

public function update(Request $request, Post $post)
{
    $post->update($request->validated());
    return redirect()->route('posts.show', $post);
}
```

## Middleware

```php
class PostController extends Controller
{
    public function __construct()
    {
        // Apply to all methods
        $this->middleware('auth');
        
        // Except certain methods
        $this->middleware('auth')->except(['index', 'show']);
        
        // Only certain methods
        $this->middleware('auth')->only(['create', 'store', 'edit', 'update']);
    }
}
```

## Returning Responses

```php
// View
return view('posts.index', compact('posts'));

// View with array
return view('posts.index', ['posts' => $posts]);

// JSON
return response()->json($posts);

// Redirect
return redirect()->route('posts.index');
return redirect()->back();
return redirect('/posts');

// Redirect with flash message
return redirect()
    ->route('posts.index')
    ->with('success', 'Post created!');

// Redirect with input
return redirect()
    ->back()
    ->withInput();
```

## Request Data

```php
public function store(Request $request)
{
    // Get single input
    $title = $request->input('title');
    $title = $request->title;  // Magic property
    
    // Get with default
    $status = $request->input('status', 'draft');
    
    // Get all input
    $data = $request->all();
    
    // Get specific fields
    $data = $request->only(['title', 'body']);
    
    // Get except certain fields
    $data = $request->except(['_token', '_method']);
    
    // Check if has input
    if ($request->has('title')) {
        // ...
    }
    
    // Get validated data (from Form Request)
    $validated = $request->validated();
}
```

## Form Requests

```bash
# Generate Form Request
php artisan make:request StorePostRequest
```

```php
// app/Http/Requests/StorePostRequest.php
class StorePostRequest extends FormRequest
{
    public function authorize()
    {
        return true;  // or check permissions
    }
    
    public function rules()
    {
        return [
            'title' => 'required|string|min:5|max:255',
            'body' => 'required|string',
            'status' => 'required|in:draft,published',
        ];
    }
}

// In controller
public function store(StorePostRequest $request)
{
    // Validation happens automatically
    // If fails, redirects back with errors
    
    $post = Post::create($request->validated());
    return redirect()->route('posts.show', $post);
}
```

## Helper Functions

```php
// compact() - creates array from variable names
$posts = Post::all();
$user = auth()->user();
return view('posts.index', compact('posts', 'user'));
// Same as: ['posts' => $posts, 'user' => $user]

// auth() - get current user
$user = auth()->user();
$id = auth()->id();
auth()->check();  // Is authenticated?

// request() - get current request
$name = request('name');
$user = request()->user();

// session() - work with session
session(['key' => 'value']);
$value = session('key');
session()->flash('success', 'Done!');

// redirect() - create redirect response
return redirect()->route('posts.index');
return redirect()->back();

// response() - create response
return response()->json($data);
return response()->download($path);
```

## Current User

```php
// Get current user
$user = auth()->user();
$user = $request->user();

// Create related models
$post = auth()->user()->posts()->create($data);
$post = $request->user()->posts()->create($data);

// Check authentication
if (auth()->check()) {
    // User is authenticated
}

if (auth()->guest()) {
    // User is not authenticated
}
```

## Authorization in Controllers

### Rails Authorization

**Rails (with Pundit):**
```ruby
class PostsController < ApplicationController
  before_action :set_post, only: [:edit, :update, :destroy]
  
  def update
    authorize @post  # Uses PostPolicy
    
    if @post.update(post_params)
      redirect_to @post, notice: 'Updated!'
    else
      render :edit
    end
  end
end

# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def update?
    user == record.user || user.admin?
  end
end
```

### Laravel Authorization

```php
class PostController extends Controller
{
    public function update(Request $request, Post $post)
    {
        // Method 1: authorize() method (throws 403 if fails)
        $this->authorize('update', $post);  // Uses PostPolicy
        
        // Method 2: Gate facade
        if (Gate::denies('update', $post)) {
            abort(403, 'Unauthorized action.');
        }
        
        // Method 3: User model method
        if ($request->user()->cannot('update', $post)) {
            abort(403);
        }
        
        $post->update($request->validated());
        return redirect()->route('posts.show', $post);
    }
}

// app/Policies/PostPolicy.php
namespace App\Policies;

use App\Models\User;
use App\Models\Post;

class PostPolicy
{
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id || $user->isAdmin();
    }
}
```

---

## API Controllers

### Rails API Controller

```ruby
class Api::PostsController < ApplicationController
  def index
    @posts = Post.all
    render json: @posts
  end
  
  def create
    @post = Post.new(post_params)
    
    if @post.save
      render json: @post, status: :created
    else
      render json: { errors: @post.errors }, status: :unprocessable_entity
    end
  end
end
```

### Laravel API Controller

```bash
# Generate API Resource Controller
php artisan make:controller Api/PostController --api
# Creates: index, store, show, update, destroy (no create/edit)
```

```php
namespace App\Http\Controllers\Api;

use App\Models\Post;
use App\Http\Requests\StorePostRequest;
use App\Http\Resources\PostResource;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Display a listing of posts
     * GET /api/posts
     */
    public function index()
    {
        $posts = Post::with('user')->paginate(20);
        
        // Option 1: Return raw collection
        return response()->json($posts);
        
        // Option 2: Use API Resource (RECOMMENDED)
        return PostResource::collection($posts);
    }
    
    /**
     * Store a new post
     * POST /api/posts
     */
    public function store(StorePostRequest $request)
    {
        $post = auth()->user()->posts()->create($request->validated());
        
        // Return with 201 status
        return new PostResource($post);
        // Or: return response()->json($post, 201);
    }
    
    /**
     * Display single post
     * GET /api/posts/{post}
     */
    public function show(Post $post)
    {
        return new PostResource($post);
    }
    
    /**
     * Update post
     * PUT/PATCH /api/posts/{post}
     */
    public function update(Request $request, Post $post)
    {
        $this->authorize('update', $post);
        
        $post->update($request->validated());
        
        return new PostResource($post);
    }
    
    /**
     * Delete post
     * DELETE /api/posts/{post}
     */
    public function destroy(Post $post)
    {
        $this->authorize('delete', $post);
        
        $post->delete();
        
        return response()->json(null, 204);  // 204 No Content
    }
}
```

### API Resources (Transform Data)

```bash
# Generate API Resource
php artisan make:resource PostResource
```

```php
// app/Http/Resources/PostResource.php
namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    /**
     * Transform post into API response
     */
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'slug' => $this->slug,
            'excerpt' => $this->excerpt,
            'body' => $this->when($request->user(), $this->body),  // Conditional
            'status' => $this->status,
            'published_at' => $this->published_at?->toIso8601String(),
            'author' => [
                'id' => $this->user->id,
                'name' => $this->user->name,
            ],
            'comments_count' => $this->comments_count,
            'created_at' => $this->created_at->toIso8601String(),
            'updated_at' => $this->updated_at->toIso8601String(),
        ];
    }
}
```

---

## Advanced Patterns

### Single Action Controllers (Invokable)

**Generate invokable controller:**
```bash
php artisan make:controller ExportPostsController --invokable
```

```php
// For routes with single action
namespace App\Http\Controllers;

use App\Models\Post;

class ExportPostsController extends Controller
{
    /**
     * Handle the incoming request.
     */
    public function __invoke()
    {
        $posts = Post::all();
        
        // Export logic here
        return response()->download($path);
    }
}
```

```php
// routes/web.php
Route::get('/export/posts', ExportPostsController::class)
    ->name('posts.export');
```

### Nested Resources

**Rails:**
```ruby
# config/routes.rb
resources :posts do
  resources :comments
end

# app/controllers/comments_controller.rb
class CommentsController < ApplicationController
  def create
    @post = Post.find(params[:post_id])
    @comment = @post.comments.create(comment_params)
    redirect_to @post
  end
end
```

**Laravel:**
```php
// routes/web.php
Route::resource('posts.comments', CommentController::class)
    ->only(['store', 'destroy']);

// app/Http/Controllers/CommentController.php
class CommentController extends Controller
{
    public function store(Request $request, Post $post)
    {
        $comment = $post->comments()->create([
            'user_id' => auth()->id(),
            'body' => $request->body,
        ]);
        
        return redirect()->route('posts.show', $post);
    }
    
    public function destroy(Post $post, Comment $comment)
    {
        // Ensure comment belongs to post
        if ($comment->post_id !== $post->id) {
            abort(404);
        }
        
        $this->authorize('delete', $comment);
        $comment->delete();
        
        return redirect()->route('posts.show', $post);
    }
}
```

### Dependency Injection

**Laravel automatically injects dependencies:**

```php
use App\Services\PostService;
use App\Repositories\PostRepository;
use Illuminate\Http\Request;

class PostController extends Controller
{
    protected $postService;
    
    // Dependencies injected automatically
    public function __construct(PostService $postService)
    {
        $this->postService = $postService;
        $this->middleware('auth')->except(['index', 'show']);
    }
    
    // Method injection also works
    public function index(Request $request, PostRepository $repository)
    {
        $posts = $repository->getPublished($request->query('page', 1));
        
        return view('posts.index', compact('posts'));
    }
}
```

---

## Common Response Types

### Rails Responses

```ruby
# View
render :index

# JSON
render json: @posts

# Status codes
render :new, status: :unprocessable_entity
render json: @post, status: :created

# Download
send_file @path

# Redirects
redirect_to @post
redirect_to posts_path, notice: 'Created!'
redirect_back fallback_location: root_path
```

### Laravel Responses

```php
// View
return view('posts.index', compact('posts'));

// JSON
return response()->json($posts);
return response()->json(['error' => 'Not found'], 404);

// Download
return response()->download($pathToFile);
return response()->download($pathToFile, 'custom-name.pdf');

// File (display in browser)
return response()->file($pathToFile);

// Stream
return response()->streamDownload(function () {
    echo file_get_contents($path);
}, 'file.pdf');

// Redirects
return redirect()->route('posts.show', $post);
return redirect()->route('posts.index')->with('success', 'Created!');
return redirect()->back();
return redirect()->back()->withInput();  // Preserve form input
return redirect()->away('https://external-site.com');  // External

// Abort (throw HTTP exception)
abort(404);
abort(403, 'Unauthorized action.');
abort_if(!$user->isAdmin(), 403);
abort_unless($user->isAdmin(), 403);
```

---

## Remember

1. **Route Model Binding auto-fetches models** - type-hint models in methods
2. **`compact('var')` creates array** - `['var' => $var]`
3. **Use Form Requests for validation** - keeps controllers clean
4. **Apply middleware in constructor** - `$this->middleware('auth')`
5. **Use `->with()` for flash messages** - `redirect()->with('success', 'Done!')`
6. **`auth()->user()` gets current user** - or `$request->user()`
7. **`$this->authorize()` checks policies** - throws 403 if fails
8. **Variables must be passed to views** - not automatic like Rails instance variables
9. **Type-hint dependencies in constructor** - Laravel auto-injects them
10. **API Resources transform data** - better than raw JSON responses
11. **Use API controllers for APIs** - `--api` flag excludes create/edit
12. **`response()->json()` for JSON** - manually set status codes
13. **Invokable controllers for single actions** - cleaner route definitions
14. **Scoped bindings for nested resources** - ensures child belongs to parent
