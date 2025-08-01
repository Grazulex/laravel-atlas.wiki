# ⚡ Advanced Usage Patterns

This guide covers advanced usage patterns and techniques for Laravel Atlas, including programmatic generation, custom analysis, and integration with complex workflows.

## 🚀 Programmatic API Usage

### Advanced Facade Methods

```php
use LaravelAtlas\Facades\Atlas;

// Scan multiple component types
$components = Atlas::scan(['models', 'routes', 'services'], [
    'include_dependencies' => true,
    'detailed_analysis' => true,
    'max_depth' => 15,
]);

// Conditional scanning based on environment
$scanOptions = app()->environment('production') 
    ? ['max_depth' => 5, 'include_vendors' => false]
    : ['max_depth' => 15, 'include_vendors' => true];

$data = Atlas::scan('all', $scanOptions);

// Export with custom naming
$timestamp = now()->format('Y-m-d-H-i-s');
$filename = "architecture-analysis-{$timestamp}";

$htmlReport = Atlas::export('all', 'html');
file_put_contents("reports/{$filename}.html", $htmlReport);
```

### Batch Processing

```php
// Generate reports for multiple environments
$environments = ['development', 'staging', 'production'];

foreach ($environments as $env) {
    config(['atlas.analysis.include_vendors' => $env !== 'production']);
    config(['atlas.analysis.max_depth' => $env === 'production' ? 5 : 15]);
    
    $report = Atlas::export('all', 'html');
    file_put_contents("reports/architecture-{$env}.html", $report);
    
    $data = Atlas::export('all', 'json');
    file_put_contents("data/architecture-{$env}.json", $data);
}
```

## 🔍 Custom Analysis Patterns

### Component Filtering

```php
// Analyze only specific namespaces
$modelsData = Atlas::scan('models', [
    'namespace_filter' => 'App\\Models\\Admin',
    'include_relationships' => true,
]);

// Filter by naming patterns
$servicesData = Atlas::scan('services', [
    'name_pattern' => '*Service',
    'exclude_pattern' => 'Test*',
]);

// Analyze by file age
$recentControllers = Atlas::scan('controllers', [
    'modified_after' => now()->subDays(30),
    'include_actions' => true,
]);
```

### Dependency Analysis

```php
// Deep dependency analysis
$dependencyMap = [];
$services = Atlas::scan('services', ['include_dependencies' => true]);

foreach ($services['data'] as $service) {
    $serviceName = $service['name'];
    $dependencies = $service['dependencies'] ?? [];
    
    $dependencyMap[$serviceName] = [
        'direct_dependencies' => $dependencies,
        'complexity_score' => $this->calculateComplexity($service),
        'coupling_level' => count($dependencies),
    ];
}

// Detect circular dependencies
$circularDeps = $this->detectCircularDependencies($dependencyMap);
```

## 📊 Advanced Export Patterns

### Multi-Format Generation

```php
class ArchitectureReportGenerator
{
    public function generateComprehensiveReport(): array
    {
        $reports = [];
        $timestamp = now()->format('Y-m-d-H-i-s');
        
        // Generate complete architecture analysis
        $components = ['models', 'routes', 'controllers', 'services', 
                      'events', 'jobs', 'notifications', 'middlewares'];
        
        foreach ($components as $component) {
            $reports[$component] = [
                'html' => Atlas::export($component, 'html'),
                'json' => Atlas::export($component, 'json'),
                'pdf' => Atlas::export($component, 'pdf'),
            ];
            
            // Save to organized directory structure
            $this->saveReports($component, $reports[$component], $timestamp);
        }
        
        // Generate overview dashboard
        $reports['overview'] = [
            'html' => Atlas::export('all', 'html'),
            'pdf' => Atlas::export('all', 'pdf'),
        ];
        
        return $reports;
    }
    
    private function saveReports(string $component, array $formats, string $timestamp): void
    {
        foreach ($formats as $format => $content) {
            $path = "architecture/{$timestamp}/{$component}.{$format}";
            $this->ensureDirectoryExists(dirname($path));
            file_put_contents($path, $content);
        }
    }
}
```

### Custom Export Templates

```php
// Custom HTML template for specific use cases
class CustomHtmlExporter
{
    public function generateCustomReport(array $data): string
    {
        $template = view('custom.architecture-template', [
            'data' => $data,
            'timestamp' => now(),
            'project' => config('app.name'),
            'custom_metrics' => $this->calculateCustomMetrics($data),
        ]);
        
        return $template->render();
    }
    
    private function calculateCustomMetrics(array $data): array
    {
        return [
            'total_components' => array_sum(array_column($data, 'count')),
            'complexity_score' => $this->calculateComplexityScore($data),
            'maintainability_index' => $this->calculateMaintainability($data),
        ];
    }
}
```

## 🔧 Integration Patterns

### Artisan Command Integration

```php
// Custom Artisan command for advanced analysis
class AdvancedArchitectureAnalysis extends Command
{
    protected $signature = 'atlas:advanced-analysis 
                           {--component=all : Component type to analyze}
                           {--depth=10 : Analysis depth}
                           {--format=html : Export format}
                           {--output= : Output file path}
                           {--profile : Enable profiling}';
    
    protected $description = 'Advanced architecture analysis with custom options';
    
    public function handle(): int
    {
        $this->info('Starting advanced architecture analysis...');
        
        $component = $this->option('component');
        $depth = (int) $this->option('depth');
        $format = $this->option('format');
        $profile = $this->option('profile');
        
        if ($profile) {
            $this->enableProfiling();
        }
        
        $options = [
            'max_depth' => $depth,
            'include_dependencies' => true,
            'detailed_analysis' => true,
        ];
        
        $startTime = microtime(true);
        $data = Atlas::scan($component, $options);
        $analysisTime = microtime(true) - $startTime;
        
        $this->info("Analysis completed in {$analysisTime}s");
        $this->info("Found {$data['count']} components");
        
        // Generate export
        $export = Atlas::export($component, $format);
        
        $outputPath = $this->option('output') ?: $this->getDefaultOutputPath($component, $format);
        file_put_contents($outputPath, $export);
        
        $this->info("Report saved to: {$outputPath}");
        
        if ($profile) {
            $this->displayProfilingResults();
        }
        
        return self::SUCCESS;
    }
}
```

