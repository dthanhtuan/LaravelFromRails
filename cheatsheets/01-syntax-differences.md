# Syntax Differences: Rails vs Laravel

Complete guide to syntax differences between Ruby/Rails and PHP/Laravel, with side-by-side comparisons.

---

## Complete Basic Syntax Comparison

### Rails (Ruby)

```ruby
# Variables - no prefix needed
post = Post.find(1)
name = "John"
count = 10

# Instance variables (in classes)
@user = User.new
@posts = Post.all

# Class/Module constants
API_KEY = "secret123"
Post::STATUSES = ['draft', 'published']

# Static method calls (use dot)
Post.all
Post.where(status: 'published')
User.find_by(email: 'user@example.com')

# Instance method calls (use dot)
post.save
post.update(title: 'New Title')
user.active?

# String interpolation (with #{})
greeting = "Hello #{name}!"
message = "Post ##{post.id}: #{post.title}"

# String concatenation (with +)
full_name = first_name + " " + last_name

# Arrays
tags = ['ruby', 'rails', 'web']
numbers = [1, 2, 3, 4, 5]

# Hashes (multiple syntaxes)
user = { name: 'John', age: 30 }           # Symbol keys (modern)
user = { :name => 'John', :age => 30 }     # Symbol keys (old style)
data = { 'name' => 'John', 'age' => 30 }   # String keys

# Access hash
user[:name]      # Symbol key
user['name']     # String key

# Nil and Booleans
result = nil
active = true
disabled = false

# Console/REPL
# rails console
# irb
```

### Laravel (PHP)

```php
// Variables - MUST have $ prefix
$post = Post::find(1);
$name = "John";
$count = 10;

// Instance properties (in classes)
$this->user = User::first();
$this->posts = Post::all();

// Class constants
const API_KEY = "secret123";
Post::STATUSES  // Access constant from outside class

// Static method calls (use ::)
Post::all();
Post::where('status', 'published')->get();
User::where('email', 'user@example.com')->first();

// Instance method calls (use ->)
$post->save();
$post->update(['title' => 'New Title']);
$user->isActive();

// String interpolation (with {$})
$greeting = "Hello {$name}!";
// Or without {} for simple variables
$greeting = "Hello $name!";
$message = "Post #{$post->id}: {$post->title}";

// String concatenation (with .)
$fullName = $firstName . " " . $lastName;

// Arrays (indexed)
$tags = ['ruby', 'rails', 'web'];
$numbers = [1, 2, 3, 4, 5];

// Associative arrays (like Ruby hashes)
$user = ['name' => 'John', 'age' => 30];     // Use => not :
$data = ['name' => 'John', 'age' => 30];     // Only one syntax

// Access array
$user['name']    // Use brackets with quotes

// Null and Booleans
$result = null;  // lowercase 'null'
$active = true;
$disabled = false;

// Console/REPL
// php artisan tinker
// php -a (basic PHP REPL)
```

---

## Variable Syntax Deep Dive

### Rails Variable Scoping

```ruby
# Local variable (method scope)
name = "John"

# Instance variable (object scope, available in views)
@user = User.first
@posts = Post.all

# Class variable (shared across all instances)
@@count = 0

# Global variable (avoid!)
$global_var = "dangerous"

# Constants (UPPERCASE)
MAX_RETRIES = 3
```

### Laravel Variable Scoping

```php
// Local variable (function scope)
$name = "John";

// Instance property (object scope)
$this->user = User::first();
$this->posts = Post::all();

// Static property (class scope)
public static $count = 0;
self::$count;   // Access in class
ClassName::$count;  // Access from outside

// No global variables in Laravel (use config or container)

// Constants (const keyword)
const MAX_RETRIES = 3;
```

---

## Operators & Comparisons

### Rails (Ruby)

```ruby
# Equality
post == other_post     # Value equality
post.eql?(other_post)  # Type + value equality
post.equal?(other_post) # Reference equality

# Inequality
post != other_post
!active

# Comparison
count > 10
count >= 10
count < 5
count <= 5

# Logical operators
active && verified       # AND
active and verified      # AND (lower precedence)
draft || archived        # OR
draft or archived        # OR (lower precedence)
!active                  # NOT
not active               # NOT (lower precedence)

# Ternary
status = active ? 'yes' : 'no'

# Safe navigation (Ruby 2.3+)
user&.profile&.bio      # Returns nil if any intermediate is nil

# Nil coalescing
value = user_input || default_value
```

