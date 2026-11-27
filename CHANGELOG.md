# Changelog

## 1.0.1 — 2026-11-27

README: state the write path explicitly. The skills were never read-only —
reporting is the default, and approved changes are documented per platform.

## 1.0.0 — 2026-11-26

Initial public release: seven ads-platform API skills, ported from a
private production setup and rewritten for public use, plus
`ads-api-setup` — the install-and-onboarding skill that takes a newcomer
from folder to a first verified read-only report.

| Skill | API | Last verified |
| --- | --- | --- |
| `google-ads-api` | Google Ads API v26 | 2026-10-20 |
| `meta-marketing-api` | Meta Marketing API v26.0 | 2026-10-26 |
| `tiktok-ads-api` | TikTok Business API v1.3 | 2026-09-23 |
| `pinterest-ads-api` | Pinterest API v5 | 2026-10-14 |
| `reddit-ads-api` | Reddit Ads API v3 | 2026-11-18 |
| `chatgpt-ads-api` | OpenAI Ads API v1 | see skill stamp |
| `rtb-house-api` | RTB House Client Panel API v5 | see skill stamp |

All skills share one safety model: read-only reporting by default,
`report`/`draft`/`execute` modes, a seven-point mutation gate,
paused-on-create, forbidden delete/archive, and credential handling that
keeps secrets out of the agent entirely.
