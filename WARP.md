# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository Overview

This is a Homebrew tap (third-party repository) for distributing custom Homebrew formulae under the `mlaaker/typograph` namespace. Users can install formulae from this tap using:
- `brew install mlaaker/typograph/<formula>`
- Or by tapping first: `brew tap mlaaker/typograph` then `brew install <formula>`

## Directory Structure

- `Formula/` - Contains Ruby formula files (`.rb`) that define how to install packages
- `.github/workflows/` - CI/CD automation for testing and publishing formulae

## Development Commands

### Testing Formulae

```bash
# Test a specific formula for syntax and audit compliance
brew audit --strict --online Formula/<formula>.rb

# Test installation locally
brew install --build-from-source Formula/<formula>.rb

# Run all test-bot checks locally (simulates CI)
brew test-bot --only-tap-syntax
brew test-bot --only-formulae
```

### Creating a New Formula

```bash
# Create a new formula (Homebrew will generate a template)
brew create <url-to-source-tarball> --tap mlaaker/typograph

# This creates Formula/<name>.rb - edit it to customize installation
```

### Validating Changes

```bash
# Check formula syntax and style
brew style Formula/<formula>.rb

# Full audit (catches most common issues)
brew audit --strict Formula/<formula>.rb

# Test formula installation
brew install --verbose --debug Formula/<formula>.rb
brew test <formula>
brew uninstall <formula>
```

### Publishing Workflow

1. Create a PR with formula changes
2. CI runs `brew test-bot` on Ubuntu, macOS Intel, and macOS ARM (see `.github/workflows/tests.yml`)
3. If tests pass, bottles (pre-compiled binaries) are built automatically
4. Add `pr-pull` label to PR to trigger merge and bottle publication (see `.github/workflows/publish.yml`)

## Formula Guidelines

When creating or modifying formulae:

- **Formula Location**: All formulae must be in `Formula/` directory with `.rb` extension
- **Naming**: Formula filename should match the package name (lowercase, hyphens for spaces)
- **Ruby DSL**: Use Homebrew's Formula DSL (see existing Homebrew formulae for examples)
- **Testing**: Include `test do` block to verify installation
- **Dependencies**: Declare all `depends_on` for both build and runtime dependencies
- **URLs**: Use stable release URLs, not `HEAD` or development branches for main installs

### Key Formula Components

```ruby
class FormulaName < Formula
  desc "Brief description"
  homepage "https://project-homepage.com"
  url "https://source-url/archive.tar.gz"
  sha256 "..."  # Required for security
  license "..."  # Specify license
  
  depends_on "dependency" => :build  # Build-time only
  depends_on "runtime-dep"           # Runtime dependency
  
  def install
    # Installation logic
  end
  
  test do
    # Verification that it works
  end
end
```

## CI/CD Architecture

- **tests.yml**: Runs on every push to `main` and all PRs. Tests formulae across multiple OS platforms (Ubuntu 22.04, macOS Intel, macOS ARM).
- **publish.yml**: Triggered when a PR is labeled with `pr-pull`. Automatically merges, publishes bottles, and cleans up the feature branch.

The workflows use official Homebrew GitHub Actions for consistency with core Homebrew practices.

## Common Issues

- **Empty Formula/ directory**: This tap currently has no formulae. Start by creating one with `brew create`.
- **Test failures**: Ensure all dependencies are declared and the installation logic works across all target platforms.
- **Audit failures**: Run `brew audit --strict` locally before pushing to catch style and compliance issues early.
