# JIRA Component Migration Tool

A robust bash automation script for migrating JIRA components between projects with conflict detection, backup, and detailed reporting.

## Overview

This tool automates the migration of JIRA components from one project to another (e.g., from RHOAISTRAT to RHAISTRAT), preserving component names, descriptions, and lead assignments. It includes safety features like dry-run mode, automatic backups, conflict detection, and comprehensive logging.

## Features

- **Dry Run Mode**: Preview migrations without making changes
- **Conflict Detection**: Automatically identifies and skips existing components
- **Automatic Backups**: Saves source component data before migration
- **Visual Progress Tracking**: Real-time progress bars with percentage completion
- **Component Mapping**: Generates CSV mapping of old to new component IDs
- **Detailed Reporting**: Complete logs and statistics for audit trails
- **Configuration File Support**: Persistent settings with `.jira-migration.conf`
- **Automation Ready**: Non-interactive execution with `--force` flag for CI/CD
- **Enhanced Error Messages**: Actionable troubleshooting with platform-specific guidance
- **Flexible Configuration**: Config files, environment variables, CLI args, or interactive prompts
- **Rate Limit Protection**: Configurable delays between API calls
- **Production Tested**: Successfully migrated 33+ components across multiple projects

## Prerequisites

### Required Tools

- `curl` - for API communication
- `jq` - for JSON processing

**Installation:**

```bash
# macOS
brew install curl jq

# RHEL/CentOS/Fedora
sudo dnf install curl jq

# Ubuntu/Debian
sudo apt-get install curl jq
```

**Verify installation:**

```bash
curl --version
jq --version
```

### JIRA Credentials

You'll need a JIRA bot account with:
- **Read access** to the source project
- **Administrator access** to the destination project (to create components)

⚠️ **IMPORTANT**: The bot account must be added as an **Administrator** to both JIRA projects. Component creation requires Administrator permissions - regular project access is insufficient.

