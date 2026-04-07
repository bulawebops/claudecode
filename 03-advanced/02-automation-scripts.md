# 02 — Automation Scripts

Claude Code can be driven non-interactively from shell scripts using the `--print` flag and pipe-friendly output. This unlocks powerful automation possibilities.

---

## Non-Interactive Mode

Use the `-p` / `--print` flag to run a single prompt and print the result to stdout:

```bash
claude --print "Summarise the changes in the last git commit"
```

Combined with `--output-format json` for machine-readable output:

```bash
claude --print --output-format json "List all TODO comments in the codebase as a JSON array"
```

---

## Practical Automation Scripts

### Auto-generate a PR Description

```bash
#!/usr/bin/env bash
# gen-pr-description.sh
# Usage: ./gen-pr-description.sh <base-branch>

BASE=${1:-main}
DIFF=$(git diff "$BASE"...HEAD)

claude --print "You are a helpful assistant. Write a concise GitHub pull request description for the following diff. Include a summary, motivation, and a bullet list of changes.

$DIFF"
```

### Generate Release Notes

```bash
#!/usr/bin/env bash
# release-notes.sh
# Usage: ./release-notes.sh v1.2.0 v1.3.0

FROM=$1
TO=$2
LOG=$(git log --oneline "$FROM..$TO")

claude --print "Convert these git commit messages into user-friendly release notes grouped by feature, fix, and chore:

$LOG"
```

### Batch Code Review

```bash
#!/usr/bin/env bash
# review-changed-files.sh

FILES=$(git diff --name-only HEAD~1)

for FILE in $FILES; do
  echo "=== Reviewing $FILE ==="
  claude --print "Review $FILE for bugs, security issues, and style problems. Be concise."
done
```

---

## Tips for Scripting

- Always quote your prompts in double-quotes and escape `$` signs that are not variables with `\$`.
- Use `--output-format json` when you need to parse Claude's output programmatically.
- Combine with `jq` for JSON processing: `claude --print --output-format json "..." | jq '.result'`
- Set a timeout for long-running scripts: `timeout 60 claude --print "..."`

---

## Practice Exercise

1. Write a script that takes a filename as an argument and prints a one-paragraph summary of what the file does.
2. Extend it to loop over all `.js` files in `src/` and write summaries to a `SUMMARY.md` file.

---

## 📝 Notes

> Document the automation scripts you have built.
