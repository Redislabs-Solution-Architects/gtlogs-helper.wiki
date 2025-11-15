# GT Logs Helper - Wiki

Welcome to the GT Logs Helper wiki! This tool helps Redis Support engineers upload and download support packages to/from AWS S3.

## What is GT Logs Helper?

GT Logs Helper is a comprehensive command-line tool that streamlines the management of customer support packages with AWS S3. It provides:

- **Upload Mode** - Generate S3 paths and upload files with proper formatting
- **Download Mode** - Retrieve files from S3 using full paths or ticket IDs
- **Batch Operations** - Upload or download multiple files simultaneously
- **Auto-Authentication** - Automatic AWS SSO authentication handling
- **Lightning-Fast UX** - Instant-response prompts with smart defaults

## Key Features

### Upload Capabilities
- Two upload scenarios: ZD-only (most common) and ZD+Jira (Engineering escalation)
- Batch upload multiple files to same destination
- Automatic input validation (Zendesk IDs, Jira IDs, file paths)
- Auto-execution with AWS SSO authentication

### Download Capabilities
- Download from full S3 paths or ticket IDs
- List and select files from S3 directories
- Batch download with progress tracking
- Press `a` to download all files quickly

### User Experience
- **Lightning-fast interactive mode** with auto-submit prompts (v1.5.x)
- Input history with arrow key navigation
- ESC key for immediate exit
- Self-update capability (Ctrl+U)
- Configuration persistence

## Quick Links

### User Documentation
- **[Getting Started](Getting-Started)** - Installation and quick start guide
- **[Usage Examples](Usage-Examples)** - Detailed usage scenarios and workflows
- **[Command Reference](Command-Reference)** - Complete command-line options

### Developer Documentation
- **[Development Guide](Development-Guide)** - Contributing and development guidelines
- **[Testing](Testing)** - Testing documentation and guidelines
- **[Roadmap](Roadmap)** - Feature roadmap and future plans

## Quick Start

### Interactive Mode (Recommended)
```bash
./gtlogs-helper.py
```

### Upload Example
```bash
./gtlogs-helper.py 145980 RED-172041 -f /path/to/file.tar.gz --execute
```

### Download Example
```bash
./gtlogs-helper.py --download ZD-145980
```

## Current Version

**v1.5.1** - Lightning-Fast Interactive Experience

Latest improvements:
- Auto-submit inputs (no Enter needed on Y/n or mode selection)
- Smart defaults (Enter = Yes for updates, Upload for mode)
- Enhanced visual design with cloud emoji icons
- Graceful exit handling across all prompts

See [Roadmap](Roadmap) for completed features and future plans.

## Installation

```bash
# Clone the repository
git clone https://github.com/markotrapani/gtlogs-helper.git
cd gtlogs-helper

# Make executable
chmod +x gtlogs-helper.py

# Optional: Add to PATH
alias gtlogs="/path/to/gtlogs-helper/gtlogs-helper.py"
```

## Requirements

- Python 3.6 or higher (no external dependencies)
- AWS CLI installed
- AWS SSO access configured for `gt-logs` bucket

## Support

For questions or issues:
- Contact: marko.trapani@redis.com
- GitHub: [markotrapani/gtlogs-helper](https://github.com/markotrapani/gtlogs-helper)

## Contributing

Contributions are welcome! See [Development Guide](Development-Guide) for guidelines.

## License

MIT License - See LICENSE file for details
