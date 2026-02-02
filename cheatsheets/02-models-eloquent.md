# Models & Eloquent ORM

Quick reference for Laravel's Eloquent ORM, with side-by-side Rails comparisons.

---

## Complete Model Comparison: Rails vs Laravel

### Rails Model (ActiveRecord)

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
  validates :status, inclusion: { in: %w[draft published] }
  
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
end
```

### Laravel Model (Eloquent)

```php
// app/Models/Post.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Support\Str;

class Post extends Model
{
    use HasFactory;   // Enables factory() for testing
    use SoftDeletes;  // Enables soft deletes (deleted_at)
    
    // MASS ASSIGNMENT PROTECTION (Required!)
    // Whitelist: ONLY these fields can be mass-assigned
    protected $fillable = ['title', 'body', 'status', 'user_id'];
    
    // Or blacklist: All EXCEPT these
    // protected $guarded = ['id', 'created_at', 'updated_at'];
    
    // ATTRIBUTE CASTING
    // Automatically converts database values to PHP types
    protected $casts = [
        'published_at' => 'datetime',  // String → Carbon datetime
        'is_featured' => 'boolean',     // 1/0 → true/false
        'metadata' => 'array',          // JSON → array
    ];
    
    // RELATIONSHIPS
    public function user()
    {
        // belongs_to in Rails
        return $this->belongsTo(User::class);
    }
    
    public function comments()
    {
        // has_many in Rails
        return $this->hasMany(Comment::class);
    }
    
    public function tags()
    {
        // has_many :through in Rails
        return $this->belongsToMany(Tag::class);
    }
    
    // QUERY SCOPES
    public function scopePublished($query)
    {
        // Usage: Post::published()->get()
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
        return $query->where('user_id', $author->id);
    }
    
    // MODEL EVENTS (Callbacks)
    protected static function boot()
    {
        parent::boot();
        
        static::creating(function ($post) {
            // before_save in Rails
            $post->slug = Str::slug($post->title);
        });
        
        static::created(function ($post) {
            // after_create in Rails
            // Notify subscribers
        });
    }
    
    // CUSTOM METHODS
    public function isPublished()
    {
        // Usage: $post->isPublished()
        return $this->status === 'published';
    }
}
```

---

## Basic CRUD Operations

### Fetching Records

#### Rails
```ruby
# All records
posts = Post.all

# Find by ID
post = Post.find(1)           # Raises error if not found
post = Post.find_by(id: 1)    # Returns nil if not found

# First/Last
post = Post.first
post = Post.last

# Where conditions
posts = Post.where(status: 'published')
posts = Post.where('views > ?', 1000)
```

#### Laravel
```php
// All records - MUST use ->get()!
$posts = Post::all();
$posts = Post::get();

// Find by ID
$post = Post::find(1);           // Returns null if not found
$post = Post::findOrFail(1);     // Throws 404 if not found

// First/Last
$post = Post::first();
$post = Post::latest()->first(); // Most recent

// Where conditions - MUST use ->get()!
$posts = Post::where('status', 'published')->get();
$posts = Post::where('views', '>', 1000)->get();

// CRITICAL: Without ->get(), you only have a query builder!
$query = Post::where('status', 'published');  // NOT executed yet
$posts = $query->get();  // NOW it executes
```

### Creating Records

#### Rails
```ruby
# Method 1: new + save
post = Post.new(title: 'Hello', body: 'World')
post.save

# Method 2: create (save immediately)
post = Post.create(title: 'Hello', body: 'World')

# Method 3: build from association
post = current_user.posts.create(title: 'Hello')
```

#### Laravel
```php
// Method 1: new + save
$post = new Post;
$post->title = 'Hello';
$post->body = 'World';
$post->save();

// Method 2: create (requires $fillable)
$post = Post::create([
    'title' => 'Hello',
    'body' => 'World',
]);

// Method 3: build from relationship
$post = auth()->user()->posts()->create([
    'title' => 'Hello',
    'body' => 'World',
]);

// firstOrCreate - find or create
$post = Post::firstOrCreate(
    ['slug' => 'hello-world'],          // Search criteria
    ['title' => 'Hello', 'body' => '...'] // Additional attributes if creating
);
```

### Updating Records

#### Rails
```ruby
# Method 1: update attribute then save
post = Post.find(1)
post.title = 'Updated'
post.save

# Method 2: update (save immediately)
post.update(title: 'Updated', body: 'New content')

# Method 3: update_attribute (skip validations)
post.update_attribute(:title, 'Updated')
```

#### Laravel
```php
// Method 1: set attributes then save
$post = Post::find(1);
$post->title = 'Updated';
$post->save();

