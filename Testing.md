# Testing Guide

Complete guide for testing the NPM Auto Build Action locally before publishing.

## 🧪 Testing Methods Overview

This guide covers different approaches to test the GitHub Action locally:

1. **Docker Testing** - Direct container testing (Recommended)
2. **Automated Scripts** - Quick testing with included scripts
3. **Act** - Full GitHub Actions simulation
4. **Manual Testing** - Step-by-step debugging

## 🐳 Method 1: Docker Testing (Recommended)

The most straightforward way to test the action.

### Quick Start

```bash
# 1. Build the Docker image
docker build -t npm-auto-build-test .

# 2. Create a test project
mkdir test-project && cd test-project
npm init -y
echo '{"scripts": {"build": "mkdir -p dist && echo \"console.log('Hello');\" > dist/main.js"}}' > package.json

# 3. Run the action
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_DIRECTORY="." \
  -e INPUT_BUILD_DIR="dist" \
  -e INPUT_COMMIT_MESSAGE="test: automated build" \
  -e INPUT_GITHUB_TOKEN="" \
  -e INPUT_GIT_USER_NAME="Test User" \
  -e INPUT_GIT_USER_EMAIL="test@example.com" \
  npm-auto-build-test
```

### Testing Build-Only Mode

```bash
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_ONLY="true" \
  npm-auto-build-test
```

### Testing Custom Build Directory

```bash
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_DIR="build" \
  npm-auto-build-test
```

### Rebuild Without Cache

```bash
docker build --no-cache -t npm-auto-build-test .
```

## 🎯 Method 2: Automated Script Testing

Use the included testing scripts for quick testing.

### Using test.sh

```bash
# Give execution permissions (first time only)
chmod +x test.sh

# Run with defaults
./test.sh

# Test with custom parameters
./test.sh "build:prod" "build" "./my-project"

# Test specific build directory
./test.sh "build" "dist" "."
```

**Script Parameters:**

1. `command` - npm script to run (default: `build`)
2. `build-dir` - build output directory (default: `dist`)
3. `project-path` - path to test project (default: `.`)

### Using test-build-only.sh

Test build-only mode without Git operations:

```bash
chmod +x test-build-only.sh
./test-build-only.sh
```

## 🏃 Method 3: Testing with Act