### Laravel (PHP)

```php
// Equality
$post == $otherPost      // Loose comparison (type coercion)
$post === $otherPost     // Strict comparison (type + value)

// Inequality
$post != $otherPost      // Loose
$post !== $otherPost     // Strict
!$active

// Comparison
$count > 10
$count >= 10
$count < 5
$count <= 5

// Logical operators
$active && $verified     // AND
$active and $verified    // AND (lower precedence)
$draft || $archived      // OR
$draft or $archived      // OR (lower precedence)
!$active                 // NOT
not $active              // NOT (keyword, rare)

// Ternary
$status = $active ? 'yes' : 'no';

// Null coalescing (PHP 7+)
$value = $userInput ?? $defaultValue;

// Null safe operator (PHP 8+)
$user?->profile?->bio    // Returns null if any intermediate is null

// Spaceship operator (PHP 7+)
$a <=> $b  // Returns -1, 0, or 1 (for sorting)
```

---

## Arrays & Collections

### Rails Arrays

```ruby
# Creating arrays
tags = ['ruby', 'rails', 'php']
numbers = [1, 2, 3, 4, 5]
mixed = [1, 'two', :three, { four: 4 }]

# Accessing elements
tags[0]           # 'ruby' (first)
tags[-1]          # 'php' (last)
tags[1..2]        # ['rails', 'php'] (range)
tags.first        # 'ruby'
tags.last         # 'php'

# Adding elements
tags << 'laravel'          # Push to end
tags.push('laravel')       # Push to end
tags.unshift('python')     # Add to beginning
tags + ['vue', 'react']    # Concatenate

# Removing elements
tags.pop           # Remove last
tags.shift         # Remove first
tags.delete('php') # Remove by value

# Iterating
tags.each { |tag| puts tag }
tags.map { |tag| tag.upcase }
tags.select { |tag| tag.start_with?('r') }
tags.reject { |tag| tag == 'php' }

# Checking
tags.include?('ruby')  # true
tags.empty?            # false
tags.length            # 3
tags.size              # 3
```

### Laravel Arrays

```php
// Creating arrays
$tags = ['ruby', 'rails', 'php'];
$numbers = [1, 2, 3, 4, 5];
$mixed = [1, 'two', ['three'], (object)['four' => 4]];

// Accessing elements
$tags[0]           // 'ruby' (first)
$tags[count($tags)-1]  // 'php' (last)
array_slice($tags, 1, 2)  // ['rails', 'php']
$tags[0] ?? null   // First (with null safety)
end($tags)         // Last (modifies pointer!)

// Adding elements
$tags[] = 'laravel';           // Push to end
array_push($tags, 'laravel');  // Push to end
array_unshift($tags, 'python'); // Add to beginning
array_merge($tags, ['vue', 'react']); // Concatenate

// Removing elements
array_pop($tags);           // Remove last
array_shift($tags);         // Remove first
unset($tags[1]);            // Remove by index
array_values($tags);        // Re-index after unset

// Iterating
foreach ($tags as $tag) { echo $tag; }
array_map(fn($tag) => strtoupper($tag), $tags);
array_filter($tags, fn($tag) => str_starts_with($tag, 'r'));

// Checking
in_array('ruby', $tags)  // true
empty($tags)             // false
count($tags)             // 3
sizeof($tags)            // 3 (alias)

// Laravel Collections (preferred)
$tags = collect(['ruby', 'rails', 'php']);
$tags->first();          // 'ruby'
$tags->last();           // 'php'
$tags->push('laravel');  // Add
$tags->map(fn($tag) => strtoupper($tag));
$tags->filter(fn($tag) => str_starts_with($tag, 'r'));
$tags->contains('ruby'); // true
```

---

## Hash vs Associative Array

### Rails Hash

```ruby
# Creating hashes
user = { name: 'John', age: 30, active: true }  # Symbol keys
data = { 'name' => 'John', 'age' => 30 }        # String keys

# Accessing
user[:name]                    # 'John'
user.fetch(:email, 'N/A')      # With default
user.dig(:profile, :bio)       # Safe nested access

# Adding/Updating
user[:email] = 'john@example.com'
user.merge!(city: 'NYC', age: 31)

# Removing
user.delete(:age)

# Iterating
user.each { |key, value| puts "#{key}: #{value}" }
user.keys     # [:name, :age, :active]
user.values   # ['John', 30, true]

# Checking
user.key?(:name)       # true
user.value?('John')    # true
user.empty?            # false
```

