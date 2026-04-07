# 02 — System Design with Claude

Claude Code is a powerful partner for system design — brainstorming architectures, stress-testing decisions, and producing design documents.

---

## Claude as a Design Reviewer

Share a design and ask for critique:

```
I am designing a notification service for a SaaS app. Here is my current architecture:
- A REST API that accepts notification requests
- A PostgreSQL queue table polled every 5 seconds
- Email sent via SendGrid, push via Firebase

Review this design and identify potential bottlenecks, failure modes, and improvements.
```

---

## Generating Architecture Diagrams (as Text)

Ask Claude to produce Mermaid diagrams you can render in GitHub or Notion:

```
Draw a sequence diagram in Mermaid syntax showing the flow for a user resetting their password in this system.
```

Example output:

```mermaid
sequenceDiagram
    actor User
    User->>API: POST /auth/reset-request
    API->>DB: Create reset token
    API->>EmailService: Send reset email
    EmailService-->>User: Email with link
    User->>API: POST /auth/reset-confirm (token + new password)
    API->>DB: Verify token, update password
    API-->>User: 200 OK
```

---

## RFC / Design Document Generation

```
Write a short RFC (Request for Comments) document for adding WebSocket support to this REST API.
Include: motivation, proposed solution, alternatives considered, and open questions.
```

---

## Technology Trade-off Analysis

```
Compare PostgreSQL vs MongoDB for storing user activity logs in a high-write (10,000 events/sec) scenario.
Consider: write performance, query flexibility, operational complexity, and cost.
Recommend one with justification.
```

---

## Practice Exercise

1. Pick a system you know well (or a side project).
2. Describe the architecture to Claude in 5–10 sentences.
3. Ask Claude to identify the top 3 risks and propose mitigations.
4. Ask it to produce a Mermaid sequence diagram of the most critical flow.

---

## 📝 Notes

> Save useful architecture discussions and decisions here.
