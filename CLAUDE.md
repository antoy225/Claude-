# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working with this repository.

## Repository Overview

**Repository**: `antoy225/Claude-`
**Status**: Initial setup — no source code committed yet.

This repository is being established as a fresh project. As code is added, update this file to reflect the actual project structure, language, framework, and conventions.

---

## Repository State

This is a newly initialized git repository. At the time this file was created, the repository contains no source code, configuration files, or prior commits. Use this document as a living guide — update it as the project evolves.

---

## Git Workflow

### Branching Strategy

- All Claude-driven development must happen on branches named `claude/<task-id>`.
- Never push directly to `main` or `master` without explicit permission.
- Branch names follow the pattern: `claude/<description>-<session-id>`.

### Commit Practices

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add login endpoint", not "Added login").
- Each commit should represent a single logical change.
- Include a session URL in commit messages when working via Claude Code:
  ```
  https://claude.ai/code/session_<id>
  ```

### Push Instructions

```bash
git push -u origin <branch-name>
```

- Always use `-u` to set the upstream tracking branch.
- Retry on network failures with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Conventions (Defaults Until Project-Specific Rules Are Established)

### Code Style

- Prefer clarity over cleverness.
- Keep functions small and focused — single responsibility.
- Avoid over-engineering: do not add features, abstractions, or error handling beyond what is explicitly required.
- Do not add docstrings, comments, or type annotations to code you did not change.
- Delete unused code entirely rather than commenting it out.

### Security

- Never commit secrets, API keys, or credentials. Use environment variables.
- Validate all external inputs at system boundaries (user input, API responses).
- Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.).
- If a `.env` file is needed, add it to `.gitignore` before creating it.

### File Management

- Only create files that are strictly necessary for the task.
- Prefer editing existing files over creating new ones.
- Do not create documentation files (README, markdown) unless explicitly requested.

---

## Environment Setup

Since the project has no source code yet, there are no specific setup instructions. When the first language/framework is introduced, update this section with:

- Installation commands (e.g., `npm install`, `pip install -r requirements.txt`)
- Environment variable requirements
- Database or service dependencies
- How to run the development server

---

## Testing

No test framework is configured yet. When tests are added, document here:

- How to run tests (e.g., `npm test`, `pytest`, `go test ./...`)
- How to run a single test file or test case
- Coverage requirements or targets

---

## Linting and Formatting

No linter or formatter is configured yet. When one is added, document here:

- Linting commands (e.g., `eslint .`, `ruff check .`, `golangci-lint run`)
- Formatting commands (e.g., `prettier --write .`, `black .`, `gofmt`)
- Whether formatting is enforced in CI

---

## CI/CD

No CI/CD pipeline is configured yet. When one is added, document here:

- Pipeline configuration file location
- Required checks that must pass before merging
- Deployment process and environments

---

## Key Architectural Decisions

*(To be documented as the project takes shape.)*

When making significant architectural choices, record them here with context:

- What decision was made
- Why this approach was chosen
- What alternatives were considered

---

## Common Tasks

*(Update this section as the project grows.)*

| Task | Command |
|------|---------|
| *(none yet)* | *(none yet)* |

---

## Notes for AI Assistants

- **Always read files before modifying them.** Never propose changes to code you have not read.
- **Avoid backwards-compatibility hacks.** If something is unused, delete it.
- **Do not invent URLs or credentials.** Only use values provided by the user or found in the codebase.
- **Keep changes minimal and focused.** Solve the stated problem without refactoring surrounding code.
- **This file is a living document.** Update it whenever the project structure, tooling, or conventions change.