// Method 2: update (requires $fillable)
$post->update([
    'title' => 'Updated',
    'body' => 'New content',
]);

// Method 3: Mass update
Post::where('status', 'draft')
    ->update(['status' => 'published']);

// updateOrCreate - update if exists, create if not
$post = Post::updateOrCreate(
    ['slug' => 'hello'],         // Search criteria
    ['title' => 'Hello World']   // Attributes to update/create
);
```

### Deleting Records

#### Rails
```ruby
# Delete single record
post = Post.find(1)
post.destroy

# Delete without callbacks
post.delete

# Delete multiple
Post.where(status: 'draft').destroy_all
```

#### Laravel
```php
// Delete single record
$post = Post::find(1);
$post->delete();

// Delete by ID
Post::destroy(1);
Post::destroy([1, 2, 3]);  // Multiple IDs

// Delete without events
$post->forceDelete();  // If using soft deletes

// Delete multiple
Post::where('status', 'draft')->delete();
```

---

## Query Building

### Rails
```ruby
# Chaining conditions
posts = Post
  .where(status: 'published')
  .where('views > ?', 100)
  .order(created_at: :desc)
  .limit(10)

# Select specific columns
posts = Post.select(:id, :title)

# Joins
posts = Post.joins(:user).where(users: { active: true })

# Count
count = Post.where(status: 'published').count
```

### Laravel
```php
// Chaining conditions - MUST end with ->get()!
$posts = Post::where('status', 'published')
    ->where('views', '>', 100)
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();  // Don't forget this!

// Select specific columns
$posts = Post::select('id', 'title')->get();
$posts = Post::select(['id', 'title'])->get();

// Joins
$posts = Post::join('users', 'posts.user_id', '=', 'users.id')
    ->where('users.active', true)
    ->get();

// Count (no ->get() needed for aggregates!)
$count = Post::where('status', 'published')->count();
$max = Post::max('views');
$avg = Post::avg('views');
```

---

## Relationships

### One-to-Many

#### Rails
```ruby
# In models
class User < ApplicationRecord
  has_many :posts
end

class Post < ApplicationRecord
  belongs_to :user
end

# Usage
user.posts              # Get all posts
user.posts.create(...)  # Create post for user
post.user               # Get post's user
```

#### Laravel
```php
// In models
class User extends Model {
    public function posts() {
        return $this->hasMany(Post::class);
    }
}

class Post extends Model {
    public function user() {
        return $this->belongsTo(User::class);
    }
}

// Usage
$user->posts  // Property: executes query, returns collection
$user->posts()->where(...)->get()  // Method: query builder
$user->posts()->create([...])  // Create post for user
$post->user  // Get post's user
```

### Many-to-Many

#### Rails
```ruby
# Models
class Post < ApplicationRecord
  has_many :post_tags
  has_many :tags, through: :post_tags
end

class Tag < ApplicationRecord
  has_many :post_tags
  has_many :posts, through: :post_tags
end

# Usage
post.tags
post.tags << Tag.find(1)
```

#### Laravel
```php
// Models
class Post extends Model {
    public function tags() {
        return $this->belongsToMany(Tag::class);
    }
}

class Tag extends Model {
    public function posts() {
        return $this->belongsToMany(Post::class);
    }
}

// Usage
$post->tags
$post->tags()->attach(1);      // Add tag
$post->tags()->detach(1);      // Remove tag
$post->tags()->sync([1, 2]);   // Replace all tags
```

---

## Mass Assignment Protection

**Rails:**
```ruby
# In controller
def post_params
  params.require(:post).permit(:title, :body)
end
```

**Laravel:**
```php
// In model (REQUIRED or you'll get MassAssignmentException!)
class Post extends Model {
    // Option 1: Whitelist (recommended)
    protected $fillable = ['title', 'body'];
    
    // Option 2: Blacklist
    protected $guarded = ['id', 'is_admin'];
}

// Then in controller
$post = Post::create($request->only(['title', 'body']));
```

---

## Remember

1. **ALWAYS use `->get()` to execute queries** (except aggregates like `count()`, `max()`)
2. **Define `$fillable` in every model** for mass assignment
3. **Relationships: `->property` executes, `->method()` returns query builder**
4. **`Post::all()` = all records**, `Post::get()` = execute current query
5. **`find()` returns null**, `findOrFail()` throws 404
6. **`Post::` = static (class) method**, `$post->` = instance method
7. **Scopes: `scopeName()` in model, `Model::name()` in queries**
