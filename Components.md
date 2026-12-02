# 🧩 Component Types

Laravel Atlas analyzes 20 different component types in your Laravel application. This guide provides detailed information about each component type and what Atlas discovers.

## 🧱 Models

**Purpose**: Analyze Eloquent models and their relationships

### What Atlas Discovers

- **Basic Information**
  - Model class name and namespace
  - File path and location
  - Table name (if specified)
  - Primary key configuration

- **Attributes**
  - Fillable attributes
  - Guarded attributes
  - Casts configuration
  - Dates configuration
  - Hidden attributes

- **Relationships**
  - hasOne, hasMany relationships
  - belongsTo, belongsToMany relationships
  - morphTo, morphMany relationships
  - Relationship target models

- **Additional Features**
  - Observers (if registered)
  - Factories (if available)
  - Scopes (global and local)
  - Mutators and accessors

### Usage Examples

```bash
# Generate models documentation
php artisan atlas:export --type=models --format=html --output=docs/models.html
```

```php
// Programmatic analysis
$modelsData = Atlas::scan('models', [
    'include_relationships' => true,
    'include_observers' => true,
    'include_factories' => true,
]);
```

## 🛣️ Routes

**Purpose**: Map application routes and their configuration

### What Atlas Discovers

- **Route Information**
  - HTTP methods (GET, POST, PUT, DELETE, etc.)
  - URI patterns and parameters
  - Route names
  - Action (controller@method or closure)

- **Middleware**
  - Route-specific middleware
  - Group middleware
  - Middleware parameters

- **Route Groups**
  - Prefix configuration
  - Namespace configuration
  - Middleware groups

- **Controllers**
  - Controller class references
  - Controller methods
  - Resource controller routes

### Usage Examples

```bash
# Generate routes documentation
php artisan atlas:export --type=routes --format=pdf --output=docs/routes.pdf
```

```php
// Programmatic analysis
$routesData = Atlas::scan('routes', [
    'include_middleware' => true,
    'include_controllers' => true,
    'group_by_prefix' => true,
]);
```

## 💬 Commands

**Purpose**: Document Artisan commands and their configuration

### What Atlas Discovers

- **Command Information**
  - Command signature
  - Command name
  - Description
  - Hidden status

- **Arguments and Options**
  - Required arguments
  - Optional arguments
  - Command options
  - Default values

- **Command Flow**
  - Dependencies
  - Called services
  - File operations

### Usage Examples

```bash
# Generate commands documentation
php artisan atlas:export --type=commands --format=json --output=api/commands.json
```

```php
// Programmatic analysis
$commandsData = Atlas::scan('commands', [
    'include_signatures' => true,
    'include_descriptions' => true,
]);
```

## 🔧 Services

**Purpose**: Analyze service classes and their dependencies

### What Atlas Discovers

- **Service Information**
  - Class name and namespace
  - File location
  - Service dependencies

- **Methods**
  - Public methods
  - Method parameters
  - Return types

- **Dependencies**
  - Constructor dependencies
  - Injected services
  - External dependencies

- **Design Patterns**
  - Service interfaces
  - Implementation patterns

### Usage Examples

```bash
# Generate services documentation
php artisan atlas:export --type=services --format=html --output=docs/services.html
```

```php
// Programmatic analysis
$servicesData = Atlas::scan('services', [
    'include_dependencies' => true,
    'include_methods' => true,
]);
```

## 📢 Notifications

**Purpose**: Map notification classes and their channels

### What Atlas Discovers

- **Notification Information**
  - Notification class name
  - File location
  - Purpose and usage

- **Channels**
  - Available channels (mail, database, slack, etc.)
  - Channel-specific configuration
  - Custom channels

- **Methods**
  - toMail, toDatabase methods
  - Via method configuration
  - Routing methods

- **Dependencies**
  - Required services
  - External integrations

### Usage Examples

```bash
# Generate notifications documentation
php artisan atlas:export --type=notifications --format=pdf --output=docs/notifications.pdf
```

```php
// Programmatic analysis
$notificationsData = Atlas::scan('notifications', [
    'include_channels' => true,
    'include_flow' => true,
]);
```

## 🛡️ Middlewares

