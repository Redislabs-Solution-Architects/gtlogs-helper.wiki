# Usage Examples

This page provides detailed usage examples for common scenarios with GT Logs Helper.

## Table of Contents

- [Upload Scenarios](#upload-scenarios)
  - [Redis Cloud Without Jira (Most Common)](#redis-cloud-without-jira-most-common)
  - [Redis Cloud With Jira (Engineering Escalation)](#redis-cloud-with-jira-engineering-escalation)
  - [Batch Upload Multiple Files](#batch-upload-multiple-files)
- [Download Scenarios](#download-scenarios)
  - [Download Specific File](#download-specific-file)
  - [List and Select Files](#list-and-select-files)
  - [Download All Files](#download-all-files)
- [Workflows](#workflows)
  - [Interactive Mode Workflow](#interactive-mode-workflow)
  - [Command-Line Workflow](#command-line-workflow)
  - [Automated Scripting](#automated-scripting)

---

## Upload Scenarios

### Redis Cloud Without Jira (Most Common)

For Redis Cloud environments without Engineering involvement.

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 1 (Upload)
# Enter ZD: 145980
# Press Enter to skip Jira
# Enter file path: /path/to/support_package.tar.gz
# Press Enter to execute
```

**Command-Line Mode:**

```bash
./gtlogs-helper.py 145980 -f /path/to/support_package.tar.gz --execute
```

**Generated S3 Path:**

```text
s3://gt-logs/zendesk-tickets/ZD-145980/support_package.tar.gz
```

**When to use:**

- Support package doesn't require Engineering review
- Internal Redis Cloud troubleshooting
- No Jira ticket associated with the issue

---

### Redis Cloud With Jira (Engineering Escalation)

For Redis Cloud issues escalated to Engineering via RED or MOD Jira tickets.

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 1 (Upload)
# Enter ZD: 147823
# Enter Jira: RED-172041
# Enter file path: ./support_pkg_cluster_1.tar.gz
# Press Enter to execute
```

**Command-Line Mode:**

```bash
# Redis Enterprise bug (RED)
./gtlogs-helper.py 147823 RED-172041 -f ./support_pkg_cluster_1.tar.gz -e

# Module bug (MOD)
./gtlogs-helper.py 145980 MOD-12345 -f /path/to/customer_support.tar.gz -e
```

**Generated S3 Path:**

```text
s3://gt-logs/exa-to-gt/ZD-147823-RED-172041/support_pkg_cluster_1.tar.gz
```

**When to use:**

- Redis Cloud issues that require Engineering involvement
- Sharing support packages via Jira (RED or MOD tickets)
- **This tool is the primary/best method for this scenario**

---

### Batch Upload Multiple Files

Upload multiple files to the same S3 destination simultaneously (v1.2.0+).

**Command-Line Mode:**

```bash
./gtlogs-helper.py 145980 RED-172041 \
  -f file1.tar.gz \
  -f file2.tar.gz \
  -f file3.tar.gz \
  --execute
```

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 1 (Upload)
# Enter ZD: 145980
# Enter Jira: RED-172041
# Enter file paths (comma-separated):
#   /path/to/file1.tar.gz, /path/to/file2.tar.gz, /path/to/file3.tar.gz
# Or add files iteratively (keep pressing Enter to add more)
# Press Enter to execute
```

**Output:**

```text
======================================================================
Batch Upload: 3 file(s)
======================================================================

S3 Destination: s3://gt-logs/exa-to-gt/ZD-145980-RED-172041/

[1/3] Uploading: file1.tar.gz
✅ Upload successful!

[2/3] Uploading: file2.tar.gz
✅ Upload successful!

[3/3] Uploading: file3.tar.gz
✅ Upload successful!

======================================================================
Batch Upload Summary
======================================================================
✅ Successful: 3/3
❌ Failed: 0/3
======================================================================
```

---

## Download Scenarios

### Download Specific File

Download a specific file when you know the full S3 path.

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 2 (Download)
# Enter: s3://gt-logs/zendesk-tickets/ZD-145980/debuginfo.tar.gz
# Enter download location: ~/Downloads/
```

**Command-Line Mode:**

```bash
./gtlogs-helper.py --download \
  s3://gt-logs/zendesk-tickets/ZD-145980/debuginfo.tar.gz \
  --output ~/Downloads/
```

---

### List and Select Files

List available files in a directory and select which to download.

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 2 (Download)
# Enter: ZD-145980
# Select files: 1,3,5 (comma-separated)
# Enter download location: ~/Downloads/
```

**Command-Line Mode:**

```bash
# List files (interactive selection)
./gtlogs-helper.py --download ZD-145980
```

**Example Output:**

```text
🔍 Listing files in s3://gt-logs/zendesk-tickets/ZD-145980/...

Found 3 file(s):
  1. debuginfo-20240115.tar.gz
  2. logs-20240115.tar.gz
  3. metrics-20240115.csv

Select files to download:
  - Enter file number(s) separated by commas (e.g., 1,3,5)
  - Press 'a' to download all files
  - Press Enter to cancel

Your selection: 1,2
```

---

### Download All Files

Quickly download all files from a directory using the `a` shortcut (v1.2.0+).

**Interactive Mode:**

```bash
./gtlogs-helper.py
# Choose: 2 (Download)
# Enter: ZD-145980
# Select files: a  # Downloads all files
# Enter download location: ~/Downloads/
```

**Shortcut Keys:**

- Press **a** to select all files
- Press **Enter** with no selection to cancel

---

## Workflows

### Interactive Mode Workflow

Step-by-step workflow for most users:

```bash
# 1. Run the interactive tool
./gtlogs-helper.py

# 2. Choose operation mode
#    1 = Upload, 2 = Download

# 3. Follow the prompts:
#    - Enter Zendesk ID
#    - Enter Jira ID (optional, press Enter to skip)
#    - Enter file path (for upload) or S3 path (for download)
#    - Confirm AWS profile

# 4. Review generated command/files

# 5. Execute (Y/n) - default is Yes
#    - Tool checks authentication
#    - Runs 'aws sso login' if needed
#    - Uploads/downloads the files

# 6. Share S3 path in Jira ticket (for uploads)
```

**Benefits:**

- Guided prompts reduce errors
- Input validation catches mistakes early
- Automatic authentication handling
- Input history for quick reuse (UP/DOWN arrows)

---

### Command-Line Workflow

For quick operations and scripting:

```bash
# 1. Set default AWS profile (one-time setup)
./gtlogs-helper.py --set-profile gt-logs

# 2. Upload example
./gtlogs-helper.py 145980 RED-172041 \
  -f ~/Downloads/support_package.tar.gz --execute

# 3. Download example
./gtlogs-helper.py --download ZD-145980 --output ~/Downloads/

# 4. Tool automatically:
#    - Validates inputs
#    - Checks authentication
#    - Runs 'aws sso login' if needed
#    - Executes upload/download

# 5. Share S3 path in Jira ticket (for uploads)
```

**Benefits:**

- Fast one-liner commands
- Scriptable and automatable
- No interactive prompts
- Perfect for repeated tasks

---

### Automated Scripting

Example script for batch processing:

```bash
#!/bin/bash

# Set AWS profile
export AWS_PROFILE=gt-logs

# Authenticate once
aws sso login --profile gt-logs

# Upload multiple tickets
tickets=(
  "145980:RED-172041:/path/to/file1.tar.gz"
  "145981:RED-172042:/path/to/file2.tar.gz"
  "145982:RED-172043:/path/to/file3.tar.gz"
)

for ticket in "${tickets[@]}"; do
  IFS=':' read -r zd jira file <<< "$ticket"
  echo "Processing $zd / $jira..."
  ./gtlogs-helper.py "$zd" "$jira" -f "$file" --execute
done

echo "All uploads complete!"
```

---

## Input Validation Examples

### Zendesk ID Validation

**Valid:**

```bash
./gtlogs-helper.py 145980 RED-172041        # ✓
./gtlogs-helper.py ZD-145980 RED-172041     # ✓
./gtlogs-helper.py zd-145980 RED-172041     # ✓
```

**Invalid:**

```bash
./gtlogs-helper.py 145980abc RED-172041
# ✗ Error: must be numerical only

./gtlogs-helper.py ZD-abc RED-172041
# ✗ Error: must be numerical only
```

---

### Jira ID Validation

**Valid:**

```bash
./gtlogs-helper.py 145980 RED-172041        # ✓
./gtlogs-helper.py 145980 MOD-12345         # ✓
./gtlogs-helper.py 145980 RED172041         # ✓ (auto-formats to RED-172041)
```

**Invalid:**

```bash
./gtlogs-helper.py 145980 RED-172041abc
# ✗ Error: numerical suffix required

./gtlogs-helper.py 145980 ABC-12345
# ✗ Error: must be RED-# or MOD-#

./gtlogs-helper.py 145980 172041
# ✗ Error: must include prefix
```

---

### File Path Validation

**Valid:**

```bash
./gtlogs-helper.py 145980 RED-172041 -f /existing/file.tar.gz      # ✓
./gtlogs-helper.py 145980 RED-172041 -f ~/Downloads/package.tar.gz # ✓
```

**Invalid:**

```bash
./gtlogs-helper.py 145980 RED-172041 -f /nonexistent/file.tar.gz
# ✗ Error: File does not exist

./gtlogs-helper.py 145980 RED-172041 -f /path/to/directory
# ✗ Error: Path is not a file
```

---

## S3 Bucket Structure

Understanding the bucket organization:

### Without Jira (ZD-Only)

```text
s3://gt-logs/
└── zendesk-tickets/
    ├── ZD-145980/
    │   └── debuginfo.tar.gz
    ├── ZD-147823/
    │   └── support_package.tar.gz
    └── ZD-148901/
        └── cluster_logs.tar.gz
```

### With Jira (Engineering Escalation)

```text
s3://gt-logs/
└── exa-to-gt/
    ├── ZD-145980-RED-172041/
    │   └── support_package.tar.gz
    ├── ZD-147823-MOD-12345/
    │   └── customer_logs.tar.gz
    └── ZD-148901-RED-173052/
        └── cluster_data.tar.gz
```

---

## Quick Reference

### Upload Commands

```bash
# ZD-only (no Jira)
./gtlogs-helper.py 145980 -f file.tar.gz --execute

# With Jira
./gtlogs-helper.py 145980 RED-172041 -f file.tar.gz -e

# Batch upload
./gtlogs-helper.py 145980 RED-172041 -f file1.tar.gz -f file2.tar.gz -e
```

### Download Commands

```bash
# Download specific file
./gtlogs-helper.py --download s3://gt-logs/.../file.tar.gz

# List and select
./gtlogs-helper.py --download ZD-145980

# Download to custom location
./gtlogs-helper.py -d ZD-145980 --output ~/Downloads/
```

### Configuration

```bash
# Set default profile
./gtlogs-helper.py --set-profile gt-logs

# Show config
./gtlogs-helper.py --show-config

# Check version
./gtlogs-helper.py --version
```

---

## Next Steps

- **See all options:** [Command Reference](Command-Reference)
- **Contribute:** [Development Guide](Development-Guide)
- **Future features:** [Roadmap](Roadmap)
