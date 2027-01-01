# Job Scraping Workflow (n8n)

An n8n workflow that collects NTT DATA job postings, cleans them up and keeps a Google Sheet current without duplicates.

## How it works

1. Calls the careers site's job search endpoint and reads the total number of jobs.
2. Works out how many pages to fetch, at 10 jobs per page, and requests them all.
3. Splits the results into one row per job and standardizes the fields.
4. Gives each job a unique `job_key`.
5. Adds or updates rows in the **Jobs** tab by `job_key`, so repeat runs don't create duplicates.
6. Clears the **Jobs_Last24h** tab and refills it with jobs posted in the last 24 hours.

It is a small ETL pipeline: extract from a paginated API, transform and deduplicate, then load with an upsert and a snapshot table.

## Set it up

1. In n8n, choose **Import from File** and select `workflows/nttdata_job_scrape.json`.
2. Connect your own Google Sheets credential.
3. Point the three Google Sheets steps at your own spreadsheet, with tabs named `Jobs` and `Jobs_Last24h`.
4. Run it once and check both tabs.

The workflow starts manually. Add a Schedule Trigger to run it automatically.

More detail is in the [setup guide](docs/setup.md) and the [backup process](docs/backup_process.md). No credentials are stored in this repo.
