# 💡 Examples Collection

This section contains working examples demonstrating how to use Laravel Atlas with all currently implemented features.

## 🧩 Available Component Types

Laravel Atlas currently supports **20 component types**:

- **models** - Eloquent models with relationships and metadata
- **routes** - Application routes with middleware and controller information
- **commands** - Artisan commands with signatures and descriptions
- **services** - Application service classes with methods and dependencies
- **notifications** - Laravel notification classes with channels and methods  
- **middlewares** - HTTP middleware with parameters and dependencies
- **form_requests** - Form request validation classes with rules and authorization
- **events** - Laravel event classes with their properties and methods
- **controllers** - Application controllers with their actions and dependencies
- **resources** - API resource classes with their transformations
- **jobs** - Queue job classes with their handles and dependencies
- **actions** - Single action controllers and action classes
- **policies** - Authorization policy classes with their methods
- **rules** - Custom validation rule classes
- **listeners** - Event listener classes with their handlers
- **observers** - Model observer classes with their lifecycle hooks
- **schedules** - Scheduled tasks with their frequency and target
- **livewire** - Livewire components with their properties, actions, events, models, routes and embedding views
- **inertia** - Inertia pages with the controllers rendering them, their props, models and routes
- **schema** - Database tables, columns, indexes and foreign keys read from the migrations, with a Mermaid ERD

## 📂 Examples Overview

### 🚀 Basic Usage Examples
- **Basic Usage** - Simple scanning and exporting
- **Complete Application Map** - Generate comprehensive application documentation

### 🧪 Testing & Validation
- **Testing Example** - **NEW** Architecture testing and validation

### 📊 Export Format Examples  
- **HTML Export Example** - Interactive HTML dashboard generation
- **PDF Export Example** - Professional PDF report generation

### 🔍 Component-Specific Examples
- **Models Analysis** - Detailed model mapping with relationships
- **Routes Analysis** - Route mapping with middleware information
- **Commands Analysis** - Artisan command analysis
- **Services Analysis** - Service class mapping with dependencies
- **Notifications Analysis** - Notification mapping with channels
- **Middlewares Analysis** - Middleware analysis with parameters
- **Form Requests Analysis** - Form request validation mapping
- **Events Analysis** - Event class mapping with listeners
- **Controllers Analysis** - Controller mapping with actions
- **Jobs Analysis** - Job class mapping with queue configuration

## 📊 Export Formats

All examples demonstrate the **3 available export formats**:

- **JSON** - Machine-readable data format for API integration
- **HTML** - Interactive dashboard with dark mode and responsive design
- **PDF** - Professional documentation suitable for presentations and reports

## 🚀 Quick Start Commands

### Complete Architecture Analysis

```bash
# Generate JSON output for all components
php artisan atlas:export --format=json

# Generate interactive HTML dashboard
php artisan atlas:export --format=html --output=docs/architecture.html

# Generate professional PDF documentation
php artisan atlas:export --format=pdf --output=docs/architecture.pdf
```

### Component-Specific Analysis

```bash
# Models analysis
php artisan atlas:export --type=models --format=html --output=docs/models.html
php artisan atlas:export --type=models --format=json --output=docs/models.json
php artisan atlas:export --type=models --format=pdf --output=docs/models.pdf

# Routes analysis
php artisan atlas:export --type=routes --format=html --output=docs/routes.html
php artisan atlas:export --type=routes --format=json --output=docs/routes.json

# Services analysis
php artisan atlas:export --type=services --format=html --output=docs/services.html
php artisan atlas:export --type=services --format=pdf --output=docs/services.pdf

# Controllers analysis
php artisan atlas:export --type=controllers --format=html --output=docs/controllers.html

# Jobs analysis
php artisan atlas:export --type=jobs --format=pdf --output=docs/jobs.pdf

# Commands analysis
php artisan atlas:export --type=commands --format=pdf --output=docs/commands.pdf

# Notifications analysis
php artisan atlas:export --type=notifications --format=json --output=docs/notifications.json

# Middlewares analysis
php artisan atlas:export --type=middlewares --format=pdf --output=docs/middlewares.pdf

# Form requests analysis
php artisan atlas:export --type=form_requests --format=html --output=docs/form-requests.html

# Events analysis
php artisan atlas:export --type=events --format=json --output=docs/events.json
```

