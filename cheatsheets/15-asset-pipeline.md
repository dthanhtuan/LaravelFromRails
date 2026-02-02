# Asset Pipeline

Quick reference for managing frontend assets, comparing Sprockets/Webpacker with Vite.

---

## Complete Comparison: Rails vs Laravel

### Rails (Sprockets / Asset Pipeline)

```ruby
# Gemfile
gem 'sprockets-rails'

# app/assets/stylesheets/application.css
/*
 *= require_tree .
 *= require_self
 */

# app/assets/javascripts/application.js
//= require rails-ujs
//= require turbolinks
//= require_tree .

# In views
<%= stylesheet_link_tag 'application', media: 'all' %>
<%= javascript_include_tag 'application' %>

# Precompile for production
rails assets:precompile
rails assets:clobber  # Remove compiled assets
```

### Rails (Webpacker - Rails 6+)

```ruby
# Gemfile
gem 'webpacker'

# app/javascript/packs/application.js
import Rails from "@rails/ujs"
import Turbolinks from "turbolinks"
import * as ActiveStorage from "@rails/activestorage"

Rails.start()
Turbolinks.start()
ActiveStorage.start()

# In views
<%= stylesheet_pack_tag 'application', media: 'all' %>
<%= javascript_pack_tag 'application' %>

# Development
bin/webpack-dev-server

# Production
rails assets:precompile
```

### Laravel (Vite - Laravel 9+)

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,  // Auto-refresh on file changes
        }),
    ],
});

// package.json
{
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    },
    "devDependencies": {
        "vite": "^4.0",
        "laravel-vite-plugin": "^0.7"
    }
}
```

```blade
{{-- In views --}}
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

```bash
# Development
npm run dev

# Production build
npm run build
```

### Laravel (Mix - Older Laravel)

```javascript
// webpack.mix.js
const mix = require('laravel-mix');

mix.js('resources/js/app.js', 'public/js')
   .postCss('resources/css/app.css', 'public/css', [
       require('tailwindcss'),
   ])
   .version();  // Cache busting

// package.json
{
    "scripts": {
        "dev": "mix",
        "watch": "mix watch",
        "hot": "mix watch --hot",
        "prod": "mix --production"
    }
}
```

```blade
{{-- In views --}}
<link rel="stylesheet" href="{{ mix('css/app.css') }}">
<script src="{{ mix('js/app.js') }}"></script>
```

---

## Quick Reference: Rails → Laravel

| Feature | Rails (Sprockets) | Rails (Webpacker) | Laravel (Vite) | Laravel (Mix) |
|---------|-------------------|-------------------|----------------|---------------|
| **Tool** | Sprockets | Webpack | Vite | Webpack |
| **Config File** | N/A (conventions) | `config/webpacker.yml` | `vite.config.js` | `webpack.mix.js` |
| **CSS Location** | `app/assets/stylesheets/` | `app/javascript/` | `resources/css/` | `resources/css/` or `resources/sass/` |
| **JS Location** | `app/assets/javascripts/` | `app/javascript/packs/` | `resources/js/` | `resources/js/` |
| **Compiled To** | `public/assets/` | `public/packs/` | `public/build/` | `public/js/` & `public/css/` |
| **Dev Command** | N/A (auto) | `bin/webpack-dev-server` | `npm run dev` | `npm run watch` |
| **Production** | `rails assets:precompile` | `rails assets:precompile` | `npm run build` | `npm run prod` |
| **Hot Reload** | ❌ No | ✅ Yes | ✅ Yes | ✅ Yes |
| **Cache Busting** | Fingerprinting | Fingerprinting | Built-in | `mix.version()` |
| **Speed** | Slow | Medium | ⚡ Very Fast | Medium |

---

## Directory Structure

### Rails (Sprockets)

```
app/
├── assets/
│   ├── images/
│   │   └── logo.png
│   ├── stylesheets/
│   │   ├── application.css
│   │   └── posts.css
│   └── javascripts/
│       ├── application.js
│       └── posts.js
└── ...

public/
└── assets/           # Compiled (production)
    ├── application-[hash].css
    └── application-[hash].js
```

### Rails (Webpacker)

```
app/
├── javascript/
│   ├── packs/
│   │   └── application.js
│   ├── stylesheets/
│   │   └── application.scss
│   └── components/
│       └── hello_react.jsx
└── ...

public/
└── packs/           # Compiled
    ├── application-[hash].js
    └── application-[hash].css
```

### Laravel (Vite)

```
resources/
├── css/
│   └── app.css
├── js/
│   └── app.js
└── views/
    └── ...

public/
└── build/           # Compiled (production)
    ├── assets/
    │   ├── app-[hash].css
    │   └── app-[hash].js
    └── manifest.json
```

---

## CSS Processing

### Rails (Sprockets with Sass)

```ruby
# Gemfile
gem 'sass-rails'

# app/assets/stylesheets/application.scss
@import "variables";
@import "posts";

// CSS directives
/*
 *= require_tree .
 *= require_self
 */
```

### Rails (Webpacker with PostCSS)

```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('postcss-import'),
    require('tailwindcss'),
    require('autoprefixer'),
  ]
}

// app/javascript/stylesheets/application.scss
@import "tailwindcss/base";
@import "tailwindcss/components";
@import "tailwindcss/utilities";
```

### Laravel (Vite with Tailwind)

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
});

// resources/css/app.css
@tailwind base;
@tailwind components;
@tailwind utilities;

