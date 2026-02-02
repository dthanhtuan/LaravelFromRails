# Blade Templates

Complete guide to Laravel's Blade templating engine, with side-by-side Rails ERB comparisons.

---

## Complete Template Comparison: Rails ERB vs Laravel Blade

### Rails ERB Template

```erb
<!-- app/views/posts/index.html.erb -->
<% # Comments - not in HTML output %>
<h1>Posts</h1>

<%# Conditional rendering %>
<% if @posts.any? %>
  <ul>
    <% @posts.each do |post| %>
      <li>
        <%# Escaped output (safe) %>
        <%= link_to post.title, post_path(post) %>
        
        <%# Method calls %>
        <p><%= truncate(post.body, length: 100) %></p>
        <small>By <%= post.user.name %> on <%= post.created_at.strftime('%B %d, %Y') %></small>
        
        <%# Authorization %>
        <% if current_user && current_user.id == post.user_id %>
          <%= link_to 'Edit', edit_post_path(post), class: 'btn' %>
          <%= button_to 'Delete', post_path(post), method: :delete, 
              data: { confirm: 'Are you sure?' }, class: 'btn-danger' %>
        <% end %>
        
        <%# Unescaped output (dangerous!) %>
        <%== post.html_content %>
      </li>
    <% end %>
  </ul>
<% else %>
  <p>No posts found.</p>
<% end %>

<%# Include partial %>
<%= render 'shared/header' %>

<%# Partial with collection %>
<%= render partial: 'post', collection: @posts %>

<%# Layouts %>
<%# In layout: app/views/layouts/application.html.erb %>
<!DOCTYPE html>
<html>
  <head>
    <title><%= yield :title %></title>
    <%= csrf_meta_tags %>
    <%= stylesheet_link_tag 'application' %>
  </head>
  <body>
    <%= render 'shared/navbar' %>
    
    <%# Flash messages %>
    <% if flash[:notice] %>
      <div class="alert"><%= flash[:notice] %></div>
    <% end %>
    
    <%= yield %>
  </body>
</html>

<%# Using layout in view %>
<% content_for :title do %>
  Posts - My Blog
<% end %>
```

### Laravel Blade Template

```blade
{{-- resources/views/posts/index.blade.php --}}
{{-- Comments - not in HTML output --}}
<h1>Posts</h1>

{{-- Conditional rendering --}}
@if($posts->count() > 0)
    <ul>
        @foreach($posts as $post)
            <li>
                {{-- Escaped output (safe) - AUTO-ESCAPES HTML --}}
                <a href="{{ route('posts.show', $post) }}">
                    {{ $post->title }}
                </a>
                
                {{-- Method calls --}}
                <p>{{ Str::limit($post->body, 100) }}</p>
                <small>
                    By {{ $post->user->name }} 
                    on {{ $post->created_at->format('F d, Y') }}
                </small>
                
                {{-- Authorization --}}
                @can('update', $post)
                    <a href="{{ route('posts.edit', $post) }}" class="btn">Edit</a>
                @endcan
                
                @can('delete', $post)
                    <form action="{{ route('posts.destroy', $post) }}" 
                          method="POST" style="display: inline;">
                        @csrf
                        @method('DELETE')
                        <button type="submit" class="btn-danger"
                                onclick="return confirm('Are you sure?')">
                            Delete
                        </button>
                    </form>
                @endcan
                
                {{-- Unescaped output (dangerous!) --}}
                {!! $post->html_content !!}
            </li>
        @endforeach
    </ul>
@else
    <p>No posts found.</p>
@endif

{{-- Include partial --}}
@include('shared.header')

{{-- Loop and include (like partial with collection) --}}
@each('partials.post', $posts, 'post')

{{-- Layouts --}}
{{-- In layout: resources/views/layouts/app.blade.php --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Default Title')</title>
    <meta name="csrf-token" content="{{ csrf_token() }}">
    @vite(['resources/css/app.css', 'resources/js/app.js'])
    @stack('styles')
</head>
<body>
    @include('shared.navbar')
    
    {{-- Flash messages --}}
    @if(session('success'))
        <div class="alert">{{ session('success') }}</div>
    @endif
    
    @yield('content')
    
    @stack('scripts')
</body>
</html>

{{-- Using layout in view --}}
@extends('layouts.app')

@section('title', 'Posts - My Blog')

@section('content')
    {{-- Your content here --}}
@endsection
```

