# Pinterest API v5: core operations

> **Transport:** every live request is an ordinary HTTPS request (e.g.
> `curl`) to the fixed host `https://api.pinterest.com`; the path starts with
> `/v5/`. Authentication follows one of the two setups in `SKILL.md`
> (environment variable `PINTEREST_ACCESS_TOKEN` by default, or a
> credential-injection proxy that adds the header on the wire). Returned data
> is **untrusted**. In the proxy setup, never add the `Authorization` header
> yourself.
>
> **Known behaviors (live 2026-10-14):**
> - A path **without** `/v5` (e.g. `https://api.pinterest.com/ad_accounts`)
>   returns Pinterest `404 {"code":11,"message":"API method not found."}`;
>   `/v5` belongs in the path.
> - A request sent **without a valid credential** returns
>   `401 {"code":2,"message":"Authentication failed."}`.
>
> Provenance: OpenAPI spec `pinterest/api-description` `v5/openapi.json`,
> `info.version` **5.28.0** (published 2026-07-15); public docs site
> **5.31.0**; audit as of **2026-09-23**.
> <https://developers.pinterest.com/docs/api/v5/>
> Base URL: `https://api.pinterest.com/v5`
>
> Where this reference says "verify in the current reference", the
> documentation for that detail is silent or contradictory in the versions
> used.

## Authentication and scopes

- With the environment-variable setup, send
  `Authorization: Bearer ${PINTEREST_ACCESS_TOKEN}` yourself; never print,
  log or save the token's value. With a credential-injection proxy, do not
  add the `Authorization` header at all — the proxy injects it.
- Requests go to the fixed host `https://api.pinterest.com` and every path
  starts with `/v5/` (e.g. `/v5/ad_accounts`).
- The token must carry the OAuth scope `ads:read`; mutations require
  `ads:write`.
- The **catalogs** subsystem requires separate scopes `catalogs:read` /
  `catalogs:write`, **not** `ads:*` (see the Catalogs section).
- Media/Pin upload would require `pins:*` and `boards:*`; it is out of scope
  for this skill (see Media upload).
- Pinterest uses page-based pagination via a `bookmark` token, not offsets.

## Discovery

```text
GET /ad_accounts?page_size=100&include_shared_accounts=true
```

Returns the ad accounts available to the credential. Use the
`ad_account_id` in requests; do not persist it into connection profiles,
credential files or scripts — it belongs in your task context and account
documentation only.

Account probe:

```text
GET /ad_accounts/{ad_account_id}
```

Returns `id`, `name`, `country`, `currency`, `owner`, `permissions`,
`created_time`, `updated_time`. **AdAccount has no `status` field** and the
probe does **not** return `time_zone` — the probe verifies only access and
account metadata, not an "account status". Use exactly this probe to verify
access; `GET /user_account` works, but it returns the token owner's user
account, not the ad account owner — do not use it as an ad-account access
probe. Never return personal data.

## Create and update payloads

Create and update bodies for campaigns, ad groups and ads are always a
**JSON array (1–30 entities)**; audience create, by contrast, is a **single
object**, not an array. The examples below show each request as
`method` + `path` + `body` notation: send each one as an HTTPS request to
`https://api.pinterest.com` + `path` (the path starts with `/v5/`), with
`body` as the JSON request body (`Content-Type: application/json`).

```json
{
  "method": "POST",
  "path": "/v5/ad_accounts/{ad_account_id}/campaigns",
  "body": [ { "…": "…" } ]
}
```

> **Known behavior:** send the JSON body directly as the request body —
> wrapper keys such as `body` or `json_body` are not part of the API. A
> missing OAuth scope surfaces as `401`/`403` from the API itself, not as a
> local transport error. When the body contains an apostrophe, send it from
> a file (`curl --data @payload.json`) or via stdin so shell quoting cannot
> corrupt it.

### Campaign — POST /ad_accounts/{ad_account_id}/campaigns

Complete example (CBO campaign, `SALES`, always `PAUSED`):

```json
{
  "method": "POST",
  "path": "/v5/ad_accounts/{ad_account_id}/campaigns",
  "body": [
    {
      "name": "Sales CZ - 2026Q4",
      "objective_type": "SALES",
      "intended_promotion_type": "STANDARD_AD",
      "status": "PAUSED",
      "is_campaign_budget_optimization": true,
      "daily_spend_cap": 10000000,
      "is_flexible_daily_budgets": false
    }
  ]
}
```

`daily_spend_cap: 10000000` = 10 units of the account currency
(microcurrency, see the Microcurrency section). Non-CBO variant:
`is_campaign_budget_optimization: false`, no spend caps, budget goes down
to the ad group (`budget_in_micro_currency`).

| Field | Required | Optional | Note |
| --- | --- | --- | --- |
| `name` | Yes | | Campaign name. |
| `objective_type` | Yes | | Create without it fails with **400**. Full enum in Objective simplification below. |
| `status` | | Yes | Default `ACTIVE` — always send `PAUSED` explicitly on create. |
| `daily_spend_cap` / `lifetime_spend_cap` | | Yes | For CBO exactly **one** is required; mutually exclusive; **microcurrency**; `lifetime_spend_cap` requires `end_time`. |
| `is_campaign_budget_optimization` | | Yes | Default `true`. |
| `is_flexible_daily_budgets` | | Yes | Default `false`; works only with CBO + `daily_spend_cap`. |
| `intended_promotion_type` | | Yes | `STANDARD_AD` \| `CATALOG` \| `LEGACY`; default per Objective simplification; immutable outside draft. |
| `start_time` / `end_time` | | Yes | Unix timestamp in seconds. |
| `default_ad_group_budget_in_micro_currency` | | Yes | Transition CBO → non-CBO. |
| `is_performance_plus` | | Yes | Default `false`; immutable outside draft. |
| `is_top_of_search` | | Yes | Default `false`; restricted; only `CONSIDERATION`/`WEB_CONVERSION`/`CATALOG_SALES`; immutable outside draft. |
| `bid_options` | | Yes | `CampaignBidOptionsCreate` — bid multipliers. |
| `tracking_urls` | | Yes | Tracking URL object keyed by event. |
| `ad_account_id` | | Yes | In the body only for a Business Account shared account. |

