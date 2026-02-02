# Helpful Facades

Quick reference for commonly-used Laravel facades, with Rails equivalents.

---

## Cache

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
Rails.cache.clear  # Clear all
```

### Laravel
```php
use Illuminate\Support\Facades\Cache;

// Cache a value
$posts = Cache::remember('posts', 3600, function () {
    return Post::all();
});

// Store cache
Cache::put('key', 'value', 3600);
Cache::put('key', 'value', now()->addHour());

// Store forever
Cache::forever('key', 'value');

// Get cache
$value = Cache::get('key');
$value = Cache::get('key', 'default');

// Check existence
if (Cache::has('key')) {
    //
}

// Delete cache
Cache::forget('key');
Cache::flush();  // Clear all

// Increment/decrement
Cache::increment('counter');
Cache::decrement('counter', 5);
```

---

## Storage

### Rails
```ruby
# Using ActiveStorage
file.attach(params[:file])

# Or direct file operations
File.write(Rails.root.join('storage', 'file.txt'), 'Contents')
File.read(Rails.root.join('storage', 'file.txt'))
File.exist?(Rails.root.join('storage', 'file.txt'))

# With CarrierWave/Paperclip
uploader.store!(file)
uploader.url
```

### Laravel
```php
use Illuminate\Support\Facades\Storage;

// Store file
Storage::put('file.txt', 'Contents');
Storage::put('file.txt', $request->file('avatar'));

// Get file
$contents = Storage::get('file.txt');

// Check existence
if (Storage::exists('file.txt')) {
    //
}

// Delete file
Storage::delete('file.txt');
Storage::delete(['file1.txt', 'file2.txt']);

// Get URL
$url = Storage::url('file.txt');

// List files
$files = Storage::files('directory');
$files = Storage::allFiles('directory');  // Recursive

// Create directory
Storage::makeDirectory('directory');

// Different disks
Storage::disk('s3')->put('file.txt', 'Contents');
Storage::disk('public')->put('avatar.jpg', $file);

// Download response
return Storage::download('file.txt');
return Storage::download('file.txt', 'custom-name.txt');
```

---

## Database (DB)

```php
use Illuminate\Support\Facades\Cache;

// Store cache
Cache::put('key', 'value', $seconds);
Cache::put('key', 'value', now()->addMinutes(10));

// Store forever
Cache::forever('key', 'value');

// Get cache
$value = Cache::get('key');
$value = Cache::get('key', 'default');

// Get with callback if missing
$value = Cache::remember('users', 60, function () {
    return User::all();
});

// Check existence
if (Cache::has('key')) {
    //
}

// Delete cache
Cache::forget('key');
Cache::flush();  // Clear all

// Increment/decrement
Cache::increment('counter');
Cache::decrement('counter', 5);
```

## Storage

```php
use Illuminate\Support\Facades\Storage;

// Store file
Storage::put('file.txt', 'Contents');
Storage::put('file.txt', $request->file('avatar'));

// Get file
$contents = Storage::get('file.txt');

// Check existence
if (Storage::exists('file.txt')) {
    //
}

// Delete file
Storage::delete('file.txt');
Storage::delete(['file1.txt', 'file2.txt']);

// Get URL
$url = Storage::url('file.txt');

// List files
$files = Storage::files('directory');
$files = Storage::allFiles('directory');  // Recursive

// Create directory
Storage::makeDirectory('directory');

// Different disks
Storage::disk('s3')->put('file.txt', 'Contents');
Storage::disk('public')->put('avatar.jpg', $file);

// Download response
return Storage::download('file.txt');
return Storage::download('file.txt', 'custom-name.txt');
```

---

## Database (DB)

### Rails
```ruby
# Raw queries
users = ActiveRecord::Base.connection.execute('SELECT * FROM users WHERE active = true')

# Or using find_by_sql
users = User.find_by_sql(['SELECT * FROM users WHERE active = ?', true])

# Transactions
ActiveRecord::Base.transaction do
  user.update!(votes: 1)
  Post.delete_all
end
```

### Laravel
```php
use Illuminate\Support\Facades\DB;

```php
use Illuminate\Support\Facades\DB;

// Raw query
$users = DB::select('SELECT * FROM users WHERE active = ?', [1]);

// Insert
DB::insert('INSERT INTO users (name, email) VALUES (?, ?)', ['John', 'john@example.com']);

// Update
DB::update('UPDATE users SET active = ? WHERE id = ?', [1, 1]);

// Delete
DB::delete('DELETE FROM users WHERE id = ?', [1]);

// Query builder
$users = DB::table('users')->where('active', 1)->get();
$user = DB::table('users')->find(1);

// Transactions
DB::transaction(function () {
    DB::table('users')->update(['votes' => 1]);
    DB::table('posts')->delete();
});

// Manual transactions
DB::beginTransaction();
try {
    // Database operations...
    DB::commit();
} catch (\Exception $e) {
    DB::rollBack();
}

// Enable query log
DB::enableQueryLog();
// ... run queries
$queries = DB::getQueryLog();
```

