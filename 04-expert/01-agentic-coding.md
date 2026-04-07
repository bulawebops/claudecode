# 01 — Agentic Coding

Agentic coding means giving Claude Code a high-level goal and letting it plan and execute a multi-step solution — reading files, writing code, running commands, and iterating — with minimal hand-holding.

---

## What Makes a Task "Agentic"?

A task is agentic when:
- It spans multiple files and systems
- It requires planning before execution
- It involves feedback loops (run → observe → adjust)
- It can be decomposed into sub-tasks that Claude handles autonomously

---

## The Agentic Loop

```
Goal → Plan → Execute → Observe → Adjust → (repeat until done)
```

### Example: Implement a New Feature End-to-End

```
I need a rate-limiting middleware for the Express API in this repo.
Requirements:
- 100 requests per minute per IP
- Return 429 with a Retry-After header when exceeded
- Add integration tests
- Update the README with usage instructions

Plan the implementation first, then proceed step by step.
```

Claude will:
1. Identify relevant files
2. Propose a plan
3. Implement the middleware
4. Write tests
5. Update the README

---

## Guiding Agentic Tasks Effectively

### Give Claude Permission to Explore

```
Feel free to read any files in the project that are relevant to this task before you start.
```

### Set Clear Success Criteria

```
The task is complete when all existing tests pass and the new integration tests pass.
```

### Use Checkpoints

For long tasks, ask Claude to pause at key decision points:

```
After you have finished the planning step, stop and show me the plan before writing any code.
```

---

## Agentic Safety

- **Review all changes** before accepting them, especially deletions.
- **Use version control** — commit before starting a large agentic task so you can easily revert.
- **Set scope boundaries** — tell Claude explicitly what it should and should not modify.
- **Never give Claude access to production credentials** during agentic tasks.

---

## Practice Exercise

Pick a real open-source project and give Claude Code this agentic task:

```
Find all TODO comments in the codebase, pick the three simplest ones, implement fixes for each, and write a test for each fix.
```

Review every change before accepting it.

---

## 📝 Notes

> Document your most successful agentic tasks and what made them work well.
