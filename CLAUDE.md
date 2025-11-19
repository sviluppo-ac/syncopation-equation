# CLAUDE.md - AI Assistant Guide for Syncopation Equation

**Last Updated:** 2025-11-19
**Repository:** syncopation-equation
**License:** GPL-3.0

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current State](#current-state)
3. [Git Workflow](#git-workflow)
4. [Development Guidelines](#development-guidelines)
5. [Code Conventions](#code-conventions)
6. [Testing Requirements](#testing-requirements)
7. [Documentation Standards](#documentation-standards)
8. [AI Assistant Best Practices](#ai-assistant-best-practices)

---

## Repository Overview

### Project Name
**Syncopation Equation**

### Current Status
This is a **newly initialized repository** in early development stage. The project structure and technology stack are not yet established.

### Repository Information
- **Remote URL:** `http://local_proxy@127.0.0.1:24295/git/sviluppo-ac/syncopation-equation`
- **License:** GNU General Public License v3.0 (GPL-3.0)
- **Initial Commit:** `8803355` by Kirsten <kruge@sviluppo.ac>
- **Date:** November 18, 2025

### Directory Structure

```
syncopation-equation/
├── .git/              # Version control metadata
├── LICENSE            # GPL-3.0 license file
└── CLAUDE.md          # This file - AI assistant guide
```

**Note:** As the project develops, this structure will expand. Update this section when major directory changes occur.

---

## Current State

### What Exists
- ✅ Git repository initialized
- ✅ GPL-3.0 license file
- ✅ AI assistant documentation (this file)

### What's Missing (To Be Added)
- ⏳ Project source code
- ⏳ README.md with project description
- ⏳ .gitignore file
- ⏳ Configuration files (package.json, requirements.txt, etc.)
- ⏳ Build/development scripts
- ⏳ Testing framework
- ⏳ CI/CD configuration
- ⏳ Contributing guidelines

---

## Git Workflow

### Branch Strategy

#### Main Branch
- **Branch Name:** Not yet established (typically `main` or `master`)
- **Protection:** Should be protected once established
- **Purpose:** Production-ready code

#### Feature Branches
All development work should be done on feature branches following this naming convention:

```
claude/claude-md-{session-id}
```

**Current Working Branch:**
```
claude/claude-md-mi5ntgbgg1g8yn05-01BjXv5DikaU18yJRcVERYSx
```

#### Important Branch Rules

1. **ALWAYS** develop on the designated Claude feature branch
2. **NEVER** push directly to main/master without explicit permission
3. **CREATE** the branch locally if it doesn't exist: `git checkout -b <branch-name>`
4. **PUSH** using: `git push -u origin <branch-name>`
5. Branch names **MUST** start with `claude/` and end with the matching session ID

### Commit Guidelines

#### Commit Message Format

Use clear, descriptive commit messages following this format:

```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples:**
```
feat: add user authentication system

fix: resolve memory leak in data processor

docs: update API documentation for v2.0

refactor: simplify database query logic
```

#### Commit Best Practices

1. **Atomic Commits:** Each commit should represent a single logical change
2. **Descriptive Messages:** Focus on "why" rather than just "what"
3. **Present Tense:** Use present tense ("add feature" not "added feature")
4. **No WIP Commits:** Avoid "work in progress" commits in final PR
5. **Verify Before Commit:** Always check `git status` and `git diff` before committing

### Push Strategy

#### Standard Push
```bash
git push -u origin <branch-name>
```

#### Network Retry Logic
If push fails due to network errors, retry up to 4 times with exponential backoff:
- 1st retry: wait 2 seconds
- 2nd retry: wait 4 seconds
- 3rd retry: wait 8 seconds
- 4th retry: wait 16 seconds

#### Critical Notes
- Branch must start with `claude/` and end with session ID
- Push failures with 403 error indicate incorrect branch naming
- Only retry on network errors, not authorization errors

### Pull Request Guidelines

When creating a pull request:

1. **Ensure Clean State:**
   ```bash
   git status
   git diff
   git log --oneline -10
   ```

2. **Review All Changes:**
   - Check all commits that will be included
   - Verify no unintended files are included
   - Ensure tests pass locally

3. **PR Title Format:**
   ```
   [Type] Brief description of changes
   ```

4. **PR Description Template:**
   ```markdown
   ## Summary
   - Brief bullet points of changes
   - What problem this solves
   - Key implementation details

   ## Test Plan
   - [ ] Manual testing performed
   - [ ] Unit tests added/updated
   - [ ] Integration tests pass
   - [ ] Documentation updated

   ## Related Issues
   Closes #<issue-number>
   ```

5. **Use gh CLI (if available):**
   ```bash
   gh pr create --title "feat: add new feature" --body "$(cat <<'EOF'
   ## Summary
   - Added feature X
   - Updated documentation

   ## Test plan
   - [x] Tested locally
   - [x] All tests pass
   EOF
   )"
   ```

---

## Development Guidelines

### Pre-Development Checklist

Before starting any development task:

1. ✅ Understand the requirement fully
2. ✅ Check existing code for similar implementations
3. ✅ Plan the approach (use TodoWrite for complex tasks)
4. ✅ Identify files that need changes
5. ✅ Consider backward compatibility
6. ✅ Think about testing requirements

### Development Process

1. **Exploration Phase:**
   - Use Task tool with `subagent_type=Explore` for codebase exploration
   - Search for existing patterns and conventions
   - Identify dependencies and related code

2. **Planning Phase:**
   - Use TodoWrite for multi-step tasks
   - Break down complex features into smaller tasks
   - Mark tasks as in_progress/completed in real-time

3. **Implementation Phase:**
   - Write clean, readable code
   - Add comments for complex logic
   - Follow existing code style
   - Consider edge cases

4. **Testing Phase:**
   - Write unit tests for new code
   - Run existing tests to ensure no regressions
   - Test edge cases and error conditions

5. **Documentation Phase:**
   - Update relevant documentation
   - Add code comments where necessary
   - Update this CLAUDE.md if workflows change

### Security Considerations

**CRITICAL:** Always check for security vulnerabilities:

- ❌ **Command Injection:** Never execute unsanitized user input
- ❌ **SQL Injection:** Use parameterized queries
- ❌ **XSS:** Sanitize all user-generated content
- ❌ **Path Traversal:** Validate file paths
- ❌ **Hardcoded Secrets:** Never commit API keys, passwords, or tokens
- ❌ **Insecure Dependencies:** Check for known vulnerabilities

**Files to Never Commit:**
- `.env` files
- `credentials.json`
- Private keys
- API tokens
- Database passwords

---

## Code Conventions

### General Principles

1. **Readability First:** Code should be self-documenting
2. **DRY Principle:** Don't Repeat Yourself
3. **KISS Principle:** Keep It Simple, Stupid
4. **YAGNI Principle:** You Aren't Gonna Need It
5. **Single Responsibility:** Each function/class should do one thing well

### Naming Conventions

**To be established based on chosen technology stack.**

Common conventions to consider:

**JavaScript/TypeScript:**
- Variables/Functions: `camelCase`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `kebab-case.js` or `PascalCase.tsx`

**Python:**
- Variables/Functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `snake_case.py`

**Rust:**
- Variables/Functions: `snake_case`
- Types/Traits: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `snake_case.rs`

### Code Style

- **Indentation:** Use consistent indentation (2 or 4 spaces, never tabs)
- **Line Length:** Maximum 100-120 characters
- **Comments:** Use comments to explain "why", not "what"
- **Imports:** Organize imports logically (standard library, third-party, local)

### File Organization

**To be established.** Suggested structure for future:

```
syncopation-equation/
├── src/              # Source code
├── tests/            # Test files
├── docs/             # Documentation
├── config/           # Configuration files
├── scripts/          # Build/utility scripts
├── .github/          # GitHub workflows
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── CLAUDE.md         # This file
└── LICENSE
```

---

## Testing Requirements

### Testing Philosophy

- **Write Tests First:** Consider TDD (Test-Driven Development)
- **Test Coverage:** Aim for >80% code coverage
- **Test Types:** Unit, integration, and end-to-end tests
- **Test Naming:** Descriptive names that explain what is being tested

### Testing Checklist

When implementing new features:

- [ ] Unit tests for individual functions/methods
- [ ] Integration tests for component interactions
- [ ] Edge case testing
- [ ] Error condition testing
- [ ] Performance testing (if applicable)
- [ ] All existing tests still pass

### Test Organization

**To be established based on testing framework.**

Common patterns:
- Test files should mirror source structure
- Use descriptive test names
- Group related tests
- Use setup/teardown appropriately

---

## Documentation Standards

### Code Documentation

1. **Function/Method Comments:**
   - Describe purpose and behavior
   - Document parameters and return values
   - Note side effects or exceptions
   - Include usage examples for complex functions

2. **Class/Module Comments:**
   - Describe overall purpose
   - Explain key concepts
   - Provide usage examples

3. **Inline Comments:**
   - Explain complex logic
   - Clarify non-obvious decisions
   - Reference tickets/issues if relevant

### README.md Requirements

**To be created.** Should include:

- Project description and purpose
- Installation instructions
- Quick start guide
- Usage examples
- Configuration options
- Contributing guidelines
- License information
- Contact/support information

### Updating Documentation

**IMPORTANT:** When making significant changes, update:

1. This CLAUDE.md file
2. README.md
3. Inline code comments
4. API documentation
5. CHANGELOG (if maintained)

---

## AI Assistant Best Practices

### Task Management

1. **Use TodoWrite Tool:**
   - For tasks with 3+ steps
   - For complex, non-trivial tasks
   - When user provides multiple tasks
   - Update in real-time (mark in_progress/completed immediately)

2. **Task Description Format:**
   - `content`: Imperative form ("Run tests")
   - `activeForm`: Present continuous ("Running tests")

3. **Task States:**
   - `pending`: Not yet started
   - `in_progress`: Currently working (only ONE at a time)
   - `completed`: Finished successfully

### Tool Usage Best Practices

1. **File Operations:**
   - ✅ Use Read tool for reading files
   - ✅ Use Edit tool for modifying files
   - ✅ Use Write tool for creating new files
   - ❌ Don't use `cat`, `sed`, `awk` via Bash

2. **Search Operations:**
   - ✅ Use Glob for finding files by pattern
   - ✅ Use Grep for searching file contents
   - ✅ Use Task with Explore agent for complex searches
   - ❌ Don't use `find` or `grep` via Bash

3. **Parallel Operations:**
   - Run independent operations in parallel
   - Use multiple tool calls in single message
   - Don't parallelize dependent operations

### Communication Guidelines

1. **Be Concise:** Short, clear responses
2. **No Emojis:** Unless explicitly requested
3. **Use Markdown:** For formatting output
4. **File References:** Use `file:line` format (e.g., `src/main.js:42`)
5. **No Echo:** Don't use bash echo to communicate - output text directly

### Security Protocol

1. **Never Skip Hooks:** Don't use `--no-verify` without permission
2. **No Force Push:** Especially to main/master branches
3. **Check Authorship:** Before amending commits
4. **No Secrets:** Never commit credentials
5. **Validate Input:** Always sanitize user input

### Error Handling

When encountering errors:

1. **Analyze First:** Understand the root cause
2. **Check Logs:** Review error messages carefully
3. **Research:** Search codebase for similar patterns
4. **Ask if Stuck:** Don't guess - ask for clarification
5. **Document:** If you fix it, explain what was wrong

### Pre-Commit Checklist

Before creating commits:

- [ ] Run `git status` to see changes
- [ ] Run `git diff` to review changes
- [ ] Check for security vulnerabilities
- [ ] Verify no secrets are being committed
- [ ] Ensure tests pass (if tests exist)
- [ ] Review commit message for clarity
- [ ] Use heredoc format for multi-line messages

---

## Project-Specific Notes

### Technology Stack
**To be determined** - Will be updated when project stack is chosen.

### Architecture Decisions
**To be documented** - Record significant architectural decisions here.

### Known Issues
**None yet** - Document known issues and workarounds.

### Future Considerations

When this project grows, consider adding:

1. **CI/CD Pipeline:** Automated testing and deployment
2. **Code Quality Tools:** Linters, formatters, static analysis
3. **Dependency Management:** Keep dependencies updated
4. **Performance Monitoring:** Track application performance
5. **Error Tracking:** Centralized error logging
6. **Documentation Site:** For larger projects
7. **Changelog:** Track version changes
8. **Release Process:** Standardized release workflow

---

## Maintenance Notes

### Updating This Document

This CLAUDE.md should be updated when:

- Project structure changes significantly
- New conventions are established
- Workflows are modified
- New technologies are adopted
- Best practices evolve

### Version History

- **2025-11-19:** Initial creation - repository in early stage

---

## Quick Reference

### Common Commands

```bash
# Check current status
git status

# View changes
git diff

# Stage changes
git add <file>

# Commit with message
git commit -m "$(cat <<'EOF'
feat: add new feature

Detailed description here.
EOF
)"

# Push to feature branch
git push -u origin claude/claude-md-mi5ntgbgg1g8yn05-01BjXv5DikaU18yJRcVERYSx

# View recent commits
git log --oneline -10

# View commit history
git log --graph --oneline --all
```

### File References in Comments

When referencing code locations:
```
The function is defined in src/utils/helper.js:42
```

### Getting Help

- Review this document first
- Check existing code for patterns
- Search issues/PRs for similar work
- Ask for clarification when uncertain

---

## License Compliance

This project is licensed under **GPL-3.0**. Any code contributions must:

- Be compatible with GPL-3.0 license
- Include appropriate copyright notices
- Maintain GPL-3.0 license headers where required
- Not include code from incompatible licenses

---

**End of CLAUDE.md**

*This is a living document. Keep it updated as the project evolves.*