**Purpose**: Analyze HTTP middleware and their configuration

### What Atlas Discovers

- **Middleware Information**
  - Middleware class name
  - File location
  - Registration in kernel

- **Parameters**
  - Middleware parameters
  - Configuration options
  - Parameter validation

- **Dependencies**
  - Service dependencies
  - External services
  - Configuration dependencies

- **Flow Analysis**
  - Before/after logic
  - Termination handling
  - Exception handling

### Usage Examples

```bash
# Generate middlewares documentation
php artisan atlas:export --type=middlewares --format=html --output=docs/middlewares.html
```

```php
// Programmatic analysis
$middlewaresData = Atlas::scan('middlewares', [
    'include_parameters' => true,
    'include_dependencies' => true,
]);
```

## 📋 Form Requests

**Purpose**: Document form request validation classes

### What Atlas Discovers

- **Request Information**
  - Form request class name
  - File location
  - Usage context

- **Validation Rules**
  - Rules method content
  - Field validation rules
  - Custom validation rules

- **Authorization**
  - Authorize method logic
  - Permission checks
  - User authorization

- **Additional Methods**
  - Messages customization
  - Attributes customization
  - After validation hooks

### Usage Examples

```bash
# Generate form requests documentation
php artisan atlas:export --type=form_requests --format=json --output=api/form-requests.json
```

```php
// Programmatic analysis
$formRequestsData = Atlas::scan('form_requests', [
    'include_rules' => true,
    'include_authorization' => true,
    'include_attributes' => true,
]);
```

## ⚡ Events

**Purpose**: Analyze Laravel event classes and their listeners

### What Atlas Discovers

- **Event Information**
  - Event class name and namespace
  - File location and structure
  - Event properties and data

- **Listeners**
  - Associated event listeners
  - Listener classes and methods
  - Queue configuration for listeners

- **Broadcasting**
  - Broadcast channels
  - Broadcasting configuration
  - Real-time event handling

- **Properties**
  - Public event properties
  - Event data structure
  - Serialization configuration

### Usage Examples

```bash
# Generate events documentation
php artisan atlas:export --type=events --format=html --output=docs/events.html
```

```php
// Programmatic analysis
$eventsData = Atlas::scan('events', [
    'include_listeners' => true,
    'include_properties' => true,
]);
```

## 🎮 Controllers

**Purpose**: Map application controllers and their actions

### What Atlas Discovers

- **Controller Information**
  - Controller class name and namespace
  - File location and structure
  - Parent controller inheritance

- **Actions**
  - Controller methods and actions
  - Route bindings
  - Parameter requirements

- **Middleware**
  - Controller middleware
  - Action-specific middleware
  - Middleware parameters

- **Dependencies**
  - Constructor dependencies
  - Action dependencies
  - Service injections

### Usage Examples

```bash
# Generate controllers documentation
php artisan atlas:export --type=controllers --format=pdf --output=docs/controllers.pdf
```

```php
// Programmatic analysis
$controllersData = Atlas::scan('controllers', [
    'include_actions' => true,
    'include_dependencies' => true,
]);
```

## 🔄 Resources

**Purpose**: Analyze API resource classes and transformations

### What Atlas Discovers

- **Resource Information**
  - Resource class name and namespace
  - File location and structure
  - Resource type (single/collection)

- **Transformations**
  - toArray method implementation
  - Data transformation logic
  - Conditional fields

- **Relationships**
  - Related resource classes
  - Resource relationships
  - Nested resource handling

### Usage Examples

```bash
# Generate resources documentation
php artisan atlas:export --type=resources --format=html --output=docs/resources.html
```

## ⚙️ Jobs

**Purpose**: Map queue job classes and their configuration

### What Atlas Discovers

- **Job Information**
  - Job class name and namespace
  - File location and structure
  - Job purpose and functionality

- **Queue Configuration**
  - Queue name and connection
  - Job priority and delay
  - Retry configuration

- **Dependencies**
  - Constructor dependencies
  - Service injections
  - External service usage

- **Handler Logic**
  - Handle method implementation
  - Job processing logic
  - Error handling

### Usage Examples

```bash
# Generate jobs documentation
php artisan atlas:export --type=jobs --format=json --output=api/jobs.json
```

