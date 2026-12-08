# Invoice Email Processing (n8n)

An n8n workflow that watches an inbox for invoice emails, reads the attached invoice with AI, logs the amount and date to Google Sheets, and notifies the finance team.

## How it works

```
Invoice Email Trigger (IMAP)
  → Filter Invoice Emails
  → Has Attachment?
      ├─ Yes  → Extract Attachment → AI Read Invoice → Parse Invoice Data
      │         → Log to Google Sheets → Notify Finance Team (Slack)
      └─ No   → Classify Email (AI) → Route No-Attachment Result
                → Log for Manual Review → Alert Manual Review (Slack)
```

1. **Invoice Email Trigger** — polls the mailbox every minute with attachments downloaded
2. **Filter Invoice Emails** — keeps only invoice-like emails (attachment names or body keywords)
3. **Has Attachment?** — splits the flow
4. **With attachment** — extracts the file, sends it to OpenAI `gpt-4o` (vision), and parses vendor, invoice number, dates, currency, subtotal, tax, total, and line items
5. **Google Sheets** — appends a row with all extracted fields
6. **Slack** — posts a formatted invoice summary to the finance channel
7. **Without attachment** — AI classifies whether it looks like an invoice; if confidence ≥ 0.7 it is logged as `needs_manual_review` and the team is alerted

## Import

1. Open n8n → **Workflows → Import from File**
2. Select `workflow.json`
3. Create **IMAP** and **Google Sheets OAuth2** credentials and attach them to the nodes
4. Set environment variables (below)
5. Activate the workflow

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | OpenAI API key (`gpt-4o` for documents, `gpt-4o-mini` for classification) |
| `GOOGLE_SHEET_ID` | Yes | Google Sheet document ID |
| `GOOGLE_SHEET_NAME` | No | Sheet tab name (default `Invoices`) |
| `SLACK_BOT_TOKEN` | Yes | Slack bot token with `chat:write` scope |
| `SLACK_FINANCE_CHANNEL` | No | Slack channel ID (default `#finance`) |

## Credentials

| Node | Credential type |
|---|---|
| Invoice Email Trigger | IMAP (host, port, user, password / app password) |
| Log to Google Sheets | Google Sheets OAuth2 |
| Log for Manual Review | Google Sheets OAuth2 |

## Sheet columns

`Processed At | Vendor | Invoice # | Invoice Date | Due Date | Currency | Subtotal | Tax | Total Amount | Email From | Email Subject | Attachment | Status | Notes`

## Tech stack

- n8n (workflow engine)
- IMAP email trigger
- OpenAI Chat Completions (vision + JSON mode)
- Google Sheets API
- Slack Web API

## License

MIT
