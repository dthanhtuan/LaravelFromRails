# Artisan Commands

Quick reference for Laravel's Artisan CLI, with side-by-side Rails comparisons.

---

## Rails CLI vs Artisan: Complete Comparison

### Starting Development Server

#### Rails
```bash
rails server          # Starts on http://localhost:3000
rails s               # Short form
rails s -p 3001       # Custom port
```

#### Laravel
```bash
php artisan serve                 # Starts on http://localhost:8000
php artisan serve --port=8001     # Custom port
php artisan serve --host=0.0.0.0  # Allow external connections
```

### Interactive Console (REPL)

#### Rails
```bash
rails console
rails c

# In console
> user = User.find(1)
> posts = Post.all
> exit
```

#### Laravel
```bash
php artisan tinker

# In tinker
>>> $user = User::find(1)
>>> $posts = Post::all()
>>> exit
```

### Generators Comparison

#### Rails Generators
```bash
# Model
rails generate model Post title:string body:text
rails g model Post title:string body:text

# Controller
rails generate controller Posts index show

# Scaffold (model + controller + views + migration)
rails generate scaffold Post title:string body:text

# Migration
rails generate migration AddSlugToPosts slug:string
```

#### Laravel Generators
```bash
# Model
php artisan make:model Post
php artisan make:model Post -m          # with migration
php artisan make:model Post -mfsc       # migration, factory, seeder, controller
php artisan make:model Post -a          # all (same as -mfsc)

# Flags:
# -m = migration
# -f = factory  
# -s = seeder
# -c = controller
# -r = resource controller
# -a = all

# Controller
php artisan make:controller PostController
php artisan make:controller PostController --resource
php artisan make:controller PostController --api

# Migration
php artisan make:migration create_posts_table
php artisan make:migration add_slug_to_posts_table
```

### Database Commands

#### Rails
```bash
rails db:create                    # Create database
rails db:migrate                   # Run pending migrations
rails db:seed                      # Run seeds
rails db:reset                     # Drop, create, migrate, seed
rails db:rollback                  # Rollback last migration
rails db:rollback STEP=2           # Rollback 2 migrations
```

#### Laravel
```bash
# No separate create (uses .env settings)
php artisan migrate                    # Run pending
php artisan db:seed                    # Run seeds
php artisan migrate:fresh --seed       # Drop all, re-migrate, seed
php artisan migrate:rollback           # Rollback last batch
php artisan migrate:rollback --step=2  # Rollback 2 batches
php artisan migrate:reset              # Rollback all
php artisan migrate:refresh            # Rollback all, re-migrate
php artisan migrate:status             # Show status
```

### Routes

#### Rails
```bash
rails routes                  # All routes
rails routes -g posts         # Filter by pattern
```

#### Laravel
```bash
php artisan route:list                 # All routes
php artisan route:list --name=posts    # Filter by name
php artisan route:list --path=api      # Filter by path
php artisan route:list --method=GET    # Filter by method
php artisan route:list --except-vendor # Exclude vendor routes
```

### Testing

#### Rails
```bash
rails test                    # Run all tests (Minitest)
rspec                        # Run all tests (RSpec)
rspec spec/models            # Specific directory
```

#### Laravel
```bash
php artisan test                    # All tests
php artisan test --filter PostTest  # Specific test
php artisan test --parallel         # Parallel execution
php artisan test --coverage         # Show coverage
```

### Cache Management

#### Rails
```bash
rails tmp:cache:clear         # Clear cache
rails assets:precompile       # Precompile assets (production)
rails assets:clobber          # Remove compiled assets
```

#### Laravel
```bash
# Clear caches
php artisan cache:clear          # Application cache
php artisan config:clear         # Config cache
php artisan route:clear          # Route cache
php artisan view:clear           # Compiled views
php artisan optimize:clear       # All caches

# Create caches (for production)
php artisan config:cache         # Cache config
php artisan route:cache          # Cache routes
php artisan view:cache           # Pre-compile views
php artisan optimize             # Run all optimizations
```

---

## Common Commands

```bash
# Start development server
php artisan serve
php artisan serve --port=8001

# Interactive console (like rails console)
php artisan tinker
>>> $user = User::find(1)
>>> $posts = Post::all()
>>> exit

# List all commands
php artisan list

# Get help
php artisan help migrate
php artisan make:model --help
```

## Generators

```bash
# Model
php artisan make:model Post
php artisan make:model Post -m          # with migration
php artisan make:model Post -mfsc       # migration, factory, seeder, controller
php artisan make:model Post -a          # all (same as -mfsc)

# Flags:
# -m = migration
# -f = factory  
# -s = seeder
# -c = controller
# -r = resource controller
# -a = all

# Controller
php artisan make:controller PostController
php artisan make:controller PostController --resource
php artisan make:controller PostController --api
php artisan make:controller PostController --model=Post

# Migration
php artisan make:migration create_posts_table
php artisan make:migration add_slug_to_posts_table

# Other generators
php artisan make:factory PostFactory
php artisan make:seeder PostSeeder
php artisan make:request StorePostRequest
php artisan make:policy PostPolicy --model=Post
php artisan make:middleware CheckAge
php artisan make:command SendEmails
php artisan make:job ProcessPodcast
php artisan make:mail OrderShipped
php artisan make:event OrderShipped
php artisan make:listener SendShipmentNotification
```

