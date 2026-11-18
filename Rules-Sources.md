# Rules Sources

The pinned wiki revisions are the only normative source for Blood on the
Clocktower rules. `docs/rules-matrix.md` is the per-role audit table and the only
place that pins a revision.

## Pins

| Source | Revision | Use |
|---|---|---|
| Trouble Brewing | r3128 | Roster, teams, setup, night order |
| Bad Moon Rising | r2871 | Roster, teams, setup, night order |
| Sects & Violets | r3127 | Roster, teams, setup, night order |
| Setup | r1361 | Player counts, composition, secret bag |
| Rules Explanation | r1310 | Death, voting, one dead vote |
| Glossary | r3168 | alive, dead, execution, poison, drunk, register, neighbour, win |
| States | r1039 | Drunk and poison behavior and timing |

Official data snapshots: `docs/official/roles.json`, `nightsheet.json` and
`jinxes.json`, with provenance in `docs/official/manifest.json`. The jinx
snapshot was committed on 2026-11-11. The audit baseline is commit `763d16c`
(2026-11-10); the data snapshot is `43d2128` (2026-11-03).

Permanent URLs follow this form:

```text
https://wiki.bloodontheclocktower.com/index.php?title=<Title>&oldid=<N>
```

For example, the Washerwoman row cites r2630. A pin is never bumped to fix a
test or a request. Pin drift means a rules review.

## Authority order

1. `docs/official/wiki/<Title>.r<revid>.wikitext` — the pinned text.
2. `src/core/roles/<role-id>/rule.md` — rule identifiers, matrix revision,
   asserting tests.
3. `openspec/specs/` — behavior proven by a test.
4. `SPEC.md`, `docs/rules-sources.md`, the current source and tests.
5. `docs/reference/` — a generated digest for quick lookup. It can be wrong or
   incomplete, and it is never authority.

The local snapshots and the digest are gitignored under the licensing gate.
Never commit `docs/official/wiki/` or `docs/reference/`.

## Reading a rule before changing behavior

For any game-rule question or behavior request, read the pinned text first,
including the timing, exceptions and Storyteller choices the claim needs. Report
one of these verdicts before the first edit:

- `Rules check: compliant`
- `Rules check: conflict`
- `Rules check: unverified`

Only `compliant` permits implementation. A conflict is explained with the exact
`oldid`; the owner decides whether the request is an intentional house rule. An
unverified check stops without changing behavior or tests.

Finding a filename, running a checker or reading the reference digest is not
reading the official rule. Passing tests are not independent verification of the
official rule.

## Recovery sequence

Run from the repository root when a snapshot is missing, invalid or stale:

```sh
node scripts/fetch-official.ts
node scripts/check-official.ts
```

The fetcher uses the default local-only mode and never `--commit-snapshots`.
`node scripts/fetch-official.ts --check` reports pin drift; it does not download
missing snapshots.

If the digest is missing or its check fails:

```sh
node scripts/build-official-roles.ts
node scripts/build-official-roles.ts --check
```

Recover snapshots first if the builder needs them. The builder fails on a
missing, stale or extra file and on an empty or unconverted section.

If local recovery fails, open the permanent URL for the pinned revision. Never
substitute the latest revision. If no pinned source can be read, stop with
`Rules check: unverified` and report the failed commands and URLs.

## Verification commands

| Command | Proves |
|---|---|
| `node scripts/check-official.ts` | Every manifest entry matches its SHA-256; no unlisted file |
| `node scripts/fetch-official.ts --check` | No pinned page moved upstream |
| `node scripts/build-official-roles.ts --check` | The digest matches the pinned snapshots |
| `node scripts/check-acceptance.ts` | Verified rows cite existing passing tests; support surfaces agree |
| `node scripts/rules-for.ts <roleId>` | One role's dossier resolves |
| `node scripts/role-ownership.ts --check` | The role ledger is current |
| `node scripts/openspec-check.ts` | Requirements cite resolvable files and tests |

`check-official.ts` is offline-only and never touches the network. It does not
prove the text is correct, only that it is the pinned text.

## OpenSpec and the matrix

- `openspec/specs/` describes behavior already proven by a test. Each
  requirement cites its official source and asserting test.
- `openspec-check` proves the cited file exists, not that it asserts the
  requirement.
- Partial, host-adjudicated and unsupported mechanics stay as
  `docs/rules-matrix.md` rows or issue items, not spec requirements.
- A change that modifies behavior needs an issue-linked proposal, a delta spec
  with scenarios, a design and tasks before implementation.

## Strictly out of scope

House rules, variants and house-rule justifications are not implemented. A
requested outcome is a proposal to validate, not evidence that it is legal.
Travellers, Fabled, Loric and Carousel roles are outside the supported ruleset.
