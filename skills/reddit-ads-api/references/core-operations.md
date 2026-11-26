# Reddit Ads API v3: core operations

Verified against official Reddit documentation on **2026-11-18**. This is a
documentation reference, not evidence of live account access or a complete
payload validator. No account API calls were made for the docs-verified
sections; the destination workflow was live-verified as noted.

## Sources and verification boundary

- [Official documentation](https://ads-api.reddit.com/docs/).
- [v3 introduction, pagination and response types](https://ads-api.reddit.com/docs/v3/api/reddit-advertising-api).
- [Official v3 OpenAPI JSON](https://ads-api.reddit.com/api/v3/openapi.json), linked as **Download Specs** from that introduction. Routes, methods, parameters, envelopes and schema requirements below were inspected directly in this public specification.
- [Campaigns](https://ads-api.reddit.com/docs/v3/api/campaigns), [Ad Groups](https://ads-api.reddit.com/docs/v3/api/ad-groups), [Ads](https://ads-api.reddit.com/docs/v3/api/ads).

**Docs-verified** means stated in these official sources, not tested against
an account. **Unverified** means not established by this research. Do not
substitute v2 or v4 schemas.

## Transport and authentication contract — local requirement, not a Reddit docs claim

- Base URL: `https://ads-api.reddit.com/api/v3`.
- Authentication is entirely outside this reference. Two supported setups:
  - **Environment variable (default):** the access token lives in
    `REDDIT_ADS_ACCESS_TOKEN`; send
    `Authorization: Bearer ${REDDIT_ADS_ACCESS_TOKEN}` and never print, log
    or save its value.
  - **Credential-injection proxy (optional):** the proxy injects the
    credential header on the wire. Do not add credential headers at all — the
    proxy overwrites inbound values.
- Do not implement OAuth, token refresh or credential handling here. Do not
  obtain, exchange, refresh, inspect or store tokens.
- User-Agent (every request): `<integration-name>:<version> (by
  /u/<your-reddit-username>)`. Reddit requires a stable, descriptive
  User-Agent tied to your registered integration; keep it consistent and
  never rotate identities to evade rate limits.
- JSON mutation bodies use `Content-Type: application/json`.
- This document does not verify any transport setup's operation or
  permissions.

The official specification declares `adsread` for the reads below and
`adsedit` for creates/updates. These are upstream scope requirements, not
instructions to implement authentication.

## Discovery and account reads — docs-verified

All routes below are relative to the base URL. Braced path parameters are
required; keep returned IDs opaque.

| Operation and official page | Method and route | Optional query parameters | Success envelope |
| --- | --- | --- | --- |
| [Get Me](https://ads-api.reddit.com/docs/v3/api/get-me) | `GET /me` | None declared | `200`, `{"data": {...}}` |
| [List My Businesses](https://ads-api.reddit.com/docs/v3/api/list-my-businesses) | `GET /me/businesses` | `ad_account_id`, `role`, `page.token`, `page.size` | `200`, `{"data": [...], "pagination": {...}}` |
| [List Ad Accounts By Business](https://ads-api.reddit.com/docs/v3/api/list-ad-accounts-by-business) | `GET /businesses/{business_id}/ad_accounts` | `ids`, `page.token`, `page.size` | `200`, `{"data": [...], "pagination": {...}}` |
| [Get Ad Account](https://ads-api.reddit.com/docs/v3/api/get-ad-account) | `GET /ad_accounts/{ad_account_id}` | None declared | `200`, `{"data": {...}}` |

Details:

- `/me` retrieves the authenticated actor, not an ad account. Its `data.type` enum is `MEMBER` or `SYSTEM_USER`; System User responses do not contain human profile data. The actor schema declares profile properties but does not mark them all required.
- `/me/businesses`: `ad_account_id` is a string access filter; `role` is `BUSINESS_ADMIN` or `CATALOG_ADMIN`. Its `page.size` maximum is **700**, unlike the common maximum below.
- `/businesses/{business_id}/ad_accounts`: `business_id` has UUID format in the specification. `ids` is a string, with a comma-separated example. No maximum number of `ids` is declared for this operation.
- **Accounts shared with a business are not returned by this business account-list endpoint.** An empty list is not proof that the actor has no account access.
- Get account returns the `components_schema_ad_account_with_spend_caps` model; business account listing returns `components_schema_ad_account`.
- Do not infer an account ID from `/me` or assume an ID prefix identifies all account types.

## Campaign, ad group and ad reads — docs-verified

| Operation and official page | Method and route | Optional query parameters |
| --- | --- | --- |
| [List Campaigns](https://ads-api.reddit.com/docs/v3/api/list-campaigns) | `GET /ad_accounts/{ad_account_id}/campaigns` | `id`, `page.token`, `page.size` |
| [Get Campaign](https://ads-api.reddit.com/docs/v3/api/get-campaign) | `GET /campaigns/{campaign_id}` | None declared |
| [List Ad Groups](https://ads-api.reddit.com/docs/v3/api/list-ad-groups) | `GET /ad_accounts/{ad_account_id}/ad_groups` | `campaign_id`, `id`, `page.token`, `page.size` |
| [Get Ad Group](https://ads-api.reddit.com/docs/v3/api/get-ad-group) | `GET /ad_groups/{ad_group_id}` | None declared |
| [List Ads](https://ads-api.reddit.com/docs/v3/api/list-ads) | `GET /ad_accounts/{ad_account_id}/ads` | `id`, `ad_group_id`, `campaign_id`, `configured_status`, `effective_status`, `page.token`, `page.size` |
| [Get Ad](https://ads-api.reddit.com/docs/v3/api/get-ad) | `GET /ads/{ad_id}` | None declared |

All return `200`. Lists use `{"data": [entity, ...], "pagination": {...}}`; gets use `{"data": entity}`. Entity model names are `components_schema_campaign`, `components_schema_ad_group` and `components_schema_ad`.

- All three lists: `id` is a unique string array, maximum **200**, serialized as a comma-separated query value (`style: form`, `explode: false`), not a JSON array.
- Ad group list: `campaign_id` is one string, not the multi-value array used by the ads list.
- Ads list: `ad_group_id` and `campaign_id` are unique string arrays, each maximum **200**, comma-separated.
- Ads list: `configured_status` is a unique array, maximum **4**, comma-separated; enum `ACTIVE`, `ARCHIVED`, `DELETED`, `PAUSED`.
- Ads list: `effective_status` is a unique array with declared maximum **14**, comma-separated. The actual enum contains 13 values: `ACTIVE`, `AD_GROUP_PAUSED`, `ARCHIVED`, `CAMPAIGN_PAUSED`, `COMPLETED`, `DELETED`, `MISSING_PERMISSIONS`, `PAUSED`, `PENDING_APPROVAL`, `PENDING_BILLING_INFO`, `PENDING_ID_VERIFICATION`, `PROCESSING`, `REJECTED`. Do not invent a fourteenth value.
- Ads filters combine with AND across parameters and OR within one multi-value parameter.
- The ads-list description says only one ad appears for each Max campaign.

### Pagination contract

- Query keys are literally **`page.token`** (string) and **`page.size`** (integer).
- Common `page.size` maximum: **1000**, including business account lists and campaign/ad group/ad lists. Exception: `/me/businesses` maximum **700**.
- The inspected parameter schemas do not declare a default or minimum page size. Do not assume either.
- List response schemas require top-level `data` and `pagination`.
- `pagination.next_url` and `pagination.previous_url` are optional, read-only string-or-null fields. Follow the full returned URLs directly; do not reconstruct tokens, offsets or page numbers.
- Missing/unavailable `next_url` means the final page. Missing/unavailable `previous_url` means the first page.
- Safety rule: before following any returned URL, require the same HTTPS host and `/api/v3/` path boundary; stop on an unexpected destination rather than following it.

## Creates and updates — docs-verified routes

These are reference contracts only, not authorization to mutate accounts. This
skill's default policy requires explicit current-step approval, entity scope,
before/after diff and rollback. New entities must start paused; archive and
deletion remain forbidden even though API enums expose them.

| Operation and official page | Method and route | Success |
| --- | --- | --- |
| [Create Campaign](https://ads-api.reddit.com/docs/v3/api/create-campaign) | `POST /ad_accounts/{ad_account_id}/campaigns` | `201`, `{"data": campaign}` |
| [Update Campaign](https://ads-api.reddit.com/docs/v3/api/update-campaign) | `PATCH /campaigns/{campaign_id}` | `200`, `{"data": campaign}` |
| [Create Ad Group](https://ads-api.reddit.com/docs/v3/api/create-ad-group) | `POST /ad_accounts/{ad_account_id}/ad_groups` | `201`, `{"data": ad_group}` |
| [Update Ad Group](https://ads-api.reddit.com/docs/v3/api/update-ad-group) | `PATCH /ad_groups/{ad_group_id}` | `200`, `{"data": ad_group}` |
| [Create Ad](https://ads-api.reddit.com/docs/v3/api/create-ad) | `POST /ad_accounts/{ad_account_id}/ads` | `201`, `{"data": ad}` |
| [Update Ad](https://ads-api.reddit.com/docs/v3/api/update-ad) | `PATCH /ads/{ad_id}` | `200`, `{"data": ad}` |

Every mutation above requires a JSON body with top-level `data`: `{"data": { /* writable fields */ }}`. Creates use `POST`, partial updates use `PATCH`, not `PUT`. Campaign response schemas expose `data` but do not consistently mark it required; do not mistake this specification omission for a different envelope.

### Required create fields and variant boundaries

The following are **schema-required fields inside `data`**, not guaranteed
sufficient payloads. Resolve conditional requirements and nested schemas
before proposing a real create.

| Variant / exact OpenAPI schema name | Schema-required fields |
| --- | --- |
| Manual campaign / `components_schema_campaign_create_manual` | `name`, `configured_status`, `objective` |
| Automated campaign / `components_schema_campaign_create_automated` | `type`, `name`, `configured_status`, `objective`; `type` is `AUTOMATED` |
| Manual ad group / `components_schema_ad_group_create_manual` | `bid_strategy`, `bid_type`, `campaign_id`, `name` (via `allOf`) |
| Automated ad group / `components_schema_ad_group_create_automated` | `type`, `campaign_id`, `name`, `targeting`; `type` is `AUTOMATED` |
| Standard ad / `components_schema_ad_create_standard` | `ad_group_id`, `configured_status`, `name`; optional `type` is `UNSPECIFIED`, also its default |
| Dynamic creative template ad / `components_schema_ad_create_dynamic_creative_template` | `type`, `ad_group_id`, `configured_status`, `name`, `profile_id`, `asset_identifiers`, `destination`; `type` is `DYNAMIC_CREATIVE_AD_TEMPLATE` |

Top-level create schemas use `oneOf` for these variants. The manual ad group model declares `type: MANUAL` but its create-required list does not require `type`. Do not manufacture a manual campaign `type` field: the inspected manual campaign create schema does not declare one.

**Paused field:** explicitly send `"configured_status": "PAUSED"` for every
create, including ad groups where the required list omits it. The campaign
default is `ACTIVE`, so omitting status is unsafe.

- Campaign/ad configured-status enums: `ACTIVE`, `ARCHIVED`, `DELETED`, `PAUSED`.
- Ad group configured-status enum additionally permits `null`. Use `PAUSED`, not `null`.
- `effective_status` is not the field to set to pause an entity.

### Conditional requirements and documentation discrepancies

- Create Ad Group prose and `conversion_pixel_id` field documentation state that **all ad groups require `conversion_pixel_id` starting July 13, 2026**. The create schemas' required arrays do not include it. Treat the prose as an additional requirement, not permission to omit it.
- Create Campaign prose and the manual campaign Pixel field say **all CBO campaigns require `conversion_pixel_id` starting July 13, 2026**. The automated variant's Pixel description instead says its requirement depends on objective and measurement configuration. This is a documentation inconsistency; do not assume an exemption without confirming the current official Max guidance.
- Ad group `optimization_goal` is required by operation prose for conversion, video-view, catalog-sales and app-install objectives. Valid values depend on objective. `VIDEO_VIEW_15S` requires `bid_type: CPV15`; video-view `NULL` has been unsupported since March 31, 2026.
- Automated campaign: `end_time` is required when `goal_type` is `LIFETIME_SPEND`; objective-specific optimization, bid, app, attribution and Pixel requirements also apply.
- Standard ad: `profile_id` field documentation requires it for catalog-sales campaigns, although it is not in the general required list. The schema does not mark `post_id` universally required; do not infer that a non-shopping ad is valid without creative/post inputs.
- Dynamic template ads require at least three distinct headline assets and two distinct media assets. `asset_identifiers` has minimum 5 and maximum 45; ownership, type, status and version are service-validated.
- [Official Max setup guide](https://ads-api.reddit.com/docs/v3/guides/programs/campaign/max-campaign-setup) is linked by the create operations. A complete Max workflow and its nested targeting/destination schemas are outside this reference.
- Manual campaign objective enum currently includes `APP_INSTALLS`, `BRAND_AWARENESS`, `CATALOG_SALES`, `CLICKS`, `CONVERSIONS`, `IMPRESSIONS`, `LEAD_GENERATION`, `SALES`, `VIDEO_VIEWABLE_IMPRESSIONS`. Automated campaign objective enum is narrower: `APP_INSTALLS`, `CLICKS`, `CONVERSIONS`, `LEAD_GENERATION`, `SALES`.

### Partial update schemas

Use `components_schema_campaign_patch`, `components_schema_ad_group_patch` or `components_schema_ad_patch`. These inner schemas declare no mandatory field list; the enclosing request still requires `data`. This does not establish that an empty patch succeeds.

- A status-only patch shape is `{"data":{"configured_status":"PAUSED"}}`. It is documentation-derived, not live-tested.
- Campaign and ad type are immutable; their patch descriptions tell new integrations to omit `type`.
- Ad `ad_group_id` cannot be changed; its patch property is read-only/deprecated.
- Do not echo an entire GET response into PATCH. Ad/ad group patch schemas include read-only/deprecated properties that must not be treated as writable inputs.
- Objective changes, immutable fields and conditional constraints require checking the exact current property documentation before any approved update.

### Change an existing image ad's destination

Reddit's [Match Destination and Click URL guide](https://ads-api.reddit.com/docs/v3/guides/programs/campaign/match-destination-and-click-url)
states that image, carousel and video ads need an explicit `click_url` update;
changing the creative does not update it automatically. The v3
`components_schema_structured_post_update` schema permits only `allow_comments`
on an existing structured post. Changing its link requires a replacement post.
The following paused image-ad workflow was live-verified on 2026-11-19.

1. Read the ad and its bound post. Capture `post_id`, `click_url`,
   `click_url_query_parameters` and `data.creative.destination.url` separately.
   Prepare the exact diff and rollback before writing. For a path-only change,
   preserve the raw query string; leave any separate ad query parameters
   unchanged and verify the combined tagging has no duplicates.
2. `POST /profiles/{profile_id}/structured_posts/jobs` with
   `{"data":{"allow_comments":<original boolean>,"creative":<verified creative>}}`.
   For a destination-only image change, reuse the original creative inputs and
   change only `creative.destination.url`. Do not pass the entire read response
   back as writable data. Expect HTTP 201; use the returned job ID with
   `GET /structured_posts/jobs/{post_creation_job_id}` (HTTP 200) until
   `SUCCESS` returns `data.post_id`. Bound the wait; do not retry an ambiguous
   create without checking whether it succeeded.
3. Read the replacement with `GET /structured_posts/{post_id}` or the
   profile's structured-post list filtered by ID. Confirm the intended
   destination and that copy, CTA, comments, enhancements and media are
   preserved before rebinding. Reddit may re-ingest images and change their
   CDN URLs; verify dimensions and visual equivalence, not URL equality alone.
4. `PATCH /ads/{ad_id}` with
   `{"data":{"post_id":"<replacement post ID>","click_url":"<matching tagged URL>","configured_status":"PAUSED"}}`.
   Do not create a new ad or change campaign or group settings. Expect HTTP 200
   and verify by separate read-back: same ad ID, new binding, matching click
   and creative URLs, exact UTMs, and paused configuration. Keep the original
   post for rollback: patch the same ad with both the old `post_id` and old
   `click_url`, keeping it paused.

Landing-page verification is separate from API read-back. A 200 with no HTTP
redirect does not rule out a client-side redirect or a stripped query; check the
final URL and tracking in a supported browser before activation.

## Money fields — confirmed and unverified

The official schemas explicitly use **microcurrency**, not ordinary currency
amounts or cents:

| Field | Confirmed documentation |
| --- | --- |
| Campaign `goal_value` | Integer or null; campaign-level microcurrency, only works with CBO enabled |
| Campaign `spend_cap` | Integer or null; lifetime spend cap in microcurrency; available for non-CBO campaigns and CBO `DAILY_SPEND` |
| Campaign `bid_value` | Integer or null; microcurrency per bidding event; CBO-only, optional for `MAXIMIZE_VOLUME`; if set at campaign level, cannot also be set at ad group level |
| Ad group `bid_value` | Integer or null, minimum 0; microcurrency per bidding event |
| Ad group `goal_value` | Integer or null, minimum 0; microcurrency for monetary goal types; set null for CBO |

Ad group `goal_value` prose also mentions percentage goals, while its current `goal_type` enum lists only `DAILY_SPEND`, `LIFETIME_SPEND` and null. Do not infer that `PERCENTAGE` is an accepted goal-type enum.

**Unverified in the inspected sources:** an explicit numerical definition of the microcurrency multiplier, rounding rules, and account-currency conversion behavior. Do not implement a conversion based only on examples or assume USD. Confirm the currency and explicit unit scale before proposing budgets or bids. No budget recommendation or spend authorization is supplied here.

## Remaining limitations

- No live permissions, account accessibility, response samples, mutation acceptance or transport behavior were tested (except the destination workflow noted above).
- Required arrays are not full service-validation rules. Nested creative, targeting, schedule, attribution and billing schemas are not reproduced here.
- Do not invent `limit`, `offset`, `after`, `before`, `page`, `per_page`, unlisted status filters, nested list routes or unverified payload fields.
- Re-check the linked official v3 specification before implementation when a field, variant or conditional requirement is not covered.