```php
// Programmatic analysis
$jobsData = Atlas::scan('jobs', [
    'include_methods' => true,
    'include_properties' => true,
    'include_trait_methods' => false,
]);
```

## 🎯 Actions

**Purpose**: Analyze single action controllers and action classes

### What Atlas Discovers

- **Action Information**
  - Action class name and namespace
  - File location and structure
  - Single responsibility implementation

- **Invocation**
  - __invoke method implementation
  - Parameter requirements
  - Return types

- **Dependencies**
  - Constructor dependencies
  - Service injections
  - External integrations

### Usage Examples

```bash
# Generate actions documentation
php artisan atlas:export --type=actions --format=html --output=docs/actions.html
```

## 🔐 Policies

**Purpose**: Map authorization policy classes and their methods

### What Atlas Discovers

- **Policy Information**
  - Policy class name and namespace
  - File location and structure
  - Associated model classes

- **Authorization Methods**
  - Policy method implementations
  - Permission logic
  - User authorization checks

- **Gate Integration**
  - Gate definitions
  - Policy registration
  - Authorization flow

### Usage Examples

```bash
# Generate policies documentation
php artisan atlas:export --type=policies --format=pdf --output=docs/policies.pdf
```

## ✅ Rules

**Purpose**: Analyze custom validation rule classes

### What Atlas Discovers

- **Rule Information**
  - Rule class name and namespace
  - File location and structure
  - Validation purpose

- **Validation Logic**
  - Passes method implementation
  - Validation criteria
  - Error message handling

- **Dependencies**
  - External service usage
  - Database interactions
  - API integrations

### Usage Examples

```bash
# Generate rules documentation
php artisan atlas:export --type=rules --format=html --output=docs/rules.html
```

## 👂 Listeners

**Purpose**: Map event listener classes and their handlers

### What Atlas Discovers

- **Listener Information**
  - Listener class name and namespace
  - File location and structure
  - Associated events

- **Handler Methods**
  - Handle method implementation
  - Event processing logic
  - Response handling

- **Queue Configuration**
  - Queued listener setup
  - Queue connection and name
  - Processing options

### Usage Examples

```bash
# Generate listeners documentation
php artisan atlas:export --type=listeners --format=json --output=api/listeners.json
```

## 👁️ Observers

**Purpose**: Analyze model observer classes and lifecycle hooks

### What Atlas Discovers

- **Observer Information**
  - Observer class name and namespace
  - File location and structure
  - Associated model classes

- **Lifecycle Hooks**
  - Model event methods (creating, created, updating, etc.)
  - Hook implementation logic
  - Data transformation

- **Dependencies**
  - Service dependencies
  - External integrations
  - Database interactions

### Usage Examples

```bash
# Generate observers documentation
php artisan atlas:export --type=observers --format=pdf --output=docs/observers.pdf
```

## ⏰ Schedules

**Purpose**: Map the tasks registered on the console scheduler

Type: `schedules`. Atlas reads the application's `Schedule` instead of scanning
directories, so every task is reported no matter where it is declared:
`routes/console.php` (`Schedule::command()`, `Schedule::job()`,
`Schedule::call()`, `Schedule::exec()`), `->withSchedule()` in
`bootstrap/app.php`, or a console kernel's `schedule()` method. Tasks keep
their registration order.

### What Atlas Discovers

| Key | Description |
| --- | --- |
| `name` | The task description, or its target when no description is set |
| `type` | `command`, `job`, `call` or `exec` |
| `target` | Artisan command with its arguments, job class, callable (`Class@method`, function name, or `Closure`) or shell command |
| `description` | The `->description()` / `->name()` of the task, or `null` |
| `expression` | The cron expression |
| `frequency` | The scheduler helper matching the expression (`everyMinute`, `hourly`, `daily`, `weekly`, `everyThirtySeconds`, …), or the raw expression when none matches (for example `dailyAt('02:30')` gives `30 2 * * *`) |
| `repeat_seconds` | Interval of sub-minute tasks, `null` otherwise |
| `timezone` | Timezone set on the task, or `null` |
| `environments` | Environments the task is limited to (empty means all) |
| `without_overlapping`, `on_one_server`, `run_in_background`, `even_in_maintenance_mode` | Task constraints (booleans) |
| `next_due` | Next run date (ISO 8601), or `null` when it cannot be computed |
| `file`, `line` | Where a scheduled closure is declared; `null` for other tasks |

