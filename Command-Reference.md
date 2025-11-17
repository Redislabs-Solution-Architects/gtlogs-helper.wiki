# Command Reference

Complete command-line reference for GT Logs Helper.

## Table of Contents

- [Running Modes](#running-modes)
- [Positional Arguments](#positional-arguments)
- [Optional Arguments](#optional-arguments)
- [Command Examples](#command-examples)
- [Configuration Files](#configuration-files)

---

## Running Modes

| Mode | Command | Description |
|------|---------|-------------|
| **Interactive** | `./gtlogs-helper.py` | Choose upload/download mode |
| **Force Interactive** | `./gtlogs-helper.py -i` | Explicit interactive mode |
| **Upload (CLI)** | `./gtlogs-helper.py <zd> [jira]` | Quick upload with args |
| **Download (CLI)** | `./gtlogs-helper.py --download <path>` | Quick download |

---

## Positional Arguments

### Upload Mode

- **`zendesk_id`** - Zendesk ticket ID
  - Formats: `145980`, `ZD-145980`, `zd-145980`
  - Output: `ZD-145980`
  - Required: Yes

- **`jira_id`** - Jira ticket ID (optional)
  - Formats: `RED-172041`, `MOD-12345`, `RED172041`
  - Output: `RED-172041` or `MOD-12345`
  - Required: No (skip for ZD-only uploads)

---

## Optional Arguments

### General Options

| Flag | Long Form | Description | Example |
|------|-----------|-------------|---------|
| `-h` | `--help` | Show help message | `-h` |
| `-v` | `--version` | Display version and check | `-v` |
| `-i` | `--interactive` | Force interactive mode | `-i` |
| N/A | `--debug` | Show timing and auth (v1.6.1+) | `--debug` |

### Upload Options

| Flag | Long Form | Description | Example |
|------|-----------|-------------|---------|
| `-f` | `--file` | Path to package (use multiple times) | `-f file.tar.gz` |
| `-p` | `--profile` | AWS profile (overrides default) | `-p my-profile` |
| `-e` | `--execute` | Execute S3 upload with auto-auth | `--execute` |

### Download Options

| Flag | Long Form | Description | Example |
|------|-----------|-------------|---------|
| `-d` | `--download` | Download from S3 (path or ticket ID) | `-d ZD-145980` |
| `-o` | `--output` | Output directory for downloads | `-o ~/Downloads/` |
| `-p` | `--profile` | AWS profile (same as upload) | `-p my-profile` |

### Configuration Options

| Flag | Long Form | Description | Example |
|------|-----------|-------------|---------|
| N/A | `--set-profile` | Set default AWS profile | `--set-profile gt-logs` |
| N/A | `--show-config` | Display current configuration | `--show-config` |

### Resume/Retry Options (v1.6.0+)

| Flag | Long Form | Description | Example |
|------|-----------|-------------|---------|
| N/A | `--max-retries` | Max retries for failed transfers | `--max-retries 5` |
| N/A | `--verify` | Verify uploads after completion | `--verify` |
| N/A | `--no-resume` | Ignore saved state, start fresh | `--no-resume` |
| N/A | `--clean-state` | Clean up state file and exit | `--clean-state` |

---

## Command Examples

### Interactive Mode

#### Basic Interactive

```bash
./gtlogs-helper.py
```

**What happens:**

1. Choose mode (Upload/Download)
2. Follow prompts for inputs
3. Review generated output
4. Execute (optional)

#### Force Interactive

```bash
./gtlogs-helper.py -i
```

Forces interactive mode even when command-line args provided.

---

### Upload Examples

#### ZD-Only Upload (No Jira)

```bash
# Template output only
./gtlogs-helper.py 145980

# With file path
./gtlogs-helper.py 145980 -f /path/to/package.tar.gz

# With auto-execution
./gtlogs-helper.py 145980 -f /path/to/package.tar.gz --execute
```

**Generated S3 Path:**

```text
s3://gt-logs/zendesk-tickets/ZD-145980/package.tar.gz
```

#### ZD + Jira Upload (Engineering Escalation)

```bash
# Template output only
./gtlogs-helper.py 145980 RED-172041

# With file path
./gtlogs-helper.py 145980 RED-172041 -f /path/to/package.tar.gz

# With auto-execution
./gtlogs-helper.py 145980 RED-172041 -f /path/to/package.tar.gz -e
```

**Generated S3 Path:**

```text
s3://gt-logs/exa-to-gt/ZD-145980-RED-172041/package.tar.gz
```

#### Batch Upload (v1.2.0+)

```bash
# Upload 3 files simultaneously
./gtlogs-helper.py 145980 RED-172041 \
  -f file1.tar.gz \
  -f file2.tar.gz \
  -f file3.tar.gz \
  --execute

# Can use as many -f flags as needed
./gtlogs-helper.py 145980 -f file1.tar.gz -f file2.tar.gz \
  -f file3.tar.gz -e
```

**Output includes:**

- Progress tracking (X/Y files)
- Individual file success/failure
- Final summary (successful vs failed)

#### Upload with Custom Profile

```bash
./gtlogs-helper.py 145980 RED-172041 \
  -f package.tar.gz \
  -p my-profile \
  --execute
```

---

### Download Mode

#### Download Specific File

```bash
# Full S3 path
./gtlogs-helper.py --download \
  s3://gt-logs/zendesk-tickets/ZD-145980/debuginfo.tar.gz

# With custom output directory
./gtlogs-helper.py --download \
  s3://gt-logs/zendesk-tickets/ZD-145980/debuginfo.tar.gz \
  --output ~/Downloads/
```

#### List and Select Files

```bash
# Using ticket ID (ZD-only)
./gtlogs-helper.py --download ZD-145980

# Using ZD + Jira
./gtlogs-helper.py --download ZD-145980-RED-172041

# Full S3 directory path
./gtlogs-helper.py -d s3://gt-logs/zendesk-tickets/ZD-145980/
```

**Interactive selection:**

- Shows numbered list of files
- Enter file numbers: `1,3,5`
- Press `a` to download all files (v1.2.0+)
- Press Enter to cancel

#### Download with Custom Profile

```bash
./gtlogs-helper.py --download ZD-145980 \
  -p my-profile \
  --output ~/Downloads/
```

---

### Configuration Management

#### Set Default Profile

```bash
./gtlogs-helper.py --set-profile gt-logs
```

**Result:**

- Saves profile to `~/.gtlogs-config.ini`
- Used as default for all future commands
- Can override with `-p` flag

#### Show Configuration

```bash
./gtlogs-helper.py --show-config
```

**Output:**

```text
Current Configuration:
  Default AWS Profile: gt-logs
  Config file: ~/.gtlogs-config.ini
  History file: ~/.gtlogs-history.json
```

---

### Version and Help

#### Show Version

```bash
./gtlogs-helper.py --version
# or
./gtlogs-helper.py -v
```

**Output:**

- Current version number
- Automatic update check
- Option to install update if available

#### Show Help

```bash
./gtlogs-helper.py --help
# or
./gtlogs-helper.py -h
```

**Output:**

- Usage syntax
- List of all arguments
- Example commands

---

## Configuration Files

### Config File (`~/.gtlogs-config.ini`)

Stores persistent configuration:

```ini
[default]
aws_profile = gt-logs
```

**Commands:**

- Set: `./gtlogs-helper.py --set-profile <profile>`
- View: `./gtlogs-helper.py --show-config`
- Edit: `nano ~/.gtlogs-config.ini`
- Delete: `rm ~/.gtlogs-config.ini`

### History File (`~/.gtlogs-history.json`)

Stores input history for arrow key navigation:

```json
{
  "zendesk_id": ["145980", "147823", "148901"],
  "jira_id": ["RED-172041", "MOD-12345"],
  "file_path": ["/path/to/file1.tar.gz", "/path/to/file2.tar.gz"],
  "aws_profile": ["gt-logs", "my-profile"]
}
```

**Features:**

- Stores last 20 entries per field
- Only validated inputs saved
- Preserved on ESC/Ctrl+C exit
- Navigate with UP/DOWN arrows in interactive mode

**Commands:**

- View: `cat ~/.gtlogs-history.json`
- Clear: `rm ~/.gtlogs-history.json`

---

## Input Validation

### Zendesk ID

**Valid formats:**

- `145980` → `ZD-145980`
- `ZD-145980` → `ZD-145980`
- `zd-145980` → `ZD-145980`

**Requirements:**

- Must be numerical only
- No letters, special chars (except hyphen in prefix)

### Jira ID

**Valid formats:**

- `RED-172041` → `RED-172041`
- `RED172041` → `RED-172041` (auto-adds hyphen)
- `MOD-12345` → `MOD-12345`

**Requirements:**

- Must be `RED-#` or `MOD-#`
- Numerical suffix only
- Other prefixes rejected

### File Path

**Valid examples:**

- `/path/to/file.tar.gz`
- `~/Downloads/package.tar.gz`
- `./relative/path/file.tar.gz`

**Requirements:**

- File must exist
- Must be a file (not directory)
- Tilde expansion supported

---

## S3 Path Structure

### Without Jira (ZD-Only)

```text
s3://gt-logs/zendesk-tickets/ZD-{ticket}/
```

**Use case:** Redis Cloud without Engineering involvement

### With Jira (ZD + Jira)

```text
s3://gt-logs/exa-to-gt/ZD-{ticket}-{jira}/
```

**Use case:** Engineering escalation via Jira tickets

---

## Keyboard Controls (Interactive Mode)

| Key | Action |
|-----|--------|
| **ESC** | Exit immediately (standalone ESC only) |
| **Ctrl+C** | Exit gracefully |
| **Ctrl+U** | Check for updates |
| **UP arrow** | Previous input in history |
| **DOWN arrow** | Next input in history |
| **Backspace** | Delete character |
| **Enter** | Submit input (or use smart default) |
| `exit`, `quit`, `q` | Exit at any prompt |

### Auto-Submit Prompts (v1.5.x)

**Update prompt:**

- Type `y` or `n` → submits immediately
- Press Enter → defaults to 'y' (Yes)

**Mode selection:**

- Type `1`, `u` → Upload mode
- Type `2`, `d` → Download mode
- Press Enter → defaults to '1' (Upload)

---

## Quick Reference

### Most Common Commands

```bash
# Interactive mode (easiest)
./gtlogs-helper.py

# Upload single file with auto-execution
./gtlogs-helper.py 145980 RED-172041 -f file.tar.gz -e

# Batch upload
./gtlogs-helper.py 145980 -f file1.tar.gz -f file2.tar.gz -f file3.tar.gz -e

# Download from ticket
./gtlogs-helper.py --download ZD-145980

# Set default profile (one-time)
./gtlogs-helper.py --set-profile gt-logs

# Upload with retry and verification (v1.6.0+)
./gtlogs-helper.py 145980 -f file.tar.gz --max-retries 5 --verify -e

# Debug mode - show timing and auth details (v1.6.1+)
./gtlogs-helper.py --debug 145980 -f file.tar.gz -e

# Clean up state file
./gtlogs-helper.py --clean-state
```

---

## Next Steps

- **See detailed examples:** [Usage Examples](Usage-Examples)
- **Learn testing:** [Testing](Testing)
- **Contribute:** [Development Guide](Development-Guide)