## 💻 Programmatic Examples

### Basic Usage

```php
<?php

use LaravelAtlas\Facades\Atlas;

// Simple component scanning
$models = Atlas::scan('models');
$routes = Atlas::scan('routes');
$services = Atlas::scan('services');

// Generate exports
$htmlReport = Atlas::export('all', 'html');
$jsonData = Atlas::export('models', 'json');
$pdfDoc = Atlas::export('routes', 'pdf');

// Save to files
file_put_contents('public/atlas/dashboard.html', $htmlReport);
file_put_contents('storage/atlas/models.json', $jsonData);
file_put_contents('docs/routes.pdf', $pdfDoc);
```

### Complete Analysis

```php
<?php

use LaravelAtlas\Facades\Atlas;

// Generate comprehensive application documentation
$components = [
    'models', 'routes', 'commands', 'services', 
    'notifications', 'middlewares', 'form_requests',
    'events', 'controllers', 'jobs'
];

foreach ($components as $type) {
    $data = Atlas::scan($type);
    $html = Atlas::export($type, 'html');
    $json = Atlas::export($type, 'json');
    
    file_put_contents("docs/{$type}.html", $html);
    file_put_contents("storage/atlas/{$type}.json", $json);
}

// Generate complete architecture overview
$completeHtml = Atlas::export('all', 'html');
$completePdf = Atlas::export('all', 'pdf');

file_put_contents('public/architecture.html', $completeHtml);
file_put_contents('docs/architecture.pdf', $completePdf);
```

### Testing Integration

```php
<?php

use LaravelAtlas\Facades\Atlas;

// Architecture testing example
class ArchitectureTest extends TestCase
{
    public function test_models_follow_naming_convention()
    {
        $models = Atlas::scan('models');
        
        foreach ($models as $model) {
            $this->assertStringEndsWith('Model', $model['name']);
        }
    }
    
    public function test_all_routes_have_middleware()
    {
        $routes = Atlas::scan('routes');
        
        foreach ($routes as $route) {
            $this->assertNotEmpty($route['middleware']);
        }
    }
    
    public function test_services_have_documentation()
    {
        $services = Atlas::scan('services');
        
        foreach ($services as $service) {
            $this->assertNotEmpty($service['description']);
        }
    }
}
```

## 🔄 Working with Examples

All examples in this collection are tested and work with the current implementation. They demonstrate real functionality without referencing unimplemented features.

### Running Examples

Make sure to run examples from the root directory of your Laravel application where Laravel Atlas is installed:

```bash
# Install Laravel Atlas
composer require grazulex/laravel-atlas --dev

# Run any CLI command
php artisan atlas:export --help

# Use programmatic API in your code
$models = Atlas::scan('models');
```

## 🎯 Use Case Examples

### Code Documentation

```bash
# Generate complete architecture documentation
php artisan atlas:export --format=html --output=public/docs/architecture.html
php artisan atlas:export --format=pdf --output=docs/architecture-report.pdf
```

### Team Onboarding

```bash
# Generate interactive dashboard for new developers
php artisan atlas:export --format=html --output=public/onboarding/architecture.html
```

### Architecture Reviews

```bash
# Generate component-specific analysis
php artisan atlas:export --type=models --format=html --output=reviews/models.html
php artisan atlas:export --type=services --format=pdf --output=reviews/services.pdf
```

### API Documentation

```bash
# Generate route and controller documentation
php artisan atlas:export --type=routes --format=json --output=api/routes.json
php artisan atlas:export --type=controllers --format=html --output=api/controllers.html
```

## 🔗 Related Documentation

- [📖 Getting Started](Getting-Started) - Installation and setup
- [📊 Export Formats](Export-Formats) - Detailed format documentation
- [🧩 Components](Components) - Component types reference
- [🗺️ HTML Exports](HTML-Exports) - Interactive dashboard features
- [🧪 Testing Architecture](Testing-Architecture) - Architecture validation

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
