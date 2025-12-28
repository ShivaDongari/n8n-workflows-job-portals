# Setup & Runbook — NTT DATA Jobs n8n Workflow

## Workflow file
- workflows/nttdata_job_scrape.json

## What it does
1) Calls NTT DATA / Eightfold jobs endpoint and gets total job count
2) Generates pagination offsets (0, 10, 20, …)
3) Fetches all pages and splits into one item per job
4) Normalizes fields and creates a unique job_key
5) Loads results to Google Sheets:
   - Jobs_Master → Jobs
   - Jobs_Master → Jobs_Last24h

## Output Google Sheet
Spreadsheet: Jobs_Master  
Tabs:
- Jobs
- Jobs_Last24h

## Credentials required (create in n8n)
Create a Google Sheets credential in n8n and assign it to:
- Node writing to Jobs
- Nodes clearing/appending Jobs_Last24h

Credentials are NOT stored in GitHub.

## Import into n8n
1) n8n → Workflows → Import from File
2) Select workflows/nttdata_job_scrape.json
3) Assign Google Sheets credential
4) Verify spreadsheet + tab names
5) Run once manually

## Last 24 hours logic
- Workflow calculates age_hours from posted timestamp
- Filters age_hours <= 24
- Jobs_Last24h is cleared and repopulated each run

## Verification checklist
- Jobs tab updates without duplicates (job_key)
- Jobs_Last24h only contains last 24h jobs
- No blank or missing key fields