[Act](https://github.com/nektos/act) simulates GitHub Actions locally.

### Installation

**macOS:**

```bash
brew install act
```

**Linux:**

```bash
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

### Usage

```bash
# Run workflow in repository
act push

# Run specific job
act -j build

# Use specific event
act pull_request

# List available workflows
act -l
```

### Act Configuration

Create `.actrc` in your project:

```bash
# .actrc
-P ubuntu-latest=catthehacker/ubuntu:act-latest
--container-architecture linux/amd64
```

## 🔧 Method 4: Manual Step-by-Step Testing

For detailed debugging and understanding the process.

### Setup Test Environment

```bash
# 1. Create test project
mkdir my-test-app && cd my-test-app
git init

# 2. Initialize npm project
npm init -y

# 3. Add build script
cat > package.json << 'EOF'
{
  "name": "test-app",
  "version": "1.0.0",
  "scripts": {
    "build": "mkdir -p dist && echo \"Built at: $(date)\" > dist/build-info.txt"
  }
}
EOF

# 4. Initial commit
git add . && git commit -m "Initial commit"
```

### Run Action Container

```bash
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_DIR="dist" \
  -e INPUT_COMMIT_MESSAGE="chore: update build" \
  -e INPUT_GITHUB_TOKEN="" \
  npm-auto-build-test
```

### Inspect Results

```bash
# Check git log
git log --oneline

# Check build files
ls -la dist/
cat dist/build-info.txt

# Check git status
git status
```

## 🔍 Environment Variables Reference

Complete list of environment variables for testing:

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `INPUT_COMMAND` | npm script to execute | `build` | `build:prod` |
| `INPUT_DIRECTORY` | Project directory | `.` | `./packages/frontend` |
| `INPUT_BUILD_DIR` | Build output directory | `dist` | `build`, `lib`, `public` |
| `INPUT_COMMIT_MESSAGE` | Commit message | `chore: update build files` | `chore: production build` |
| `INPUT_GITHUB_TOKEN` | GitHub token | (empty) | Leave empty for local tests |
| `INPUT_GIT_USER_NAME` | Git committer name | `github-actions[bot]` | `Test User` |
| `INPUT_GIT_USER_EMAIL` | Git committer email | `github-actions[bot]@users.noreply.github.com` | `test@example.com` |
| `INPUT_NODE_VERSION` | Node.js version | `18` | `20`, `22` |
| `INPUT_BUILD_ONLY` | Build without committing | `false` | `true` |

### Example with All Variables

```bash
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build:production" \
  -e INPUT_DIRECTORY="./frontend" \
  -e INPUT_BUILD_DIR="build" \
  -e INPUT_COMMIT_MESSAGE="chore: production build" \
  -e INPUT_GITHUB_TOKEN="" \
  -e INPUT_GIT_USER_NAME="Build Bot" \
  -e INPUT_GIT_USER_EMAIL="bot@example.com" \
  -e INPUT_NODE_VERSION="20" \
  -e INPUT_BUILD_ONLY="false" \
  npm-auto-build-test
```

## 📋 Testing Checklist

Use this checklist to ensure comprehensive testing:

### Basic Functionality

- [ ] ✅ Action builds correctly with Docker
- [ ] 🔍 Detects `package.json` in project directory
- [ ] 📦 Installs npm dependencies correctly
- [ ] 📦 Installs yarn dependencies (if `yarn.lock` exists)
- [ ] 🏗️ Executes specified build command
- [ ] 📁 Finds build directory with auto-detection
- [ ] 📁 Uses custom build directory when specified

### Git Operations

- [ ] 🔧 Configures Git user correctly
- [ ] 🔍 Detects changes in build files
- [ ] ✨ Commits only when changes exist
- [ ] 📝 Uses custom commit message
- [ ] 🚫 Doesn't fail when no changes detected
- [ ] 🔒 Handles `.gitignore` with `--force` flag

### Build-Only Mode

- [ ] ⚡ Skips Git operations when `build-only: true`
- [ ] ✅ Exits successfully after build
- [ ] 🚫 No commits created in build-only mode

### Logging

- [ ] 🔍 Clear and useful log messages
- [ ] ✅ Success messages displayed
- [ ] ⚠️ Warnings for common issues
- [ ] ❌ Error messages are descriptive

## 🎯 Suggested Test Cases

### 1. React Project

```bash
# Create React app
npx create-react-app test-react-app
cd test-react-app

# Test build
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_DIR="build" \
  npm-auto-build-test
```

### 2. Vue.js Project

```bash
# Create Vue app
npm create vue@latest test-vue-app
cd test-vue-app
npm install

# Test build
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_DIR="dist" \
  npm-auto-build-test
```

### 3. TypeScript Library

```bash
# Setup TypeScript project
mkdir ts-library && cd ts-library
npm init -y
npm install --save-dev typescript
npx tsc --init

# Add build script to package.json
echo '{"scripts": {"build": "tsc"}}' > package.json

# Test build
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  -e INPUT_BUILD_DIR="lib" \
  npm-auto-build-test
```

### 4. Monorepo Package

```bash
# Create monorepo structure
mkdir -p monorepo/packages/frontend
cd monorepo/packages/frontend
npm init -y

# Test build with directory
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_DIRECTORY="./packages/frontend" \
  -e INPUT_COMMAND="build" \
  npm-auto-build-test
```

### 5. Yarn Project

```bash
# Create project with Yarn
mkdir yarn-project && cd yarn-project
yarn init -y
yarn add --dev webpack webpack-cli

# Test automatic Yarn detection
docker run --rm \
  -v "$(pwd):/github/workspace" \
  -e INPUT_COMMAND="build" \
  npm-auto-build-test
```

### 6. Build Without Changes

```bash
# Create deterministic build
mkdir no-changes && cd no-changes
npm init -y
echo '{"scripts": {"build": "mkdir -p dist && echo \"STATIC\" > dist/file.txt"}}' > package.json

# Build twice - second should detect no changes
docker run --rm -v "$(pwd):/github/workspace" -e INPUT_COMMAND="build" npm-auto-build-test
docker run --rm -v "$(pwd):/github/workspace" -e INPUT_COMMAND="build" npm-auto-build-test
```

## 🐛 Troubleshooting Tests

### Docker Build Fails

**Problem:** `docker build` command fails

**Solutions:**

```bash
# Clear Docker cache
docker system prune -a

# Rebuild without cache
docker build --no-cache -t npm-auto-build-test .

# Check Docker daemon is running
docker ps
```

### Permission Denied Errors

**Problem:** Script execution denied

**Solutions:**

```bash
# Give execution permissions
chmod +x test.sh test-build-only.sh

# Or run with bash explicitly
bash test.sh
```

### Build Directory Not Found

**Problem:** "No build directory found" error

**Solutions:**

```bash
# Verify build script creates directory
npm run build
ls -la dist/

# Specify correct directory
-e INPUT_BUILD_DIR="build"  # for React
-e INPUT_BUILD_DIR="public" # for Gatsby
```

### No Changes Detected

**This is expected behavior!**

If your build generates identical output, the action correctly identifies no changes.

**To test with changes:**

```bash
# Use timestamp in build
echo '{"scripts": {"build": "mkdir -p dist && echo \"Built: $(date)\" > dist/main.js"}}' > package.json
```

## 📊 Expected Output Examples

### ✅ Successful Build and Commit

```log
[INFO] Starting NPM Auto Build Action
[INFO] Node.js version: v18.x.x
[INFO] Found package.json in /github/workspace
[INFO] Installing dependencies with npm...
[INFO] Running build command: npm run build
[INFO] Build completed successfully
[INFO] Build directory: dist
[INFO] Configuring Git...
[INFO] Adding build files to Git...
[INFO] Changes detected in build directory
[INFO] Committing changes...
[INFO] ✅ Build completed and committed successfully!
```

### ⚠️ No Changes (Normal)

```log
[INFO] Starting NPM Auto Build Action
[INFO] Found package.json in /github/workspace
[INFO] Installing dependencies with npm...
[INFO] Running build command: npm run build
[INFO] Build completed successfully
[INFO] Build directory: dist
[INFO] No changes detected in build directory
[INFO] Nothing to commit
```

### ❌ Build Failed

```log
[INFO] Starting NPM Auto Build Action
[INFO] Found package.json in /github/workspace
[INFO] Installing dependencies with npm...
[INFO] Running build command: npm run build
[ERROR] Build failed with exit code 1
[ERROR] Check your build script in package.json
```

### ✅ Build-Only Mode

```log
[INFO] Starting NPM Auto Build Action
[INFO] Build-only mode enabled - skipping Git operations
[INFO] Found package.json in /github/workspace
[INFO] Installing dependencies with npm...
[INFO] Running build command: npm run build
[INFO] Build completed successfully
[INFO] ✅ Build-only mode completed successfully
```

## 🚀 Testing in CI/CD

Test the action in your own GitHub Actions workflow:

```yaml
name: Test Action
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      
      - name: Test Action
        uses: ./  # Use local action
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-only: true  # Test without committing
```

## 🔗 Related Resources

- **[Usage Guide](Usage-Guide)** - Complete action documentation
- **[Examples](Examples)** - Real-world workflow examples
- **[Home](Home)** - Back to documentation home