### Laravel Associative Array

```php
// Creating arrays
$user = ['name' => 'John', 'age' => 30, 'active' => true];

// Accessing
$user['name']                        // 'John'
$user['email'] ?? 'N/A'              // With default
data_get($user, 'profile.bio')       // Safe nested access (Laravel helper)

// Adding/Updating
$user['email'] = 'john@example.com';
$user = array_merge($user, ['city' => 'NYC', 'age' => 31]);

// Removing
unset($user['age']);

// Iterating
foreach ($user as $key => $value) {
    echo "$key: $value";
}
array_keys($user)     // ['name', 'age', 'active']
array_values($user)   // ['John', 30, true]

// Checking
array_key_exists('name', $user)  // true
in_array('John', $user)          // true
isset($user['name'])             // true (and not null)
empty($user)                     // false
```

---

## Control Structures

### Rails Control Flow

```ruby
# If/Elsif/Else
if count > 10
  puts 'High'
elsif count > 5
  puts 'Medium'
else
  puts 'Low'
end

# Unless (opposite of if)
unless user.nil?
  puts user.name
end

# Ternary
status = active ? 'Active' : 'Inactive'

# Case/When
case status
when 'draft'
  'Not published'
when 'published'
  'Live'
else
  'Unknown'
end

# Modifier syntax
puts "Active" if user.active?
save_data unless data.empty?

# Loops
5.times { |i| puts i }
users.each { |user| puts user.name }
10.upto(20) { |n| puts n }
```

### Laravel Control Flow

```php
// If/Elseif/Else
if ($count > 10) {
    echo 'High';
} elseif ($count > 5) {
    echo 'Medium';
} else {
    echo 'Low';
}

// No 'unless' - use if with negation
if (!is_null($user)) {
    echo $user->name;
}

// Ternary
$status = $active ? 'Active' : 'Inactive';

// Switch/Case
switch ($status) {
    case 'draft':
        echo 'Not published';
        break;  // MUST include break!
    case 'published':
        echo 'Live';
        break;
    default:
        echo 'Unknown';
}

// Match expression (PHP 8+) - better than switch
$message = match ($status) {
    'draft' => 'Not published',
    'published' => 'Live',
    default => 'Unknown',
};  // No break needed, returns value

// Loops
for ($i = 0; $i < 5; $i++) {
    echo $i;
}
foreach ($users as $user) {
    echo $user->name;
}
```

---

## String Operations

### Rails Strings

```ruby
# Interpolation
name = "John"
greeting = "Hello #{name}!"              # "Hello John!"
calc = "2 + 2 = #{2 + 2}"               # "2 + 2 = 4"

# Concatenation
full = first + " " + last
full = [first, last].join(" ")

# Multiline
text = <<~TEXT
  This is a
  multiline string
  with proper indentation
TEXT

# Methods
"hello".upcase           # "HELLO"
"WORLD".downcase         # "world"
"title".capitalize       # "Title"
"hello world".titleize   # "Hello World" (Rails only)
"  trim  ".strip         # "trim"
"hello".reverse          # "olleh"
"a,b,c".split(',')       # ['a', 'b', 'c']
```

### Laravel Strings

```php
// Interpolation
$name = "John";
$greeting = "Hello {$name}!";            // "Hello John!"
$greeting = "Hello $name!";              // "Hello John!" (simpler)
// Can't evaluate expressions directly in strings

// Concatenation
$full = $first . " " . $last;
$full = implode(" ", [$first, $last]);

// Multiline (Heredoc)
$text = <<<TEXT
This is a
multiline string
TEXT;

// Methods (built-in PHP)
strtoupper("hello")           // "HELLO"
strtolower("WORLD")           // "world"
ucfirst("title")              // "Title"
trim("  trim  ")              // "trim"
strrev("hello")               // "olleh"
explode(',', "a,b,c")         // ['a', 'b', 'c']

// Laravel Str helper (much better!)
use Illuminate\Support\Str;

Str::upper("hello")           // "HELLO"
Str::lower("WORLD")           // "world"
Str::title("hello world")     // "Hello World"
Str::slug("Hello World")      // "hello-world"
Str::limit("Long text...", 10) // "Long text..."
Str::contains("hello", "ell") // true
Str::startsWith("hello", "he") // true
Str::endsWith("hello", "lo")  // true
```

