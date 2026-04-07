# Claude Code Cheat Sheet

A quick reference for the most commonly used commands, flags, and prompt patterns.

---

## CLI Commands

| Command | Description |
|---------|-------------|
| `claude` | Start an interactive session |
| `claude "prompt"` | Run a single prompt and exit |
| `claude --print "prompt"` | Print response to stdout (for scripting) |
| `claude --model <model>` | Use a specific Claude model |
| `claude --output-format json` | Return JSON-structured output |
| `claude login` | Authenticate with Anthropic |
| `claude logout` | Remove stored credentials |
| `claude --version` | Show installed version |

---

## Slash Commands (in-session)

| Command | Description |
|---------|-------------|
| `/help` | List all slash commands |
| `/clear` | Clear conversation context |
| `/status` | Show context and token usage |
| `/model` | Show or switch the active model |
| `/add <file>` | Add a file to context |
| `/review` | Run custom review command (if set up) |

---

## Essential Prompt Patterns

### Generate code
```
Create a [language] [function/class/module] that [does X]
```

### Explain code
```
Explain what [file/function] does in plain English
```

### Fix a bug
```
This function throws [error] when [condition]. Fix it and add a test.
```

### Refactor
```
Refactor [file/function] to [goal, e.g. improve readability / reduce duplication]
```

### Write tests
```
Write [framework] unit tests for [function/module] covering happy path and edge cases
```

### Code review
```
Review [file] for bugs, security issues, and style problems
```

### Generate docs
```
Add [JSDoc / NumPy / Google-style] docstrings to all functions in [file]
```

---

## Project Setup

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project context loaded automatically each session |
| `.claude/commands/*.md` | Custom slash commands |
| `~/.claude/commands/*.md` | Global custom slash commands |

---

## Keyboard Shortcuts (Interactive Mode)

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current generation |
| `Ctrl+D` | Exit session |
| `↑` / `↓` | Navigate prompt history |
