# Webscult Search · Web search API examples

[Search the web](https://search.webscult.tech/) · [API documentation](https://search.webscult.tech/docs) · [Get an API key](https://search.webscult.tech/auth/signup) · [Privacy policy](https://search.webscult.tech/privacy-policy)

Webscult Search provides a browser interface and a SearXNG-powered JSON API for web, news, image, video and file searches. This guide shows how to find recent articles and collect their source links from a server-side application.

## Find news from the past week

Set `ENDLESS_SEARCH_KEY` in your server environment. Keep the key out of browser JavaScript, public repositories, URLs and screenshots.

```bash
curl --fail-with-body --get 'https://search.webscult.tech/api/v1/search' \
  --header "X-API-Key: ${ENDLESS_SEARCH_KEY:?Set ENDLESS_SEARCH_KEY first}" \
  --data-urlencode 'q=browser accessibility' \
  --data-urlencode 'type=news' \
  --data-urlencode 'time_range=week'
```

## Collect unique sources in Node.js

Save this example as `sources.mjs` and run `node sources.mjs "web performance"` with Node.js 22 or later. The script prints up to five distinct result URLs and their titles.

```js
const key = process.env.ENDLESS_SEARCH_KEY
if (!key) throw new Error('Set ENDLESS_SEARCH_KEY before running this example')

const url = new URL('https://search.webscult.tech/api/v1/search')
url.searchParams.set('q', process.argv.slice(2).join(' ').trim() || 'web performance')
url.searchParams.set('type', 'web')

const response = await fetch(url, {
  headers: { 'X-API-Key': key },
  signal: AbortSignal.timeout(20000),
  redirect: 'error'
})
if (response.status === 429) {
  throw new Error('Quota reached. Check Retry-After before trying again.')
}
if (!response.ok) throw new Error(`Search failed (HTTP ${response.status})`)

const { results } = await response.json()
const seen = new Set()
for (const result of results ?? []) {
  if (!URL.canParse(result.url)) continue
  const source = new URL(result.url)
  if (!['http:', 'https:'].includes(source.protocol)) continue
  source.hash = ''
  if (seen.has(source.href)) continue
  seen.add(source.href)
  console.log(result.title, source.href)
  if (seen.size === 5) break
}
```

## Choose the right query

| Goal | Parameters |
| --- | --- |
| Find recent coverage | `type=news` and `time_range=week` |
| Find a manual | `type=files` and a model number in `q` |
| Find a tutorial | `type=videos` and a specific task in `q` |
| Search in French | `language=fr` and a French query in `q` |

The free tier includes 200 API requests per day. The daily counter resets at midnight UTC. If a query returns no results, first remove the time filter and try again. For a research assistant, verify the linked page before citing a search snippet.

[Try the request builder](https://search.webscult.tech/docs) · [Check service status](https://search.webscult.tech/status)
