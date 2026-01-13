# Glossary

## Overview

This glossary defines terms, concepts, and technologies used in the @barchart/common-node-js library.

---

## Terms (Alphabetical)

### AWS
**Amazon Web Services**

Cloud computing platform providing various services including DynamoDB, S3, SES, SNS, and SQS.

**Usage in codebase:**
- Referenced in [`readme.md`](../readme.md) as supported services with promise-based convenience wrappers

---

### AWS CodeBuild
**Continuous Integration Service**

AWS service for building and testing code, used for CI/CD pipeline.

**Usage in codebase:**
- Badge displayed in [`readme.md`](../readme.md)
- Build status: `https://codebuild.us-east-1.amazonaws.com/badges?uuid=...`

---

### DynamoDB
**NoSQL Database Service**

AWS managed NoSQL database service supported by this library.

**Usage in codebase:**
- Listed as supported AWS service in [`readme.md`](../readme.md)
- Promise-based convenience wrappers provided

---

### Express
**Web Application Framework**

Node.js web application framework used for HTTP server abstraction.

**Usage in codebase:**
- Mentioned in [`readme.md`](../readme.md) as underlying framework for REST and Socket.IO endpoints

---

### Gulp
**Task Runner**

JavaScript task runner used for build automation and development workflows.

**Usage in codebase:**
- [`gulpfile.js`](../gulpfile.js) - Build configuration
- Tasks defined: `lint`, `test`, `release`, `bump-version`, etc.

---

### JSDoc
**Documentation Generator**

Documentation generator for JavaScript code using specially-formatted comments.

**Usage in codebase:**
- Referenced in [`readme.md`](../readme.md) as documentation standard
- Quote: "The code is documented with JSDoc"

---

### JSHint
**JavaScript Linter**

Static code analysis tool for detecting errors and potential problems in JavaScript code.

**Usage in codebase:**
- [`gulpfile.js:95-99`](../gulpfile.js:95-99)
```javascript
gulp.task('lint', () => {
	return gulp.src([ './**/*.js', './test/specs/**/*.js', '!./node_modules/**', '!./test/dist/**' ])
		.pipe(jshint({ esversion: 9 }))
		.pipe(jshint.reporter('default'))
		.pipe(jshint.reporter('fail'));
});
```

---

### MIT License
**Open Source License**

Permissive open source license allowing free use, modification, and distribution.

**Usage in codebase:**
- Specified in [`readme.md`](../readme.md): "This software is provided under the MIT license"

---

### MySQL
**Relational Database**

Open-source relational database management system supported by this library.

**Usage in codebase:**
- Listed in [`readme.md`](../readme.md) as supported database with promise-based wrappers

---

### NPM
**Node Package Manager**

Package manager for JavaScript and Node.js.

**Usage in codebase:**
- Package published as `@barchart/common-node-js`
- Installation: `npm install @barchart/common-node-js -S`
- Version commands in [`gulpfile.js:38`](../gulpfile.js:38)

---

### PostgreSQL
**Relational Database**

Open-source relational database management system supported by this library.

**Usage in codebase:**
- Listed in [`readme.md`](../readme.md) as supported database with promise-based wrappers

---

### S3
**Simple Storage Service**

AWS object storage service supported by this library.

**Usage in codebase:**
- Listed as supported AWS service in [`readme.md`](../readme.md)
- Promise-based convenience wrappers provided

---

### SES
**Simple Email Service**

AWS email sending service supported by this library.

**Usage in codebase:**
- Listed as supported AWS service in [`readme.md`](../readme.md)
- Promise-based convenience wrappers provided

---

### SNS
**Simple Notification Service**

AWS pub/sub messaging service supported by this library.

**Usage in codebase:**
- Listed as supported AWS service in [`readme.md`](../readme.md)
- Used in publish-subscribe message bus implementation

---

### Socket.IO
**Real-time Communication Library**

Library enabling real-time, bidirectional communication between web clients and servers.

**Usage in codebase:**
- Mentioned in [`readme.md`](../readme.md) as supported endpoint type in HTTP server abstraction

---

### SQS
**Simple Queue Service**

AWS message queuing service supported by this library.

**Usage in codebase:**
- Listed as supported AWS service in [`readme.md`](../readme.md)
- Used in request-response message bus implementation
- Used in publish-subscribe message bus implementation (with SNS)

---

## Concepts

