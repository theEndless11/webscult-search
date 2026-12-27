# Webscult Search · Web search API examples

[Search the web](https://search.webscult.tech/) · [API documentation](https://search.webscult.tech/docs) · [Get an API key](https://search.webscult.tech/auth/signup) · [Privacy policy](https://search.webscult.tech/privacy-policy)

Webscult Search provides a browser interface and a SearXNG-powered JSON API for web, news, image, video and file searches. This guide shows how to find recent articles and collect their source links from a server-side application.

## Start with one request

1. [Create an account](https://search.webscult.tech/auth/signup) and get a key from the [dashboard](https://search.webscult.tech/dashboard).
2. Set the server environment variable `ENDLESS_SEARCH_KEY` to your key. Keep it out of frontend bundles, public repositories, URLs and screenshots.
3. Try the curl example below. A successful JSON response contains a `results` list. Start with each result’s `title` and `url`. Additional fields can vary by source.

**Endpoint** — `GET https://search.webscult.tech/api/v1/search`  
**Authentication** — Send the key in the `X-API-Key` header.

| Query parameter | When to use it |
| --- | --- |
| `q` | Required. Send a nonempty search phrase. |
| `type` | Choose `web`, `news`, `images`, `videos` or `files`. |
| `time_range` | Limit results to `day`, `week`, `month` or `year`. Omit for an unrestricted date range. |
| `language` | Request a language such as `en`, `fr` or `es`. |
| `safesearch` | Use `2` for strict filtering or `1` for moderate filtering. |

## Find news from the past week

Use the same query in the [request builder](https://search.webscult.tech/docs) to compare news and web results.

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

## Search from Python

This example uses the Python standard library. It reads the key from the same environment variable and prints up to five results. It also reports the remaining daily quota when available.

```python
import json
import os
from urllib.parse import urlencode
from urllib.request import Request, urlopen

params = urlencode({"q": "accessible game controls", "type": "web", "language": "en"})
request = Request(
    "https://search.webscult.tech/api/v1/search?" + params,
    headers={"X-API-Key": os.environ["ENDLESS_SEARCH_KEY"]},
)
with urlopen(request, timeout=20) as response:
    print("Requests left today:", response.headers.get("X-RateLimit-Remaining", "unknown"))
    data = json.load(response)

for result in data.get("results", [])[:5]:
    if result.get("url"):
        print(result.get("title") or "Untitled", result["url"])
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


## Troubleshooting

| HTTP response | What to check |
| --- | --- |
| 400 | Confirm that `q` contains text after trimming spaces. |
| 401 | Check that the server loaded the key and sent the header. Check the dashboard for a revoked key. |
| 429 | Stop the current batch. Read `Retry-After` in seconds before scheduling another request. |
| 503 | Check [service status](https://search.webscult.tech/status). Retry later with a delay and a limit on attempts. |

Successful requests report `X-RateLimit-Limit` and `X-RateLimit-Remaining`. The `X-RateLimit-Reset` value is a Unix timestamp in seconds. To budget a scheduled job, multiply the number of queries per run by the number of runs per day. Six queries every hour use 144 of the 200 free requests, leaving 56 for testing or retries.

## Contact Webscult Search

Email [endlessSocial98@gmail.com](mailto:endlessSocial98@gmail.com) for API support, integration questions or feedback. Include the HTTP status, approximate UTC time and a minimal example with a public sample query. Remove keys, cookies and personal information before sending.
