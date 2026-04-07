# 03 — CI/CD Integration

Integrating Claude Code into your CI/CD pipeline turns it into an always-on code quality and documentation assistant.

---

## Use Cases in CI/CD

| Use Case | Trigger | Output |
|----------|---------|--------|
| Automated PR review | Pull request opened | Review comment on the PR |
| Release notes generation | Tag pushed | Draft GitHub Release |
| Security audit | Push to main | Issue or annotation |
| Documentation refresh | Merge to main | Updated docs commit |

---

## GitHub Actions Example — PR Review Bot

Create `.github/workflows/claude-review.yml`:

```yaml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate diff
        id: diff
        run: |
          echo "DIFF<<EOF" >> $GITHUB_OUTPUT
          git diff origin/${{ github.base_ref }}...HEAD >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Run Claude review
        id: review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          REVIEW=$(claude --print "Review this pull request diff and provide concise feedback grouped by severity (critical, warning, info):

          ${{ steps.diff.outputs.DIFF }}")
          echo "REVIEW<<EOF" >> $GITHUB_OUTPUT
          echo "$REVIEW" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Post review comment
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## 🤖 Claude Code Review\n\n${{ steps.review.outputs.REVIEW }}`
            })
```

---

## Storing the API Key Securely

1. Go to **Settings → Secrets and variables → Actions** in your GitHub repo.
2. Add a secret named `ANTHROPIC_API_KEY`.
3. Reference it in workflows as `${{ secrets.ANTHROPIC_API_KEY }}`.

**Never hardcode API keys in workflow files or scripts.**

---

## Practice Exercise

1. Fork a small project and add the PR review workflow above.
2. Open a pull request with an intentional bug.
3. Verify that Claude's review comment appears automatically on the PR.

---

## 📝 Notes

> Record the CI/CD integrations you have set up and any configuration tips.
