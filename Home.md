# Grimoria

Grimoria is a single-device Storyteller aid for **Blood on the Clocktower**. It
runs the rules engine for **Trouble Brewing**, **Bad Moon Rising** and **Sects &
Violets**, keeps the grimoire in the browser, and hands a phone to a player
without exposing the rest of the table.

It is a static site: React 19 and TypeScript built by Vite, no backend, no
account, no network play. State lives in `localStorage`. The live deployment is
<https://hose1021.github.io/grimoria/>.

## At a glance

| Item | Value |
|---|---|
| Scenarios | Trouble Brewing, Bad Moon Rising, Sects & Violets, custom scripts |
| Standard roles | 72 (22 + 25 + 25) |
| Role support | 58 verified, 14 require a Storyteller choice, 0 unsupported |
| Travellers | 5 in the reference sheet only, outside the supported engine |
| UI languages | Russian (default), English, Azerbaijani |
| Storage | `localStorage`, key `pg.game.v4` |
| Runtime dependencies | React, ReactDOM, Radix Dialog, Radix Label |
| Deployment | GitHub Pages from `dist/` |
| Node version | 24 |

The support table is derived from [`docs/rules-matrix.md`](https://github.com/hose1021/grimoria/blob/main/docs/rules-matrix.md)
and checked by `scripts/check-acceptance.ts`. The `/bag` and `/secrets` screens
show the same counts.

| Scenario | Verified | Storyteller choice | Unsupported |
|---|---:|---:|---:|
| Trouble Brewing | 20 | 2 | 0 |
| Bad Moon Rising | 21 | 4 | 0 |
| Sects & Violets | 17 | 8 | 0 |

"Requires Storyteller choice" means the official rules leave a decision to the
Storyteller. The app creates the step, shows the official ability and records
the answer. It does not invent false information, registrations, redirects or a
Demon heir.

## Quick start

```sh
npm ci
npm run dev
```

Open the URL Vite prints. Routes are real paths (`/table`, `/bag`, `/sheet`).
A `file://` page does not load the modules or the language catalogs.

Production artifact:

```sh
npm run build
node scripts/serve-dist.ts --root dist
```

Full local gate:

```sh
npm run verify
```

## A game in order

1. `/bag` — pick the scenario, the player count and a legal bag. Choose the
   Drunk mask and the Demon bluffs.
2. `/seat` — order and swap seats.
3. `/player` — pass the device; each player claims a number and enters a name.
4. `/secrets` — red herring and one-of-two pairs, chosen by the host.
5. `/table` — run the night, nominations, votes, execution and the next day.
6. `/public` — a second screen with no roles, bluffs, notes or effects.

The app never fills a Storyteller decision by itself. A refused command shows
its reason and leaves the state unchanged.

## What is in this wiki

- [Getting Started](Getting-Started) — install, run, first game, common failures.
- [Routes and Screens](Routes-and-Screens) — every route and its privacy contract.
- [Architecture](Architecture) — layers, transaction, engine, build.
- [Game State and Commands](Game-State-and-Commands) — storage keys, state shape,
  dispatch lifecycle, idempotency, journal, recovery.
- [Role Support](Role-Support) — per-edition role tables and the support model.
- [Rules Sources](Rules-Sources) — pinned revisions, provenance, recovery.
- [Specifications](Specifications) — OpenSpec baseline, deltas, traceability.
- [Development Workflow](Development-Workflow) — issue, OpenSpec, worktree, PR,
  CI, merge policy.
- [Testing and Verification](Testing-and-Verification) — suites, commands,
  browser checks, scenario harness.
- [Build, Deploy and Offline](Build-Deploy-and-Offline) — base path, Pages,
  service worker update protocol.
- [Design System](Design-System) — Arcane Instrument tokens, layout,
  accessibility.
- [Internationalization](Internationalization) — UI locales and role catalogs.
- [Scripts Reference](Scripts-Reference) — every repository script.
- [Troubleshooting](Troubleshooting) — save errors, imports, offline, updates.

## Boundaries

- The app is a local aid, not a security boundary. A player with DevTools on the
  same browser profile can read the saved game.
- The engine implements the three core editions only. Travellers, Fabled, Loric
  and Carousel roles are outside the supported set.
- A mixed-edition custom script runs in explicit manual-only mode: the host
  resolves every ability and declares the winner.
- House rules are out of scope. Rule changes are checked against the pinned
  official wiki revisions before implementation.
