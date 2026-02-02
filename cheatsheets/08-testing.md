# Testing

Quick reference for Laravel testing, with side-by-side Rails comparisons.

---

## Running Tests: Rails vs Laravel

### Rails (RSpec/Minitest)

```bash
# RSpec
rspec                        # All tests
rspec spec/models            # Specific directory
rspec spec/models/post_spec.rb  # Specific file
rspec spec/models/post_spec.rb:10  # Specific line

# Minitest
rails test                   # All tests
rails test test/models       # Specific directory
rails test test/models/post_test.rb  # Specific file
```

### Laravel (PHPUnit/Pest)

```bash
php artisan test                    # All tests
php artisan test --filter PostTest  # Specific test class
php artisan test --filter test_user_can_create_post  # Specific test
php artisan test tests/Feature      # Specific directory
php artisan test --parallel         # Parallel execution
php artisan test --coverage         # Show coverage

# Using PHPUnit directly
./vendor/bin/phpunit
./vendor/bin/phpunit --filter PostTest
```

---

## Test Structure Comparison

### Rails (RSpec)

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
```

### Laravel (PHPUnit)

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
        $post = Post::factory()->create();
        $this->assertInstanceOf(User::class, $post->user);
    }
    
    public function test_is_published_returns_true_for_published_posts()
    {
        $post = Post::factory()->create(['status' => 'published']);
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
    use RefreshDatabase;
    
    public function test_index_page_displays_posts()
    {
        $response = $this->get('/posts');
        $response->assertStatus(200);
    }
    
    public function test_authenticated_user_can_create_post()
    {
        $user = User::factory()->create();
        
        $response = $this->actingAs($user)->post('/posts', [
            'title' => 'Test Post',
            'body' => 'Test content',
        ]);
        
        $response->assertRedirect();
        $this->assertDatabaseHas('posts', ['title' => 'Test Post']);
    }
}
```

---

## Running Tests

```bash
php artisan test                    # All tests
php artisan test --filter PostTest  # Specific test class
php artisan test --filter test_user_can_create_post  # Specific test
php artisan test tests/Feature      # Specific directory
php artisan test --parallel         # Parallel execution
php artisan test --coverage         # Show coverage

# Using PHPUnit directly
./vendor/bin/phpunit
./vendor/bin/phpunit --filter PostTest
```

## Basic Test Structure

```php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Post;
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    use RefreshDatabase;  // Resets database before each test
    
    public function test_user_can_create_post()
    {
        $user = User::factory()->create();
        
        $response = $this->actingAs($user)
            ->post('/posts', [
                'title' => 'Test Post',
                'body' => 'Test content',
            ]);
        
        $response->assertRedirect();
        $this->assertDatabaseHas('posts', ['title' => 'Test Post']);
    }
}
```

## RefreshDatabase Trait

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    use RefreshDatabase;  // Runs migrations, resets DB after each test
    
    // Tests here...
}
```

## HTTP Testing

```php
// GET request
$response = $this->get('/posts');

// POST request
$response = $this->post('/posts', [
    'title' => 'Test',
    'body' => 'Content',
]);

// PUT/PATCH request
$response = $this->put('/posts/1', ['title' => 'Updated']);
$response = $this->patch('/posts/1', ['title' => 'Updated']);

// DELETE request
$response = $this->delete('/posts/1');

// With headers
$response = $this->withHeaders([
    'Accept' => 'application/json',
])->get('/api/posts');

// Follow redirects
$response = $this->followingRedirects()
    ->post('/posts', $data);
```

## Authentication in Tests

```php
// Act as specific user
$user = User::factory()->create();
$this->actingAs($user);

// All subsequent requests are authenticated
$response = $this->get('/dashboard');

// Act as user for single request
$response = $this->actingAs($user)->get('/dashboard');

// Check authentication status
$this->assertAuthenticated();
$this->assertGuest();
```

## Response Assertions

```php
// Status codes
$response->assertStatus(200);
$response->assertOk();                // 200
$response->assertCreated();           // 201
$response->assertNoContent();         // 204
$response->assertNotFound();          // 404
$response->assertForbidden();         // 403
$response->assertUnauthorized();      // 401

// Redirects
$response->assertRedirect();
$response->assertRedirect('/posts');
$response->assertRedirect(route('posts.index'));

// Content
$response->assertSee('Hello World');
$response->assertSeeText('Hello World');  // Strips HTML
$response->assertDontSee('Secret');

// JSON
$response->assertJson(['name' => 'John']);
$response->assertJsonPath('user.name', 'John');
$response->assertJsonCount(5, 'data');

// View
$response->assertViewIs('posts.index');
$response->assertViewHas('posts');
$response->assertViewHas('posts', function ($posts) {
    return $posts->count() === 5;
});
```

## Database Assertions

```php
// Check record exists
$this->assertDatabaseHas('posts', [
    'title' => 'Test Post',
    'user_id' => $user->id,
]);

