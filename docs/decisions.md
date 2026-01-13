# Architectural Decision Records

**Project**: @barchart/common-node-js
**Last Updated**: 2026-01-13

## Overview

This document captures the key architectural decisions made in the @barchart/common-node-js library. Each decision is documented using the ADR (Architectural Decision Record) format to provide context, rationale, and trade-offs.

---

### ADR-001: Build System - Gulp Task Runner

**Status**: Accepted

**Context**: The project requires a build automation system to handle versioning, testing, linting, and release management. The codebase shows a comprehensive Gulp configuration for these tasks.

**Decision**: Use Gulp as the primary task runner for build automation and release management.

**Rationale**:
- Provides programmatic control over build tasks using JavaScript
- Enables complex workflow orchestration (version bumping, git operations, testing)
- Well-established in Node.js ecosystem with mature plugin support
- Allows sequential task execution with `gulp.series()`

**Implementation**: [`gulpfile.js:1-108`](../gulpfile.js:1-108)
```javascript
const gulp = require('gulp');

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

**Alternatives Considered**:
1. **npm scripts only** - Rejected because complex workflows with conditional logic and user prompts are difficult to manage in package.json scripts
2. **Grunt** - Rejected because Gulp's code-over-configuration approach provides more flexibility for complex release workflows
3. **Make** - Rejected because JavaScript-based tooling provides better integration with Node.js ecosystem

**Trade-offs**:
- ✅ Programmatic control over complex workflows
- ✅ Rich plugin ecosystem (gulp-git, gulp-prompt, gulp-jshint)
- ✅ Sequential task execution with error handling
- ⚠️ Additional dependency to maintain
- ⚠️ Gulp 4.x breaking changes from Gulp 3.x require migration effort
- ⚠️ Learning curve for contributors unfamiliar with Gulp

---

### ADR-002: Version Management - Interactive Bump Selection

**Status**: Accepted

**Context**: The project needs a versioning strategy that follows semantic versioning (semver) and allows developers to choose the appropriate version bump type during releases.

**Decision**: Implement interactive version bump selection using gulp-prompt, allowing developers to choose between patch, minor, or major version increments.

**Rationale**:
- Enforces conscious decision-making about version impact
- Prevents accidental major version bumps
- Follows semantic versioning principles
- Provides clear user interface during release process

**Implementation**: [`gulpfile.js:21-37`](../gulpfile.js:21-37)
```javascript
gulp.task('bump-choice', (cb) => {
	const processor = prompt.prompt({
		type: 'list',
		name: 'bump',
		message: 'What type of bump would you like to do?',
		choices: ['patch', 'minor', 'major'],
	}, (res) => {
		global.bump = res.bump;
		return cb();
	});
	return gulp.src(['./package.json']).pipe(processor);
});
```

**Alternatives Considered**:
1. **Automatic patch bumps** - Rejected because it doesn't allow for minor/major version changes
2. **Command-line arguments** - Rejected because interactive prompts reduce human error
3. **Conventional commits parsing** - Rejected because it requires strict commit message discipline

**Trade-offs**:
- ✅ Explicit version control decisions
- ✅ Prevents accidental breaking changes
- ✅ User-friendly interface
- ⚠️ Requires human interaction (not fully automated)
- ⚠️ Uses global variable for state sharing between tasks
- ⚠️ Cannot be run in CI/CD without modification

---

### ADR-003: Release Workflow - Git-Integrated Automation

**Status**: Accepted

**Context**: The project requires a reliable release process that ensures code quality, updates version numbers, commits changes, and creates git tags automatically.

**Decision**: Implement a comprehensive release workflow that integrates git operations, testing, and version management into a single automated pipeline.

**Rationale**:
- Ensures consistent release process across all releases
- Prevents releases from dirty working directories
- Automates repetitive git operations
- Reduces human error in release process

**Implementation**: [`gulpfile.js:89-98`](../gulpfile.js:89-98)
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

**Alternatives Considered**:
1. **Manual release process** - Rejected because it's error-prone and inconsistent
2. **CI/CD-only releases** - Rejected because developers need ability to release locally
3. **semantic-release** - Rejected because project requires interactive version selection

**Trade-offs**:
- ✅ Consistent, repeatable release process
- ✅ Automated git operations reduce errors
- ✅ Tests run before version bump
- ✅ Clean working directory enforcement
- ⚠️ Requires local git configuration
- ⚠️ Cannot easily rollback if later steps fail
- ⚠️ Pushes directly to master branch (no PR workflow)

---

### ADR-004: Code Quality - JSHint for Linting

**Status**: Accepted

**Context**: The project needs static code analysis to maintain code quality and catch potential errors before runtime.

**Decision**: Use JSHint with ES9 (ES2018) support for code linting.

**Rationale**:
- Lightweight and fast linting tool
- Configurable for ES9 features
- Integrated into gulp workflow
- Fails build on linting errors

**Implementation**: [`gulpfile.js:100-105`](../gulpfile.js:100-105)
```javascript
gulp.task('lint', () => {
	return gulp.src([ './**/*.js', './test/specs/**/*.js', '!./node_modules/**', '!./test/dist/**' ])
		.pipe(jshint({ esversion: 9 }))
		.pipe(jshint.reporter('default'))
		.pipe(jshint.reporter('fail'));
});
```

**Alternatives Considered**:
1. **ESLint** - Rejected possibly due to existing JSHint configuration or performance considerations
2. **TSLint/TypeScript** - Rejected because project uses JavaScript, not TypeScript
3. **No linting** - Rejected because code quality enforcement is essential

**Trade-offs**:
- ✅ Fast linting performance
- ✅ ES9 feature support
- ✅ Fails build on errors
- ⚠️ JSHint is less actively maintained than ESLint
- ⚠️ Limited rule customization compared to ESLint
- ⚠️ No auto-fix capability

---

### ADR-005: Working Directory Validation - Pre-Release Safety Check

**Status**: Accepted

**Context**: Releases should only occur from a clean git working directory to prevent accidental inclusion of uncommitted changes or conflicts.

**Decision**: Implement a mandatory clean working directory check before any release process begins.

**Rationale**:
- Prevents releases with uncommitted changes
- Ensures reproducible releases
- Catches potential merge conflicts before release
- Enforces git hygiene

**Implementation**: [`gulpfile.js:13-21`](../gulpfile.js:13-21)
```javascript
gulp.task('ensure-clean-working-directory', (cb) => {
    gitStatus((err, status) => {
        if (err, !status.clean) {
            throw new Error('Unable to proceed, your working directory is not clean.');
        }
        cb();
    });
});
```

**Alternatives Considered**:
1. **Warning only** - Rejected because uncommitted changes should block releases
2. **Auto-stash changes** - Rejected because it hides potential issues
3. **No validation** - Rejected because it leads to inconsistent releases

**Trade-offs**:
- ✅ Prevents accidental releases with uncommitted changes
- ✅ Enforces clean git state
- ✅ Early failure in release pipeline
- ⚠️ Requires manual cleanup before release
- ⚠️ Bug in condition check (comma operator instead of logical AND)
- ⚠️ May be overly strict for some workflows

---

### ADR-006: Version Bumping - npm version Command

**Status**: Accepted

**Context**: The project needs to update version numbers in package.json following semantic versioning conventions.

**Decision**: Use npm's built-in `npm version` command with `--no-git-tag-version` flag to update package.json version.

**Rationale**:
- Leverages npm's native version management
- Ensures package.json is properly updated
- Prevents automatic git tagging (handled separately)
- Standard approach in Node.js ecosystem

**Implementation**: [`gulpfile.js:39-50`](../gulpfile.js:39-50)
```javascript
gulp.task('bump-version', (cb) => {
	exec(`npm version ${global.bump || 'patch'} --no-git-tag-version`, {
		cwd: './'
	}, (error) => {
		if (error) {
			cb(error);
		}
		cb();
	});
});
```

**Alternatives Considered**:
1. **Manual JSON manipulation** - Rejected because npm version handles edge cases better
2. **gulp-bump plugin** - Rejected in favor of npm's native command
3. **Version in separate file** - Rejected because package.json is the standard location

**Trade-offs**:
- ✅ Uses standard npm tooling
- ✅ Handles package.json updates correctly
- ✅ Supports all semver bump types
- ⚠️ Requires child process execution
- ⚠️ Disables npm's automatic git tagging (handled separately)
- ⚠️ Potential callback error handling issue (calls cb() regardless of error)

---

### ADR-007: Git Operations - Automated Commit and Push

**Status**: Accepted

**Context**: Release process requires committing version changes and pushing to remote repository with appropriate tags.

**Decision**: Use gulp-git plugin to automate git add, commit, push, and tag operations within the release workflow.

**Rationale**:
- Automates repetitive git operations
- Ensures consistent commit messages
- Integrates with gulp task pipeline
- Handles both code push and tag creation

**Implementation**: [`gulpfile.js:52-66`](../gulpfile.js:52-66)
```javascript
gulp.task('commit-changes', () => {
    return gulp.src([ './', './package.json' ])
        .pipe(git.add())
        .pipe(git.commit('Release. Bump version number'));
});

