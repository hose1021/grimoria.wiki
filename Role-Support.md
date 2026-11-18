# Role Support

Every supported character has exactly one public support level, derived from the
audit rows in [`docs/rules-matrix.md`](https://github.com/hose1021/grimoria/blob/main/docs/rules-matrix.md).
`src/core/model/support.ts` computes it; `src/core/model/support.test.ts`
recomputes the level from the matrix so the code cannot claim more than the
table proves.

## Levels

| Level | Meaning |
|---|---|
| `verified` | Every matrix row for the role is implemented and asserted by a named test |
| `requires-storyteller-choice` | At least one row is an official host choice or implemented without an asserting test; the app creates the step and stores the answer |
| `unsupported` | At least one row is not modeled; the host must resolve it outside the engine |

Current totals: **58 verified**, **14 require a Storyteller choice**, **0
unsupported**. A script is never stronger than its weakest role. A pool that can
trigger an official jinx is at best Storyteller-resolved.

The same table appears in `README.md`, `/bag` and `/secrets`, and
`scripts/check-acceptance.ts` fails when those surfaces drift from the matrix.

## Trouble Brewing

| Role | Team | Support |
|---|---|---|
| Washerwoman | Townsfolk | verified |
| Librarian | Townsfolk | verified |
| Investigator | Townsfolk | verified |
| Chef | Townsfolk | requires-storyteller-choice |
| Empath | Townsfolk | requires-storyteller-choice |
| Fortune Teller | Townsfolk | verified |
| Undertaker | Townsfolk | verified |
| Monk | Townsfolk | verified |
| Ravenkeeper | Townsfolk | verified |
| Virgin | Townsfolk | verified |
| Slayer | Townsfolk | verified |
| Soldier | Townsfolk | verified |
| Mayor | Townsfolk | verified |
| Butler | Outsider | verified |
| Drunk | Outsider | verified |
| Recluse | Outsider | verified |
| Saint | Outsider | verified |
| Poisoner | Minion | verified |
| Spy | Minion | verified |
| Scarlet Woman | Minion | verified |
| Baron | Minion | verified |
| Imp | Demon | verified |

## Bad Moon Rising

| Role | Team | Support |
|---|---|---|
| Chambermaid | Townsfolk | requires-storyteller-choice |
| Courtier | Townsfolk | verified |
| Exorcist | Townsfolk | verified |
| Fool | Townsfolk | verified |
| Gambler | Townsfolk | verified |
| Gossip | Townsfolk | verified |
| Grandmother | Townsfolk | verified |
| Innkeeper | Townsfolk | verified |
| Minstrel | Townsfolk | verified |
| Pacifist | Townsfolk | requires-storyteller-choice |
| Professor | Townsfolk | verified |
| Sailor | Townsfolk | verified |
| Tea Lady | Townsfolk | verified |
| Goon | Outsider | verified |
| Lunatic | Outsider | verified |
| Moonchild | Outsider | verified |
| Tinker | Outsider | requires-storyteller-choice |
| Assassin | Minion | verified |
| Devil's Advocate | Minion | verified |
| Godfather | Minion | verified |
| Mastermind | Minion | verified |
| Po | Demon | verified |
| Pukka | Demon | requires-storyteller-choice |
| Shabaloth | Demon | verified |
| Zombuul | Demon | verified |

## Sects & Violets

| Role | Team | Support |
|---|---|---|
| Artist | Townsfolk | requires-storyteller-choice |
| Clockmaker | Townsfolk | verified |
| Dreamer | Townsfolk | requires-storyteller-choice |
| Flowergirl | Townsfolk | verified |
| Juggler | Townsfolk | verified |
| Mathematician | Townsfolk | requires-storyteller-choice |
| Oracle | Townsfolk | verified |
| Philosopher | Townsfolk | verified |
| Sage | Townsfolk | verified |
| Savant | Townsfolk | requires-storyteller-choice |
| Seamstress | Townsfolk | verified |
| Snake Charmer | Townsfolk | verified |
| Town Crier | Townsfolk | verified |
| Barber | Outsider | verified |
| Klutz | Outsider | verified |
| Mutant | Outsider | requires-storyteller-choice |
| Sweetheart | Outsider | verified |
| Cerenovus | Minion | requires-storyteller-choice |
| Evil Twin | Minion | requires-storyteller-choice |
| Pit-Hag | Minion | verified |
| Witch | Minion | verified |
| Fang Gu | Demon | verified |
| No Dashii | Demon | verified |
| Vigormortis | Demon | verified |
| Vortox | Demon | requires-storyteller-choice |

## What "requires a Storyteller choice" means in play

The engine creates the step, shows the official ability and records the host's
answer. It never invents:

- false information;
- Spy or Recluse registration variants;
- a Mayor redirect;
- a Demon heir when several Minions are eligible;
- a madness ruling or its penalty;
- a Pit-Hag or character change the host has not chosen.

The table and the step sheet expose the allowed options and the reason. A
command that needs a choice returns `requires-storyteller-choice` with those
options instead of guessing.

## Editing support

Changing a role's level is a rules change, not a code cleanup. The workflow is:

1. Read the pinned official text for the affected revision. See
   [Rules Sources](Rules-Sources).
2. Update the matrix row, the rule identifiers in
   `src/core/roles/<role-id>/rule.md` and the asserting test.
3. Update the role module if the mechanic changes.
4. Run `node scripts/check-acceptance.ts` and `npm test`. The checker fails when
   a cited test is missing, when a rule identifier has no matrix row, when the
   support model disagrees with the matrix, or when README and `/secrets` show
   different counts.
5. Run `node scripts/role-ownership.ts --check`. A stale ledger fails.

Do not weaken a test or change a source pin to make a requested outcome pass. A
rules conflict needs an owner decision before implementation.

## Limits

- The supported set is 22 Trouble Brewing, 25 Bad Moon Rising and 25 Sects &
  Violets roles. Travellers, Fabled, Loric and Carousel roles are outside the
  engine.
- The reference sheet shows five Travellers as lore only. They are never dealt.
- A custom script must use roles from one supported edition to use that engine.
  A mixed pool runs manual-only.
- Official jinxes among supported characters are shown with their source and
  stay Storyteller-resolved.
- The audit table is the record for partial and host-resolved mechanics. The
  OpenSpec baseline holds only behavior proven by a test.
- A passing acceptance check proves the cited files and tests exist and pass; it
  does not prove the rule was interpreted correctly. Requirement-level review
  stays a review task.

## Per-role dossier

```sh
node scripts/rules-for.ts imp
```

The command prints the official source revision, matrix rows, spec requirements,
asserting tests and jinxes for one role.
