# Docker Hub Scraper — Python (apify-client) examples

Call the hosted **[Docker Hub Scraper](https://apify.com/logiover/docker-hub-scraper)** Actor from Python with the official [`apify-client`](https://pypi.org/project/apify-client/).

## Install

```bash
pip install apify-client
```

## Search images by keyword

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/docker-hub-scraper").call(run_input={
    "mode": "search",
    "query": "postgres",
    "maxResults": 200,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["fullName"], item.get("starCount"), item.get("pullCount"))
```

## Crawl every repo in a namespace

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/docker-hub-scraper").call(run_input={
    "mode": "namespaceRepos",
    "namespace": "bitnami",
    "maxResults": 500,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"{len(items)} repos under bitnami")
```

## Get all tags for a repo

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/docker-hub-scraper").call(run_input={
    "mode": "tags",
    "namespace": "library",
    "repos": ["postgres"],
    "maxResults": 1000,
})

for t in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(t.get("tagName"), t.get("architectures"), t.get("tagSize"))
```

## Export straight to a pandas DataFrame

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/docker-hub-scraper").call(run_input={"mode": "namespaceRepos", "namespace": "library"})
df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).list_items().items)
df.to_csv("docker-hub.csv", index=False)
print(df.head())
```

PyPI: https://pypi.org/project/apify-client/ · Actor page: https://apify.com/logiover/docker-hub-scraper
