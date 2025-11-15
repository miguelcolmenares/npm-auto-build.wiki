# Usage Guide

Complete guide for using the NPM Auto Build GitHub Action.

## 📖 Table of Contents

- [Basic Usage](#basic-usage)
- [Input Parameters](#input-parameters)
- [Authentication & Permissions](#authentication--permissions)
- [Build Modes](#build-modes)
- [Protected Branches](#protected-branches)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)

## 🚀 Basic Usage

### Minimal Setup

```yaml
name: Auto Build
on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
      
      - name: Auto Build & Commit
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Standard Setup (PR Testing + Main Deployment)

```yaml
name: Build and Deploy
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5

      # Test build on PRs (no commit)
      - name: Test Build (PR only)
        if: github.event_name == 'pull_request'
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-only: true

      # Build and commit on main branch  
      - name: Build and Deploy (Main)
        if: github.event_name == 'push'
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-dir: dist
          commit-message: "chore: update build files [skip ci]"
```

### Advanced Configuration

```yaml
- name: Advanced Build
  uses: miguelcolmenares/npm-auto-build@v2
  with:
    command: 'build:prod'
    directory: './frontend'
    build-dir: 'dist'
    commit-message: 'chore: update production build'
    github-token: ${{ secrets.GITHUB_TOKEN }}
    git-user-name: 'Build Bot'
    git-user-email: 'bot@mycompany.com'
    node-version: '20'
```

## 📋 Input Parameters

### Required Inputs

| Input | Description | Example |
|-------|-------------|---------|
| `github-token` | GitHub token for authentication | `${{ secrets.GITHUB_TOKEN }}` |

> **Note**: Only required when committing changes. Not needed in `build-only` mode.

### Optional Inputs

| Input | Description | Default | Example |
|-------|-------------|---------|---------|
| `command` | NPM script to run | `build` | `build:prod` |
| `directory` | Directory containing package.json | `.` | `./packages/frontend` |
| `build-dir` | Directory where build files are generated | `dist` | `build`, `lib`, `public` |
| `commit-message` | Commit message for build changes | `chore: update build files` | `chore: production build` |
| `git-user-name` | Git user name for commits | `github-actions[bot]` | `Build Bot` |
| `git-user-email` | Git user email for commits | `github-actions[bot]@users.noreply.github.com` | `bot@mycompany.com` |
| `node-version` | Node.js version to use | `18` | `20`, `22` |
| `build-only` | Only build without committing | `false` | `true` |
| `create-pr` | Create PR instead of direct push | `false` | `true` |

### Build Directory Auto-Detection

If `build-dir` is not specified, the action automatically searches for these directories in order:

1. `dist/`
2. `build/`
3. `lib/`
4. `public/`
5. `out/`
6. `.next/`

## 🔐 Authentication & Permissions

### Standard Workflow (Recommended)

Use GitHub's built-in token with write permissions:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write  # Required for committing
      actions: read    # Default for checkout
    
    steps:
      - uses: actions/checkout@v5
      
      - uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

**Permissions Breakdown:**

- `contents: write` - Allows committing and pushing changes
- `actions: read` - Default permission for checkout action

### Build-Only Mode (No Permissions Required)

For testing builds without committing:

```yaml
jobs:
  test-build:
    runs-on: ubuntu-latest
    # No special permissions needed
    
    steps:
      - uses: actions/checkout@v5
      
      - uses: miguelcolmenares/npm-auto-build@v2
        with:
          build-only: true  # No token needed
```

### Protected Branches

See [Protected Branches](#protected-branches) section below.

## 🔧 Build Modes

### Mode 1: Build + Commit (Default)

**When to use:**

- Main/production branch deployments
- Automatic releases
- Documentation updates

**Example:**

```yaml
- name: Build and Commit
  uses: miguelcolmenares/npm-auto-build@v2
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    commit-message: "chore: update build [skip ci]"
```

**Behavior:**

1. Installs dependencies
2. Runs build command
3. Detects changes in build directory
4. Commits and pushes if changes found

### Mode 2: Build-Only

**When to use:**

- Pull request validation
- CI/CD testing
- Pre-deployment checks

**Example:**

```yaml
- name: Test Build
  uses: miguelcolmenares/npm-auto-build@v2
  with:
    build-only: true  # Skip Git operations
```

**Behavior:**

1. Installs dependencies
2. Runs build command
3. Validates build succeeds
4. **No Git operations performed**

### Combining Both Modes

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
      
      - uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-only: ${{ github.event_name == 'pull_request' }}
          commit-message: "chore: update build [skip ci]"
```

## 🔒 Protected Branches

### Option 1: Create Pull Request (Recommended)

Creates a PR instead of pushing directly to protected branches:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write  # For creating PRs
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          create-pr: true  # Creates PR instead of direct push
```

**Advantages:**

- ✅ Works with standard `GITHUB_TOKEN`
- ✅ Respects branch protection rules
- ✅ Allows code review of build changes
- ✅ No PAT setup required

### Option 2: Personal Access Token

For direct push to protected branches:

**Setup Steps:**

1. Create Personal Access Token:
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate new token (classic)
   - Select scope: `repo` (full control)

2. Add token as repository secret:
   - Repository Settings → Secrets → Actions
   - New secret: `PAT` (or your preferred name)

3. Use in workflow:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.PAT }}  # Use PAT for checkout

      - uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.PAT }}  # Use PAT for pushing
```

**Advantages:**

- ✅ Direct push to protected branches
- ✅ Bypasses branch protection
- ✅ Immediate deployment

**Disadvantages:**

- ⚠️ Requires PAT setup and maintenance
- ⚠️ Token expiration management
- ⚠️ Bypasses code review process

## ⚙️ How It Works

The action follows this workflow:

1. **Environment Setup**
   - Validates inputs
   - Checks for `package.json`
   - Detects package manager (npm/yarn)

2. **Dependency Installation**
   - Uses `npm ci` for npm (faster with lockfile)
   - Uses `yarn install --frozen-lockfile` for yarn

3. **Build Execution**
   - Runs specified npm script (`npm run <command>`)
   - Captures build output

4. **Build Directory Detection**
   - Uses specified `build-dir` or auto-detects
   - Validates directory exists

5. **Git Operations** (if not build-only mode)
   - Configures Git with credentials
   - Adds build directory (handles `.gitignore`)
   - Detects changes with `git diff`
   - Commits if changes found
   - Pushes to repository

6. **Completion**
   - Reports success or skips if no changes
   - Provides detailed logs

## 🐛 Troubleshooting

### Build Directory in .gitignore

**✅ Automatically handled!**

If your build directory is in `.gitignore`, the action automatically uses `git add --force`.

**Example:**

```gitignore
# .gitignore
node_modules/
dist/          # Build directory ignored locally
```

The action will:

1. Detect that `dist/` is in `.gitignore`
2. Automatically use `--force` flag
3. Commit build files successfully

**No configuration needed** - works with these patterns:

- `dist`
- `dist/`
- `dist/*`

### Permission Denied

**Problem:** Action fails with permission error

**Solution:** Add write permissions to your workflow

```yaml
permissions:
  contents: write  # Add this to your job
```

### Build Directory Not Found

**Problem:** "No build directory found" error

**Solutions:**

1. **Specify correct directory:**

```yaml
with:
  build-dir: 'build'  # React uses 'build'
  # or
  build-dir: 'public' # Gatsby uses 'public'
  # or
  build-dir: 'lib'    # TypeScript libs use 'lib'
```

2. **Check your build script creates the directory:**

```json
{
  "scripts": {
    "build": "mkdir -p dist && webpack --mode production"
  }
}
```

### No Changes to Commit

**This is normal!**

If your build output is identical to the previous build, the action will:

- ✅ Exit successfully
- ✅ Skip creating a commit
- ✅ Log "No changes detected"

**Why this happens:**

- Deterministic builds produce same output
- No source code changes
- Build artifacts already up to date

### Build Command Not Found

**Problem:** "Script 'build' not found"

**Solutions:**

1. **Ensure script exists in `package.json`:**

```json
{
  "scripts": {
    "build": "your-build-command"
  }
}
```

2. **Specify correct command:**

```yaml
with:
  command: 'build:prod'  # If your script is named differently
```

### Node Version Issues

**Problem:** Build requires specific Node.js version

**Solution:** Specify version in action

```yaml
with:
  node-version: '20'  # or '18', '22', etc.
```

### Checkout Action Compatibility

**Using checkout@v5:**

```yaml
- uses: actions/checkout@v5  # Latest version
```

**Requirements:**

- GitHub-hosted runners: Automatic
- Self-hosted runners: Update to v2.327.1+

**Fallback to v4 if needed:**

```yaml
- uses: actions/checkout@v4  # Older but stable
```

## 📞 Need More Help?

- 📚 Check [Examples](Examples) for real-world workflows
- 🧪 See [Testing](Testing) for local development
- 🐛 [Report Issues](https://github.com/miguelcolmenares/npm-auto-build/issues)
- 💬 [GitHub Discussions](https://github.com/miguelcolmenares/npm-auto-build/discussions)
