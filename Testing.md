# Testing Guide

Comprehensive testing documentation for GT Logs Helper.

## Test Status

**Current Version:** v1.6.1
**Last Updated:** 2025-01-17
**Automated Tests:** ✅ 45/45 passing
**Manual Tests:** ✅ Passing

---

## Quick Test Commands

```bash
# Version and help
./gtlogs-helper.py --version
./gtlogs-helper.py -h

# Configuration
./gtlogs-helper.py --show-config
./gtlogs-helper.py --set-profile my-profile

# Interactive mode
./gtlogs-helper.py

# CLI upload (single file)
./gtlogs-helper.py 145980 RED-172041 -f file.tar.gz

# CLI upload (batch)
./gtlogs-helper.py 145980 -f file1.tar.gz -f file2.tar.gz --execute

# CLI download
./gtlogs-helper.py --download ZD-145980
```

---

## Automated Testing

### Running Tests

```bash
# Run full test suite
python3 tests/test_suite.py

# Expected output:
# ✓ PASS - Test name
# All tests completed: 45/45 passed
```

### Test Coverage

The automated test suite covers:

1. **Input Validation**
   - Zendesk ID formats (numerical only)
   - Jira ID formats (RED-#, MOD-#)
   - File path validation
   - Edge cases and error handling

2. **S3 Path Generation**
   - ZD-only paths (zendesk-tickets/)
   - ZD+Jira paths (exa-to-gt/)
   - Path formatting and validation

3. **AWS Authentication**
   - Profile validation
   - SSO authentication checks
   - Automatic login handling

4. **Batch Operations**
   - Multiple file uploads
   - Duplicate detection
   - Progress tracking

5. **Download Functionality**
   - S3 path parsing
   - File listing
   - Batch downloads

6. **Configuration Management**
   - Profile persistence
   - History management
   - Config file handling

7. **Directory Upload (v1.5.3+)**
   - Recursive directory uploads
   - Pattern-based filtering (include/exclude)
   - Dry-run mode
   - Directory structure preservation

8. **Resume/Retry Functionality (v1.6.0+)**
   - Automatic retry with exponential backoff
   - Configurable max retry attempts
   - --max-retries CLI argument validation
   - Integration with batch and directory uploads

9. **Upload Verification (v1.6.0+)**
   - S3 file size validation
   - --verify flag functionality
   - Post-upload verification workflow
   - Verification retry logic

10. **State Management (v1.6.0+)**
    - State file creation and cleanup
    - --clean-state command
    - --no-resume flag
    - State persistence across interruptions

---

## Manual Testing

### 1. Basic Functionality

#### Version and Help

```bash
./gtlogs-helper.py --version
./gtlogs-helper.py -h
```

**Expected:**

- ✅ Version displays correctly
- ✅ Help text shows all options
- ✅ Update check runs automatically

#### Configuration Management

```bash
./gtlogs-helper.py --show-config
./gtlogs-helper.py --set-profile my-profile
./gtlogs-helper.py --show-config
```

**Expected:**

- ✅ Config saved to `~/.gtlogs-config.ini`
- ✅ Profile persists across sessions
- ✅ Default profile displayed correctly

---

### 2. Upload Mode

#### Single File Upload

```bash
# Create test file
echo "test" > test.txt

# ZD-only path
./gtlogs-helper.py 145980 -f test.txt

# ZD + Jira path
./gtlogs-helper.py 145980 RED-172041 -f test.txt

# With execution
./gtlogs-helper.py 145980 -f test.txt --execute

# Cleanup
rm test.txt
```

**Expected:**

- ✅ Generates correct S3 paths
- ✅ AWS command properly formatted
- ✅ File validation works
- ✅ Execution triggers AWS CLI

#### Batch Upload (v1.2.0+)

```bash
# Create test files
echo "file1" > /tmp/test1.tar.gz
echo "file2" > /tmp/test2.tar.gz
echo "file3" > /tmp/test3.tar.gz

# CLI mode
./gtlogs-helper.py 145980 RED-172041 \
  -f /tmp/test1.tar.gz \
  -f /tmp/test2.tar.gz \
  -f /tmp/test3.tar.gz \
  --execute

# Cleanup
rm /tmp/test*.tar.gz
```

**Expected:**

- ✅ All files validated before upload
- ✅ Progress tracking (X/Y files)
- ✅ Success/failure summary
- ✅ Duplicate detection works
- ✅ Individual errors don't stop batch

#### Interactive Batch Upload

```bash
./gtlogs-helper.py
# Choose: 1 (Upload)
# Enter ZD: 145980
# Enter Jira: RED-172041
# Files: /tmp/test1.tar.gz, /tmp/test2.tar.gz
```

**Expected:**

- ✅ Comma-separated paths accepted
- ✅ Option to add more files
- ✅ Shows file count before upload

---

### 3. Download Mode

#### File Listing

```bash
# List from ticket ID
./gtlogs-helper.py --download ZD-145980

# List from ZD+Jira
./gtlogs-helper.py --download ZD-145980-RED-172041

# Direct S3 path
./gtlogs-helper.py --download s3://gt-logs/zendesk-tickets/ZD-145980/
```

**Expected:**

- ✅ Files listed correctly
- ✅ File selection prompt appears
- ✅ 'a' shortcut downloads all files (v1.2.0+)

#### File Download

```bash
# Interactive selection
./gtlogs-helper.py --download ZD-145980
# Select: 1,3,5

# Download all
./gtlogs-helper.py --download ZD-145980
# Select: a

# Custom output directory
./gtlogs-helper.py --download ZD-145980 --output ~/Downloads/
```

**Expected:**

- ✅ Files download to correct location
- ✅ Progress indicators show
- ✅ Success/failure messages clear
- ✅ File count summary at end

---

### 4. Input Validation

#### Zendesk ID Validation

```bash
# Valid formats
./gtlogs-helper.py 145980 RED-172041        # ✓
./gtlogs-helper.py ZD-145980 RED-172041     # ✓
./gtlogs-helper.py zd-145980 RED-172041     # ✓

# Invalid formats
./gtlogs-helper.py 145980abc RED-172041     # ✗
./gtlogs-helper.py ZD-abc RED-172041        # ✗
```

**Expected:**

- ✅ Valid formats accepted
- ❌ Invalid formats rejected with clear error

#### Jira ID Validation

```bash
# Valid formats
./gtlogs-helper.py 145980 RED-172041        # ✓
./gtlogs-helper.py 145980 MOD-12345         # ✓
./gtlogs-helper.py 145980 RED172041         # ✓ (auto-formats)

# Invalid formats
./gtlogs-helper.py 145980 RED-172041abc     # ✗
./gtlogs-helper.py 145980 ABC-12345         # ✗
./gtlogs-helper.py 145980 172041            # ✗
```

**Expected:**

- ✅ Valid formats accepted
- ✅ Auto-formatting works (RED172041 → RED-172041)
- ❌ Invalid formats rejected with clear error

#### File Path Validation

```bash
# Valid paths
./gtlogs-helper.py 145980 -f /existing/file.tar.gz      # ✓
./gtlogs-helper.py 145980 -f ~/Downloads/package.tar.gz # ✓

# Invalid paths
./gtlogs-helper.py 145980 -f /nonexistent/file.tar.gz   # ✗
./gtlogs-helper.py 145980 -f /tmp                       # ✗ (directory)
```

**Expected:**

- ✅ Valid paths accepted
- ✅ Tilde expansion works
- ❌ Non-existent files rejected
- ❌ Directories rejected

---

### 5. Interactive Mode Features

#### Keyboard Controls

```bash
./gtlogs-helper.py
# Test each control:
# - ESC (exit immediately)
# - Ctrl+C (exit gracefully)
# - Ctrl+U (check for updates)
# - UP/DOWN arrows (navigate history)
# - Backspace (delete characters)
# - Type 'exit', 'quit', or 'q' (exit)
```

**Expected:**

- ✅ ESC exits immediately (standalone ESC only)
- ✅ Arrow keys don't trigger exit
- ✅ Ctrl+C shows "Exiting..." message
- ✅ Ctrl+U triggers update check
- ✅ Input history works (UP/DOWN)
- ✅ Exit commands work at any prompt

#### Auto-Submit Prompts (v1.5.x)

```bash
./gtlogs-helper.py
# Test auto-submit on:
# - Update prompt: Type 'y' or 'n' (no Enter needed)
# - Mode selection: Type '1', 'u', '2', or 'd' (no Enter needed)
# - Press Enter on update prompt (defaults to 'y')
# - Press Enter on mode selection (defaults to '1' - Upload)
```

**Expected:**

- ✅ Single keypress submits ('y', 'n', '1', '2', 'u', 'd')
- ✅ Enter key uses smart default
- ✅ Invalid keys re-prompt (e.g., 'x' → error → retry)
- ✅ Graceful ESC/Ctrl+C at all prompts

#### Mode Selection UX (v1.5.x)

```bash
./gtlogs-helper.py
# Observe:
# - Cloud emoji icons (☁️ ⬆️  / ☁️ ⬇️ )
# - Keyboard shortcuts [U] / [D]
# - Default indication (1)
```

**Expected:**

- ✅ Visual icons display correctly
- ✅ Shortcuts [U] and [D] shown
- ✅ Default choice indicated
- ✅ Consistent formatting

#### Input History

```bash
./gtlogs-helper.py
# Enter some values
# Exit and re-run
./gtlogs-helper.py
# Press UP arrow to see previous inputs
```

**Expected:**

- ✅ History saved to `~/.gtlogs-history.json`
- ✅ UP arrow shows previous inputs
- ✅ DOWN arrow moves forward in history
- ✅ Only validated inputs saved
- ✅ History preserved on ESC/Ctrl+C exit

---

### 6. AWS Authentication

#### Authentication Check

```bash
# Logout first (if possible)
aws sso logout --profile gt-logs

# Test automatic login
./gtlogs-helper.py 145980 -f test.txt --execute
```

**Expected:**

- ✅ Detects no authentication
- ✅ Prompts for AWS SSO login
- ✅ Runs `aws sso login --profile <profile>`
- ✅ Proceeds with upload after login

#### Already Authenticated

```bash
# Login first
aws sso login --profile gt-logs

# Test with authenticated profile
./gtlogs-helper.py 145980 -f test.txt --execute
```

**Expected:**

- ✅ Detects existing authentication
- ✅ Skips login prompt
- ✅ Proceeds directly to upload

---

### 7. Self-Update Mechanism

#### Automatic Update Check

```bash
./gtlogs-helper.py
# Observe startup update check
```

**Expected:**

- ✅ Checks GitHub for new releases
- ✅ Shows update prompt if available
- ✅ Allows choosing 'y' (update) or 'n' (skip)
- ✅ Continues if no update available

#### Manual Update Check

```bash
./gtlogs-helper.py --version
# Or press Ctrl+U during interactive mode
```

**Expected:**

- ✅ Shows current version
- ✅ Checks for updates
- ✅ Offers to install if available

---

## Edge Cases and Error Handling

### File Handling

```bash
# Spaces in filenames
touch "test file with spaces.tar.gz"
./gtlogs-helper.py 145980 -f "test file with spaces.tar.gz"

# Special characters
touch "test@file#2024.tar.gz"
./gtlogs-helper.py 145980 -f "test@file#2024.tar.gz"

# Symlinks
ln -s test.txt test-link.txt
./gtlogs-helper.py 145980 -f test-link.txt

# Non-existent file (should fail)
./gtlogs-helper.py 145980 -f /nonexistent/file.tar.gz

# Directory (should fail)
./gtlogs-helper.py 145980 -f /tmp
```

**Expected:**

- ✅ Spaces handled correctly
- ✅ Special characters work
- ✅ Symlinks followed and validated
- ❌ Non-existent files rejected
- ❌ Directories rejected

---

## Test Data Preparation

### Create Test Files

```bash
# Create temporary test files
echo "test content 1" > /tmp/test1.tar.gz
echo "test content 2" > /tmp/test2.tar.gz
echo "test content 3" > /tmp/test3.tar.gz

# Create file with spaces
touch "/tmp/test file with spaces.tar.gz"

# Create symlink
ln -s /tmp/test1.tar.gz /tmp/test-link.tar.gz
```

### Cleanup Test Files

```bash
rm -f /tmp/test*.tar.gz
rm -f "/tmp/test file with spaces.tar.gz"
rm -f /tmp/test-link.tar.gz
```

---

## Troubleshooting Test Failures

### Common Issues

**Terminal not restoring after ESC test:**

```bash
reset  # Restore terminal to normal state
```

**AWS authentication fails:**

```bash
aws sso login --profile gt-logs
aws sts get-caller-identity --profile gt-logs  # Verify auth
```

**Tests fail on specific platform:**

- macOS: Should work fully (termios available)
- Linux: Should work fully (termios available)
- Windows: ESC detection may not work (termios unavailable)

---

## Reporting Test Results

When reporting test results, include:

1. **Environment:**
   - OS and version
   - Python version
   - AWS CLI version
   - Terminal emulator

2. **Test Status:**
   - Automated tests: X/45 passed
   - Manual tests: List any failures
   - Edge cases: Note any issues

3. **Logs:**
   - Error messages
   - Unexpected behavior
   - Screenshots if applicable

---

## Test Checklist

Before each release:

- [ ] All automated tests pass (45/45)
- [ ] Manual interactive mode tests pass
- [ ] Keyboard controls tested (ESC, Ctrl+C, Ctrl+U, arrows)
- [ ] Auto-submit prompts work (v1.5.x)
- [ ] Mode selection UX verified (v1.5.x)
- [ ] Input validation tested (ZD, Jira, files)
- [ ] Batch upload tested (CLI and interactive)
- [ ] Download mode tested (list, select, download all)
- [ ] AWS authentication flow verified
- [ ] Self-update mechanism tested
- [ ] Edge cases handled correctly
- [ ] Documentation updated

---

## Additional Resources

- **[Development Guide](Development-Guide)** - Contributing guidelines
- **[Roadmap](Roadmap)** - Planned features and testing priorities
- **Full Test Documentation:** [docs/TESTING.md](../docs/TESTING.md) in repository