// postcss.config.js
module.exports = {
    plugins: {
        tailwindcss: {},
        autoprefixer: {},
    },
}
```

---

## JavaScript Frameworks

### Rails (Webpacker with React)

```bash
rails webpacker:install:react
```

```javascript
// app/javascript/packs/application.js
import React from 'react'
import ReactDOM from 'react-dom'
import HelloWorld from '../components/HelloWorld'

document.addEventListener('DOMContentLoaded', () => {
  ReactDOM.render(
    <HelloWorld />,
    document.getElementById('react-root')
  )
})
```

### Laravel (Vite with React)

```bash
npm install react react-dom
npm install -D @vitejs/plugin-react
```

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/js/app.jsx'],
            refresh: true,
        }),
        react(),
    ],
});

// resources/js/app.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import HelloWorld from './components/HelloWorld';

ReactDOM.createRoot(document.getElementById('app')).render(
    <HelloWorld />
);
```

```blade
{{-- In view --}}
@vite('resources/js/app.jsx')
<div id="app"></div>
```

---

## Vue.js Setup

### Rails (Webpacker with Vue)

```bash
rails webpacker:install:vue
```

```javascript
// app/javascript/packs/application.js
import Vue from 'vue'
import App from '../App.vue'

document.addEventListener('DOMContentLoaded', () => {
  const app = new Vue({
    render: h => h(App)
  }).$mount('#app')
})
```

### Laravel (Vite with Vue)

```bash
npm install vue@next
npm install -D @vitejs/plugin-vue
```

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/js/app.js'],
            refresh: true,
        }),
        vue(),
    ],
});

// resources/js/app.js
import { createApp } from 'vue';
import App from './App.vue';

createApp(App).mount('#app');
```

---

## Image Handling

### Rails

```ruby
# In views
<%= image_tag 'logo.png' %>
<%= asset_path('logo.png') %>

# CSS
background-image: url(asset-path('logo.png'));

# Location
# app/assets/images/logo.png
```

### Laravel (Vite)

```blade
{{-- In views --}}
<img src="{{ Vite::asset('resources/images/logo.png') }}" alt="Logo">

{{-- Or using Vite directly in JS/CSS --}}
```

```javascript
// In JavaScript
import logo from '../images/logo.png'

// In CSS
background-image: url('../images/logo.png');

// Location
// resources/images/logo.png
```

---

## Cache Busting / Versioning

### Rails

```ruby
# Sprockets - automatic fingerprinting
# application-abc123.css

# Webpacker - automatic
# application-abc123.js
```

### Laravel (Vite)

```javascript
// Automatic in production builds
// app-abc123.js

// No configuration needed with @vite directive
```

### Laravel (Mix)

```javascript
// webpack.mix.js
mix.js('resources/js/app.js', 'public/js')
   .version();  // Adds version query string

// In views
<script src="{{ mix('js/app.js') }}"></script>
// Outputs: <script src="/js/app.js?id=abc123"></script>
```

---

## Environment-Specific Assets

### Rails

```ruby
# config/environments/production.rb
config.assets.compile = false
config.assets.digest = true

# config/environments/development.rb
config.assets.debug = true
config.assets.compile = true
```

### Laravel

```bash
# Development
npm run dev        # No minification, source maps

# Production
npm run build      # Minified, optimized
```

```javascript
// Conditional loading in JS
if (import.meta.env.DEV) {
    // Development only
}

if (import.meta.env.PROD) {
    // Production only
}
```

---

## Common Tasks

### Including Third-Party Libraries

**Rails (Webpacker):**
```bash
yarn add lodash
```
```javascript
import _ from 'lodash'
```

**Laravel (Vite):**
```bash
npm install lodash
```
```javascript
import _ from 'lodash'
```

### Extracting Vendor Code

**Rails (Webpacker):**
Automatic code splitting

**Laravel (Vite):**
Automatic code splitting (no config needed)

**Laravel (Mix):**
```javascript
mix.extract(['vue', 'axios'])
```

---

## Development Workflow

### Rails (Webpacker)

```bash
# Terminal 1: Rails server
rails server

# Terminal 2: Webpack dev server (hot reload)
bin/webpack-dev-server

# Or use Foreman
foreman start
```

### Laravel (Vite)

```bash
# Terminal 1: Laravel server
php artisan serve

# Terminal 2: Vite dev server (hot reload)
npm run dev

# Both processes needed for full hot reload
```

---

## Production Deployment

### Rails

```bash
# Precompile assets
RAILS_ENV=production rails assets:precompile

# Assets compiled to public/assets or public/packs
# Serve via web server (Nginx/Apache)
```

### Laravel

```bash
# Build assets
npm run build

# Assets compiled to public/build
# Commit build folder or build on server

# Option 1: Build locally, commit public/build
git add public/build -f

# Option 2: Build on server
npm ci
npm run build
```

---

## Remember

1. **Vite** (Laravel modern) is much faster than Webpack
2. **`@vite` directive** handles asset injection in Laravel
3. **Hot Module Replacement** works in both Webpacker and Vite
4. **`npm run dev`** for development, **`npm run build`** for production
5. **Rails**: Assets in `app/assets` or `app/javascript`
6. **Laravel**: Assets in `resources/css` and `resources/js`
7. **Both frameworks** support React, Vue, Tailwind out of the box
8. **Sprockets** is simpler but slower than modern bundlers
9. **Mix** is being phased out in favor of Vite (Laravel 9+)
10. **Cache busting** is automatic in both frameworks
