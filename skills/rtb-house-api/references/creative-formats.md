# RTB House — accepted and recommended creative formats

> **Provenance:** rtbhouse.com (blog, fashionuk, next-gen-tech,
> offer/branding, for-agencies), inventoryguidelines.rtbhouse.com
> (direct-ads, prebid-integration) and the IAB New Ad Portfolio Fixed Size
> Spec — full links in Sources, verified 2026-09-29.
> **Scope:** which formats RTB House accepts and recommends for advertising
> (banners, dynamic/feed creatives, and video where relevant). **Note:** no
> creative upload API exists — creatives are deployed in the panel and
> dynamic banners are rendered from a product feed.

## Quick overview

RTB House does not publish a standalone "creative spec sheet" for
advertisers. The key fact is that **the environment is OpenRTB/IAB**: the
publisher defines the slot and RTB House delivers the creative in the sizes
the inventory accepts ("any value in pixels, as long as present in IAB
standards"), so the standard IAB set is the foundation.

| Format / banner | Size | Ratio | Max size (IAB) | File format | Note |
| --- | --- | --- | --- | --- | --- |
| Medium Rectangle | 300×250 | 6:5 | 150 kB init / 300 kB subload | JPG, PNG, GIF, HTML5 | Most common format; RTB House cites it as the reference example |
| Large Rectangle | 336×280 | 6:5 | 150 / 300 kB | JPG, PNG, GIF, HTML5 | Same bucket as 300×250 |
| Half Page | 300×600 | 1:2 | 250 / 500 kB | JPG, PNG, GIF, HTML5 | More premium, higher CTR |
| Billboard | 970×250 | 3.88:1 | 250 / 500 kB | JPG, PNG, GIF, HTML5 | Headline format |
| Leaderboard | 728×90 | 8:1 | 100 / 200 kB | JPG, PNG, GIF, HTML5 | Tablet/desktop |
| Wide Skyscraper | 160×600 | 1:3.75 | 150 / 300 kB | JPG, PNG, GIF, HTML5 | Sidebar |
| Mobile Banner | 320×50 | 6.4:1 | 50 / 100 kB | JPG, PNG, GIF, HTML5 | Mobile, smallest by size |
| Grid / fluid | per slot | fluid | per IAB grid | HTML5 (feed-aware) | No fixed size — see Banner families |
| Native | per slot | responsive | per IAB grid | HTML5 | Text + image; the image slot is typically 300×250 |
| Video (in-stream/out-stream) | 16:9 (recommended) | 16:9 / 4:3 | ~10 MB / 30 s (IAB recommended) | MP4 (H.264), WebM | RTB House offers video but publishes no own limit — see Video / CTV |
| Video (social ratios) | 1:1, 9:16, 4:5 | 1:1 / 9:16 / 4:5 | per VAST/inventory | MP4 | Common in video inventory; not verified for RTB House |

**Weights:** `init` = initial load, `subload` = host-initiated sub-load;
counted after GZIP and including all creative files. A static image's weight
equals its bucket's initial limit. Exact IAB buckets: <180k px → 50/100 kB,
180–300k → 100/200, 300–500k → 150/300, 700–900k → 250/500 (2× density).

## Banner families (High-Performance, Grid, dynamic from feed)

- **Dynamic banners from a product feed** — the foundation of retargeting.
  RTB House automatically generates personalized product banners (DCO) from
  a catalog; the algorithm drives product selection, and the advertiser
  supplies a feed, not a finished banner.
- **High-Performance Banner (HPB)** — a feed-driven template: deep learning
  picks products that alternate, enlarge and give way to the next one.
- **Grid Banner / Fitted Grid** — "feed-aware", fills every pixel of the
  slot; flexible, combines with any format (fluid/template).
- **Custom-Made Banner** — brand-based, product + brand image in sequence.
- **Rich-media family (Creatives Lab):** Zipper, Offer as Video Banner,
  Survey, Like/Dislike, Cube, Stories, Search / Switch / Yes-No / Chat
  banners.
- **Native and showcase** — responsive native banners and multi-slot
  showcases (Direct Ads API: `type` = `display` / `display-showcase` /
  `native-showcase`).

## Video / CTV (where relevant)

- RTB House **does offer video**: in-stream and out-stream, "Streaming Video
  Ads" (personalized), in branding campaigns billed CPCV/CPM/vCPM.
- **CTV** is available through inventory partners ("network of inventory
  partners, including CTV"), primarily in the branding/agency offering.
- **RTB House has no public video spec of its own.** Use IAB/VAST defaults:
  max ~30 s (7–15 s recommended), max ~10 MB, MP4 (H.264/AAC) as primary
  plus WebM; 16:9 or 4:3, 1080p preferred, 480p minimum. Treat social ratios
  (1:1, 9:16, 4:5) only where the inventory confirms them.
- **Video from feed** = "Offer as Video Banner": a short clip hard-coded
  inside the banner, not a classic VAST spot.

## Feed-first accounts

Accounts that run exclusively from a product feed need **no static banner
assets**: dynamic banners (High-Performance, Grid) are rendered per offer,
so feed quality — image, title, price, availability — is the only lever that
affects them. Per RTB House integration feed guidance, feed images should be
JPG or PNG and at least ~100×100 px.

Prepare static IAB banners (300×600, 970×250, 728×90, 160×600, 320×50 and
the exact 300×250/336×280) only when a branding or custom creative outside
the feed is planned. Social aspect ratios (1:1, 9:16, 4:5) have no direct
counterpart in the IAB display set, and out-stream/CTV video needs a 16:9
asset.

## How the API carries this (read-only: `/rtb-creatives`, `previews[]`)

`GET /v5/advertisers/{hash}/rtb-creatives?activeOnly=` returns the list of
creatives; no write or upload endpoint exists. Dimensions are not
configuration — they are **previews** of what is deployed in the panel.

| Field / object | Where | What it determines |
| --- | --- | --- |
| `hash` | `data[]` | Creative identifier (report `groupBy=creative`). |
| `status` | `data[]` | Active/inactive state of the creative. |
| `names.family` | `data[].names` | Banner family (e.g. High-Performance / Grid). |
| `names.business`, `names.packBusiness` | `data[].names` | Business classification / creative package. |
| `previews[].width`, `.height` | `data[].previews[]` | **Banner dimensions in px** — read the real set of sizes here. |
| `previews[].offersNumber` | `data[].previews[]` | How many feed offers the banner displays (feed-driven dynamics). |
| `previews[].previewUrl` | `data[].previews[]` | Preview image (read-only / visual check). |
| `subcampaigns`, `activeOnly` | query parameters | Filter by subcampaign / active-only creatives. |

Creative **upload through the API does not exist** and the API offers only
`GET` and `PUT` (no `POST`). New creatives and their formats are created in
the panel.

## What the platform rejects / limits

- **Unsupported size outside IAB** — a slot the inventory does not offer
  will not receive delivery (even if the banner is technically valid).
- **Exceeded creative weight** — above the IAB K-weight limit the creative
  does not load; HTML5 above the initial limit must be polite-load.
- **Missing/invalid feed** — a dynamic banner without an image, title or
  offer link has nothing to render; missing images block delivery.
- **Incompatible file format** — outside JPG/PNG/GIF/HTML5 (banner) or
  MP4/WebM (video) the creative is not accepted.
- **Brand safety / content** — vulgar, misleading or illegal content is
  rejected by RTB House (ToS); Banner Creation drafts are reserved for
  approval.
- **Fully custom format** — rich-media creatives are built and approved by
  the RTB House team ("RTB House experts define the formats and prepare
  creatives").

## Sources

- <https://www.rtbhouse.com/blog/the-catwalk-ready-collection-with-a-smarter-dress-code> — banner families (HPB, Custom, Zipper, Video, Survey) — verified 2026-09-29
- <https://fashionuk.rtbhouse.com/> — Grid/Fitted Grid, Cube, Zipper, Stories — verified 2026-09-29
- <https://www.rtbhouse.com/technology/next-gen-tech> — Creatives Lab (Search, Switch, Like/Dislike, Yes/No, Chat) — verified 2026-09-29
- <https://inventoryguidelines.rtbhouse.com/direct-ads/> — IAB sizes, display/native showcase — verified 2026-09-29
- <https://inventoryguidelines.rtbhouse.com/prebid-integration/> — `mediaTypes` banner / native / video — verified 2026-09-29
- <https://www.rtbhouse.com/offer/branding> — video branding, CPCV/CPM/vCPM — verified 2026-09-29
- <https://www.rtbhouse.com/for-agencies> — CTV inventory — verified 2026-09-29
- <https://api.panel.rtbhouse.com/api/docs/openapi.yaml> — `/rtb-creatives`, `previews[]` — verified 2026-09-29
- <https://www.iab.com/wp-content/uploads/2019/04/IABNewAdPortfolio_LW_FixedSizeSpec.pdf> — IAB K-weight grid — verified 2026-09-29
