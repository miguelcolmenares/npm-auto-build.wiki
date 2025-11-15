# Welcome to NPM Auto Build Action Wiki

🚀 **Automatically build and commit your npm project's build files to your repository**

This GitHub Action runs your npm build script and automatically commits the generated build files to your repository. Perfect for keeping your source code clean while maintaining compiled assets for deployment or distribution.

## 📚 Documentation Overview

### Quick Start
- **[Usage Guide](Usage-Guide)** - Complete guide for using the action
- **[Examples](Examples)** - Real-world workflow examples
- **[Testing](Testing)** - Local testing and development guide

### Key Features

✨ **Core Capabilities:**
- 🔧 Configurable build command - Use any npm script
- 📁 Smart build directory detection - Automatic detection of common build folders
- 🤖 Automatic Git handling - Built-in authentication and commits
- 📦 Multiple package managers - Works with npm and yarn
- 🎯 Zero configuration - Works out of the box
- 🔍 Detailed logging - Clear feedback about the build process

## 🎯 Common Use Cases

1. **Frontend Deployment** - React, Vue, Angular static files
2. **Library Distribution** - Transpiled JavaScript for npm packages
3. **Documentation Sites** - VuePress, GitBook, etc.
4. **Static Site Generation** - Gatsby, Next.js, Nuxt.js

## 🚀 Quick Start Example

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

## 📖 Documentation Sections

### [Usage Guide](Usage-Guide)
Complete documentation on:
- Input parameters
- Authentication & permissions
- Build modes (build-only vs build+commit)
- Protected branches handling
- Troubleshooting

### [Examples](Examples)
Real-world workflows for:
- Complete CI/CD setup
- Monorepo builds
- Protected branches
- Framework-specific configurations

### [Testing](Testing)
Developer documentation:
- Docker testing
- Local testing scripts
- Act (GitHub Actions locally)
- Testing checklist

## 🔗 External Resources

- **[GitHub Repository](https://github.com/miguelcolmenares/npm-auto-build)**
- **[GitHub Marketplace](https://github.com/marketplace/actions/npm-auto-build)**
- **[Report Issues](https://github.com/miguelcolmenares/npm-auto-build/issues)**
- **[Discussions](https://github.com/miguelcolmenares/npm-auto-build/discussions)**

## 📊 Version Information

- **Latest Stable**: v2.x
- **Minimum Node.js**: 18
- **Checkout Compatibility**: actions/checkout@v5
- **License**: MIT

## 👨‍💻 Author

**Miguel Colmenares**
- GitHub: [@miguelcolmenares](https://github.com/miguelcolmenares)
- Email: me@miguelcolmenares.com

---

💡 **Tip**: Start with the [Usage Guide](Usage-Guide) for detailed setup instructions, or jump to [Examples](Examples) for ready-to-use workflow templates.
