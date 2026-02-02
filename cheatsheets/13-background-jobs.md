# Background Jobs

Quick reference for background jobs, comparing ActiveJob/Sidekiq with Laravel Queues.

---

## Complete Comparison: Rails vs Laravel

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
ProcessPostJob.set(queue: :low).perform_later(post.id)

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

## Quick Reference: Rails → Laravel

| Task | Rails (ActiveJob/Sidekiq) | Laravel |
|------|---------------------------|---------|
| **Generate Job** | `rails g job ProcessPost` | `php artisan make:job ProcessPost` |
| **Dispatch Now** | `ProcessPostJob.perform_now(id)` | `ProcessPost::dispatchSync($post)` |
| **Dispatch Later** | `ProcessPostJob.perform_later(id)` | `ProcessPost::dispatch($post)` |
| **Delay Execution** | `.set(wait: 1.hour)` | `->delay(now()->addHour())` |
| **Specific Queue** | `.set(queue: :low)` | `->onQueue('low')` |
| **Start Worker** | `bundle exec sidekiq` | `php artisan queue:work` |
| **Monitor Jobs** | Sidekiq Web UI | Horizon (optional) |
| **Retry Failed** | Sidekiq auto-retry | `php artisan queue:retry all` |

---

## Creating Jobs

### Rails

```ruby
# Generate
rails generate job ProcessPost

# app/jobs/process_post_job.rb
class ProcessPostJob < ApplicationJob
  queue_as :default
  
  # Retry configuration
  retry_on SomeError, wait: 5.seconds, attempts: 3
  discard_on ActiveJob::DeserializationError
  
  def perform(post)
    # Job logic here
    post.process!
  end
end
```

### Laravel

```php
// Generate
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
    
    // Retry configuration
    public $tries = 3;
    public $backoff = 5;  // seconds
    
    public function __construct(
        public Post $post
    ) {}
    
    public function handle()
    {
        // Job logic here
        $this->post->process();
    }
    
    // Handle job failure
    public function failed(\Throwable $exception)
    {
        // Notify administrators, etc.
    }
}
```

---

## Dispatching Jobs

### Rails

```ruby
# Enqueue immediately
ProcessPostJob.perform_later(post)

# Delay execution
ProcessPostJob.set(wait: 1.hour).perform_later(post)
ProcessPostJob.set(wait_until: Date.tomorrow.noon).perform_later(post)

# Specific queue
ProcessPostJob.set(queue: :low).perform_later(post)

# Execute synchronously (skip queue)
ProcessPostJob.perform_now(post)

# In mailers
UserMailer.welcome_email(user).deliver_later
UserMailer.welcome_email(user).deliver_later(wait: 1.hour)
```

### Laravel

```php
// Dispatch immediately
ProcessPost::dispatch($post);

// Delay execution
ProcessPost::dispatch($post)->delay(now()->addHour());
ProcessPost::dispatch($post)->delay(now()->addDay());

// Specific queue
ProcessPost::dispatch($post)->onQueue('low');

// Specific connection
ProcessPost::dispatch($post)->onConnection('sqs');

// Execute synchronously (skip queue)
ProcessPost::dispatchSync($post);

// Conditional dispatch
ProcessPost::dispatchIf($condition, $post);
ProcessPost::dispatchUnless($condition, $post);

// In mailables
Mail::to($user)->queue(new WelcomeEmail($user));
Mail::to($user)->later(now()->addHour(), new WelcomeEmail($user));
```

---

## Job Chaining

### Rails

```ruby
# Chain jobs (using perform_all_later in Rails 7+)
ActiveJob.perform_all_later([
  ProcessPodcastJob.new(podcast),
  OptimizePodcastJob.new(podcast),
  ReleasePodcastJob.new(podcast)
])
```

### Laravel

```php
use Illuminate\Support\Facades\Bus;

// Chain jobs (run in sequence)
Bus::chain([
    new ProcessPodcast($podcast),
    new OptimizePodcast($podcast),
    new ReleasePodcast($podcast),
])->dispatch();

// With catch handler
Bus::chain([
    new ProcessPodcast($podcast),
    new OptimizePodcast($podcast),
])->catch(function (\Throwable $e) {
    // Handle failure
})->dispatch();
```

---

## Worker Management

### Rails (Sidekiq)