// Check record doesn't exist
$this->assertDatabaseMissing('posts', [
    'title' => 'Deleted Post',
]);

// Count records
$this->assertDatabaseCount('posts', 5);

// Soft deletes
$this->assertSoftDeleted($post);
```

## Validation Testing

```php
public function test_title_is_required()
{
    $user = User::factory()->create();
    
    $response = $this->actingAs($user)
        ->post('/posts', [
            'body' => 'Content without title',
        ]);
    
    // Assert validation error
    $response->assertSessionHasErrors(['title']);
    
    // Assert specific error message
    $response->assertSessionHasErrors([
        'title' => 'The title field is required.'
    ]);
}
```

## Factories

```php
// Create and save to database
$user = User::factory()->create();
$post = Post::factory()->create();

// Create without saving
$user = User::factory()->make();

// Create with custom attributes
$user = User::factory()->create([
    'name' => 'John Doe',
    'email' => 'john@example.com',
]);

// Create multiple
$users = User::factory()->count(5)->create();

// With states
$publishedPost = Post::factory()->published()->create();

// With relationships
$post = Post::factory()
    ->for(User::factory())  // belongsTo
    ->has(Comment::factory()->count(3))  // hasMany
    ->create();
```

## Example Factory

```php
// database/factories/PostFactory.php
class PostFactory extends Factory
{
    public function definition()
    {
        return [
            'title' => fake()->sentence(),
            'body' => fake()->paragraph(),
            'status' => 'draft',
            'user_id' => User::factory(),
        ];
    }
    
    public function published()
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'published',
            'published_at' => now(),
        ]);
    }
}
```

## Pest (Alternative Syntax)

```php
// tests/Feature/PostTest.php
use App\Models\User;
use App\Models\Post;

it('allows authenticated user to create post', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [
            'title' => 'Test',
            'body' => 'Content',
        ])
        ->assertRedirect();
    
    expect(Post::count())->toBe(1);
});

// With datasets
it('validates required fields', function ($field) {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [$field => ''])
        ->assertSessionHasErrors($field);
})->with(['title', 'body']);
```

---

## Test Factories Comparison

### Rails (FactoryBot)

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
      published_at { Time.current }
    end
  end
end

# Usage in tests
post = create(:post)
post = create(:post, title: 'Custom')
post = build(:post)  # Don't save to DB
posts = create_list(:post, 5)
published_post = create(:post, :published)
```

### Laravel (Model Factories)

```php
// database/factories/PostFactory.php
class PostFactory extends Factory
{
    public function definition()
    {
        return [
            'title' => fake()->sentence(),
            'body' => fake()->paragraph(),
            'status' => 'draft',
            'user_id' => User::factory(),
        ];
    }
    
    public function published()
    {
        return $this->state(fn (array $attributes) => [
            'status' => 'published',
            'published_at' => now(),
        ]);
    }
}

// Usage in tests
$post = Post::factory()->create();
$post = Post::factory()->create(['title' => 'Custom']);
$post = Post::factory()->make();  // Don't save to DB
$posts = Post::factory()->count(5)->create();
$publishedPost = Post::factory()->published()->create();
```

---

## Common Patterns

```php
// tests/Feature/PostTest.php
use App\Models\User;
use App\Models\Post;

it('allows authenticated user to create post', function () {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [
            'title' => 'Test',
            'body' => 'Content',
        ])
        ->assertRedirect();
    
    expect(Post::count())->toBe(1);
});

// With datasets
it('validates required fields', function ($field) {
    $user = User::factory()->create();
    
    $this->actingAs($user)
        ->post('/posts', [$field => ''])
        ->assertSessionHasErrors($field);
})->with(['title', 'body']);
```

## Common Patterns

```php
// Setup for each test
protected function setUp(): void
{
    parent::setUp();
    $this->user = User::factory()->create();
}

// Test multiple scenarios
public function test_post_visibility()
{
    $draft = Post::factory()->create(['status' => 'draft']);
    $published = Post::factory()->create(['status' => 'published']);
    
    $response = $this->get('/posts');
    
    $response->assertSee($published->title);
    $response->assertDontSee($draft->title);
}
```

## Remember

1. **Use `RefreshDatabase`** to reset database before each test
2. **`->create()` saves to DB**, `->make()` doesn't
3. **`actingAs($user)` authenticates user** for requests
4. **`assertDatabaseHas()` checks database** state
5. **Factories are in `database/factories/`**
6. **Tests are in `tests/Feature/` and `tests/Unit/`**
7. **Feature tests** = integration tests (HTTP)
8. **Unit tests** = isolated logic tests
