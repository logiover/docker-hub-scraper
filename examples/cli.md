# Docker Hub Scraper — Apify CLI examples

Client-side usage of the hosted **[Docker Hub Scraper](https://apify.com/logiover/docker-hub-scraper)** Actor via the Apify CLI. These call the Actor on Apify — nothing runs locally.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run with default input

```bash
apify call logiover/docker-hub-scraper
```

## Search images by keyword

```bash
echo '{ "mode": "search", "query": "postgres", "maxResults": 200 }' > search.json
apify call logiover/docker-hub-scraper --input-file=search.json
```

## List all repos in a namespace / org

```bash
echo '{ "mode": "namespaceRepos", "namespace": "bitnami", "maxResults": 500 }' > namespace.json
apify call logiover/docker-hub-scraper --input-file=namespace.json
```

## Fetch detail for specific repos

```bash
echo '{
  "mode": "repoDetail",
  "namespace": "library",
  "repos": ["postgres", "redis", "nginx", "node", "python"]
}' > detail.json

apify call logiover/docker-hub-scraper --input-file=detail.json
```

## Extract all tags for a repo

```bash
echo '{
  "mode": "tags",
  "namespace": "library",
  "repos": ["postgres"],
  "maxResults": 1000
}' > tags.json

apify call logiover/docker-hub-scraper --input-file=tags.json
```

## Download the dataset from the last run

```bash
apify datasets get-items <DATASET_ID> --format=csv > docker-hub.csv
```

▶️ Actor page: https://apify.com/logiover/docker-hub-scraper
