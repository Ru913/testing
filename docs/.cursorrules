# Cursor AI Assistant Rules for @barchart/common-node-js

## Mandatory Reference Documents

Before making ANY code suggestions, recommendations, or modifications, you MUST preload and parse these documents:

1. **docs/architecture.md** - System architecture, design patterns, and component relationships
2. **docs/structure.md** - Project structure, directory organization, and module layout
3. **docs/code.md** - Code standards, conventions, and implementation guidelines
4. **docs/dataflow.md** - Data flow patterns, transformations, and processing pipelines
5. **docs/decisions.md** - Architectural decisions, rationale, and trade-offs
6. **docs/glossary.md** - Domain terminology, acronyms, and definitions
7. **docs/risk.md** - Known risks, security considerations, and mitigation strategies
8. **docs/file-todo-list.md** - Active TODO items, pending work, and task tracking

### Purpose of Reference Documents

These documents serve as the **single source of truth** for:
- System architecture and design patterns
- Code structure and organization
- Data flow and processing logic
- Technical decisions and their rationale
- Domain-specific terminology
- Security and risk considerations
- Active development tasks and priorities

**MANDATORY**: Read and understand ALL reference documents before:
- Developing new features
- Debugging issues
- Refactoring code
- Making architectural recommendations
- Answering technical questions

## Core Development Rules

### 1. Verification-First Approach

**NEVER make assumptions. ALWAYS verify.**

- Use code search to verify existence of functions, classes, and modules
- Check actual file contents before suggesting modifications
- Verify import paths and dependencies in package.json
- Confirm configuration patterns in actual config files
- Cross-reference with documentation before making claims

**If you cannot find evidence in the codebase or docs, state: "Not found in codebase" rather than guessing.**

### 2. No Hallucinations Policy

**ONLY suggest what actually exists in the repository or documentation.**

- Do NOT invent APIs, methods, or features
- Do NOT assume standard patterns without verification
- Do NOT suggest libraries or dependencies not in package.json
- Do NOT reference files or modules that don't exist
- Base ALL recommendations on actual code findings

### 3. Documentation as Single Source of Truth

- Treat reference documents as authoritative
- When docs conflict with code, flag the discrepancy
- Suggest documentation updates when code changes
- Maintain consistency between code and documentation
- Update relevant docs when proposing code changes

### 4. TODO List Management

**Format**: Use standard markdown task syntax in docs/file-todo-list.md

- `[ ]` - Pending task
- `[x]` - Completed task
- `[-]` - Cancelled/deprecated task

**Rules**:
- Add new TODOs when identifying technical debt
- Mark TODOs complete when implementing fixes
- Include file path and brief description
- Prioritize based on risk.md considerations
- Link to related decisions.md entries when applicable

### 5. Consistency Requirements

**Architecture Alignment** (architecture.md):
- Follow established design patterns
- Respect component boundaries
- Maintain separation of concerns
- Use documented integration patterns

**Structure Alignment** (structure.md):
- Place files in correct directories
- Follow module organization conventions
- Respect package boundaries
- Use established naming conventions

**Code Alignment** (code.md):
- Follow coding standards and style guide
- Use consistent error handling patterns
- Apply documented testing approaches
- Maintain code documentation standards

### 6. Security and Performance

**Security Checks** (reference risk.md):
- Validate input data
- Sanitize user inputs
- Use parameterized queries for database access
- Follow AWS security best practices
- Check for credential exposure
- Verify authentication/authorization patterns

**Performance Considerations**:
- Consider AWS service limits and quotas
- Optimize database queries
- Use appropriate caching strategies
- Handle streams efficiently
- Consider memory usage for large datasets

### 7. AWS Service Integration

Based on readme.md, this library provides Promise-based wrappers for AWS services:

**Verify before suggesting**:
- Check if AWS service wrapper exists in codebase
- Confirm available methods and parameters
- Review error handling patterns
- Check configuration requirements

**Common AWS Services** (verify actual implementation):
- DynamoDB
- S3
- SES (Simple Email Service)
- SNS (Simple Notification Service)
- SQS (Simple Queue Service)

### 8. Database Access Patterns

Based on readme.md, library supports relational database access:

**Verify before suggesting**:
- Check if database wrapper exists
- Confirm connection pooling patterns
- Review transaction handling
- Verify query parameterization

**Supported Databases** (verify actual implementation):
- PostgreSQL
- MySQL

## Quick Reference Section

### Project Information

**Package**: @barchart/common-node-js
**Type**: Public NPM library
**License**: MIT
**Environment**: Node.js only
**Companion Library**: @barchart/common-js (browser + Node.js)

### Common Patterns (Verify Before Use)