## Database

```bash
# Migrations
php artisan migrate                    # Run pending
php artisan migrate:fresh              # Drop all, re-migrate
php artisan migrate:fresh --seed       # Drop, migrate, seed
php artisan migrate:rollback           # Rollback last batch
php artisan migrate:rollback --step=2  # Rollback 2 batches
php artisan migrate:reset              # Rollback all
php artisan migrate:refresh            # Rollback all, re-migrate
php artisan migrate:status             # Show status

# Seeding
php artisan db:seed
php artisan db:seed --class=PostSeeder

# Database info
php artisan db:show
php artisan db:table posts
```

## Cache

```bash
# Clear caches
php artisan cache:clear          # Application cache
php artisan config:clear         # Config cache
php artisan route:clear          # Route cache
php artisan view:clear           # Compiled views
php artisan optimize:clear       # All caches

# Create caches (for production)
php artisan config:cache         # Cache config
php artisan route:cache          # Cache routes
php artisan view:cache           # Pre-compile views
php artisan optimize             # Run all optimizations
```

## Routes

```bash
php artisan route:list                 # All routes
php artisan route:list --name=posts    # Filter by name
php artisan route:list --path=api      # Filter by path
php artisan route:list --method=GET    # Filter by method
php artisan route:list --except-vendor # Exclude vendor routes
```

## Queue

```bash
php artisan queue:work                    # Start worker
php artisan queue:work --queue=high,default
php artisan queue:listen                  # Auto-reload on changes
php artisan queue:restart                 # Restart workers
php artisan queue:failed                  # List failed jobs
php artisan queue:retry all               # Retry all failed
php artisan queue:retry <job-id>          # Retry specific job
php artisan queue:flush                   # Delete all failed
```

## Testing

```bash
php artisan test                    # Run all tests
php artisan test --filter PostTest  # Specific test
php artisan test --parallel         # Parallel execution
php artisan test --coverage         # Show coverage
```

## Storage

```bash
# Create symbolic link (storage/app/public -> public/storage)
php artisan storage:link
```

## Environment

```bash
php artisan env              # Show current environment
php artisan about            # Show application info
php artisan key:generate     # Generate APP_KEY (IMPORTANT!)
```

## Maintenance Mode

```bash
# Enable (shows maintenance page)
php artisan down
php artisan down --secret="my-secret"  # Access with /?secret=my-secret

# Disable
php artisan up
```

## Custom Commands

```bash
# Generate custom command
php artisan make:command PublishScheduledPosts
```

```php
// app/Console/Commands/PublishScheduledPosts.php
class PublishScheduledPosts extends Command
{
    protected $signature = 'posts:publish-scheduled
                           {--dry-run : Run without changes}';
    
    protected $description = 'Publish scheduled posts';
    
    public function handle()
    {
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
        
        $this->info("Done!");
        return 0;
    }
}
```

```bash
# Run custom command
php artisan posts:publish-scheduled
php artisan posts:publish-scheduled --dry-run
```

## Useful Tinker Commands

```php
// In tinker (php artisan tinker)

// Find user
$user = User::find(1);
$user = User::where('email', 'john@example.com')->first();

// Create post
$post = Post::create(['title' => 'Test', 'body' => 'Content', 'user_id' => 1]);

// Update
$post->update(['title' => 'Updated']);

// Delete
$post->delete();

// Run queries
Post::where('status', 'published')->count();
Post::latest()->take(5)->get();

// Create test data
User::factory()->count(10)->create();
Post::factory()->count(50)->create();

// Clear cache
cache()->flush();

// Exit
exit
```

---

## Quick Reference: Rails → Laravel Commands

| Task | Rails | Laravel |
|------|-------|---------|
| **New Project** | `rails new myapp` | `composer create-project laravel/laravel myapp` |
| **Start Server** | `rails s` | `php artisan serve` |
| **Console** | `rails console` | `php artisan tinker` |
| **Generate Model** | `rails g model Post` | `php artisan make:model Post -m` |
| **Generate Controller** | `rails g controller Posts` | `php artisan make:controller PostController` |
| **Run Migrations** | `rails db:migrate` | `php artisan migrate` |
| **Rollback** | `rails db:rollback` | `php artisan migrate:rollback` |
| **Seed Database** | `rails db:seed` | `php artisan db:seed` |
| **Reset DB** | `rails db:reset` | `php artisan migrate:fresh --seed` |
| **List Routes** | `rails routes` | `php artisan route:list` |
| **Clear Cache** | `rails tmp:cache:clear` | `php artisan cache:clear` |
| **Run Tests** | `rails test` or `rspec` | `php artisan test` |

---

## Remember

1. **`php artisan serve`** = `rails server` (but on port 8000)
2. **`php artisan tinker`** = `rails console` (your debugging friend)
3. **`-mfsc` flags** create model with migration, factory, seeder, controller
4. **`php artisan optimize:clear`** clears all caches
5. **`php artisan migrate:fresh --seed`** = `rails db:reset`
6. **`php artisan route:list`** = `rails routes`
7. **`php artisan key:generate`** is required for new projects (no Rails equivalent)
8. **`php artisan list`** shows all available commands
