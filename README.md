# NTT DATA Jobs – n8n Workflow Backup

This repo contains an exported n8n workflow that scrapes NTT DATA jobs (Eightfold), normalizes fields, deduplicates using `job_key`, and writes to Google Sheets.

## Output Google Sheet
Spreadsheet: **Jobs_Master**
Tabs:
- **Jobs** (master table; append or update by `job_key`)
- **Jobs_Last24h** (snapshot; cleared each run, then filled with jobs from last 24 hours)

## Import into n8n
1. Open n8n → Workflows → Import from File
2. Select `workflows/nttdata_job_scrape.json`
3. Reconnect credentials (Google Sheets)
4. Run once manually and verify both tabs update

## Security
- Credentials/tokens are NOT stored in this repo.
- Do not commit `.env` or any credential exports.
