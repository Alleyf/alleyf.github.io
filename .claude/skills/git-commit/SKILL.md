---
name: git-commit
description: Create conventional commit messages following best practices. Use when writing git commit messages to ensure they follow conventional commits specification with proper type, scope, and description.
version: 1.0.0
author: Claude Skills
---

# Git Commit with Conventional Commits

Create clear, meaningful commit messages following the Conventional Commits specification.

## When to Use

Activate this skill when:
- User asks to "commit" or "create a commit message"
- User wants to follow conventional commits
- Working with git commits in any project

## Conventional Commits Format

```
<type>(<scope>): <short summary>

<body - optional>

<footer - optional>
```

## Types

| Type | Use When |
|------|----------|
| `feat` | Adding new feature |
| `fix` | Bug fix |
| `docs` | Documentation changes only |
| `style` | Code style changes (formatting, semicolons, etc) |
| `refactor` | Code refactoring without changing behavior |
| `perf` | Performance improvements |
| `test` | Adding or updating tests |
| `chore` | Build process, dependencies, tooling |
| `ci` | CI/CD configuration changes |
| `build` | Build system changes |

## Workflow

### 1. Analyze Changes

```bash
git status
git diff --staged
git log --oneline -5  # Check recent commit style
```

### 2. Determine Commit Type

Analyze staged changes to determine:
- **Type**: What kind of change is this? (feat, fix, docs, etc.)
- **Scope**: What component/module is affected? (optional but recommended)
- **Subject**: What does this commit do? (imperative mood, max 50 chars)

### 3. Create Commit

```bash
git add <files>
git commit -m "$(cat <<'COMMIT_EOF'
type(scope): description

Body explaining what and why (not how).
Use multiple paragraphs if needed.

Closes #123
COMMIT_EOF
)"
```

## Examples

### Feature Commit
```
feat(auth): add OAuth2 login support

Implement Google and GitHub OAuth2 login flow.
Add secure token storage and refresh mechanism.
Include user profile sync on first login.

Closes #456
```

### Fix Commit
```
fix(api): resolve null pointer in user validation

Check for null email before validation to prevent
500 errors on incomplete registration forms.

Fixes #789
```

### Documentation Commit
```
docs(readme): update installation instructions

Add Node.js version requirement and troubleshooting
section for common installation issues.
```

### Refactor Commit
```
refactor(utils): extract validation logic to helpers

Move email and password validation from auth controller
to dedicated validation utilities for reusability.
```

## Best Practices

1. **Subject Line**
   - Use imperative mood ("Add feature" not "Added feature")
   - Max 50 characters
   - No period at end
   - Start with lowercase

2. **Body**
   - Explain WHAT and WHY, not HOW
   - Wrap at 72 characters
   - Use bullet points for multiple changes
   - Reference issues: `Closes #123`, `Fixes #456`

3. **Scope**
   - Use consistent scope names across commits
   - Examples: `auth`, `api`, `ui`, `docs`, `deps`

4. **Breaking Changes**
   - Add `!` after type/scope: `feat(api)!: remove deprecated endpoints`
   - Or use `BREAKING CHANGE:` footer

## Safety Rules

- Never commit secrets, .env files, or credentials
- Verify files staged before committing
- Use heredoc syntax for multi-line messages
- Follow project-specific commit conventions if they differ
