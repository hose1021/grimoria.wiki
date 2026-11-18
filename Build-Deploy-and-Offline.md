# Build, Deploy and Offline

## Base path

`BASE_PATH` is normalized once in `scripts/base-path.ts`:

- exactly one leading and one trailing slash;
- repeated slashes collapsed;
- `""` and `"/"` both become `"/"`.

The value feeds Vite, the router root, `dist/404.html` and the service-worker
registration. One artifact serves at the domain root, under a project subpath,
or on a custom domain.

```sh
npm run build
BASE_PATH=/grimoria/ npm run build
```

## Build output

`npm run build` writes `dist/`. Vite bundles `src/entry/main.ts`, fingerprints
the CSS and copies `public/` verbatim:

```text
assets/data/*.js          locale catalogs
assets/img/roles/         role art
assets/fonts/inter/       font
favicon.svg
icon-192.png
icon-512.png
manifest.webmanifest
.nojekyll
```

A production build never emits `test-entry.js`; `--mode test` adds it for the
browser harness.

`dist/` is the GitHub Pages artifact. `dist/sw.js` and `dist/404.html` are
generated and never committed.

## Fallback document

```sh
npm run fallback
```

Writes `dist/404.html` with the configured base baked in. The page always
redirects to that base, never to a parent of the current URL, so a nested route
cannot loop. Unknown nested paths receive this real 404 document; there is no
SPA fallback.

Reproduce Pages locally:

```sh
node scripts/serve-dist.ts --root dist
node scripts/serve-dist.ts --root dist --prefix /grimoria/ --port 8010
```

## Service worker

```sh
npm run offline
```

`scripts/build-offline.ts --root dist --out dist/sw.js` hashes the built
artifact and writes the worker. It never reads the source tree, and both
arguments are required so a caller cannot precache the wrong root.

- The worker caches the app, fonts and role art, plus only the locale catalogs
  the app can request: `en_GB`, `ru_RU`, `az_AZ`.
- The remaining catalogs stay in the artifact and remain fetchable, but they are
  neither precached nor part of the cache id.
- URLs stay relative so a GitHub Pages project subpath works.
- `.nojekyll` is kept, because Pages would otherwise hide paths that start with
  an underscore.

After changing application assets, regenerate the worker. The Pages workflow
also regenerates it before uploading.

## Offline behavior

1. Load the app online and wait for **Ready offline**.
2. Offline reloads then work, including a project subpath.
3. When a newer release is fully precached, the app offers **Update** or
   **Later**.
4. **Update** first saves the current game and asks every other open window to
   save. Only then does it activate the new worker and reload each window once.
5. **Later** keeps playing on the loaded version.
6. An update is never forced during a game. A failed save in any window cancels
   activation. A window that still cannot save at reload time keeps its code and
   shows a recovery message.

The first upgrade from a release older than this flow cannot show the prompt:
that version does not know about it. It keeps working while the new worker
waits. Close every Grimoria window (on a phone, close the installed app from the
app switcher); the next launch runs the new version, and later releases use the
prompt.

`prepareOffline()` in `src/entry/offline.ts` owns the banner, the 30-minute
opportunistic check, the activation timeout and the `controllerchange` reload.

## GitHub Pages

The live site is <https://hose1021.github.io/grimoria/>. Set Pages source to
**GitHub Actions**.

`.github/workflows/pages.yml` runs on a push to `main`:

1. Check out and install Node 24.
2. `npm ci`.
3. `node --test "src/**/*.test.ts"`.
4. `node scripts/check-acceptance.ts`.
5. `npm run build` with `BASE_PATH=/${{ github.event.repository.name }}/`.
6. `npm run fallback` and `npm run offline`.
7. `actions/configure-pages`.
8. `actions/upload-pages-artifact` with `include-hidden-files: true`, so
   `.nojekyll` ships.
9. `actions/deploy-pages`.

Publication uses the `github-pages` environment and the deployment URL. A newer
push queues behind an active publication instead of cancelling it.

For a custom domain, override `BASE_PATH` (`/`) and keep the relative asset
paths.

## Pull-request browser artifact

The browser job builds a separate test-mode artifact:

```sh
BASE_PATH=/pocket/ node node_modules/vite/bin/vite.js build --mode test
node scripts/build-fallback.ts --root dist
node scripts/build-offline.ts --root dist --out dist/sw.js
node scripts/run-scenarios.ts
```

This artifact is not the deployed one. It exists so the harness can seed games
through `window.PG_MODULES()`.

## No runtime services

The deployed artifact has no server, no database, no API key and no third-party
script. The only browser storage is `localStorage`. See
[Game State and Commands](Game-State-and-Commands) for the keys.

## Offline checklist

- [ ] `npm run build` succeeds with the intended `BASE_PATH`.
- [ ] `npm run fallback` wrote `dist/404.html`.
- [ ] `npm run offline` wrote `dist/sw.js`.
- [ ] `.nojekyll` is present.
- [ ] A deep link under the base path loads after an offline reload.
- [ ] An unknown nested path shows the fallback, not a blank page.
