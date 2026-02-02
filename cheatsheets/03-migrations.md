# Migrations

Complete guide to database migrations in Laravel, with side-by-side Rails comparisons.

---

## Complete Migration Comparison: Rails vs Laravel

### Rails Migration

```ruby
# Generate migration
rails generate migration CreatePosts

# db/migrate/20240101000000_create_posts.rb
class CreatePosts < ActiveRecord::Migration[7.0]
  def change
    create_table :posts do |t|
      # Primary key 'id' is added automatically
      t.string :title, null: false
      t.text :body
      t.string :status, default: 'draft', limit: 50
      t.references :user, foreign_key: true  # Adds user_id + foreign key
      t.integer :views_count, default: 0
      t.boolean :is_featured, default: false
      t.datetime :published_at
      
      # Adds created_at and updated_at
      t.timestamps
    end
    
    # Add indexes after table creation
    add_index :posts, :status
    add_index :posts, :slug, unique: true
    add_index :posts, [:user_id, :status]  # Composite index
  end
end

# Run migration
rails db:migrate
rails db:rollback
rails db:migrate:status
```

### Laravel Migration

```php
// Generate migration
php artisan make:migration create_posts_table

// database/migrations/2024_01_01_000000_create_posts_table.php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations (equivalent to Rails 'up')
     */
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            // Primary key - id() creates BIGINT UNSIGNED auto-increment
            $table->id();
            
            // String columns - VARCHAR(255) by default
            $table->string('title');  // NOT NULL by default
            
            // Text column - TEXT type (unlimited length)
            $table->text('body')->nullable();  // Allow NULL
            
            // String with custom length and default
            $table->string('status', 50)->default('draft');
            
            // Foreign key - modern syntax (Laravel 7+)
            $table->foreignId('user_id')  // Creates BIGINT UNSIGNED
                  ->constrained()         // References users.id
                  ->cascadeOnDelete();    // ON DELETE CASCADE
            
            // Integer with default
            $table->integer('views_count')->default(0);
            
            // Boolean (stored as TINYINT 0/1)
            $table->boolean('is_featured')->default(false);
            
            // DateTime column
            $table->dateTime('published_at')->nullable();
            
            // Timestamps - created_at and updated_at (both TIMESTAMP)
            $table->timestamps();
            
            // Indexes - can be added inline or after columns
            $table->index('status');                    // Regular index
            $table->unique('slug');                     // Unique index
            $table->index(['user_id', 'status']);       // Composite index
        });
    }
    
    /**
     * Reverse the migrations (equivalent to Rails 'down')
     */
    public function down()
    {
        Schema::dropIfExists('posts');
    }
};

// Run migrations
// php artisan migrate
// php artisan migrate:rollback
// php artisan migrate:status
```

---

## CLI Commands Comparison

### Rails Migration Commands

```bash
# Create new migration
rails generate migration CreatePosts
rails g migration AddSlugToPosts slug:string

# Run migrations
rails db:migrate                    # Run pending
rails db:migrate:up VERSION=123     # Run specific migration
rails db:rollback                   # Rollback last batch
rails db:rollback STEP=3            # Rollback 3 migrations
rails db:migrate:redo               # Rollback and re-run last
rails db:reset                      # Drop, recreate, migrate
rails db:drop db:create db:migrate  # Fresh start

# Status
rails db:migrate:status             # Show migration status
rails db:version                    # Show current version
```

### Laravel Migration Commands

```bash
# Create new migration
php artisan make:migration create_posts_table
php artisan make:migration add_slug_to_posts_table

# Run migrations
php artisan migrate                 # Run pending
php artisan migrate:rollback        # Rollback last batch
php artisan migrate:rollback --step=3  # Rollback 3 batches
php artisan migrate:refresh         # Rollback all and re-migrate
php artisan migrate:fresh           # Drop all tables and re-migrate
php artisan migrate:fresh --seed    # Fresh + run seeders
php artisan migrate:reset           # Rollback all migrations

# Status
php artisan migrate:status          # Show migration status

# Dangerous - wipe entire database
php artisan db:wipe                 # Drop all tables (Laravel 8+)
```

---

## Creating Tables

### Rails: Create Table