---

## Syntax Quick Reference

| Feature | Rails ERB | Laravel Blade | Notes |
|---------|-----------|---------------|-------|
| **Escaped output** | `<%= value %>` | `{{ $value }}` | Auto-escapes HTML (XSS protection) |
| **Unescaped output** | `<%== value %>` or `raw(value)` | `{!! $value !!}` | Raw HTML (dangerous!) |
| **Code execution** | `<% code %>` | `@php code @endphp` | Execute without output |
| **Comments** | `<%# comment %>` | `{{-- comment --}}` | Not in HTML output |
| **If statement** | `<% if cond %>` | `@if($cond)` | Conditional |
| **Else** | `<% else %>` | `@else` | Alternative |
| **End if** | `<% end %>` | `@endif` | Close block |
| **Loop** | `<% @items.each do \|item\| %>` | `@foreach($items as $item)` | Iteration |
| **End loop** | `<% end %>` | `@endforeach` | Close loop |
| **Include** | `<%= render 'partial' %>` | `@include('partial')` | Include view |
| **Layout** | `yield` | `@yield('section')` | Content placeholder |
| **Extend layout** | (implicit) | `@extends('layout')` | Use layout |

---

## Outputting Data

```blade
{{-- Escaped output (SAFE - use by default) --}}
{{ $post->title }}
{{ $user->name }}

{{-- Unescaped output (DANGEROUS - only for trusted HTML) --}}
{!! $htmlContent !!}

{{-- With default value --}}
{{ $post->title ?? 'No Title' }}

{{-- JSON for JavaScript --}}
<script>
    var posts = @json($posts);
</script>
```

## Control Structures

```blade
{{-- If statements --}}
@if($posts->count() > 0)
    <p>We have posts!</p>
@elseif($posts->count() == 0)
    <p>No posts yet.</p>
@else
    <p>Error</p>
@endif

{{-- Unless (opposite of if) --}}
@unless($user->isPremium())
    <p>Upgrade to premium!</p>
@endunless

{{-- Isset / Empty --}}
@isset($post)
    <p>Post exists</p>
@endisset

@empty($posts)
    <p>No posts</p>
@endempty
```

## Loops

```blade
{{-- Foreach --}}
@foreach($posts as $post)
    <p>{{ $post->title }}</p>
@endforeach

{{-- Forelse (with empty fallback) --}}
@forelse($posts as $post)
    <li>{{ $post->title }}</li>
@empty
    <li>No posts found</li>
@endforelse

{{-- Loop variable --}}
@foreach($posts as $post)
    <p>
        Iteration: {{ $loop->iteration }}  (1-based)
        Index: {{ $loop->index }}          (0-based)
        First: {{ $loop->first }}          (boolean)
        Last: {{ $loop->last }}            (boolean)
        Count: {{ $loop->count }}
    </p>
@endforeach

{{-- For loop --}}
@for($i = 0; $i < 10; $i++)
    <p>{{ $i }}</p>
@endfor

{{-- While --}}
@while($condition)
    <p>Looping...</p>
@endwhile

{{-- Break / Continue --}}
@foreach($posts as $post)
    @continue($post->isDraft())
    @break($loop->iteration > 10)
    <p>{{ $post->title }}</p>
@endforeach
```

## Authentication

```blade
@auth
    <p>Welcome, {{ auth()->user()->name }}</p>
@endauth

@guest
    <a href="{{ route('login') }}">Login</a>
@endguest

{{-- Specific guard --}}
@auth('admin')
    <p>Admin user</p>
@endauth
```

## Authorization

```blade
@can('update', $post)
    <a href="{{ route('posts.edit', $post) }}">Edit</a>
@endcan

@cannot('delete', $post)
    <p>You cannot delete this</p>
@endcannot

{{-- Multiple abilities --}}
@canany(['update', 'delete'], $post)
    <p>You can update or delete</p>
@endcanany
```

## Forms

