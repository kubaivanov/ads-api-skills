# Reporting — Reddit Ads API v3

Documentation reviewed: **2026-11-18**. Audience: Reddit Ads integrations.
Evidence: official `https://ads-api.reddit.com/docs/` pages and their bundled
schema only. **No account API calls or live report tests were performed.**

## Critical correction: POST, not GET

The current official v3 **Get A Report** page documents:

```text
POST https://ads-api.reddit.com/api/v3/ad_accounts/{ad_account_id}/reports
Content-Type: application/json
```

Despite the page title, its method is **POST**. A `GET /ad_accounts/{id}/reports` contract was **not confirmed**. Do not invent a GET request with `fields`, dates, or breakdowns in its query string.

The page's hidden request schema was inspected in the official Docusaurus bundle, not inferred from an SDK:

- Path parameter: `ad_account_id` (required string).
- Query parameters: literal dotted names `page.token` (string) and `page.size` (integer, maximum **1000**). No default page size or minimum is stated in the inspected schema.
- Required JSON envelope: `{"data": {...}}`.
- Required properties inside `data`: `starts_at`, `ends_at`, `fields`.
- Optional properties inside `data`: `breakdowns`, `custom_column_ids`, `filter`, `time_zone_id`, `conversion_metrics`, `conversion_custom_events`.
- Both envelope and `data` disallow additional properties.
- `fields` and `breakdowns` are **JSON arrays of uppercase enum strings**, not comma-separated query strings, bracketed query keys, or repeated query parameters.
- `filter` is a string, not a JSON filter object. The guide specifies comma-separated entity conditions with **OR** semantics, e.g. `campaign:effective_status==ACTIVE`.

Sources: [Get A Report][report], [metric reference][metrics], [filter guide][filters], [schema bundle][bundle].

## Time range and time zones

- `data.starts_at` and `data.ends_at` are date-time strings. The schema explicitly requires **`YYYY-MM-DDTHH:00:00Z`**, with hourly granularity only. Do not substitute date-only strings, `start_date`, `end_date`, or `23:59:59`.
- **Inclusivity remains unverified:** the inspected official descriptions say "When to start fetching" and "When to stop fetching"; they do not explicitly establish inclusive/exclusive endpoints. Do not label the interval `[start,end)` or promise an inclusive last day without further official confirmation or an approved boundary test.
- Default reporting time zone is **UTC**. `data.time_zone_id` accepts listed identifiers such as `UTC` and `Europe/Prague`.
- The endpoint schema describes `time_zone_id` as the time zone for `starts_at` and `ends_at`. The adaptive-time guide adds that it is effective only with breakdowns including date details; otherwise adjust timestamps for the desired zone.
- The adaptive-time prose uses `start_at` / `end_at`, conflicting with the actual request schema. Use **`starts_at` / `ends_at`**. Avoid assuming how `Z` timestamps interact with a non-UTC `time_zone_id`; this was not live tested. UTC is the least ambiguous documented example.
- Delivery history: **24 months**. Reach/frequency data start **June 2024**. Availability does not guarantee every field/breakdown combination is supported.

Sources: [endpoint][report], [adaptive time guide][time], [schema bundle][bundle].

## Fields, breakdowns, and response

Confirmed field examples:

| Request field | Meaning |
| --- | --- |
| `IMPRESSIONS`, `CLICKS`, `SPEND` | Delivery counts and spend |
| `CURRENCY` | Account currency |
| `CPC`, `CPV`, `ECPM`, `CTR` | Cost/rate metrics |
| `REACH`, `FREQUENCY` | Unique users / average exposures |
| `CONVERSION_PURCHASE_CLICKS` | Click-through purchase conversion count |
| `CONVERSION_PURCHASE_VIEWS` | View-through purchase conversion count |
| `CONVERSION_PURCHASE_TOTAL_VALUE` | Purchase value |
| `CONVERSION_ROAS` | Purchase return on ad spend |

`CONVERSION_PURCHASE_COUNT` was not present in the inspected fields enum; do not invent it. Use the [metric reference][metrics] for the full field list.

The inspected breakdown enum is:

```text
AD_ACCOUNT_ID, AD_GROUP_ID, AD_ID, CAMPAIGN_ID, COUNTRY, DATE, HOUR,
DMA, METRO, CAROUSEL_CARD, GALLERY_ITEM_ID, GENDER, INTEREST, KEYWORD,
PLACEMENT, OS_TYPE, ASSET_ID, REGION, COMMUNITY, LANGUAGE
```

Up to **3 breakdowns**, or **4 when using COUNTRY and REGION**, are documented. The page recommends `AD_ID` and using ad joins for related IDs. Top combinations are not supported.

Documentation inconsistency: one schema example includes `AGE` as a breakdown, but `AGE` is absent from the inspected breakdown enum (it is a field). Do not treat that example as confirmation of a valid `AGE` breakdown. Similarly, the migration guide mentions legacy `SUBREDDIT`, but the current enum lists `COMMUNITY`, not `SUBREDDIT`.

Success is HTTP **200**, with rows in **`data.metrics`** and a top-level **`pagination`** object. Response property names are lowercase, e.g. `spend`, `impressions`, `conversion_purchase_clicks`. Many metrics are nullable: preserve null rather than silently treating it as zero.

Integration safeguards (recommendations, not extra API guarantees): request the intended aggregation directly; do not sum unique reach or average CPC/CTR across rows. Keep account, currency, range, time zone, breakdowns, attribution settings, and extraction timestamp attached to each report.

## Currency units

The response schema explicitly describes `spend` as **microcurrency** and `currency` as the account's currency. Do not assume USD or combine different accounts/currencies.

The endpoint prose specifies these conversions:

| Documented metric pattern | Conversion to displayed value |
| --- | --- |
| `SPEND`, `CPC`, `CPV`, `ECPM` | Divide by **1,000,000** |
| `APP_INSTALL*ECPA`, `APP_INSTALL_SKAN*`, `APP_INSTALL*REVENUE`, `CONVERSION*ECPA` | Divide by **1,000,000**, as stated by the page |
| `CONVERSION*TOTAL_VALUE` | Divide by **100** |

The asterisks above are explanatory patterns, **not valid wildcard entries in `fields`**.

Evidence caveat: the prose's broad `APP_INSTALL_SKAN*` rule overlaps count/rate fields in the metric list. Do not mechanically scale every SKAN field merely because its name matches that pattern. Preserve raw values and verify field-specific semantics before normalizing ambiguous fields. No blanket scaling for `AVG_VALUE`, ratios, counts, or custom-event response structures was established by this review.

Sources: [endpoint][report], [metric reference][metrics], [response schema][bundle].

## Attribution and freshness

- Conversion metrics use the **ad account's attribution window**, according to the filter guide. Do not assume a particular click/view window or attempt per-report overrides absent from this request schema.
- `CLICK_ATTRIBUTION_WINDOW` and `VIEW_ATTRIBUTION_WINDOW` are marked **legacy fields**. This review did not establish account-specific windows or attribution type.
- Conversion click/view metrics are attributed conversion counts, not delivery clicks/impressions. Do not equate them to analytics sessions or claim independent deduplicated purchases without verifying the account's measurement semantics.
- `data.conversion_metrics` can select a `conversion_field` and `action_sources` such as `WEBSITE`, `APP`, `PHYSICAL_STORE`, `OTHER`.
- Prefer `data.conversion_custom_events` for custom events: up to **20** entries; exact case-sensitive `name` and `metrics` are required. Each metric requires `metric_type` (`VIEWS`, `CLICKS`, `ECPA`, `TOTAL_VALUE`, `TOTAL_ITEMS`, `AVG_VALUE`, `ROAS`). Empty `action_sources` defaults to `WEBSITE`; action sources are ignored for `ROAS`. Unknown event names return no values. Slot-based `CONVERSION_CUSTOM_EVENT_1_*` through `_20_*` are legacy.
- The endpoint says metrics may take **up to 6 hours** to stabilize. It already describes daily correction of late conversions, while the upcoming-changes guide dates that change to **2026-12-08**. Treat this as a documentation timing discrepancy, not proof of an already deployed behavior on the review date.
- The announced behavior processes current-hour conversions in the current hourly batch and prior-hour/day late arrivals in daily historical refreshes. Previously retrieved totals can change. Re-fetch historical conversion data rather than finalizing it immediately.

