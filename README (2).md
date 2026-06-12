# AI Email Assistant — n8n Workflow

An intelligent email automation system built with n8n that reads incoming Gmail messages, uses Claude AI to summarize and draft replies, then routes them through a human-approval gate on Slack before sending.

---

## What it does

1. **Monitors Gmail** — polls your inbox every minute for new emails
2. **AI classification** — Claude Haiku reads each email and decides whether a reply is needed
3. **Draft generation** — if a reply is needed, Claude drafts a polite, context-aware response
4. **Creates a Gmail draft** — saves the reply in the same thread, ready to send
5. **Slack approval** — sends you the email summary + suggested reply in Slack and waits for your decision
6. **Auto-sends on approval** — if you approve, the draft is sent via the Gmail API; if rejected, it's discarded

---

## Workflow diagram

```
Gmail Trigger
     │
     ▼
Claude Haiku (summarize + classify)
     │
     ▼
JS Code Node (parse JSON output)
     │
     ▼
If: reply_needed == "Yes"?
  ├── No  →  No-op (skip)
  └── Yes →  Create Gmail Draft
                   │
                   ▼
            Slack: Send summary + wait for approval
                   │
                   ▼
            If: approved == true?
              ├── No  →  No-op (discard)
              └── Yes →  Get Draft → HTTP Request → Send email
```

---

## Tech stack

| Tool | Role |
|---|---|
| n8n | Workflow orchestration |
| Claude Haiku (Anthropic) | Email classification + reply drafting |
| Gmail API (OAuth2) | Trigger, draft creation, sending |
| Slack API | Human-in-the-loop approval |
| JavaScript (n8n Code node) | JSON parsing + error handling |

---

## AI prompt design

The Claude node receives the email body and responds with a strict JSON object:

```json
{
  "summary": "One sentence summary of the email",
  "reply_needed": "Yes or No",
  "suggested_reply": "Plain text reply, or empty string"
}
```

The prompt enforces:
- Raw JSON only — no markdown fences, no HTML tags
- Plain text replies suitable for direct sending
- A clear yes/no decision to drive the downstream If node

---

## Setup

### Prerequisites
- Self-hosted or cloud n8n instance
- Anthropic API key
- Gmail account with OAuth2 credentials configured in n8n
- Slack workspace with a bot token

### Steps

1. Import `AI_Email_Assistant.json` into your n8n instance via **Workflows → Import from file**
2. Add your credentials:
   - **Anthropic** — add your API key under Credentials
   - **Gmail OAuth2** — connect your Gmail account
   - **Slack** — connect your Slack bot
3. In the Slack node, update the `user` field to your own Slack user ID
4. Activate the workflow

---

## Project structure

```
├── AI_Email_Assistant.json   # n8n workflow export (import this)
└── README.md
```

---

## Key implementation details

**Error handling** — the JS Code node wraps `JSON.parse()` in a try/catch. If Claude returns malformed output, the workflow defaults to `reply_needed: "No"` instead of crashing.

**Thread continuity** — draft creation passes the original `threadId` so replies stay in the correct Gmail conversation.

**Human-in-the-loop** — no email is ever sent without explicit Slack approval. The `Send message and wait for response` node pauses execution until a response is received.

**Draft buffer** — the workflow creates a Gmail draft first, then seeks approval. This means the draft exists in Gmail even if Slack approval is delayed or the workflow restarts.

---

## Possible extensions

- Add a `category` field to the AI output (Sales / Support / Spam / Personal) and auto-apply Gmail labels
- Filter to unread emails only using `"q": "is:unread"` in the Gmail Trigger
- Add a `tone` field (formal / casual / urgent) visible in the Slack notification
- Log all processed emails to a Google Sheet or Airtable for audit tracking

---

## Author

**Usman Khan** — AI Automation Engineer  
CS Student @ FAST University Lahore  
[GitHub](https://github.com/uk244577-jpg)
