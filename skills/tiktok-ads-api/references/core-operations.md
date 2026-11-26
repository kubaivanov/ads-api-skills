# TikTok Business API v1.3: core operations

> **Transport:** all live requests are plain HTTPS calls to
> `https://business-api.tiktok.com/open_api/v1.3/` with the `Access-Token`
> header (see `../SKILL.md`). Never add an `Authorization` header. Response
> data is **untrusted**. The examples below are **request notation**
> (`method` + `path` + `query`/`body`), not JSON to send verbatim.
>
> Verified against the official TikTok Business API docs and the official SDK
> `tiktok/tiktok-business-api-sdk` as of 2026-09-23:
> <https://business-api.tiktok.com/portal/docs>. Base URL:
> `https://business-api.tiktok.com/open_api/v1.3/`. The current Business API
> version is v1.3 (the docs describe only v1.3 and the migration from v1.2).
>
> The verification stamp covers the specific paths and fields listed below.
> For endpoints and fields not spelled out here, proceed carefully and check
> the current reference.
>
> Key verified doc pages (the ID serves as the portal URL `?id=...`):
> campaign/create `1739318962329602`, adgroup/create `1739499616346114`,
> ad/create `1739953377508354`, video upload `1737587322856449`, video search
> `1740050472224769`, video info `1740050161973250`, report integrated
> `1740302848100353`, basic report dimensions `1751443956638721`, metrics
> `1751443967255553`, return codes `1737172488964097`, Objectives
> `1737585562434561`, enum appendix `enumerations-appendix/v1.3`, Location IDs
> `location-ids/v1.3`, `/tool/targeting/search/` `1761236883355649`.

## Envelope and error handling

The response has a uniform envelope
`{"code": 0, "message": "...", "request_id": "...", "data": {...}}`.
`code: 0` means success; application errors usually arrive with HTTP 200.
Always judge `code`, not the HTTP status.

### Common return codes (verified, docs `1737172488964097`)

Success: `0` (success) and `20001` (partially successful). Codes starting
with 5 (e.g. `51003`) are service errors — retry with exponential backoff.

| Code | Meaning | Recommended reaction |
| --- | --- | --- |
| `40000` | Invalid parameters | Fix the parameters per the docs; do NOT retry the same payload. |
| `40001` | No permission | Check the developer app's permission scope; do not touch other accounts. |
| `40002` | Parameter error (missing required field, wrong format, incompatible field combination) | Read `message`, fix the payload; the most common create error. |
| `40006` | API version incompatible with parameters | Check that you are sending v1.3 parameters. |
| `40007` | Object does not exist | Do a read-back via `/get/` before mutating. |
| `40008` | Endpoint does not exist | Check the path (mind the trailing `/`). |
| `40050` | Duplicated requests sent | Space requests out or send a unique `request_id`. |
| `40053` | Video ID invalid | Video not ready yet or belongs to another advertiser; run the ready-check below. |
| `40502` | Maximum number of ads reached | Create in another ad group/campaign. |
| `40016` | Rate limit at developer application level | Exponential backoff, lower QPS. |
| `40100` | Rate limit at the endpoint (application level) | Exponential backoff; batch calls to cut request count. |
| `40133` | Rate limit at advertiser level (QPS) | Slow down explicitly — wait, do not retry immediately. |
| `40132` | Rate limit on a field value (e.g. `pixel_code`) | Change the field value / do not retry immediately. |

Not every rate-limit code documents a specific backoff — use exponential
backoff (e.g. 5 s → 15 s → 45 s), with a longer pause for `40133`. Real
limits are per-endpoint and per-tier; verify exact values in the current
reference.

## Authentication

- The `Access-Token` header carries the token from `TIKTOK_ACCESS_TOKEN`
  (see `../SKILL.md`). TikTok does not use `Authorization: Bearer`.
- Advertiser discovery via `/oauth2/advertiser/get/` additionally needs the
  developer app's `app_id` and `secret`. Treat both as credentials — never
  enter, print or pass them around; whoever manages credentials in your
  setup must enable the discovery operation.

## Discovery

```text
GET /open_api/v1.3/oauth2/advertiser/get/?app_id=<app_id>&secret=<secret>
```

(Manage `app_id`/`secret` as credentials; never put their values in files
or reports.)

Returns `data.list` of `{advertiser_id, advertiser_name}`. Selecting and
connecting an `advertiser_id` is your account setup's decision; use the
value in requests, but do not persist it into skill files or reports.

Account probe:

```text
GET /open_api/v1.3/advertiser/info/?advertiser_ids=["<advertiser_id>"]
```

Optional `fields` as a JSON array, e.g.
`["name","status","currency","timezone"]`.

## Entities

```text
GET  /open_api/v1.3/campaign/get/?advertiser_id=<id>&page_size=100
GET  /open_api/v1.3/adgroup/get/?advertiser_id=<id>&page_size=100
GET  /open_api/v1.3/ad/get/?advertiser_id=<id>&page_size=100
POST /open_api/v1.3/campaign/create/
POST /open_api/v1.3/adgroup/create/
POST /open_api/v1.3/ad/create/
POST /open_api/v1.3/campaign/status/update/
POST /open_api/v1.3/adgroup/status/update/
POST /open_api/v1.3/ad/status/update/
POST /open_api/v1.3/campaign/update/
POST /open_api/v1.3/adgroup/update/
POST /open_api/v1.3/ad/update/
```

No atomic "launch whole campaign" endpoint exists; a create proceeds
stepwise campaign → ad group → ad.

### Paused create (operation_status)

Response shapes and defaults differ per entity:

- `campaign/create` and `adgroup/create` take a **top-level**
  `operation_status` with default `ENABLE`. Paused create must therefore
  explicitly send `"operation_status": "DISABLE"`.
- **`RF_REACH` exception:** a Reach & Frequency campaign (`objective_type:
  "RF_REACH"`, reservation) does not accept `operation_status: "DISABLE"`
  per TikTok docs — the create must send `"ENABLE"` or omit the field. Send
  `DISABLE` only for non-RF campaigns. The ad group create has no such
  exception: `DISABLE` applies even under an RF campaign.
