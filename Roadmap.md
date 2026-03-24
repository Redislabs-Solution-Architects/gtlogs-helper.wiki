# Roadmap

Development roadmap and feature priorities for GT Logs Helper.

## Current Version: v1.9.6

### Spaces in File Paths Fix

---

## Recently Completed

### v1.9.6 - Spaces in File Paths Fix

- ✅ **Quoted AWS CLI commands** - Files with spaces in their names now upload
  correctly to S3
- ✅ **Drag-and-drop path fix** - Backslash-escaped spaces from terminal
  drag-and-drop are stripped before validation

### v1.9.4 - Zendesk URL Support in Upload Mode

- ✅ **Zendesk URL support** - Paste full Zendesk URLs in upload ticket prompt

### v1.9.3 - Cursor Navigation in Text Input

- ✅ **Left/right arrow keys** - Move cursor within text to edit anywhere
- ✅ **Multi-line paste fix** - Backspace crosses line boundaries correctly
- ✅ **Home/End, Delete, Ctrl+A/E/K** - Full keyboard editing support

### v1.9.2 - Warp Terminal Fix

- ✅ **Arrow key fix** - Fixed directory selector cancelling on arrow keys in Warp

### v1.9.0 - Interactive Directory File Selection

- ✅ **Interactive selector** - Arrow key navigation with Space to toggle
- ✅ **Color-coded display** - Directories in cyan, files in white
- ✅ **Smart grouping** - Subdirectories collapsed into single items
- ✅ **Fixed retry bug** - File path retry now re-prompts correctly

### v1.8.1 - RDSC Jira Prefix Support

- ✅ **RDSC- prefix** - Added alongside RED- and MOD- for RDI issues

### v1.8.0 - Display S3 Paths in Upload Summary

- ✅ **Full S3 paths in upload summary** - After batch or directory uploads,
  the summary now displays full S3 paths for all successfully uploaded files
- ✅ **Easy copy/share** - Copy exact file locations directly from output

### v1.7.9 - Improved Download Selection UX

- ✅ **Smarter download defaults** - Press Enter (empty input) now downloads
  all files instead of cancelling
- ✅ **Cancel with 'c'** - Enter `c` to cancel instead of pressing Enter
- ✅ `all` and `a` shortcuts still work for explicit selection

### v1.7.7 - Progress Bar Fix

- ✅ **Progress bar fix** - Fixed progress bar displaying on multiple lines
  instead of updating in place
- ✅ Uses ANSI escape sequences for proper in-place line updates

### v1.7.6 - Menu Formatting

- ✅ Minor formatting adjustment to interactive menu spacing

### v1.7.5 - Interactive Settings Menu

- ✅ **New Settings menu** - Press `3` or `S` in interactive mode to configure
  defaults without using CLI flags
- ✅ **Configure AWS profile** - Set default AWS profile from interactive menu
- ✅ **Configure download directory** - Set default download location with guided
  prompts and automatic directory creation

### v1.7.3 - Smart Download Directory

- ✅ **Configurable download directory** - Set a default download location with
  `--set-download-dir ~/Downloads/packages`
- ✅ **Auto-organized by Zendesk ticket** - Downloads automatically go into
  subfolders named by ticket number
- ✅ **Smart path suggestions** - Interactive mode suggests the configured path,
  just press Enter to accept

### v1.7.1 - Jira-Based Download & Smart Fallback

- ✅ **Jira-based download** - Download packages using just Jira URL or ID,
  automatically finds associated Zendesk ticket
- ✅ **Smart S3 search** - Searches both `zendesk-tickets/` and `exa-to-gt/`
  locations for ZD tickets
- ✅ **Directory auto-detection** - Handles paths without trailing slashes

### v1.7.0 - Smart Input Detection & URL Decoding

- ✅ **Smart clipboard detection** - Automatic format recognition with helpful
  feedback for pasted input
- ✅ **URL decoding** - Handles special characters like `%20`, `%2B` in S3 paths
- ✅ **Enhanced input validation** - Better error messages showing detected
  format and expected formats

### v1.6.2 - Enhanced Input Format Support

- ✅ **Jira URL support** - Paste Jira ticket URLs directly
- ✅ **Partial S3 path support** - Paste S3 keys without full URIs
- ✅ **Tilde expansion fix** - `~` now correctly expands in download paths

### v1.6.1 - Performance & UX Improvements

