# Pinterest Ads creative formats

> **Provenance:**
> <https://help.pinterest.com/en/business/article/pinterest-product-specs>,
> <https://help.pinterest.com/en/article/review-pin-specs>,
> <https://help.pinterest.com/en/business/article/promoted-pins-overview>,
> <https://business.pinterest.com/creative-best-practices/>, verified
> 2026-09-29.
> **Scope:** which formats (ratios, dimensions, file sizes) Pinterest accepts
> and recommends for advertising — images and videos, by `creative_type` /
> placement. **Note:** Pin creation and media upload are out of scope for
> this skill (upload requires a presigned S3 URL outside the API host) —
> use these formats for planning and checking supplied assets, not for
> uploading.

## Quick overview

| Format | Ratio | Min. dimension | Recommended dimension | Max. size | Note |
| --- | --- | --- | --- | --- | --- |
| Standard image | **2:3** | — (not officially specified) | **1000 × 1500** | 20 MB desktop / 32 MB in-app | `.PNG`/`.JPEG`; ratios above 2:3 (and above 2:4.2) are cropped in the feed |
| Standard video (standard width) | 1:1, 2:3, 4:5, **9:16** | 4 s | 6–15 s, 1:1 or vertical | 2 GB | `.MP4`/`.MOV`/`.M4V`, H.264/H.265, max 15 min |
| Max width video | 1:1, 16:9 | 4 s | 6–15 s | 2 GB | must not exceed 1:1 height; paid only |
| Carousel | 1:1 or 2:3 | — | 2:3 | 20 MB / image | 2–5 images, all the same ratio |
| Collections | hero and secondary 1:1 or 2:3 | — | 1:1 for secondary | 10 MB / image | 1 hero + 3–24 secondary |
| Idea ads | **9:16** | — | **1080 × 1920** | 2 GB mobile / 100 MB web | video ≤ 5 min per page |
| Showcase / Quiz | 2:3 (title and cards), feature 1:1 | — | 1000 × 1500 | 32 MB | video 3–60 s |

## By creative_type / placement

| `creative_type` | Placement / format | Image | Video |
| --- | --- | --- | --- |
| `REGULAR` | Standard image Pin | 2:3, 1000 × 1500, PNG/JPEG | — |
| `VIDEO` | Standard width video | — | 1:1 / 2:3 / 4:5 / 9:16, ≤ 2 GB, 4 s–15 min |
| `MAX_VIDEO` | Max width video | — | 1:1 or 16:9 (must not exceed 1:1 height) |
| `CAROUSEL` | Carousel (non-Sales) | 1:1 or 2:3, 2–5 items, 20 MB/item | — |
| `SHOPPING` | Shopping | same as standard image/video | same as standard |
| `COLLECTION` | Collections | hero 1:1/2:3 (10 MB) + 3–24 secondary, all 1:1 or 2:3 | hero video ≤ 2 GB, 4 s–15 min, 1:1 / 2:3 / 9:16 |
| `IDEA` | Idea ads | 9:16, 1080 × 1920 | ≤ 5 min / page, 1080 × 1920 |
| `SHOWCASE` | Showcase | title and cards 2:3, feature 1:1 static | 3–60 s, ≤ 32 MB |
| `QUIZ` | Quiz | title and results 2:3 | 3–60 s, ≤ 32 MB |
| `MAX_WIDTH_REGULAR_COLLECTION` | Max width collections (static hero) | hero 1:1/2:3, secondary min. 4, 1:1 or 2:3, 10 MB | — |
| `MAX_WIDTH_VIDEO_COLLECTION` | Max width collections (video hero) | — | hero 1:1 or 16:9, ≤ 2 GB, 4 s–15 min |
| `COLLAGE`, `APP` | Collage / app install | no dedicated official spec page — **verify in the current reference** | — |

`SHOP_THE_PIN` is deprecated → use `COLLECTION`.

## Video

- Container: `.MP4`, `.MOV` or `.M4V`; encoding **H.264 or H.265**.
- Length: standard/max width and collections **4 s to 15 min**, recommended
  **6–15 s**; Idea ads ≤ 5 min per page; Showcase/Quiz 3–60 s.
- Ideal coverage: `9:16` for standard width and Idea (full-bleed), `1:1` for
  max width and secondary elements; `2:3` and `4:5` are valid only for
  standard width.
- The first frame often shows as the static preview (cover image) — design
  it to carry the message on its own.
- **Safe zones (video Pin):** top 270 px, left 65 px, right 195 px, bottom
  790 px; Idea ads bottom 440; Showcase 342 × 430; Quiz 342 × 376.

## How the API carries it (fields: creative_type, pin_id)

| Field / object | Where | What it sets |
| --- | --- | --- |
| `creative_type` | ad create/update | The creative type (`REGULAR`, `VIDEO`, `CAROUSEL`, `MAX_VIDEO`, …) — see the table above. |
| `pin_id` | ad create | Reference to an **existing** Pin holding the asset; dimensions and ratio are properties of the Pin, not API fields. |
| `destination_url`, `click_tracking_url` | ad | Destination and tracking; they do not affect the format. |
| `carousel_*` | ad | Carousel fields (the individual cards), when the type is `CAROUSEL`. |
| `media_source`, `media_id` | Pin/`/media` | Upload paths — out of scope for this skill (presigned S3 outside the API host); listed for context only. |

The API itself does not validate dimensions against the table — the format
surfaces only when the Pin is processed and reviewed. So check ratio and
file size on the supplied asset beforehand.

## What the platform rejects / limits

- **Images** are converted to 8-bit RGB JPEG; upload PNG in **sRGB** (custom
  color profiles are unsupported and shift colors).
- **Ratios above 2:3** (specifically above 2:4.2 width:height) are **cropped**
  in people's feeds — do not place text or logos outside the safe zone.
- **Video ratios:** valid are "shorter than 1:2 (w:h), taller than 1.91:1";
  in practice 1:1, 2:3, 3:4, 4:5, 9:16 (ads) resp. 1:2–1:1 (organic Pins).
- **Carousel / Collections:** all cards must share the **same** ratio;
  non-1:1 secondary elements are center-cropped.
- **GIFs** are not supported (Collections explicitly); Idea/Showcase/Quiz
  require video only on iOS/Android.
- **Minimum dimension:** the official ad-spec pages do not state one.
  Secondary sources cite 600 × 600 px, and the Pinterest catalog requires
  `image_link` **min. 1000 × 1500 px** (`additional_image_link` min.
  75 × 75) — **verify in the current reference**; do not treat 600 × 600 as
  confirmed by an official source.

## Sources

- <https://help.pinterest.com/en/business/article/pinterest-product-specs> — verified 2026-09-29
- <https://help.pinterest.com/en/article/review-pin-specs> — verified 2026-09-29
- <https://help.pinterest.com/en/business/article/promoted-pins-overview> — verified 2026-09-29
- <https://business.pinterest.com/creative-best-practices/> — verified 2026-09-29
- <https://help.pinterest.com/en/business/article/before-you-get-started-with-catalogs> — verified 2026-09-29
