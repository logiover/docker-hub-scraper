# Docker Hub Scraper — JavaScript (apify-client) examples

Call the hosted **[Docker Hub Scraper](https://apify.com/logiover/docker-hub-scraper)** Actor from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client).

## Install

```bash
npm install apify-client
```

## Search images by keyword

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/docker-hub-scraper').call({
  mode: 'search',
  query: 'postgres',
  maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.table(items.map((r) => ({ repo: r.fullName, stars: r.starCount, pulls: r.pullCount, official: r.isOfficial })));
```

## Crawl every repo in a namespace

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/docker-hub-scraper').call({
  mode: 'namespaceRepos',
  namespace: 'bitnami',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`${items.length} repos under bitnami`);
```

## Get all tags for a repo

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/docker-hub-scraper').call({
  mode: 'tags',
  namespace: 'library',
  repos: ['postgres'],
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const t of items) console.log(t.tagName, t.architectures, t.tagSize);
```

## CommonJS (require) variant

```js
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

(async () => {
  const run = await client.actor('logiover/docker-hub-scraper').call({ mode: 'search', query: 'redis' });
  const { items } = await client.dataset(run.defaultDatasetId).listItems();
  console.log(items.length);
})();
```

npm: https://www.npmjs.com/package/apify-client · Actor page: https://apify.com/logiover/docker-hub-scraper
