# 03 — Best Practices

A collection of principles and patterns for getting the most out of Claude Code safely, efficiently, and at scale.

---

## 1. Use a `CLAUDE.md` Project File

Place a `CLAUDE.md` file in the root of every project. Claude Code reads this file automatically at the start of every session and uses it as persistent project context.

**Example `CLAUDE.md`:**

```markdown
# Project: Acme API

## Tech Stack
- Node.js 20, Express 5, PostgreSQL 15
- Testing: Jest + Supertest
- Linting: ESLint (Airbnb config)

## Conventions
- All async functions must have try/catch error handling
- Use named exports only (no default exports)
- SQL queries live in src/db/queries/, never inline

## Frequent Commands
- `npm test` — run all tests
- `npm run lint` — lint the codebase
- `npm run db:migrate` — run pending migrations
```

---

## 2. Review, Don't Rubber-Stamp

Always read the code Claude produces before accepting it. Claude is highly capable but not infallible. Look for:
- Incorrect assumptions about the codebase
- Missing edge-case handling
- Security issues (hardcoded values, missing auth checks)
- Tests that don't actually assert anything meaningful

---

## 3. Keep Prompts Focused

One task per conversation turn. Avoid:

```
Fix the login bug, add dark mode, write documentation, and update the README
```

Prefer:

```
Fix the login bug in src/auth/login.js where the session is not persisted on page reload
```

---

## 4. Build a Team Prompt Library

Store proven prompts in `.claude/commands/` and commit them to source control. This gives every team member access to the same high-quality, battle-tested prompts.

---

## 5. Treat Claude Output as a Pull Request

Review Claude's changes the same way you would review a colleague's PR:
- Check logic and correctness
- Verify tests cover the change
- Ensure code style matches the project
- Test the change locally before merging

---

## 6. Security Principles

| Rule | Why |
|------|-----|
| Never paste production secrets into a prompt | Secrets could be logged or leaked |
| Do not give Claude write access to production databases | Risk of data loss |
| Review any generated scripts before executing | Claude can make mistakes |
| Use `--allowedTools` to restrict agentic permissions | Principle of least privilege |

---

## 7. Iterate and Improve Your Prompts

Keep a personal prompt journal. When a prompt produces a great result, save it. When it fails, note what went wrong and how you refined it. Your prompt quality will compound over time.

---

## 📝 Notes

> Add your own hard-won best practices here.