### Event-Driven Analysis

```php
// Listen for model changes and trigger analysis
class ModelChangeListener
{
    public function handle(ModelSaved $event): void
    {
        if ($this->shouldTriggerAnalysis($event)) {
            dispatch(new AnalyzeArchitectureJob([
                'trigger' => 'model_change',
                'model' => get_class($event->model),
                'components' => ['models', 'relationships'],
            ]));
        }
    }
    
    private function shouldTriggerAnalysis(ModelSaved $event): bool
    {
        return $event->model->wasRecentlyCreated || 
               $event->model->wasChanged(['relationships', 'attributes']);
    }
}

class AnalyzeArchitectureJob implements ShouldQueue
{
    public function handle(): void
    {
        $modelsData = Atlas::scan('models', [
            'include_relationships' => true,
            'track_changes' => true,
        ]);
        
        $this->storeAnalysisResults($modelsData);
        $this->notifyIfArchitectureChanged($modelsData);
    }
}
```

## 📈 Performance Optimization

### Caching Strategies

```php
class CachedAtlasAnalysis
{
    private const CACHE_TTL = 3600; // 1 hour
    
    public function getCachedAnalysis(string $component, array $options = []): array
    {
        $cacheKey = $this->generateCacheKey($component, $options);
        
        return Cache::remember($cacheKey, self::CACHE_TTL, function () use ($component, $options) {
            return Atlas::scan($component, $options);
        });
    }
    
    public function invalidateCache(string $component = null): void
    {
        if ($component) {
            Cache::forget($this->generateCacheKey($component));
        } else {
            Cache::tags(['atlas-analysis'])->flush();
        }
    }
    
    private function generateCacheKey(string $component, array $options = []): string
    {
        $optionsHash = md5(serialize($options));
        return "atlas.analysis.{$component}.{$optionsHash}";
    }
}
```

### Chunked Processing

```php
class ChunkedArchitectureAnalysis
{
    public function analyzeInChunks(array $components, int $chunkSize = 5): array
    {
        $results = [];
        $chunks = array_chunk($components, $chunkSize);
        
        foreach ($chunks as $chunk) {
            $chunkResults = [];
            
            foreach ($chunk as $component) {
                $chunkResults[$component] = Atlas::scan($component, [
                    'optimize_memory' => true,
                    'chunk_processing' => true,
                ]);
                
                // Force garbage collection between components
                gc_collect_cycles();
            }
            
            $results = array_merge($results, $chunkResults);
            
            // Small delay between chunks to prevent resource exhaustion
            usleep(100000); // 0.1 seconds
        }
        
        return $results;
    }
}
```

## 🧪 Testing Integration

### Architecture Test Automation

```php
class AutomatedArchitectureTests
{
    public function runCompleteArchitectureValidation(): array
    {
        $results = [];
        
        // Test all component types
        $components = ['models', 'routes', 'controllers', 'services'];
        
        foreach ($components as $component) {
            $results[$component] = $this->validateComponent($component);
        }
        
        // Test cross-component relationships
        $results['relationships'] = $this->validateRelationships();
        
        // Test architecture patterns
        $results['patterns'] = $this->validateArchitecturePatterns();
        
        return $results;
    }
    
    private function validateComponent(string $component): array
    {
        $data = Atlas::scan($component, ['include_dependencies' => true]);
        
        return [
            'component_count' => $data['count'],
            'naming_conventions' => $this->checkNamingConventions($data),
            'dependency_violations' => $this->checkDependencyViolations($data),
            'complexity_issues' => $this->checkComplexity($data),
        ];
    }
}
```

## 🔄 Workflow Automation

### CI/CD Pipeline Integration

```php
class ContinuousArchitectureMonitoring
{
    public function generatePipelineReports(): void
    {
        $reports = [
            'models' => $this->analyzeModelChanges(),
            'routes' => $this->analyzeRouteChanges(),
            'complexity' => $this->analyzeComplexityTrends(),
            'dependencies' => $this->analyzeDependencyChanges(),
        ];
        
        $this->storeReports($reports);
        $this->generateMetrics($reports);
        $this->notifyIfThresholdsExceeded($reports);
    }
    
    private function analyzeModelChanges(): array
    {
        $current = Atlas::scan('models', ['include_relationships' => true]);
        $previous = $this->getPreviousAnalysis('models');
        
        return [
            'new_models' => $this->findNewComponents($current, $previous),
            'removed_models' => $this->findRemovedComponents($current, $previous),
            'relationship_changes' => $this->findRelationshipChanges($current, $previous),
        ];
    }
}
```

## 🔗 Related Documentation

- [🧩 Components](Components) - Understanding component types for advanced usage
- [⚙️ Configuration](Configuration) - Advanced configuration options
- [🧪 Testing Architecture](Testing-Architecture) - Testing integration patterns
- [💡 Examples](Examples) - Practical examples of advanced usage

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
