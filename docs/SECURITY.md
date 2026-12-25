# Security principles

The user-facing security notes are in the Security section of [README.md](../README.md). These are the rules for agents changing the code.

## Data handled

- Agent sessions and pending commands, mail, calendar, YouTube session and local settings, all on the user's own machines. (README)
- Local data is kept under `~/.msc-company/`. (README)

## Secrets, by name only

- Configuration comes from a `.env` file in the hub working directory (or `MSC_ENV_FILE`). Never commit it. (README; `.gitignore`)
- Secret-bearing names include `MSC_TOKEN`, `MSC_COLLECTOR_TOKEN`, `MSC_GMAIL_ACCOUNTS`, `MSC_CALENDAR_ICS` and the `MSC_YOUTUBE_*` client settings. Document names in `.env.example`, never values. (README; code under `server/`)
- The repository stores no publish token; npm releases use trusted publishing through OIDC. (`.github/workflows/publish.yml`)

## Access rules

- The hub listens on loopback only by default. Anything beyond that requires `MSC_TOKEN` and a private network. (README)
- Write actions check Origin, Host and an action header, and require the token even from localhost. Do not weaken these checks. (README)
- The web answers only a request the user chose to answer; it never approves or grants on its own. (README)
- Codex approvals are accepted only for the app builds listed in `server/reply-adapters/codex.ts`. Widen the list only after testing that build. (README; `server/reply-adapters/codex.ts`)

## What an agent must never do

- Put personal data in code, tests, fixtures, docs or commit metadata: names, personal addresses, network addresses, machine identifiers or private repository names. Use generic examples.
- Commit with a personal email address as author; use a no-reply address.
- Push to this repository without maintainer approval.
- Read, print or commit the contents of a real `.env` file. (README)

## Not decided yet

- A vulnerability reporting policy (there is no root `SECURITY.md`).
- Backup and restore of the data directory.
- Code signing for release artifacts beyond npm trusted publishing.
