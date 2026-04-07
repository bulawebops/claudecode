# 03 — Basic Prompts

Writing clear, specific prompts is the single most important skill for getting great results from Claude Code.

---

## Anatomy of a Good Prompt

```
[Action] + [Target] + [Constraints/Context]
```

**Examples:**
- ✅ `Create a JavaScript function that validates an email address and returns true or false`
- ❌ `write email validation`

---

## Common Prompt Patterns

### Code Generation

```
Create a [language] [type of code] that [does X] using [library/approach]
```

Example:
```
Create a Python function that reads a CSV file and returns the rows as a list of dictionaries
```

### Code Explanation

```
Explain what this [function/file/snippet] does, line by line
```

### Refactoring

```
Refactor this function to be more readable and add JSDoc comments
```

### Bug Fixing

```
This function throws a TypeError when the input is null. Fix it and add input validation.
```

### Testing

```
Write unit tests for the calculate_discount function using pytest
```

---

## Tips for Beginners

1. **Be specific** — Vague prompts produce vague results.
2. **Provide context** — Tell Claude the language, framework, and any constraints.
3. **Iterate** — If the first result isn't right, refine your prompt: `That's close, but please also handle the case where the list is empty`.
4. **Ask for explanations** — Add `and explain your reasoning` to any prompt.

---

## Practice Exercises

1. Generate a function that reverses a string in the language of your choice.
2. Ask Claude to add error handling to that function.
3. Ask Claude to write a unit test for it.
4. Ask Claude to refactor the function and tests into a single file with clear comments.

---

## 📝 Notes

> Write down your favourite prompt patterns as you discover them.
