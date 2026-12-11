# Getting Started with GT Logs Helper

This guide will help you install and start using GT Logs Helper.

## Prerequisites

Before you begin, ensure you have:

- **Python 3.6 or higher** installed
- **AWS CLI** installed and configured
- **AWS SSO access** configured for the `gt-logs` bucket

### Verify Prerequisites

```bash
# Check Python version
python3 --version
# Should output: Python 3.6.x or higher

# Check AWS CLI
aws --version
# Should output: aws-cli/2.x.x or higher

# Verify AWS profile
aws configure list --profile gt-logs
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Redislabs-Solution-Architects/gtlogs-helper.git
cd gtlogs-helper
```

### 2. Make Script Executable

```bash
chmod +x gtlogs-helper.py
```

### 3. Test the Installation

```bash
./gtlogs-helper.py --version
```

You should see the current version number and an automatic update check.

### 4. Optional: Add to PATH

For convenient access from anywhere:

#### Option A: Shell Alias

```bash
# Add to ~/.zshrc or ~/.bashrc
alias gtlogs="/path/to/gtlogs-helper/gtlogs-helper.py"

# Reload shell configuration
source ~/.zshrc  # or source ~/.bashrc
```

#### Option B: Symbolic Link

```bash
sudo ln -s /path/to/gtlogs-helper/gtlogs-helper.py /usr/local/bin/gtlogs
```

## AWS Authentication Setup

### Configure AWS Profile

If you haven't already, set up your default AWS profile:

```bash
./gtlogs-helper.py --set-profile gt-logs
```

This saves `gt-logs` as your default profile in `~/.gtlogs-config.ini`.

### Authenticate with AWS SSO

Before uploading or downloading files, authenticate:

```bash
aws sso login --profile gt-logs
```

**Note:** The tool can automatically run this for you when using `--execute` mode!

## First Run - Interactive Mode

Run the script without arguments to enter interactive mode:

```bash
./gtlogs-helper.py
```

You'll see:

```text
======================================================================
GT Logs Helper v1.9.6 - Interactive Mode
======================================================================

Upload and download Redis Support packages to/from S3
Press ESC to exit immediately, Ctrl+C, or type 'exit'/'q' at any prompt
Use UP/DOWN arrows to navigate through input history
Press Ctrl+U to check for updates

Select operation mode:
  ☁️  ⬆️  1. Upload to S3 (generate links and upload files) [U]
  ☁️  ⬇️  2. Download from S3 (retrieve files from existing paths) [D]

Enter choice (1/U or 2/D, default: 1):
```

### Keyboard Controls

- **ESC** - Exit immediately (standalone ESC only)
- **Ctrl+C** - Exit
- **Ctrl+U** - Check for updates
- **UP/DOWN arrows** - Navigate input history
- **Enter** - Submit input (or use smart defaults)
- **Type** `exit`, `quit`, or `q` - Exit

## Your First Upload

Let's upload a support package step by step:

### Step 1: Choose Upload Mode

```text
Enter choice (1/U or 2/D, default: 1): 1
```

Or just press **Enter** (Upload is the default).

### Step 2: Enter Zendesk Ticket ID

```text
Enter Zendesk ticket ID (e.g., 145980): 145980
✓ Using: ZD-145980
```

### Step 3: Enter Jira ID (Optional)

```text
Enter Jira ID (e.g., RED-172041 or MOD-12345, press Enter to skip): RED-172041
✓ Using: RED-172041
```

Press **Enter** to skip if no Jira ticket.

### Step 4: Enter File Path

```text
Enter support package path (optional, press Enter to skip):
  /path/to/debuginfo.tar.gz
✓ File found: /path/to/debuginfo.tar.gz
```

### Step 5: Confirm AWS Profile

```text
Enter AWS profile (press Enter for default 'gt-logs'):
✓ Using default profile: gt-logs
```

### Step 6: Review and Execute

```text
======================================================================
Generated Output
======================================================================

S3 Path:
  s3://gt-logs/exa-to-gt/ZD-145980-RED-172041/debuginfo.tar.gz

AWS CLI Command:
  aws s3 cp /path/to/debuginfo.tar.gz \
    s3://gt-logs/exa-to-gt/ZD-145980-RED-172041/debuginfo.tar.gz \
    --profile gt-logs

======================================================================

Execute this command now? (Y/n):
```

Press **Enter** or **y** to upload. The tool will:

1. Check AWS authentication
2. Run `aws sso login` if needed
3. Upload the file
4. Show success/failure status

## Your First Download

### Step 1: Choose Download Mode

```bash
./gtlogs-helper.py
# Choose: 2 (Download)
```

### Step 2: Enter S3 Path or Ticket ID

```text
Enter S3 path to download from.
Examples:
  - Full path: s3://gt-logs/zendesk-tickets/ZD-145980/file.tar.gz
  - Ticket ID: ZD-145980 (will list available files)
  - Ticket + Jira: ZD-145980-RED-172041

Enter S3 path or ticket ID: ZD-145980
✓ Parsed: s3://gt-logs/zendesk-tickets/ZD-145980/
```

### Step 3: Select Files

```text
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

### Step 4: Choose Download Location

```text
Where to save the files?
Local directory (press Enter for current directory): ~/Downloads
```

Files will be downloaded with progress indicators.

## Command-Line Mode

For quick operations without interactive prompts:

### Upload

```bash
./gtlogs-helper.py 145980 RED-172041 -f /path/to/file.tar.gz --execute
```

### Download

```bash
./gtlogs-helper.py --download ZD-145980 --output ~/Downloads/
```

## Next Steps

- **Learn more usage patterns:** See [Usage Examples](Usage-Examples)
- **Understand all options:** See [Command Reference](Command-Reference)
- **Contribute to the project:** See [Development Guide](Development-Guide)

## Common Issues

### Script Not Executable

```bash
chmod +x gtlogs-helper.py
```

### AWS Authentication Expired

```bash
aws sso login --profile gt-logs
```

Or just run with `--execute` - the tool will authenticate automatically!

### Python Not Found

Ensure Python 3 is installed:

```bash
python3 --version
```

## Configuration Files

The tool creates two configuration files in your home directory:

- **`~/.gtlogs-config.ini`** - Stores your default AWS profile
- **`~/.gtlogs-history.json`** - Stores input history (last 20 entries per field)

## Getting Help

```bash
# Show help message
./gtlogs-helper.py --help

# Show version and check for updates
./gtlogs-helper.py --version

# Show current configuration
./gtlogs-helper.py --show-config
```

## Support

For questions or issues:

- Contact: <marko.trapani@redis.com>
- GitHub Issues: [gtlogs-helper issues][gh-issues]

[gh-issues]: https://github.com/Redislabs-Solution-Architects/gtlogs-helper/issues
