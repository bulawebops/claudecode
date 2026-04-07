# 01 — Context Management

Claude Code has a finite context window. Managing what is in context is critical for getting accurate, relevant responses on larger projects.

---

## How Context Works

When you run `claude` inside a directory, it automatically reads:
- Files you explicitly reference in your prompt
- Files it judges to be relevant to your request
- Prior conversation turns in the current session

Each file and each message consumes tokens. When context fills up, older information is dropped, which can lead to inconsistent answers.

---

## Strategies for Effective Context Management

### 1. Be Explicit About Files

Instead of relying on auto-discovery, name the files you want Claude to focus on:

```
Looking at src/auth/login.js and src/auth/logout.js, refactor both to share a common token helper
```

### 2. Use `/clear` Between Unrelated Tasks

Starting a fresh conversation avoids leftover context from a previous task polluting the current one:

```
/clear
Now let's work on the payment module
```

### 3. Summarise Long Conversations

If a conversation is getting long, ask Claude to summarise:

```
Summarise all the changes we have made so far in a bullet list
```

Then start a new session with that summary as your opening context.

### 4. Exclude Irrelevant Files

Large auto-generated files (e.g. `package-lock.json`, `dist/`, `.env`) can fill context unnecessarily. Mention explicitly what to ignore:

```
Ignore node_modules, dist, and any lock files
```

---

## Token Budget Tips

| Action | Effect on Tokens |
|--------|-----------------|
| `/clear` | Resets to zero |
| Short, specific prompts | Low consumption |
| Pasting full file contents | High consumption |
| Referencing by filename | Low consumption |

---

## Practice Exercise

1. Open a project with 10+ files.
2. Ask a broad question and note how many files Claude reads.
3. Repeat the same question but explicitly limit it to two files.
4. Compare the quality and relevance of both answers.

---

## 📝 Notes

> Document your personal context management strategies here.