```php
// routes/console.php
Schedule::command('reports:send --force')->dailyAt('02:30');
Schedule::job(PruneReports::class)->daily()->onOneServer();
Schedule::call(fn () => Cache::flush())->description('Flush cache')->weekly();

// Somewhere else
$tasks = Atlas::scan('schedules');
// $tasks['data'][1] => ['name' => 'App\Jobs\PruneReports', 'type' => 'job',
//                       'frequency' => 'daily', 'on_one_server' => true, ...]
```

### Usage Examples

```bash
# Generate the scheduled tasks map
php artisan atlas:export --type=schedules --format=json --output=api/schedules.json
php artisan atlas:export --type=schedules --format=markdown
```

### Notes

- Under Artisan (`atlas:export`, Tinker, queue workers), `routes/console.php`
  and the schedule callbacks are already loaded. When `Atlas::scan('schedules')`
  is called outside the console (for example from an HTTP request), Atlas first
  bootstraps the console kernel so these tasks are registered.
- Schedules appear in the JSON and Markdown exports, including
  `--type=all`. The HTML, PDF and Blade layouts do not have a schedules
  section yet.

## ⚡ Livewire

**Purpose**: Map the Livewire components (v2 and v3) and link them to the
models, routes, views and controllers around them

Type: `livewire`. Atlas scans `app/Livewire` and `app/Http/Livewire` and keeps
the concrete classes extending `Livewire\Component`. Livewire does not have to
be installed for the scan to run.

### What Atlas Discovers

| Key | Description |
| --- | --- |
| `class`, `namespace`, `name`, `file` | The component class |
| `alias` | Component name derived from its location (`Orders/ShowOrder.php` gives `orders.show-order`) |
| `view` | View returned by `render()`; `livewire.{alias}` when the component has no `render()`; `null` when the view name is dynamic |
| `layout`, `title` | From the `#[Layout]` / `#[Title]` attributes (class or `render()`), or `->layout()` / `->extends()` in `render()`; `null` otherwise |
| `properties` | Public properties: `name`, `type`, `attributes` (`Url`, `Locked`, `Validate`, …) and the `model` held by the property, if any |
| `actions` | Public methods callable from the browser (lifecycle hooks and `render()` excluded): `name`, `parameters`, `attributes` |
| `lifecycle_hooks` | `mount`, `boot`, `hydrate`, `updated*`, `updating*`, … declared by the component |
| `listeners` | Events listened to, from `#[On('event')]` and the `$listeners` property: `event`, `method` |
| `dispatches` | Event names passed to `$this->dispatch()`, `dispatchTo()`, `dispatchSelf()` and the v2 `emit*()` methods |
| `models` | Eloquent models held in properties, type-hinted on public methods (`mount(Order $order)`) or referenced in the source |
| `routes` | Routes serving the component as a full page (`Route::get('/orders/{order}', ShowOrder::class)`): `uri`, `methods`, `name` |
| `views` | Blade views embedding the component with `<livewire:alias />` or `@livewire('alias')` |
| `controllers` | Controller actions rendering one of those views: `class`, `method`, `view` |

```php
$components = Atlas::scan('livewire');
// $components['data'][0] => [
//     'class' => 'App\Livewire\Orders\ShowOrder',
//     'alias' => 'orders.show-order',
//     'models' => ['App\Models\Order'],
//     'routes' => [['uri' => 'orders/{order}', 'methods' => ['GET', 'HEAD'], 'name' => 'orders.show']],
//     'views' => ['orders.index'],
//     'controllers' => [['class' => 'App\Http\Controllers\OrderController', 'method' => 'index', 'view' => 'orders.index']],
//     ...
// ]
```

Besides `paths` and `recursive`, the scan accepts:

| Option | Default | Effect |
| --- | --- | --- |
| `view_paths` | `[resource_path('views')]` | Directories searched for the Blade views embedding the components |
| `controller_paths` | `[app_path('Http/Controllers')]` | Directories searched for the controllers rendering those views |

