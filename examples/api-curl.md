# Docker Hub Scraper — REST API (curl) examples

Call the hosted **[Docker Hub Scraper](https://apify.com/logiover/docker-hub-scraper)** Actor over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from https://console.apify.com/account/integrations.

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~docker-hub-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "search", "query": "postgres", "maxResults": 200 }'
```

## Crawl a namespace / org

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~docker-hub-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "namespaceRepos", "namespace": "grafana", "maxResults": 500 }'
```

## Get CSV instead of JSON

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~docker-hub-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "search", "query": "machine learning", "maxResults": 500 }' \
  -o docker-hub.csv
```

## Start a run asynchronously (for large jobs)

```bash
# 1. Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~docker-hub-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "tags", "namespace": "library", "repos": ["node"], "maxResults": 2000 }'

# 2. Poll status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3. Download items once SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

Docs: https://docs.apify.com/api/v2 · Actor page: https://apify.com/logiover/docker-hub-scraper
