# Routes and Screens

Routes are real paths handled by `src/ui/router.ts` and `src/ui/shell.tsx`.
The default route is `/table`; an unknown path falls back to `/table`.
`/sheet/ru`, `/sheet/en`, `/sheet/az` are the only nested routes.

| Route | Purpose |
|---|---|
| `/table` | Storyteller console: night, day, votes, execution, win, review |
| `/bag` | Scenario, player count, legal bag, bluffs, Drunk mask |
| `/seat` | Seat order, swap, shuffle |
| `/secrets` | Red herring, one-of-two pairs, reminders, role roster |
| `/player` | Safe device handoff |
| `/public` | Public screen with no hidden information |
| `/help` | Compact rules and all-role reference |
| `/demo` | Scripted 10-player teaching game |
| `/sheet` | Role sheet in the current language |
| `/sheet/ru`, `/sheet/en`, `/sheet/az` | Role sheet in that language |

## `/table`

One host table: an app bar, a scrollable stage with an oval of seats around a
centre hub, and a fixed action dock below.

- Every seat keeps the player name at 360–390 px, role art on the medallion and
  a text badge for acting, nominated, scheduled death, dead, registered death,
  ghost vote, poison or protection. An effect badge names its source role when
  the state records one.
- The dock carries the phase, the current step, the actor, the engine guidance,
  active effects, the consequence preview and the rejection reason.
- The hub shows the day's nomination, recorded votes and the
  `ceil(living / 2)` threshold, the execution result and the dawn report.
- The day dock has exactly three actions: execute the selected player, end the
  day without execution, and day help.
- A disabled confirm lists every blocker reason inside the step sheet.
- A full-screen player card shows a role card, the night information or a
  host-entered template. A poisoned or drunk actor gets only the template.
- Host notes, the timer, undo, import and export live in the table menu.
- The over panel names the actual win cause, including a Demon execution.
- The host-adjudicated tracking warning appears once per screen.

Nominations and votes stay at the table. The app records the execution result
and keeps an imported nomination and the threshold read-only. The engine stays
the authority; a refused command shows its reason.

## `/bag`

- Scenario picker: Trouble Brewing, Bad Moon Rising, Sects & Violets, Custom.
- Player count 5–15 with the official composition. Baron, Godfather, Fang Gu and
  Vigormortis modify the outsider count.
- Three tabs: three curated suggestions per count, manual role selection, and a
  random legal bag.
- The manual picker lists the selected script's roles grouped by team, with
  per-team counts and required-vs-selected counters, clear and undo.
- The Drunk has a real/shown split; the mask has its own labelled section.
- Bluffs are three good roles not in play, excluding the Drunk mask. There are
  no bluffs at 5–6 players.
- Named pools and exact bags can be saved, reloaded, exported and imported.
- Scripts can be imported from a JSON file, a URL or the clipboard.
- Every script shows the three support levels and any official jinx pair in the
  pool with its source. A jinxed pool stays Storyteller-resolved.
- "Legal" means legal composition, not balance.

## `/seat`

The ring in seat order, with swap, shuffle and undo. Names come from `/player`.
New games start with blank names, and `/player` requires a non-empty name.

## `/secrets`

Host-only material: the red herring and one-of-two pairs are chosen by the host,
never auto-filled. The screen also carries the reminder checklist, the role
roster, the per-role support entries and the script support level.

## `/player`

The device handoff:

- A number picker. A tap on a free number shows the shown role with an
  auto-hide deadline.
- Name entry. Saving the name returns to the picker.
- Once every number is claimed, the picker offers seat arrangement.
- Returning to the host console warns first.

The number-picker projection contains no role details. Role lookup happens only
for the selected seat.

## `/public`

Phase, alive count, public deaths and winner. No roles, bluffs, notes, effects
or hidden information. Public tabs update from saved changes.

## `/help` and `/demo`

`/help` is a compact rules and all-role reference that does not read the current
game's secrets. `/demo` is a separate scripted 10-player teaching game with its
own in-memory state; it never touches the saved game.

## `/sheet`

A read-only reference with names, abilities and role art in the selected
language. The filter switches between Trouble Brewing (22 roles), Bad Moon
Rising (25), Sects & Violets (25) and all standard scenarios (72). The five
Travellers — Scapegoat, Gunslinger, Beggar, Bureaucrat, Thief — are a separate
toggle and are never counted with the scenario.

The filter and the Travellers toggle are reading preferences. They never change
the saved game.

## Privacy contract

`/player` and `/public` render projections. They do not receive the full
grimoire state and do not rely on blur or opacity for privacy. The app is still
a local aid, not a security boundary against a player with DevTools access to
the same browser profile.

## Navigation

The router is a small store over the History API and `popstate`. It exposes a
stable `{ path, version }` snapshot; `version` advances on every dispatch so a
screen remounts exactly where the legacy router remounted it. The shell resolves
the path, mounts native screens directly and sends `/help` and `/demo` through
`src/ui/legacy-bridge.tsx`.