### Usage Examples

```bash
php artisan atlas:export --type=livewire --format=json --output=api/livewire.json
php artisan atlas:export --type=livewire --format=markdown
```

## 🧭 Inertia

**Purpose**: Map the Inertia pages and the controllers, props, models and
routes behind them

Type: `inertia`. Atlas lists the page components of `resources/js/Pages` (or
`resources/js/pages`), then reads the controllers for `Inertia::render()` and
`inertia()` calls and the registered routes for `Route::inertia()`. Inertia
does not have to be installed for the scan to run.

### What Atlas Discovers

Each entry of `data` is a page, sorted by name:

| Key | Description |
| --- | --- |
| `name` | Page name as given to `Inertia::render()` (`Orders/Index`) |
| `file` | Page component file, or `null` when a page is rendered but has no file |
| `exists` | Whether the page component file was found |
| `framework` | `vue`, `react` (`.jsx`, `.tsx`), `svelte`, or `null` for `.js` / `.ts` files |
| `controllers` | Controller actions rendering the page (`Class@method`) |
| `models` | Eloquent models those actions type-hint or reference |
| `routes` | Routes leading to the page: `uri`, `methods`, `name`, `source` (`controller` for a route to a rendering action, `route` for `Route::inertia()`) and `props` |
| `renders` | Every render call: `controller`, `method`, `file`, `line`, `props` (literal keys of the props array, or the names given to `compact()`) and `models` |

The scan result also has an `unresolved` list: render calls whose page name is
not a string literal (`Inertia::render($page)`), with their `controller`,
`method`, `file`, `line` and `expression`.

```php
$pages = Atlas::scan('inertia');
// $pages['data'][0] => [
//     'name' => 'Orders/Index',
//     'file' => '/var/www/resources/js/Pages/Orders/Index.vue',
//     'exists' => true,
//     'framework' => 'vue',
//     'controllers' => ['App\Http\Controllers\OrderController@index'],
//     'models' => ['App\Models\Order'],
//     'routes' => [['uri' => 'orders', 'methods' => ['GET', 'HEAD'], 'name' => 'orders.index',
//                   'source' => 'controller', 'props' => ['orders', 'filters']]],
//     'renders' => [...],
// ]
```

The scan accepts `recursive` and:

| Option | Default | Effect |
| --- | --- | --- |
| `pages_paths` | `[resource_path('js/Pages'), resource_path('js/pages')]` | Directories holding the page components |
| `controller_paths` | `[app_path('Http/Controllers')]` | Directories searched for render calls |

### Usage Examples

```bash
php artisan atlas:export --type=inertia --format=json --output=api/inertia.json
php artisan atlas:export --type=inertia --format=markdown
```

### Notes

- Pages and props are read from the source code, so page names and prop keys
  built at runtime cannot be reported (dynamic page names end up in
  `unresolved`).
- Type declarations (`*.d.ts`) and test files (`*.test.*`, `*.spec.*`) in the
  pages directory are not reported as pages.
- Livewire components and Inertia pages appear in the JSON and Markdown
  exports, including `--type=all`. The HTML, PDF and Blade layouts do not have
  a section for them yet.

## 🗄️ Database Schema

**Purpose**: Show the data schema described by the migrations: tables,
columns, indexes and foreign keys, with an entity relationship diagram

Type: `schema`. Atlas reads the `up()` method of every migration, in file name
order like the migrator, and replays its `Schema::create()`, `Schema::table()`,
`Schema::rename()`, `Schema::drop()` / `Schema::dropIfExists()` and
`Schema::dropColumns()` calls. The migrations are read, never run: no database
connection is needed.

### What Atlas Discovers

Each entry of `data` is a table, in the order the migrations create them:

| Key | Description |
| --- | --- |
| `name` | Table name |
| `comment` | Table comment (`$table->comment()`), or `null` |
| `primary_key` | Columns of the primary key |
| `columns` | Columns: `name`, `type` (Blueprint type such as `string`, `bigInteger`, `timestamp`), `nullable`, `default` (as written: `'draft'` gives `draft`, `false` gives `false`), `unsigned`, `auto_increment`, `primary`, `unique`, `foreign` (`table.column` it references, or `null`) and `attributes` (`length`, `precision`, `scale`, `allowed`, `dimensions`, `comment`, `generated`, `on_update` when set) |
| `indexes` | Indexes: `name`, `type` (`primary`, `unique`, `index`, `fulltext`, `spatialindex`) and `columns` |
| `foreign_keys` | Foreign keys: `name`, `columns`, `references`, `on` (referenced table), `on_delete`, `on_update` |
| `migrations` | Migrations that created or altered the table |