---

## Method/Function Definitions

### Rails Methods

```ruby
# Instance methods
def full_name
  "#{first_name} #{last_name}"
end

# With parameters
def greet(name, time = 'day')
  "Good #{time}, #{name}!"
end

# Keyword arguments
def create_user(name:, email:, role: 'user')
  User.create(name: name, email: email, role: role)
end

# Call: create_user(name: 'John', email: 'john@example.com')

# Class methods
def self.active_users
  where(active: true)
end

# Implicit return (last value is returned)
def add(a, b)
  a + b  # Automatically returned
end
```

### Laravel Methods

```php
// Instance methods
public function fullName()
{
    return "{$this->first_name} {$this->last_name}";
}

// With parameters (default values)
public function greet($name, $time = 'day')
{
    return "Good {$time}, {$name}!";
}

// Named parameters (PHP 8+)
public function createUser(
    string $name, 
    string $email, 
    string $role = 'user'
) {
    return User::create([
        'name' => $name,
        'email' => $email,
        'role' => $role
    ]);
}

// Call: createUser(name: 'John', email: 'john@example.com')

// Static methods
public static function activeUsers()
{
    return self::where('active', true)->get();
}

// MUST use return statement
public function add($a, $b)
{
    return $a + $b;  // Explicit return required
}
```

---

## Common Gotchas

### Variables Must Have $ in PHP

❌ **Forgot $ prefix**
```php
post = Post::find(1);  // Parse error!
name = "John";         // Parse error!
```

✅ **Always use $**
```php
$post = Post::find(1);  // Correct
$name = "John";         // Correct
```

### Static vs Instance Methods

❌ **Used . instead of ::**
```php
Post.all();         // Parse error!
Post.find(1);       // Parse error!
```

✅ **Use :: for static**
```php
Post::all();        // Correct
Post::find(1);      // Correct
```

❌ **Used :: for instance**
```php
$post::save();      // Error!
```

✅ **Use -> for instance**
```php
$post->save();      // Correct
```

### Array Syntax

❌ **Used Ruby hash syntax**
```php
$user = ['name': 'John'];  // Parse error!
$user = {:name => 'John'}; // Parse error!
```

✅ **Use =>**
```php
$user = ['name' => 'John'];  // Correct
```

### String Concatenation

❌ **Used + for strings**
```php
$full = $first + " " + $last;  // Wrong! Treats as numbers
```

✅ **Use . for concatenation**
```php
$full = $first . " " . $last;  // Correct
```

### Equality Comparison

❌ **Loose comparison pitfalls**
```php
0 == false     // true (type coercion)
"" == false    // true
"0" == 0       // true
null == false  // true
```

✅ **Use strict comparison**
```php
0 === false    // false (different types)
"" === false   // false
"0" === 0      // false
null === false // false
```

### Truthiness Differences

**Rails (Ruby):**
```ruby
# Only nil and false are falsy
# Everything else is truthy!

0 ? 'yes' : 'no'      # 'yes' (0 is truthy)
"" ? 'yes' : 'no'     # 'yes' (empty string is truthy)
[] ? 'yes' : 'no'     # 'yes' (empty array is truthy)
```

**Laravel (PHP):**
```php
// Many values are falsy!

0 ? 'yes' : 'no'      // 'no' (0 is falsy)
"" ? 'yes' : 'no'     // 'no' (empty string is falsy)
"0" ? 'yes' : 'no'    // 'no' ("0" string is falsy)
[] ? 'yes' : 'no'     // 'no' (empty array is falsy)
null ? 'yes' : 'no'   // 'no' (null is falsy)
false ? 'yes' : 'no'  // 'no' (false is falsy)
```

---

## Remember

1. **ALWAYS use `$` prefix for PHP variables** - no exceptions
2. **Use `::` for static methods**, `->` for instance methods
3. **Arrays use `=>` not `:`** for key-value pairs
4. **Empty arrays `[]` are falsy in PHP**, truthy in Ruby
5. **String concatenation: `.` in PHP**, `+` in Ruby
6. **Use `===` for strict comparison** in PHP to avoid type coercion
7. **PHP requires explicit `return`** statements, Ruby uses implicit returns
8. **String interpolation: `{$var}` in PHP**, `#{var}` in Ruby
9. **PHP switch needs `break`**, Ruby case doesn't
10. **Laravel Collections are preferred** over plain PHP arrays
