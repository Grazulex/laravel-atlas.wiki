# 🛠️ CLI Commands Reference

Laravel Atlas provides powerful Artisan commands for analyzing and exporting your Laravel application architecture from the command line.

## 📋 Available Commands

### Main Export Command

```bash
php artisan atlas:export
```

The primary command for generating architecture analysis and exports.

## 🚀 Command Syntax

```bash
php artisan atlas:export [options]
```

### Options

| Option | Description | Default | Example |
|--------|-------------|---------|---------|
| `--type` | Component type to analyze | `all` | `--type=models` |
| `--format` | Export format (`html`, `json`, `markdown`, `pdf`, `blade`) | `html` | `--format=markdown` |
| `--output` | Output file path | Auto-generated | `--output=docs/arch.html` |
| `--config` | Custom config file | Default config | `--config=atlas-prod.php` |

## 🧩 Component Types

Specify which components to analyze with the `--type` option:

### All Components
```bash
# Analyze all 17 component types
php artisan atlas:export --type=all
```

### Individual Components
```bash
# Models analysis
php artisan atlas:export --type=models

# Routes analysis  
php artisan atlas:export --type=routes

# Controllers analysis
php artisan atlas:export --type=controllers

# Services analysis
php artisan atlas:export --type=services

# Events analysis
php artisan atlas:export --type=events

# Jobs analysis
php artisan atlas:export --type=jobs

# Notifications analysis
php artisan atlas:export --type=notifications

# Middlewares analysis
php artisan atlas:export --type=middlewares

# Form requests analysis
php artisan atlas:export --type=form_requests

# Commands analysis
php artisan atlas:export --type=commands

# Resources analysis
php artisan atlas:export --type=resources

# Actions analysis
php artisan atlas:export --type=actions

# Policies analysis
php artisan atlas:export --type=policies

# Rules analysis
php artisan atlas:export --type=rules

# Listeners analysis
php artisan atlas:export --type=listeners

# Observers analysis
php artisan atlas:export --type=observers

# Scheduled tasks analysis (JSON or Markdown)
php artisan atlas:export --type=schedules --format=json
```

## 📊 Export Formats

Choose your export format with the `--format` option:

### HTML Export (Default)
```bash
# Interactive HTML dashboard
php artisan atlas:export --format=html --output=public/docs/architecture.html
```

**Features:**
- Dark mode support
- Responsive design
- Interactive navigation
- Component cards with details

### PDF Export
```bash
# Professional PDF documentation
php artisan atlas:export --format=pdf --output=docs/architecture.pdf
```

**Features:**
- Professional layout
- A4 format optimization
- Complete component documentation
- Print-ready formatting

### JSON Export
```bash
# Machine-readable data
php artisan atlas:export --format=json --output=api/architecture.json
```

**Features:**
- Structured data format
- API integration ready
- Complete component information
- Programmatic processing

### Markdown Format (`--format=markdown`)

```bash
php artisan atlas:export --format=markdown --output=docs/atlas/map.md
```

**Features:**
- Plain text, diffable in git and reviewable in a pull request
- Summary table with a count per component type
- Defaults to a `.md` file when `--output` is omitted
- Available since v2.0.0

## 💻 Command Examples

### Basic Usage

```bash
# Generate HTML dashboard (default)
php artisan atlas:export

# Generate PDF documentation
php artisan atlas:export --format=pdf

# Generate JSON data
php artisan atlas:export --format=json
```

### Component-Specific Analysis

```bash
# Analyze only models
php artisan atlas:export --type=models --format=html --output=docs/models.html

# Analyze routes for API documentation
php artisan atlas:export --type=routes --format=json --output=api/routes.json

# Analyze services for architecture review
php artisan atlas:export --type=services --format=pdf --output=reviews/services.pdf
```

### Custom Output Paths

```bash
# Specify custom output locations
php artisan atlas:export --type=all --format=html --output=public/team-docs/architecture.html
php artisan atlas:export --type=models --format=pdf --output=/var/www/docs/models.pdf
php artisan atlas:export --type=routes --format=json --output=storage/api/routes.json
```

### Multiple Formats Generation

```bash
# Generate all formats for complete documentation
php artisan atlas:export --type=all --format=html --output=docs/architecture.html
php artisan atlas:export --type=all --format=pdf --output=docs/architecture.pdf  
php artisan atlas:export --type=all --format=json --output=docs/architecture.json
```

## 🔧 Advanced Command Usage

### Environment-Specific Commands

```bash
# Production analysis (limited depth)
APP_ENV=production php artisan atlas:export --type=all --format=pdf

# Development analysis (full depth)
APP_ENV=local php artisan atlas:export --type=all --format=html
```