Indexes and foreign keys created without a name get the name Laravel would
give them (`users_email_unique`, `posts_user_id_foreign`), so later drops by
column list (`dropForeign(['user_id'])`) are followed.

The scan result also has:

- `migrations`: every migration read, with its `name` and `file`;
- `unresolved`: schema calls whose table name is not a string literal
  (`Schema::create($this->table, ...)`), with their `migration`, `file`,
  `line`, `call` and `expression`;
- `mermaid`: the schema as a Mermaid `erDiagram`. Each table is an entity
  listing its columns (`PK`, `FK` and `UK` keys, `"nullable"` comment) and each
  foreign key a relationship. The parent side is `|o` when the foreign key
  column is nullable, `||` otherwise; the child side is `o|` when the foreign
  key columns are unique, `o{` otherwise.

```php
$schema = Atlas::scan('schema');
// $schema['data'][1] => [
//     'name' => 'users',
//     'comment' => null,
//     'primary_key' => ['id'],
//     'columns' => [
//         ['name' => 'id', 'type' => 'bigInteger', 'nullable' => false, 'default' => null,
//          'unsigned' => true, 'auto_increment' => true, 'primary' => true, 'unique' => false,
//          'foreign' => null, 'attributes' => []],
//         ['name' => 'team_id', 'type' => 'bigInteger', 'nullable' => true, ..., 'foreign' => 'teams.id'],
//         ...
//     ],
//     'indexes' => [['name' => 'users_email_unique', 'type' => 'unique', 'columns' => ['email']], ...],
//     'foreign_keys' => [['name' => 'users_team_id_foreign', 'columns' => ['team_id'],
//                         'references' => ['id'], 'on' => 'teams', 'on_delete' => 'set null', 'on_update' => null]],
//     'migrations' => ['2024_01_01_000001_create_users_table'],
// ]

echo $schema['mermaid'];
// erDiagram
//     users {
//         bigInteger id PK
//         bigInteger team_id FK "nullable"
//         string email UK
//     }
//     teams |o--o{ users : "team_id"
```

The scan accepts:

| Option | Default | Effect |
| --- | --- | --- |
| `migration_paths` | `atlas.paths.migrations`, or `database_path('migrations')` plus the paths registered with `loadMigrationsFrom()` | Directories (or single files) holding the migrations |
| `recursive` | `false` | Descend into sub-directories of the migration paths |

### Usage Examples

```bash
php artisan atlas:export --type=schema --format=json --output=api/schema.json
# Markdown export with the ERD as a ```mermaid block
php artisan atlas:export --type=schema --format=markdown
```

### Notes

- Only what is written literally is known: table and column names held in
  variables, loops, conditions and raw SQL (`DB::statement()`) are not
  evaluated. Code inside an `if` is applied as if the condition held.
- `foreignIdFor(Model::class)` takes the column and table names from the model
  when it can be loaded, from its class name otherwise.
- `constrained()` without a table guesses it from the column name like
  Laravel does (`team_id` references `teams`).
- The Markdown export shows the diagram as a ```` ```mermaid ```` block at the
  top of the Schema section. The HTML, PDF and Blade layouts do not have a
  section for the schema yet.

## 🔧 Scan Options

Every directory-based mapper accepts two path options (they do not apply to
`schedules`; `inertia` takes `pages_paths` and `schema` takes
`migration_paths` instead of `paths`):

| Option | Default | Effect |
| --- | --- | --- |
| `paths` | the component's conventional directory | Directories to scan |
| `recursive` | `true` | Descend into sub-directories |

On top of those, each type accepts the `include_*` options below.
**They all default to `true`**, so scanning without options returns the complete
component description; passing `false` removes the matching keys from the
scanned data. Options that are not listed for a type have no effect.

