# Smart Lead Management System (n8n Automation)

An end-to-end lead intake automation built in **n8n** that captures form
submissions, deduplicates leads against a live Google Sheet, generates
sequential Lead IDs, sends personalized confirmation emails, and notifies
the team on Discord — all without a single manual step.

## What it does

1. **Captures leads** — A webhook receives submissions from a Google Form
   (name, email, company, budget, timeline, services interested in, etc.).
2. **Deduplicates automatically** — Looks up the submitted email against
   the existing lead database (Google Sheets) to check if this is a
   returning contact or a brand-new lead.
3. **Routes intelligently**:
   - **Existing lead** → updates their record in place with the latest
     inquiry details, sends a "thanks for the update" email, and pings
     the team on Discord.
   - **New lead** → generates the next sequential Lead ID (`LD-001`,
     `LD-002`, ...), appends a new row, sends a welcome email, and posts
     a "new lead created" notification to Discord.
4. **Keeps a single source of truth** — every lead lives in one Google
   Sheet, always up to date, with no duplicate entries.

## Tech stack

- **n8n** — workflow orchestration
- **Google Sheets API** — lead database (read/update/append)
- **Gmail API** — automated, templated confirmation emails
- **Discord Webhooks** — real-time team notifications
- **JavaScript (Code node)** — custom Lead ID generation logic

## Architecture

```
Webhook (Google Form submission)
        │
        ▼
Get row(s) in sheet  ──▶  filtered lookup by Business Email
        │
        ▼
       If (lead found?)
     ┌──────┴──────┐
   Yes             No
    │               │
    ▼               ▼
Update row      Get all rows (compute next Lead ID)
    │               │
    ▼               ▼
Send "updated"   Code node → generate LD-XXX
   email              │
    │                 ▼
    ▼           Append new row
  Discord            │
 (updated)      ┌────┴────┐
                ▼         ▼
           Welcome     Discord
            email    (new lead)
```

## A bug I found and fixed

The first working draft had a subtle but serious issue: the Google Sheets
"lookup" step had no filter on it, so it pulled back **every row** in the
sheet instead of just the one matching the incoming email. Since n8n runs
downstream nodes once per input item, this meant a single form submission
would re-run the entire update/create/notify branch once _per existing
row in the sheet_ — producing duplicate appended rows, duplicate welcome
emails, and duplicate Discord notifications as the lead list grew.

**Fix:** added an email-based filter to the lookup step so it returns at
most one matching row, removed the now-redundant branching nodes that
existed only to work around the unfiltered data, and replaced a
row-count-based Lead ID generator (which broke on any gap in the
sequence) with one that scans existing IDs, finds the current maximum,
and increments from there — so IDs stay correct and sequential no matter
how the sheet has been edited.

## Skills demonstrated

- Workflow automation design (n8n)
- API integrations (Google Sheets, Gmail, Discord)
- Debugging data-flow issues in a visual/no-code tool
- Writing custom JavaScript logic inside a low-code pipeline
- Thinking through edge cases (empty sheets, gaps in IDs, duplicate runs)

## Files

- `Smart_Lead_Management_System_FIXED.json` — the exported, working n8n
  workflow. Import via n8n → **Workflows → Import from File**.

## Setup / import instructions

1. Open n8n → **Workflows → Import from File** → select the JSON.
2. Reconnect credentials for Google Sheets, Gmail, and the Discord
   webhook (these are stripped/rebound per n8n instance and won't carry
   over automatically).
3. Point the Google Sheets node at your own spreadsheet ID.
4. Activate the workflow and copy the webhook URL into your Google
   Form's submission handler (e.g. via Apps Script or a Zapier/Make
   bridge, or any form tool that supports webhooks).
