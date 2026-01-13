# Project Structure

## Overview

This document describes the structural organization of the `@barchart/common-node-js` project based on the available codebase context.

## Project Information

- **Name**: @barchart/common-node-js
- **Type**: Public NPM library
- **License**: MIT
- **Purpose**: JavaScript utilities library for Node.js environments

## File Inventory

### Root Level Files

| File | Lines | Purpose |
|------|-------|----------|
| [`readme.md`](../Ru913-testing-9350503/readme.md) | 47 | Project documentation and overview |
| [`gulpfile.js`](../Ru913-testing-9350503/gulpfile.js) | 103 | Build automation and release management |

## Directory Structure

```
Ru913-testing-9350503/
├── readme.md (47 lines)
├── gulpfile.js (103 lines)
└── package.json (referenced, not in context)
```

## Module Organization

### Build System

The project uses **Gulp** as its build automation tool.

**Build File**: [`gulpfile.js`](../Ru913-testing-9350503/gulpfile.js) - 103 lines

### Dependencies

Based on the gulpfile.js, the following build dependencies are used:

- `gulp` - Task automation
- `gulp-git` - Git operations
- `git-get-status` - Git status checking
- `gulp-jshint` - JavaScript linting
- `gulp-prompt` - Interactive prompts
- `child_process` - Node.js process execution
- `fs` - File system operations

## Entry Points

**Not found in codebase** - The main entry point is not visible in the provided context. Based on standard Node.js conventions, it would typically be defined in `package.json` under the `main` field.

## Build and Deployment

### Build Commands

The following Gulp tasks are defined in [`gulpfile.js`](../Ru913-testing-9350503/gulpfile.js):

#### Primary Tasks

1. **`gulp` (default)** - Runs linting
   - Executes: `gulp lint`

2. **`gulp test`** - Runs test suite
   - Executes: `gulp execute-tests`

3. **`gulp release`** - Complete release workflow
   - Steps:
     1. `ensure-clean-working-directory` - Verifies clean git status
     2. `execute-node-tests` - Runs npm test
     3. `bump-choice` - Interactive version bump selection (patch/minor/major)
     4. `bump-version` - Updates package.json version
     5. `commit-changes` - Commits version bump
     6. `push-changes` - Pushes to origin/master
     7. `create-tag` - Creates and pushes git tag

#### Supporting Tasks

- **`gulp lint`** - JavaScript linting with JSHint
  - Targets: All `.js` files except `node_modules` and `test/dist`
  - ESVersion: 9

- **`gulp execute-node-tests`** - Executes `npm test`

- **`gulp ensure-clean-working-directory`** - Git status validation

- **`gulp bump-choice`** - Interactive version bump type selection

- **`gulp bump-version`** - NPM version bump execution

- **`gulp commit-changes`** - Git commit with message "Release. Bump version number"

- **`gulp push-changes`** - Git push to origin/master

- **`gulp create-tag`** - Git tag creation and push

### Release Process

The automated release process (lines 74-82 in gulpfile.js):

```javascript
gulp.task('release', gulp.series(
    'ensure-clean-working-directory',
    'execute-node-tests',
    'bump-choice',
    'bump-version',
    'commit-changes',
    'push-changes',
    'create-tag'
));
```

## Code Organization Patterns

### Not Found in Codebase

The following structural information is not available in the provided context:

- Source code directory structure
- Test directory organization
- Module exports and internal dependencies
- Configuration file locations
- Main application entry points
- Internal code organization patterns

### Known Features (from README)

According to [`readme.md`](../Ru913-testing-9350503/readme.md), the library includes:

- Promise-based AWS service wrappers (DynamoDB, S3, SES, SNS, SQS)
- Promise-based relational database wrappers (PostgreSQL, MySQL)
- Node.js stream utilities
- Workflow engine with priority queue
- Asynchronous message bus (request-response pattern)
- Publish-subscribe message bus
- HTTP server abstraction (Express, REST, Socket.IO)

## Configuration and Environment

### Package Management

- **NPM Package**: `@barchart/common-node-js`
- **Installation**: `npm install @barchart/common-node-js -S`

### Version Management

Version information is stored in `package.json` (referenced in gulpfile.js line 14-16):

```javascript
function getVersionFromPackage() {
    return JSON.parse(fs.readFileSync('./package.json', 'utf8')).version;
}
```

## Companion Libraries

- **[@barchart/common-js](https://github.com/barchart/barchart-common-js)** - General utilities for Node.js and browser environments

## Documentation

- **Format**: JSDoc
- **Location**: Inline code documentation (not visible in current context)
- **Status**: Mentioned as basis for formal documentation

## Testing

### Test Execution

- **Command**: `npm test` (executed via gulp task)
- **Test Files**: Located in `test/specs/` directory (referenced in lint task, line 85)
- **Test Distribution**: `test/dist/` directory (excluded from linting)

### Linting Configuration

- **Tool**: JSHint
- **ES Version**: 9
- **Excluded Paths**:
  - `./node_modules/**`
  - `./test/dist/**`

## Git Workflow

### Branch Strategy

- **Main Branch**: `master`
- **Release Process**: Automated via gulp release task

### Version Control

- Git tags created for each release
- Automatic commit messages: "Release. Bump version number"
- Clean working directory required for releases

## File Metrics Summary

| Metric | Count |
|--------|-------|
| Total Files (in context) | 2 |
| Total Lines | 150 |
| Documentation Files | 1 |
| Build Files | 1 |
| Large Files (>500 lines) | 0 |
| Small Files (<10 lines) | 0 |

## Missing Context

The following structural elements are referenced but not present in the provided context:

1. `package.json` - Package configuration and dependencies
2. Source code files - Main library implementation
3. Test files - Test specifications and fixtures
4. Configuration files - Environment and build configuration
5. `node_modules/` - Third-party dependencies
6. AWS CodeBuild configuration
7. Documentation source files (JSDoc)

## Notes

This structure documentation is based on limited context (2 files). A complete structural analysis would require access to:

- The full source code directory
- Test files and fixtures
- Configuration files
- Package.json with complete dependency list
- Any additional build or deployment scripts