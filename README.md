# @avicenne-studio/typescript-config

Avicenne Studio's shareable TypeScript configuration bundle that automatically sets up and configures development tools for TypeScript projects in a standardized way.

## Overview

This package acts as an **automated project setup tool** that configures three main development tools when installed:

- **ESLint** - Code linting and quality enforcement
- **Prettier** - Code formatting and style consistency
- **Husky** - Git hooks for automated quality checks

## What it does

### 1. ESLint Configuration

- Installs `@avicenne-studio/eslint-config` as a dev dependency
- Creates/updates `.eslintrc.json` with the Avicenne Studio ESLint configuration
- Adds npm scripts: `lint` and `lint:fix`
- Cleans up any conflicting ESLint config files
- Removes ESLint config from `package.json` if present

### 2. Prettier Configuration

- Installs `@avicenne-studio/prettier-config` as a dev dependency
- Creates/updates `.prettierrc.json` with the Avicenne Studio Prettier configuration
- Adds npm scripts: `format` and `format:check`
- Cleans up any conflicting Prettier config files
- Removes Prettier config from `package.json` if present

### 3. Husky Git Hooks

- Installs `husky` as a dev dependency
- Sets up Git hooks (specifically a pre-commit hook that runs `npm run lint`)
- Adds the `prepare` script to `package.json`
- Creates the `.husky` directory structure

## Installation

Install as a dev dependency in your TypeScript project:

```bash
npm install --save-dev @avicenne-studio/typescript-config
```

## How it works

1. **Post-install execution**: When you install this package, it automatically runs via the `postinstall` script
2. **Interactive setup**: It prompts you with questions about which tools you want to install (ESLint, Prettier, Husky)
3. **Smart configuration**: It intelligently merges with existing configurations rather than overwriting them
4. **Conflict resolution**: It detects and offers to clean up conflicting configuration files
5. **Dependency management**: Automatically installs the required peer dependencies

## Key Features

- **Non-destructive**: Uses `deepmerge` to intelligently merge configurations
- **Interactive**: Uses `inquirer` to ask for user preferences
- **Conflict-aware**: Detects and handles existing configurations gracefully
- **Standardized**: Ensures all Avicenne Studio projects use the same tooling setup
- **Extensible**: Has TODO comments for future features like lint-staged, GitHub Actions, PR templates, and commitlint

## Requirements

This package requires that you run NPM scripts with the following flags:

```bash
--foreground-scripts --no-progress
```

## Peer Dependencies

This package requires the following peer dependencies:

- `@avicenne-studio/eslint-config` (>= 1)
- `@avicenne-studio/prettier-config` (>= 1)

## Development

### Building

```bash
npm run build
```

### Linting

```bash
npm run lint
npm run lint:fix
```

### Formatting

```bash
npm run format
npm run format:check
```

## Testing Locally

Here are different methods to test this package locally before publishing:

### Method 1: Using npm pack (Recommended)

This is the most realistic way to test since it simulates the actual package installation:

```bash
# 1. Build and package your package
npm run build
npm pack

# 2. Create a test project
mkdir ../test-project
cd ../test-project
npm init -y

# 3. Install your local package
npm install ../typescript-config/avicenne-studio-typescript-config-1.0.3.tgz --foreground-scripts --no-progress

# 4. Answer the interactive prompts (Y/n for ESLint, Prettier, Husky)
```

### Method 2: Using npm link

This creates a symlink to your local package:

```bash
# 1. Link your package globally
npm link

# 2. Create a test project
mkdir ../test-project
cd ../test-project
npm init -y

# 3. Link to your package
npm link @avicenne-studio/typescript-config

# 4. Run the setup manually
node node_modules/@avicenne-studio/typescript-config/dist/index.mjs
```

### Method 3: Direct Testing

Test the package logic directly without npm:

```bash
# 1. Create a test project
mkdir ../test-project
cd ../test-project
npm init -y

# 2. Run the package directly
node ../typescript-config/dist/index.mjs
```

### Method 4: Testing Specific Components

You can test individual modules:

```bash
# Test ESLint setup
node ../typescript-config/dist/eslint.mjs

# Test Prettier setup
node ../typescript-config/dist/prettier.mjs

# Test Husky setup
node ../typescript-config/dist/husky.mjs
```

### What to Test

When testing, make sure to verify:

1. **Interactive prompts work correctly** - The package should ask about ESLint, Prettier, and Husky
2. **Configuration files are created** - Check for `.eslintrc.json`, `.prettierrc.json`, `.husky/` directory
3. **Package.json scripts are added** - Verify `lint`, `lint:fix`, `format`, `format:check`, `prepare` scripts
4. **Dependencies are installed** - Check that peer dependencies are installed
5. **Conflict resolution** - Test with existing config files to ensure proper merging
6. **Error handling** - Test with missing dependencies or invalid configurations

### Testing Notes

- **Always use the flags**: `--foreground-scripts --no-progress` when installing
- **The package requires an interactive terminal** - It won't work in CI/CD without modifications
- **Clean test projects** - Remove `node_modules` and `package-lock.json` between tests
- **Version bumping** - Increment the version in `package.json` for each test to avoid caching issues

## License

ISC

## Authors

- **Aurélien** <git@garnier.dev> (https://garnier.dev) - Original author
- **Faris Chtatou** <faris.manage@gmail.com> - Contributor & Maintainer
