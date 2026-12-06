# Gym Lead Management Automation

A portfolio demo showing how a gym can collect prospect enquiries, validate contact details, and keep accepted leads organized with Tally, Google Sheets, and n8n.

## The workflow

```mermaid
flowchart LR
  P[Prospect] --> F[Tally form]
  F --> R[Google Sheets response tab]
  R --> T[n8n Google Sheets Trigger<br/>polls every minute]
  T --> V[Normalize and validate]
  V -->|valid| U[Append or update by email]
  U --> L[Leads worksheet]
  V -->|invalid| S[Skip]
```

The form collects a name, email, phone number, and fitness goal. Tally syncs submissions to a dedicated worksheet. n8n checks new rows, trims values, lowercases emails, validates required fields and basic email format, then writes valid leads to the tracking worksheet. The Sheets node matches on email so an existing lead row is updated when that email appears again.

## What I demonstrated

- Tally-to-Google-Sheets response syncing.
- A Google Sheets Trigger in n8n.
- JavaScript validation and normalization in a Code node.
- Appending or updating a lead by email.
- A separate webhook workflow that validates a batch, flags duplicate emails within that batch, and returns an accepted/rejected summary.

## Tools

- n8n Community Edition, self-hosted locally on Windows
- Tally
- Google Sheets
- JavaScript

## Project files

- `PORTFOLIO-SUMMARY.md` — a short case study to adapt for a portfolio page.
- `gym-lead-management.json` — the standalone webhook validation demo; it does not contain Google credentials or connect to a spreadsheet.
- `sample-request.json` — fictional sample input for the webhook demo.

The live Tally intake workflow is not included as an import file because the current local export contains the owner's Google Sheet ID and credential references. If you want to share that workflow JSON, export it again from n8n and remove account-specific spreadsheet IDs and credential labels first. The next user will need to connect their own Google account and select their own spreadsheet.

## Scope and limitations

This is a small portfolio demo, not a complete CRM. Invalid form responses are skipped rather than sent to a review queue. The Google Sheets Trigger polls every minute. Because n8n runs locally, it only processes new rows while the laptop and n8n are running; Google Sheets continues to retain responses while the laptop is off.

## Privacy

All examples in this repository use fictional data. Do not publish real lead details, OAuth secrets, credential files, a Google Sheet ID, or the live Tally form link. Use a sanitized workflow screenshot with no customer data.

See [PORTFOLIO-SUMMARY.md](PORTFOLIO-SUMMARY.md) for the full case study.
