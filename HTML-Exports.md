# 🗺️ HTML Export Features

Laravel Atlas provides comprehensive HTML export capabilities that generate interactive, responsive dashboards for visualizing your Laravel application architecture.

## 🌟 Overview

The HTML export creates professional, interactive documentation perfect for:
- **Team Reviews** - Visual architecture presentations
- **Onboarding** - New developer orientation  
- **Documentation** - Living architecture documentation
- **Analysis** - Interactive component exploration

## ✨ Interactive Dashboard Features

### 🌓 Dark Mode Support
- **Light/Dark Toggle** - Seamless theme switching
- **System Preference** - Respects user's system theme
- **Persistent Choice** - Remembers user preference
- **Accessible** - WCAG compliant theme switching

### 📱 Responsive Design
- **Desktop Optimized** - Full sidebar navigation and detailed views
- **Tablet Friendly** - Collapsible sidebar with touch-friendly interface
- **Mobile Ready** - Stacked layout with easy navigation
- **Adaptive Layout** - Fluid design that works on any screen size

### 🧭 Component Navigation
- **Sidebar Navigation** - Easy access to all component types
- **Live Component Counts** - Real-time counts for each section
- **Smooth Scrolling** - Seamless navigation between sections
- **Section Highlights** - Active section indication

## 📊 Visual Components

### Rich Component Cards
Each component is displayed in a professional card layout:

```html
<div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 mb-6">
    <div class="flex items-center justify-between mb-4">
        <h3 class="text-xl font-semibold text-gray-900 dark:text-white">Component Name</h3>
        <span class="bg-blue-100 dark:bg-blue-900 text-blue-800 dark:text-blue-200 px-3 py-1 rounded-full text-sm">
            Component Type
        </span>
    </div>
    <p class="text-gray-600 dark:text-gray-300 mb-4">Component description and purpose</p>
    <!-- Detailed component information -->
</div>
```

### Collapsible Sections
- **Expandable Details** - Click to reveal detailed information
- **Organized Information** - Grouped by relevance and importance  
- **Performance Optimized** - Only loads visible content
- **Keyboard Accessible** - Full keyboard navigation support

### Modern Styling
- **Tailwind CSS** - Professional, consistent design system
- **Clean Typography** - Readable fonts and proper spacing
- **Professional Colors** - Carefully chosen color palette
- **Smooth Animations** - Subtle transitions and hover effects

## 🧱 Component Sections

The HTML export includes detailed sections for all 16 component types:

### Core Components
- **🧱 Models** - Eloquent models with relationships, attributes, and metadata
- **🛣️ Routes** - Application routes with middleware, controllers, and HTTP methods
- **🎮 Controllers** - Controllers with actions, dependencies, and middleware
- **🔧 Services** - Service classes with methods, dependencies, and flow analysis

### Communication Components
- **📢 Notifications** - Notification classes with channels, methods, and dependencies
- **⚡ Events** - Event classes with listeners, properties, and broadcasting
- **👂 Listeners** - Event listeners with handlers and queue configuration
- **👁️ Observers** - Model observers with lifecycle hooks

### Validation & Security
- **📋 Form Requests** - Form request validation with rules and authorization
- **🛡️ Middlewares** - HTTP middleware with parameters and flow patterns
- **🔐 Policies** - Authorization policies with methods and permissions
- **✅ Rules** - Custom validation rules with logic and dependencies

### Background Processing
- **⚙️ Jobs** - Queue jobs with handlers, dependencies, and configuration
- **💬 Commands** - Artisan commands with signatures, arguments, and options
- **🎯 Actions** - Single action controllers with invocation logic
- **🔄 Resources** - API resources with transformations and relationships

## 🚀 Usage Examples

### Basic HTML Export

```bash
# Generate complete HTML dashboard
php artisan atlas:export --format=html --output=public/docs/architecture.html

# Generate component-specific reports
php artisan atlas:export --type=models --format=html --output=public/docs/models.html
php artisan atlas:export --type=routes --format=html --output=public/docs/routes.html
php artisan atlas:export --type=services --format=html --output=public/docs/services.html
```

### Programmatic HTML Export

