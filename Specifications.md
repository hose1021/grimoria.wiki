# Specifications

The repository uses [OpenSpec](https://github.com/Fission-AI/OpenSpec) for
behavior contracts. The baseline describes behavior already proven by a test;
active changes describe work in progress.

## Layout

```text
openspec/
  config.yaml            project context for OpenSpec workflows
  specs/                 baseline (shipped behavior)
    app/                 shell, layers, build, privacy, tokens, offline, lint
    game/                rules, setup, state, commands, editions, custom scripts
    workflow/            change lifecycle, rule traceability
  changes/               active changes
    <change>/
      proposal.md        Issue: #N and the problem
      design.md          decisions and trade-offs
      tasks.md           ordered tasks with RED/GREEN evidence
      specs/             delta specs
      .openspec.yaml     optional metadata
  changes/archive/       completed changes, dated
```

Baseline domains:

| Domain | Specs |
|---|---|
| `app` | `table-console`, `ui-and-privacy`, `ui-shell`, `static-types`, `lint-and-format`, `offline`, `arcane-visual-system`, `architecture-layers`, `build-pipeline`, `command-contracts`, `design-tokens`, `store-boundaries` |
| `game` | `trouble-brewing`, `bad-moon-rising`, `sects-and-violets`, `setup`, `state-and-storage`, `command-engine`, `day-and-win`, `role-modules`, `custom-scripts` |
| `workflow` | `change-lifecycle`, `rule-traceability` |

Each `spec.md` states requirements as normative sentences with scenarios. A
requirement cites its official source and its asserting test.

## Baseline versus change

- Baseline specs are updated from a verified change, never edited directly.
- An active change is a proposal, not a contract. Its files may be incomplete.
- A completed change is archived under `openspec/changes/archive/<date>-<name>/`.
- Main specs change only after the PR merges and the required checks pass.

## Validation

```sh
openspec validate --changes --strict
openspec validate --specs --strict
node scripts/openspec-check.ts
```

`openspec-check.ts` also supports the PR gate:

```sh
node scripts/openspec-check.ts --pr-body <file> --changed-files <file>
```

It proves that a requirement or task cites a resolvable file and that a PR that
touches a change names it. It does not prove the cited test asserts the
requirement. Requirement-level verification stays a review task.

## Rule traceability

Every supported role has:

- `src/core/roles/<role-id>/role.ts` — behavior hooks and optional capability;
- `src/core/roles/<role-id>/rule.md` — rule identifiers, matrix revision and
  asserting tests.

A test name carries the rule identifier. `scripts/check-acceptance.ts` fails
when a `verified` matrix row cites a test that does not exist or does not pass,
when a rule identifier has no matrix row, or when a rule document disagrees with
the matrix.

Identifiers look like `TB-MAYOR-01`, `BMR-PUKKA-03`, `SNV-VORTOX-02` or
`SYS-…` for a shared row. Shared-row declarations live in
`docs/rules-shared.md`.

## Change lifecycle

| Step | Action |
|---|---|
| Propose | Issue → change directory with proposal, delta, design, tasks |
| Apply | Implement tasks in a worktree; record real RED and GREEN |
| Review | PR, CI, owner review; no merge by the agent |
| Merge | Owner squash-merges |
| Sync/archive | Update baseline specs after verification, then archive |

`openspec/config.yaml` records the project convention: finish, commit, push,
open a pull request, never merge.

## Limits

- A passing `openspec-check` proves resolvable references, not rule correctness.
- Partial, host-adjudicated and unsupported mechanics stay in
  `docs/rules-matrix.md`, not as spec requirements.
- Passing tests and agreeing specs are not independent verification of the
  official rule.
- Do not rewrite historical archive artifacts to describe current behavior.
