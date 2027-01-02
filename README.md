# Job Scraping Workflow (n8n)

An n8n workflow that collects NTT DATA job postings, cleans them up and keeps a Google Sheet current without duplicates.

**Status: closed.** It covers one careers site, from the job search API to a Google Sheet, and is no longer being developed. The code stays here as a reference.

## How it works

1. Calls the careers site's job search endpoint and reads the total number of jobs.
2. Works out how many pages to fetch, at 10 jobs per page, and requests them all.
3. Splits the results into one row per job and standardizes the fields.
4. Gives each job a unique `job_key`.
5. Adds or updates rows in the **Jobs** tab by `job_key`, so repeat runs don't create duplicates.
6. Clears the **Jobs_Last24h** tab and refills it with jobs posted in the last 24 hours.

It is a small ETL pipeline: extract from a paginated API, transform and deduplicate, then load with an upsert and a snapshot table.

```mermaid
flowchart LR
    A[Get total job count] --> B[Work out the pages]
    B --> C[Fetch every page]
    C --> D[One row per job,<br/>add job_key]
    D --> E[(Jobs tab<br/>add or update)]
    D --> F{Posted in the<br/>last 24 hours?}
    F -->|yes| G[(Jobs_Last24h tab<br/>clear and refill)]
```

## Set it up

Use any n8n instance, or start the one this project ran on. It's in `docker/`, with n8n in one container and the code runners in another:

```bash
cd docker
cp .env.example .env    # then set N8N_RUNNERS_AUTH_TOKEN to a long random value
docker compose up -d
```

Open http://localhost:5678, then:

1. In n8n, choose **Import from File** and select `workflows/nttdata_job_scrape.json`.
2. Connect your own Google Sheets credential.
3. Point the three Google Sheets steps at your own spreadsheet, with tabs named `Jobs` and `Jobs_Last24h`.
4. Run it once and check both tabs.

The workflow starts manually. Add a Schedule Trigger to run it automatically.

## Known limits

- It reads one careers site. Another site needs its own request and field mapping.
- If no jobs were posted in the last 24 hours, the `Jobs_Last24h` tab isn't cleared and keeps the rows from the last run.
- There are no retries or alerts. If a page request fails, the run stops.
- The careers site can change its search endpoint at any time, which would break the workflow.

## More detail

See the [setup guide](docs/setup.md) and the [backup process](docs/backup_process.md). No credentials are stored in this repo.