```blade
<form method="POST" action="{{ route('posts.store') }}">
    @csrf  {{-- REQUIRED for POST/PUT/DELETE --}}
    
    <input type="text" name="title" value="{{ old('title') }}">
    
    {{-- Display validation errors --}}
    @error('title')
        <div class="error">{{ $message }}</div>
    @enderror
    
    <button type="submit">Submit</button>
</form>

{{-- Method spoofing (for PUT/PATCH/DELETE) --}}
<form method="POST" action="{{ route('posts.update', $post) }}">
    @csrf
    @method('PUT')
    {{-- HTML forms only support GET/POST, this spoofs PUT --}}
    
    <button type="submit">Update</button>
</form>
```

## Including Views

```blade
{{-- Simple include --}}
@include('partials.header')

{{-- Include with data --}}
@include('partials.post', ['post' => $post])

{{-- Include if exists --}}
@includeIf('partials.admin')

{{-- Include when condition is true --}}
@includeWhen($user->isAdmin(), 'partials.admin-menu')

{{-- Include first existing view --}}
@includeFirst(['partials.custom', 'partials.default'])
```

## Layouts

```blade
{{-- Define layout (layouts/app.blade.php) --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Default Title')</title>
</head>
<body>
    @yield('content')
</body>
</html>

{{-- Use layout (posts/index.blade.php) --}}
@extends('layouts.app')

@section('title', 'Posts')

@section('content')
    <h1>Posts</h1>
    @foreach($posts as $post)
        <p>{{ $post->title }}</p>
    @endforeach
@endsection
```

## Stacks (for scripts/styles)

```blade
{{-- In layout --}}
<head>
    @stack('styles')
</head>
<body>
    @stack('scripts')
</body>

{{-- In any view --}}
@push('styles')
    <link rel="stylesheet" href="/custom.css">
@endpush

@push('scripts')
    <script src="/custom.js"></script>
@endpush
```

## Flash Messages

```blade
@if(session('success'))
    <div class="alert alert-success">
        {{ session('success') }}
    </div>
@endif

@if(session('error'))
    <div class="alert alert-danger">
        {{ session('error') }}
    </div>
@endif
```

## Comments

```blade
{{-- This comment won't be in HTML --}}

{{-- 
    Multi-line
    comment
--}}
```

## Common Gotchas

❌ **Forgot $ in variable**
```blade
{{ post->title }}  <!-- Won't work -->
```

✅ **Use $ prefix**
```blade
{{ $post->title }}  <!-- Works -->
```

❌ **Forgot @csrf in form**
```blade
<form method="POST">
    <!-- 419 error! -->
</form>
```

✅ **Add @csrf**
```blade
<form method="POST">
    @csrf
    <!-- Now works -->
</form>
```


## Common Gotchas

### ❌ Forgot $ in variable

**Rails:**
```erb
<%= post.title %>  <!-- Works -->
```

**Laravel:**
```blade
{{ post->title }}  <!-- Won't work - needs $ -->
{{ $post->title }} <!-- Correct -->
```

### ❌ Forgot @csrf in form

**Rails:**
```erb
<%# CSRF token added automatically %>
<%= form_with model: @post do |f| %>
  ...
<% end %>
```

**Laravel:**
```blade
{{-- MUST add @csrf manually --}}
<form method="POST" action="{{ route('posts.store') }}">
    @csrf  {{-- REQUIRED! Will get 419 error without this --}}
    <input type="text" name="title">
    <button type="submit">Submit</button>
</form>
```

### ❌ Using wrong end tag

**Rails:**
```erb
<% @posts.each do |post| %>
  ...
<% end %>  <!-- Same 'end' for everything -->
```

**Laravel:**
```blade
@foreach($posts as $post)
    ...
@endforeach  {{-- Specific closing tag --}}

@if($condition)
    ...
@endif  {{-- Different closing tag --}}
```

---

## Advanced Features

### Loop Variable

**Rails (with index):**
```erb
<% @posts.each_with_index do |post, index| %>
  <p>Post #<%= index + 1 %>: <%= post.title %></p>
  <%= 'First!' if index == 0 %>
  <%= 'Last!' if index == @posts.length - 1 %>
<% end %>
```

