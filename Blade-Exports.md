# 🌿 Blade Export Features

Laravel Atlas provides Blade template export capabilities that generate Laravel-native view files for seamless integration with your application.

## 🌟 Overview

The Blade export creates native Laravel Blade templates perfect for:
- **In-App Documentation** - Serve architecture docs directly from your Laravel app
- **Dynamic Views** - Server-side rendered documentation with real-time data
- **Custom Integration** - Extend and customize using Blade directives
- **Laravel Ecosystem** - Full compatibility with Laravel's templating engine

## ✨ Key Features

### 🌿 Native Laravel Integration
- **Blade Syntax** - Standard Laravel Blade template syntax
- **Directive Support** - Use `@if`, `@foreach`, `@include` and all Blade directives
- **Component Compatible** - Works with Laravel components and slots
- **Layout Inheritance** - Extend your existing layouts with `@extends`

### 🔄 Server-Side Rendering
- **Dynamic Content** - Serve fresh documentation from your routes
- **Authentication** - Protect documentation with middleware
- **Caching** - Use Laravel's view caching for performance
- **Localization** - Support multiple languages with `@lang`

### 🎨 Customizable Templates
- **Template Override** - Customize the base template
- **Section Extraction** - Extract specific sections as partials
- **Component Slots** - Use named slots for flexible layouts
- **Yield & Stack** - Full support for Blade's content injection

## 🚀 Usage Examples

### Basic Blade Export

```bash
# Generate complete Blade documentation
php artisan atlas:export --format=blade --output=resources/views/docs/architecture.blade.php

# Generate component-specific Blade templates
php artisan atlas:export --type=models --format=blade --output=resources/views/docs/models.blade.php
php artisan atlas:export --type=routes --format=blade --output=resources/views/docs/routes.blade.php
php artisan atlas:export --type=services --format=blade --output=resources/views/docs/services.blade.php
```

### Programmatic Blade Export

```php
use LaravelAtlas\Facades\Atlas;

// Generate complete Blade architecture documentation
$bladeContent = Atlas::export('all', 'blade');
file_put_contents(resource_path('views/docs/architecture.blade.php'), $bladeContent);

// Generate component-specific Blade templates
$components = ['models', 'routes', 'controllers', 'services'];

foreach ($components as $component) {
    $blade = Atlas::export($component, 'blade');
    file_put_contents(resource_path("views/docs/{$component}.blade.php"), $blade);
}
```

### Serving Blade Documentation

```php
// routes/web.php
use Illuminate\Support\Facades\Route;

// Serve the architecture documentation
Route::get('/docs/architecture', function () {
    return view('docs.architecture');
})->middleware('auth')->name('docs.architecture');

// Component-specific documentation
Route::get('/docs/{component}', function ($component) {
    $allowed = ['models', 'routes', 'controllers', 'services'];

    if (!in_array($component, $allowed)) {
        abort(404);
    }

    return view("docs.{$component}");
})->middleware('auth')->name('docs.component');
```

## 📋 Template Structure

The generated Blade file includes:

### Professional Header
```blade
<nav class="bg-white dark:bg-gray-800 shadow-lg">
    <div class="max-w-7xl mx-auto px-4">
        <div class="flex justify-between items-center py-4">
            <h1 class="text-2xl font-bold text-gray-900 dark:text-white">
                {{ $project_name ?? 'Laravel Project' }} - Architecture Atlas
            </h1>
            <button id="theme-toggle" class="p-2 rounded-lg">
                <!-- Dark mode toggle -->
            </button>
        </div>
    </div>
</nav>
```

### Sidebar Navigation
```blade
<aside class="w-64 bg-white dark:bg-gray-800 shadow-lg">
    <div class="p-4">
        <h2 class="text-lg font-semibold mb-4">Components</h2>
        <nav>
            @foreach($sections as $section => $count)
                <a href="#{{ $section }}" class="flex items-center justify-between p-2 rounded hover:bg-gray-100">
                    <span>{{ ucfirst($section) }}</span>
                    <span class="bg-gray-200 text-gray-700 px-2 py-1 rounded text-sm">{{ $count }}</span>
                </a>
            @endforeach
        </nav>
    </div>
</aside>
```