```bash
# Start worker
bundle exec sidekiq

# Specific queues
bundle exec sidekiq -q critical -q default -q low

# Concurrency
bundle exec sidekiq -c 10

# View dashboard (add to routes.rb)
require 'sidekiq/web'
mount Sidekiq::Web => '/sidekiq'
```

### Laravel

```bash
# Start worker
php artisan queue:work

# Specific queues (priority order)
php artisan queue:work --queue=high,default,low

# Specific connection
php artisan queue:work redis

# Stop after processing current job
php artisan queue:restart

# Process single job
php artisan queue:work --once

# Maximum tries
php artisan queue:work --tries=3

# Timeout
php artisan queue:work --timeout=30
```

---

## Failed Jobs

### Rails (Sidekiq)

```ruby
# Sidekiq automatically retries failed jobs
# Configure in sidekiq.yml or initializer
Sidekiq.configure_server do |config|
  config.death_handlers << ->(job, ex) do
    # Job has failed completely
  end
end

# View failed jobs in Sidekiq Web UI
```

### Laravel

```bash
# List failed jobs
php artisan queue:failed

# Retry specific job
php artisan queue:retry <job-id>

# Retry all failed jobs
php artisan queue:retry all

# Delete failed job
php artisan queue:forget <job-id>

# Delete all failed jobs
php artisan queue:flush
```

```php
// Handle failure in job class
class ProcessPost implements ShouldQueue
{
    public function failed(\Throwable $exception)
    {
        // Send notification, log, etc.
        \Log::error('Job failed', [
            'exception' => $exception->getMessage(),
        ]);
    }
}
```

---

## Queue Configuration

### Rails

```ruby
# config/application.rb
config.active_job.queue_adapter = :sidekiq

# config/sidekiq.yml
:concurrency: 5
:queues:
  - [critical, 3]
  - [default, 2]
  - [low, 1]
```

### Laravel

```php
// .env
QUEUE_CONNECTION=redis

// config/queue.php
'connections' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'default',
        'queue' => env('REDIS_QUEUE', 'default'),
        'retry_after' => 90,
        'block_for' => null,
    ],
],
```

---

## Monitoring

### Rails

- **Sidekiq Web UI** - Built-in dashboard
- **Sidekiq Pro** - Additional monitoring features (paid)

### Laravel

```bash
# Install Laravel Horizon (Redis only)
composer require laravel/horizon
php artisan horizon:install
php artisan migrate

# Start Horizon
php artisan horizon

# Access dashboard at /horizon
```

**Horizon Features:**
- Beautiful dashboard
- Job metrics and monitoring
- Failed job management
- Queue balancing
- Real-time monitoring

---

## Testing Jobs

### Rails (RSpec)

```ruby
RSpec.describe ProcessPostJob do
  it 'processes the post' do
    post = create(:post)
    
    expect {
      described_class.perform_now(post)
    }.to change { post.reload.processed? }.to(true)
  end
  
  it 'enqueues the job' do
    post = create(:post)
    
    expect {
      described_class.perform_later(post)
    }.to have_enqueued_job(described_class).with(post)
  end
end
```

### Laravel (PHPUnit)

```php
use Illuminate\Support\Facades\Queue;

public function test_job_processes_post()
{
    $post = Post::factory()->create();
    
    ProcessPost::dispatchSync($post);
    
    $this->assertTrue($post->fresh()->processed);
}

public function test_job_is_dispatched()
{
    Queue::fake();
    
    $post = Post::factory()->create();
    
    ProcessPost::dispatch($post);
    
    Queue::assertPushed(ProcessPost::class, function ($job) use ($post) {
        return $job->post->id === $post->id;
    });
}
```

---

## Remember

1. **Rails**: ActiveJob is the interface, Sidekiq is the backend
2. **Laravel**: Jobs implement `ShouldQueue` interface
3. **Generate jobs** with `rails g job` or `php artisan make:job`
4. **`perform_later` = `dispatch()`** - adds job to queue
5. **`perform_now` = `dispatchSync()`** - executes immediately
6. **Workers must be running** for jobs to process
7. **Configure retries** and **handle failures** gracefully
8. **Redis** is recommended for production queues (both frameworks)
9. **Horizon** (Laravel) = Sidekiq Web UI (Rails)
10. **Test with fakes** to avoid actually dispatching jobs