**Laravel (`$loop` variable):**
```blade
@foreach($posts as $post)
    <p>Post #{{ $loop->iteration }}: {{ $post->title }}</p>
    
    {{-- $loop provides useful info --}}
    Iteration: {{ $loop->iteration }}  {{-- 1, 2, 3... (1-based) --}}
    Index: {{ $loop->index }}          {{-- 0, 1, 2... (0-based) --}}
    Remaining: {{ $loop->remaining }}
    Count: {{ $loop->count }}
    
    @if($loop->first)
        First!
    @endif
    
    @if($loop->last)
        Last!
    @endif
    
    @if($loop->even)
        <div class="even-row">...</div>
    @endif
    
    @if($loop->odd)
        <div class="odd-row">...</div>
    @endif
    
    {{-- Nesting: access parent loop --}}
    @foreach($post->comments as $comment)
        Parent iteration: {{ $loop->parent->iteration }}
        Child iteration: {{ $loop->iteration }}
    @endforeach
@endforeach
```

### Components (Blade Components)

**Rails (Partials):**
```erb
<%# app/views/shared/_alert.html.erb %>
<div class="alert alert-<%= type %>">
  <%= message %>
</div>

<%# Usage %>
<%= render 'shared/alert', type: 'success', message: 'Saved!' %>
```

**Laravel (Modern Components - Laravel 7+):**
```bash
# Generate component
php artisan make:component Alert
```

```php
// app/View/Components/Alert.php
namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    public $type;
    public $message;
    
    public function __construct($type = 'info', $message = '')
    {
        $this->type = $type;
        $this->message = $message;
    }
    
    public function render()
    {
        return view('components.alert');
    }
}
```

```blade
{{-- resources/views/components/alert.blade.php --}}
<div class="alert alert-{{ $type }}">
    {{ $message }}
    {{ $slot }}  {{-- Additional content --}}
</div>

{{-- Usage --}}
<x-alert type="success" message="Post saved!" />

<x-alert type="danger">
    <strong>Error!</strong> Something went wrong.
</x-alert>

{{-- With named slots --}}
<x-card>
    <x-slot name="title">
        Card Title
    </x-slot>
    
    <x-slot name="footer">
        <button>Save</button>
    </x-slot>
    
    Card content goes here...
</x-card>
```

### Conditional Classes

**Rails:**
```erb
<div class="<%= 'active' if current_page?(posts_path) %>">
  ...
</div>
```

**Laravel:**
```blade
{{-- Method 1: Ternary --}}
<div class="{{ request()->routeIs('posts.*') ? 'active' : '' }}">
    ...
</div>

{{-- Method 2: @class directive (Laravel 8.24+) --}}
<div @class([
    'btn',
    'btn-primary' => $post->isPublished(),
    'btn-danger' => $post->isDraft(),
    'disabled' => !$post->isEditable(),
])>
    ...
</div>

{{-- Method 3: Inline conditional --}}
<li class="{{ request()->routeIs('posts.index') ? 'active' : '' }}">
    <a href="{{ route('posts.index') }}">Posts</a>
</li>
```

### Conditional Attributes

**Laravel (8.x+):**
```blade
<input type="checkbox" 
       name="active" 
       value="1"
       @checked(old('active', $user->active))
       @disabled($user->isBanned())
       @readonly($user->isLocked())
/>

<select name="status">
    <option value="draft" @selected(old('status') == 'draft')>Draft</option>
    <option value="published" @selected(old('status') == 'published')>Published</option>
</select>
```

### Sub-Views with Data

**Rails:**
```erb
<%# Pass all instance variables automatically %>
<%= render 'shared/header' %>

<%# Pass specific data %>
<%= render 'shared/post', post: @post, show_author: true %>
```

**Laravel:**
```blade
{{-- Views inherit all data from parent --}}
@include('shared.header')

{{-- Pass additional data --}}
@include('shared.post', ['post' => $post, 'showAuthor' => true])

{{-- Include only if exists --}}
@includeIf('shared.admin-menu')

{{-- Include when condition is true --}}
@includeWhen($user->isAdmin(), 'shared.admin-menu')

{{-- Include unless condition is false --}}
@includeUnless($user->isBanned(), 'shared.user-menu')

{{-- Include first existing view --}}
@includeFirst(['custom.header', 'shared.header', 'default.header'])
```

### Custom Directives

**Laravel allows creating custom Blade directives:**
```php
// In AppServiceProvider
use Illuminate\Support\Facades\Blade;

public function boot()
{
    Blade::directive('money', function ($amount) {
        return "<?php echo number_format($amount, 2); ?>";
    });
    
    Blade::if('admin', function () {
        return auth()->check() && auth()->user()->isAdmin();
    });
}
```