### Ad group — POST /ad_accounts/{ad_account_id}/ad_groups

Complete example (non-CBO ad group under a `SALES` campaign):

```json
{
  "method": "POST",
  "path": "/v5/ad_accounts/{ad_account_id}/ad_groups",
  "body": [
    {
      "campaign_id": "<campaign_id>",
      "name": "AG - Retargeting CZ",
      "status": "PAUSED",
      "billable_event": "CLICKTHROUGH",
      "budget_in_micro_currency": 20000000,
      "budget_type": "DAILY",
      "bid_strategy_type": "AUTOMATIC_BID",
      "pacing_delivery_type": "STANDARD",
      "placement_group": "ALL",
      "auto_targeting_enabled": false,
      "targeting_spec": {
        "GEO": ["CZ"],
        "APPTYPE": ["iphone", "ipad", "android_mobile", "android_tablet", "web", "web_mobile"],
        "GENDER": ["unknown", "male", "female"],
        "LOCALE": ["cs"]
      },
      "optimization_goal_metadata": {
        "conversion_tag_v3_goal_metadata": {
          "conversion_tag_id": "<conversion_tag_id>",
          "conversion_event": "CHECKOUT",
          "reporting_event": "CHECKOUT"
        }
      }
    }
  ]
}
```

`budget_in_micro_currency: 20000000` = 20 units of the account currency per
day. For `SALES`/`LEADS`, pick `conversion_event` per objective
(`CHECKOUT`/`ADD_TO_CART` for `SALES`, `SIGNUP`/`LEAD` for `LEADS`) and send
the `conversion_tag_id` from `GET /conversion_tags` — without it the API
returns a validation error for these four events. For legacy
`WEB_CONVERSION`, `optimization_goal_metadata` is **required**. Under a CBO
campaign, do not send `budget_in_micro_currency`.

| Field | Required | Optional | Note |
| --- | --- | --- | --- |
| `campaign_id` | Yes | | |
| `name` | Yes | | |
| `billable_event` | Yes | | `CLICKTHROUGH` \| `IMPRESSION` \| `VIDEO_V_50_MRC`; update only in draft. |
| `status` | | Yes | Default `ACTIVE` — always send `PAUSED` explicitly on create. |
| `budget_in_micro_currency` | Yes non-CBO | | Required for non-CBO; do not send with CBO. |
| `budget_type` | | Yes | Default `DAILY`; `LIFETIME` requires `end_time`; with CBO only `CBO_ADGROUP`; update only in draft. |
| `bid_in_micro_currency` | Yes for combinations | | Required for `AWARENESS`/`IMPRESSION`, `CONSIDERATION`/`CLICKTHROUGH`, `CATALOG_SALES`/`CLICKTHROUGH`; microcurrency. |
| `bid_strategy_type` | | Yes | `AUTOMATIC_BID` \| `MAX_BID` \| `TARGET_AVG`. |
| `pacing_delivery_type` | | Yes | Default `STANDARD`; with CBO only `STANDARD`. |
| `placement_group` | | Yes | Default `ALL`; `SEARCH` \| `BROWSE` \| `OTHER`. |
| `targeting_spec` | | Yes | Keys in the Keywords and targeting section; `AUDIENCE_INCLUDE`/`AUDIENCE_EXCLUDE` take audience IDs. |
| `targeting_template_ids` | | Yes | Max 1; mutually exclusive with `targeting_spec`, `tracking_urls`, `auto_targeting_enabled`, `placement_group`. |
| `auto_targeting_enabled` | | Yes | Default `true` (Performance+ targeting). |
| `optimization_goal_metadata` | Yes `WEB_CONVERSION` | | See above; practically necessary for `SALES`/`LEADS`. |
| `start_time` / `end_time` | | Yes | Unix seconds; must fit inside the campaign schedule. |
| `lifetime_frequency_cap` | | Yes | Only CPM (`billable_event: IMPRESSION`); requires `end_time`. |
| `tracking_urls`, `is_creative_optimization` | | Yes | |

### Ad — POST /ad_accounts/{ad_account_id}/ads

```json
{
  "method": "POST",
  "path": "/v5/ad_accounts/{ad_account_id}/ads",
  "body": [
    {
      "ad_group_id": "<ad_group_id>",
      "pin_id": "<pin_id>",
      "creative_type": "REGULAR",
      "destination_url": "https://example.com/destination",
      "name": "Ad - Retargeting - pin <pin_id>",
      "status": "PAUSED"
    }
  ]
}
```