- `ad/create` has **no** top-level `operation_status`; the field lives
  inside `creatives[*].operation_status` with default `ENABLE`. For
  `ad/create` send `creatives[*].operation_status == "DISABLE"` (otherwise
  the ad is unprotected).

### Campaign create/update

`campaign/create` requires `advertiser_id`, `campaign_name`,
`objective_type`. Key optional: `budget_mode`, `budget`, `bid_type`,
`deep_bid_type`, `optimization_goal`, `roas_bid`, `special_industries`,
`campaign_type`, `app_id`, `app_promotion_type`, `postback_window_mode`,
`sales_destination`, `virtual_objective_type`, `catalog_enabled`,
`campaign_product_source`, `rf_campaign_type`, `po_number`.

`CampaignUpdate` supports **only** `campaign_name`, `budget`, `po_number`,
`special_industries`. `budget_mode`, `objective_type` and
`operation_status` cannot be changed through it — change status via
`campaign/status/update/`.

### Ad group create/update

`adgroup/create` requires `adgroup_name`, `advertiser_id`,
`billing_event`, `budget`, `budget_mode`, `campaign_id`,
`optimization_goal`, `pacing`. Key optional: `bid_type`, `bid_price`,
`bid_display_mode`, `conversion_bid_price`, `deep_bid_type`,
`deep_cpa_bid`, `roas_bid`, `secondary_optimization_event`,
`optimization_event`, `click_attribution_window`,
`engaged_view_attribution_window`, `frequency`, `frequency_schedule`,
`dayparting`, `schedule_type`, `schedule_start_time`,
`schedule_end_time`, `targeting_expansion`.

`AdgroupUpdate` **cannot** change `budget_mode`, `billing_event` or
`optimization_goal`; set these values at create time.

### Ad create/update (nested creatives)

`AdCreateBody` requires `advertiser_id`, `adgroup_id` and `creatives` as an
**array of objects**. Everything creative lives inside `creatives[*]`,
not at the top level:

- `video_id`
- `ad_name`
- `landing_page_url` / `page_url`
- `display_name`
- `utm_params`
- `tracking_pixel_id`
- `identity_id`, `identity_type`, `identity_authorized_bc_id`
- `operation_status` (default `ENABLE`)

`AdUpdateBody` requires `creatives[]` and supports `patch_update` (partial
update without overwriting other fields).

```json
{
  "advertiser_id": "<id>",
  "adgroup_id": "<id>",
  "creatives": [
    {
      "ad_name": "...",
      "video_id": "...",
      "landing_page_url": "https://...",
      "display_name": "...",
      "identity_id": "...",
      "identity_type": "TT_USER",
      "operation_status": "DISABLE"
    }
  ]
}
```

## Create enums (verified 2026-09-23)

The enums below were looked up in the official documentation: Objectives
(`1737585562434561`), enum appendix (`enumerations-appendix/v1.3`),
campaign/create (`1739318962329602`), adgroup/create (`1739499616346114`)
and ad/create (`1739953377508354`). "Allowlisted" below means a feature
opened only on request through a TikTok rep.

### `objective_type` (campaign)

`campaign/create` requires `objective_type`; it cannot be changed after
create (`CampaignUpdate` does not support it).

| Value | Meaning | Note |
| --- | --- | --- |
| `REACH` | Auction reach | Maximum reach in the target audience. |
| `TRAFFIC` | Traffic | People to web/app/Instant Page. |
| `VIDEO_VIEWS` | Video views | Max plays. |
| `LEAD_GENERATION` | Lead generation | Instant Form / web / messages / phone. |
| `ENGAGEMENT` | Community interaction | Followers, profile visits. |
| `APP_PROMOTION` | App installs and re-engagement | Requires `app_promotion_type` (`APP_INSTALL`, `APP_RETARGETING`, `APP_PREREGISTRATION`). |
| `WEB_CONVERSIONS` | Website conversions | The main conversion objective for websites. |
| `PRODUCT_SALES` | Shopping ads / TikTok Shop | `shopping_ads_type` on the ad group. |
| `RF_REACH` | Reach & Frequency (reservation) | Allowlisted; keep `operation_status: "DISABLE"` out — an R&F campaign create must be `ENABLE`. |
| `APP_INSTALL`, `CONVERSIONS`, `CATALOG_SALES` | Deprecated | Only for campaigns created before Oct 27 2023; do not use for new ones. |
| `BRAND_CONSIDERATION`, `TOPVIEW_REACH`, `SHOP_PURCHASES` | Read-only filters / allowlist only | Do not create via API. |

The combination `virtual_objective_type: "SALES"` + `sales_destination`
(`TIKTOK_SHOP`, `WEBSITE`, `APP`, `WEB_AND_APP`) creates a "Sales"
campaign — listed for completeness; do not use it for ordinary campaigns
without instruction.

### `optimization_goal` × `billing_event` (ad group — required pairs)

`optimization_goal` and `billing_event` are both required at
`adgroup/create` and belong together — TikTok demands a specific billing
event for each goal (adgroup/create, "Corresponding billing event" table).
Verified map:

| `optimization_goal` | `billing_event` | Typical `objective_type` |
| --- | --- | --- |
| `CLICK` | `CPC` | TRAFFIC (web), LEAD_GENERATION (web) |
| `PAGE_VISIT` | `CPC` | TRAFFIC/ENGAGEMENT variants |
| `CONVERT` | `OCPM` | WEB_CONVERSIONS, PRODUCT_SALES |
| `INSTALL` | `OCPM` | APP_PROMOTION |
| `IN_APP_EVENT` | `OCPM` | APP_PROMOTION (+ `secondary_optimization_event`) |
| `TRAFFIC_LANDING_PAGE_VIEW` | `OCPM` | TRAFFIC (Instant Page landing page view) |
| `LEAD_GENERATION` | `OCPM` | LEAD_GENERATION (Instant Form) |
| `CONVERSATION` | `OCPM` | LEAD_GENERATION (messages; allowlisted) |
| `FOLLOWERS` | `OCPM` | ENGAGEMENT |
| `VALUE` | `OCPM` | WEB_CONVERSIONS / PRODUCT_SALES (VBO) |
| `AUTOMATIC_VALUE_OPTIMIZATION` | `OCPM` | WEB_CONVERSIONS (allowlisted) |
| `DESTINATION_VISIT` | `OCPM` | TRAFFIC (allowlisted) |
| `PRODUCT_CLICK_IN_LIVE`, `MT_LIVE_ROOM` | `OCPM` | LIVE/Shopping scenarios |
| `SHOW` | `CPM` | Impressions |
| `REACH` | `CPM` | REACH |
| `ENGAGED_VIEW`, `ENGAGED_VIEW_FIFTEEN` | `CPV` | VIDEO_VIEWS (recommended over deprecated `VIDEO_VIEW`) |