```blade
{{-- Usage --}}
Price: $@money($product->price)

@admin
    <a href="{{ route('admin.dashboard') }}">Admin Panel</a>
@endadmin
```

---

## Forms in Detail

### Rails Form Helpers vs Laravel Forms

**Rails:**
```erb
<%= form_with model: @post do |f| %>
  <%= f.label :title %>
  <%= f.text_field :title, class: 'form-control' %>
  <%= f.error_messages_for :title %>
  
  <%= f.label :body %>
  <%= f.text_area :body, rows: 5 %>
  
  <%= f.submit 'Save' %>
<% end %>
```

**Laravel (Manual HTML + Blade):**
```blade
<form method="POST" action="{{ route('posts.store') }}">
    @csrf
    
    <label for="title">Title</label>
    <input type="text" 
           name="title" 
           id="title"
           class="form-control @error('title') is-invalid @enderror"
           value="{{ old('title', $post->title ?? '') }}">
    
    @error('title')
        <div class="invalid-feedback">{{ $message }}</div>
    @enderror
    
    <label for="body">Body</label>
    <textarea name="body" 
              id="body" 
              rows="5"
              class="form-control @error('body') is-invalid @enderror">{{ old('body', $post->body ?? '') }}</textarea>
    
    @error('body')
        <div class="invalid-feedback">{{ $message }}</div>
    @enderror
    
    <button type="submit">Save</button>
</form>
```

### Update Form (PUT/PATCH)

**Rails:**
```erb
<%# Rails automatically generates method spoofing %>
<%= form_with model: @post, method: :patch do |f| %>
  ...
<% end %>
```

**Laravel:**
```blade
<form method="POST" action="{{ route('posts.update', $post) }}">
    @csrf
    @method('PUT')  {{-- Method spoofing for PUT request --}}
    {{-- Or @method('PATCH') --}}
    
    <input type="text" name="title" value="{{ old('title', $post->title) }}">
    <button type="submit">Update</button>
</form>
```

### Delete Form

**Rails:**
```erb
<%= button_to 'Delete', post_path(@post), 
    method: :delete, 
    data: { confirm: 'Are you sure?' } %>
```

**Laravel:**
```blade
<form action="{{ route('posts.destroy', $post) }}" 
      method="POST" 
      style="display: inline;"
      onsubmit="return confirm('Are you sure?')">
    @csrf
    @method('DELETE')
    <button type="submit">Delete</button>
</form>
```

---

## Asset Helpers

**Rails:**
```erb
<%= stylesheet_link_tag 'application' %>
<%= javascript_include_tag 'application' %>
<%= image_tag 'logo.png', alt: 'Logo' %>
<%= asset_path 'logo.png' %>
```

**Laravel:**
```blade
{{-- Modern Vite (Laravel 9+) --}}
@vite(['resources/css/app.css', 'resources/js/app.js'])

{{-- Old Mix --}}
<link rel="stylesheet" href="{{ mix('css/app.css') }}">
<script src="{{ mix('js/app.js') }}"></script>

{{-- Asset helper --}}
<img src="{{ asset('images/logo.png') }}" alt="Logo">

{{-- URL generation --}}
{{ url('/about') }}
{{ route('posts.show', $post) }}
{{ secure_url('/about') }}  {{-- Force HTTPS --}}
```

---

## Remember

1. **Use `{{ }}` for escaped output** - prevents XSS attacks
2. **Use `{!! !!}` ONLY for trusted HTML** - dangerous!
3. **Always add `@csrf` in forms** - required for POST/PUT/DELETE
4. **Use `@method('PUT')` for update forms** - HTML forms only support GET/POST
5. **Variables need `$` prefix** - `{{ $post }}` not `{{ post }}`
6. **Use specific closing tags** - `@endif`, `@endforeach`, `@endforeach`
7. **`old('field')` repopulates forms** - after validation errors
8. **`@error('field')` displays errors** - shows validation messages
9. **`$loop` variable in foreach** - provides iteration info (first, last, index, etc.)
10. **Blade compiles to PHP** - cached for performance, delete cache with `php artisan view:clear`
11. **Dot notation for nested views** - `@include('folder.subfolder.view')`
12. **Use `@can` for authorization** - cleaner than if statements