### Message Bus
**Asynchronous Communication Pattern**

Pluggable system for asynchronous messaging supporting:
- Request-response pattern (Amazon SQS implementation)
- Publish-subscribe pattern (Amazon SNS/SQS implementation)

**Usage in codebase:**
- Feature listed in [`readme.md`](../readme.md)

---

### Priority Queue
**Data Structure**

Queue where elements are processed based on priority rather than insertion order.

**Usage in codebase:**
- Used as basis for workflow engine in [`readme.md`](../readme.md)

---

### Promise-based Wrappers
**Asynchronous Pattern**

Convenience wrappers that convert callback-based APIs to Promise-based APIs for easier async/await usage.

**Usage in codebase:**
- Core feature for AWS services in [`readme.md`](../readme.md)
- Core feature for database access in [`readme.md`](../readme.md)

---

### REST
**Representational State Transfer**

Architectural style for web services using HTTP methods.

**Usage in codebase:**
- Supported endpoint type in HTTP server abstraction in [`readme.md`](../readme.md)

---

### Workflow Engine
**Process Orchestration**

System for managing and executing workflows based on a priority queue.

**Usage in codebase:**
- Feature listed in [`readme.md`](../readme.md)

---

## Gulp Tasks

### bump-choice
**Interactive Version Bump**

Prompts user to select version bump type (patch, minor, major).

**Usage in codebase:**
- [`gulpfile.js:23-36`](../gulpfile.js:23-36)

---

### bump-version
**Version Update**

Executes npm version command to update package.json version.

**Usage in codebase:**
- [`gulpfile.js:38-49`](../gulpfile.js:38-49)
- Command: `npm version ${global.bump || 'patch'} --no-git-tag-version`

---

### commit-changes
**Git Commit**

Stages and commits changes with message "Release. Bump version number".

**Usage in codebase:**
- [`gulpfile.js:51-54`](../gulpfile.js:51-54)

---

### create-tag
**Git Tag Creation**

Creates and pushes git tag for release version.

**Usage in codebase:**
- [`gulpfile.js:60-71`](../gulpfile.js:60-71)

---

### ensure-clean-working-directory
**Pre-release Check**

Verifies git working directory is clean before proceeding with release.

**Usage in codebase:**
- [`gulpfile.js:13-21`](../gulpfile.js:13-21)

---

### execute-node-tests
**Test Execution**

Runs npm test command.

**Usage in codebase:**
- [`gulpfile.js:73-81`](../gulpfile.js:73-81)

---

### lint
**Code Quality Check**

Runs JSHint on JavaScript files with ES9 support.

**Usage in codebase:**
- [`gulpfile.js:95-100`](../gulpfile.js:95-100)
- ESVersion: 9

---

### push-changes
**Git Push**

Pushes commits to origin/master.

**Usage in codebase:**
- [`gulpfile.js:56-58`](../gulpfile.js:56-58)

---

### release
**Release Workflow**

Complete release process including tests, version bump, commit, push, and tagging.

**Usage in codebase:**
- [`gulpfile.js:85-93`](../gulpfile.js:85-93)
- Series: ensure-clean-working-directory → execute-node-tests → bump-choice → bump-version → commit-changes → push-changes → create-tag

---

### test
**Test Runner**

Alias for execute-tests task.

**Usage in codebase:**
- [`gulpfile.js:102`](../gulpfile.js:102)

---

## Acronyms

| Acronym | Full Term | Description |
|---------|-----------|-------------|
| AWS | Amazon Web Services | Cloud computing platform |
| CI/CD | Continuous Integration/Continuous Deployment | Automated build and deployment pipeline |
| HTTP | Hypertext Transfer Protocol | Web communication protocol |
| MIT | Massachusetts Institute of Technology | Open source license type |
| NPM | Node Package Manager | JavaScript package manager |
| REST | Representational State Transfer | Web service architecture |
| S3 | Simple Storage Service | AWS object storage |
| SES | Simple Email Service | AWS email service |
| SNS | Simple Notification Service | AWS pub/sub messaging |
| SQS | Simple Queue Service | AWS message queue |

---

## Related Resources

### @barchart/common-js
**Companion Library**

General utilities suitable for both Node.js and browser environments.

**Reference:**
- GitHub: https://github.com/barchart/barchart-common-js
- Mentioned in [`readme.md`](../readme.md)

---

*Last Updated: 2026-01-13*