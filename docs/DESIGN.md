# Design principles

Feature descriptions and configuration live in [README.md](../README.md).

## Interface

- Three.js, Vite and TypeScript; no runtime npm dependencies. (`package.json`)
- Machines are listed in the order `WORKSTATION`, `LAPTOP`, `SERVER`, using `MACHINE_ORDER` in `shared/types.ts`. (`shared/types.ts`)
- Interface language is English or Vietnamese, chosen with `MSC_LANG`; keep both in step. (README)
- Times are shown in the `Asia/Ho_Chi_Minh` zone; this is a stated limitation, so do not change it silently. (README)

## Mail

- Images in mail always load; there is no "show images" button.
- Mail bodies render in a sandboxed iframe without scripts and without a referrer. (`src/inbox-views.ts`)

## YouTube

- Play at the highest available resolution. (`src/youtube-tv.ts`)
- Native player controls stay off; the project draws its own control bar.
- Playback continues in the background and moves to a mini player when the user leaves the screen; it stops only on Close.

## Banned patterns

- No coloured accent stripe on one side of a card, row or callout. Use a small dot, a text tag, a light full background or an even 1px border. `grep -rnE 'border-(left|right|inline-(start|end))(-width)?: ?[2-9]px|inset [2-9]px 0' src` must return no lines.
- Installed apps do not show a "Download app" button.

## Performance and compatibility

- Keep scrolling and animation smooth: animate only `transform` and `opacity` and do not block the UI thread for more than 50 ms.
- Node 23.6 or newer. (`package.json`)

## CLI, packaging and docs

- CI builds, tests, checks the packed contents and starts the packaged hub in demo mode; keep that path working. (`.github/workflows/ci.yml`)
- The README header follows the maintainer's centred README layout with badges; badge numbers are refreshed by a workflow, do not edit them by hand. (`.github/workflows`)
