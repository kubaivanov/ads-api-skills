# TikTok ads — accepted and recommended creative formats

> **Provenance:** official TikTok help and API documentation —
> `ads.tiktok.com/help` (Auction In-Feed `tiktok-auction-in-feed-ads`,
> Reservation In-Feed `tiktok-reservation-in-feed-ads-reach-frequency`,
> TopView `tiktok-reservation-topview`, Carousel
> `specifications-for-carousel-ads`, Pangle
> `specifications-for-pangle-ad-assets`, Global App Bundle
> `global-app-bundle-video-ad-specifications` /
> `...-image-ad-specifications`, Travel Ads
> `list-of-creative-specifications-for-travel-ads`, Spark Ads
> `spark-ads`) and `business-api.tiktok.com/portal/docs` + the official
> SDK `tiktok/tiktok-business-api-sdk`; verified 2026-09-29.
> **Scope:** which formats (aspect ratios, dimensions, file sizes, lengths)
> TikTok Ads accepts and recommends for an ad — video and images, by
> placement. Complements the upload mechanics in `core-operations.md`; it
> does not repeat them.

## Quick overview

| Format | Ratio | Min. dimension | Recommended dimension | Max. size | Note |
| --- | --- | --- | --- | --- | --- |
| In-Feed video (non-Spark) | 9:16 | 540×960 | 1080×1920 | ≤500 MB | 9:16 recommended; also 16:9 ≥960×540, 1:1 ≥640×640 |
| In-Feed video (Spark, pull) | per the organic post | — | original | no limit | No restrictions, max 10 min |
| TopView (non-Spark / push) | 9:16 | 540×960 | 1080×1920 | ≤500 MB | 5–60 s, recommended 9–15 s, bitrate ≥2500 kbps |
| Reservation in-feed (Top Feed / R&F) | 9:16 | 540×960 | 1080×1920 | ≤500 MB | Also 16:9 / 1:1; 5–60 s, recommended 9–15 s |
| Carousel (standard) | 1:1 (also 16:9 / 9:16) | 640×640 | 1080×1080 | ≤100 KB per image | 2–35 images, music mandatory |
| Image — Global App Bundle | 9:16 | 720×1280 | 1080×1920 | ≤100 MB | JPG / JPEG / PNG |
| Image — Pangle (TikTok Ad Network) | 9:16 / 16:9 / 1:1 | 640×640 | 1200×628 / 640×640 / 720×1280 | ≤100 MB | depends on placement |
| Profile photo | 1:1 | — | 98×98 | <50 KB | keep the key in the center 66×66 px |

Note: the official docs give the vertical **minimum as 540×960 px**
(720p+ for GAB); the **1080×1920** in the table is a recommended
production standard, not a quote — it sits above the minimum and is
therefore safe.

## By placement (In-Feed, TopView, Spark Ads, carousel/image)

- **In-Feed (auction, Standard feed)** — the only format for video;
  images do not run here (see below). Non-Spark: 9:16 ≥540×960
  (recommended), 16:9 ≥960×540, 1:1 ≥640×640,
  `.mp4 .mov .mpeg .3gp .avi`, length **up to 10 min**, ≤500 MB, bitrate
  **≥516 kbps**. Spark Ads (pull) has no restrictions on ratio,
  resolution, type, length or size (the cap is 10 min on the source
  post).
- **TopView** — 9:16, ≥540×960, `.mp4 .mov .mpeg .3gp`, **5–60 s**
  (recommended 9–15 s), ≤500 MB, bitrate **≥2500 kbps**. Requires
  pre-approval; the same creative must not run elsewhere on the same
  day. First 3 s: no white background, no horizontal trailer, keep key
  elements away from the TikTok logo / skip / swipe zones.
- **Reservation in-feed (Top Feed, Reach & Frequency)** — like auction,
  but bitrate **≥2500 kbps** and a recommended length of 9–15 s. The
  safe zone shrinks with caption length and interactive add-ons.
- **Spark Ads** — boosts an organic post; the spec equals the original
  post's dimensions. In the API it goes through `identity` / an existing
  `video_id`, not a fresh upload.
- **Carousel (standard)** — images instead of video: **2–35 images**,
  JPG/JPEG/PNG, **≤100 KB per image** (recommended), resolutions
  horizontal 1200×628, **square 640×640**, vertical 720×1280. Music is
  **mandatory** (`.mp3`, ≥2 s, ≤10 MB). One caption and CTA for all
  images, one URL. The VSA (catalog) carousel shows 2–20 catalog images.
- **Image ads** — do **not** exist in TikTok in-feed auction; only
  **Global App Bundle** and **Pangle / TikTok Ad Network** support them
  (plus Pangle-exclusive banners 600×500, 640×200, 640×100). A GAB
  image: JPG/JPEG/PNG, ≤100 MB, ratios as video (9:16 ≥720×1280). Pangle
  images and carousel (up to 50 images): ≤100 MB.
