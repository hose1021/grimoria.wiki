# Development Workflow

```mermaid
flowchart LR
  issue["GitHub issue"] --> spec["OpenSpec change<br/>proposal, delta, design, tasks"]
  spec --> branch["worktree + short branch"]
  branch --> red["RED: failing test or<br/>proving command"]
  red --> green["GREEN: implementation"]
  green --> pr["PR + CI"]
  pr --> owner["owner merge"]
  owner --> cleanup["cleanup, sync, archive"]
```

## 1. Issue

New functionality starts from a GitHub issue. Doc-only and typo changes that
alter no behavior may skip the OpenSpec change, but the PR still names the
issue.

## 2. OpenSpec change

Create `openspec/changes/<name>/` with:

- `proposal.md` containing `Issue: #N`;
- at least one delta spec;
- `design.md`;
- `tasks.md`.

Validate:

```sh
openspec validate --changes --strict
node scripts/openspec-check.ts
```

A behavior change records real RED and GREEN evidence in its tasks. A
documentation, tooling or CI-only change records the command that proves the
result. Never weaken a requirement to obtain a passing check.

## 3. Branch and worktree

Work in a separate git worktree, from current `origin/main`:

```sh
git worktree add ../grimoria-<topic> -b <type>/<topic> origin/main
```

Branch prefixes: `feat/ fix/ docs/ refactor/ test/ chore/ ci/ perf/`. The rest
is lowercase kebab-case.

`dev` is the owner's integration branch for a multi-PR epic: it may head one
pull request into `main` and is not used for feature work. Every other branch
keeps a typed prefix.

When a change depends on an unmerged PR, branch from that PR's branch and target
the new PR at it. Retarget to `main` after the dependency merges. Never merge a
stack out of order.

Commit, stage and run tooling only inside the worktree, including
`/opsx-propose` artifacts.

## 4. RED, GREEN, refactor

- Behavior change: spec and scenarios first, then a failing test, then the fix.
  Record both commands and results.
- Documentation, tooling or CI change: record the command that proves the
  result.
- Migrating logic: diff old and new behavior for error paths, cleanup, return
  values and refresh before reporting done.

Do not add a second convention. Reuse the existing helpers, components, ports
and test fixtures.

## 5. Pull request

The PR targets `main`, or the base branch of the dependency it stacks on. Open
it, run the checks, report the CI result, then stop. The agent never merges.

Title rules (also checked by `scripts/check-git-conventions.ts`):

```text
type(scope): lowercase imperative subject
```

- Types: `feat fix docs refactor test chore ci perf build style revert`.
- Optional lowercase scope in parentheses.
- Lowercase first character after the prefix, no trailing period.
- English, imperative.
- The PR is squash-merged, so the PR title becomes the commit on `main`.

Branch name pattern: `^(feat|fix|docs|refactor|test|chore|ci|perf)/[a-z0-9]+(-[a-z0-9]+)*$`.

The pull request template asks for the issue, the OpenSpec change, rule sources,
RED and GREEN evidence, regressions, CI results and limitations.

## 6. CI

| Workflow | Jobs | Runs on |
|---|---|---|
| `ci.yml` | Type check, Lint and format, Unit tests, Playwright regression checks | Pull request to `main`, manual |
| `git-conventions.yml` | Branch and pull request title | Pull request to `main` |
| `openspec.yml` | `openspec-check`, strict spec and change validation, PR references | Pull request to `main` |
| `pages.yml` | Build and deploy `dist/` | Push to `main`, manual |

The CI typecheck and lint jobs also run the policy test files and the offline
provenance tests. The browser job installs Playwright outside the repository and
runs browser checks, then the full-game scenarios.

Report the actual check result. Do not report a pending job as passing.

## 7. Merge and cleanup

Only an owner message `merge PR #N` authorizes merging that one PR. Merge is
squash-only; auto-merge and self-approval are not used.

After merge:

```sh
git worktree remove ../grimoria-<topic>
git branch -D <type>/<topic>
```

Sync or archive the change only after `npm test`,
`node scripts/openspec-check.ts` and `openspec validate --specs --strict` pass,
and main specs are updated from a verified change.

## Hard limits

- Never commit to `main` directly.
- Never create a long-lived branch other than the owner's `dev`.
- Never edit a requirement, weaken or delete a test to make CI pass.
- Never change a source pin to make an outcome pass.
- Never add ESLint, Prettier, Biome or their configs. `oxlint` and `oxfmt` are
  the only lint and format tools; `node scripts/check-toolchain.ts` enforces it.
- Never add a dependency without a recorded reason and an owner decision.
- Every first-party file under `scripts/` is strict TypeScript. No `.js`,
  `.mjs`, `.cjs` or `.jsx` there.
- Never claim a mechanic is verified without a test.
- Never put secret roles or notes into player or public projections.
- Never auto-fill a Storyteller decision.

## Tooling

```sh
npm run typecheck   # app, core, entry, test and scripts programs
npm run lint        # oxlint
npm run format      # oxfmt
npm run format:check
npm test            # node --test "src/**/*.test.ts"
npm run verify      # full local gate
```

One test file:

```sh
node --test src/core/engine/engine.test.ts
node --test --test-name-pattern="at least half" src/core/engine/engine.test.ts
```

## Repository policy files

- `AGENTS.md` — behavior, layers, commands, limits.
- `SPEC.md` — runtime, state, screens, acceptance.
- `docs/architecture.md` — layer contract and migration map.
- `openspec/AGENTS.md` — specification workflow.
- Nested `AGENTS.md` files — scope-specific constraints for `src`, `docs`,
  `scripts`, `css`, `.github` and each layer.

Read the nearest nested file before editing a subtree.
