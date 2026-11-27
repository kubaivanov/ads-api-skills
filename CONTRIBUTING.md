# Contributing

Thanks for improving these skills. The bar is high on purpose: people run
these against live ad accounts.

## Structure

- One platform per skill, in `skills/<platform>-ads-api/`.
- `skills/ads-api-setup/` is the single exception: it is the install and
  onboarding skill, not a platform. It never calls an ad API, never asks for
  a credential, and keeps the same safety rules. Changes to it affect every
  newcomer, so test the five steps in order before opening a PR.
- `SKILL.md` is the entry point: YAML frontmatter (`name`, `description`),
  then the canonical skeleton from
  [docs/SKILL_TEMPLATE.md](docs/SKILL_TEMPLATE.md) — Authentication, Modes,
  Safety rules, Account probe, Core operations, Mutation gate, Output
  contract, Troubleshooting, Keeping this skill current.
- Deep API detail (endpoints, enums, limits, recipes, error catalogs) lives
  in `references/*.md`, loaded on demand. Keep `SKILL.md` lean.
- Each skill folder must work standalone: no cross-skill file references,
  no references to files outside the repo.

## Writing style

- English, imperative mood, sentence-case headings.
- Instructions the agent must always follow are bolded and numbered.
- Examples use placeholders (`<CUSTOMER_ID>`, `act_<AD_ACCOUNT_ID>`) — never
  real identifiers.
- Every skill ends with a **Last verified** line: API version, date, and
  what was verified.

## The verification bar

- Changes to endpoint contracts, fields, enums or error behavior must be
  verified against the live API (read-only verification is fine) or the
  official documentation, and the **Last verified** stamp updated.
- When a live call contradicts a skill, fix the skill — never document a
  workaround around a wrong contract.
- Keep the safety model intact: read-only default, mutation gate,
  paused-on-create, forbidden destructive operations. If you need looser
  policies, say so in your PR rather than weakening the shared sections.

## Never include

- Secrets, tokens, keys, or realistic-looking placeholder credentials.
- Real account IDs, client names, campaign names or performance numbers.
- Internal hostnames, file paths, IPs or network topology.
- Code that bypasses the credential transport (proxy-off helpers, raw
  sockets, disabled TLS verification).

## Pull requests

One skill or one coherent improvement per PR. Describe what changed, what it
was verified against (API version + date), and any behavior that changed for
the agent. New platforms are welcome — follow the template exactly and show
your verification evidence.
