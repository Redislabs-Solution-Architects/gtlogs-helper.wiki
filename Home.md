# 📦 GT Logs Helper - Wiki

Welcome to the **GT Logs Helper** wiki! This tool helps Redis Support
engineers upload and download support packages to/from AWS S3.

* * *

## 🎯 What is GT Logs Helper?

GT Logs Helper is a comprehensive command-line tool that streamlines the
management of customer support packages with AWS S3. It provides:

- ✅ **Upload Mode** - Generate S3 paths and upload files with proper formatting
- ✅ **Download Mode** - Retrieve files from S3 using full paths or ticket IDs
- ✅ **Batch Operations** - Upload or download multiple files simultaneously
- ✅ **Directory Upload** - Upload entire directories with pattern filtering (v1.5.3+)
- ✅ **Resume/Retry** - Automatic retry and resume for interrupted transfers (v1.6.0+)
- ✅ **Auto-Authentication** - Automatic AWS SSO authentication handling
- ✅ **Lightning-Fast UX** - Instant-response prompts with smart defaults
- ✅ **Progress Tracking** - Real-time progress bars with speed and ETA (v1.5.2+)

* * *

## 🚀 Quick Start

### Interactive Mode (Recommended)

```bash
./gtlogs-helper.py
```

### Upload Example

```bash
./gtlogs-helper.py 145980 RED-172041 -f /path/to/file.tar.gz --execute
```

### Directory Upload with Retry and Verification (v1.6.0+)

```bash
./gtlogs-helper.py 145980 --dir /path/to/directory --max-retries 5 --verify --execute
```

### Download Example

```bash
./gtlogs-helper.py --download ZD-145980
```

* * *

## 🏷️ Latest Release

**v1.9.4** - Zendesk URL Support & Enhanced Text Editing

**New in this release:**

- 🔗 Zendesk URL support in upload mode ticket prompt
- ⬅️➡️ Left/right arrow cursor navigation in text input
- 📋 Multi-line paste backspace fix
- ⌨️ Home/End, Delete, Ctrl+A/E/K keyboard shortcuts
- 📂 Interactive directory file selector with color-coded display
- 🎯 RDSC- Jira prefix support for RDI issues

**Recent releases:**

- **v1.9.3** - Cursor navigation and multi-line editing in text input
- **v1.9.2** - Arrow key fix for Warp terminal
- **v1.9.0** - Interactive directory file selector (arrow keys, Space toggle, color-coded)
- **v1.8.1** - RDSC- Jira prefix support
- **v1.8.0** - Full S3 paths in upload summary
- **v1.7.9** - Improved download selection UX

> **Note:** See [Roadmap](Roadmap) for all completed features and future plans.

* * *

## ✨ Key Features

### 📤 Upload Capabilities

- Two upload scenarios: **ZD-only** (most common) and **ZD+Jira** (Engineering escalation)
- Batch upload multiple files to same destination
- **Directory upload** with preserved structure and pattern filtering
- Automatic input validation (Zendesk IDs, Jira IDs, file paths)
- Auto-execution with AWS SSO authentication
- **Dry-run mode** for previewing uploads without execution

### 📥 Download Capabilities

- Download from full S3 paths or ticket IDs
- List and select files from S3 directories
- Batch download with progress tracking
- Press `a` to download all files quickly
- Real-time progress bars with speed and ETA

### ⚡ User Experience

- **Lightning-fast interactive mode** with auto-submit prompts (v1.5.x)
- Input history with arrow key navigation
- ESC key for immediate exit
- Self-update capability (Ctrl+U)
- Configuration persistence
- Cloud emoji icons for visual feedback

* * *

## 📚 Documentation

### 👥 User Documentation

- **[Getting Started](Getting-Started)** - Installation and quick start guide
- **[Usage Examples](Usage-Examples)** - Detailed usage scenarios and workflows
- **[Command Reference](Command-Reference)** - Complete command-line options

### 🔧 Developer Documentation

- **[Development Guide](Development-Guide)** - Contributing and development guidelines
- **[Testing](Testing)** - Testing documentation and guidelines
- **[Roadmap](Roadmap)** - Feature roadmap and future plans

* * *

## 💻 Installation

```bash
# Clone the repository
git clone https://github.com/markotrapani/gtlogs-helper.git
cd gtlogs-helper

# Make executable
chmod +x gtlogs-helper.py

# Optional: Add to PATH
alias gtlogs="/path/to/gtlogs-helper/gtlogs-helper.py"
```

* * *

## ⚙️ Requirements

- **Python 3.6+** (no external dependencies - standard library only)
- **AWS CLI** installed and configured
- **AWS SSO access** to the `gt-logs` S3 bucket

* * *

## 💬 Support

For questions or issues:

- **Contact:** <marko.trapani@redis.com>
- **GitHub:** [markotrapani/gtlogs-helper](https://github.com/markotrapani/gtlogs-helper)

* * *

## 🤝 Contributing

Contributions are welcome! See [Development Guide](Development-Guide) for guidelines.

* * *

## 📝 License

MIT License - See LICENSE file for details
