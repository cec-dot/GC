# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is currently in its initial state. As code and structure are added, this file should be updated to reflect the actual codebase.

## General Conventions

### Git Workflow

- Work on feature branches; never commit directly to `main` or `master`
- Use clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication", not "Added user auth")
- Keep commits focused and atomic — one logical change per commit
- Push branches and open pull requests for review before merging

### Branch Naming

- Features: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- Chores/tooling: `chore/<short-description>`

### Commit Messages

Follow this format:
```
<type>: <short summary>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`

## Development Workflow

As the project grows, document here:

- How to install dependencies
- How to run the development server or main process
- How to run tests
- How to build for production
- How to lint/format code

## Code Conventions

As conventions are established, document here:

- Language and runtime versions
- Code style and formatting rules (link to config files)
- Naming conventions for files, variables, functions, classes
- Directory structure and where things belong
- How to add new features (which directories, file patterns to follow)

## Testing

As a test suite is established, document here:

- How to run all tests
- How to run a single test file
- Where tests live relative to source files
- Conventions for test naming and structure
- What test coverage is expected

## Key Files and Directories

Update this section as the project structure takes shape:

| Path | Purpose |
|------|---------|
| *(none yet)* | *(to be filled in)* |

## AI Assistant Instructions

When working in this repository:

1. **Read before editing** — always read a file before modifying it
2. **Stay focused** — only make changes directly related to the task at hand; avoid opportunistic refactoring
3. **Preserve style** — match the existing code style, formatting, and conventions
4. **Test your changes** — run tests and linting after making changes if a test suite exists
5. **Update this file** — if you add significant structure, tooling, or conventions, update CLAUDE.md accordingly
6. **Ask before destructive actions** — confirm before deleting files, force-pushing, or other hard-to-reverse operations
7. **Commit and push** — when asked to implement something, commit with a clear message and push to the appropriate branch
