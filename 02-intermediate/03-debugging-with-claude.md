# 03 — Debugging with Claude

Claude Code is an exceptionally effective debugging partner. This module shows you how to share errors, stack traces, and unexpected behaviour to get actionable fixes quickly.

---

## Sharing an Error

The most effective way to debug is to paste the exact error message and ask Claude to diagnose it:

```
I'm getting this error when I run `npm test`:

TypeError: Cannot read properties of undefined (reading 'map')
    at renderItems (src/components/List.jsx:12:18)
    at List (src/components/List.jsx:5:10)

Here is the component:
[paste file content or ask Claude to read it]

What is causing this and how do I fix it?
```

---

## Debugging Workflow

### 1. Reproduce First

Before involving Claude, make sure you can reliably reproduce the bug. Note:
- Exact steps to reproduce
- Expected vs actual behaviour
- Environment (OS, Node version, browser, etc.)

### 2. Share Context

```
The bug is in src/services/payment.js. When the user has no saved cards, the checkout function crashes.
The error is: [paste error]
Read the file and suggest a fix.
```

### 3. Understand the Fix

Always ask Claude to explain its fix:

```
Explain why that change fixes the bug
```

### 4. Prevent Recurrence

```
How would I write a test that would have caught this bug?
```

---

## Interpreting Stack Traces

Ask Claude to translate cryptic stack traces into plain English:

```
Explain this stack trace in simple terms and identify the most likely root cause:
[paste stack trace]
```

---

## Common Debugging Scenarios

| Scenario | Prompt Pattern |
|----------|---------------|
| Null/undefined error | `Why might X be undefined here and how do I guard against it?` |
| Async/race condition | `This function behaves inconsistently. Could there be a race condition?` |
| Wrong output | `This function returns [actual] but I expect [expected]. Walk through the logic.` |
| Performance issue | `This query is slow. Analyse it and suggest optimisations.` |

---

## Practice Exercise

1. Introduce a deliberate bug into a function (e.g. off-by-one error).
2. Run the code to generate an error or wrong output.
3. Share the error with Claude and follow the debugging workflow above.
4. Ask Claude to write a regression test for the bug.

---

## 📝 Notes

> Keep a log of interesting bugs and how Claude helped solve them.