gulp.task('push-changes', (cb) => {
    git.push('origin', 'master', cb);
});

gulp.task('create-tag', (cb) => {
    const version = getVersionFromPackage();
    git.tag(version, 'Release ' + version, (error) => {
        if (error) {
            return cb(error);
        }
        git.push('origin', 'master', { args: '--tags' }, cb);
    });
});
```

**Alternatives Considered**:
1. **Manual git commands** - Rejected because automation reduces errors
2. **Shell script** - Rejected because JavaScript integration is cleaner
3. **Git hooks** - Rejected because explicit workflow is more transparent

**Trade-offs**:
- ✅ Automated git operations
- ✅ Consistent commit messages
- ✅ Automatic tag creation with version number
- ⚠️ Hardcoded 'master' branch (not main or configurable)
- ⚠️ No support for protected branches requiring PRs
- ⚠️ Direct push to master bypasses code review

---

### ADR-008: Testing Integration - Pre-Release Test Execution

**Status**: Accepted

**Context**: Code quality must be verified before any release to prevent shipping broken code.

**Decision**: Execute npm test command as part of the release workflow, failing the release if tests fail.

**Rationale**:
- Ensures all tests pass before release
- Prevents broken releases
- Uses standard npm test command
- Integrated into automated release pipeline

**Implementation**: [`gulpfile.js:68-77`](../gulpfile.js:68-77)
```javascript
gulp.task('execute-node-tests', (cb) => {
	exec(`npm test`, { cwd: './' }, (error) => {
		if (error) {
			cb(error);
		}
		cb();
	});
});