```php
use LaravelAtlas\Facades\Atlas;

// Generate complete HTML architecture report
$htmlReport = Atlas::export('all', 'html');
file_put_contents('public/reports/architecture.html', $htmlReport);

// Generate component-specific HTML reports
$components = ['models', 'routes', 'controllers', 'services'];

foreach ($components as $component) {
    $html = Atlas::export($component, 'html');
    file_put_contents("public/reports/{$component}.html", $html);
}
```

## 📋 HTML Document Structure

The generated HTML file includes:

### Professional Header
```html
<nav class="bg-white dark:bg-gray-800 shadow-lg">
    <div class="max-w-7xl mx-auto px-4">
        <div class="flex justify-between items-center py-4">
            <h1 class="text-2xl font-bold text-gray-900 dark:text-white">
                Project Name – Architecture Atlas
            </h1>
            <button id="theme-toggle" class="p-2 rounded-lg">
                <!-- Dark mode toggle icon -->
            </button>
        </div>
    </div>
</nav>
```

### Sidebar Navigation
```html
<aside class="w-64 bg-white dark:bg-gray-800 shadow-lg">
    <div class="p-4">
        <h2 class="text-lg font-semibold mb-4">Components</h2>
        <nav>
            <a href="#models" class="flex items-center justify-between p-2 rounded hover:bg-gray-100">
                <span>🧱 Models</span>
                <span class="bg-gray-200 text-gray-700 px-2 py-1 rounded text-sm">5</span>
            </a>
            <!-- More navigation items -->
        </nav>
    </div>
</aside>
```

### Component Sections
Each component type gets a dedicated section with:
- **Section Header** - Component type title and description
- **Component Cards** - Individual component details
- **Relationships** - Dependency and relationship visualization
- **Metadata** - Additional component information

## 🎨 Customization Options

### Theme Customization
The HTML export supports extensive customization:

```php
// Custom theme configuration
'export' => [
    'html' => [
        'theme' => 'custom',
        'dark_mode_default' => true,
        'primary_color' => '#3b82f6',
        'accent_color' => '#10b981',
    ],
],
```

### Template Customization
You can customize the HTML templates:

- **Layout Template** - `resources/views/exports/layout.blade.php`
- **Component Cards** - `resources/views/exports/partials/`
- **Navigation** - `resources/views/exports/navigation.blade.php`

### JavaScript Features
The HTML export includes interactive JavaScript:

```javascript
// Dark mode toggle
function toggleDarkMode() {
    document.documentElement.classList.toggle('dark');
    localStorage.setItem('theme', isDark ? 'light' : 'dark');
}

// Smooth scrolling navigation
function scrollToSection(sectionId) {
    document.getElementById(sectionId).scrollIntoView({
        behavior: 'smooth',
        block: 'start'
    });
}
```

## 🔄 CI/CD Integration

### Automated Documentation Generation

```yaml
# GitHub Actions example
- name: Generate Architecture Documentation
  run: |
    php artisan atlas:export --format=html --output=public/docs/architecture.html
    php artisan atlas:export --type=models --format=html --output=public/docs/models.html
    php artisan atlas:export --type=api --format=html --output=public/docs/api.html

- name: Deploy Documentation
  run: |
    cp public/docs/*.html /var/www/html/docs/
```

### Team Integration

```bash
# Generate documentation for team reviews
php artisan atlas:export --format=html --output=team-docs/architecture-$(date +%Y-%m-%d).html

# Generate component-specific documentation
php artisan atlas:export --type=models --format=html --output=team-docs/models.html
php artisan atlas:export --type=services --format=html --output=team-docs/services.html
```

## 📊 Sample HTML Output

The generated HTML file provides:

1. **Self-contained Document** - No external dependencies except Tailwind CDN
2. **Professional Appearance** - Enterprise-ready styling and layout
3. **Interactive Features** - Dark mode, navigation, collapsible sections
4. **Comprehensive Coverage** - All component types with detailed information
5. **Mobile Responsive** - Works perfectly on all device sizes
6. **Accessibility** - WCAG compliant with keyboard navigation

## 🔗 Related Documentation

- [📊 Export Formats](Export-Formats) - Compare HTML with PDF and JSON formats
- [🧩 Components](Components) - Detailed component type documentation
- [💡 Examples](Examples) - HTML export examples and use cases
- [⚙️ Configuration](Configuration) - HTML export configuration options

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
