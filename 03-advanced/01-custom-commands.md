# 01 — Custom Commands

Claude Code supports custom slash commands that let you save and reuse complex prompt templates as single short commands.

---

## What Are Custom Commands?

Custom commands are Markdown files stored in `.claude/commands/` at the project root (or `~/.claude/commands/` for global commands). Each file becomes a `/command-name` you can invoke in any Claude Code session.

---

## Creating a Custom Command

### Project-level command

```bash
mkdir -p .claude/commands
```

Create `.claude/commands/review.md`:

```markdown
Review the code changes in the current session.
Check for:
- Logic errors or edge cases not handled
- Missing error handling
- Security vulnerabilities (SQL injection, XSS, etc.)
- Performance issues
- Missing or outdated tests

Provide a summary with a severity rating (critical / warning / info) for each issue found.
```

Now in any Claude Code session you can run:

```
/review
```

### Global command (available in all projects)

```bash
mkdir -p ~/.claude/commands
# create your file in ~/.claude/commands/
```

---

## Parameterised Commands

You can reference `$ARGUMENTS` inside a command file to accept dynamic input:

`.claude/commands/explain.md`:

```markdown
Explain $ARGUMENTS in simple terms suitable for a junior developer.
Include a short code example.
```

Usage:

```
/explain async/await in JavaScript
```

---

## Useful Command Ideas

| Command | Purpose |
|---------|---------|
| `/review` | Code review checklist |
| `/test` | Generate unit tests for the current file |
| `/docs` | Generate JSDoc / docstring comments |
| `/changelog` | Draft a changelog entry for recent changes |
| `/security` | Focused security audit |
| `/refactor` | Apply clean-code principles to selected code |

---

## Practice Exercise

1. Create a `/test` command that generates pytest tests for any Python function.
2. Create a `/docs` command that adds NumPy-style docstrings to Python functions.
3. Use both commands on a real file and compare the output to manually written tests/docs.

---

## 📝 Notes

> List the custom commands you have built and what each one does.