gulp.task('execute-tests', gulp.series('execute-node-tests'));
```

**Alternatives Considered**:
1. **Skip tests in release** - Rejected because it risks shipping broken code
2. **Separate test command** - Rejected because npm test is standard
3. **Only lint, no tests** - Rejected because runtime behavior must be verified

**Trade-offs**:
- ✅ Prevents broken releases
- ✅ Uses standard npm test command
- ✅ Fails release on test failure
- ⚠️ Potential callback error handling issue (calls cb() regardless of error)
- ⚠️ No test coverage reporting
- ⚠️ Test execution time adds to release duration

---

### ADR-009: Package Distribution - NPM Public Registry

**Status**: Accepted

**Context**: The library needs to be distributed to users and must be publicly accessible as indicated in the README.

**Decision**: Publish the library as a public package on NPM registry under the @barchart scope.

**Rationale**:
- NPM is the standard package manager for Node.js
- Public availability aligns with MIT license
- Scoped package (@barchart) provides namespace organization
- Enables easy installation via npm install

**Implementation**: [`readme.md:31-35`](../readme.md:31-35)
```markdown
This library has been published as a *public* module to NPM as [@barchart/common-node-js](https://www.npmjs.com/package/@barchart/common-node-js).

```shell
npm install @barchart/common-node-js -S
```
```

**Alternatives Considered**:
1. **Private NPM registry** - Rejected because library is intended to be public
2. **GitHub Packages** - Rejected because NPM has wider adoption
3. **Direct git installation** - Rejected because versioned releases are cleaner

**Trade-offs**:
- ✅ Standard Node.js distribution method
- ✅ Public accessibility
- ✅ Scoped package prevents naming conflicts
- ✅ Version management through NPM
- ⚠️ Requires NPM account with @barchart scope access
- ⚠️ Published code is immutable (cannot unpublish after 24 hours)
- ⚠️ Public exposure of any security vulnerabilities

---

### ADR-010: License Choice - MIT License

**Status**: Accepted

**Context**: The project needs a license that allows broad usage while being compatible with commercial applications.

**Decision**: Use MIT License for the project.

**Rationale**:
- Permissive license allows commercial use
- Minimal restrictions on usage
- Industry standard for open-source JavaScript libraries
- Compatible with most other licenses

**Implementation**: [`readme.md:37-39`](../readme.md:37-39)
```markdown
#### License

This software is provided under the MIT license.
```

**Alternatives Considered**:
1. **Apache 2.0** - Rejected possibly due to patent clause complexity
2. **GPL** - Rejected because copyleft requirements limit commercial adoption
3. **Proprietary** - Rejected because project is intended to be open source

**Trade-offs**:
- ✅ Maximum adoption potential
- ✅ Commercial-friendly
- ✅ Simple and well-understood
- ✅ Compatible with most other licenses
- ⚠️ No patent protection clause
- ⚠️ No copyleft protection (derivatives can be closed-source)
- ⚠️ Minimal liability protection

---

### ADR-011: Default Task - Linting as Primary Check

**Status**: Accepted

**Context**: Developers need a quick default command to verify code quality during development.

**Decision**: Set the default gulp task to run linting only.

**Rationale**:
- Fast feedback during development
- Catches common errors quickly
- Doesn't require full test suite execution
- Encourages frequent code quality checks

**Implementation**: [`gulpfile.js:107-108`](../gulpfile.js:107-108)
```javascript
gulp.task('default', gulp.series('lint'));
```

**Alternatives Considered**:
1. **Default to tests** - Rejected because tests may be slower
2. **Default to build** - Rejected because no build step is defined
3. **No default task** - Rejected because convention expects a default

**Trade-offs**:
- ✅ Fast feedback loop
- ✅ Encourages code quality checks
- ✅ Low barrier to entry for contributors
- ⚠️ Doesn't run tests by default
- ⚠️ May give false confidence (linting passes but tests fail)
- ⚠️ Developers must remember to run tests separately

---

### ADR-012: Module Scope - Node.js Only

**Status**: Accepted

**Context**: The library provides utilities that may have different implementations for browser vs. Node.js environments.

**Decision**: Scope this library exclusively for Node.js environments, with a separate companion library (@barchart/common-js) for browser-compatible utilities.

**Rationale**:
- Clear separation of concerns
- Node.js-specific features (AWS SDK, database access, streams)
- Avoids bundling Node.js-only dependencies in browser builds
- Companion library provides browser-compatible alternatives

**Implementation**: [`readme.md:1-24`](../readme.md:1-24)
```markdown
# @barchart/common-node-js

A *public* library of JavaScript utilities — suitable for use in both Node.js environments.

### Overview

#### Features

* Promise-based convenience wrappers for the AWS services (e.g. DynamoDB, S3, SES, SNS, SQS, more)
* Promise-based convenience wrappers for relational dB access (PostgreSQL, MySQL)
* Advanced utilities for working with Node.js streams
* A workflow engine based on a priority queue
* Pluggable asynchronous message bus for request-response (including an Amazon SQS implementation)
* Pluggable asynchronous message bus for publish-subscribe (including an Amazon SNS/SQS implementation)
* Abstraction for HTTP servers with REST and Socket.IO endpoints (using Express)
* Browse the code...

#### Companion Library

A companion library called [@barchart/common-js](https://github.com/barchart/barchart-common-js) contains a more general set of utilities which are suitable for either Node.js or browser environments.
```

**Alternatives Considered**:
1. **Universal library** - Rejected because Node.js-specific features don't work in browsers
2. **Conditional exports** - Rejected because it increases complexity
3. **Browser polyfills** - Rejected because AWS SDK and database drivers cannot be polyfilled

**Trade-offs**:
- ✅ Clear scope and purpose
- ✅ Optimized for Node.js environment
- ✅ No unnecessary browser compatibility code
- ✅ Companion library provides browser alternative
- ⚠️ Requires maintaining two separate libraries
- ⚠️ Code duplication between libraries for shared utilities
- ⚠️ Users must choose correct library for their environment

---

## Future Considerations

### Technical Debt

1. **Error Handling in Callbacks**: Several gulp tasks have potential callback error handling issues where `cb()` is called regardless of error state (ADR-006, ADR-008).

2. **Working Directory Check Bug**: The `ensure-clean-working-directory` task uses comma operator instead of logical AND, which may not work as intended (ADR-005).

3. **Hardcoded Branch Name**: Git operations target 'master' branch, should be configurable or updated to 'main' (ADR-007).

4. **Global State**: Version bump choice uses global variable for state sharing between tasks, which is fragile (ADR-002).

### Potential Improvements

1. **Migration to ESLint**: Consider migrating from JSHint to ESLint for better rule customization and active maintenance (ADR-004).

2. **CI/CD Integration**: Add support for automated releases in CI/CD environments (ADR-002, ADR-003).

3. **Protected Branch Support**: Add support for release workflows that work with protected branches and PR requirements (ADR-007).

4. **Test Coverage Reporting**: Integrate test coverage reporting into the test execution task (ADR-008).

5. **Conventional Commits**: Consider adopting conventional commits for automated version determination (ADR-002).

---

## Summary

The @barchart/common-node-js library demonstrates a well-structured approach to Node.js library development with:

- Automated release workflow with safety checks
- Interactive version management following semver
- Integrated testing and linting
- Clear separation from browser-compatible utilities
- Public distribution via NPM with permissive licensing

The build system prioritizes developer experience with interactive prompts and automated git operations, though some technical debt exists in error handling and configuration flexibility.