```ruby
class CreateUsers < ActiveRecord::Migration[7.0]
  def change
    create_table :users do |t|
      # Strings
      t.string :name, null: false
      t.string :email, limit: 100
      
      # Text
      t.text :bio
      
      # Numbers
      t.integer :age
      t.bigint :total_views
      t.decimal :price, precision: 8, scale: 2  # 8 digits, 2 decimal
      
      # Boolean
      t.boolean :active, default: true
      
      # Dates and Times
      t.date :birth_date
      t.datetime :last_login_at
      t.time :available_from
      
      # JSON
      t.json :settings
      
      # Timestamps (created_at, updated_at)
      t.timestamps
    end
  end
end
```

### Laravel: Create Table

```php
return new class extends Migration
{
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            // Primary key
            $table->id();  // BIGINT UNSIGNED auto-increment
            
            // Strings - VARCHAR
            $table->string('name');              // VARCHAR(255), NOT NULL
            $table->string('email', 100);        // VARCHAR(100)
            
            // Text - TEXT type
            $table->text('bio')->nullable();     // TEXT, allows NULL
            
            // Numbers
            $table->integer('age')->nullable();
            $table->bigInteger('total_views')->default(0);
            $table->decimal('price', 8, 2);      // DECIMAL(8,2)
            
            // Boolean - TINYINT(1)
            $table->boolean('active')->default(true);
            
            // Dates and Times
            $table->date('birth_date')->nullable();
            $table->dateTime('last_login_at')->nullable();
            $table->time('available_from')->nullable();
            $table->timestamp('verified_at')->nullable();
            
            // JSON - JSON type
            $table->json('settings')->nullable();
            
            // Timestamps - created_at, updated_at (TIMESTAMP)
            $table->timestamps();
            
            // Soft deletes - deleted_at (TIMESTAMP)
            $table->softDeletes();  // For soft delete support
        });
    }
    
    public function down()
    {
        Schema::dropIfExists('users');
    }
};
```

---

## Adding Columns

### Rails: Add Columns

```ruby
class AddSlugToPosts < ActiveRecord::Migration[7.0]
  def change
    add_column :posts, :slug, :string
    add_column :posts, :subtitle, :string, null: true
    add_column :posts, :priority, :integer, default: 0
    
    # Add index
    add_index :posts, :slug, unique: true
  end
end
```

### Laravel: Add Columns

```php
php artisan make:migration add_slug_to_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Add columns
            $table->string('slug')->after('title');  // Position after 'title'
            $table->string('subtitle')->nullable();
            $table->integer('priority')->default(0);
            
            // Add index
            $table->unique('slug');
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Remove in reverse order
            $table->dropUnique(['slug']);
            $table->dropColumn(['slug', 'subtitle', 'priority']);
        });
    }
};
```

---

## Modifying Columns (Laravel 9.32+)

### Rename Column

#### Rails
```ruby
class RenameBodyToContent < ActiveRecord::Migration[7.0]
  def change
    rename_column :posts, :body, :content
  end
end
```

#### Laravel
```php
php artisan make:migration rename_body_to_content_in_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->renameColumn('body', 'content');
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->renameColumn('content', 'body');
        });
    }
};
```

### Change Column Type

#### Rails
```ruby
class ChangeBodyToText < ActiveRecord::Migration[7.0]
  def change
    change_column :posts, :body, :text
  end
end
```

#### Laravel
```php
// BEFORE: body is VARCHAR(255)
// AFTER:  body is TEXT

php artisan make:migration change_body_to_text_in_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // ->change() applies the NEW definition to existing column
            $table->text('body')->change();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Rollback to original type
            $table->string('body')->change();
        });
    }
};
```

### Make Column Nullable

#### Rails
```ruby
class MakeSubtitleNullable < ActiveRecord::Migration[7.0]
  def change
    change_column_null :posts, :subtitle, true
  end
end
```

#### Laravel
```php
// BEFORE: subtitle NOT NULL
// AFTER:  subtitle NULL

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->string('subtitle')->nullable()->change();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Remove nullable
            $table->string('subtitle')->nullable(false)->change();
        });
    }
};
```

### Add Default Value

