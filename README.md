# Gym Lead Management Automation

A portfolio demo of gym enquiry intake and lead management built with Tally, Google Sheets, and n8n.

## Screenshots

### Tally enquiry form

![Blank Tally enquiry form](tally-form-preview.png)

### n8n intake workflow

![Published n8n Tally intake workflow](form-intake-workflow.png)

## The workflow


Tally submits each enquiry to a dedicated Google Sheets worksheet. A locally hosted n8n workflow checks new rows every minute, trims values, lowercases email addresses, validates required fields and basic email format, then adds or updates accepted leads in a separate worksheet using email as the match key.

```mermaid
flowchart LR
  P[Prospect] --> F[Tally form]
  F --> R[Google Sheets response tab]
  R --> T[n8n Sheets Trigger]
  T --> V[Normalize and validate]
  V -->|valid| U[Append or update by email]
  U --> L[Leads worksheet]
  V -->|invalid| S[Skip]
```

## What I demonstrated

- Tally-to-Google-Sheets response syncing.
- A Google Sheets Trigger in n8n.
- JavaScript validation and normalization in a Code node.
- Appending or updating a lead by email.
- A separate webhook demo that validates a batch, flags duplicate emails within that submission, and returns an accepted/rejected summary.

## Tools

- n8n Community Edition, self-hosted locally on Windows
- Tally
- Google Sheets
- JavaScript

## Project files

- `PORTFOLIO-SUMMARY.md` — a short case study to adapt for a portfolio page.
- `gym-lead-management.json` — the standalone webhook validation demo; it does not connect to Google Sheets.
- `sample-request.json` — fictional sample input for the webhook demo.

The Tally intake workflow export is intentionally omitted because the local export contains account-specific spreadsheet and credential references. A user importing a workflow must connect their own Google account and select their own spreadsheet.

## Scope and limitations

This is a small demo, not a complete CRM. Invalid form submissions are skipped rather than sent to a review queue. The Sheets Trigger polls every minute. Because n8n runs locally, it processes new rows only while the laptop and n8n are running; Google Sheets continues to retain responses while the laptop is off.

## Privacy

Examples use fictional data. Do not publish real lead details, OAuth secrets, credential files, spreadsheet IDs, or the live Tally form link. The live form is not linked here to avoid unsolicited submissions.

See [PORTFOLIO-SUMMARY.md](PORTFOLIO-SUMMARY.md) for the full case study.
