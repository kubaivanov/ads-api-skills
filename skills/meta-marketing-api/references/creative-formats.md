# Meta Ads — recommended ad creative formats

> **Provenance:** [Meta Ads Guide — Image](https://www.facebook.com/business/ads-guide/update/image), [Video](https://www.facebook.com/business/ads-guide/update/video) and the placement pages (Marketplace, Instagram Feed/Stories/Reels/Explore home, Facebook Stories/Reels, Audience Network), [Recommended minimum image pixel requirements](https://www.facebook.com/business/help/469767027114079), [Audience Network ad specifications](https://www.facebook.com/business/help/488625428422195), Marketing API [Ad Creative](https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-creative.md), [Image Crops](https://developers.facebook.com/documentation/ads-commerce/marketing-api/image-crops), [Ads Image Crops](https://developers.facebook.com/docs/marketing-api/reference/ads-image-crops), [Asset Feed Spec](https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/asset-feed-spec) — Ads Guide numbers verified 2026-09-29, API-side sources (Asset Feed options, Dynamic Creative, Placement Asset Customization) re-verified 2026-10-26.
> **Changes 2026-10 (watch out):** Instagram **Explore Feed** (`instagram_positions=["explore"]`) is removed in v26 and create returns an error — only `explore_home` exists; Messenger **Stories** (`messenger_positions=["story"]`) is being silently removed in v26 and disappears across versions on 2026-10-27. Details at the placement table.
> **Scope:** which formats (ratios, dimensions, file sizes) Meta Ads accepts and recommends — images and videos, by placement — and **safe zones**. Complements `core-operations.md` (upload mechanics stay there); does not repeat them.

## Quick overview

| Format | Ratio | Min. dimension | Recommended dimension | Max. size | Note |
| --- | --- | --- | --- | --- | --- |
| Image — square | 1:1 | 600×600 (Marketplace 1080×1080, Right Column 254×133) | 1080×1080 | 30 MB | Marketplace, Right Column, Audience Network, carousel, catalog |
| Image — portrait (Feed) | 4:5 | width 600 (FB) / 500 (IG); height at 4:5 = 750 | 1440×1800 | 30 MB | main Facebook/Instagram Feed format |
| Image — vertical | 9:16 | 600×600 (FB Reels) / width 500 (Stories) | 1440×2560 (Stories/Reels), 1080×1920 (IG Feed) | 30 MB | Stories, Reels, IG Feed, Explore home |
| Image — landscape | 1.91:1 | width 600 | 1200×628 | 30 MB | link/landscape slots, Right Column, AN banner |
| Video — square | 1:1 | 120×120 | 1080×1080 (Reels overlay 1440×1440) | 4 GB | carousel, Reels post-loop/overlay |
| Video — portrait (Feed) | 4:5 | 120×120 | 1440×1800 | 4 GB | Facebook Feed |
| Video — vertical | 9:16 | width 250 (IG) / 500 (Reels ≥30 s, Messenger) | 1440×2560 | 4 GB | Stories, Reels, IG Feed, Explore home, Audience Network |

Images: **JPG/PNG**. Videos: **MP4/MOV/GIF** (Reels only MP4/MOV), H.264, square pixels, fixed frame rate, progressive scan, stereo AAC 128 kbps+; no edit lists or special boxes in the container.

## By placement (Feed, Stories, Reels, Audience Network, Marketplace)

> **Removed placements — do not plan creative for them:** Instagram **Explore Feed** (`instagram_positions=["explore"]`, create/update returns an error in v26; do not confuse with `explore_home`) and Messenger **Stories** (`messenger_positions=["story"]`, silently removed in v26, gone across versions from 2026-10-27). The placement enum in the API reference still lists them — the changelog takes precedence.

| Placement | Image | Video | Min. dimension / note |
| --- | --- | --- | --- |
| Facebook Feed | 4:5, 1440×1800, 30 MB | 4:5, 1440×1800, 4 GB, 1 s–241 min | image width 600, height 750; 3 % tolerance |
| Instagram Feed | 4:5, 1440×1800, 30 MB | 9:16, 1080×1920, 4 GB, 1 s–60 min | image width 500, range 400×500 – 191×100; 1 % tolerance |
| Facebook Stories | 9:16, 1440×2560, 30 MB | 9:16, 1440×2560, 4 GB, 1 s–3 min | width 500; safe zone 14 % top, 20–35 % bottom |
| Instagram Stories | 9:16, 1440×2560, 30 MB | 9:16, 1440×2560, 4 GB, 1 s–60 min | width 500; safe zone 14/35/6 % |
| Facebook Reels | 9:16, 1440×2560, 30 MB | 9:16, 1440×2560, 4 GB, no max. length | image 600×600 (no text); video without max. length |
| Instagram Reels | 9:16 (same profile) | 9:16, 1440×2560, 4 GB, 0 s–15 min | video width 250 (<30 s) / 500 (≥30 s) |
| Instagram Explore home | 9:16, 1080×1920 | 9:16, 1080×1920, 4 GB | width 250; `explore_home` is `SINGLE_IMAGE` only |
| Instagram search (`ig_search`) | 9:16 / square per creative | 9:16, 1080×1920, 4 GB | from 2026-10-06 video ads are gradually introduced in IG search results; `ig_search` for `SINGLE_VIDEO` and carousel-video, availability depends on the account |
| Ads on Facebook Reels | — | 1:1, 1440×1440, 4 GB, 4–15 s | post-loop/overlay; MP4/MOV |
| Facebook Marketplace | 1:1, at least 1080×1080, 30 MB | — | image only |
| Facebook Right Column | 1:1, at least 1080×1080 | — | desktop-only; min. 254×133 |
| Messenger Stories — **removed** | — | — | v26 silently removes `messenger_positions=["story"]` and it disappears across versions from 2026-10-27; do not plan creative for this placement. `sponsored_messages` remains. |
| Audience Network (native/banner/interstitial) | 9:16 recommended, min. 398×208 (with link 1200×628), 30 MB | up to 240 min | video 4 GB |
| Audience Network Rewarded Video | — | 9:16, at least 1080×1080, 4 GB, 3–61 s | captions not supported |

## Safe zones

**Safe zones always matter — not only for Stories and Reels.** Meta shows one
visual across many placements and crops, so edges and even the center get cut
depending on the placement, and platform UI (profile, CTA, captions,
controls) sits on top of the visual. If key content does not sit in the safe
zone, some placement will crop it away or cover it.

**Golden rule: keep the most important content (headline, logo, price, USP,
CTA) inside the central 1:1 square of the vertical visual.** If that square
survives, the creative survives not only Meta's crops but also the vertical
crop used by channels that treat `9:16` as a central square. A design built
for this square behaves correctly across channels.

- **Stories and Reels (`9:16`)** have the most aggressive crop: leave
  **~14 % top**, **~35 % bottom** and **~6 % on each side** free of text,
  logos and key elements (the top band is the profile, the bottom is the CTA
  and captions, the sides are controls). Facebook Stories video has a
  bottom band of ~20 %.
- **Feed (Facebook and Instagram, `4:5` and `1:1`)** is safer, but edges are
  still cropped in previews and various ratios — keep edges airy and key
  content inside, not on the border.
- **Marketplace, Right Column and Reels** cannot carry text in the image as
  the message — text belongs in the overlay/copy, not in the visual.
- Hold key text **above the 35 % bottom line** on Stories/Reels: the bottom
  UI band reaches deeper than generic safe-zone templates reserve, so do not
  mistake a template's reserved band for Meta's full safe zone.

## Video

- **Encoding:** H.264, square pixels, fixed frame rate, progressive scan, stereo AAC 128 kbps+. Container without edit lists.
- **Length:** Facebook Feed 1 s–241 min, Instagram Feed 1 s–60 min, Stories 1 s–3 min (split into cards when >15 s), Messenger Stories 1–60 s, Reels 0 s–15 min, Audience Network Rewarded 3–61 s.
- **Recommended length:** a short loop (6–15 s) for Reels/Stories; Meta prescribes nothing for feed.
- **Reels must not contain:** licensed music, face/camera effects, GIF, product tags, edit lists.
- **Sound captions:** optional but recommended; not supported on AN Rewarded Video.
- **Safe zone (Stories/Reels):** leave ~14 % top, ~35 % bottom and ~6 % per side free of text, logos and key elements (UI profile + CTA). Facebook Stories video: ~14 % top, ~20 % bottom. Always keep key content in the central square — see "Safe zones".

## How the API carries it (fields: object_story_spec, asset_feed_spec, image_crops, ad_formats)

| Field / object | Where | What it determines |
| --- | --- | --- |
| `object_story_spec` | Creative | Creates an unpublished Page post: `page_id` + `link_data`/`photo_data`/`video_data`. Carries `image_hash` or `video_id`, `message`, CTA and `image_crops` inside `link_data`. |
| `asset_feed_spec` | Creative | List of assets Meta picks combinations from: `images[]`, `videos[]`, `bodies[]`, `titles[]`, `descriptions[]`, `link_urls[]`, `call_to_action_types[]`, `ad_formats[]`, `asset_customization_rules[]`. `link_urls` and `ad_formats` are required. |
| `image_crops` | in `link_data` / on an image asset | Crop per ratio: keys `100x100`, `100x72`, `400x150`, `400x500`, `600x360`, `90x160`; value `[[left,top],[right,bottom]]`. One crop per image. |
| `ad_formats` (asset feed) | `asset_feed_spec` | `SINGLE_IMAGE`, `CAROUSEL`, `SINGLE_VIDEO`, `AUTOMATIC_FORMAT`. **Only one value** per asset feed; `AUTOMATIC_FORMAT` mixes images and videos across placements. |
| `asset_customization_rules` | `asset_feed_spec` | Placement Asset Customization: `customization_spec` (`publisher_platforms` + positions) + `image_label`/`video_label`. Requires **≥2 rules**; rules with `asset_feed_spec` = PAC, without rules = dynamic creative. |
| `is_dynamic_creative` | **Ad set** | `true` for dynamic creative; `false` for PAC (verify by read-back). |
| `product_set_id` | Creative | Catalog template (Advantage+ catalog ads / DPA); images come from the feed, square recommended. |

## What the platform rejects / limits

- **Sizes and types:** image >30 MB, video >4 GB, or a format other than JPG/PNG resp. MP4/MOV/GIF → rejected.
- **Minimum dimensions:** images below the minimum width (FB Feed 600, IG Feed/Stories 500, FB Reels 600) and videos below 120–500 px width depending on placement.
- **Ratio tolerance:** 1 % (Instagram) / 3 % (Facebook) — a slightly off ratio is cropped, not rejected.
- **`image_crops`:** the crop must lie inside the image, positive coordinates, same ratio as the key; supported only for `image_file`/`image_hash` — not for Page posts and **not for Facebook Stories**.
- **Asset feed:** max 30 assets total, ≤10 images, ≤10 videos, ≤5 bodies/titles/descriptions/CTAs/links; only one `ad_formats` value; on Instagram only square or landscape videos. `CAROUSEL`/`CAROUSEL_IMAGE` requires **at least 2 images**. The recommended asset for feed is `1.9:1`, 1200×628 (square on Instagram). `optimization_type` (optional) can be `ASSET_CUSTOMIZATION`, `LANGUAGE`, `PLACEMENT`, `REGULAR` or `UNIFIED_PROFILE_VISIT_DESTINATION` (the last for multidestination profile-visit ads); for PAC use `PLACEMENT`. Carousels in an asset feed must carry `child_attachments` via `adlabels` — inline definition is not supported with PAC.
- **Dynamic creative:** one ad per ad set, the ad set must be empty; `ad_formats` cannot be changed and the creative cannot be converted to a non-DC creative; supports everything except Messenger `sponsored_messages`.
- **Texts:** title recommended ≤25 characters, body ≤90, URL ≤1000, a word ≤30 characters; creative `name` ≤100 characters (details in `core-operations.md`).
- **Quick checks:** Meta does not reject text in an image automatically, but dense text lowers reach; do not put text on images for Reels/Marketplace/Right Column.

## Recommended asset set

Prepare these ratios to cover Advantage+ Placements and dynamic creative
without cropping:

- **Use directly:** `1:1` (1080×1080) for Marketplace, Right Column, Audience
  Network, carousel and Instagram Feed; `4:5` (1440×1800 recommended,
  1080×1350 acceptable) for Facebook/Instagram Feed; `9:16` (1440×2560
  recommended, 1080×1920 acceptable) for Stories, Reels, Instagram Feed and
  Explore home.
- **Placement coverage:** `1:1` + `4:5` + `9:16` together cover Advantage+
  Placements and dynamic creative — send them as distinct assets, never one
  ratio for everything.
- **1080×1920 and 1080×1350** are above the minimum but below the recommended
  1440×2560 resp. 1440×1800 for Stories/Reels and Feed; prefer the
  recommended dimensions where possible.
- **Missing from most sets:** `1.91:1` (1200×628) for landscape/link slots,
  Right Column and the AN banner. `2:3` (1000×1500) exists as a design ratio
  but Meta does not recommend it for ads.

## Sources

- https://www.facebook.com/business/ads-guide/update/image — Facebook Feed + Instagram Feed/Stories images — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video — Facebook Feed video — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/image/facebook-marketplace — Marketplace — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/image/facebook-right-hand-column — Right Column — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/image/facebook-facebook-reels — Facebook Reels image — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/facebook-facebook-reels-overlay — Ads on Facebook Reels — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/instagram-feed — Instagram Feed video — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/instagram-story — Instagram Stories video — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/image/instagram-story — Instagram Stories image — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/instagram-reels — Instagram Reels video — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/instagram-explore-home — Instagram Explore home — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/facebook-story — Facebook Stories video — verified 2026-09-29
- https://www.facebook.com/business/ads-guide/update/video/messenger-story — Messenger Stories video — **removed in v26 (across versions 2026-10-27)**; kept only as a historical source
- https://www.facebook.com/business/ads-guide/update/video/audience-network-rewarded-video — Audience Network Rewarded Video — verified 2026-09-29
- https://www.facebook.com/business/help/469767027114079 — recommended minimum pixels per placement — verified 2026-09-29
- https://www.facebook.com/business/help/488625428422195 — Audience Network ad specifications — verified 2026-09-29
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/reference/ad-creative.md — Ad Creative (fields, limits) — verified 2026-09-29
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/image-crops — Image Crops — verified 2026-09-29
- https://developers.facebook.com/docs/marketing-api/reference/ads-image-crops — Ads Image Crops (keys) — verified 2026-09-29
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/asset-feed-spec — Asset Feed Spec — verified 2026-09-29
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/asset-feed-spec/options — Asset Feed Spec options and limits — **re-verified 2026-10-26**
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/asset-feed-spec/dynamic-creative — Dynamic Creative (`is_dynamic_creative`, empty ad set, 1 ad) — **re-verified 2026-10-26**
- https://developers.facebook.com/documentation/ads-commerce/marketing-api/dynamic-creative/placement-asset-customization — Placement Asset Customization (existing posts only in Ads Manager) — **re-verified 2026-10-26**