#### Rails
```ruby
class AddDefaultToStatus < ActiveRecord::Migration[7.0]
  def change
    change_column_default :posts, :status, 'draft'
  end
end
```

#### Laravel
```php
// BEFORE: status has no default
// AFTER:  status defaults to 'draft'

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            $table->string('status')->default('draft')->change();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Remove default
            $table->string('status')->change();
        });
    }
};
```

### Multiple Changes at Once

#### Laravel Only (Rails does this separately)
```php
// Change: type, length, default, nullable all at once
Schema::table('posts', function (Blueprint $table) {
    $table->string('status', 50)
          ->default('draft')
          ->nullable(false)
          ->change();
});
```

---

## Removing Columns

### Rails
```ruby
class RemoveSubtitleFromPosts < ActiveRecord::Migration[7.0]
  def change
    remove_column :posts, :subtitle, :string
  end
end
```

### Laravel
```php
return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Remove single column
            $table->dropColumn('subtitle');
            
            // Remove multiple columns
            $table->dropColumn(['subtitle', 'priority']);
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Restore columns
            $table->string('subtitle')->nullable();
            $table->integer('priority')->default(0);
        });
    }
};
```

---

## Indexes

### Rails: Adding Indexes

```ruby
class AddIndexesToPosts < ActiveRecord::Migration[7.0]
  def change
    add_index :posts, :user_id
    add_index :posts, :slug, unique: true
    add_index :posts, [:user_id, :status]  # Composite index
    add_index :posts, :email, name: 'users_email_index'
  end
end
```

### Laravel: Adding Indexes

```php
php artisan make:migration add_indexes_to_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Simple index
            $table->index('user_id');
            
            // Unique index
            $table->unique('slug');
            
            // Composite index (multiple columns)
            $table->index(['user_id', 'status']);
            
            // Named index (for better control)
            $table->index('email', 'users_email_index');
            
            // Full-text index (MySQL/PostgreSQL)
            $table->fullText('body');
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Drop indexes (pass column name as array)
            $table->dropIndex(['user_id']);
            $table->dropUnique(['slug']);
            $table->dropIndex(['user_id', 'status']);
            
            // Or drop by index name
            $table->dropIndex('users_email_index');
        });
    }
};
```

### Adding Indexes During Column Creation

```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('slug')->unique();      // Unique index
    $table->string('email')->index();      // Regular index
    $table->string('status')->default('draft')->index();  // With default
    $table->timestamps();
});
```

---

## Foreign Keys

### Rails: Foreign Keys

```ruby
class AddUserRefToPosts < ActiveRecord::Migration[7.0]
  def change
    # Adds user_id column + foreign key to users.id
    add_reference :posts, :user, foreign_key: true
    
    # With cascade delete
    add_reference :posts, :user, foreign_key: { on_delete: :cascade }
    
    # Nullable foreign key
    add_reference :posts, :user, null: true, foreign_key: true
  end
end
```

### Laravel: Foreign Keys (Modern Syntax)

```php
php artisan make:migration add_user_id_to_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Modern way (Laravel 7+) - creates column + constraint
            $table->foreignId('user_id')
                  ->constrained()           // References users.id
                  ->cascadeOnDelete();      // ON DELETE CASCADE
            
            // Alternative cascade options:
            // ->cascadeOnUpdate()          // ON UPDATE CASCADE
            // ->restrictOnDelete()         // ON DELETE RESTRICT
            // ->nullOnDelete()             // ON DELETE SET NULL (requires ->nullable())
            
            // With nullable
            $table->foreignId('author_id')
                  ->nullable()
                  ->constrained('users')    // Custom table name
                  ->nullOnDelete();
            
            // Custom column names
            $table->foreignId('created_by')
                  ->constrained('users', 'id')
                  ->cascadeOnDelete();
        });
    }
    
    public function down()
    {
        Schema::table('posts', function (Blueprint $table) {
            // Drop foreign key constraint + column
            $table->dropConstrainedForeignId('user_id');
            
            // Or drop separately
            // $table->dropForeign(['user_id']);  // Drop constraint
            // $table->dropColumn('user_id');      // Drop column
        });
    }
};
```

### Laravel: Foreign Keys (Old Syntax)

