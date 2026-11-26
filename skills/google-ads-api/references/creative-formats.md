# Google Ads API: creative formats

> **Provenance:** official Google Ads Help and Google Ads API documentation
> (links in *Sources*), verified 2026-09-29.
> **Scope:** which formats (asset types, aspect ratios, dimensions, file
> sizes) Google Ads accepts and recommends for advertising — images and
> videos, by campaign type. Complements the "Performance Max asset groups"
> section in `core-operations.md`; it does not repeat it (minimum PMax asset
> counts and the base64 ceiling are there).

## Quick overview

| Format / asset type | Aspect ratio | Min. dimension | Recommended dimension | Max. size | Where used |
| --- | --- | --- | --- | --- | --- |
| Marketing image (`MARKETING_IMAGE`) | 1.91:1 | 600 × 314 | 1200 × 628 | 5120 KB | PMax, Demand Gen |
| Square marketing image (`SQUARE_MARKETING_IMAGE`) | 1:1 | 300 × 300 | 1200 × 1200 (Display RDA 600 × 600) | 5120 KB | PMax, Demand Gen, Search, Display |
| Portrait marketing image (`PORTRAIT_MARKETING_IMAGE`) | 4:5 | 480 × 600 | 960 × 1200 | 5120 KB | PMax, Demand Gen |
| Logo (`LOGO`) | 1:1 | 128 × 128 (Demand Gen 144 × 144) | 1200 × 1200 | 5120 KB | PMax, Display, Search, Demand Gen |
| Landscape logo (`LANDSCAPE_LOGO`) | 4:1 | 512 × 128 | 1200 × 300 | 5120 KB | PMax, Display, Demand Gen |
| Video (`YOUTUBE_VIDEO`) | 16:9, 1:1, 9:16 | – (min. length 10 s) | 1920 × 1080 / 1080 × 1080 / 1080 × 1920 | per YouTube upload | PMax, Demand Gen, YouTube, Display |
| Thumbnail (YouTube in-feed) | 16:9 | 1280 × 640 | 1280 × 720 | < 2 MB | YouTube in-feed |
| Companion banner | 5:1 | 300 × 60 | 300 × 60 | < 150 KB | YouTube (desktop only) |
| Media bundle (`MEDIA_BUNDLE`, HTML5 ZIP) | – | – | – | < 150 KB | Display upload ads |

File types: images **JPG, PNG** (the PMax API also lists **GIF**); videos
MP4/MPG/MOV/WebM/… (audio-only formats such as MP3/WAV/PCM are rejected).

## By campaign type (Search/RSA, Display, Demand Gen, PMax, YouTube)

- **Search (RSA):** the ad is text (character limits in
  `core-operations.md`). Image assets can be attached: `1:1` is
  **mandatory** (min 300 × 300, rec 1200 × 1200), `1.91:1` optional (min
  600 × 314, rec 1200 × 628); PNG/JPG, max 5120 KB, up to 20 images per
  campaign. The images must not contain text, a logo or a graphic overlay.
  Business logo `1:1` min 128 × 128. The account must be open 60+ days,
  have active Search spend and a good compliance history.
- **Display (Responsive display ads):** `1.91:1` **mandatory** (600 × 314
  / 1200 × 628, 1–15 images) and `1:1` **mandatory** (300 × 300 / 600 ×
  600, 1–15). Logos optional: `1:1` (128 × 128 / 1200 × 1200) and `4:1`
  (512 × 128 / 1200 × 300). Videos optional: `16:9`, `1:1`, **`2:3`** (not
  4:5); 1–5 of each, recommended length ~30 s (no minimum).
- **Demand Gen:** `1.91:1` **mandatory** (600 × 314 / 1200 × 628, rec 3),
  `1:1` **mandatory** (300 × 300 / 1200 × 1200, rec 3), `4:5` optional
  (480 × 600 / 960 × 1200, rec 3); logo `1:1` **mandatory** (144 × 144 /
  1200 × 1200). Videos optional but recommended: `16:9`, `9:16` or `4:5`,
  `1:1`, length **10–60 s**, 3 videos of each.
- **Performance Max:** the mandatory minimum asset set is in "Performance
  Max asset groups" in `core-operations.md`. Additionally optional:
  `PORTRAIT_MARKETING_IMAGE` 4:5 (480 × 600 / 960 × 1200, max 20),
  `LANDSCAPE_LOGO` 4:1 (512 × 128 / 1200 × 300, only when brand guidelines
  are disabled), videos `16:9`, `1:1`, `9:16` (≥ 10 s, max 15),
  `MEDIA_BUNDLE` < 150 KB. Without your own video, Google generates videos
  automatically from the assets.
- **YouTube (Video campaigns):** in-feed `16:9` 1920 × 1080, `9:16` 1080 ×
  1920, `1:1` 1080 × 1080, recommended length 15 s; video action the same
  ratios with **≥ 10 s**; reach: `16:9` (15 s skippable / 6 s bumper),
  `9:16` and `1:1` 6–60 s; masthead only `16:9` 1920 × 1080.

## Video

- **The required format is the aspect ratio, not the resolution:** Google
  requires horizontal `16:9`, square, or vertical (`9:16`; Display `2:3`,
  Demand Gen `9:16`/`4:5`). Resolution (1080 × 1920 etc.) is only a
  recommendation.
- **Minimum length:** PMax, Demand Gen and video action campaigns want
  **≥ 10 s**; a shorter video is not used for these formats. Display and
  in-feed do not require a length, and prefer ~15–30 s.