Sources: [filters][filters], [endpoint/schema][report], [upcoming changes][changes].

## Pagination

Use literal query syntax such as **`?page.size=1000`**; a returned token parameter is **`page.token`**, not `page_token`, `after`, or `offset`.

The response schema includes nullable `pagination.next_url`, `previous_url`, `page_index`, and `total_count`. Official guidance says to follow the returned full URLs directly and not reconstruct pagination from assumptions about their query strings. Absence/null of `next_url` marks the final page.

For this POST operation, retain the same report body and documented method when requesting subsequent report pages; the inspected prose does not separately describe a method/body transition. That continuation behavior remains **not live tested**. Before sending, validate that a returned URL remains on `https://ads-api.reddit.com/api/v3` and within the intended account/report scope; stop on unexpected destinations or repeated next URLs. Do not use unrestricted redirect following.

Sources: [general pagination][intro], [report query/response schema][bundle].

## Latest notice: effective 2026-12-08

This is a **future effective date** relative to review date 2026-11-18, not evidence that enforcement is already active.

Starting **December 8, 2026**, documented HTTP **400 Bad Request** cases include:

1. `HOUR` breakdown with a range **longer than 7 days**. Any continuous 7-day period is permitted; it is **not limited to the most recent week**. Split longer hourly ranges into requests of 7 days or less, while resolving the endpoint-inclusivity uncertainty before combining boundary rows.
2. More than one of `KEYWORD`, `COMMUNITY` (legacy `SUBREDDIT`), `INTEREST`, `LANGUAGE`.
3. Any of those four combined with `DMA` (`METRO`), `REGION`, `GALLERY_ITEM_ID` (`CAROUSEL_CARD`), `OS_TYPE`, or `COUNTRY`.

The migration guide also says unified app-install fields no longer return data and recommends attribution-source-specific `MMP`, `REDDIT`, or `SKAN` fields. Migrate legacy custom metrics to name-keyed `conversion_custom_events`. Do not assume a field returns useful data merely because it remains in the schema enum.

