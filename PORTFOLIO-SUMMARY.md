# Gym Lead Management Automation

## Project overview

I built a lead-intake workflow for a small gym using Tally, Google Sheets, and n8n. Prospects submit an enquiry through a clean online form. Tally syncs each response into a dedicated worksheet, and a locally hosted n8n workflow checks the submission and adds or updates the matching lead in a separate tracking sheet.

## The problem

Small gyms need a simple way to collect enquiries and keep contact information organized. Manual copying can lead to missing fields, inconsistent data, and duplicate lead rows.

## The solution

The Tally form collects a prospect’s name, email, phone number, and fitness goal. The Google Sheets integration records each response. A Google Sheets Trigger checks for new rows every minute; an n8n Code node trims values, normalizes email casing, validates required fields and basic email format, and passes valid leads to an Append or Update Row node. The final node matches on email so repeat enquiries update an existing lead instead of creating another row.

## Workflow

```mermaid
flowchart LR
  P[Prospect] --> F[Tally enquiry form]
  F --> R[Google Sheets response worksheet]
  R --> T[n8n Google Sheets Trigger]
  T --> V[Normalize and validate]
  V -->|valid| U[Append or update by email]
  U --> L[Leads worksheet]
  V -->|invalid| S[Skip]
```

## Demonstrated behavior

- The Tally form syncs responses into a dedicated worksheet in the `gym leads` spreadsheet.
- n8n reads new response rows and maps `fitness goal` to the `goal` field used by the leads worksheet.
- Valid responses are saved with status `accepted`.
- Missing name or phone and malformed email submissions are skipped by the intake workflow.
- The Google Sheets upsert uses email as its match key, so an existing lead row is updated on a later matching submission.
- A separate webhook demo validates a batch of sample leads, identifies repeated emails within that batch, and returns accepted/rejected results. It is a demonstration path and does not write to Sheets.

## Tools

- Tally form builder
- Google Sheets and its Tally integration
- n8n Community Edition running locally on Windows
- Google Sheets Trigger, Code, and Append or Update Row nodes
- JavaScript for input normalization and validation

## Scope and limitations

The Sheets Trigger polls every minute. This is a small demo, not a full CRM: it does not contact leads, assign staff, or send follow-up reminders. Invalid Tally submissions are skipped rather than stored in a review queue. The n8n runtime must be running on the laptop for automation to process new rows; responses remain in Google Sheets if the laptop is off and can be processed after it is restarted.

## Privacy and demo

Use fictional names, `example.com` email addresses, and made-up phone numbers in screenshots and recordings. Never publish real lead data, OAuth client secrets, credential files, or a Google Sheet ID. The public portfolio should show the workflow and a sanitized screenshot, not the working leads sheet or live intake link.

See [README.md](README.md) for setup notes and the project files. Re-export the current Tally version of the n8n workflow before including a workflow JSON in a public repository; the older export still points to the former Google Forms response tab.