- ✅ **Fast SSO Authentication** - Dramatically improved authentication speed
  - Local SSO cache validation (<100ms) before network calls
  - Reduced network timeout from 10s to 5s
  - Smart fallback to AWS STS API when cache is inconclusive

- ✅ **Debug Flag** - New `--debug` flag for troubleshooting
  - Shows detailed timing for authentication checks
  - Displays SSO cache validation steps
  - Optional - only enabled when explicitly requested

- ✅ **Zendesk URL Support** - Paste ticket URLs directly
  - Automatically extracts ticket ID from URLs
  - Supports `/agent/tickets/` and `/tickets/` paths
  - Works with any Zendesk subdomain
  - Clear error messages for invalid URLs

- ✅ **Full Path Display** - Downloads show complete absolute path
  - Previously showed only filename
  - Now displays full path to downloaded file
  - Helps users locate files immediately

- ✅ **Type Safety** - Fixed all Pylance warnings
  - Added proper type hints throughout codebase
  - Better IDE support and autocomplete
  - Improved code maintainability

- ✅ **Datetime Compatibility** - Python 3.11+ support
  - Fixed datetime.utcnow() deprecation warning
  - Uses timezone-aware datetime handling
  - Future-proofs for Python 3.12+

### v1.6.0 - Upload/Download Resume

- ✅ **Resume Capability** - Automatically resume interrupted uploads/downloads
  - Persistent state tracking in `~/.gtlogs-state.json`
  - Auto-prompt on startup to resume incomplete operations
  - Per-file status tracking (pending, in_progress, completed, failed)
  - Automatic cleanup on successful completion

- ✅ **Automatic Retry** - Exponential backoff for failed transfers
  - Configurable max retry attempts (default: 3)
  - Exponential backoff: 1s, 2s, 4s, 8s... (max 60s)
  - Per-file retry counters and error messages
  - CLI argument: `--max-retries N`

- ✅ **Upload Verification** - S3 file size validation
  - Optional post-upload verification
  - Compares local and S3 file sizes
  - Automatic retry on verification failure
  - Minimal overhead (single S3 API call)
  - CLI argument: `--verify`

- ✅ **State Management** - New CLI arguments
  - `--no-resume` - Ignore saved state and start fresh
  - `--clean-state` - Remove state file and exit
  - Automatic state persistence across interruptions

- ✅ **Critical Bug Fix** - Auto-update version comparison
  - Fixed semantic versioning comparison
  - Prevents downgrades to older versions
  - Only updates when remote version > local version

### v1.5.3 - Directory Upload

- ✅ **Directory Upload** - Upload entire directories recursively
  - Preserves directory structure in S3
  - Pattern-based filtering with include/exclude wildcards
  - Dry-run mode to preview uploads
  - Real-time progress tracking for each file
  - CLI arguments: `--dir`, `--include`, `--exclude`, `--dry-run`

### v1.5.2 - Real-Time Progress Tracking

- ✅ **Progress Bars** - Visual progress for uploads and downloads
  - Live transfer speed indicators (MB/s)
  - File size tracking (completed/total bytes)
  - ETA calculation for remaining time
  - Works with both single files and batch operations

### v1.5.x - Lightning-Fast UX

- ✅ **Auto-Submit Prompts** - Instant response without Enter key
  - Update prompt: Type 'y' or 'n' and go immediately
  - Mode selection: Type '1', 'u', '2', or 'd' without waiting
  - Smart defaults: Enter = Yes for updates, Upload for mode selection
  - Invalid input still validates and re-prompts

- ✅ **Enhanced Visual Design**
  - Cloud emoji icons for upload (☁️ ⬆️ ) and download (☁️ ⬇️ )
  - Clear mode selection with keyboard shortcuts
  - Consistent graceful exits (ESC/Ctrl+C → "👋 Exiting...")

### v1.4.x - UX Polish

- ✅ **Terminal Experience Improvements**
  - Fixed cursor positioning in raw terminal mode
  - Proper carriage return handling for all outputs
  - Consistent exit behavior across all prompts

- ✅ **Input Validation Enhancements**
  - Grouped equivalent choices in error messages (1/U or 2/D)
  - Re-prompting on invalid input instead of canceling
  - U/D keyboard shortcuts for mode selection

### v1.3.0 - Testing Infrastructure