```php
// Still works, but modern syntax is preferred
Schema::table('posts', function (Blueprint $table) {
    // Create column first
    $table->unsignedBigInteger('user_id');
    
    // Then add foreign key
    $table->foreign('user_id')
          ->references('id')
          ->on('users')
          ->onDelete('cascade')
          ->onUpdate('cascade');
});
```

### Dropping Foreign Keys

#### Rails
```ruby
class RemoveUserFromPosts < ActiveRecord::Migration[7.0]
  def change
    remove_reference :posts, :user, foreign_key: true
  end
end
```

#### Laravel
```php
Schema::table('posts', function (Blueprint $table) {
    // Drop constraint by column name
    $table->dropForeign(['user_id']);
    
    // Drop by constraint name
    $table->dropForeign('posts_user_id_foreign');
    
    // Drop constraint + column
    $table->dropConstrainedForeignId('user_id');
    
    // Just drop column (keeps constraint)
    $table->dropColumn('user_id');
});
```

---

## Column Types Reference

### Rails Column Types

```ruby
t.bigint :id
t.string :title, limit: 100
t.text :body
t.integer :count
t.bigint :big_count
t.float :rating
t.decimal :price, precision: 8, scale: 2
t.boolean :active
t.date :birth_date
t.time :opens_at
t.datetime :published_at
t.timestamp :verified_at
t.timestamps  # created_at, updated_at
t.binary :data
t.json :metadata
t.references :user, foreign_key: true
```

### Laravel Column Types

```php
$table->id();                        // BIGINT UNSIGNED auto-increment
$table->bigInteger('id');            // BIGINT
$table->string('title', 100);        // VARCHAR(100)
$table->text('body');                // TEXT
$table->integer('count');            // INTEGER
$table->bigInteger('big_count');     // BIGINT
$table->float('rating');             // FLOAT
$table->decimal('price', 8, 2);      // DECIMAL(8,2)
$table->boolean('active');           // TINYINT(1)
$table->date('birth_date');          // DATE
$table->time('opens_at');            // TIME
$table->dateTime('published_at');    // DATETIME
$table->timestamp('verified_at');    // TIMESTAMP
$table->timestamps();                // created_at, updated_at
$table->softDeletes();               // deleted_at (for soft deletes)
$table->binary('data');              // BLOB
$table->json('metadata');            // JSON
$table->jsonb('metadata');           // JSONB (PostgreSQL)
$table->uuid('id');                  // UUID
$table->foreignId('user_id');        // BIGINT UNSIGNED (for foreign keys)
```

---

## Column Modifiers

### Rails Column Modifiers

```ruby
t.string :email, null: false        # NOT NULL
t.string :status, default: 'active' # Default value
t.string :slug, limit: 100          # Limit length
t.integer :sort, unsigned: true     # UNSIGNED
t.decimal :price, precision: 8, scale: 2
```

### Laravel Column Modifiers

```php
$table->string('email')->nullable();         // Allow NULL
$table->string('status')->default('active'); // Default value
$table->string('slug')->unique();            // Unique constraint
$table->integer('sort')->unsigned();         // UNSIGNED
$table->string('slug')->after('title');      // Column order
$table->string('email')->comment('User email address');  // Comment
$table->integer('id')->autoIncrement();      // Auto-increment
$table->string('name')->charset('utf8mb4'); // Charset
$table->string('name')->collation('utf8mb4_unicode_ci'); // Collation
$table->timestamp('created_at')->useCurrent(); // Use CURRENT_TIMESTAMP
$table->timestamp('updated_at')->useCurrentOnUpdate(); // Update timestamp
```

---

## Checking Existence

### Rails
```ruby
# In migration
if column_exists?(:posts, :old_column)
  rename_column :posts, :old_column, :new_column
end

if table_exists?(:posts)
  # Do something
end
```

### Laravel
```php
// Check if column exists
if (Schema::hasColumn('posts', 'slug')) {
    // Column exists
    Schema::table('posts', function (Blueprint $table) {
        $table->dropColumn('slug');
    });
}

// Check if table exists
if (Schema::hasTable('posts')) {
    // Table exists
    Schema::drop('posts');
}

// Get all columns for a table
$columns = Schema::getColumnListing('posts');
// Returns: ['id', 'title', 'body', 'created_at', 'updated_at']

// Get column type
$type = Schema::getColumnType('posts', 'title');
// Returns: 'string'
```

