# Scripts Reference

Every first-party file under `scripts/` is strict TypeScript, type-checked by
`tsconfig.scripts.json` and run directly by Node. `.js`, `.mjs`, `.cjs` and
`.jsx` files there are rejected by `node scripts/check-toolchain.ts`.

## Build

| Script | Purpose |
|---|---|
| `base-path.ts` | Normalize `BASE_PATH`: one leading and trailing slash, collapsed repeats, `""`/`"/"` → `/` |
| `build-fallback.ts --root <dir>` | Write `404.html` with the base baked in |
| `build-offline.ts --root <dir> --out <file>` | Hash the built artifact and write the service worker |
| `serve-dist.ts --root dist [--prefix /x/] [--port 8010]` | Serve a build like GitHub Pages: real 404, no SPA fallback |
| `serve.ts [port]` | Static server over the repository root with an app-shell fallback; default port 8010 |

## Verification

| Script | Purpose |
|---|---|
| `check-types-policy.ts` | Layers, imports, suppressions, restricted assertions, one stylesheet, live CSS tokens |
| `check-toolchain.ts` | oxlint/oxfmt only; no ESLint, Prettier or Biome; TypeScript scripts |
| `check-types-policy.test.ts` / `check-toolchain.test.ts` | Unit tests for the two policy scans |
| `check-official.ts` | Manifest SHA-256 and pin coverage for `docs/official/` |
| `check-official.test.ts` | Tests for the provenance scan |
| `fetch-official.ts [--check]` | Fetch pinned wiki revisions and update the manifest; `--check` reports drift only |
| `fetch-official.test.ts` | Tests for the fetcher |
| `build-official-roles.ts [--check]` | Build the per-role digest from pinned snapshots; `--check` fails on stale output |
| `build-official-roles.test.ts` | Tests for the digest builder |
| `check-acceptance.ts` | Verified rows cite passing tests; support surfaces and README counts agree |
| `check-acceptance.test.ts` | Tests for the acceptance check |
| `role-ownership.ts [--check]` | Build or verify the role ownership ledger |
| `role-ownership.test.ts` | Tests for the ledger |
| `rule-traceability.ts` | Pure functions linking matrix rows, rule identifiers and test names |
| `rule-traceability.test.ts` | Tests for traceability |
| `rules-for.ts <roleId>` | Print one role's dossier |
| `rules-for.test.ts` | Tests for the dossier |
| `openspec-check.ts [--pr-body <file> --changed-files <file>]` | Check spec references, tasks and PR links |
| `check-git-conventions.ts` | Validate `HEAD_REF` and `PR_TITLE` from the environment |
| `style-parity.ts [--record] [--root <dir>] [--out <file>]` | Record the rendered baseline or compare the current test-mode artifact with it |

## Browser harness

| Script | Purpose |
|---|---|
| `browser-check.ts` | Optional Playwright regression check. Needs `PLAYWRIGHT_MODULE`; builds a private artifact under `/pocket/` unless `PG_SKIP_BUILD` is set |
| `run-scenarios.ts` | Run every full-game scenario against a test-mode build |
| `scenario-kit.ts` | Shared harness: one build, one browser, real UI path per step |
| `playwright.ts` | Minimal structural types for the Playwright API |
| `page-globals.d.ts` | Types for the globals the harness reads inside the page |

Scenarios live in `scripts/scenarios/`:

- `tb-8-day-powers.ts`
- `tb-15-demon-chain.ts`
- `bmr-15-targets.ts`
- `bmr-15-sailor-zombuul.ts`
- `sv-12-evil-twin.ts`
- `sv-15-roles.ts`
- `sv-15-vortox.ts`
- `privacy-public-seat.ts`
- `setup-legal-bags.ts`
- `languages.ts`

## Rules data

| Script | Purpose |
|---|---|
| `official-pins.ts` | Parse pinned revisions from `docs/rules-matrix.md`; never writes a pin |
| `check-official.ts` | Offline provenance check |
| `build-official-roles.ts` | Generate `docs/reference/`; gitignored |
| `rules-for.ts` | One role's official text, matrix rows, specs, tests and jinxes |

Pinned snapshots and the generated digest are gitignored under the licensing
gate. Never commit `docs/official/wiki/` or `docs/reference/`.

## Usage notes

- Run from the repository root.
- `build-offline.ts` requires both arguments; it never guesses the root.
- `browser-check.ts` and `run-scenarios.ts` need Playwright installed outside the
  repository and `PLAYWRIGHT_MODULE` set to its ESM entry.
- `run-scenarios.ts` needs a build made with `BASE_PATH=/pocket/` and
  `--mode test`.
- `style-parity.ts` needs the same test-mode artifact.
- `check-git-conventions.ts` reads environment variables, not git:
  `HEAD_REF` and `PR_TITLE`.

## npm scripts

| Command | Runs |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | Vite production build into `dist/` |
| `npm run preview` | Vite preview server |
| `npm run typecheck` | Five TypeScript programs |
| `npm run lint` | oxlint |
| `npm run format` | oxfmt |
| `npm run format:check` | oxfmt check |
| `npm test` | `node --test "src/**/*.test.ts"` |
| `npm run fallback` | `build-fallback.ts --root dist` |
| `npm run offline` | `build-offline.ts --root dist --out dist/sw.js` |
| `npm run scenarios` | `run-scenarios.ts` |
| `npm run verify` | Typecheck, lint, format, tests, build, fallback, offline, policy, provenance, acceptance, ownership |
