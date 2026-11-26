# ChatGPT Ads (OpenAI Ads): recommended creative formats

> **Provenance:** official OpenAI Ads documentation and Ads Manager Help
> Center —
> [Campaign Management](https://developers.openai.com/ads/campaign-management.md),
> [Ads reference](https://developers.openai.com/ads/api-reference/ads.md),
> [Files](https://developers.openai.com/ads/api-reference/files.md),
> [API Partner Setup](https://developers.openai.com/ads/api-partner-setup.md),
> [Account Management](https://developers.openai.com/ads/account-management.md),
> [Product Feeds](https://developers.openai.com/ads/product-feeds.md),
> [Launch Campaigns](https://help.openai.com/en/articles/20001209-launch-campaigns),
> [Troubleshooting](https://help.openai.com/en/articles/20001217-troubleshooting-common-issues),
> [Ads in ChatGPT: The Basics](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics),
> [Ad policies](https://openai.com/policies/ad-policies/). Verified
> **2026-09-29**; **multi-image format verified 2026-10-28** (API changelog
> 2026-10-26).
> **Re-audit 2026-11-24:** multi-image, upload limits and creative ceilings
> re-checked against the current docs with no changes; the favicon
> discrepancy **128 vs 256 px** still stands
> (`api-reference/files.md` ≥ 128 × 128, `account-management.md` ≥ 256 × 256)
> — so supply **≥ 256 × 256** to be safe on upload. A favicon can also be
> uploaded from a website URL (`image_url` + `purpose: account_favicon`).
> **Scope:** which formats (ratios, dimensions, sizes) the platform accepts
> and recommends for ads — images and video. Companion to
> `core-operations.md`; does not repeat the upload mechanics.

## Quick overview

| Format | Ratio | Min. dimension | Recommended size | Max. size | Notes |
| --- | --- | --- | --- | --- | --- |
| `chat_card` creative image — single (`file_id` / `source_image_url`) | **1:1 (square)** | **640 × 640 px** (API) | **1080 × 1080 px** | **1200 × 1200 px** (Ads Manager) | PNG / JPG (Ads Manager) or **JPEG / PNG / WebP** (`POST /upload`); must be **publicly accessible** and open directly as an image |
| `chat_card` creative images — **multiple** (4–6, `file_ids`) | **1:1 (square)** each | **640 × 640 px** | **1080 × 1080 px** | same | **4–6 distinct** `file_id`s in `creative.file_ids`, one `title`/`body`/`target_url`; only on accounts with multi-image enabled (see "Multi-image ads") |
| Product image (product feed) | 1:1 | per feed | per feed | not specified | The feed supplies it (`image_url`); `product_ad_template` does **not** upload its own file |
| Account favicon (`account_favicon`) | 1:1 | **128 × 128 px** (API) | square, legible at small size | not specified | JPEG / PNG / WebP; discrepancy: `account-management.md` says **≥ 256 × 256** |
| Video | — | — | — | — | **Unverified** — neither self-serve nor the API publish a video spec (see "Video" below) |

- The platform has **a single creative type**: `chat_card` (title + body +
  URL + image) or `product_ad_template`. `chat_card` takes **one image**
  (`file_id`) or — on accounts with multi-image enabled — **4–6 images**
  (`file_ids`, see "Multi-image ads"). Ratios are always **1:1**; neither the
  API nor Ads Manager expose 9:16 / 4:5 / 16:9 or placement choices.
- **Dimension band 640–1200 px per side**: 640 px is the API minimum,
  1200 × 1200 px is the Ads Manager ceiling. **1080 × 1080** fits both and
  is the safe choice.
- The maximum **file size in bytes** for a creative image is **not stated in
  the official docs** → **unverified**. (Also mind your transport's
  request-body cap; see `core-operations.md`.)

## By placement / objective

- **There is exactly one placement:** the ad renders **below the ChatGPT
  answer** as a sponsored block; it is not served inside the answer, and
  users on Plus/Pro/Business/Enterprise plans see no ads. The creative
  format does **not** change with placement.
- **The objective (`bidding_type`) does not change the creative format.**
  `impressions` (Views), `clicks` (CPC) and `conversions` (oCPC/oCPM) change
  only pricing and optimization — the creative is the same `chat_card`. The
  objective is additionally locked after create (see
  `core-operations.md`).
- **Platform targeting** (`ios_app`, `android_app`, `desktop_web`,
  `ios_web`, `android_web`) is targeting only; it does not create
  per-platform creative variants or different ratios.
- **Product-feed campaigns** generate multiple product cards (a
  multi-product carousel) from the feed. The card takes image, title, stars,
  price/sale price and brand **from the product**; engagement is measured
  with `product.carousel_product_card_impressions` / `_clicks` (a card
  impression is **not** a billable ad impression). You do not build the
  carousel as an asset — it emerges from the feed and the template.
- Practical consequence: **a single image must carry the entire visual** and
  stay legible at thumbnail size. Do not assume a large render or motion. On
  accounts with **multi-image** enabled, several static squares carry the
  visual with the same text and destination (see "Multi-image ads") — still
  no other ratio and no video.

## Video

- **Unverified — currently not supported.** Neither the Ads API nor the
  Ads Manager Help Center publish any ratio, dimension, codec, format,
  length or size for video, and `creative.type` knows only `chat_card` and
  `product_ad_template`. There are no endpoints or fields for a video asset
  either.
- The [Ad policies](https://openai.com/policies/ad-policies/) mention "copy,
  images **or video**" as general policy language about what the rules cover
  — **that is not a specification nor confirmation that video can be
  uploaded**. Treat it as policy wording, not as a format.
- Secondary sources (e.g. indexlab.ai, ioquery.fr) mention "no video unit"
  in self-serve; that is **unofficial** and consistent with the absence in
  the official docs.
- **Do not invent MP4/MOV dimensions or limits.** If a brief requires video,
  verify the current state in Ads Manager and with the OpenAI account team;
  until then, do not use video for ChatGPT Ads.

## How the API carries it (fields)

| Field / object | Where | What it defines |
| --- | --- | --- |
| `creative.type` | `ad` (`POST /ads`) | `chat_card` (standard card) or `product_ad_template` (feed) |
| `creative.title` | `ad` | **3–50 characters** (Ads Manager recommends **16–24**) |
| `creative.body` | `ad` | **max 100 characters** (Ads Manager recommends **32–48**) |
| `creative.target_url` | `ad` | destination of the `chat_card`, HTTP/HTTPS, **≤ 2,048 characters**, reachable by OpenAI crawlers |
| `creative.file_id` | `ad` | ID from `POST /upload`; **`chat_card` only** — the single creative image |
| `creative.file_ids` | `ad` | **4–6 distinct** IDs from `POST /upload` in display order (multi-image `chat_card`); **never together with `file_id`** |
| `creative.images` | `ad` (response only) | read: ordered array of `{item_id, file_id, image_url}` on multi-image; `file_id` and `image_url` can be `null` — resolve URLs via `GET /ads/{id}` |
| `creative.price` | `ad` | `product_ad_template` only, e.g. `{{product.price}}` |
| `POST /upload` | ad_account | returns `file_id`; takes `image_url` (JSON) or multipart; `purpose=account_favicon` for favicons |
| `source_image_url` | Bulk `ad.create` | public image URL — Bulk does **not use `file_id`** |
| `product_ad_template` | `ad` | **requires neither `file_id` nor `target_url`**; the selected feed product supplies image and URL; macros `{{brand}}`, `{{product.title}}`, `{{product.body}}`, `{{product.price}}`; max **1** non-archived per ad group |
| `account_favicon` | ad_account (brand) | `POST /upload` with `purpose=account_favicon` → `favicon_file_id` into `POST /ad_account/brand`; min **128 × 128**, goes through review |
| `review_status` | `ad` | `in_review` / `approved` / `rejected`; editing a creative = a new version + a new review |

## Multi-image ads (4–6 images)

Verified against the official documentation **2026-10-28** (API changelog
**2026-10-26**). The feature is **gated per account** ("enabled accounts");
you cannot determine eligibility from the skill — check with the OpenAI
account team, otherwise the create is simply rejected.

- **Shape:** the same `creative.type: "chat_card"`, but instead of `file_id`
  send `creative.file_ids` with **4–6 distinct** IDs from `POST /upload` in
  display order. One `title`, `body` and `target_url` for all images;
  `file_id` **or** `file_ids`, never both.
- **Suitable campaign:** **standard** Reach, Clicks or Conversions (not
  product-feed). **Fixed bidding**, unless the account also has multi-image
  automatic bidding enabled — that is a **separate** account enablement with
  no dated announcement.
- **Does not accept:** `image_crop`, `price`, `business_agent_id`.
- **Response:** `creative.type` stays `chat_card` and an ordered
  `creative.images` array is added (`item_id`, `file_id`, `image_url`;
  `file_id` and `image_url` can be `null`). Resolve image URLs via
  `GET /v1/ads/{ad_id}`; for creates use the uploaded `file_id`, not the
  `image_url` from the response.
- **Update:** send `type`, `title`, `body`; **omitting `file_ids` keeps the
  images**, a new array (4–6 distinct) replaces them; omitting `target_url`
  keeps the destination. Do not send the singular `file_id` in a multi-image
  ad update. **Single → multi** requires a **new ad**, not an update.
- **Bulk API:** multi-image in bulk `ad.create`/`ad.update` is **not
  documented** (bulk `ad.create` takes the singular `source_image_url`) →
  verify in the current Bulk reference, do not guess.

Regression scenario (so the "single image only" claim does not return):
`campaign-management.md` must contain a section *Create an ad with multiple
images* with `file_ids` (4–6), and `api-overview.md` a changelog entry
**October 26, 2026**. If both exist, `file_id`-only text in this reference is
a skill bug.

## What the platform rejects / limits

- **Non-square image** — Ads Manager requires square; 9:16 / 4:5 / landscape
  are not supported ratios.
- **Outside 640–1200 px per side** (API min 640; Ads Manager ceiling
  1200 × 1200) → rejected or not accepted.
- **A URL that does not return the image directly** (preview page,
  sign-in, sharing page) → upload fails. The image must be **publicly
  accessible** (self-hosted domain/CDN, S3/CloudFront, public Drive).
- **Unsupported file type**: Ads Manager accepts only **PNG / JPG**; the
  API additionally **WebP**.
- **Title < 3 or > 50**, **body > 100**, **URL > 2,048** characters.
- **Multi-image:** fewer than 4 / more than 6 images, **duplicate** file IDs,
  or both shapes at once (`file_id` and `file_ids`) → rejected. Multi-image
  ads do **not** accept `image_crop`, `price` or `business_agent_id`.
- **`target_url` blocked** for OpenAI user agents (OAI-AdsBot,
  OAI-SearchBot) or IP.
- **Policy content**: material must not violate the Ads Policies
  (misleading, prohibited categories, imitating the ChatGPT UI). This
  covers copy, image **and** landing page; an approved creative must not
  link to a page with prohibited content. Review: `in_review` →
  `approved` / `rejected`.
- **Capacity:** 5,000 campaigns, 5,000 ad groups, 5,000 active/paused ads
  per account.
- **Unknown / unverified:** maximum image size in **bytes**; the API's exact
  validation behavior for WebP (the API docs list it, Ads Manager does not);
  the favicon discrepancy **128 vs 256 px**.

## Sources

- <https://developers.openai.com/ads/campaign-management.md> — JPEG/PNG/WebP, ≥ 640 × 640 px, title/body/URL limits, upload → `file_id`; section *Create an ad with multiple images* (`file_ids` 4–6, gating, fixed bidding, update rules). Verified 2026-09-29; multi-image 2026-10-28.
- <https://developers.openai.com/ads/api-overview.md> — changelog **October 26, 2026**: multi-image ads (4–6 `file_ids`, `creative.images`, enabled accounts). Verified 2026-10-28.
- <https://developers.openai.com/ads/api-reference/ads.md> — `chat_card`/`product_ad_template`, required fields, `product_ad_template` max 1/ad group. Verified 2026-09-29.
- <https://developers.openai.com/ads/api-reference/files.md> — `POST /upload`, `file_id`, favicon **≥ 128 × 128**. Verified 2026-09-29.
- <https://developers.openai.com/ads/api-partner-setup.md> — favicon ≥ 128 × 128, brand review. Verified 2026-09-29.
- <https://developers.openai.com/ads/account-management.md> — favicon "at least **256 × 256**" (discrepancy vs 128 px). Verified 2026-09-29.
- <https://developers.openai.com/ads/product-feeds.md> — `product_ad_template`, macros, image/URL from the product. Verified 2026-09-29.
- <https://help.openai.com/en/articles/20001209-launch-campaigns> — image **PNG/JPG, square, max 1200 × 1200**, public; title 16–24 / max 50; copy 32–48 / max 100. Verified 2026-09-29.
- <https://help.openai.com/en/articles/20001217-troubleshooting-common-issues> — "images won't upload": PNG/JPG, square, ≤ 1200 × 1200, direct image. Verified 2026-09-29.
- <https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics> — ad format, placement below the answer, no ads on paid plans. Verified 2026-09-29.
- <https://help.openai.com/en/articles/20001212-create-ads-for-chatgpt-ads> — image best practices, creative variations. Verified 2026-09-29.
- <https://help.openai.com/en/articles/20001268-create-campaigns-from-product-feeds> — product-feed formats and ad template. Verified 2026-09-29.
- <https://openai.com/policies/ad-policies/> — assets (copy, images or video), review, prohibited categories. Verified 2026-09-29.