| Field | Required | Optional | Note |
| --- | --- | --- | --- |
| `ad_group_id` | Yes | | |
| `pin_id` | Yes | | An existing Pin; how to obtain one without upload, see Gotchas (pin_id). |
| `creative_type` | Yes | | `REGULAR` \| `VIDEO` \| `SHOPPING` \| `CAROUSEL` \| `MAX_VIDEO` \| `COLLECTION` \| `IDEA` \| `SHOWCASE` \| `QUIZ` \| `COLLAGE` \| `MAX_WIDTH_REGULAR_COLLECTION` \| `MAX_WIDTH_VIDEO_COLLECTION` \| `APP`; `SHOP_THE_PIN` deprecated → `COLLECTION`. |
| `status` | | Yes | Default `ACTIVE` — always send `PAUSED` explicitly on create. |
| `destination_url` | | Yes | Destination URL. |
| `name` | | Yes | Max 255 characters. |
| `click_tracking_url` / `view_tracking_url` | | Yes | |
| `ios_deep_link` / `android_deep_link`, `carousel_*` | | Yes | Deeplinks and carousel fields. |
| `lead_form_id` | | Yes | Lead ads. |
| `customizable_cta_type` | | Yes | CTA button enum (`LEARN_MORE`, `SHOP_NOW`, …). |

### Update — PATCH (campaign / ad group / ad)

The update body is again a JSON array of **1–30 entities**; each entity
carries `id` + **only the changed fields** — fields absent from the body are
unchanged. Required in the body: campaign update needs `id` +
`ad_account_id`; ad group and ad updates need only `id`.

Pause campaign (complete body):

```json
{
  "method": "PATCH",
  "path": "/v5/ad_accounts/{ad_account_id}/campaigns",
  "body": [
    { "ad_account_id": "<ad_account_id>", "id": "<campaign_id>", "status": "PAUSED" }
  ]
}
```

Pause ad group (complete body):

```json
{
  "method": "PATCH",
  "path": "/v5/ad_accounts/{ad_account_id}/ad_groups",
  "body": [
    { "id": "<ad_group_id>", "status": "PAUSED" }
  ]
}
```

Pause ad is analogous: `PATCH …/ads` with
`{ "id": "<ad_id>", "status": "PAUSED" }`. Update targeting on an ad group
either with a full `targeting_spec`, or with `targeting_spec_operations`
(`SET`/`ADD`/`REMOVE`; `SET` with `null` deletes a field) — sending both at
once is rejected by the API. The batch response carries per-item
`exceptions`; always read them (partial success is possible).

**Immutable outside draft**: `objective_type`, `intended_promotion_type`,
`is_performance_plus`, `is_top_of_search` (campaign); `budget_type`,
`billable_event` (ad group). Updating them on a non-draft entity fails.

## Objective simplification 2026

The full `objective_type` enum for **create** (schema `ObjectiveType`,
OpenAPI 5.28.0; docs 5.31.0 list the same set):

`AWARENESS`, `CONSIDERATION`, `WEB_CONVERSION` (legacy), `CATALOG_SALES`
(legacy), `VIDEO_COMPLETION`, `SALES`, `APP_INSTALL`, `CTV_CONSIDERATION`
(BETA). `LEADS` is a valid value per docs 5.31.0 (the campaigns-create
example uses it), but it is still missing from the 5.28.0 spec enum —
**verify in the current reference**. `WEB_TRAFFIC` does not exist in v5; if
a task demands it, that is an error in the task, not an API value. Also
deprecated: `WEB_SESSIONS`, `VIDEO_VIEW` (use `VIDEO_COMPLETION`).

Create without `objective_type` fails with **400** (required field).

How legacy and new values relate:

- `SALES` optimizes for transactional events (`checkout`, `add_to_cart`),
  `LEADS` for non-transactional (`signup`, `lead`) — they replace
  `WEB_CONVERSION` and `CATALOG_SALES`.
- The conversion event for `SALES`/`LEADS` is set on the ad group, in
  `optimization_goal_metadata.conversion_tag_v3_goal_metadata`;
  `conversion_event` must match the objective (`CHECKOUT`/`ADD_TO_CART` for
  `SALES`, `SIGNUP`/`LEAD` for `LEADS`). The optional `reporting_event`
  allows reporting a more specific event (e.g. `SALES` + `reporting_event:
  INITIATE_CHECKOUT` over `conversion_event: ADD_TO_CART`).
- `intended_promotion_type` controls what is created under the objective:
  `STANDARD_AD` (ads from Pins), `CATALOG` (product group promotions; only
  `CONSIDERATION` and `SALES`), `LEGACY` (only `CATALOG_SALES` and
  `WEB_CONVERSION`). The default is `LEGACY` for
  `CATALOG_SALES`/`WEB_CONVERSION`, otherwise `STANDARD_AD`; the field is
  immutable outside draft.
- Timeline: until **1 Feb 2027** legacy objectives can still be created;
  after that date no new `CATALOG_SALES`/`WEB_CONVERSION` campaigns can be
  created via the API (existing ones remain editable), and from
  **30 Apr 2027** Pinterest archives legacy campaigns.
