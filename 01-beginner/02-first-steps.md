# 02 — First Steps

## Starting Claude Code

There are two ways to interact with Claude Code:

### 1. Interactive (REPL) mode

```bash
claude
```

This opens an interactive session where you can type prompts and receive responses. Type `exit` or press `Ctrl+D` to quit.

### 2. Single-prompt mode

```bash
claude "Your prompt here"
```

---

## Exploring the Interface

Once inside an interactive session try these built-in commands:

| Command | Purpose |
|---------|---------|
| `/help` | Show all available slash commands |
| `/status` | Show current context and token usage |
| `/clear` | Clear conversation context |
| `/model` | Show or switch the active model |
| `exit` | Exit the session |

---

## Your First Tasks

Try these prompts to get comfortable with the tool:

1. **Explain a file:**
   ```
   Explain what this project does
   ```

2. **Generate a simple program:**
   ```
   Create a Python script that prints "Hello, Claude Code!"
   ```

3. **Ask for a code review:**
   ```
   Review the code in this file and suggest improvements
   ```

---

## Understanding the Context Window

Claude Code reads files from your current directory to build context. The more relevant files are in scope, the better its answers will be. You can tell Claude which files to focus on:

```
Focus only on src/app.js and explain the main function
```

---

## 📝 Notes

> Record your observations from your first session here.
