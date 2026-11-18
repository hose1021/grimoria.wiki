# Game State and Commands

## Storage keys

| Key | Content |
|---|---|
| `pg.game.v4` | The game, schema version 4 |
| `pg.game.v3`, `pg.game.v2` | Legacy saves, migrated on load |
| `pg.game.broken.<timestamp>` | Backup of a corrupt save, kept for recovery |
| `pg.lang` | UI language: `ru`, `en` or `az` |
| `pg.guided` | Whether detailed Storyteller guidance is open |
| `pg.library.v1` | Saved bag pools and exact bags |

Only `src/entry/store.ts` writes `pg.game.v4`. No screen reads or writes
`localStorage` directly.

## State shape

```js
{
  v: 4,
  scriptId: "tb",
  script: { id, name, edition: "tb" | "custom", source, author, roles: [roleId] },
  phase: "setup" | "deal" | "seat" | "night" | "day" | "over",
  setup: {
    count, roles, bluffs, drunkShownId, herringId,
    lunaticShownId, godfatherOutsider, grandmotherId, evilTwinGoodId,
    info: { washerwoman, librarian, investigator }, ready
  },
  order: ["1", "2"],
  players: { "1": { /* player */ } },
  bluffs: [roleId],
  herringId,
  night: { number, queue: [step], currentIndex, demonChanged },
  day: { number, morning: [death], nominations: [], activeNominationId,
         execution, ended, open },
  deaths: [], executions: [], effects: [], corrections: [],
  gossip, mastermind,
  log: [], notes, winner, reviewOpen, publicRevealed, applied, journal
}
```

`state.order` is the seat contract. Players are keyed by stable ids, never by
array position. A player record carries `id`, `seat`, `name`, `roleId`,
`shownRoleId`, `team`, `alive`, `claimed`, `reminders`, `used`, `voteToken`,
`butlerMasterId`, `changedFrom`, `deadAt`, `registeredDead` and `notes`.

An effect records `kind`, `sourceId`, `targetId`, `start`, `expires` and
`active`. A night step records a stable key, role or system kind, actor, target
mode, targets, registrations, computed or given information, completion state
and an optional pending Demon-heir choice.

## Command lifecycle

Screens dispatch a command with an id:

```ts
store.dispatch({ id, type, payload, at?, rulesetVersion? })
```

The store returns one of:

| Status | Meaning |
|---|---|
| `allowed` | Validated, applied and persisted |
| `rejected` | Invalid; state is unchanged; a reason and error code are returned |
| `requires-storyteller-choice` | The official rules leave a decision; legal options are returned |
| `persist-failed` | Apply succeeded, the save failed; the in-memory state is rolled back |

`previewCommand` returns the domain diff and delayed effects without mutating.
A refused command never mutates and never enters the journal.

### Idempotency

`state.applied` maps a command id to `{ type, at, rulesetVersion, fingerprint,
followUp, undoable }`. A repeated id is a no-op only when type, payload and
ruleset version match the fingerprint. A different payload or version with the
same id is rejected. Record-only commands (`setNotes`, `setReviewOpen`,
`normalizeSecrets`) skip `applied`; the journal is their ledger.

Completed night steps and recorded votes are idempotent: applying them twice
returns `{ ok: false }`.

### Journal, undo and replay

`journal` stores one base state plus the ordered accepted commands, each with
its id, type, host payload, resolved `at`, ruleset version, fingerprint and undo
flag. A rejected command is never recorded and a repeated id appends no entry.

`replay(journal)` rebuilds the state with the pinned clock and the seeded PRNG.
Undo and redo replay the journal. The narrative console feed stays in `log`, not
in the journal.

## Command families

| Family | Commands |
|---|---|
| Setup | `dealGame`, `startGame`, `claimSeat`, `bagUpdate`, `autoSecrets`, `setOrder`, `setHerring`, `setSetupInfo`, `setSetupInfoZero`, `normalizeSecrets`, `manualCorrection`, `newGame`, `importGame` |
| Night | `startNight`, `completeStep`, `completeNightStep`, `endNight`, `skipStep`, `chooseDemonHeir` |
| Edition outcomes | `recordBmrOutcome`, `recordSvOutcome` |
| Day | `openNominations`, `nominate`, `recordVirginNomination`, `recordVotes`, `setVoteCount`, `setDeadVoteUsed`, `cancelNomination`, `resetVotes`, `execute`, `executeByDecision`, `endDay` |
| Role actions | `useSlayer`, `gossipStatement`, `jugglerGuess`, `artistQuestion`, `savantVisit`, `recordAbnormal`, `moonchildChoice`, `recordKlutzChoice`, `tinkerDeath`, `madnessPenalty`, `resurrectPlayer` |
| Corrections and meta | `recoverClaim`, `setWinner`, `setNotes`, `setReviewOpen` |

The registry is `COMMANDS` in `src/core/engine/commands.ts`; payload types are in
the command contracts. `scripts/check-types-policy.ts` and the command tests
guard the surface.

## Save failures and multiple tabs

- A failed write publishes the same game and revision with `save.status =
  "failed"`.
- An identical repeated failure publishes nothing. The next successful write
  clears it.
- Save revisions and disk snapshots detect conflicts. An adopted cross-tab save
  clears undo history.
- Snapshot checks prevent a stale tab from overwriting a newer save.

If a save fails, export the game before closing the tab. The warning stays
visible until a write succeeds or the host acknowledges it.

## Migration and recovery

Loading migrates `pg.game.v3` and `pg.game.v2`. The v3 default-name cleanup and
stable player ids are preserved. A corrupt value is copied to
`pg.game.broken.<timestamp>` and the load status reports the key; the app does
not silently discard it.

## Export and import

Exports contain secret roles and notes. Treat a file as Storyteller material.
Import accepts the exported envelope, the game state shape and legacy saves;
validation rejects unknown roles, unsupported roles and a schema it cannot
migrate.

Script import is a separate path: `/bag` accepts a BotC script as an array of
role ids or `{ id }` objects with an optional `_meta`, or an object with
`roles`. See [Routes and Screens](Routes-and-Screens).

## Determinism guarantees

- A command id plus fingerprint plus initial state produce one timestamp, so
  Preview and Apply agree.
- Randomness comes from a seeded generator, never from `Math.random` in domain
  code.
- The engine never reads an ambient clock; time is a port value.
- Undo, redo and replay use the same command history and produce the same state.