---

## Raw SQL in Migrations

### Rails
```ruby
class ExecuteRawSql < ActiveRecord::Migration[7.0]
  def up
    execute <<-SQL
      CREATE INDEX idx_custom ON posts (user_id, created_at DESC);
    SQL
  end
  
  def down
    execute "DROP INDEX idx_custom ON posts;"
  end
end
```

### Laravel
```php
use Illuminate\Support\Facades\DB;

return new class extends Migration
{
    public function up()
    {
        DB::statement('CREATE INDEX idx_custom ON posts (user_id, created_at DESC)');
        
        // Or multi-line
        DB::statement("
            CREATE INDEX idx_custom 
            ON posts (user_id, created_at DESC)
        ");
    }
    
    public function down()
    {
        DB::statement('DROP INDEX idx_custom ON posts');
    }
};
```

---

## Complete Real-World Migration Example

### Rails: Blog Posts Table

```ruby
class CreatePosts < ActiveRecord::Migration[7.0]
  def change
    create_table :posts do |t|
      # Basic fields
      t.string :title, null: false
      t.string :slug, null: false
      t.text :body
      t.text :excerpt
      
      # Status and visibility
      t.string :status, default: 'draft', limit: 20
      t.boolean :is_featured, default: false
      t.datetime :published_at
      
      # Relationships
      t.references :user, null: false, foreign_key: true
      t.references :category, foreign_key: true
      
      # Metadata
      t.integer :views_count, default: 0
      t.integer :comments_count, default: 0
      t.json :meta
      
      # Timestamps
      t.timestamps
    end
    
    # Indexes
    add_index :posts, :slug, unique: true
    add_index :posts, :status
    add_index :posts, :published_at
    add_index :posts, [:user_id, :status]
  end
end
```

### Laravel: Blog Posts Table

```php
php artisan make:migration create_posts_table

return new class extends Migration
{
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            // Primary key
            $table->id();
            
            // Basic fields
            $table->string('title');
            $table->string('slug')->unique();  // Unique index inline
            $table->text('body')->nullable();
            $table->text('excerpt')->nullable();
            
            // Status and visibility
            $table->string('status', 20)->default('draft')->index();
            $table->boolean('is_featured')->default(false);
            $table->dateTime('published_at')->nullable();
            
            // Relationships (modern syntax)
            $table->foreignId('user_id')
                  ->constrained()
                  ->cascadeOnDelete();
            
            $table->foreignId('category_id')
                  ->nullable()
                  ->constrained()
                  ->nullOnDelete();
            
            // Metadata
            $table->unsignedInteger('views_count')->default(0);
            $table->unsignedInteger('comments_count')->default(0);
            $table->json('meta')->nullable();
            
            // Timestamps
            $table->timestamps();
            $table->softDeletes();  // For soft delete support
            
            // Indexes
            $table->index('published_at');
            $table->index(['user_id', 'status']);  // Composite index
        });
    }
    
    public function down()
    {
        Schema::dropIfExists('posts');
    }
};
```

---

## Common Patterns

### Polymorphic Relationships

#### Rails
```ruby
class CreateComments < ActiveRecord::Migration[7.0]
  def change
    create_table :comments do |t|
      t.text :body
      t.references :commentable, polymorphic: true, index: true
      t.timestamps
    end
  end
end
```

#### Laravel
```php
Schema::create('comments', function (Blueprint $table) {
    $table->id();
    $table->text('body');
    
    // Polymorphic relationship (creates commentable_type + commentable_id)
    $table->morphs('commentable');
    // Or manually:
    // $table->string('commentable_type');
    // $table->unsignedBigInteger('commentable_id');
    // $table->index(['commentable_type', 'commentable_id']);
    
    $table->timestamps();
});
```

### UUID Primary Keys