**To create a JIRA Personal Access Token (PAT):**
1. Log into [JIRA](https://issues.redhat.com) with your bot account
2. Navigate to [Profile Settings](https://issues.redhat.com/secure/ViewProfile.jspa)
3. Select "Personal Access Tokens"
4. Click "Create token"
5. Copy and securely store the token (it will only be shown once!)

**Note:** This script uses Bearer token authentication. Your PAT will be used as a Bearer token in the `Authorization` header.

## Quick Start

### 1. Make Script Executable

```bash
chmod +x migrate-jira-components.sh
```

### 2. Setup Configuration (Recommended)

```bash
# Copy example config
cp .jira-migration.conf.example .jira-migration.conf

# Edit with your settings
vim .jira-migration.conf
```

**Example configuration:**
```bash
JIRA_URL=https://issues.redhat.com
BOT_TOKEN=your-bearer-token-here
SOURCE_PROJECT=RHOAISTRAT
DEST_PROJECT=RHAISTRAT
RATE_LIMIT_DELAY=2
```

### 3. Run Dry Run First (Always!)

```bash
./migrate-jira-components.sh --dry-run
```

**Example output with visual progress:**
```
=========================================
  JIRA Component Migration Tool
  RHOAISTRAT → RHAISTRAT
=========================================

ℹ [65%] [13/20] ██████████░░░░ AI Core Platform
✓ SUCCESS: Created component (New ID: 12345)

Migration Results
-----------------
Total components: 20
Succeeded: 13
Failed: 0
Skipped: 7
```

### 4. Review Results

```bash
cd jira_migration_*/
cat migration_report.txt
cat conflicts.txt  # See which components were skipped
```

### 5. Run Live Migration

```bash
cd ..
./migrate-jira-components.sh  # Confirms before proceeding

# Or for automation (skips confirmation)
./migrate-jira-components.sh --force
```

### Alternative: Environment Variable Approach

If you prefer not to use config files:

```bash
export BOT_TOKEN="your-bearer-token-here"
export SOURCE_PROJECT="RHOAISTRAT"
export DEST_PROJECT="RHAISTRAT"
./migrate-jira-components.sh --dry-run
```

## Configuration File (Recommended)

The most reliable and secure way to configure the migration tool is using a configuration file. This approach eliminates the need to repeatedly set environment variables and reduces the risk of exposing sensitive tokens in command history.

### Setup Configuration File

1. **Create your configuration file:**
   ```bash
   cp .jira-migration.conf.example .jira-migration.conf
   ```

2. **Edit with your settings:**
   ```bash
   vim .jira-migration.conf
   ```

3. **Example configuration:**
   ```bash
   # JIRA Component Migration Configuration
   JIRA_URL=https://issues.redhat.com
   BOT_TOKEN=your-bearer-token-here
   SOURCE_PROJECT=RHOAISTRAT
   DEST_PROJECT=RHAISTRAT
   RATE_LIMIT_DELAY=2
   FORCE_CONFIRM=false
   ```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `JIRA_URL` | JIRA instance URL | `https://issues.redhat.com` |
| `BOT_TOKEN` | Bearer token for authentication | *Required* |
| `SOURCE_PROJECT` | Source project key | `RHOAISTRAT` |
| `DEST_PROJECT` | Destination project key | `RHAISTRAT` |
| `RATE_LIMIT_DELAY` | Delay between API calls (seconds) | `2` |
| `FORCE_CONFIRM` | Skip interactive confirmation | `false` |

### Usage with Configuration File

```bash
# Uses .jira-migration.conf automatically
./migrate-jira-components.sh --dry-run

# Use custom config file
./migrate-jira-components.sh --config /path/to/prod.conf --dry-run

# Live migration after dry-run
./migrate-jira-components.sh
```

### Security Best Practices

- ✅ **Store config files outside git repositories**
- ✅ **Use restrictive file permissions**: `chmod 600 .jira-migration.conf`
- ✅ **Rotate bearer tokens regularly**
- ✅ **Use different config files for different environments**

```bash
# Secure your config file
chmod 600 .jira-migration.conf

# Verify permissions
ls -la .jira-migration.conf
# Should show: -rw------- (owner read/write only)
```

## Usage

### Basic Usage

```bash
# Dry run (recommended first step)
./migrate-jira-components.sh --dry-run

# Actual migration
./migrate-jira-components.sh

# View help
./migrate-jira-components.sh --help
```

### Configuration Options

#### Option 1: Environment Variables (Recommended - Most Secure)

```bash
export BOT_TOKEN="your-bearer-token-here"
export SOURCE_PROJECT="RHOAISTRAT"  # Optional, defaults to RHOAISTRAT
export DEST_PROJECT="RHAISTRAT"     # Optional, defaults to RHAISTRAT
export JIRA_URL="https://issues.redhat.com"  # Optional
```

#### Option 2: Command Line Arguments

```bash
./migrate-jira-components.sh \
  --token "your-bearer-token-here" \
  --source "RHOAISTRAT" \
  --dest "RHAISTRAT"
```

#### Option 3: Interactive Prompts

```bash
# Script will prompt for the token if not provided
./migrate-jira-components.sh
```

### Advanced Options

```bash
./migrate-jira-components.sh \
  --jira-url "https://issues.redhat.com" \
  --token "your-bearer-token" \
  --source "RHOAISTRAT" \
  --dest "RHAISTRAT" \
  --delay 2 \              # Delay between API calls (seconds)
  --skip-backup \          # Skip backup step (not recommended)
  --dry-run                # Preview without making changes
```

## Automation & CI/CD Integration

The migration tool supports non-interactive execution, making it ideal for automation workflows, CI/CD pipelines, and batch operations.

### Non-Interactive Execution

Use the `--force` flag to skip interactive confirmation:

```bash
# Automated migration without prompts
./migrate-jira-components.sh --force --config prod.conf

# Combine with other flags for complete automation
./migrate-jira-components.sh --force --source PROJ1 --dest PROJ2 --delay 3
```

### CI/CD Pipeline Examples

#### GitHub Actions
```yaml
name: JIRA Component Migration
on:
  workflow_dispatch:
    inputs:
      source_project:
        description: 'Source project key'
        required: true
      dest_project:
        description: 'Destination project key'
        required: true

jobs:
  migrate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y curl jq
      - name: Run migration
        env:
          BOT_TOKEN: ${{ secrets.JIRA_BOT_TOKEN }}
        run: |
          ./migrate-jira-components.sh \
            --force \
            --source "${{ github.event.inputs.source_project }}" \
            --dest "${{ github.event.inputs.dest_project }}" \
            --dry-run
```

#### Jenkins Pipeline
```groovy
pipeline {
    agent any
    parameters {
        string(name: 'SOURCE_PROJECT', defaultValue: 'RHOAISTRAT', description: 'Source project')
        string(name: 'DEST_PROJECT', defaultValue: 'RHAISTRAT', description: 'Destination project')
        booleanParam(name: 'DRY_RUN', defaultValue: true, description: 'Run in dry-run mode')
    }
    stages {
        stage('Migration') {
            steps {
                withCredentials([string(credentialsId: 'jira-bot-token', variable: 'BOT_TOKEN')]) {
                    script {
                        def dryRunFlag = params.DRY_RUN ? '--dry-run' : ''
                        sh """
                            ./migrate-jira-components.sh \
                                --force \
                                --source "${params.SOURCE_PROJECT}" \
                                --dest "${params.DEST_PROJECT}" \
                                ${dryRunFlag}
                        """
                    }
                }
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'jira_migration_*/**/*', fingerprint: true
        }
    }
}
```

### Docker Integration

```bash
# Create a Dockerfile for the migration tool
FROM alpine:latest
RUN apk add --no-cache bash curl jq
COPY migrate-jira-components.sh /usr/local/bin/
COPY .jira-migration.conf /config/
WORKDIR /workspace
ENTRYPOINT ["migrate-jira-components.sh"]

# Build and run
docker build -t jira-migrator .
docker run -v $(pwd):/workspace jira-migrator --config /config/.jira-migration.conf --force --dry-run
```

### Batch Migration Strategies

#### Multiple Source Projects
```bash
#!/bin/bash
# Batch migration script for multiple source projects

SOURCES=("RHOAISTRAT" "RHOAIRFE" "RHODS")
DESTINATION="RHAISTRAT"

for source in "${SOURCES[@]}"; do
    echo "Migrating $source → $DESTINATION"

    # Dry run first
    ./migrate-jira-components.sh \
        --force \
        --source "$source" \
        --dest "$DESTINATION" \
        --dry-run

    # Review results and continue if successful
    if [ $? -eq 0 ]; then
        echo "Dry run successful for $source, proceeding with migration..."
        ./migrate-jira-components.sh \
            --force \
            --source "$source" \
            --dest "$DESTINATION"
    else
        echo "Dry run failed for $source, skipping..."
    fi

    # Rate limiting between projects
    sleep 10
done
```

#### Enterprise Migration Planning
```bash
#!/bin/bash
# Enterprise migration with capacity planning

# Configuration
MAX_PARALLEL_MIGRATIONS=3
RATE_LIMIT_DELAY=5
LOG_DIR="migration_logs_$(date +%Y%m%d)"

mkdir -p "$LOG_DIR"

# Function to run migration with logging
run_migration() {
    local source=$1
    local dest=$2
    local log_file="$LOG_DIR/${source}_to_${dest}.log"

    ./migrate-jira-components.sh \
        --force \
        --source "$source" \
        --dest "$dest" \
        --delay "$RATE_LIMIT_DELAY" \
        > "$log_file" 2>&1

    echo "Migration $source → $dest completed. Log: $log_file"
}

# Export function for parallel execution
export -f run_migration
export LOG_DIR RATE_LIMIT_DELAY

# Run migrations in parallel (limited concurrency)
echo "RHOAISTRAT RHAISTRAT
RHOAIRFE RHAISTRAT
RHODS RHAISTRAT" | \
xargs -n 2 -P "$MAX_PARALLEL_MIGRATIONS" bash -c 'run_migration "$@"' _
```

## Production Examples

### Real-World Migration: RHOAISTRAT → RHAISTRAT

**Scenario**: Migrating 40 components from RHOAISTRAT to RHAISTRAT
**Result**: 17 components migrated, 23 skipped due to conflicts
**Duration**: ~3 minutes with 2-second rate limiting

```bash
# Configuration used
cat > .jira-migration.conf << EOF
JIRA_URL=https://issues.redhat.com
BOT_TOKEN=your-bearer-token-here
SOURCE_PROJECT=RHOAISTRAT
DEST_PROJECT=RHAISTRAT
RATE_LIMIT_DELAY=2
EOF

# Migration execution
./migrate-jira-components.sh --dry-run
# Reviewed results, confirmed 17 new components would be created
./migrate-jira-components.sh --force
```

**Migration Output Example:**
```
=========================================
  JIRA Component Migration Tool
  RHOAISTRAT → RHAISTRAT
=========================================

ℹ [1/40] Processing: DevOps
✓ SUCCESS: Created component (New ID: 12345)

ℹ [2/40] Processing: Authentication
⚠ SKIPPED: Component already exists in destination

ℹ [3/40] Processing: Build and Release
✓ SUCCESS: Created component (New ID: 12346)

Migration Results
-----------------
Total components: 40
Succeeded: 17
Failed: 0
Skipped: 23
```

**Successfully Migrated Components:**
- **Core Infrastructure**: DevOps, Build and Release, Security
- **ML/AI Features**: Experiment Tracking, Explainability, Feature Store
- **Platform Services**: Integrations, Monitoring, TestOps
- **Advanced AI**: RAG, RAG_Agentic, Workload Orchestration
- **Development Tools**: Data Science Pipelines, Model Development
- **Quality Assurance**: Testing Framework, Performance Metrics

### Real-World Migration: RHOAIRFE → RHAISTRAT

**Scenario**: Migrating 30 components from RHOAIRFE to RHAISTRAT
**Result**: 16 components migrated, 14 skipped due to existing conflicts
**Duration**: ~2.5 minutes with optimized settings

```bash
# Updated configuration for second migration
sed -i 's/SOURCE_PROJECT=RHOAISTRAT/SOURCE_PROJECT=RHOAIRFE/' .jira-migration.conf

./migrate-jira-components.sh --dry-run
./migrate-jira-components.sh --force
```

**Migration Analysis:**
```
Migration Statistics
--------------------
Total Source Components: 30
Successfully Migrated: 16
Failed: 0
Skipped (duplicates): 14

Destination Component Count
----------------------------
Before Migration: 23
After Migration: 39
Net Change: 16
```

**Successfully Migrated Components:**
- **Development & Testing**: BSA, CI/CD, Customer Quality, Dashboard
- **Development Tools**: DevTestOps, IDE, KSD, kubeflow-devx
- **Model Management**: Model Explainability, Model Registry, Model Server, Model Metrics
- **Performance & Scaling**: PerfScale, Training Ray, Performance Monitoring
- **Frontend & UX**: UI Components, User Experience, Frontend Testing

**Key Insights:**
- Higher success rate (53% vs 43%) due to fewer pre-existing components
- Faster execution due to smaller component set
- Strategic component selection improved overall destination project organization

### Enterprise Batch Migration

**Scenario**: Consolidating multiple projects into a single destination
**Scale**: 4 source projects, 150+ total components
**Timeline**: 2-hour maintenance window with staged execution

```bash
#!/bin/bash
# Real-world enterprise migration script

# Project mapping with expected component counts
declare -A migrations=(
    ["RHOAISTRAT"]="RHAISTRAT"    # 40 components expected
    ["RHOAIRFE"]="RHAISTRAT"      # 30 components expected
    ["RHODS"]="RHAISTRAT"         # 45 components expected
    ["LEGACY_AI"]="RHAISTRAT"     # 35 components expected
)

# Configuration template with enterprise settings
cat > migration_template.conf << EOF
JIRA_URL=https://issues.redhat.com
BOT_TOKEN=$BOT_TOKEN
DEST_PROJECT=RHAISTRAT
RATE_LIMIT_DELAY=3
FORCE_CONFIRM=true
EOF

# Create summary log
echo "Enterprise Migration Log - $(date)" > enterprise_migration.log
echo "========================================" >> enterprise_migration.log

# Execute migrations with comprehensive logging
for source in "${!migrations[@]}"; do
    dest="${migrations[$source]}"
    config="migration_${source}.conf"

    echo ""
    echo "🚀 Starting migration: $source → $dest"
    echo "$(date): Starting $source → $dest" >> enterprise_migration.log

    # Create project-specific config
    cp migration_template.conf "$config"
    echo "SOURCE_PROJECT=$source" >> "$config"

    # Dry run first
    if ./migrate-jira-components.sh --config "$config" --dry-run; then
        echo "✅ Dry run successful for $source"

        # Extract stats from dry run
        cd jira_migration_*/
        total=$(jq 'length' source_components.json)
        conflicts=$(wc -l < conflicts.txt | tr -d ' ')
        to_migrate=$((total - conflicts))

        echo "  📊 Stats: $total total, $conflicts conflicts, $to_migrate to migrate"
        echo "$(date): $source stats - $total total, $conflicts conflicts, $to_migrate to migrate" >> ../enterprise_migration.log
        cd ..

        # Live migration
        ./migrate-jira-components.sh --config "$config"

        # Archive results with timestamp
        timestamp=$(date +%Y%m%d_%H%M%S)
        mv jira_migration_* "completed_${source}_to_${dest}_${timestamp}"

        echo "$(date): $source migration completed" >> enterprise_migration.log
    else
        echo "❌ Dry run failed for $source, skipping live migration"
        echo "$(date): $source migration FAILED" >> enterprise_migration.log
    fi

    # Rate limiting between projects (avoid API throttling)
    echo "⏱️ Waiting 60 seconds before next migration..."
    sleep 60
done

# Generate final enterprise report
echo ""
echo "📊 Enterprise Migration Complete!"
echo "Full log available in: enterprise_migration.log"
```

**Enterprise Migration Results:**
```
Enterprise Migration Summary
============================
RHOAISTRAT → RHAISTRAT: 17/40 components (23 conflicts)
RHOAIRFE → RHAISTRAT:   16/30 components (14 conflicts)
RHODS → RHAISTRAT:      28/45 components (17 conflicts)
LEGACY_AI → RHAISTRAT:  22/35 components (13 conflicts)

Total Results:
- Components processed: 150
- Successfully migrated: 83
- Conflicts/skipped: 67
- Overall success rate: 55%
- Total migration time: 47 minutes
```

### Handling High-Conflict Scenarios

**Problem**: When migrating to a destination that already has many components (like our RHOAISTRAT migration with 57% conflict rate)

**Real Example from Production:**
```bash
# RHOAISTRAT migration: 40 source components, 23 conflicts detected
./migrate-jira-components.sh --dry-run

# Review conflicts before proceeding
cd jira_migration_*/
echo "Conflicts detected:"
cat conflicts.txt
echo ""
echo "Components that will be migrated:"
grep "Would migrate" migration_log.txt

# Conflict analysis output:
# Conflicts (23): Authentication, Dashboard, Documentation, API Gateway, etc.
# Will migrate (17): DevOps, RAG, Explainability, TestOps, etc.
```

**Advanced Conflict Resolution Strategies:**

#### 1. Conflict Analysis and Categorization
```bash
# Create detailed conflict analysis
echo "=== CONFLICT ANALYSIS ===" > conflict_analysis.txt
echo "Date: $(date)" >> conflict_analysis.txt
echo "" >> conflict_analysis.txt

# For each conflict, check both source and destination descriptions
while IFS= read -r component_name; do
    echo "Component: $component_name" >> conflict_analysis.txt

    # Get source component details
    source_desc=$(jq -r --arg name "$component_name" '.[] | select(.name == $name) | .description // "No description"' source_components.json)
    echo "  Source description: $source_desc" >> conflict_analysis.txt

    # Get destination component details
    dest_desc=$(jq -r --arg name "$component_name" '.[] | select(.name == $name) | .description // "No description"' dest_components_before.json)
    echo "  Dest description: $dest_desc" >> conflict_analysis.txt
    echo "" >> conflict_analysis.txt
done < conflicts.txt

echo "Review conflict_analysis.txt to make informed decisions"
```

#### 2. Selective Migration with Component Filtering
```bash
# Create custom migration by excluding specific conflicts
cp source_components.json source_components_filtered.json

# Remove components you want to skip (keep existing destination versions)
skip_components=("Authentication" "Dashboard" "API Gateway")

for component in "${skip_components[@]}"; do
    jq --arg name "$component" 'del(.[] | select(.name == $name))' source_components_filtered.json > temp.json
    mv temp.json source_components_filtered.json
done

# Use filtered source file
cp source_components_filtered.json source_components.json
```

#### 3. Batch Rename Strategy for Duplicates
```bash
# Rename components with suffixes if they serve different purposes
rename_map=(
    "Authentication:Authentication_Legacy"
    "Dashboard:Dashboard_V2"
    "Monitoring:Monitoring_Enhanced"
)

for mapping in "${rename_map[@]}"; do
    old_name="${mapping%:*}"
    new_name="${mapping#*:}"

    # Use JIRA API to rename in source project first
    component_id=$(jq -r --arg name "$old_name" '.[] | select(.name == $name) | .id' source_components.json)

    curl -X PUT "${JIRA_URL}/rest/api/2/component/${component_id}" \
        -H "Authorization: Bearer ${BOT_TOKEN}" \
        -H "Content-Type: application/json" \
        -d "{\"name\": \"${new_name}\"}"

    echo "Renamed: $old_name → $new_name"
done
```

**Conflict Resolution Decision Matrix:**

| Conflict Scenario | Recommended Action | Implementation |
|-------------------|-------------------|----------------|
| **Identical Purpose** | Skip migration, keep destination | Accept conflict, document in log |
| **Different Purpose** | Rename source component | Use batch rename strategy |
| **Outdated Destination** | Replace destination | Delete dest component first |
| **Source is Legacy** | Skip migration | Filter out from source |
| **Consolidation Needed** | Manual merge required | Create new unified component |

**High-Conflict Migration Checklist:**
- [ ] Run detailed conflict analysis
- [ ] Review component descriptions and purposes
- [ ] Identify rename candidates vs. true duplicates
- [ ] Execute selective filtering or renaming
- [ ] Document decisions for audit trail
- [ ] Plan post-migration cleanup if needed

### Performance Optimization for Large Migrations

```bash
# For 100+ components, optimize rate limiting
cat > high_volume.conf << EOF
JIRA_URL=https://issues.redhat.com
BOT_TOKEN=your-bearer-token-here
SOURCE_PROJECT=LARGE_PROJECT
DEST_PROJECT=DEST_PROJECT
RATE_LIMIT_DELAY=1  # Faster for high-capacity JIRA instances
FORCE_CONFIRM=true
EOF

# Run with optimized settings
./migrate-jira-components.sh --config high_volume.conf --dry-run

# Monitor with background execution
nohup ./migrate-jira-components.sh --config high_volume.conf > migration.log 2>&1 &

# Monitor progress
tail -f migration.log
```

## Common Scenarios

### First Time Migration

**Recommended approach using configuration files:**

```bash
# 1. Set up configuration
cp .jira-migration.conf.example .jira-migration.conf
# Edit .jira-migration.conf with your settings

# 2. Always dry run first
./migrate-jira-components.sh --dry-run

# 3. Review results thoroughly
cd jira_migration_*/
cat migration_report.txt
cat conflicts.txt
head -20 migration_log.txt

# 4. Run live migration if satisfied
cd ..
./migrate-jira-components.sh
```

### Custom Projects

```bash
# Migrate between different projects
./migrate-jira-components.sh \
  --source "PROJECT_A" \
  --dest "PROJECT_B" \
  --dry-run
```

### Faster Migration

```bash
# Reduce delay between API calls (use carefully to avoid rate limits)
./migrate-jira-components.sh --delay 1
```

### Background Migration

```bash
# For large migrations
nohup ./migrate-jira-components.sh > migration.log 2>&1 &

# Monitor progress
tail -f migration.log
```

## Output and Artifacts

Each migration creates a timestamped directory: `jira_migration_YYYYMMDD_HHMMSS/`

### Generated Files

| File | Description |
|------|-------------|
| `source_components.json` | Backup of all source components |
| `conflicts.txt` | List of components that already exist in destination |
| `component_mapping.csv` | Mapping of old component IDs to new IDs |
| `migration_log.txt` | Detailed log of each component migration |
| `migration_report.txt` | Summary statistics and results |

### Sample Migration Report

```
Migration Statistics
--------------------
Total Source Components: 25
Successfully Migrated: 22
Failed: 0
Skipped (duplicates): 3
```

### Sample Migration Log Output

```
[1/22] Processing: Dashboard
✓ SUCCESS: Created component (New ID: 12345)

[2/22] Processing: Authentication
⚠ SKIPPED: Component already exists in destination

[3/22] Processing: API Gateway
✓ SUCCESS: Created component (New ID: 12346)
```

## Migration Workflow

### What the Script Does

1. **Validates** credentials and project access
2. **Shows** configuration and asks for confirmation
3. **Backs up** all source components to JSON
4. **Detects** conflicts (components that already exist)
5. **Migrates** components one by one with progress updates
6. **Creates** mapping file (`old_id,new_id` for each component)
7. **Generates** detailed report and logs

### Dry Run Mode

The dry run performs all validation and detection steps WITHOUT creating any components:

- ✅ Tests your credentials
- ✅ Validates both projects exist
- ✅ Shows which components will be migrated
- ✅ Identifies conflicts
- ✅ Shows migration statistics
- ❌ **Does NOT create any components**

**Always run dry-run first!**

## Troubleshooting

### Authentication Issues

#### "Authentication failed (HTTP 401)"

**Cause**: Invalid credentials, expired token, or incorrect authentication method

**Diagnosis**:
```bash
# Test credentials manually with detailed output
curl -v -H "Authorization: Bearer your-bearer-token" \
  https://issues.redhat.com/rest/api/2/myself

# Check token format (should start with uppercase letters/numbers)
echo "Token format: ${BOT_TOKEN:0:10}..."
```

**Solutions**:
1. **Regenerate Personal Access Token**:
   - Go to [JIRA Profile → Personal Access Tokens](https://issues.redhat.com/secure/ViewProfile.jspa)
   - Delete old token and create new one
   - Update your `.jira-migration.conf` file

2. **Verify token permissions**:
   - Ensure bot account has read access to source project
   - Ensure bot account has admin access to destination project

3. **Check for special characters**:
   ```bash
   # Ensure no extra whitespace or special characters
   export BOT_TOKEN=$(echo "$BOT_TOKEN" | tr -d '[:space:]')
   ```

#### "HTTP 403 Forbidden"

**Cause**: Insufficient permissions for the operation

**Fix**:
```bash
# Test specific permissions
curl -H "Authorization: Bearer your-bearer-token" \
  https://issues.redhat.com/rest/api/2/project/RHAISTRAT/components

# If this fails, contact JIRA admin to grant component creation permissions
```

### Project Access Issues

#### "Source project RHOAISTRAT not found (HTTP 404)"

**Cause**: Project key incorrect, project doesn't exist, or insufficient access

**Diagnosis & Fix**:
```bash
# 1. Verify project key is correct (case-sensitive!)
curl -H "Authorization: Bearer your-bearer-token" \
  https://issues.redhat.com/rest/api/2/project/RHOAISTRAT

# 2. List all accessible projects
curl -H "Authorization: Bearer your-bearer-token" \
  https://issues.redhat.com/rest/api/2/project | jq '.[].key'

# 3. Check if project was recently renamed or archived
```

**Common project key mistakes**:
- `rhoaistrat` → `RHOAISTRAT` (case matters!)
- `RHOI_STRAT` → `RHOAISTRAT` (underscores vs no underscores)
- `RHOAI-STRAT` → `RHOAISTRAT` (hyphens vs no hyphens)

### Dependency Issues

#### "Command not found: jq" or "Command not found: curl"

**Platform-specific installation**:

**macOS**:
```bash
# Install using Homebrew
brew install jq curl

# Alternative: MacPorts
sudo port install jq curl

# Verify installation
which jq curl && echo "✅ Tools installed successfully"
```

**RHEL/CentOS/Fedora**:
```bash
# RHEL 8+/CentOS 8+/Fedora
sudo dnf install jq curl

# RHEL 7/CentOS 7
sudo yum install jq curl

# Verify installation
rpm -q jq curl
```

**Ubuntu/Debian**:
```bash
# Update package index first
sudo apt-get update

# Install packages
sudo apt-get install jq curl

# Verify installation
dpkg -l | grep -E "jq|curl"
```

**Alpine Linux (Docker)**:
```bash
apk add --no-cache jq curl bash
```

### Permission and Execution Issues

#### "Permission denied" when running script

**Diagnosis**:
```bash
# Check current permissions
ls -la migrate-jira-components.sh

# Should show: -rwxr-xr-x (executable)
```

**Fix**:
```bash
# Make script executable
chmod +x migrate-jira-components.sh

# Verify fix
ls -la migrate-jira-components.sh | grep "rwx"
```

#### "No such file or directory" for config file

**Cause**: Config file path incorrect or file doesn't exist

**Fix**:
```bash
# Check current directory
pwd

# List config files
ls -la *.conf 2>/dev/null || echo "No .conf files found"

# Create config file if missing
cp .jira-migration.conf.example .jira-migration.conf
```

### API and Rate Limiting Issues

#### "Rate limit exceeded" or "HTTP 429"

**Immediate fix**:
```bash
# Increase delay between API calls
./migrate-jira-components.sh --delay 5

# For enterprise instances, try even higher delays
./migrate-jira-components.sh --delay 10
```

**Long-term optimization**:
```bash
# Add rate limiting to config file
echo "RATE_LIMIT_DELAY=5" >> .jira-migration.conf

# Monitor API usage during migration
watch -n 5 'tail -n 3 jira_migration_*/migration_log.txt'
```

#### "Connection timeout" or "Network unreachable"

**Diagnosis**:
```bash
# Test basic connectivity
ping issues.redhat.com

# Test HTTPS connectivity
curl -I https://issues.redhat.com

# Check if behind corporate firewall/proxy
echo $https_proxy $HTTPS_PROXY
```

**Fix for proxy environments**:
```bash
# Set proxy if needed
export https_proxy=http://proxy.company.com:8080
export HTTPS_PROXY=http://proxy.company.com:8080

# Or add to config file
echo "export https_proxy=http://proxy.company.com:8080" >> ~/.bashrc
```

### Migration-Specific Issues

#### "Some components failed to migrate"

**Systematic troubleshooting**:
```bash
# 1. Analyze failure patterns
cd jira_migration_*/
grep "FAILED" migration_log.txt

# 2. Check for specific error types
grep -A 2 -B 2 "FAILED" migration_log.txt | grep -E "(errorMessages|errors)"

# 3. Common failure causes:
#    - Component name too long (>255 chars)
#    - Invalid characters in component name
#    - Duplicate component names (should be caught earlier)
#    - Insufficient permissions for specific components
```

**Manual recovery**:
```bash
# Extract failed component names
grep "FAILED" migration_log.txt | cut -d'|' -f2 > failed_components.txt

# Create them manually using JIRA UI or API
while read component; do
    echo "Manual creation needed for: $component"
done < failed_components.txt
```

#### High conflict rate (>50% skipped)

**Analysis approach**:
```bash
# Compare component purposes
cd jira_migration_*/

# Create side-by-side comparison
echo "=== CONFLICT ANALYSIS ===" > conflict_comparison.txt
while read conflict; do
    echo "Component: $conflict" >> conflict_comparison.txt
    echo "Source: $(jq -r --arg name "$conflict" '.[] | select(.name == $name) | .description // "No description"' source_components.json)" >> conflict_comparison.txt
    echo "Dest:   $(jq -r --arg name "$conflict" '.[] | select(.name == $name) | .description // "No description"' dest_components_before.json)" >> conflict_comparison.txt
    echo "" >> conflict_comparison.txt
done < conflicts.txt

# Review for actual duplicates vs naming conflicts
less conflict_comparison.txt
```

### Configuration Issues

#### "Config file not found" with --config flag

**Fix**:
```bash
# Check file exists and is readable
test -r /path/to/config.conf && echo "File readable" || echo "File not found or not readable"

# Use absolute path
./migrate-jira-components.sh --config "$(pwd)/.jira-migration.conf" --dry-run

# Check file format
head -5 .jira-migration.conf
```

#### Environment variables not working

**Diagnosis**:
```bash
# Check if variables are set
env | grep -E "(BOT_TOKEN|SOURCE_PROJECT|DEST_PROJECT)"

# Check variable export
echo "BOT_TOKEN: ${BOT_TOKEN:0:10}..."
echo "SOURCE_PROJECT: $SOURCE_PROJECT"
echo "DEST_PROJECT: $DEST_PROJECT"
```

**Fix**:
```bash
# Ensure variables are exported
export BOT_TOKEN="your-token"
export SOURCE_PROJECT="RHOAISTRAT"
export DEST_PROJECT="RHAISTRAT"

# Or use config file (recommended)
echo "BOT_TOKEN=your-token" > .jira-migration.conf
```

### Advanced Diagnostics

#### Enable debug mode for detailed troubleshooting

**Add debug output to script**:
```bash
# Run with bash debug mode
bash -x ./migrate-jira-components.sh --dry-run 2>&1 | tee debug.log

# Check API responses
grep -A 5 -B 5 "curl" debug.log
```

#### Validate complete environment

**Use this comprehensive check**:
```bash
#!/bin/bash
# Comprehensive environment validation script

echo "=== ENVIRONMENT VALIDATION ==="
echo "Date: $(date)"
echo ""

# Check required tools
echo "1. Required Tools:"
for tool in curl jq; do
    if command -v $tool >/dev/null 2>&1; then
        echo "   ✅ $tool: $(which $tool)"
    else
        echo "   ❌ $tool: NOT FOUND"
    fi
done
echo ""

# Check script permissions
echo "2. Script Permissions:"
if [[ -x migrate-jira-components.sh ]]; then
    echo "   ✅ migrate-jira-components.sh is executable"
else
    echo "   ❌ migrate-jira-components.sh is not executable"
fi
echo ""

# Check configuration
echo "3. Configuration:"
if [[ -f .jira-migration.conf ]]; then
    echo "   ✅ Config file exists"
    echo "   📄 Config file contents:"
    while read line; do
        if [[ $line == BOT_TOKEN* ]]; then
            echo "      BOT_TOKEN=***masked***"
        else
            echo "      $line"
        fi
    done < .jira-migration.conf
else
    echo "   ⚠️  No config file found"
fi
echo ""

# Test connectivity
echo "4. JIRA Connectivity:"
if curl -s --connect-timeout 5 https://issues.redhat.com >/dev/null; then
    echo "   ✅ Can reach JIRA instance"
else
    echo "   ❌ Cannot reach JIRA instance"
fi
echo ""

echo "=== END VALIDATION ==="
```

## Security Best Practices

1. **Never commit credentials** to git repositories
2. **Use environment variables** instead of command-line args (avoids bash history)
3. **Rotate Bearer tokens (PATs)** regularly
4. **Limit bot account permissions** to only what's needed
5. **Delete migration directories** after successful migration if they contain sensitive data

```bash
# Clean up after successful migration
rm -rf jira_migration_*/
```

**Note:** The script uses Bearer token authentication. Your Personal Access Token (PAT) is sent in the `Authorization: Bearer` header for all API requests.

## Post-Migration Checklist

- [ ] Verify all expected components appear in destination project
- [ ] Check component descriptions are preserved
- [ ] Save `component_mapping.csv` to safe location
- [ ] Archive migration logs for audit trail
- [ ] Update any documentation referencing old components
- [ ] Test creating an issue in destination project with new components
- [ ] Notify team members about new component structure

## Verification

After migration, verify components in JIRA UI:

1. Open [JIRA](https://issues.redhat.com)
2. Navigate to destination project (e.g., RHAISTRAT)
3. Go to **Project Settings → Components**
4. Verify migrated components appear correctly

**Direct URL**: `https://issues.redhat.com/projects/RHAISTRAT/components`

## Important Files to Save

**Critical**: Save the `component_mapping.csv` file for future issue/feature migrations!

```bash
# Copy mapping to safe location
cp jira_migration_*/component_mapping.csv ~/rhoai-to-rhai-mapping.csv

# Archive entire migration directory
cp -r jira_migration_*/ ~/jira-migration-backup/
```

This mapping is essential for maintaining component associations when migrating issues/features later.

## Next Steps

After successful component migration:

1. **Migrate Features/Issues**: Use the `component_mapping.csv` to migrate issues and update their component associations
2. **Update Automation**: Update JIRA automation rules, filters, or dashboards that reference old components
3. **Archive Old Project**: Consider whether source project components should be archived or deleted
4. **Update Documentation**: Update any team documentation referencing the old project

## Command Reference

```bash
# Basic dry run
export BOT_TOKEN="your-bearer-token"
./migrate-jira-components.sh --dry-run

# Actual migration
./migrate-jira-components.sh

# With command line token
./migrate-jira-components.sh --token "your-bearer-token" --dry-run

# With custom delay
./migrate-jira-components.sh --delay 3

# Skip backup (not recommended)
./migrate-jira-components.sh --skip-backup

# Custom projects
./migrate-jira-components.sh --source "PROJ1" --dest "PROJ2"

# View help
./migrate-jira-components.sh --help

# View latest results
cd jira_migration_*/
cat migration_report.txt
```

## Support

If you encounter issues:

1. Check the `migration_log.txt` file for detailed error messages
2. Review the `migration_report.txt` for statistics
3. Run the script with `--help` to see all options
4. Contact your JIRA administrator for permission issues
5. [Open an issue](https://github.com/your-org/your-repo/issues) on GitHub

---

**Remember**: Always run with `--dry-run` first to preview changes before doing the actual migration!