Sources: [homepage notice](https://ads-api.reddit.com/docs/), [report schema][bundle], [migration guide][changes].

## Rate limiting and error handling

Reporting policy slug: **`ads-reporting`**, documented quota **60 requests / 60 seconds** in the endpoint's expandable Rate Limit section. Endpoint-group quotas are pooled; they apply per authorized application instance/user, not independently to every ad account.

- Inspect **`RateLimit-Policy`** and **`RateLimit`** on responses.
- Documented policy syntax: `"policy-name";q=quota;w=window_seconds`.
- Documented state syntax: `"policy-name";r=remaining;t=seconds_until_reset`; exhausted policy has `r=0` on **429**.
- On 429, pause the affected pool until applicable reset windows permit retry, then use bounded exponential backoff with jitter and a retry cap. Honor `Retry-After` if present, but its presence is **not promised** by the inspected endpoint schema. These retry bounds/jitter are integration recommendations; the docs recommend exponential backoff and graceful 429 handling.
- Avoid bursty pagination/backfills. Cache and stagger requests. Use your configured descriptive User-Agent.

| Status | Documented meaning and safe handling |
| --- | --- |
| 200 | Parse JSON and validate expected `data.metrics` / pagination; an empty result is not an error. |
| 400 | Invalid request. Inspect `error.message` and optional `error.fields[]` (`field`, `message`); fix fields/range/breakdowns instead of retrying unchanged. |
| 401 | Missing/bad bearer token according to docs. Stop and report sanitized evidence to whoever manages credentials/proxy in your setup; do not add credentials or weaken the configured transport. |
| 403 | Insufficient scopes or permissions. Stop and escalate; this alone does not prove a transport failure. |
| 404 | Resource not found; check the intended resource/scope, not guessed account IDs. |
| 429 | Throttled; use rate headers and bounded delayed retries. |
| 5XX | Server error; bounded delayed retry, then escalate persistent failures. |

The error envelope is `{"error":{"message":"...","code":...}}`, with `message` required for most listed error schemas; do not assume every failure, transport error, or 429 has a populated message/code. Preserve HTTP status and sanitized body/headers, never credentials. TLS/proxy failures are transport failures, not zero-performance results; never disable certificate verification or bypass the configured proxy.

Sources: [rate guide][rates], [endpoint errors and rate section][report], [hidden response schema][bundle], [general response types][intro].

## Documentation-confirmed POST example — not executed

There is **no confirmed GET example**. The following is a first-page report POST using the confirmed request shape. It is reporting, not an ad-entity mutation. Replace only the account and two timestamp placeholders. The placeholders specify hourly UTC timestamps; this example intentionally makes no claim about inclusive/exclusive endpoint behavior.

Use your configured authentication setup: with the environment-variable setup,
send `Authorization: Bearer ${REDDIT_ADS_ACCESS_TOKEN}` and never print or log
its value; through a credential-injection proxy, send no credential header at
all — the proxy injects it and overwrites inbound values. Keep the configured
transport unchanged. No authentication setup is included here.

```bash
curl --silent --show-error --fail-with-body \
  --connect-timeout 15 --max-time 120 \
  --request POST \
  --url 'https://ads-api.reddit.com/api/v3/ad_accounts/<AD_ACCOUNT_ID>/reports?page.size=1000' \
  --user-agent '<integration-name>:<version> (by /u/<your-reddit-username>)' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --header "Authorization: Bearer ${REDDIT_ADS_ACCESS_TOKEN}" \
  --data-binary '{
    "data": {
      "starts_at": "<START_YYYY-MM-DDTHH:00:00Z>",
      "ends_at": "<END_YYYY-MM-DDTHH:00:00Z>",
      "time_zone_id": "UTC",
      "breakdowns": ["DATE", "AD_ID"],
      "fields": ["DATE", "AD_ID", "IMPRESSIONS", "CLICKS", "SPEND", "CURRENCY"]
    }
  }'
```

Expected documentation outcome: HTTP 200 JSON containing `data.metrics` and `pagination`, or a documented error status. **Actual outcome: not tested.** This example does not paginate automatically, retry, override transport configuration, follow redirects, or print request headers. It requires a curl version supporting `--fail-with-body`.

## Sources and evidence limits

All sources were retrieved from the official docs site on **2026-11-18**:

- [Get A Report][report] — method, endpoint, units, freshness, request/response statuses.
- [Official page schema bundle][bundle] — hidden `JSON.parse` parameter/body/response definitions for `version-v3/api/get-a-report.api.mdx`, plus the expandable quota. Discovered via the official [main bundle](https://ads-api.reddit.com/docs/assets/js/main.js); asset filenames may change.
- [Reporting metric reference][metrics] — fields and time-zone names.
- [Filter Metrics][filters] — entity filtering and account-level attribution caveat.
- [Add Adaptive Time Zone Parameters][time] — date-breakdown caveat and offset guidance.
- [Upcoming Changes to the Reporting API][changes] — effective date, seven-day hourly restriction, combination limits, metric migration, daily refreshes.
- [Rate Limiting][rates] — grouped quotas, header meanings and retry guidance.
- [API introduction][intro] — pagination, general errors, User-Agent guidance.

Not established: GET compatibility, exact range endpoint inclusivity, account currency/settings, effective deployed limits on a real account, all metric/breakdown compatibility combinations, ambiguous unit patterns, and live pagination behavior. The public docs contain future-facing updates and inconsistencies identified above. Documentation review is **not** a successful live integration test.

[report]: https://ads-api.reddit.com/docs/v3/api/get-a-report
[bundle]: https://ads-api.reddit.com/docs/assets/js/13bd8a14.js
[metrics]: https://ads-api.reddit.com/docs/v3/guides/programs/reporting/metric-reference
[filters]: https://ads-api.reddit.com/docs/v3/guides/programs/reporting/filter-metrics
[time]: https://ads-api.reddit.com/docs/v3/guides/programs/reporting/add-adaptive-time
[changes]: https://ads-api.reddit.com/docs/v3/guides/programs/reporting/upcoming-reporting-api-changes
[rates]: https://ads-api.reddit.com/docs/v3/guides/quick-start/rate-limiting
[intro]: https://ads-api.reddit.com/docs/v3/api/reddit-advertising-api