- **Upload:** a video cannot be sent as a binary asset. Use
  `YouTubeVideoUploadService` (multipart/resumable) → states `PENDING` →
  `UPLOADED` → `PROCESSED`, then `YoutubeVideoAsset` with
  `youtube_video_id`. The alternative is uploading the video via the
  YouTube Data API and referencing the ID.
- **Container:** `.MPG` (MPEG-2/4) recommended; MP4, MOV, AVI, WMV, FLV,
  WebM, HEVC also accepted; file < 256 GB; no audio-only formats.
- **`9:16` cropping:** the platform displays/crops the vertical frame; keep
  text, logo and offer inside the central square of the frame.
- Known behavior: if your creative pipeline renders short videos by
  default (e.g. ~6 s), render videos bound for Google with a duration of
  at least 10 s — PMax, Demand Gen and video action campaigns will not use
  shorter ones.

## How the API carries it (fields and enums)

| Field / object | Where | What it determines |
| --- | --- | --- |
| `asset` (`assetOperation.create`) | account (asset library) | the image/video/text asset itself; it is linked into a campaign only via a link resource |
| `asset.image_asset.data` | mutate-only | base64 image bytes (ceiling in `core-operations.md`) |
| `asset.image_asset.file_size`, `.mime_type`, `.full_size.width_pixels`, `.full_size.height_pixels` | read (GAQL) | verify size, type and dimensions before linking |
| `asset.type` (`AssetTypeEnum`) | read | `IMAGE`, `YOUTUBE_VIDEO`, `MEDIA_BUNDLE`, `TEXT`, `IMAGE` subtypes, etc. |
| `asset.youtube_video_asset.youtube_video_id` | create/read | video as a YouTube asset (a YouTube ID reference, not binary data) |
| `asset_group_asset.field_type` (`AssetFieldTypeEnum`) | PMax asset group | `MARKETING_IMAGE`, `SQUARE_MARKETING_IMAGE`, `PORTRAIT_MARKETING_IMAGE`, `LOGO`, `LANDSCAPE_LOGO`, `YOUTUBE_VIDEO`, `MEDIA_BUNDLE` |
| `campaign_asset` / `ad_group_asset` / `customer_asset` | Search, Display, Demand Gen | links an asset to a campaign / ad group (not only PMax) |
| `ResponsiveDisplayAdInfo` | Display RDA ad | `marketing_images`, `square_marketing_images`, `logo_images`, texts, `business_name` |
| `DemandGenVideoResponsiveAdInfo` (further `…MultiAssetAdInfo`, `…CarouselAdInfo`) | Demand Gen ad | `videos` (`AdVideoAsset`), `logo_images`, texts, `business_name` |
| `YouTubeVideoUploadService` (`youTubeVideoUploads:create`) | account | uploads a video to YouTube; `video_privacy` = `UNLISTED` (the only option on a Google-managed channel) |

## What the platform rejects / limits

- `ASPECT_RATIO_NOT_ALLOWED` is returned when **linking** an asset into an
  asset group, not at upload — a wrong aspect ratio surfaces only at the
  `asset_group_asset` create.
- **> 5120 KB** on an image is over the limit (both the API and the policy
  state max 5 MB).
- Search image assets: overlay (text, logo, graphics) → **disapproval**; on
  PMax overlays are allowed, but at least one image per aspect ratio
  without an overlay is recommended.
- A video < 10 s is not used for PMax/Demand Gen/action; a video upload can
  end in the `REJECTED` state (validation/policy).
- The image must be croppable to an allowed aspect ratio; assets below the
  minimum dimension, blurry, distorted or badly cropped are rejected.
- Search image assets are tied to account eligibility (60 days, spend,
  policy, suitable vertical) — they may not be available on a new account.

## Sources

- https://developers.google.com/google-ads/api/performance-max/asset-requirements — verified 2026-09-29
- https://support.google.com/google-ads/answer/17091269 — PMax specs — verified 2026-09-29
- https://support.google.com/google-ads/answer/17091672 — Demand Gen specs — verified 2026-09-29
- https://support.google.com/google-ads/answer/17090561 — Responsive display ads specs — verified 2026-09-29
- https://support.google.com/google-ads/answer/17092074 — Search campaigns specs — verified 2026-09-29
- https://support.google.com/google-ads/answer/17091270 — Video ads specs — verified 2026-09-29
- https://support.google.com/google-ads/answer/9566341 — image assets for Search — verified 2026-09-29
- https://support.google.com/adspolicy/answer/10347108 — image assets format requirements — verified 2026-09-29
- https://support.google.com/google-ads/answer/13676244 — Google Ads specs overview — verified 2026-09-29
- https://developers.google.com/google-ads/api/docs/assets/upload-videos — verified 2026-09-29
- https://developers.google.com/google-ads/api/docs/demand-gen/create-campaign — verified 2026-09-29
- https://developers.google.com/google-ads/api/docs/responsive-display-ads/create-responsive-display-ads — verified 2026-09-29
- https://developers.google.com/google-ads/api/reference/rpc/v26/AssetFieldTypeEnum.AssetFieldType — verified 2026-09-29
- https://developers.google.com/google-ads/api/reference/rpc/v26/AssetTypeEnum.AssetType — verified 2026-09-29
- https://developers.google.com/google-ads/api/fields/v26/asset — verified 2026-09-29
