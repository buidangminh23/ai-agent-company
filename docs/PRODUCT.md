# Product principles

Read this before working in the repository. Setup and configuration are in [README.md](../README.md).

## Audience and job

- A 3D office in the browser for watching and steering the coding agents (Claude, Codex, Antigravity) that run on your own machines. (README)
- It is public and MIT licensed: every user brings their own machines, accounts and `.env`. (README)

## Main flows

- See each machine as a room and each agent session as a character, with live status. (README)
- Answer pending approvals from the web once the approval hook is installed. (README)
- Optional sources: Gmail, calendar, YouTube, GitHub, site checks, quota and automations, each connected by the user's own configuration. (README)
- Try it without any real data in demo mode (`MSC_DEMO`). (README)

## Invariants

- Every number is real data. A source that is not configured says "Source not connected"; never show invented figures. (README)
- The web never approves on the user's behalf and does not replace plan approval in the Claude app. (README)
- There is no default account, channel or inbox: everything comes from the installer's configuration. (README; `.env.example` names listed in README)
- Gmail and Calendar are read only; events created in the Calendar tab are stored on the hub only. (README)
- Interop identifiers such as `minh-spark-company-human-web` keep their original names because the companion bridge depends on them. Do not rename them. (README)

## Deliberately not done

- No public Internet hosting: the hub is meant for a private network. (README)
- Three fixed machine slots (`WORKSTATION`, `LAPTOP`, `SERVER`). (README; `shared/types.ts`)
- Automatic start of the hub is provided for Windows only. (README)
- Store, sales, web traffic and personal messaging features are not part of this edition. Do not add them back without a maintainer decision. (repository layout; README feature list)

## Change rules

- Code ported from elsewhere must be scrubbed of names, addresses, account identifiers, machine identifiers and private repository names before it is committed.
- Pushing to this public repository needs explicit maintainer approval first.
- Releases are cut from `v*` tags that must match `package.json`, with notes from `CHANGELOG.md`. (`.github/workflows/publish.yml`)