#### Laravel
```php
Schema::create('posts', function (Blueprint $table) {
    // Use UUID instead of auto-increment ID
    $table->uuid('id')->primary();
    $table->string('title');
    $table->timestamps();
});

// In Model, add this:
class Post extends Model
{
    public $incrementing = false;
    protected $keyType = 'string';
    
    protected static function boot()
    {
        parent::boot();
        
        static::creating(function ($post) {
            $post->id = (string) Str::uuid();
        });
    }
}
```

### Pivot Tables (Many-to-Many)

#### Rails
```ruby
class CreatePostTags < ActiveRecord::Migration[7.0]
  def change
    create_table :post_tags do |t|
      t.references :post, foreign_key: true
      t.references :tag, foreign_key: true
      t.integer :order, default: 0
      t.timestamps
    end
    
    add_index :post_tags, [:post_id, :tag_id], unique: true
  end
end
```

#### Laravel
```php
// Laravel expects alphabetical table name: post_tag (not post_tags!)
Schema::create('post_tag', function (Blueprint $table) {
    $table->id();  // Optional - pivot tables don't need primary key
    
    $table->foreignId('post_id')->constrained()->cascadeOnDelete();
    $table->foreignId('tag_id')->constrained()->cascadeOnDelete();
    
    // Additional pivot data
    $table->integer('order')->default(0);
    $table->timestamps();  // Optional
    
    // Prevent duplicate entries
    $table->unique(['post_id', 'tag_id']);
});
```

---

## Migration Best Practices

### ✅ Good Practices

```php
// 1. Always implement down() method for rollback
public function down()
{
    Schema::dropIfExists('posts');
}

// 2. Use descriptive migration names
// ✅ add_published_at_to_posts_table
// ❌ update_posts

// 3. Check existence before modifying
if (Schema::hasColumn('posts', 'old_name')) {
    $table->renameColumn('old_name', 'new_name');
}

// 4. Use transactions for data migrations
DB::transaction(function () {
    // Update data
});

// 5. Make columns nullable when adding to existing tables
Schema::table('posts', function (Blueprint $table) {
    $table->string('new_field')->nullable();  // Won't fail on existing records
});

// 6. Add indexes for foreign keys and frequently queried columns
$table->foreignId('user_id')->constrained()->index();
$table->string('status')->index();
```

### ❌ Bad Practices

```php
// 1. Don't leave down() empty
public function down()
{
    // Empty - can't rollback!
}

// 2. Don't add NOT NULL columns without default to existing tables
$table->string('required_field');  // Fails if table has data!

// 3. Don't rename + change type in one migration
$table->renameColumn('old', 'new');
$table->text('new')->change();  // Do these separately!

// 4. Don't use model logic in migrations
Post::all()->each(...);  // Model might change, migration breaks!

// 5. Avoid dropping columns without backup
$table->dropColumn('important_data');  // Make sure you have backup!
```

---

## Understanding ->change()

**What `->change()` means:** Apply this NEW definition to an existing column.

```php
// BEFORE migration:
// Column: 'body', Type: VARCHAR(255), Nullable: NO

$table->text('body')->change();

// AFTER migration:
// Column: 'body', Type: TEXT, Nullable: NO

// The ->change() modifier tells Laravel:
// "Take this column definition and apply it to the existing column"
```

**Common Uses:**

```php
// Change type
$table->text('body')->change();  // VARCHAR → TEXT

// Add nullable
$table->string('subtitle')->nullable()->change();  // NOT NULL → NULL

// Remove nullable
$table->string('title')->nullable(false)->change();  // NULL → NOT NULL

// Add default
$table->integer('views')->default(0)->change();

// Change multiple attributes
$table->string('status', 50)->default('draft')->nullable(false)->change();
```

---

## Remember

1. **Always implement `down()` method** for rollbacks
2. **Use descriptive migration names** that explain what they do
3. **Can't rename + change type together** - do in separate migrations
4. **Check column existence** before modifying to avoid errors
5. **Foreign keys: use `->constrained()`** for automatic reference to related table
6. **`->change()` applies new definition** to existing column
7. **Laravel 9.32+ has native column modification** - no doctrine/dbal needed
8. **Pivot tables use alphabetical naming**: `post_tag` not `post_tags`
9. **New columns on existing tables should be nullable** or have defaults
10. **Use `Schema::hasColumn()` and `Schema::hasTable()`** to check existence