## Mail

### Rails
```ruby
# Using ActionMailer
class UserMailer < ApplicationMailer
  def welcome_email(user)
    @user = user
    mail(to: @user.email, subject: 'Welcome!')
  end
end

# Send email
UserMailer.welcome_email(@user).deliver_now
UserMailer.welcome_email(@user).deliver_later  # Queue it
```

### Laravel
```php
use Illuminate\Support\Facades\Mail;
use App\Mail\WelcomeEmail;

// Send mailable
Mail::to('user@example.com')->send(new WelcomeEmail($user));

// Multiple recipients
Mail::to(['user1@example.com', 'user2@example.com'])
    ->cc('manager@example.com')
    ->bcc('admin@example.com')
    ->send(new WelcomeEmail($user));

// Queue email
Mail::to('user@example.com')->queue(new WelcomeEmail($user));

// Delay queued email
Mail::to('user@example.com')
    ->later(now()->addMinutes(10), new WelcomeEmail($user));
```

---

## Hash (Password Hashing)

### Rails
```ruby
# Using BCrypt (built into Rails)
hashed = BCrypt::Password.create('password')

# Verify
if BCrypt::Password.new(hashed) == 'password'
  # Password matches
end

# Using has_secure_password (recommended)
class User < ApplicationRecord
  has_secure_password
end

user.authenticate('password')  # Returns user or false
```

### Laravel
```php
use Illuminate\Support\Facades\Hash;

// Hash password
$hashed = Hash::make('password');

// Verify password
if (Hash::check('password', $hashedPassword)) {
    // Password matches
}

// Check if needs rehash
if (Hash::needsRehash($hashed)) {
    $hashed = Hash::make('password');
}
```

---

## Session

### Rails
```ruby
# Store data
session[:user_id] = user.id
session[:key] = 'value'

# Get data
user_id = session[:user_id]

# Check existence
if session[:key]
  # Exists
end

# Flash data (next request only)
flash[:notice] = 'Task completed!'
flash[:alert] = 'Error occurred'

# Delete data
session.delete(:key)
reset_session  # Clear all
```

### Laravel
```php
use Illuminate\Support\Facades\Session;

// Store data
Session::put('key', 'value');
Session::put(['key1' => 'value1', 'key2' => 'value2']);

// Get data
$value = Session::get('key');
$value = Session::get('key', 'default');

// Get all
$data = Session::all();

// Check existence
if (Session::has('key')) {
    //
}

// Flash data (next request only)
Session::flash('status', 'Task completed!');

// Delete data
Session::forget('key');
Session::flush();  // Clear all

// Regenerate ID (prevent fixation)
Session::regenerate();
```

---

## Log

### Rails
```ruby
# Rails logger
Rails.logger.debug 'Debug information'
Rails.logger.info 'Informational message'
Rails.logger.warn 'Warning message'
Rails.logger.error 'Error occurred'
Rails.logger.fatal 'System is down!'

# With context
Rails.logger.info "User created: #{user.id}"
```

### Laravel
```php
use Illuminate\Support\Facades\Log;

// Log levels
Log::emergency('System is down!');
Log::alert('Action required');
Log::critical('Critical error');
Log::error('Error occurred');
Log::warning('Warning message');
Log::notice('Normal but significant');
Log::info('Informational message');
Log::debug('Debug information');

// With context
Log::info('User created', ['id' => $user->id, 'email' => $user->email]);

// Different channels
Log::channel('slack')->warning('Something happened!');
Log::stack(['single', 'slack'])->info('Something happened');
```

---

## Queue

### Rails (Sidekiq/ActiveJob)
```ruby
# Enqueue job
ProcessPostJob.perform_later(post.id)
ProcessPostJob.set(wait: 1.hour).perform_later(post.id)
ProcessPostJob.set(queue: :low).perform_later(post.id)
```

### Laravel
```php
use Illuminate\Support\Facades\Queue;
use App\Jobs\ProcessPodcast;

// Dispatch job
ProcessPodcast::dispatch($podcast);

// Dispatch with delay
ProcessPodcast::dispatch($podcast)
    ->delay(now()->addMinutes(10));

// Dispatch to specific queue
ProcessPodcast::dispatch($podcast)
    ->onQueue('processing');

// Dispatch to specific connection
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs');

// Dispatch chain
Queue::chain([
    new ProcessPodcast($podcast),
    new OptimizePodcast($podcast),
    new ReleasePodcast($podcast),
])->dispatch();
```

