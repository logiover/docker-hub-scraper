# Docker Hub Scraper — Container Image Search, Namespace Repos, Repo Details & Tags (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/docker-hub-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/docker-hub-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/docker-hub-scraper)
[![DevOps Data](https://img.shields.io/badge/Category-DevOps%20Data-8B5CF6)](https://apify.com/logiover/docker-hub-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/docker-hub-scraper)

### ▶️ [Run Docker Hub Scraper on Apify »](https://apify.com/logiover/docker-hub-scraper)

> **Documentation for the [Docker Hub Scraper](https://apify.com/logiover/docker-hub-scraper) Apify Actor.** This repository contains usage guides and examples only — the Actor itself runs on the [Apify platform](https://apify.com/logiover/docker-hub-scraper).

---

Scrape **Docker Hub** container image metadata at scale — **search images by keyword, list every repository in a namespace/org, fetch full repo details, and extract complete tag lists** — with **no API key and no login required**. This Docker Hub scraper turns the public container registry into a clean, structured dataset: repository name, namespace, description, star count, **pull count**, official-image status, last-updated timestamp, plus per-tag digests, sizes and architectures. It works as a practical **Docker Hub API alternative** for DevOps auditing, container-ecosystem research and CI/CD due diligence.

Four modes live behind a single `mode` switch: **search** (keyword discovery across Docker Hub's full index), **namespaceRepos** (crawl every repository owned by a user or organization such as `bitnami`, `grafana` or `library`), **repoDetail** (full metadata for specific images), and **tags** (all tags for an image, with digest and architecture info). Pull up to 10,000 rows per run and export to **JSON, CSV, Excel or XML**, or pull straight from the Apify API.

## ✨ What you get

- 🔎 **Keyword image search** — find the most-pulled container images for any technology term (`postgres`, `nginx`, `pytorch`, `kafka`).
- 🏢 **Namespace / org crawl** — list every public repository under a user or organization to map their whole offering.
- 📦 **Repo detail enrichment** — pull full metadata for a known list of images (from a lockfile or Docker Compose) in one batch.
- 🏷️ **Complete tag lists** — every available tag for an image, including digest, size and architecture — ideal for version and release-cadence tracking.
- ⭐ **Popularity signals** — star counts and lifetime **pull counts** to benchmark image popularity before choosing a base image.
- ✅ **Official & automated flags** — see which images are Docker official images and which build automatically from a VCS.
- 🧾 **Flat, stable schema** — one clean row per repository (or per tag in tags mode), the same shape every run.
- 📤 **Bulk export** — up to 10,000 results per run to JSON, CSV, Excel or XML.

### The 4 modes

| Mode | What it returns |
|---|---|
| `search` | Keyword search across Docker Hub's image index — **default** |
| `namespaceRepos` | Every public repository under a namespace / user / org |
| `repoDetail` | Full metadata for a specific list of repos |
| `tags` | All tags for an image (version, digest, size, architecture) |

## 💡 Use cases

- **DevOps auditing** — audit which images your team relies on, check pull counts, and verify official-image freshness across large namespaces.
- **Security & supply-chain research** — scan a namespace for outdated base images and pull per-tag digests to correlate against CVE databases or internal scanners.
- **Container-ecosystem analytics** — build datasets of image popularity, star counts and pull volumes to track which technologies are rising.
- **Vendor / namespace monitoring** — watch a vendor namespace (`bitnami`, `grafana`, `linuxserver`) for new releases and tag changes on a schedule.
- **Base-image benchmarking** — compare pull counts and star counts for competing images (postgres vs mysql vs mariadb) before you choose a stack.
- **CI/CD due diligence** — fetch full tag history for `library/node` or `library/python` to understand release cadence and verify digest integrity.

## 🚀 Quick start

Everything is optional — run with empty input to browse the most popular official images. Set `mode` to switch datasets.

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/docker-hub-scraper](https://apify.com/logiover/docker-hub-scraper)**
2. Click **Try for free**, set `mode` and (for search) a `query`, or a `namespace` for a crawl.
3. Click **Start**, then export the dataset to JSON / CSV / Excel from the **Output** tab.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/docker-hub-scraper
```

### 3. API (curl)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~docker-hub-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "search", "query": "postgres", "maxResults": 200 }'
```

### 4. apify-client (JavaScript)

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/docker-hub-scraper').call({
  mode: 'namespaceRepos',
  namespace: 'bitnami',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. apify-client (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/docker-hub-scraper").call(run_input={
    "mode": "tags",
    "namespace": "library",
    "repos": ["postgres"],
    "maxResults": 1000,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

More runnable snippets: [examples/cli.md](examples/cli.md) · [examples/api-curl.md](examples/api-curl.md) · [examples/javascript.md](examples/javascript.md) · [examples/python.md](examples/python.md)

## 📥 Input

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string | `search` | Operation mode: `search`, `namespaceRepos`, `repoDetail`, `tags`. |
| `query` | string | — | Search keyword (for `mode=search`, e.g. `postgres`, `nginx`, `python`). Leave empty to browse popular official images. |
| `namespace` | string | — | Docker Hub namespace / username / org (for `namespaceRepos`, `repoDetail`, `tags`, e.g. `library`, `bitnami`, `grafana`). |
| `repos` | array | `[]` | List of repository names (for `repoDetail` and `tags`, used with `namespace`), e.g. `["postgres", "redis"]`. |
| `maxResults` | integer | `500` | Maximum number of results to return (1–10,000). |
| `proxy` | object | Apify Proxy | Proxy configuration; the default automatic proxy is recommended. |

**Example — list all repos in an org:**

```json
{
  "mode": "namespaceRepos",
  "namespace": "grafana",
  "maxResults": 500
}
```

**Example — enrich a known list of images:**

```json
{
  "mode": "repoDetail",
  "namespace": "library",
  "repos": ["postgres", "redis", "nginx", "node", "python"]
}
```

## 📤 Output

One row per repository (search / namespaceRepos / repoDetail) or per tag (tags mode).

| Field | Type | Description |
|---|---|---|
| `name` | string | Repository name (e.g. `postgres`) |
| `namespace` | string | Owner namespace or org (e.g. `library`, `bitnami`) |
| `fullName` | string | Full slug: `namespace/name` |
| `description` | string | Short description shown on Docker Hub |
| `isOfficial` | string | `"true"` if a Docker official image |
| `isAutomated` | string | `"true"` if built automatically from a VCS |
| `isPrivate` | string | `"true"` if a private repo (only when accessible) |
| `starCount` | string | Number of stars |
| `pullCount` | string | Total lifetime pull count |
| `lastUpdated` | string | ISO 8601 timestamp of last push |
| `repoUrl` | string | Direct Docker Hub URL |
| `tagName` | string | Tag name (tags mode, e.g. `latest`, `17-alpine`) |
| `tagDigest` | string | SHA256 digest of the tag's primary image |
| `tagLastUpdated` | string | When this tag was last pushed |
| `tagSize` | string | Combined image size in bytes |
| `architectures` | string | Comma-separated platform list (e.g. `amd64, arm64`) |

**Sample item (search / repo mode):**

```json
{
  "name": "postgres",
  "namespace": "library",
  "fullName": "library/postgres",
  "description": "The PostgreSQL object-relational database system provides reliability and data integrity.",
  "isOfficial": "true",
  "isAutomated": "false",
  "isPrivate": "false",
  "starCount": "14955",
  "pullCount": "10943948884",
  "lastUpdated": "2026-07-08T13:09:12.432256Z",
  "repoUrl": "https://hub.docker.com/_/postgres",
  "tagName": "",
  "tagDigest": "",
  "tagLastUpdated": "",
  "tagSize": "",
  "architectures": ""
}
```

## 🔌 Integrations & automation

- **Schedules** — run on a daily/weekly cron to track pull-count trends or catch new tag releases automatically.
- **Webhooks** — POST run results to your backend or Slack the moment a run finishes.
- **Google Sheets / Amazon S3 / databases** — sync image metadata to a sheet, a data lake or your warehouse.
- **Zapier · Make · n8n · Pipedream** — wire Docker Hub data into 5,000+ apps for no-code automation.

## 📦 Export formats

CSV · JSON · JSON Lines (JSONL) · Excel (XLSX) · XML — download from the run's **Output** tab or pull via the Apify API.

## ❓ FAQ

### Does this Actor require a Docker Hub account or API key?
No. It reads Docker Hub's public image data with **no account, no token and no login** — you only need a free Apify account.

### Is this a Docker Hub API alternative?
Yes. It works as a practical **Docker Hub API alternative**: send structured input, get flat JSON back, with pagination and CSV/Excel export handled for you, across search, namespace crawl, detail and tag modes.

### How do I list all images in a Docker Hub organization?
Use `namespaceRepos` mode with the org's `namespace` (e.g. `bitnami`, `grafana`, `library`). It crawls every public repository owned by that user or org.

### How do I get all tags for a Docker image?
Use `tags` mode with the `namespace` and `repos`. Each tag row includes the tag name, digest, size and architectures — ideal for version tracking.

### What is the maximum number of results per run?
Up to 10,000, configurable via `maxResults`. For larger datasets, run multiple times with different queries or namespace segments.

### How do I export Docker Hub data to CSV or Excel?
After the run, open the **Output** tab and choose CSV, JSON, Excel or XML — or pull the data via the Apify API into a Google Sheet, S3 or your data warehouse.

### Why are some fields empty in search results?
The search feed returns fewer fields than the detail feed (e.g. `lastUpdated` may be empty for search rows). Use `repoDetail` mode to enrich specific repos with full metadata.

### Which namespaces are most useful to crawl?
`library` (Docker official images), `bitnami` (production-ready app images), `grafana` (monitoring stack), `linuxserver` (home-server images), and major cloud vendor namespaces like `amazon`, `google` and `microsoft`.

### Does it work for private repositories?
No. The Actor only accesses public Docker Hub data. Private repositories are not accessible without authentication.

### Is it legal to scrape Docker Hub?
The Actor reads only public, unauthenticated image metadata — the same data anyone can see on hub.docker.com without logging in. Use is subject to Docker's Terms of Service; you are responsible for compliance with applicable laws.

## 🔗 Related actors by logiover

- **[NPM Registry Scraper](https://apify.com/logiover/npm-registry-scraper)** — NPM package metadata and download stats.
- **[CVE Advisory Scraper](https://apify.com/logiover/cve-advisory-scraper)** — CVE data from NVD and OSV for security pipelines.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no scraper source code. The Actor runs on the Apify platform. ▶️ **Run it:** [apify.com/logiover/docker-hub-scraper](https://apify.com/logiover/docker-hub-scraper)

Licensed under the [MIT License](LICENSE) · © 2026 logiover