- **Travel Ads** — video 9:16 ≥540×960 (recommended), 16:9 ≥960×540,
  1:1 ≥640×640, `.mp4 .mov .mpeg .3gp .avi`, **5–60 s** (recommended
  21–34 s), ≤500 MB, ≥516 kbps; catalog product images `.jpg`/`.png`,
  min **500×500 px**.

## Video (length, fps, codec)

- **Length:** auction **up to 10 min**; reservation formats, TopView and
  Travel Ads **5–60 s** (9–15 s recommended for brand, 21–34 s for
  Travel Ads); Spark pull unlimited (max 10 min on the source post).
- **Container:** `.mp4` and `.mov` universally; `.mpeg`, `.3gp`, `.avi`
  on some placements. Prefer **MP4**.
- **Codec:** the official help pages do not state a codec; typically
  H.264 + AAC — treat as unverified and check if a video fails.
- **FPS:** the official specs do not state fps (unverified).
- **Sound:** required — a silent video is a flaw (`NO_BGM`).
- **Bitrate:** ≥516 kbps (auction, Travel, GAB), ≥2500 kbps (TopView,
  R&F).

## How the API carries formats (fields: `video_id`, `image_file`, `upload_type`)

| Field / object | Where | What it determines |
| --- | --- | --- |
| `video_id` | `creatives[*]` in `/ad/create/` | which uploaded video the ad uses |
| `image_ids` | `creatives[*]` | image / video cover (for a cover **only one** ID) |
| `ad_format` | `creatives[*]` | `SINGLE_VIDEO` vs. carousel — the creative's shape |
| `upload_type` | upload | `UPLOAD_BY_FILE` / `UPLOAD_BY_URL` / `UPLOAD_BY_FILE_ID` / `UPLOAD_BY_VIDEO_ID` |
| `video_file` + `video_signature` | `/file/video/ad/upload/` | video + locally computed MD5 |
| `image_file` + `image_signature` | `/file/image/ad/upload/` | image + locally computed MD5 |
| `flaw_detect` / `auto_fix_enabled` / `auto_bind_enabled` | upload | flaw detection, fixing, adding the result to the library |
| `displayable`, `width`, `height`, `duration`, `bit_rate`, `allowed_placements`, `size` | `/file/video/ad/search/` response | post-processing metadata = the "video is ready" signal |

The upload mechanics (multipart, MD5, ready-check) are not repeated here —
they live in `core-operations.md`. That includes verifying a video's
actual dimensions and length from the metadata after the ready-check,
never by estimate.

## What the platform rejects / limits (flaw_types: LOW_RESOLUTION, ILLEGAL_VIDEO_SIZE)

The platform detects video flaws and returns them as `flaw_types` (with
`flaw_detect=true`, or from `/video/fix/task/`):

- `LOW_RESOLUTION` — video below the minimum resolution,
- `ILLEGAL_VIDEO_SIZE` — disallowed file size / dimension,
- `NO_BGM` — missing audio track,
- `BLACK_EDGE` — black edges (letterbox/pillarbox),
- `ILLEGAL_DURATION` — length outside the allowed range.

`core-operations.md` covers the first two; treat the remaining three as
an extension of the same list (official SDK and `/video/fix/task/`
types). With `auto_fix_enabled=true` the platform fixes the flaws
(`fix_task_id`); with `auto_bind_enabled=true` the fixed video appears in
the library.

Other common rejection reasons per the help docs: a watermark (including
a TikTok watermark) in the creative, a creative imitating the TikTok UI,
transparent/white background (it never renders — UI text is white),
missing sound, horizontal video on a placement requiring vertical, and
contact details / QR codes.

## Choosing a format

- TikTok natively accepts **9:16, 1:1 and 16:9** (plus Pangle-specific
  ratios). **4:5 is not an accepted ratio** — do not export it as a
  TikTok creative.
- In-feed auction has **no standalone image ads**; images deliver only
  via Carousel and Pangle / Global App Bundle placements.
- **9:16 vertical video** (≥540×960; 1080×1920 recommended) is the
  workhorse for in-feed campaigns. Square 1080×1080 images clear the
  carousel minimum (640×640) and work in Pangle / GAB image placements.
- A missing format blocks the placement: produce the 9:16 video (and 16:9
  where needed) before planning campaigns on the placements that require
  them.

## Sources

- <https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/tiktok-reservation-in-feed-ads-reach-frequency> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/tiktok-reservation-topview> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/specifications-for-carousel-ads> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/specifications-for-pangle-ad-assets> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/global-app-bundle-video-ad-specifications> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/global-app-bundle-image-ad-specifications> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/list-of-creative-specifications-for-travel-ads> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/spark-ads> — verified 2026-09-29
- <https://ads.tiktok.com/help/article/ad-set-up> — verified 2026-09-29
- <https://business-api.tiktok.com/portal/docs/upload-videos-images-and-music/v1.3> — verified 2026-09-29
- <https://github.com/tiktok/tiktok-business-api-sdk> (`flaw_types`, `/video/fix/task/` types) — verified 2026-09-29