---

## Validator

### Rails
```ruby
# ActiveRecord validations
class Post < ApplicationRecord
  validates :title, presence: true
  validates :body, length: { minimum: 10 }
end

# Manual validation
if @post.valid?
  @post.save
else
  render :new
end

@post.errors.full_messages
```

### Laravel
```php
use Illuminate\Support\Facades\Validator;

```php
use Illuminate\Support\Facades\Mail;
use App\Mail\WelcomeEmail;

// Send mailable
Mail::to('user@example.com')->send(new WelcomeEmail($user));

// Multiple recipients
Mail::to(['user1@example.com', 'user2@example.com'])
    ->cc('manager@example.com')
    ->bcc('admin@example.com')
    ->send(new WelcomeEmail($user));

// Queue email
Mail::to('user@example.com')->queue(new WelcomeEmail($user));

// Delay queued email
Mail::to('user@example.com')
    ->later(now()->addMinutes(10), new WelcomeEmail($user));
```

## Hash

```php
use Illuminate\Support\Facades\Hash;

// Hash password
$hashed = Hash::make('password');

// Verify password
if (Hash::check('password', $hashedPassword)) {
    // Password matches
}

// Check if needs rehash
if (Hash::needsRehash($hashed)) {
    $hashed = Hash::make('password');
}
```

## Session

```php
use Illuminate\Support\Facades\Session;

// Store data
Session::put('key', 'value');
Session::put(['key1' => 'value1', 'key2' => 'value2']);

// Get data
$value = Session::get('key');
$value = Session::get('key', 'default');

// Get all
$data = Session::all();

// Check existence
if (Session::has('key')) {
    //
}

// Flash data (next request only)
Session::flash('status', 'Task completed!');

// Delete data
Session::forget('key');
Session::flush();  // Clear all

// Regenerate ID (prevent fixation)
Session::regenerate();
```

## Log

```php
use Illuminate\Support\Facades\Log;

// Log levels
Log::emergency('System is down!');
Log::alert('Action required');
Log::critical('Critical error');
Log::error('Error occurred');
Log::warning('Warning message');
Log::notice('Normal but significant');
Log::info('Informational message');
Log::debug('Debug information');

// With context
Log::info('User created', ['id' => $user->id, 'email' => $user->email]);

// Different channels
Log::channel('slack')->warning('Something happened!');
Log::stack(['single', 'slack'])->info('Something happened');
```

## Queue

```php
use Illuminate\Support\Facades\Queue;
use App\Jobs\ProcessPodcast;

// Dispatch job
ProcessPodcast::dispatch($podcast);

// Dispatch with delay
ProcessPodcast::dispatch($podcast)
    ->delay(now()->addMinutes(10));

// Dispatch to specific queue
ProcessPodcast::dispatch($podcast)
    ->onQueue('processing');

// Dispatch to specific connection
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs');

// Dispatch chain
Queue::chain([
    new ProcessPodcast($podcast),
    new OptimizePodcast($podcast),
    new ReleasePodcast($podcast),
])->dispatch();
```

## Event

```php
use Illuminate\Support\Facades\Event;

// Dispatch event
Event::dispatch(new OrderShipped($order));

// Listen to event
Event::listen(OrderShipped::class, function ($event) {
    // Handle event
});

// Subscribe to multiple events
Event::listen('user.*', function ($eventName, array $data) {
    //
});
```

## Validator

```php
use Illuminate\Support\Facades\Validator;

// Validate data
$validator = Validator::make($request->all(), [
    'title' => 'required|max:255',
    'body' => 'required',
]);

// Check if fails
if ($validator->fails()) {
    return redirect('post/create')
        ->withErrors($validator)
        ->withInput();
}

// Get validated data
$validated = $validator->validated();

// Get errors
$errors = $validator->errors();
```

## Auth

```php
use Illuminate\Support\Facades\Auth;

// Authenticate user
if (Auth::attempt(['email' => $email, 'password' => $password])) {
    // Authentication successful
}

// Authenticate and remember
Auth::attempt($credentials, $remember = true);

// Get authenticated user
$user = Auth::user();
$id = Auth::id();

// Check authentication
if (Auth::check()) {
    // User is authenticated
}

// Logout
Auth::logout();

// Login user instance
Auth::login($user);
Auth::loginUsingId(1);

