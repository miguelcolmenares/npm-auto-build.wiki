# Workflow Examples

Real-world examples of using the NPM Auto Build GitHub Action in different scenarios.

## 📁 Available Examples

### Complete CI/CD Setup

Shows dual-mode operation for PR testing and main branch deployment.

```yaml
name: Complete Build Workflow
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    # Only needed for main branch commits
    permissions:
      contents: write
    
    steps:
      - name: Checkout
        uses: actions/checkout@v5

      # PR Testing - Build only, no commit
      - name: Test Build (PR only)
        if: github.event_name == 'pull_request'
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          build-only: true  # No token needed, no permissions required

      # Main Branch - Build and commit
      - name: Build and Deploy (Main)
        if: github.event_name == 'push'
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-dir: dist
          commit-message: "chore: update build files [skip ci]"
```

**Key Features:**

- ✅ PR builds test without committing
- ✅ Main branch builds and commits
- ✅ No permissions needed for PRs
- ✅ Smart conditional logic

### Monorepo Multi-Package Build

Perfect for workspaces with multiple npm packages.

```yaml
name: Monorepo Build
on:
  push:
    branches: [ main ]

jobs:
  build-packages:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    strategy:
      matrix:
        package:
          - name: 'frontend'
            dir: './packages/frontend'
            build-dir: 'dist'
            command: 'build:prod'
          - name: 'admin'
            dir: './packages/admin'
            build-dir: 'build'
            command: 'build'
          - name: 'mobile-web'
            dir: './packages/mobile'
            build-dir: 'dist'
            command: 'build:prod'
    
    steps:
      - name: Checkout
        uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Build ${{ matrix.package.name }}
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          directory: ${{ matrix.package.dir }}
          command: ${{ matrix.package.command }}
          build-dir: ${{ matrix.package.build-dir }}
          commit-message: 'chore: update ${{ matrix.package.name }} build'
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

**Key Features:**

- 🏗️ Parallel builds with matrix strategy
- 📁 Custom directory per package
- 🎯 Targeted commit messages
- ⚡ Efficient multi-package handling

### Protected Branches Setup

Two approaches for working with branch protection.

#### Approach 1: Pull Request Mode (Recommended)

```yaml
name: Protected Branch - PR Mode
on:
  push:
    branches: [ main ]

jobs:
  build-and-pr:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write  # For creating PRs
    
    steps:
      - name: Checkout
        uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Create PR
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          create-pr: true  # Creates PR instead of direct push
          commit-message: "chore: update build files"
```

**Advantages:**

- ✅ Works with standard `GITHUB_TOKEN`
- ✅ Respects branch protection
- ✅ Allows code review
- ✅ No PAT setup required

#### Approach 2: Personal Access Token

```yaml
name: Protected Branch - PAT Mode
on:
  push:
    branches: [ main ]

jobs:
  build-with-pat:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - name: Checkout with PAT
        uses: actions/checkout@v5
        with:
          token: ${{ secrets.PAT }}  # Personal Access Token

      - name: Build and Push
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.PAT }}
          commit-message: "chore: update build files"
          git-user-name: "Build Bot"
          git-user-email: "bot@mycompany.com"
```

**PAT Setup Steps:**

1. Create PAT in GitHub Settings → Developer settings
2. Select scope: `repo`
3. Add as repository secret: `PAT`

## 🎯 Framework-Specific Examples

### React Application

```yaml
name: Build React App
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
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Auto Build React
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build'
          build-dir: 'build'  # React uses 'build' by default
          commit-message: 'chore: update React production build'
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Vue.js Application

```yaml
name: Build Vue App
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
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Auto Build Vue
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build'
          build-dir: 'dist'  # Vue uses 'dist' by default
          commit-message: 'chore: update Vue production build'
          github-token: ${{ secrets.GITHUB_TOKEN }}
          node-version: '20'
```

### TypeScript Library

```yaml
name: Build TypeScript Library
on:
  push:
    branches: [ main ]
  release:
    types: [ published ]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Build Library
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build'
          build-dir: 'lib'  # TypeScript libs often use 'lib'
          commit-message: 'chore: compile TypeScript to JavaScript'
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Next.js Application

```yaml
name: Build Next.js App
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
        with:
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Build Next.js
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build'
          build-dir: '.next'  # Next.js build output
          commit-message: 'chore: update Next.js build'
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## 🚀 Advanced Use Cases

### Deploy to GitHub Pages

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pages: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build for GitHub Pages
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build'
          build-dir: 'dist'
          commit-message: '🚀 Deploy to GitHub Pages'
          github-token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Deploy to Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### Library Distribution with NPM

```yaml
name: Build and Publish Library
on:
  push:
    tags: [ 'v*' ]

jobs:
  build-and-publish:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build TypeScript Library
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build:lib'
          build-dir: 'lib'
          commit-message: 'chore: update compiled library'
          github-token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Setup Node for NPM
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          registry-url: 'https://registry.npmjs.org'
      
      - name: Publish to NPM
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Multi-Stage Build with Tests

```yaml
name: Test, Build, and Deploy
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      
      - name: Run Tests
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test  # Only build after tests pass
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build Application
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          build-only: ${{ github.event_name == 'pull_request' }}
          commit-message: "chore: update build [skip ci]"
```

### Custom Bot Identity

```yaml
name: Production Build with Custom Bot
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
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Production Build
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          command: 'build:production'
          build-dir: 'dist'
          commit-message: '🏗️ Production build update [skip ci]'
          github-token: ${{ secrets.GITHUB_TOKEN }}
          git-user-name: 'Production Bot'
          git-user-email: 'bot@mycompany.com'
          node-version: '20'
```

### Conditional Build with Path Filtering

```yaml
name: Conditional Build
on:
  push:
    branches: [ main ]
    paths:
      - 'src/**'
      - 'package.json'

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    
    steps:
      - uses: actions/checkout@v5
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build on Source Changes
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          commit-message: "chore: rebuild after source changes [skip ci]"
```

## 📦 Yarn-Based Projects

The action automatically detects Yarn:

```yaml
name: Build with Yarn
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
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Build with Yarn
        uses: miguelcolmenares/npm-auto-build@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          # Automatically uses yarn if yarn.lock exists
```

## 🔗 Related Resources

- **[Usage Guide](Usage-Guide)** - Complete parameter reference
- **[Testing](Testing)** - Local development and testing
- **[Home](Home)** - Back to documentation home