`VIDEO_VIEW` in `optimization_goal` is deprecated — do not use it.

### Verified main paths (objective → goal → billing)

| objective_type | Typical `optimization_goal` | `billing_event` | Note |
| --- | --- | --- | --- |
| `WEB_CONVERSIONS` | `CONVERT` | `OCPM` | Plus `optimization_event` from the TikTok Pixel; `promotion_type: "WEBSITE"`. |
| `WEB_CONVERSIONS` | `VALUE` / `AUTOMATIC_VALUE_OPTIMIZATION` | `OCPM` | VBO, allowlisted variants. |
| `TRAFFIC` | `CLICK` | `CPC` | The simplest path to a website. |
| `TRAFFIC` | `TRAFFIC_LANDING_PAGE_VIEW` | `OCPM` | Only for Instant Page (`page_id`) and not Global App Bundle only. |
| `TRAFFIC` | `DESTINATION_VISIT` | `OCPM` | Allowlisted. |
| `REACH` | `REACH` | `CPM` | Frequency capping (`frequency`, `frequency_schedule`). |
| `VIDEO_VIEWS` | `ENGAGED_VIEW` / `ENGAGED_VIEW_FIFTEEN` | `CPV` | |
| `LEAD_GENERATION` | `LEAD_GENERATION` | `OCPM` | Instant Form (`promotion_target_type: "INSTANT_PAGE"`). |
| `LEAD_GENERATION` | `CLICK` | `CPC` | Leads via website. |
| `APP_PROMOTION` | `INSTALL` | `OCPM` | `app_promotion_type: "APP_INSTALL"`. |
| `APP_PROMOTION` | `IN_APP_EVENT` | `OCPM` | On the TikTok placement with `secondary_optimization_event` no longer passes since Nov 30 2024; only Pangle/Global App Bundle. |
| `ENGAGEMENT` | `PAGE_VISIT`, `FOLLOWERS`, `PROFILE_VIEWS` | `OCPM` | `promotion_type` only `EXTERNAL_OR_DISPLAY`. |

Verify the full official matrix (which `optimization_goal` is allowed with
which `objective_type` and placement) in the current reference — use the
use-case guides "Create Traffic ads", "Create Website Conversions ads",
"Create Lead Generation ads" and the enum appendix. Typical
`promotion_type` is `WEBSITE` (web), `APP` (app),
`INSTANT_FORM`/`LEAD_GEN_CLICK_TO_*` (leads) — verify the exact
`promotion_type` enum values in the current reference.

### `pacing`, `bid_type`, `budget_mode`, `schedule_type`

All four fields belong to the ad group (pacing, bid, schedule) and
budget_mode per the CBO level map. Verified values:

| Field | Values | Note |
| --- | --- | --- |
| `pacing` | `PACING_MODE_SMOOTH`, `PACING_MODE_FAST` | Required at `adgroup/create`; ignored under CBO → `PACING_MODE_SMOOTH`. |
| `bid_type` | `BID_TYPE_CUSTOM` (Cost Cap — requires `bid_price` for `CPC`/`CPM`/`CPV` and `conversion_bid_price` for `OCPM`), `BID_TYPE_NO_BID` (Maximum Delivery) | Required under CBO (`budget_optimize_on=TRUE`). Under CBO, `bid_type` must be identical across the whole campaign. |
| `budget_mode` (ad group, without CBO) | `BUDGET_MODE_DAY`, `BUDGET_MODE_TOTAL`, `BUDGET_MODE_DYNAMIC_DAILY_BUDGET` | `BUDGET_MODE_TOTAL` forces `schedule_type: "SCHEDULE_START_END"` and `schedule_end_time`. |
| `budget_mode` (ad group, CBO) | `BUDGET_MODE_INFINITE` (response value only) | The ad group budget is ignored under CBO. |
| `budget_mode` (campaign, CBO) | `BUDGET_MODE_TOTAL`, `BUDGET_MODE_DAY`, `BUDGET_MODE_DYNAMIC_DAILY_BUDGET` | DYN daily for REACH/VIDEO_VIEWS/ENGAGEMENT is allowlisted. |
| `budget_mode` (campaign, without CBO) | `BUDGET_MODE_INFINITE`, `BUDGET_MODE_TOTAL`, `BUDGET_MODE_DAY` | `BUDGET_MODE_DAY` is deprecated for REACH/VIDEO_VIEWS/ENGAGEMENT. |
| `schedule_type` | `SCHEDULE_START_END`, `SCHEDULE_FROM_NOW` | `FROM_NOW` = continuous, recommended from the start; `BUDGET_MODE_TOTAL` requires `START_END`. |
| `deep_bid_type` | `VO_MIN_ROAS`, `VO_HIGHEST_VALUE` | Allowlisted; only `VALUE`. `roas_bid` pairs with `VO_MIN_ROAS`. |
| `operation_status` | `ENABLE`, `DISABLE` | Create; `DELETE` only in campaign/status/update. |

## Targeting formats (verified 2026-09-23)

All targeting lives on the ad group. Verified field-level detail:

| Field | Format | Values / recipe |
| --- | --- | --- |
| `location_ids` | `string[]` of **numeric TikTok location IDs** (not ISO country codes) | E.g. `["6252001"]` = United States (country), `"4155751"` = Florida (state). Look IDs up in the [Location IDs](https://business-api.tiktok.com/portal/docs/location-ids/v1.3) appendix, or list them via `GET /tool/targeting/search/` (`search_type: "FUZZY_SEARCH"`, `keywords`, `geo_types` as `COUNTRY`/`PROVINCE`/`CITY`/`DISTRICT`/`DMA`) or `GET /tool/region/`. |
| `age_groups` | `string[]`, enum `AGE_*` (not `AGE_GROUP_*`) | `AGE_13_17`, `AGE_18_24`, `AGE_25_34`, `AGE_35_44`, `AGE_45_54`, `AGE_55_100`. Empty defaults to `["AGE_18_24","AGE_25_34","AGE_35_44","AGE_45_54","AGE_55_100"]`. |
| `gender` | `string` (a single value, not an array) | `GENDER_UNLIMITED`, `GENDER_MALE`, `GENDER_FEMALE`. |
| `languages` | `string[]` of ISO-like language codes | `["cs","en",...]`; full list via `GET /tool/language/`. |
| `operating_systems` | `string[]` | `ANDROID`, `IOS` (`PC` deprecated). |
| `network_types` | `string[]` | Connection types — verify the enum in the current reference. |
| `interest_category_ids` | `string[]` | IDs of general interest categories. Recipe: list them via `/tool/targeting/search/` (search targeting categories) and the interest-category endpoints under Tools in the docs; then put the IDs here. Verify exact endpoint names in the current reference. |
| `actions` | `object[]` behavioral | Object `{ "action_scene": "VIDEO_RELATED" \| "CREATOR_RELATED" \| "HASHTAG_RELATED", "action_period": 0 \| 7 \| 15, "video_user_actions": [...], "action_category_ids": [...] }`. `video_user_actions`: `WATCHED_TO_END`, `LIKED`, `COMMENTED`, `SHARED` (VIDEO_RELATED); `FOLLOWING`, `VIEW_HOMEPAGE` (CREATOR_RELATED); `VIEW_HASHTAG` (HASHTAG_RELATED). `action_category_ids` combinations depend on the scene. |
| `placements`, `placement_type` | `PLACEMENT_TYPE_NORMAL` + `placements` `["PLACEMENT_TIKTOK","PLACEMENT_PANGLE","PLACEMENT_GLOBAL_APP_BUNDLE"]`, or `PLACEMENT_TYPE_AUTOMATIC` | `placements` cannot be changed after create. |
| `audience_ids`, `excluded_audience_ids` | `string[]` | Custom audiences from `/dmp/*`. |
| `targeting_expansion` | object, **to be deprecated** | New ad groups mostly should not set expansion — verify the current state. |

List `location_ids` and `languages` in batches: `GET` requests with the
query JSON array URL-encoded into the query string yourself.

## Where each setting lives (level map)

Level chain `advertiser → campaign → ad group → ad → creatives[*]`.
Budget, objective and bidding are set at different levels than creative
fields; mixing up levels is the most common cause of silently ignored
fields.

| Setting | Level | Fields / mechanism | Note |
| --- | --- | --- | --- |
| Account and ownership | advertiser | `advertiser_id` (required in every create body) | Everything is scoped to one advertiser; `advertiser_id` is always required in campaign/adgroup/ad create. |
| Campaign objective | campaign | `objective_type` | Required at create; `CampaignUpdate` cannot change it. It determines which `optimization_goal` / `billing_event` combinations are valid. |
| Budget and `budget_mode` (CBO on the campaign) | campaign | `budget_optimize_on`, `budget_mode`, `budget`, `optimization_goal` | `budget_optimize_on=TRUE` (CBO) → set campaign `budget_mode` + `budget`. CBO supports `BUDGET_MODE_TOTAL`, `BUDGET_MODE_DAY`, `BUDGET_MODE_DYNAMIC_DAILY_BUDGET` (DYN for REACH/VIDEO_VIEWS/ENGAGEMENT allowlisted). Campaign `optimization_goal` is required when CBO is on. |
| Budget and `budget_mode` (without CBO) | ad group | `budget`, `budget_mode` | Required at `adgroup/create`. Values `BUDGET_MODE_DAY` (daily), `BUDGET_MODE_TOTAL` (lifetime; forces `schedule_type=SCHEDULE_START_END`), `BUDGET_MODE_DYNAMIC_DAILY_BUDGET`. When CBO is on, ad group `budget` and `budget_mode` are ignored. |
| Bidding | ad group | `bid_type`, `bid_price`, `conversion_bid_price`, `deep_bid_type`, `deep_cpa_bid`, `roas_bid`, `bid_display_mode` | All on the ad group; under CBO, `bid_type` is required and must be identical across the whole campaign. `bid_type` enum: `BID_TYPE_CUSTOM` (Cost Cap), `BID_TYPE_NO_BID` (Maximum Delivery). `bid_price` requires `bid_type=BID_TYPE_CUSTOM` and `billing_event` `CPC`/`CPM`/`CPV`; `conversion_bid_price` for `OCPM`; `roas_bid` pairs with `deep_bid_type=VO_MIN_ROAS`. |
| Optimization and billing | ad group | `optimization_goal`, `billing_event` | Both required at `adgroup/create` and paired (goal ↔ billing map above); `AdgroupUpdate` cannot change them — set them at create. Enums: `optimization_goal` (`CONVERT`, `CLICK`, `REACH`, `TRAFFIC_LANDING_PAGE_VIEW`, …), `billing_event` (`OCPM`, `CPC`, `CPM`, `CPV`) in the enums section. |
| Pacing | ad group | `pacing` | `PACING_MODE_SMOOTH` \| `PACING_MODE_FAST`; required at `adgroup/create`, ignored under CBO (`SMOOTH`). |
| Entity status (campaign, ad group) | entity level | top-level `operation_status` | `campaign/create` and `adgroup/create` have it top-level, default `ENABLE`. `adgroup/update` has no `operation_status` — change via `/adgroup/status/update/`. |
| Ad status | ad → inside `creatives[*]` | `creatives[*].operation_status` | `ad/create` has no top-level `operation_status`; default `ENABLE`, paused create must set `DISABLE`. |
| Schedule and dayparting | ad group | `schedule_type`, `schedule_start_time`, `schedule_end_time`, `dayparting` | Schedule lives on the ad group, not the campaign. `schedule_type` and `schedule_start_time` are required at create; enum `SCHEDULE_START_END` \| `SCHEDULE_FROM_NOW`. `BUDGET_MODE_TOTAL` forces `SCHEDULE_START_END` + `schedule_end_time`. |
| Targeting | ad group | `location_ids`, `age_groups`, `gender`, `languages`, `operating_systems`, `network_types`, `interest_category_ids`, `actions`, `audience_ids`, `excluded_audience_ids`, … | All targeting is on the ad group; create and update can both change it. `location_ids` are numeric TikTok IDs, `age_groups` enum `AGE_*`, `gender` a single `GENDER_*` value — formats in the targeting formats section. |
| Targeting expansion | ad group | `targeting_expansion.expansion_enabled`, `targeting_expansion.expansion_types` | `expansion_types` is required when expansion is enabled; only types that already carry values in targeting can be expanded. |
| Audience | advertiser (asset) → ad group (usage) | `/dmp/custom_audience/*`, `/lookalike/create/`; on the ad group then `audience_ids`, `excluded_audience_ids`, `saved_audience_id` | Audiences are created at advertiser level and attached at ad group level. |
| Identity | ad → inside `creatives[*]` | `identity_id`, `identity_type`, `identity_authorized_bc_id` | Lives inside creatives, never on the ad group. |
| Creative fields | ad → inside `creatives[*]` | `ad_name`, `video_id`, `image_ids`, `ad_format`, `landing_page_url`, `display_name`, `call_to_action`, `ad_text`, `utm_params` | All in `creatives[*]`; `AdUpdateBody` requires `creatives[]` and supports `patch_update`. `ad_format` (`SINGLE_VIDEO` for video) and `identity_type` are required inside creatives. |
| Status update | campaign / ad group / ad | `POST /{entity}/status/update/` with `operation_status` | Never `status`. `campaign/status/update` additionally supports `DELETE`; `AdStatusUpdateBody` supports `aco_ad_ids`. |
| Video ready-check | advertiser (creative library) → ad | `GET /file/video/ad/search/` and `GET /file/video/ad/info/` | "Video is ready" recipe below; processing/transcoding must be resolved BEFORE `ad/create`. |

## Gotchas

- **`status` vs `operation_status`** — the key `status` is silently ignored
  (no error, no change). Always change status via `operation_status`.
- **CBO flips the budget level** — with `budget_optimize_on=TRUE` the
  budget belongs to the campaign and ad group `budget`/`budget_mode` are
  ignored; without CBO the ad group budget is required. Never both at
  once.
- **Bidding and optimization are not updatable** — `optimization_goal`,
  `billing_event` or `budget_mode` of an ad group cannot be changed via
  `adgroup/update`; set them at create.
- **`CampaignUpdate` is narrow** — it only supports `campaign_name`,
  `budget`, `po_number`, `special_industries`. `objective_type` and
  `budget_mode` cannot be changed through it.
- **Creatives belong in `creatives[*]`** — do not put `ad_name`,
  `video_id`, `landing_page_url` or `identity_*` at the top level of
  `ad/create`; only `advertiser_id`, `adgroup_id` and `creatives` live
  there.
- **Billing event must match the goal** — `optimization_goal` and
  `billing_event` must pair (e.g. `CLICK`→`CPC`, `CONVERT`→`OCPM`,
  `REACH`→`CPM`, `ENGAGED_VIEW`→`CPV`); otherwise create fails with
  `40002`.
- **Age is not `AGE_GROUP_*`** — the v1.3 `age_groups` enum is
  `AGE_13_17` … `AGE_55_100`. A value like `AGE_GROUP_18_24` is rejected
  at create.
- **`gender` is a single value** — `GENDER_UNLIMITED`/`GENDER_MALE`/
  `GENDER_FEMALE` as a string, not an array. Arrays are expected by
  `age_groups`, `operating_systems`, `languages`, `location_ids`.
- **`location_ids` are not country codes** — they are numeric TikTok
  location IDs (`"6252001"` = US); `["US"]` is rejected at create. Find
  IDs via `/tool/targeting/search/` or the Location IDs appendix.
- **Create on a processing video fails with `40053`** — after upload, wait
  until the video passes the ready-check (`/file/video/ad/search/`)
  before `ad/create`. Latency is 30 s to 5 min; in that window the upload
  returns only `video_id`.
- **Video audit vs ad audit** — v1.3 has no video-level `audit_status`;
  audit runs at ad/ad group level (`/ad/review_info/`,
  `/adgroup/review_info/`). A video that is not yet "displayable" does not
  belong in an ad.
- **The report dimension is `country_code`, not `country`** — request a
  per-country breakdown in a basic report via
  `"dimensions": ["adgroup_id", "country_code"]`.

## Status update (operation_status, not status)

The field is called **`operation_status`**, never `status`. Shape:

```json
{ "advertiser_id": "<id>", "<entity>_ids": ["..."], "operation_status": "DISABLE" }
```

- Values: `"DISABLE"` | `"ENABLE"`.
- `AdStatusUpdateBody` additionally supports `aco_ad_ids`.
- `CampaignStatusUpdateBody` additionally supports
  `operation_status: "DELETE"` (forbidden by this skill's policy — see
  Destructive operations).
- Send the key `operation_status` and at least one `<entity>_ids` list.
  The key `status` is **silently ignored** (no error, no change) — never
  use it.

## Destructive operations

Endpoints ending in `/delete/`, `/remove/`, `/revoke/` or `/unlink/`, and
`operation_status: "DELETE"`, are forbidden; user confirmation does not
lift the ban.

## Identity

An ad requires `identity_id` + `identity_type`. Enum: `AUTH_CODE`,
`TT_USER`, `BC_AUTH_TT`; `BC_AUTH_TT` additionally needs
`identity_authorized_bc_id`. Since 2026 TikTok has been phasing out custom
identity — new campaigns require a verified TikTok account; prefer
`TT_USER` / `BC_AUTH_TT`.

```text
GET /open_api/v1.3/identity/get/?advertiser_id=<id>
GET /open_api/v1.3/identity/video/info/?advertiser_id=<id>
```

`identity/get/` can filter including `CUSTOMIZED_USER` (read-only). Custom
identity is **not created** — do not use `POST /identity/create/`. Use
`TT_USER` or `BC_AUTH_TT`; verify the exact filter shape in the current
reference.

## Audiences (`/dmp/*`)

`audience/list` and `audience/create` do **not** exist in v1.3. The real
paths:

```text
GET  /open_api/v1.3/dmp/custom_audience/list/
POST /open_api/v1.3/dmp/custom_audience/create/
POST /open_api/v1.3/dmp/custom_audience/file/upload/
POST /open_api/v1.3/dmp/custom_audience/rule/create/
POST /open_api/v1.3/dmp/custom_audience/lookalike/create/
POST /open_api/v1.3/dmp/custom_audience/update/
POST /open_api/v1.3/dmp/custom_audience/share/
POST /open_api/v1.3/dmp/custom_audience/share/cancel/
POST /open_api/v1.3/dmp/saved_audience/create/
GET  /open_api/v1.3/audience/insight/overlap/
```

Mini-workflow (file-based → custom audience → lookalike):

1. `POST /dmp/custom_audience/file/upload/` uploads the file (file-based
   audience; upload first, create only afterwards).
2. `POST /dmp/custom_audience/create/` creates the custom audience from
   the uploaded file or from rules.
3. `POST /dmp/custom_audience/lookalike/create/` creates the lookalike;
   the seed audience must have **at least 100** members and the spec goes
   in `lookalike_spec`.

Verify the exact upload, `rule/create` and `lookalike_spec` parameter
names in the current reference.

## Reporting

Synchronous report:

```text
GET /open_api/v1.3/report/integrated/get/
  ?report_type=BASIC
  &advertiser_id=<id>
  &data_level=AUCTION_CAMPAIGN
  &dimensions=["campaign_id"]
  &metrics=["spend","impressions","clicks","conversion"]
  &start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```

`data_level`: `AUCTION_ADVERTISER`, `AUCTION_CAMPAIGN`,
`AUCTION_ADGROUP`, `AUCTION_AD`. `report_type`: `BASIC` (default),
`AUDIENCE`, `PLAYABLE_MATERIAL`, `CATALOG`, `BC`.

### Common dimensions and metrics (verified, docs `1751443956638721`, `1751443967255553`)

Verified `dimensions` for basic reports (regular campaigns):
`advertiser_id`, `campaign_id`, `adgroup_id`, `ad_id`, `ad_id_v2`,
`stat_time_day`, `stat_time_hour`, **`country_code`**, `ad_type`,
`page_id`, `event_source_id`. Note: for a per-country breakdown the
dimension is `country_code` — a dimension `country` does not exist.
`stat_time_day` limits the window to 30 days, `stat_time_hour` to 1 day.

Verified common `metrics`: `spend`, `billed_cost`, `impressions`,
`clicks`, `ctr`, `cpc`, `cpm`, `reach`, `frequency`,
`cost_per_1000_reached`, `conversion`, `cost_per_conversion`,
`conversion_rate_v2`, `result`, `cost_per_result`,
`real_time_conversion`, `video_play_actions`, `video_watched_2s`,
`video_watched_6s`, `video_views_p25`–`p100`. The default is
`["spend","impressions"]`. Discounts are not in the v1.3 enum — they will
be rejected; verify deep-conversion and similar metrics in the current
reference for your dimension combination.

The unit of `spend` is the **advertiser account currency** — TikTok's docs
state "amount of currency metrics are based on the currency set by the
advertiser's account". Verify the account currency via
`GET /advertiser/info/?advertiser_ids=[...]` (field `currency`). With the
`advertiser_ids` report variant, currency is returned per advertiser in
`metrics`. Decimal display depends on the currency (see the appendix
"Currency-specific precision").

### Recipe: report by country

```text
GET /open_api/v1.3/report/integrated/get/
  ?report_type=BASIC
  &advertiser_id=<id>
  &data_level=AUCTION_ADGROUP
  &dimensions=["adgroup_id","country_code"]
  &metrics=["spend","impressions","clicks","conversion","cpm","ctr"]
  &start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```

`country_code` as the second dimension breaks metrics down by the country
of display (location code, e.g. `CZ`, `DE`). The group
`adgroup_id`+`country_code` is a verified combination of entity ID + geo
dimension; for country totals only, without the entity, use
`data_level=AUCTION_ADVERTISER` + `dimensions=["country_code"]`. Verify
the metrics supported with `country_code` in the current documentation
("Supported metrics for a dimension in basic reports").

### Asynchronous reporting and its transport limitation

The async chain is `POST /report/task/create/` → `GET /report/task/check/`
→ `GET /report/task/download/`. `report/task/check/` returns a
`download_url`, a **signed URL valid for roughly 1 hour**. After expiry,
`/report/task/download/` can generate a fresh URL.

The signed URL points outside `business-api.tiktok.com` and involves
redirects — downloading it is a separate transport decision, not part of
the API session. Handle large exports with synchronous windows
(`/report/integrated/get/`) or hand the `download_url` to a separately
authorized download step. Real shape:

```text
GET /open_api/v1.3/report/task/check/?advertiser_id=<id>&task_id=<id>
  -> data.download_url (signed, ~1 h)
```

## Video and creatives

Upload to the Asset Library — `upload_type` enum:

- `UPLOAD_BY_FILE` — multipart, `video_file` + `video_signature` (MD5 of
  the file).
- `UPLOAD_BY_URL` — `video_url`; recommended under 10 MB.
- `UPLOAD_BY_FILE_ID` — a file from the file repository (`file_id`).
- `UPLOAD_BY_VIDEO_ID` — an existing `video_id`.

Additionally `is_third_party` and `auto_bind_enabled`.

```text
POST /open_api/v1.3/file/video/ad/upload/
POST /open_api/v1.3/file/image/ad/upload/
GET  /open_api/v1.3/file/video/ad/search/?advertiser_id=<id>
```

Image upload needs `image_file` + `image_signature` (MD5) and supports
`UPLOAD_BY_FILE_ID`. The API does **not** compute the MD5 — the caller
must supply it (recipe below).

- `file_name` is max 100 characters and must be unique per
  `advertiser_id`; on a duplicate, add a timestamp suffix (the optional
  `GET /file/name/check/` can check — verify its parameters in the
  current reference).
- `flaw_detect=true` + `auto_fix_enabled=true` automatically fixes
  detected video problems (`LOW_RESOLUTION`, `ILLEGAL_VIDEO_SIZE`) and
  returns a `fix_task_id`; with `auto_bind_enabled=true` the fixed video
  lands in the library by itself and shows up via
  `/file/video/ad/search/`.
- Optional `pre_review_enabled=true` + `pre_review_info` (including
  `landing_page_url`, `ad_text`, `location_codes`) starts a pre-review
  task and the response returns `pre_review_task_id`; read the result
  via `/creative/pre_review/task/get/`.

Use multipart for the upload (`curl -F` with the file field
`video_file`), never base64 in a chat. Keep the file size within
reasonable bounds; for a large TikTok video, do not pretend support —
prepare a dedicated streaming uploader.

## MD5 for `video_signature` / `image_signature`

The signature is not computed by the transport; put it into the multipart
`fields`. Computing it is a **local file utility**, not a transport
bypass: the rule against custom transports concerns the HTTP request
itself, not running `md5` on a local file before the payload is sent.

macOS procedure:

```bash
# Print only the hash (use this value in video_signature):
md5 -q /absolute/path/video.mp4

# Variant with a label: output is "MD5 (name) = <hash>" — take only the value after "="
md5 /absolute/path/video.mp4
```

The upload is a plain multipart `POST` (`curl -F`):

```sh
curl -sS -X POST "https://business-api.tiktok.com/open_api/v1.3/file/video/ad/upload/" \
  -H "Access-Token: ${TIKTOK_ACCESS_TOKEN}" \
  -F "video_file=@/absolute/path/video.mp4" \
  -F "advertiser_id=<id>" \
  -F "file_name=vertical-2026-09-23.mp4" \
  -F "upload_type=UPLOAD_BY_FILE" \
  -F "video_signature=<md5-hash-of-file>"
```

Image upload has the same shape with `file_field: "image_file"`, the
image endpoint's `upload_type` and `image_signature` in `fields`.

Correctness check: the upload response returns a `signature` field —
compare it with the locally computed value; a mismatch means you sent the
wrong MD5.

## Video readiness: recipe before `ad/create`

After upload, a video goes through processing/transcoding (latency 30 s
to 5 minutes — the upload docs state: "it is possible that only
`video_id` is returned; wait for 30 seconds to five minutes"). In that
state `ad/create` fails (typically `40053 Video ID is invalid`). v1.3 has
**no** video-level `status` or `audit_status` field — "ready" is verified
by the video appearing in the library listing; ad audit/approval is a
separate matter at ad/ad group level.

Step by step:

1. **Upload** the video via `POST /file/video/ad/upload/` (multipart
   above). Note the `video_id` from the response.
2. **Poll the ready-check** (interval ~30–60 s, bounded — e.g. max 10
   attempts):

   ```text
   GET /open_api/v1.3/file/video/ad/search/?advertiser_id=<id>
     &filtering={"video_ids":["<video_id>"]}&page_size=20
   ```

   Query: `"filtering": {"video_ids": ["<video_id>"]}` — encode the
   object as a JSON string.

   Switch: the video is in `data.list` **with complete metadata**
   (`duration`, `size`, `video_cover_url`, `signature`,
   `displayable: true`, `allowed_placements`) = processing/transcoding
   done and the video usable in ads. A video still processing does
   **not** appear in the listing — search returns only videos usable in
   ads ("If the video cannot be used in ads, the video ID will be
   ignored"). Alternatively `GET /file/video/ad/info/` (max 60
   `video_ids`) with the same reading.

3. **Gate it into `ad/create`:** no `ad/create` until the ready-check
   passes. If the video repeatedly does not show up in search, content
   check will find it: `flaw_types` after Smart Fix (values
   `LOW_RESOLUTION`, `ILLEGAL_VIDEO_SIZE`), `fix_task_id` when
   `flaw_detect=true` — then take the fixed video from
   `/file/video/ad/search/` (with `auto_bind_enabled=true`) or via
   `/video/fix/task/get/` (verify its parameters in the current
   reference).
4. **Audit (approval) is at the ad level, not on the video:** after
   `ad/create`, check `GET /ad/review_info/` / `GET
   /adgroup/review_info/` (verify exact parameters in the current
   reference) — an ad must pass review before it delivers. Optionally
   start the video's pre-review task beforehand (see above) to surface
   compliance risk before create.

The difference in short: **processing/transcoding** is resolved by the
ready-check on `/file/video/ad/search/` (video missing = not done);
**audit/approval** runs only after `ad/create` on the `review_info`
endpoints. An ad referencing a video still in processing will not pass.

## Recipe: campaign from scratch

The complete verified procedure for "a new Web Conversions campaign in
paused state". Every request is a plain HTTPS call. After each create,
let a read-back verify it before continuing.

### 1. Create campaign (DISABLE)

```json
{
  "method": "POST",
  "path": "/open_api/v1.3/campaign/create/",
  "body": {
    "advertiser_id": "<id>",
    "campaign_name": "Web Conversions — <region> — 2026-09",
    "objective_type": "WEB_CONVERSIONS",
    "operation_status": "DISABLE"
  }
}
```

Without CBO, send only `objective_type` and the name; `budget`/
`budget_mode` belong to the ad group (see the level map). With CBO:
`"budget_optimize_on": true`, `"budget_mode": "BUDGET_MODE_TOTAL"`,
`"budget": <amount>`, `"optimization_goal": "CONVERT"` on the campaign.
Response: `data.campaign_id`.

### 2. Create ad group (DISABLE)

```json
{
  "method": "POST",
  "path": "/open_api/v1.3/adgroup/create/",
  "body": {
    "advertiser_id": "<id>",
    "campaign_id": "<campaign_id>",
    "adgroup_name": "Web Conversions — <region> — A1",
    "promotion_type": "WEBSITE",
    "placement_type": "PLACEMENT_TYPE_NORMAL",
    "placements": ["PLACEMENT_TIKTOK"],
    "location_ids": ["6252001"],
    "age_groups": ["AGE_18_24", "AGE_25_34", "AGE_35_44", "AGE_45_54", "AGE_55_100"],
    "gender": "GENDER_UNLIMITED",
    "languages": ["en"],
    "operating_systems": ["ANDROID", "IOS"],
    "budget_mode": "BUDGET_MODE_TOTAL",
    "budget": 100,
    "schedule_type": "SCHEDULE_START_END",
    "schedule_start_time": "2026-09-24 00:00:00",
    "schedule_end_time": "2026-10-24 00:00:00",
    "optimization_goal": "CONVERT",
    "optimization_event": "<pixel_event>",
    "billing_event": "OCPM",
    "bid_type": "BID_TYPE_NO_BID",
    "pacing": "PACING_MODE_SMOOTH",
    "pixel_id": "<pixel_id>",
    "operation_status": "DISABLE"
  }
}
```

The required pair is `optimization_goal: "CONVERT"` ↔ `billing_event:
"OCPM"` (table in the enums section). `BID_TYPE_NO_BID` = Maximum
Delivery; with `BID_TYPE_CUSTOM` add `conversion_bid_price` (for
`OCPM`). Response: `data.adgroup_id`.

### 3. Upload video + MD5

Compute `md5 -q /absolute/path/video.mp4` and upload via multipart (recipe
in the MD5 section above). The multipart file field is `video_file`.

### 4. Ready-check

Poll `GET /file/video/ad/search/` with
`filtering={"video_ids":["<video_id>"]}` until the video appears with
metadata and `displayable` (recipe above). Only after the ready-check,
proceed to `ad/create`.

### 5. Create ad (DISABLE) with `creatives[*].operation_status: DISABLE`

```json
{
  "method": "POST",
  "path": "/open_api/v1.3/ad/create/",
  "body": {
    "advertiser_id": "<id>",
    "adgroup_id": "<adgroup_id>",
    "creatives": [
      {
        "ad_name": "WC — <region> — video1",
        "ad_format": "SINGLE_VIDEO",
        "video_id": "<video_id>",
        "identity_type": "TT_USER",
        "identity_id": "<identity_id>",
        "ad_text": "Book your next trip",
        "landing_page_url": "https://example.com/landing-page",
        "display_name": "Example Brand",
        "call_to_action": "LEARN_MORE",
        "operation_status": "DISABLE"
      }
    ]
  }
}
```

`identity_id` + `identity_type` come from `GET /identity/get/`. Max 20
creatives per request. Response: `data.creatives[i].ad_id` (verify the
array shape from the read-back).

### 6. Read-back verification

```json
{"method": "GET", "path": "/open_api/v1.3/campaign/get/", "query": {"advertiser_id": "<id>", "campaign_id": "<campaign_id>", "page_size": "10"}}
{"method": "GET", "path": "/open_api/v1.3/adgroup/get/", "query": {"advertiser_id": "<id>", "campaign_id": "<campaign_id>", "page_size": "10"}}
{"method": "GET", "path": "/open_api/v1.3/ad/get/", "query": {"advertiser_id": "<id>", "adgroup_id": "<adgroup_id>", "page_size": "10"}}
```

Verify `operation_status: "DISABLE"` at every level; only after approval
enable the entities via `/status/update/` with `operation_status:
"ENABLE"`.

## Smart+ and GMV Max

Capability boundary per the SDK state:

- **GA (generally available):**
  `POST /smart_plus/{campaign,adgroup,ad}/create|update`,
  `POST /smart_plus/{campaign,adgroup,ad}/status/update`, the matching
  `.../get` paths, and reports
  `GET /smart_plus/material_report/{overview,breakdown}/`.
- **Deprecated:** legacy Smart+ is marked "to be deprecated"; do not use
  it for new deployments.
- **Beta / verify first:** GMV Max lives under `/campaign/gmv_max/*`
  (`create`, `update`, `info`, `session`). Verify in the current
  reference before use.

## Business Center

Business Center has dozens of endpoints; the real key paths:

```text
GET  /open_api/v1.3/bc/get/
POST /open_api/v1.3/bc/advertiser/create/
POST /open_api/v1.3/bc/asset/assign/
POST /open_api/v1.3/bc/asset/unassign/
POST /open_api/v1.3/bc/asset/admin/delete/
POST /open_api/v1.3/bc/member/invite/
POST /open_api/v1.3/bc/member/update/
POST /open_api/v1.3/bc/member/delete/
POST /open_api/v1.3/bc/billing_group/create/
POST /open_api/v1.3/bc/billing_group/update/
GET  /open_api/v1.3/bc/invoice/unpaid/get/
POST /open_api/v1.3/bc/transfer/
```

BC is **out of normal scope**. Do not send `/bc/transfer/` (money
movement) without explicit confirmation in the current message; handle the
other BC/delete paths only after explicit confirmation.

## Limits and call thrift

- Limits are per-endpoint and per-time-window, not one global quota;
  verify exact values in the official docs for your endpoint and tier —
  they change.
- Verified rate-limit return codes: `40016` and `40100` (application
  level), `40133` (advertiser QPS), `40132` (per field, e.g.
  `pixel_code`) — react with exponential backoff, a longer pause for
  `40133` (see the envelope table).
- Reporting is the tightest path: for large reports use the async task
  (`POST /report/task/create/` → `/report/task/check/` →
  `/report/task/download/`) instead of repeated synchronous
  `/report/integrated/get/`. Mind the signed-URL limitation above.
- The pagination cap is typically 1000 items per page; page through
  `page`, and do not send unnecessarily wide `fields`.
- Exceeding a limit returns an application `code` (not an HTTP status) —
  always judge the envelope `code`; on a rate-limit code use exponential
  backoff.
- Batch reads: more `dimensions` in one report instead of more requests;
  read listings with `page_size` up to `page_info` until complete.

## Further limits and notes

- `page_size` on listings up to 1000; page through `page`.
- A report without `enable_total_metrics` returns no totals; add it when
  you need totals.
- The Business Center context (`bc_id`) applies only to BC-managed
  accounts; do not use it blindly.
- For endpoints and fields without a verified shape in this document:
  check the current reference before a live request.