// Guards
Auth::guard('admin')->attempt($credentials);
```

## Response

```php
use Illuminate\Support\Facades\Response;

// JSON response
return Response::json(['name' => 'John', 'age' => 30]);

// With status
return Response::json(['error' => 'Not found'], 404);

// Download
return Response::download($pathToFile);
return Response::download($pathToFile, 'custom-name.pdf');

// File response
return Response::file($pathToFile);

// Stream download
return Response::streamDownload(function () {
    echo 'File content';
}, 'file.txt');
```

## Cookie

```php
use Illuminate\Support\Facades\Cookie;

// Create cookie
$cookie = Cookie::make('name', 'value', $minutes);

// Queue cookie
Cookie::queue('name', 'value', $minutes);

// Get cookie
$value = Cookie::get('name');

// Forget cookie
Cookie::queue(Cookie::forget('name'));
```

## Auth

### Rails (Devise)
```ruby
# Authenticate user
user = User.find_by(email: params[:email])
if user&.authenticate(params[:password])
  session[:user_id] = user.id
end

# With Devise
sign_in(user)
sign_out(user)
current_user
user_signed_in?
authenticate_user!  # Before action
```

### Laravel
```php
use Illuminate\Support\Facades\Auth;

// Authenticate user
if (Auth::attempt(['email' => $email, 'password' => $password])) {
    // Authentication successful
}

// Authenticate and remember
Auth::attempt($credentials, $remember = true);

// Get authenticated user
$user = Auth::user();
$id = Auth::id();

// Check authentication
if (Auth::check()) {
    // User is authenticated
}

// Logout
Auth::logout();

// Login user instance
Auth::login($user);
Auth::loginUsingId(1);

// Guards
Auth::guard('admin')->attempt($credentials);
```

---

## Response

### Rails
```ruby
# JSON response
render json: { name: 'John', age: 30 }
render json: { error: 'Not found' }, status: :not_found

# File download
send_file @path_to_file
send_file @path_to_file, filename: 'custom.pdf'
send_data @file_content, filename: 'file.pdf'
```

### Laravel
```php
use Illuminate\Support\Facades\Response;

// JSON response
return Response::json(['name' => 'John', 'age' => 30]);

// With status
return Response::json(['error' => 'Not found'], 404);

// Download
return Response::download($pathToFile);
return Response::download($pathToFile, 'custom-name.pdf');

// File response
return Response::file($pathToFile);

// Stream download
return Response::streamDownload(function () {
    echo 'File content';
}, 'file.txt');
```

---

## Cookie

### Rails
```ruby
# Set cookie
cookies[:name] = { value: 'value', expires: 1.hour.from_now }
cookies.permanent[:name] = 'value'  # 20 years

# Get cookie
value = cookies[:name]

# Delete cookie
cookies.delete(:name)
```

### Laravel
```php
use Illuminate\Support\Facades\Cookie;

// Create cookie
$cookie = Cookie::make('name', 'value', $minutes);

// Queue cookie
Cookie::queue('name', 'value', $minutes);

// Get cookie
$value = Cookie::get('name');

// Forget cookie
Cookie::queue(Cookie::forget('name'));
```

---

## Quick Reference: Rails → Laravel Facades

| Function | Rails | Laravel |
|----------|-------|---------|
| **Caching** | `Rails.cache` | `Cache::` |
| **File Storage** | ActiveStorage / CarrierWave | `Storage::` |
| **Database Queries** | `ActiveRecord::Base.connection` | `DB::` |
| **Email** | ActionMailer | `Mail::` |
| **Password Hash** | BCrypt / `has_secure_password` | `Hash::` |
| **Session** | `session[]` | `Session::` |
| **Logging** | `Rails.logger` | `Log::` |
| **Background Jobs** | ActiveJob | `Queue::` / Job classes |
| **Validation** | ActiveRecord validations | `Validator::` |
| **Authentication** | Devise / `current_user` | `Auth::` |
| **HTTP Response** | `render` / `send_file` | `Response::` |
| **Cookies** | `cookies[]` | `Cookie::` |

---

## Remember

1. **Facades** are static proxies to underlying classes
2. **Import at top** with `use` statement
3. **Cache::remember()** is useful for expensive operations (like `Rails.cache.fetch`)
4. **Storage::disk('public')** requires `php artisan storage:link`
5. **DB::transaction()** automatically rolls back on exceptions (like Rails)
6. **Hash::make()** for passwords, never store plain text
7. **Log levels** from `emergency` (most severe) to `debug` (least)
8. **Auth::attempt()** automatically hashes password for comparison
9. **Rails equivalents** exist for most Laravel facades, just different syntax
