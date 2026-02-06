# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

- **Repository**: `junhyeokkang/codes`
- **Status**: Newly initialized — no established codebase yet
- **Primary Branch**: `main` (to be created with first commit)

## Project Structure

This repository is currently empty. Update this section as the project takes shape:

```
/
├── CLAUDE.md        # AI assistant guidance (this file)
└── (no other files yet)
```

## Development Conventions

### Git Workflow

- Use descriptive commit messages in imperative mood (e.g., "Add user authentication module")
- Keep commits atomic — one logical change per commit
- Create feature branches from `main` for new work
- Push with `git push -u origin <branch-name>`

### Code Style

Update this section once languages and frameworks are chosen. General principles:

- Follow the established style of surrounding code
- Prefer clarity over cleverness
- Keep functions small and focused
- Name variables and functions descriptively

### Testing

Update this section once a test framework is configured. General principles:

- Write tests for new functionality
- Run the full test suite before pushing
- Keep tests focused and independent

### Linting and Formatting

Update this section once linters/formatters are configured. Add commands here, e.g.:

```bash
# npm run lint
# npm run format
```

## Build and Run

Update this section once build tooling is set up. Add commands here, e.g.:

```bash
# npm install       # Install dependencies
# npm run build     # Build the project
# npm run dev       # Run in development mode
# npm test          # Run tests
```

## Key Architectural Decisions

Document important architectural decisions here as the project evolves.

## Common Tasks

### Adding a New Feature

1. Create a feature branch from `main`
2. Implement the feature with tests
3. Run linting and tests locally
4. Commit and push
5. Open a pull request

### Fixing a Bug

1. Write a failing test that reproduces the bug
2. Fix the bug
3. Verify the test passes
4. Commit and push

## Notes for AI Assistants

- Always read existing code before making modifications
- Do not over-engineer — make minimal changes to accomplish the task
- Preserve existing code style and conventions
- Run tests and linting after making changes
- Update this CLAUDE.md when project structure or workflows change significantly
