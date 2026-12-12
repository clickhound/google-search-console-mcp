# Tools reference

Every tool is read-only and accepts an optional `reason`: a short note (6 words or fewer) on why the agent is calling it. Dates use `YYYY-MM-DD`. Search Console data runs about 3 days behind, so end dates later than the latest available day are moved back automatically.

- [`list_sites`](#list_sites)
- [`performance`](#performance)
- [`compare_periods`](#compare_periods)
- [`top_movers`](#top_movers)
- [`striking_distance`](#striking_distance)
- [`decaying_pages`](#decaying_pages)
- [`inspect_url`](#inspect_url)

## `list_sites`

Lists the Search Console properties the signed-in account can access. Agents call this first to get the exact `site` value for other tools.

No parameters.

## `performance`

Clicks, impressions, CTR and average position for any date range, grouped by any dimensions and filtered by page, query, device or country.

| Parameter | Type | Description |
| --- | --- | --- |
| `site` | string | Property exactly as `list_sites` returns it, e.g. `sc-domain:example.com` |
| `days` | integer, 1–480 | Last N days (default 28). Ignored when `start_date` and `end_date` are set |
| `start_date` | string | Range start |
| `end_date` | string | Range end |
| `dimensions` | array | Any of `query`, `page`, `device`, `country`, `date`. Empty returns site totals |
| `page_contains` | string | Only pages whose URL contains this |
| `query_contains` | string | Only queries containing this |
| `device` | enum | `DESKTOP`, `MOBILE` or `TABLET` |
| `country` | string | ISO 3166-1 alpha-3, lowercase, e.g. `usa` |
| `limit` | integer, 1–500 | Max rows (default 25) |

## `compare_periods`

Compares two periods: totals for clicks, impressions, CTR and position, optionally broken down by a dimension. Defaults to the last 28 days vs the 28 days before.

| Parameter | Type | Description |
| --- | --- | --- |
| `site` | string | Property |
| `days` | integer, 1–480 | Length of the current period, ending at the latest available day |
| `start_date`, `end_date` | string | Custom current period |
| `compare` | enum | `previous` (the period just before) or `year` (same period last year) |
| `compare_start_date`, `compare_end_date` | string | Custom baseline period |
| `dimension` | enum | `query`, `page`, `device` or `country` |
| `limit` | integer, 1–100 | Max rows per breakdown |

## `top_movers`

Every query or page compared across two periods, returning the biggest gainers and losers. Each row includes clicks, impressions and position before and after, its share of the net change, and a likely cause:

| Cause | Meaning |
| --- | --- |
| `ranking_loss` / `ranking_gain` | Average position moved by a full place or more |
| `less_demand` / `more_demand` | Impressions fell or rose sharply at a similar position |
| `lower_ctr` | Similar position and impressions, fewer clicks |
| `new` / `gone` | Appeared or disappeared between the two periods |
| `steady` | No clear single cause |

Defaults to the last 7 days vs the 7 days before. Takes the same period parameters as `compare_periods`, plus:

| Parameter | Type | Description |
| --- | --- | --- |
| `dimension` | enum | `query` or `page` |
| `limit` | integer, 1–50 | Max gainers and losers |

## `striking_distance`

Query and page pairs ranking in positions 8 to 20 with real impressions: the easiest wins to push onto page one.

| Parameter | Type | Description |
| --- | --- | --- |
| `site` | string | Property |
| `days` | integer, 1–480 | Lookback (default 28) |
| `min_impressions` | integer | Ignore pairs below this |
| `limit` | integer, 1–100 | Max rows |

## `decaying_pages`

Pages that lost 15% or more of their clicks over the last 90 days compared with the 90 days before.

| Parameter | Type | Description |
| --- | --- | --- |
| `site` | string | Property |
| `limit` | integer, 1–50 | Max rows |

## `inspect_url`

Google's index status for one URL: whether it's indexed, coverage state, last crawl time and the canonical Google chose.

| Parameter | Type | Description |
| --- | --- | --- |
| `site` | string | Property the URL belongs to |
| `url` | string | Full URL to inspect |

## Errors

| Error | What to do |
| --- | --- |
| `google_401` | Google access was revoked. Reconnect Google at clickhound.dev/dashboard/settings |
| `google_403` | This Google account can't access that property. Check `list_sites` |
| `google_429` | Google is rate limiting the property. Try again in a minute |
| `rate_limited` | More than 60 calls in a minute. Wait and retry |
