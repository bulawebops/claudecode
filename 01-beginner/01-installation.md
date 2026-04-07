# 01 — Installation & Setup

## Prerequisites

- Node.js 18 or newer (check with `node --version`)
- An Anthropic account (sign up at [console.anthropic.com](https://console.anthropic.com))
- Terminal / command-line access

---

## Installation

Install Claude Code globally via npm:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify the installation:

```bash
claude --version
```

---

## Authentication

Log in with your Anthropic account:

```bash
claude login
```

Follow the browser-based OAuth flow. Once complete, Claude Code stores credentials locally and you are ready to go.

---

## Quick Smoke Test

Navigate to any project directory and run:

```bash
claude "What files are in this directory?"
```

If Claude responds with a file listing, installation is successful. ✅

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `command not found: claude` | Ensure `npm bin -g` is on your `PATH` |
| Authentication fails | Try `claude logout` then `claude login` again |
| Node version too old | Use `nvm install --lts` to upgrade Node |

---

## 📝 Notes

> Use this space for your own installation notes and observations.