### Component Sections
```blade
@foreach($models as $model)
    <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 mb-6">
        <div class="flex items-center justify-between mb-4">
            <h3 class="text-xl font-semibold text-gray-900 dark:text-white">
                {{ $model['name'] }}
            </h3>
            <span class="bg-blue-100 dark:bg-blue-900 text-blue-800 dark:text-blue-200 px-3 py-1 rounded-full text-sm">
                Eloquent Model
            </span>
        </div>

        @if(isset($model['attributes']) && count($model['attributes']) > 0)
            <div class="mt-4">
                <h4 class="font-medium text-gray-700 dark:text-gray-300 mb-2">Attributes</h4>
                <ul class="list-disc list-inside text-gray-600 dark:text-gray-400">
                    @foreach($model['attributes'] as $attribute)
                        <li>{{ $attribute['name'] }}: {{ $attribute['type'] }}</li>
                    @endforeach
                </ul>
            </div>
        @endif
    </div>
@endforeach
```

## 🎨 Customization Options

### Extending Base Layout

```blade
{{-- resources/views/docs/architecture.blade.php --}}
@extends('layouts.app')

@section('content')
    {{-- Atlas-generated content here --}}
@endsection
```

### Custom Styling

```php
// config/atlas.php
'export' => [
    'blade' => [
        'template' => 'atlas::exports.layout',
        'extend_layout' => 'layouts.app',
        'content_section' => 'content',
    ],
],
```

### Partial Extraction

```bash
# Generate individual component partials
php artisan atlas:export --type=models --format=blade --output=resources/views/partials/atlas/models.blade.php
php artisan atlas:export --type=routes --format=blade --output=resources/views/partials/atlas/routes.blade.php
```

Then use in your views:

```blade
{{-- resources/views/dashboard.blade.php --}}
@extends('layouts.app')

@section('content')
    <div class="container">
        <h1>Application Architecture</h1>

        <section id="models">
            @include('partials.atlas.models')
        </section>

        <section id="routes">
            @include('partials.atlas.routes')
        </section>
    </div>
@endsection
```

## 🔄 CI/CD Integration

### Automated Template Generation

```yaml
# GitHub Actions example
- name: Generate Blade Documentation
  run: |
    php artisan atlas:export --format=blade --output=resources/views/docs/architecture.blade.php
    php artisan atlas:export --type=models --format=blade --output=resources/views/docs/models.blade.php

- name: Commit Generated Views
  run: |
    git add resources/views/docs/
    git commit -m "Update architecture documentation" || echo "No changes"
```

### Pre-deployment Hook

```bash
#!/bin/bash
# scripts/generate-docs.sh

echo "Generating Blade documentation..."
php artisan atlas:export --format=blade --output=resources/views/docs/architecture.blade.php

echo "Clearing view cache..."
php artisan view:clear

echo "Documentation generated successfully!"
```

## 📊 Blade vs HTML Comparison

| Feature | Blade | HTML |
|---------|-------|------|
| **Laravel Native** | ✅ | ❌ |
| **Directive Support** | ✅ | ❌ |
| **Server Rendering** | ✅ | ❌ |
| **Standalone File** | ❌ | ✅ |
| **External Sharing** | ❌ | ✅ |
| **Dynamic Data** | ✅ | ❌ |
| **Authentication** | ✅ | ❌ |
| **Caching** | ✅ | ✅ |

## 🔗 Related Documentation

- [📊 Export Formats](Export-Formats) - Compare all export formats
- [🗺️ HTML Exports](HTML-Exports) - HTML export features
- [⚙️ Configuration](Configuration) - Blade export configuration
- [💡 Examples](Examples) - Blade export examples

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
