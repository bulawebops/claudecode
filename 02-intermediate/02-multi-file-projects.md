# 02 — Multi-File Projects

Claude Code shines when working across an entire codebase. This module covers workflows for features that span multiple files.

---

## Starting a Multi-File Session

Always start from the project root so Claude can discover the full structure:

```bash
cd my-project
claude
```

Open with an orientation prompt:

```
Give me a brief overview of this project's architecture based on the file structure
```

---

## Feature Implementation Workflow

### Step 1 — Plan First

```
I need to add user profile picture upload. Outline the files that will need to change and what each change should be, without writing any code yet.
```

Review the plan before proceeding.

### Step 2 — Implement File by File

```
Now implement the backend changes in src/routes/users.js
```

Review, then continue:

```
Now update the frontend component in src/components/Profile.jsx to call the new endpoint
```

### Step 3 — Update Tests

```
Update the test file src/__tests__/users.test.js to cover the new upload endpoint
```

### Step 4 — Review the Diff

```
Summarise all the changes made across all files in this session
```

---

## Handling Large Codebases

For very large projects, Claude Code may not read every file automatically. Guide it explicitly:

```
The relevant files for this task are:
- src/models/User.js       (data model)
- src/services/auth.js     (business logic)
- src/routes/auth.js       (HTTP layer)

Focus only on these three files.
```

---

## Practice Exercise

Choose a small project (or create one) and:

1. Add a new CRUD endpoint for a new resource using the step-by-step workflow above.
2. Have Claude update both implementation files and tests in a single session.
3. Run the tests to verify everything passes.

---

## 📝 Notes

> Log your multi-file workflows and what worked well.