### Batch Component Analysis

```bash
# Generate reports for all major components
php artisan atlas:export --type=models --format=html --output=reports/models.html
php artisan atlas:export --type=routes --format=html --output=reports/routes.html
php artisan atlas:export --type=controllers --format=html --output=reports/controllers.html
php artisan atlas:export --type=services --format=html --output=reports/services.html
```

### CI/CD Integration Commands

```bash
# Generate timestamped reports
TIMESTAMP=$(date +%Y-%m-%d-%H-%M-%S)
php artisan atlas:export --format=html --output="reports/architecture-${TIMESTAMP}.html"
php artisan atlas:export --format=json --output="data/architecture-${TIMESTAMP}.json"
```

## 🔍 Command Debugging

### Verbose Output

```bash
# Enable verbose output for debugging
php artisan atlas:export --type=models -v

# Very verbose output  
php artisan atlas:export --type=all -vv

# Debug level output
php artisan atlas:export --type=services -vvv
```

### Memory and Performance

```bash
# Monitor memory usage
php -d memory_limit=512M artisan atlas:export --type=all

# Profile execution time
time php artisan atlas:export --type=models --format=json
```

## 📋 Command Combinations

### Development Workflow

```bash
# Quick model analysis during development
php artisan atlas:export --type=models --format=html --output=temp/models.html && open temp/models.html

# API documentation generation
php artisan atlas:export --type=routes --format=json --output=docs/api-routes.json
php artisan atlas:export --type=controllers --format=html --output=docs/api-controllers.html
```

### Documentation Generation

```bash
# Complete documentation suite
mkdir -p docs/atlas
php artisan atlas:export --type=all --format=html --output=docs/atlas/overview.html
php artisan atlas:export --type=models --format=pdf --output=docs/atlas/models.pdf
php artisan atlas:export --type=services --format=pdf --output=docs/atlas/services.pdf
```

### Team Collaboration

```bash
# Generate team review materials
php artisan atlas:export --type=all --format=html --output=team-review/architecture.html
php artisan atlas:export --type=controllers --format=html --output=team-review/controllers.html
php artisan atlas:export --type=services --format=html --output=team-review/services.html
```

## 🔄 Automation Scripts

### Bash Script for Complete Analysis

```bash
#!/bin/bash
# generate-atlas-reports.sh

TIMESTAMP=$(date +%Y-%m-%d-%H-%M-%S)
OUTPUT_DIR="atlas-reports/${TIMESTAMP}"

# Create output directory
mkdir -p "${OUTPUT_DIR}"

# Generate HTML reports
php artisan atlas:export --type=all --format=html --output="${OUTPUT_DIR}/overview.html"
php artisan atlas:export --type=models --format=html --output="${OUTPUT_DIR}/models.html"
php artisan atlas:export --type=routes --format=html --output="${OUTPUT_DIR}/routes.html"
php artisan atlas:export --type=services --format=html --output="${OUTPUT_DIR}/services.html"

# Generate PDF documentation
php artisan atlas:export --type=all --format=pdf --output="${OUTPUT_DIR}/architecture.pdf"

# Generate JSON data
php artisan atlas:export --type=all --format=json --output="${OUTPUT_DIR}/data.json"

echo "Reports generated in: ${OUTPUT_DIR}"
```

### Make it executable
```bash
chmod +x generate-atlas-reports.sh
./generate-atlas-reports.sh
```

## 🐛 Troubleshooting Commands

### Memory Issues

```bash
# Increase memory limit
php -d memory_limit=1G artisan atlas:export --type=all

# Analyze specific components to reduce memory usage
php artisan atlas:export --type=models --format=json
```

### Permission Issues

```bash
# Check output directory permissions
ls -la storage/atlas/

# Create directory with correct permissions
mkdir -p storage/atlas && chmod 755 storage/atlas
php artisan atlas:export --output=storage/atlas/architecture.html
```

### Configuration Issues

```bash
# Verify Atlas configuration
php artisan config:show atlas

# Clear configuration cache
php artisan config:clear
php artisan atlas:export --type=models
```

## 🔗 Related Documentation

- [📖 Getting Started](Getting-Started) - Basic command usage
- [📊 Export Formats](Export-Formats) - Detailed format documentation
- [⚙️ Configuration](Configuration) - Command configuration options
- [💡 Examples](Examples) - Command examples in practice

---

**Laravel Atlas - Advanced Laravel Application Mapping and Visualization**

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [📚 Documentation](Documentation)

Made with ❤️ for the Laravel community
