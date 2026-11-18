# Testing and Verification

Tests are DOM-free and use `node:test` with `node:assert/strict`. Test programs
import `.ts` directly. Build state with `createGame()`, `dealGame()` and
`autoSecrets()`; engine fixtures use `make(assignment, options)` with `toDay`,
`appoint`, `completeRole`, `completeSystem` and `skipNight`.

Test names are complete behavioral sentences. Assert state, counts, phases,
roles and winner reason codes, never random ids.

## Suites

| File | Covers |
|---|---|
| `src/core/engine/engine.test.ts` | Trouble Brewing |
| `src/core/engine/bmr.test.ts` | Bad Moon Rising |
| `src/core/engine/snv.test.ts` | Sects & Violets |
| `src/core/engine/setup.test.ts` | Setup, composition, deal |
| `src/core/engine/commands.test.ts` | Command registry, statuses, idempotency |
| `src/core/engine/acceptance.test.ts` | End-to-end acceptance paths |
| `src/core/engine/invariants.test.ts` | State invariants |
| `src/core/engine/host-choice.test.ts` | Storyteller-choice paths |
| `src/core/engine/interactions.test.ts` | Cross-role interactions |
| `src/core/engine/manual.test.ts` | Manual-only custom scripts |
| `src/core/engine/journal-preview.test.ts` | Preview and apply agreement |
| `src/core/engine/evil-twin-choice.test.ts` | Evil Twin host choice |
| `src/core/engine/twin-correction.test.ts` | Twin corrections |
| `src/core/roles/*/role.test.ts` | Migrated role capability (Gambler, Pukka) |
| `src/core/roles/architecture.test.ts` | Role-to-engine dependency direction |
| `src/core/roles/registry.test.ts` | Registry completeness |
| `src/core/model/*.test.ts` | State, migration, scripts, rules, presets, support |
| `src/application/**/*.test.ts` | Store transaction, adapters, read models |
| `src/infrastructure/**/*.test.ts` | Storage adapters, bag library, offline worker |
| `src/ui/**/*.test.ts` | Projections, screen helpers, i18n strings |
| `src/entry/store.test.ts` | Browser store facade and migration |

Manual for rule intent: run a focused test.

```sh
node --test src/core/engine/engine.test.ts
node --test --test-name-pattern="at least half" src/core/engine/engine.test.ts
```

## Full local gate

```sh
npm run verify
```

Steps, in order:

1. `npm run typecheck` — app, app DOM, core, test and scripts programs.
2. `npm run lint` — oxlint.
3. `npm run format:check` — oxfmt.
4. `npm test` — `node --test "src/**/*.test.ts"`.
5. `npm run build` — Vite into `dist/`.
6. `npm run fallback` — generate `dist/404.html`.
7. `npm run offline` — generate `dist/sw.js`.
8. `node scripts/check-types-policy.ts` — layers, imports, suppressions, CSS.
9. `node scripts/check-official.ts` — provenance hashes.
10. `node scripts/check-acceptance.ts` — matrix, tests and support surfaces.
11. `node scripts/role-ownership.ts --check` — role ledger.

`npm run verify` does not run the browser checks or `openspec-check`. Run those
separately when the change touches their surface.

## Policy checks

| Check | Fails on |
|---|---|
| `check-types-policy.ts` | Wrong layer import, a second stylesheet, a dead token, an unresolved `var(--…)`, a banned suppression, a restricted assertion, `node:` outside scripts and tests |
| `check-toolchain.ts` | ESLint, Prettier, Biome or their config files; a `.js` file under `scripts/`; a workflow that skips the gates |
| `check-official.ts` | A missing or changed snapshot, an unlisted file in `docs/official/` |
| `check-acceptance.ts` | A verified row without an existing passing test, a rule identifier without a matrix row, a support-count drift |
| `role-ownership.ts --check` | A stale role ledger |
| `openspec-check.ts` | A requirement or task citing a missing file, a PR that touches a change without naming it |
| `check-git-conventions.ts` | A branch or PR title outside the policy |

These scans are textual. Review remains the second control.

## Browser verification

`scripts/browser-check.ts` is an optional Playwright check that runs in
pull-request CI and on demand.

Requirements:

- Playwright and its Chromium are installed outside the repository;
- `PLAYWRIGHT_MODULE` points at the Playwright ESM entry.

```sh
PLAYWRIGHT_MODULE=/path/to/playwright/index.mjs node scripts/browser-check.ts
```

It builds a private artifact under a project subpath, starts its own server and
checks:

- phone, tablet and desktop layouts;
- 7- and 12-player scenarios;
- privacy on player and public views;
- dialogs, focus and escape handling;
- cross-tab updates;
- all three UI locales;
- offline reload;
- the stale-to-new service-worker update flow, including a pre-update client's
  first upgrade.

Screenshots are written to the system temp folder.

## Full-game scenarios

`scripts/run-scenarios.ts` runs every scenario in `scripts/scenarios/` through
the real console. Each scenario seeds a proven game and asserts the rule
outcome, so a failure names the rule that regressed.

Prerequisite: a test-mode build with `BASE_PATH=/pocket/`.

```sh
BASE_PATH=/pocket/ npx vite build --mode test
node scripts/build-fallback.ts --root dist
node scripts/build-offline.ts --root dist --out dist/sw.js
PLAYWRIGHT_MODULE=/path/to/playwright/index.mjs node scripts/run-scenarios.ts
```

Scenarios: `tb-8-day-powers`, `tb-15-demon-chain`, `bmr-15-targets`,
`bmr-15-sailor-zombuul`, `sv-12-evil-twin`, `sv-15-roles`, `sv-15-vortox`,
`privacy-public-seat`, `setup-legal-bags`, `languages`.

## Style parity

`scripts/style-parity.ts` measures the rendered artifact. `--record` writes a
baseline; `--check` compares the current build, so a styling refactor cannot
move a value without saying so.

It needs the test-mode artifact because it seeds a game through
`window.PG_MODULES()`.

## UI verification

For a UI change:

1. Run the app at `http://localhost:8010/` or the Vite URL.
2. Exercise the real route with a real game state.
3. Check the console for errors.
4. Check about 390 px width and desktop.
5. Check keyboard focus, dialog escape and a 44 px touch target.
6. Confirm `/player` and `/public` expose no hidden information.

## Before reporting complete

- `npm run verify` passes, or the failing checks are listed with proof they
  reproduce on `origin/main`.
- A behavior change has recorded RED and GREEN. A docs or tooling change has the
  proving command.
- `openspec validate --changes --strict` passes when a change is active.
- The PR names the issue and the OpenSpec change.
- The PR title is a valid Conventional Commit.
- The PR is opened, CI is reported, and the agent stops. No merge.
