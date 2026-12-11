# Development Guide

This guide provides guidelines for contributing to GT Logs Helper.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Contributing](#contributing)
- [Common Development Tasks](#common-development-tasks)

---

## Getting Started

### Prerequisites

- **Python 3.6 or higher**
- **AWS CLI** installed and configured
- **Git** for version control
- **markdownlint** (optional, for documentation linting)

### Development Setup

```bash
# Clone the repository
git clone https://github.com/Redislabs-Solution-Architects/gtlogs-helper.git
cd gtlogs-helper

# Make the script executable
chmod +x gtlogs-helper.py

# Run tests
python3 tests/test_suite.py
```

---

## Coding Standards

### Python Style

- Follow **PEP 8** style guidelines
- Use **type hints** for function parameters and return values
- Keep functions **focused and single-purpose**
- Add **docstrings** for all functions
- Maximum line length: **88 characters** (Black formatter default)

### Code Organization Example

```python
# Good: Clear function with type hints and docstring
def validate_zendesk_id(zd_id: str) -> str:
    """
    Validate and format Zendesk ticket ID.

    Args:
        zd_id: Zendesk ID in format '145980' or 'ZD-145980'

    Returns:
        Formatted ID as 'ZD-145980'

    Raises:
        ValueError: If ID is invalid
    """
    # Implementation here
    pass
```

### Markdown Style

All markdown files must pass strict linting:

- **Maximum 80 characters per line**
- Use **ATX-style headings** (`#`, `##`, `###`)
- Surround headings and lists with **blank lines**
- Always specify **language for code blocks**
- Use **reference-style links** for long URLs

**Linting Commands:**

```bash
# Install markdownlint-cli
npm install -g markdownlint-cli

# Lint all markdown files
markdownlint '**/*.md' --ignore node_modules --ignore venv

# Auto-fix issues
markdownlint --fix '**/*.md' --ignore node_modules --ignore venv
```

---

## Testing

### Running Tests

```bash
# Run all tests
python3 tests/test_suite.py

# Tests should output:
# ✓ PASS - Test name
# ✗ FAIL - Test name (if any fail)
```

### Writing Tests

Add tests for all new features:

```python
def test_new_feature(self):
    """Test description"""
    # Arrange
    test_input = "test data"

    # Act
    result = run_command(['--flag', test_input])

    # Assert
    self.test(
        "Feature works correctly",
        expected_value in result,
        "Error details if failed"
    )
```

### Test Coverage

- Test both success and error cases
- Include edge cases (empty input, special characters, etc.)
- Test interactive and CLI modes
- Test input validation thoroughly

See [Testing](Testing) for comprehensive testing documentation.

---

## Contributing

### Reporting Bugs

Before creating bug reports, check existing issues to avoid duplicates. Include:

- **Clear title and description**
- **Steps to reproduce** the issue
- **Expected behavior** vs actual behavior
- **Environment details** (OS, Python version, AWS CLI version)
- **Error messages** or relevant logs

### Suggesting Features

Feature requests are welcome! Please:

- Check [Roadmap](Roadmap) for planned features
- Explain the use case and expected behavior
- Consider backwards compatibility
- Discuss major changes before implementation

### Pull Request Process

1. **Fork the repository** and create a feature branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following coding standards

3. **Test your changes:**

   ```bash
   # Run automated tests
   python3 tests/test_suite.py

   # Test manually
   ./gtlogs-helper.py -i
   ```

4. **Lint markdown files** (if documentation changed):

   ```bash
   markdownlint --fix '**/*.md' --ignore node_modules --ignore venv
   markdownlint '**/*.md' --ignore node_modules --ignore venv
   ```

5. **Commit with clear messages:**

   ```bash
   git commit -m "feat: Add support for ENG- Jira prefix"
   ```

6. **Push and submit pull request:**

   ```bash
   git push origin feature/your-feature-name
   ```

---

## Common Development Tasks

### Adding a New Jira Prefix

**Example:** Add support for `ENG-` prefix in addition to `RED-` and `MOD-`

1. Update `validate_jira_id()` in `gtlogs-helper.py`
2. Add `ENG` to regex patterns
3. Update error messages to mention `ENG-`
4. Update README.md documentation
5. Add tests for new prefix
6. Run all tests
7. Commit: `feat: Add support for ENG- Jira prefix`

### Adding a New CLI Argument

**Example:** Add `--dry-run` flag to preview operations

1. Add argument to parser in `main()`
2. Implement logic in command execution flow
3. Update README.md "Command Reference" section
4. Add tests for new flag
5. Run all tests
6. Commit: `feat: Add --dry-run flag for preview mode`

### Modifying Terminal Input Behavior

**CAUTION:** Terminal input handling is complex and platform-specific

**Before modifying `input_with_esc_detection()`:**

1. Test on macOS, Linux, and Windows (if possible)
2. Test in different terminal emulators
3. Verify arrow keys don't trigger exit
4. Ensure terminal always restores to normal mode
5. Test fallback behavior when `termios` unavailable

---

## Architecture Notes

### Code Organization

```text
gtlogs-helper.py
├── GTLogsHelper class (main logic)
│   ├── Upload functionality
│   │   ├── validate_zendesk_id()
│   │   ├── validate_jira_id()
│   │   ├── validate_file_path()
│   │   ├── generate_s3_path()
│   │   └── execute_s3_upload()
│   │
│   ├── Download functionality
│   │   ├── parse_s3_path()
│   │   ├── list_s3_files()
│   │   └── download_from_s3()
│   │
│   └── Common functionality
│       ├── check_aws_authentication()
│       ├── aws_sso_login()
│       └── get_default_aws_profile()
│
├── Terminal input helpers
│   ├── getch_timeout()
│   ├── getch()
│   └── input_with_esc_detection()
│
└── main() - CLI argument parsing and routing
```

### Design Decisions

1. **No external dependencies**
   - Easier deployment for support engineers
   - No pip install required
   - Uses only Python standard library

2. **Interactive mode as default**
   - Reduces errors from incorrect command-line args
   - Guides users through validation
   - More user-friendly for occasional use

3. **Automatic execution optional**
   - `--execute` flag or interactive prompt
   - Safety: generates commands first, executes on confirmation
   - Automatic AWS SSO login reduces friction

4. **Configuration persistence**
   - Default AWS profile saved to `~/.gtlogs-config.ini`
   - Reduces repetitive typing
   - Optional override with `-p` flag

---

## Debugging Tips

### Enable Debug Output

Add debug prints to key functions:

```python
# In validate_zendesk_id()
print(f"[DEBUG] Input ZD: '{zd_id}', Number part: '{zd_number}'")

# In check_aws_authentication()
print(f"[DEBUG] Running: {' '.join(cmd)}")
print(f"[DEBUG] Return code: {result.returncode}")
```

### Common Issues

**Issue:** Arrow keys trigger exit

- **Cause:** ESC sequence timeout too short
- **Fix:** Increase `VTIME` in terminal settings

**Issue:** Terminal broken after script crash

- **Cause:** Terminal settings not restored
- **Fix:** Run `reset` command to restore terminal

**Issue:** AWS authentication fails silently

- **Cause:** Timeout too short or AWS CLI not in PATH
- **Fix:** Check timeout in `check_aws_authentication()`

**Issue:** File validation fails on valid paths

- **Cause:** Path expansion issue or permissions
- **Fix:** Check `os.path.expanduser()` and `os.path.exists()` results

---

## Commit Message Format

Use conventional commit format:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `test:` Test additions/changes
- `refactor:` Code refactoring
- `style:` Formatting changes
- `chore:` Maintenance tasks

**Examples:**

```text
feat: Add support for MOD- Jira prefix
fix: Resolve path validation issue with spaces
docs: Update README with batch upload examples
test: Add tests for duplicate file detection
refactor: Simplify terminal input handling
```

---

## Release Process

For maintainers:

1. Update version in script
2. Update ROADMAP.md with completed features
3. Update TESTING.md with test results
4. Create git tag: `git tag v1.x.x`
5. Push tag: `git push origin v1.x.x`
6. Create GitHub release with changelog

---

## Documentation Files

Update relevant documentation when making changes:

- **[README.md](../README.md)** - User-facing features
- **[CLAUDE.md](../CLAUDE.md)** - Development guidelines
- **[docs/ROADMAP.md](../docs/ROADMAP.md)** - Feature roadmap
- **[docs/TESTING.md](../docs/TESTING.md)** - Testing documentation

---

## Critical Development Guidelines

### Input Validation - NEVER COMPROMISE

**ALL inputs MUST be strictly validated.** Do not bypass or weaken validation logic.

See CLAUDE.md for detailed validation requirements.

### S3 Path Generation - DO NOT MODIFY

Two distinct S3 path structures exist for specific reasons:

**Without Jira (ZD-Only):**

```text
s3://gt-logs/zendesk-tickets/ZD-{ticket}/
```

**With Jira (ZD + Jira):**

```text
s3://gt-logs/exa-to-gt/ZD-{ticket}-{jira}/
```

**Do not change** bucket names, path structures, or logic without explicit
permission.

### AWS Authentication Flow

Never skip authentication checks. Always provide clear user feedback during SSO login.

---

## Questions?

For questions or assistance:

- Open an issue on GitHub
- Contact: <marko.trapani@redis.com>

## License

By contributing, you agree that your contributions will be licensed under the
MIT License.
