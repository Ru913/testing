# Architecture

## Project Overview

**Package**: `@barchart/common-node-js`
**Version**: Not found in codebase
**License**: MIT
**Repository**: https://github.com/barchart/common-node-js

### Project Metrics

- [`readme.md`](../readme.md) - 41 lines - Project documentation
- [`gulpfile.js`](../gulpfile.js) - 107 lines - Build automation and release management

## Project Structure

```
@barchart/common-node-js/
├── readme.md          (41 lines)
├── gulpfile.js        (107 lines)
└── package.json       (referenced but not provided)
```

## Core Features

Based on [`readme.md:11-21`](../readme.md:11-21):

- Promise-based convenience wrappers for AWS services (DynamoDB, S3, SES, SNS, SQS)
- Promise-based convenience wrappers for relational database access (PostgreSQL, MySQL)
- Advanced utilities for working with Node.js streams
- Workflow engine based on priority queue
- Pluggable asynchronous message bus for request-response (Amazon SQS implementation)
- Pluggable asynchronous message bus for publish-subscribe (Amazon SNS/SQS implementation)
- Abstraction for HTTP servers with REST and Socket.IO endpoints (using Express)

## Build System

### Technology Stack

From [`gulpfile.js:1-9`](../gulpfile.js:1-9):

```javascript
// From gulpfile.js:1-9
const exec = require('child_process').exec;

const gulp = require('gulp');

const git = require('gulp-git'),
    gitStatus = require('git-get-status'),
    jshint = require('gulp-jshint'),
	prompt = require('gulp-prompt');

const fs = require('fs');
```

**Build Dependencies**:
- `gulp` - Task automation
- `gulp-git` - Git operations
- `git-get-status` - Working directory status
- `gulp-jshint` - JavaScript linting
- `gulp-prompt` - Interactive prompts

### Build Tasks

#### Task Flow Diagram

```
Release Flow:
┌─────────────────────────────────┐
│ ensure-clean-working-directory  │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│    execute-node-tests           │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│      bump-choice                │
│  (patch/minor/major)            │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│      bump-version               │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│     commit-changes              │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│      push-changes               │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│       create-tag                │
└─────────────────────────────────┘
```

#### Available Gulp Tasks

**1. ensure-clean-working-directory** - [`gulpfile.js:15-24`](../gulpfile.js:15-24)
```javascript
// From gulpfile.js:15-24
gulp.task('ensure-clean-working-directory', (cb) => {
    gitStatus((err, status) => {
        if (err, !status.clean) {
            throw new Error('Unable to proceed, your working directory is not clean.');
        }

        cb();
    });
});
```
Verifies git working directory is clean before release.

**2. bump-choice** - [`gulpfile.js:26-40`](../gulpfile.js:26-40)
```javascript
// From gulpfile.js:26-40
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
Interactive prompt for version bump type (patch/minor/major).

**3. bump-version** - [`gulpfile.js:42-53`](../gulpfile.js:42-53)
```javascript
// From gulpfile.js:42-53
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
Executes npm version bump without creating git tag.

**4. commit-changes** - [`gulpfile.js:55-59`](../gulpfile.js:55-59)
```javascript
// From gulpfile.js:55-59
gulp.task('commit-changes', () => {
    return gulp.src([ './', './package.json' ])
        .pipe(git.add())
        .pipe(git.commit('Release. Bump version number'));
});
```
Commits version changes with standard message.

**5. push-changes** - [`gulpfile.js:61-63`](../gulpfile.js:61-63)
```javascript
// From gulpfile.js:61-63
gulp.task('push-changes', (cb) => {
    git.push('origin', 'master', cb);
});
```
Pushes commits to origin/master.

**6. create-tag** - [`gulpfile.js:65-75`](../gulpfile.js:65-75)
```javascript
// From gulpfile.js:65-75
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
Creates and pushes git tag for release.

**7. execute-node-tests** - [`gulpfile.js:77-86`](../gulpfile.js:77-86)
```javascript
// From gulpfile.js:77-86
gulp.task('execute-node-tests', (cb) => {
	exec(`npm test`, { cwd: './' }, (error) => {
		if (error) {
			cb(error);
		}

		cb();
	});
});
```
Runs npm test suite.

**8. lint** - [`gulpfile.js:99-104`](../gulpfile.js:99-104)
```javascript
// From gulpfile.js:99-104
gulp.task('lint', () => {
	return gulp.src([ './**/*.js', './test/specs/**/*.js', '!./node_modules/**', '!./test/dist/**' ])
		.pipe(jshint({ esversion: 9 }))
		.pipe(jshint.reporter('default'))
		.pipe(jshint.reporter('fail'));
});
```
Lints JavaScript files using JSHint with ES9 support.

**9. release** - [`gulpfile.js:91-97`](../gulpfile.js:91-97)
```javascript
// From gulpfile.js:91-97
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
Complete release workflow.

**10. test** - [`gulpfile.js:106`](../gulpfile.js:106)
Alias for execute-tests.

**11. default** - [`gulpfile.js:108`](../gulpfile.js:108)
Runs lint task by default.

### Helper Functions

From [`gulpfile.js:11-13`](../gulpfile.js:11-13):

```javascript
// From gulpfile.js:11-13
function getVersionFromPackage() {
    return JSON.parse(fs.readFileSync('./package.json', 'utf8')).version;
}
```

Reads version from package.json.

## Companion Library

From [`readme.md:25-27`](../readme.md:25-27):

**[@barchart/common-js](https://github.com/barchart/barchart-common-js)** - General utilities suitable for both Node.js and browser environments.

## Installation

From [`readme.md:35-37`](../readme.md:35-37):

```shell
npm install @barchart/common-node-js -S
```

## Documentation

From [`readme.md:31`](../readme.md:31):

Code is documented with JSDoc.

## CI/CD

From [`readme.md:3`](../readme.md:3):

[![AWS CodeBuild](https://codebuild.us-east-1.amazonaws.com/badges?uuid=...)](https://github.com/barchart/common-node-js)

Project uses AWS CodeBuild for continuous integration.

## Missing Information

- Actual source code files not provided in context
- package.json contents not available
- Test specifications not provided
- Dependency versions not found
- Runtime version requirements not specified
- API documentation not present in provided files