| Type | Option | Keys it controls |
| --- | --- | --- |
| `models` | `include_relationships` | `relations` |
| `models` | `include_observers` | `observers` |
| `models` | `include_factories` | `factories` |
| `routes` | `include_middleware` | `middleware` |
| `routes` | `include_controllers` | `controller`, `uses` |
| `routes` | `group_by_prefix` | top-level `grouping` |
| `commands` | `include_signatures` | `signature`, `parsed_signature` |
| `commands` | `include_descriptions` | `description` |
| `services` | `include_methods` | `methods` |
| `services` | `include_dependencies` | `dependencies` |
| `notifications` | `include_channels` | `channels` |
| `notifications` | `include_flow` | `flow` |
| `middlewares` | `include_parameters` | `parameters` |
| `middlewares` | `include_dependencies` | `dependencies` |
| `form_requests` | `include_rules` | `rules` |
| `form_requests` | `include_authorization` | `authorization` |
| `form_requests` | `include_attributes` | `attributes` |
| `events` | `include_listeners` | `listeners` |
| `events` | `include_properties` | `properties` |
| `controllers` | `include_actions` | `methods` |
| `controllers` | `include_dependencies` | `dependencies` |
| `jobs` | `include_methods` | `methods` |
| `jobs` | `include_properties` | `properties` |
| `jobs` | `include_trait_methods` | trait-inherited entries inside `methods` |
| `schedules` | `include_descriptions` | `description` |
| `schedules` | `include_next_due` | `next_due` |
| `livewire` | `include_properties` | `properties` |
| `livewire` | `include_actions` | `actions` |
| `livewire` | `include_listeners` | `listeners` |
| `inertia` | `include_renders` | `renders`, top-level `unresolved` |
| `schema` | `include_columns` | `columns` |
| `schema` | `include_indexes` | `indexes` |
| `schema` | `include_foreign_keys` | `foreign_keys` |
| `schema` | `include_migrations` | `migrations`, top-level `migrations` |
| `schema` | `include_diagram` | top-level `mermaid` |

```php
// Models: relations only, no observers or factories
$models = Atlas::scan('models', [
    'include_relationships' => true,
    'include_observers' => false,
    'include_factories' => false,
]);

// Jobs: keep only the methods the job itself declares
$jobs = Atlas::scan('jobs', [
    'include_trait_methods' => false,
]);

// Routes: a flat list, no grouping metadata
$routes = Atlas::scan('routes', [
    'group_by_prefix' => false,
]);
```

### Notes

- **Model observers** are read from the model's registered event listeners, so
  both `Model::observe()` and the `#[ObservedBy]` attribute are reported.
- **Model factories** are reported as
  `['uses_factory' => bool, 'class' => ?string, 'exists' => bool]`.
- **`include_trait_methods => false`** is how you keep a job's `methods` down to
  what the job declares, instead of the ~40 methods inherited from
  `Dispatchable`, `InteractsWithQueue`, `Queueable` and `SerializesModels`.

*Scan options are honoured since v2.0.0; before that release they were accepted
but ignored.*

## 🚀 Best Practices

### Performance Optimization

- Use component-specific scanning for large applications
- Enable only necessary analysis options
- Consider memory limits for complex applications

### Documentation Generation

- Use HTML format for interactive team documentation with dark mode support
- Use PDF format for professional presentations and compliance reports
- Use JSON format for API integration and automation

### CI/CD Integration

```bash
# Generate documentation in build pipeline
php artisan atlas:export --type=all --format=html --output=public/docs/architecture.html
php artisan atlas:export --type=models --format=pdf --output=docs/models.pdf
php artisan atlas:export --type=routes --format=json --output=api/routes.json
```

## 🔧 Extending Component Analysis

Atlas is designed to be extensible. You can create custom mappers for additional component types or extend existing mappers with additional functionality.

See the source code in `src/Mappers/` for examples of how component analysis is implemented.

## 🔗 Related Documentation

- [📖 Getting Started](Getting-Started) - Installation and basic usage
- [📊 Export Formats](Export-Formats) - Format-specific documentation
- [💡 Examples](Examples) - Working examples for each component
- [⚙️ Configuration](Configuration) - Advanced configuration options

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
