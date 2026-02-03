# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

**Repository**: test
**Status**: Newly initialized (empty repository)
**Last Updated**: 2026-02-03

This is a fresh Git repository awaiting project initialization. As the project develops, this document should be updated to reflect the codebase structure, conventions, and workflows.

---

## Project Structure

```
/home/user/test/
├── CLAUDE.md          # This file - AI assistant guidelines
└── (awaiting project files)
```

*Update this section as the project structure evolves.*

---

## Development Workflow

### Getting Started

1. Clone the repository
2. Install dependencies (once defined)
3. Follow the conventions outlined below

### Branch Naming Conventions

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Claude AI branches: `claude/<task-description>-<session-id>`

### Commit Message Guidelines

- Use clear, descriptive commit messages
- Start with a verb in imperative mood (e.g., "Add", "Fix", "Update", "Remove")
- Keep the first line under 72 characters
- Add detailed description in the body if needed

Example:
```
Add user authentication module

- Implement JWT-based authentication
- Add login/logout endpoints
- Include password hashing with bcrypt
```

---

## Key Conventions

### Code Style

*Define project-specific code style guidelines here once the tech stack is chosen.*

### File Organization

*Document file organization patterns once the project structure is established.*

### Testing

*Document testing conventions and commands once the test framework is set up.*

---

## Common Commands

*Add frequently used commands here as the project develops:*

```bash
# Example commands (update based on actual project)
# npm install          # Install dependencies
# npm run build        # Build the project
# npm test             # Run tests
# npm run lint         # Run linter
```

---

## Architecture Notes

*Document architectural decisions and patterns here as the project evolves.*

---

## Important Files

*List critical files and their purposes here:*

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines (this file) |
| *Add more as project develops* | |

---

## AI Assistant Guidelines

### When Working on This Repository

1. **Read before modifying**: Always read files before making changes
2. **Keep it simple**: Avoid over-engineering; make only necessary changes
3. **Follow existing patterns**: Match the code style and conventions already in use
4. **Test your changes**: Run tests if available before committing
5. **Document as you go**: Update this file when adding significant features or changing conventions

### Things to Avoid

- Don't add unnecessary dependencies
- Don't create documentation files unless explicitly requested
- Don't refactor code beyond what's needed for the task
- Don't introduce security vulnerabilities (validate inputs, sanitize outputs, etc.)
- Don't commit sensitive information (API keys, passwords, credentials)

### Git Operations

- Always work on the designated branch
- Create clear, atomic commits
- Push changes when work is complete
- Never force push to shared branches without explicit permission

---

## Troubleshooting

*Add common issues and solutions here as they arise.*

---

## Dependencies

*List project dependencies and their purposes once defined.*

---

## Environment Setup

*Document environment variables and configuration requirements here.*

---

## Notes for Future Updates

When updating this CLAUDE.md, include:

1. **Tech stack details**: Languages, frameworks, libraries
2. **Build system**: How to build and deploy
3. **Testing**: Test commands and coverage requirements
4. **CI/CD**: Pipeline configuration and deployment process
5. **API documentation**: If applicable, document endpoints
6. **Database**: Schema and migration procedures if applicable