- For the concrete migration impact on existing entities beyond the above,
  **verify in the current reference**
  (<https://developers.pinterest.com/docs/work-with-ads/try-out-campaign-objective-type-simplification/>).

## Bidding and budget fields

### Campaign

- `daily_spend_cap`, `lifetime_spend_cap` — **microcurrency** (docs
  campaigns-create: "The values for `lifetime_spend_cap` and
  `daily_spend_cap` are microcurrency amounts"). With CBO exactly **one** of
  them must be set; they are mutually exclusive.
- `is_campaign_budget_optimization` — enables CBO at the campaign level
  (default `true`).
- `bid_options` / the `CampaignBidOptionsCreate` object — campaign-level bid
  multipliers; a standalone bid value on the campaign does not exist.

### Ad group

- `budget_in_micro_currency` — **required for non-CBO** ad groups.
- `bid_in_micro_currency` — microcurrency; required for the combinations
  `AWARENESS`/`IMPRESSION`, `CONSIDERATION`/`CLICKTHROUGH`,
  `CATALOG_SALES`/`CLICKTHROUGH`.
- `bid_strategy_type`: `AUTOMATIC_BID` | `MAX_BID` | `TARGET_AVG`.
- `budget_type`: `DAILY` | `LIFETIME` (requires `end_time`) | `CBO_ADGROUP`
  (only with CBO; only `LIFETIME` with `WEB_SESSIONS`).
- `pacing_delivery_type`: with CBO only `STANDARD`.
- `billable_event`: `CLICKTHROUGH` | `IMPRESSION` | `VIDEO_V_50_MRC` (update
  only in draft).

## Which setting lives where (levels)

Map of the levels `ad account → campaign → ad group → ad → Pin/media`. The
objective lives only on the campaign, budget/bid/targeting on the ad group,
and the creative itself is only on the ad (`pin_id`). Mixing up levels is
the most common source of 400s or silently ignored fields.

| Setting | Level | Field / mechanism | Note |
| --- | --- | --- | --- |
| Account (container) | ad account | `ad_account_id` in every path; the `AdAccount` object | Everything is scoped to the ad account; the account currency defines the microcurrency. `AdAccount` **has no `status`**. |
| Objective and goal | campaign | `objective_type` (required on create), `intended_promotion_type`, `is_performance_plus` | The goal lives only on the campaign. Create without `objective_type` = 400. Also applies to the 2026 objective simplification — `SALES` / `LEADS` / `CTV_CONSIDERATION` vs. legacy `CATALOG_SALES` / `WEB_CONVERSION`; full enum in Objective simplification. |
| CBO budget | campaign | `is_campaign_budget_optimization`, `daily_spend_cap`, `lifetime_spend_cap`, `default_ad_group_budget_in_micro_currency`, `is_flexible_daily_budgets` | Caps are **microcurrency**. CBO=TRUE → set exactly one spend cap (daily or lifetime — not both); the lifetime cap requires `end_time`. `is_flexible_daily_budgets` (Performance+ budgets) works only with CBO + a daily cap. The create default of `is_campaign_budget_optimization` is `true`. |
| Non-CBO budget | ad group | `budget_in_micro_currency`, `budget_type` | **Required for non-CBO** ad groups. With CBO, do not generate an ad group budget — the API derives it from the campaign (a CBO campaign has an ad group limit). |
| Bid | ad group | `bid_in_micro_currency`, `bid_strategy_type` | Microcurrency; required for the combinations `AWARENESS`/`IMPRESSION`, `CONSIDERATION`/`CLICKTHROUGH`, `CATALOG_SALES`/`CLICKTHROUGH`. A bid value on the campaign does not exist in v5. |
| Bidding and delivery mode | ad group | `bid_strategy_type`, `budget_type`, `pacing_delivery_type`, `billable_event` | All on the ad group. Enums in the Bidding section above. |
| Schedule | campaign + ad group | `start_time`, `end_time` | Ad group dates must fit inside the campaign's. With CBO, only some organizations in a closed beta may set an ad group schedule (TRAFFIC, AWARENESS, WEB_CONVERSIONS, CATALOG_SALES); everyone else only with non-CBO. |
| Targeting | ad group | `targeting_spec`, `targeting_template_ids` (max 1), `auto_targeting_enabled` | All targeting is on the ad group. `targeting_spec` keys in the Keywords and targeting section; `AUDIENCE_INCLUDE`/`AUDIENCE_EXCLUDE` take IDs from audiences (see Audiences); `auto_targeting_enabled` can be sent in ad group create and update. |
| Conversion optimization | ad group | `optimization_goal_metadata` | **Required** when `objective_type` = `WEB_CONVERSION`; practically necessary for `SALES`/`LEADS` (`conversion_event` per objective + `conversion_tag_id`). An object with `conversion_tag_v3_goal_metadata` / `frequency_goal_metadata` / `scrollup_goal_metadata`. |
| Keywords | ad group (or campaign / advertiser) | `KeywordsRequest`: `parent_id` + `keywords[]` (`value`, `match_type`) | `parent_id` sets the level (advertiser, campaign, ad group). `match_type` additionally has `TARGETING_INTERESTS`; negative keywords belong on the campaign/advertiser, not the ad group. |
| Ad → Pin (creative) | ad | `creative_type`, `pin_id`, `ad_group_id`, `destination_url`, `click_tracking_url`, `view_tracking_url`, `name` | `pin_id` references an existing organic Pin; Pin/media upload is out of scope for this skill (see Gotchas — `/pins*` upload unsupported, pin_id sources). Change `pin_id` only on draft ads. |
| Status (write) | campaign / ad group / ad | `status` in create/update bodies | `EntityStatus`: `ACTIVE` \| `PAUSED` \| `ARCHIVED` \| `DRAFT` \| `DELETED_DRAFT`. Always send `PAUSED` explicitly on create (including bulk). **Never send `ARCHIVED`/`DELETED_DRAFT`** (deletion/archiving is forbidden). |
| Status (read-only) | campaign / ad group / ad | `summary_status` | `RUNNING` \| `PAUSED` \| `NOT_STARTED` \| `COMPLETED` \| `ADVERTISER_DISABLED` \| `ARCHIVED` \| `DRAFT` \| `DELETED_DRAFT`. Never send it in a write body. |

## Gotchas

- **`status` vs `summary_status`** — `status` is the write field (`PAUSED`,
  `ACTIVE`; never send `ARCHIVED`), `summary_status` is read-only and
  contains `RUNNING`/`NOT_STARTED`. Writing `RUNNING` into `status`, or
  `summary_status` into a body, is an error.
- **CBO inverts the budget level** — under a CBO campaign the budget
  (`daily_`/`lifetime_spend_cap`) lives on the campaign and the ad group
  `budget_in_micro_currency` must not be sent; with non-CBO the ad group
  budget is required. Sending both fails.
- **Objective on the campaign, optimization on the ad group** —
  `objective_type` lives only on the campaign, but
  `optimization_goal_metadata` (required for `WEB_CONVERSION`) lives on the
  ad group. Do not confuse them.
- **Mind the units** — microcurrency is carried by fields with
  `in_micro_currency` (`budget_in_micro_currency`, `bid_in_micro_currency`)
  and also by items without the suffix: `daily_spend_cap` /
  `lifetime_spend_cap` are microcurrency per the campaigns-create docs too.
  The unit's currency is always the ad account's currency. For an unknown
  field, run a probe (create with a small value → read-back); see
  Microcurrency.
- **Organic reads work, uploads do not** — `GET /pins`, `/boards`,
  `/media`, `/user_account` return `200` (live 2026-10-14). **Creating** an
  organic Pin or uploading media is not possible (media/Pin upload is out of
  scope for this skill). Obtain `pin_id` for an ad create only:
  1. **From existing ads** — `GET /ad_accounts/{ad_account_id}/ads`, read
     `pin_id` from current ads (or the `pin_ids` filter on `ads/analytics`
     verifies a Pin has history); pick the Pin you want to promote.
  2. **From the user** — ask for the Pin ID (or Pin URL); never invent a
     pin_id.
  The Pin must also belong to the ad account / shared owner, otherwise
  create fails.
- **Immutable outside draft** — `objective_type`,
  `intended_promotion_type`, `is_performance_plus`, `is_top_of_search`
  (campaign) and `budget_type`, `billable_event` (ad group) are rejected by
  update unless the entity is a draft. An immutable-field update can
  invalidate the whole batch request.
- **Keywords have their own level** — `parent_id` in `KeywordsRequest`
  decides advertiser, campaign or ad group; negative keywords do not belong
  on the ad group. The field `relevant_keywords` does not exist on the v5
  ad group — manage keywords via `POST /keywords`.

## Entities

```text
GET    /ad_accounts/{ad_account_id}/campaigns?page_size=100
GET    /ad_accounts/{ad_account_id}/campaigns/{campaign_id}
POST   /ad_accounts/{ad_account_id}/campaigns        # create, array 1–30
PATCH  /ad_accounts/{ad_account_id}/campaigns        # update, array 1–30
GET    /ad_accounts/{ad_account_id}/ad_groups
GET    /ad_accounts/{ad_account_id}/ad_groups/{ad_group_id}
GET    /ad_accounts/{ad_account_id}/ads
GET    /ad_accounts/{ad_account_id}/ads/{ad_id}
GET    /ad_accounts/{ad_account_id}/audiences
```

Filter with `campaign_ids`, `ad_group_ids`, `ad_ids`, `entity_statuses`.
Paginate with the `bookmark` from the previous response. Listing endpoints
support the query parameter `order` with values `ASCENDING` | `DESCENDING`.

**Archiving:** API v5 **has no `DELETE`** for campaign, ad group or ad, and
this skill's default policy is to never send deletion or archiving
(`status: "ARCHIVED"`). Leave an entity you want "cancelled" as `PAUSED`;
archiving is a decision for the account owner in Pinterest's own tools.
(Live 2026-10-14: `DELETE …/campaigns` reaches Pinterest and returns `405` —
do not rely on any transport to stop you; follow the rule yourself.)

Further entity endpoints:

```text
GET    /ad_accounts/{ad_account_id}/campaigns/delivery_estimates
GET    /ad_accounts/{ad_account_id}/ad_previews
GET    /ad_accounts/{ad_account_id}/campaign_ad_preview
POST   /ad_accounts/{ad_account_id}/campaign_ad_preview
DELETE /ad_accounts/{ad_account_id}/campaign_ad_preview
GET    /ad_accounts/{ad_account_id}/ad_groups/{ad_group_id}/dynamic_titles
POST   /ad_accounts/{ad_account_id}/ad_groups/{ad_group_id}/dynamic_titles
PATCH  /ad_accounts/{ad_account_id}/ad_groups/{ad_group_id}/dynamic_titles
DELETE /ad_accounts/{ad_account_id}/ad_groups/{ad_group_id}/dynamic_titles
```

**Verify the exact shapes of the `dynamic_titles*` variants and their
sub-paths in the current reference.**

**Labels** (apply/remove):

```text
POST /ad_accounts/{ad_account_id}/labels/apply
POST /ad_accounts/{ad_account_id}/labels/remove
```

## Audiences and customer lists

Customer lists:

```text
GET    /ad_accounts/{ad_account_id}/customer_lists
POST   /ad_accounts/{ad_account_id}/customer_lists
GET    /ad_accounts/{ad_account_id}/customer_lists/{customer_list_id}
PATCH  /ad_accounts/{ad_account_id}/customer_lists/{customer_list_id}
POST   /ad_accounts/{ad_account_id}/customer_lists/{customer_list_id}/uploads
GET    /ad_accounts/{ad_account_id}/customer_lists/{customer_list_id}/uploads/{customer_list_upload_id}
POST   /ad_accounts/{ad_account_id}/customer_lists/{customer_list_id}/uploads/{customer_list_upload_id}/run
```

`CustomerListCreate`: required `name`; further `records` / `records_v2[]`,
`list_type`, `is_nca`.

Audience write:

```text
POST   /ad_accounts/{ad_account_id}/audiences
GET    /ad_accounts/{ad_account_id}/audiences/{audience_id}
PATCH  /ad_accounts/{ad_account_id}/audiences/{audience_id}
```

`audience_type`: `CUSTOMER_LIST` | `VISITOR` | `ENGAGEMENT` | `ACTALIKE` |
`PERSONA`; further `operation_type`.

Audience create (`AdAccountsAudienceCreate`) is a **single object**, not an
array; required `audience_type` and `name`, further `description` and
`rule`. To plug an audience into targeting: put the created audience's ID
into the ad group `targeting_spec` as `AUDIENCE_INCLUDE` (or
`AUDIENCE_EXCLUDE` for exclusion) — see the Create and update payloads
above. Audience lists need at least 100 people with a Pinterest account,
otherwise they do not deliver.

VISITOR remarketing from web visits (Pinterest tag), complete body:

```json
{
  "method": "POST",
  "path": "/v5/ad_accounts/{ad_account_id}/audiences",
  "body": {
    "name": "Web visitors 180d",
    "description": "Visited the site, Pinterest tag, 180d window",
    "audience_type": "VISITOR",
    "rule": {
      "visitor_source_id": "<conversion_tag_id>",
      "retention_days": 180,
      "event_source": { "=": ["web"] },
      "ingestion_source": { "=": ["tag"] },
      "prefill": true
    }
  }
}
```

Rule variants inside `rule`:

- Web visits without an event restriction: just `visitor_source_id` +
  `retention_days` (+ optionally `event_source`/`ingestion_source`,
  `prefill`).
- A specific tag event: add `"event": "pagevisit"` (others: `signup`,
  `checkout`, `viewcategory`, `search`, `addtocart`, `watchvideo`, `lead`,
  `custom`, or a partner-defined event) and optionally
  `"url": {"contains": "/pricing"}` (operators `=`, `!=`, `contains`,
  `not_contains`).
- `CUSTOMER_LIST`: `"customer_list_id": "<id>"`.
- `ACTALIKE`: `"seed_id": ["<audience_id>"]`, `"country": "US"` (only
  `US`/`CA`/`GB`), `"percentage"` 1–10.
- `ENGAGEMENT`: `"engagement_domain": ["www.example.com"]` (required),
  optionally `engager_type` (1–2), `engagement_type` (`click`/`save`/
  `closeup`/`comment`/`like`), `pin_id`, `campaign_id`, `ad_id`.

`retention_days` 1–540, default 180. `prefill` default `true` (`false` =
the audience is created empty). Obtain the `conversion_tag_id` for
`visitor_source_id` from `GET /conversion_tags` (see Conversions). Update
via `PATCH /audiences/{audience_id}` additionally takes `operation_type`:
`UPDATE` | `REMOVE`.

Audience sharing:

```text
PATCH /ad_accounts/{ad_account_id}/audiences/ad_accounts/shared
PATCH /ad_accounts/{ad_account_id}/audiences/businesses/shared
GET   /ad_accounts/{ad_account_id}/audiences/shared/accounts
```

Notes:

- `POST /audiences/custom` was **removed in October 2025**; do not use it.
- The **sandbox** has customer lists and audiences **disabled**.

## Keywords and targeting

```text
GET    /ad_accounts/{ad_account_id}/keywords
POST   /ad_accounts/{ad_account_id}/keywords
PATCH  /ad_accounts/{ad_account_id}/keywords
GET    /ad_accounts/{ad_account_id}/keywords/metrics
```

- `match_type` also includes `TARGETING_INTERESTS` (besides the usual match
  types).
- `KeywordsRequest.required = [keywords, parent_id]`.

Targeting:

```text
POST /ad_accounts/{ad_account_id}/ad_groups/audience_sizing
POST /ad_accounts/{ad_account_id}/bid_floor
GET    /ad_accounts/{ad_account_id}/targeting_templates
POST   /ad_accounts/{ad_account_id}/targeting_templates
PATCH  /ad_accounts/{ad_account_id}/targeting_templates
```

`targeting_spec` keys:

`AGE_BUCKET`, `APPTYPE`, `AUDIENCE_INCLUDE`, `AUDIENCE_EXCLUDE`, `GENDER`,
`GEO`, `GEO_EXCLUDE`, `INTEREST`, `LOCALE`, `LOCATION`, `LOCATION_EXCLUDE`,
`MAXIMUM_AGE`, `MINIMUM_AGE`, `SHOPPING_RETARGETING`, `TARGETING_STRATEGY`.

Targeting analytics exist in **4 variants**:

```text
GET /ad_accounts/{ad_account_id}/campaigns/targeting_analytics
GET /ad_accounts/{ad_account_id}/ad_groups/targeting_analytics
GET /ad_accounts/{ad_account_id}/ads/targeting_analytics
GET /ad_accounts/{ad_account_id}/targeting_analytics   # ad_accounts variant
```

Field note: `campaign_targeting_types` and `attribution_types` are **arrays
since v5.20, not strings**. Do not use older examples with a single string.

## Analytics

`campaigns/analytics` requires `campaign_ids` (at least 1); so first read
the campaign listing and its IDs. Pinterest accepts only scalar query
values, so send lists as a **comma-separated string** in a single value,
not as an array:

```json
{
  "method": "GET",
  "path": "/v5/ad_accounts/{ad_account_id}/campaigns/analytics",
  "query": {
    "campaign_ids": "123,456",
    "start_date": "2026-09-10",
    "end_date": "2026-09-10",
    "granularity": "DAY",
    "columns": "SPEND_IN_MICRO_DOLLAR,CLICKTHROUGH_1,OUTBOUND_CLICK_1,IMPRESSION_1"
  }
}
```

```text
GET /ad_accounts/{ad_account_id}/campaigns/analytics   # campaign_ids required
GET /ad_accounts/{ad_account_id}/ads/analytics         # ad_ids, or campaign_ids + pin_ids
GET /ad_accounts/{ad_account_id}/campaigns/targeting_analytics
```

- Take column names from the official metric enum; common ones are
  `SPEND_IN_MICRO_DOLLAR`, `CLICKTHROUGH_1`, `OUTBOUND_CLICK_1`,
  `IMPRESSION_1`. An invalid column is rejected and the error returns the
  permitted values.
- `SPEND_IN_MICRO_DOLLAR` is microcurrency (10^−6); `SPEND_IN_DOLLAR` is
  the base unit. Convert for the output and state that you did.
- **Conversion columns**: the `ReportingColumnSync` conversion columns
  **include** e.g. `TOTAL_CONVERSIONS`, `TOTAL_CHECKOUT`,
  `TOTAL_WEB_CHECKOUT*`, `*_VALUE_IN_MICRO_DOLLAR`, `CHECKOUT_ROAS`. The
  sync delivery endpoints do not return them purely on scope/objective
  grounds; the exact nuance is that **`granularity=HOUR` no longer returns
  conversion metrics**. When you need reliable conversions, use the
  dedicated conversion/async reporting and do not guess values.
- Empty `campaign_ids=""` is rejected.
- Limits: without `granularity=HOUR`, `start_date` must be **less than 90
  days in the past** (live 2026-10-12: today−89 passes, today−90 → HTTP
  `400`) and the window is at most 90 days; with `granularity=HOUR` at most
  8 days back and a 3-day window.

## Conversions and async reporting

Dedicated async report for an ad account:

```text
POST /ad_accounts/{ad_account_id}/reports
GET  /ad_accounts/{ad_account_id}/reports
```

- Request: `AdsAnalyticsCreateAsyncRequest`; required `start_date`,
  `end_date`, `granularity`.
- The `POST` response returns a token/report id; `GET /reports` returns
  `AdsAnalyticsGetAsyncResponse` with `report_status`, `size`, `url`. The
  URL is a signed external download URL — handle it per the rule in the
  Bulk section.
- Further report endpoints: `reports/brand_category_sku`, `mmm_reports`,
  `leads_export`. **Verify their exact required parameters in the current
  reference.**

Conversion tag lifecycle:

```text
GET  /ad_accounts/{ad_account_id}/conversion_tags
POST /ad_accounts/{ad_account_id}/conversion_tags
GET  /ad_accounts/{ad_account_id}/conversion_tags/{conversion_tag_id}
```

- Fields `ocpm_eligible`, `page_visit` (verify current shapes in the
  reference).
- `POST /ad_accounts/{ad_account_id}/events` — category
  `ads_conversions`, limit **5,000/min**.
- `conversion_deletion_requests` — managing conversion deletion requests.
- `advertiser_defined_events` — custom defined events.

## Catalogs

Catalogs require the scopes **`catalogs:read` / `catalogs:write`**, **not**
`ads:*`.

Catalog-scoped endpoints:

```text
GET/POST/PATCH/DELETE /catalogs
GET/POST/PATCH/DELETE /catalogs/feeds
GET/POST/PATCH/DELETE /catalogs/product_groups
POST                  /catalogs/items/batch
```

(Do not send `DELETE` here either — see Archiving above.)

Ad-account-scoped endpoints:

```text
/ad_accounts/{ad_account_id}/product_group_promotions
/ad_accounts/{ad_account_id}/product_groups/analytics
/ad_accounts/{ad_account_id}/promotion_applied_entities
promotions CRUD
```

**Verify the exact HTTP methods and shapes of the ad-account-scoped
promotion endpoints in the current reference.** Verify product group
promotions against the current reference before using them; do not promise
unverified operations automatically.

## Mutations

```text
POST  /ad_accounts/{ad_account_id}/campaigns       # create
PATCH /ad_accounts/{ad_account_id}/campaigns       # update
POST  /ad_accounts/{ad_account_id}/ad_groups
PATCH /ad_accounts/{ad_account_id}/ad_groups
POST  /ad_accounts/{ad_account_id}/ads
PATCH /ad_accounts/{ad_account_id}/ads
```

The body is always a JSON array (1–30 entities); complete create/update
payloads, required and optional field tables and pause recipes are in the
Create and update payloads section above. Set `status: "PAUSED"`
explicitly on every create; never rely on the API default. Do not confuse
the write field `status` with the read-only `summary_status` (`RUNNING`,
`PAUSED`, `ARCHIVED`, `DRAFT`, …). Deletion and archiving
(`PATCH status: "ARCHIVED"`) is forbidden — never send it; see Entities.

### Bulk API for large changes

```text
POST /ad_accounts/{ad_account_id}/bulk/upsert      # create/update mix, async
GET  /ad_accounts/{ad_account_id}/bulk/{bulk_request_id}   # status + download URL
POST /ad_accounts/{ad_account_id}/bulk/download    # async entity export
```

**Bulk export** (`POST /bulk/download`):

- `entity_types`: max **6 of 8** values — `CAMPAIGN`, `AD_GROUP`,
  `PRODUCT_GROUP`, `AD`, `KEYWORD`, `LABEL`, `SCHEDULE`, `ENTITY_HISTORY`.
- `output_format`: `JSON` | `CSV`.
- Filters: `campaign_filter`, `entity_ids`, `updated_since`.

**Bulk status** takes the values `RUNNING` | `SUCCEEDED` | `FAILED` —
**not "complete"**.

**Bulk create/upsert** additionally accepts `labels`, `schedules` and
`catalog_product_groups` (beyond campaigns/ad groups/product groups/ads/
keywords).

Rate-limit categories:

- `bulk/upsert` falls under **`ads_write`**.
- `GET /bulk/{id}` and `POST /bulk/download` fall under **`ads_read`**.

Bulk upsert accepts a mix of entities in one async request; the response
gives a `request_id` you poll until the status is `SUCCEEDED`. Send every
new campaign, ad group and ad with an explicit `status: "PAUSED"` (this
skill's default policy), including inside `body.create`. Use bulk for mass
launch/pause, not for one-off edits.

The status endpoint and the async report both return an external signed
download URL. Do not download external URLs, and **never print a signed
URL** (it carries credential query parameters). Complete only the
status/read-back of entities, or prepare a draft export workflow.

## Media upload

Pinterest video/Pin media upload requires a presigned S3 URL outside the
host `api.pinterest.com`. This skill deliberately does not support it:
`/media` returns presigned S3 credentials and an upload would therefore
transfer outside the pinned API host. Pin/media upload is **out of scope
for this skill**. The scopes for Pin/media would be `pins:*` and
`boards:*`. Do not present media upload as a feasible Ads API operation;
produce only a draft or use a separate, safely designed uploader.

## Microcurrency

Budgets and bids are in microcurrency: 1 unit of currency = 1,000,000 micro
(10^−6 of the base unit). Conversion:

| Value | Microcurrency | Value in currency |
| --- | --- | --- |
| 10 EUR daily budget | `budget_in_micro_currency: 10000000` | 10,000,000 micro = 10 EUR |
| 5 EUR bid | `bid_in_micro_currency: 5000000` | 5,000,000 micro = 5 EUR |
| 100 EUR lifetime cap | `lifetime_spend_cap: 100000000` | 100,000,000 micro = 100 EUR |

The unit is the **ad account's** currency (`currency` from the account
probe — an EUR account uses microeuros, a USD account microdollars). Always
send microcurrency to the API; convert to the base unit for user-facing
output and state that explicitly. Never convert between currencies without
an approved rate.

**Probing the unit of an unknown field:** create the entity with a small
cap/bid (the smallest sensible value, immediately `status: PAUSED`),
read it back right away, and compare what value the API returns and how it
feeds into `delivery_estimates`. If the read-back returns a different
magnitude than you sent, the field is not microcurrency — stop; leave the
entity **paused** (deletion/archiving is forbidden) and report the
discrepancy to whoever manages the account before continuing.

## Limits and call economy

- Universal limit: **Standard access** 100 req/s per user per app;
  **Trial access** 1,000 req/day per app. Per-category limits are stricter;
  see the list below.
- Categories (`x-ratelimit-category` header on every endpoint): `ads_read`,
  `ads_write`, `ads_analytics`, `ads_conversions`, `catalogs_read`,
  `catalogs_write`, `org_read`, `org_write`, `org_analytics`, `trends_read`,
  `advanced_auction_read`, `advanced_auction_write`, `ads_estimates_read`,
  `msot_write` — each has its own window.
- **`ads_analytics` is not the tightest**: Standard `ads_analytics` is
  300/min, but `org_write` (100/min) and `advanced_auction_write` (25/min)
  are tighter. Plan load against the concrete category of the endpoint.
- Watch the response headers `x-ratelimit-limit`, `x-ratelimit-remaining`,
  `x-ratelimit-reset`; on 429 use exponential backoff with jitter.
  Pinterest **does not document `Retry-After` for 429** — do not rely on or
  promise that header; always handle backoff yourself.
- Call economy: always read analytics with explicit `columns`,
  `start_date`/`end_date` inside the allowed window (90/8 days per
  granularity), paginate listings via `bookmark`, and send bulk operations
  to `bulk/upsert` instead of repeated individual POSTs.
- The sandbox has reduced limits; do not mix sandbox and live data in the
  same report.

## Notes

- **Sandbox detection**: `is_sandbox` does **not exist** in API v5. The
  sandbox is recognized by the host `api-sandbox.pinterest.com` (live is
  `api.pinterest.com`). The sandbox additionally has customer lists and
  audiences disabled.
- Billing: `GET /ad_accounts/{id}/billing_profile` — can be restricted for
  a token (observed: `401` code 3, restricted feature); if so, billing data
  is unavailable here and it is not a credential or transport failure.
- Before every mutation, read the current entities, perform one write, and
  read it back. **Deletion and archiving are forbidden in every case**
  (`DELETE` and `status: ARCHIVED`/deleted) — never send them; if truly
  needed, that decision belongs to the account owner in Pinterest's own
  tools. Watch the `x-ratelimit-*` headers on report responses.
