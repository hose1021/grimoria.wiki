# Getting Started

## Requirements

- Node 24 and npm.
- A modern browser. The app has no runtime service.
- No Playwright install is needed to run, build or deploy. Browser checks use it
  on demand.

## Install and run

```sh
npm ci
npm run dev
```

Vite serves the source tree and prints the URL. Routes use real paths, so open
`/table`, not a hash route.

`npm ci` is needed once after checkout. `node_modules` is not committed.

## Build and serve the artifact

```sh
npm run build
node scripts/serve-dist.ts --root dist
```

`serve-dist.ts` behaves like GitHub Pages: an unknown path gets the generated
404 document, never an SPA fallback. Use it to verify deep links and a project
subpath.

Build with a project base path:

```sh
BASE_PATH=/grimoria/ npm run build
node scripts/serve-dist.ts --root dist --prefix /grimoria/
```

`BASE_PATH` is normalized once in `scripts/base-path.ts` and feeds Vite, the
router root, `dist/404.html` and service-worker registration.

## First game

1. Open `/bag`. Choose Trouble Brewing, Bad Moon Rising, Sects & Violets or
   Custom, then the player count (5–15).
2. Pick a suggested bag, build one manually, or draw a random legal bag. For a
   custom script, import JSON from a file, a URL or the clipboard.
3. For 7+ players, choose three good bluffs that are not in play. For 5–6
   players there are no bluffs.
4. Open `/seat` and arrange the seat order.
5. Open `/player` and pass the device. Each player claims a free number, reads
   their shown role and enters a name. The role reveal auto-hides.
6. Open `/secrets` for the red herring and any host-chosen one-of-two pair.
7. Open `/table` for the night, the day, nominations, votes and execution.
8. Open `/public` on a second device or window for the public screen.

Reloading keeps the game. Leave the tab open or export the game before closing
if the save failed.

## Reading the table

- The app bar shows the route and phase controls.
- The stage scrolls; the dock stays fixed.
- The dock carries the phase, the current step, the actor, the engine guidance,
  active effects, a consequence preview and exactly one primary action.
- The hub shows the dawn report, the active nomination, the votes and the
  `ceil(living / 2)` threshold, the execution result, or an explicit
  no-nomination state.
- Detailed guidance starts collapsed. The preference is stored in `pg.guided`.

At phone width the table is one column: app bar, scrollable stage, fixed dock.

## Verify the checkout

```sh
npm run verify
```

This runs type checking, lint, format check, unit tests, the build, the
fallback generator, the offline generator and the policy checks. See
[Testing and Verification](Testing-and-Verification) for individual commands.

## Common setup failures

| Symptom | Cause | Fix |
|---|---|---|
| Blank page from `file://` | Modules and catalogs do not load from the filesystem | Use `npm run dev` or a served `dist/` |
| Deep link returns 404 on a static host | The host has no fallback document | Publish `dist/404.html`; it ships with the build |
| Language stays Russian | Only `ru`, `en` and `az` UI locales exist; `pg.lang` holds the choice | Switch language in the app |
| Role catalog is empty | `assets/data/<locale>.js` was not copied | Keep `public/` intact; Vite copies it to `dist/` |
| Save warning stays visible | The browser rejected `localStorage` | Export the game, free storage, reload |
| Import from URL fails | The source does not allow CORS | Download the JSON and import the file |
| Offline reload fails | The first load did not finish precaching | Wait for **Ready offline** while online |

More cases: [Troubleshooting](Troubleshooting).