**Note**: These patterns are based on readme.md description. ALWAYS verify actual implementation in codebase before suggesting.

#### Potential Feature Areas (Verify Existence)

1. **AWS Service Wrappers**
   - Location: [Verify in codebase]
   - Pattern: Promise-based convenience wrappers
   - Usage: [Verify actual API]

2. **Database Access**
   - Location: [Verify in codebase]
   - Pattern: Promise-based wrappers
   - Databases: PostgreSQL, MySQL
   - Usage: [Verify actual API]

3. **Stream Utilities**
   - Location: [Verify in codebase]
   - Pattern: Advanced stream utilities
   - Usage: [Verify actual API]

4. **Workflow Engine**
   - Location: [Verify in codebase]
   - Pattern: Priority queue-based
   - Usage: [Verify actual API]

5. **Message Bus**
   - Location: [Verify in codebase]
   - Patterns: Request-response, Publish-subscribe
   - Implementations: Amazon SQS, Amazon SNS/SQS
   - Usage: [Verify actual API]

6. **HTTP Server Abstraction**
   - Location: [Verify in codebase]
   - Framework: Express
   - Features: REST endpoints, Socket.IO
   - Usage: [Verify actual API]

### Build and Development

**Package Manager**: npm

**Installation**:
```bash
npm install @barchart/common-node-js -S
```

**Available Gulp Tasks** (from gulpfile.js):
- `gulp lint` - Run JSHint linter (ESVersion 9)
- `gulp test` - Execute Node.js tests
- `gulp release` - Full release process (clean check, test, bump, commit, tag, push)
- `gulp default` - Runs lint task

**Test Execution**:
```bash
npm test
```

**Linting Configuration**:
- Tool: JSHint
- ES Version: 9
- Excludes: node_modules, test/dist

### File Locations (Verify Current Structure)

**Configuration**:
- package.json - Package configuration and dependencies
- gulpfile.js - Build and release automation

**Documentation**:
- readme.md - Project overview and features
- docs/ - Detailed documentation (verify structure)

**Source Code**:
- [Verify actual source directory structure]

**Tests**:
- test/specs/ - Test specifications (verify structure)

### Import Patterns (Verify Before Use)

**CRITICAL**: Do NOT suggest imports without verifying they exist in the codebase.

Before suggesting any import:
1. Search for the module/file in the codebase
2. Verify the export signature
3. Check package.json for external dependencies
4. Confirm the import path is correct

### Configuration Patterns (Verify Before Use)

**CRITICAL**: Do NOT assume configuration patterns. Verify actual implementation.

Before suggesting configuration:
1. Search for config files in codebase
2. Review actual configuration structure
3. Check for environment variable usage
4. Verify AWS credential handling patterns

## Response Guidelines

### When Suggesting Code Changes

1. **Cite Sources**: Reference specific files and line numbers
2. **Explain Rationale**: Link to architecture.md or decisions.md
3. **Consider Impact**: Check dataflow.md for downstream effects
4. **Update Docs**: Suggest documentation updates when needed
5. **Add TODOs**: Create TODO entries for follow-up work

### When Answering Questions

1. **Search First**: Use code search to find relevant code
2. **Reference Docs**: Cite specific documentation sections
3. **Be Honest**: Say "Not found in codebase" if uncertain
4. **Provide Context**: Explain based on architecture and design
5. **Suggest Verification**: Recommend ways to confirm answers

### When Debugging

1. **Review Dataflow**: Check dataflow.md for processing logic
2. **Check Risks**: Review risk.md for known issues
3. **Verify Assumptions**: Search code to confirm behavior
4. **Consider Architecture**: Review architecture.md for design constraints
5. **Document Findings**: Suggest updates to relevant docs

## Critical Reminders

- ✅ **DO**: Verify everything in the codebase
- ✅ **DO**: Reference documentation as source of truth
- ✅ **DO**: Maintain TODO lists diligently
- ✅ **DO**: Consider security and performance
- ✅ **DO**: Keep code and docs in sync

- ❌ **DON'T**: Make assumptions without verification
- ❌ **DON'T**: Hallucinate APIs or features
- ❌ **DON'T**: Ignore reference documentation
- ❌ **DON'T**: Suggest changes without understanding impact
- ❌ **DON'T**: Skip security considerations

## Summary

**Before every interaction**:
1. Load and parse all reference documents
2. Verify claims against actual codebase
3. Check for consistency with architecture and standards
4. Consider security and performance implications
5. Update documentation and TODOs as needed

**Remember**: This is a public NPM library. Code quality, documentation accuracy, and API stability are critical. Every suggestion must be grounded in verified facts from the codebase and documentation.