- ✅ **Automated Testing Infrastructure**
  - 16 automated tests with 100% pass rate
  - End-to-end (E2E) testing with real S3 bucket access
  - Automatic AWS SSO authentication in tests

- ✅ **Developer Experience Improvements**
  - Strict markdown linting enforced
  - MIT License and CONTRIBUTING.md
  - Comprehensive testing documentation

### v1.2.0 - Batch Operations

- ✅ **Batch Upload Support**
  - Upload multiple files simultaneously to same S3 destination
  - Interactive mode: Comma-separated paths or iterative addition
  - CLI mode: Multiple `-f` flags
  - Progress tracking with success/failure summary

- ✅ **Download UX Improvements**
  - Press `a` as shortcut for downloading all files

### v1.1.0 - Download Support

- ✅ **Download Mode**
  - Download from full S3 paths or ticket IDs
  - List and select files from directories
  - Batch download multiple files
  - Smart path parsing

- ✅ **Self-Update Capability**
- ✅ **Input History** with arrow key navigation
- ✅ **Enhanced Terminal Controls**

### v1.0.0 - Initial Release

- ✅ Upload mode with ZD-only and ZD+Jira paths
- ✅ Input validation (Zendesk IDs, Jira IDs, file paths)
- ✅ Interactive and CLI modes
- ✅ AWS SSO authentication handling
- ✅ Configuration persistence

---

## Planned Features

### High Priority

**Documentation Improvements:**

- **[ ] README Overhaul** - Restructure and streamline main documentation
  - Current README is too long and overwhelming (~1300 lines)
  - Sections not in most intuitive order
  - Move detailed content to wiki pages
  - Create concise, scannable README focused on:
    - Quick overview (what/why)
    - Installation (< 10 lines)
    - Quick start (3 examples max)
    - Links to wiki for details
  - Improve section ordering:
    1. Overview/Purpose
    2. Installation
    3. Quick Start
    4. Key Features
    5. Links to wiki pages
  - Goal: Reduce README to ~300-400 lines
  - Move detailed content to:
    - [Usage Examples](Usage-Examples) wiki page
    - [Command Reference](Command-Reference) wiki page
    - [Getting Started](Getting-Started) wiki page

---

### Medium Priority

Enhancements that improve usability and automation:

- **[ ] S3 File Management** - Basic file operations
  - List all files in a ticket's directory
  - Delete files from S3
  - Copy/move between S3 paths

- **[ ] Template Configurations** - Save common upload scenarios
  - Save ZD+Jira combinations
  - Quick recall of frequent paths
  - Export/import configurations

- **[ ] Verification** - Post-upload validation
  - Verify file exists in S3 after upload
  - Compare file sizes/checksums
  - Generate shareable S3 presigned URLs

- **[ ] Shell Completion** - Tab completion support
  - Bash completion script
  - Zsh completion script
  - Fish completion script

---

### Low Priority

Nice-to-have features for advanced use cases:

- **[ ] Custom S3 Buckets** - Support for non-gt-logs buckets
  - Configurable bucket names
  - Custom path structures
  - Multi-bucket profiles

- **[ ] Logging and Audit Trail** - Track all operations
  - Log all uploads/downloads with timestamps
  - Export logs for auditing
  - Integration with centralized logging

- **[ ] GUI Mode** - Optional graphical interface
  - Simple desktop app wrapper
  - Drag-and-drop file selection
  - Visual progress tracking

- **[ ] Clipboard Integration** - Quick S3 path copying
  - Auto-copy generated S3 paths to clipboard
  - Paste S3 paths for downloads

---

## Future Considerations

Ideas under evaluation for future versions:

- Multi-region S3 support
- Encryption at rest/in-transit options
- Integration with Zendesk API for automatic ticket attachment
- Parallel uploads for batch operations
- Compression before upload option
- Smart file naming (auto-append timestamps)

---

## Contributing Ideas

Have a feature request or idea? Please:

1. Check if it's already on this roadmap
2. Open an issue on GitHub with:
   - Clear use case description
   - Expected behavior
   - Priority/impact assessment
3. For major features, discuss before implementation

---

## Roadmap Updates

This roadmap is reviewed and updated with each release. Priorities may shift
based on:

- User feedback and feature requests
- Critical bugs or security issues
- Changes in AWS S3 APIs or authentication
- Team workflow changes

---

**Last Updated:** 2026-03-24 (v1.9.6 - Spaces in file paths fix)
