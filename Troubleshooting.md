# Troubleshooting

## The page is blank when opened from disk

`file://` does not load ES modules and locale catalog files reliably. Run
`npm run dev`, or build and serve `dist/`:

```sh
npm run build
node scripts/serve-dist.ts --root dist
```

## A deep link returns 404

A static host needs the generated fallback document. `npm run build` does not
create it; run `npm run fallback`. The Pages workflow does this automatically.
For local checks use `serve-dist.ts`, which serves the real 404 document.

## The save warning does not go away

`localStorage` refused the write. The in-memory state is unchanged, but it is not
saved.

1. Export the game.
2. Free browser storage or leave private mode.
3. Reload and import the export.

A repeated identical failure publishes nothing; the next successful write
clears the warning. If two tabs hold different games, the newer revision wins.
A stale tab cannot overwrite it silently.

## A save is corrupt

The app copies the value to `pg.game.broken.<timestamp>` and reports the key in
the load status. It does not discard the text. Import a backup or start a new
game; the broken value remains in storage for recovery.

## The game opens with old data

`pg.game.v4` is the only live key. `pg.game.v3` and `pg.game.v2` are migrated on
load. If an old tab still writes a legacy save, close it and reload the current
tab.

## A custom script was rejected

Check the import format and the roles.

Accepted:

- an exported game: `{ format: "pocket-grimoire", game: ... }`;
- a raw game state;
- a BotC script as an array of role ids or `{ id }` objects, with an optional
  `_meta`;
- an object with `roles`.

Rejected:

- an unknown role id (the message names it);
- a Traveller during the deal;
- a role outside the supported editions;
- a file that is not JSON.

A JSON script import must use roles from one supported edition to use that
edition's engine. A mixed pool runs in manual-only mode.

## Import from a URL fails

The source must allow CORS. Download the JSON and import the file, or paste it
from the clipboard.

## The app says "manual only"

The script mixes editions, or the host enabled manual-only mode. The host deals,
resolves every ability and death, records corrections and declares the winner.
No automatic role or win check runs.

## A role says "requires storyteller choice"

The official text leaves a decision to the Storyteller, or part of the mechanic
is not asserted by a test. The app creates the step and records the answer; it
does not choose. See [Role Support](Role-Support).

## The offline badge never says "Ready offline"

The first load must finish precaching while online. Check the network panel for
a failed catalog, font or role image. A blocked storage or a partial first load
can leave the cache incomplete; reload online.

## The update prompt did not appear

- A worker found by the opening check activates without a prompt.
- A release older than the update flow cannot show it. Close every Grimoria
  window, including the installed app on a phone, and launch again.
- **Later** keeps the loaded version; the prompt returns on a later check.

An update is never forced during a game. A failed save in any window cancels
activation.

## The console shows a rejected command

Read the reason in the dock. A rejected command leaves state unchanged. Check
the phase, the target state (alive/dead), the vote threshold, the current step
and the effect that blocks the action. The step sheet lists every blocker.

## Nominations or votes look out of date

Nominations and votes stay at the table; the app records only the execution
result. An imported nomination and the threshold are read-only. Record the
votes again if the table disagrees.

## A player saw too much

`/player` shows only the selected seat's `shownRoleId`; `/public` renders a
public projection. Hidden information is not passed to these views, and blur or
opacity is not used for privacy.

The app is still a local aid, not a security boundary: a player with DevTools on
the same browser profile can read `localStorage`.

## The table overflows on a phone

The stage, not the document, should scroll. Check that the app bar and dock are
fixed and that the viewport is at least 360 px wide. A change that adds a
horizontal rule to the document is a bug.

## A rule question

Read the pinned official revision before changing behavior. See
[Rules Sources](Rules-Sources). A conflict is an owner decision, not a code fix,
and no test is weakened to make a requested outcome pass.

## A check fails locally but passes in CI

Compare Node versions (CI uses 24) and run the same command. The formatter and
linter are oxfmt and oxlint, not ESLint or Prettier. If a failure reproduces on
`origin/main`, report it with the command and the output instead of changing
unrelated code.

## Still stuck

Include in the report:

- the route and the phase;
- the exact command or click;
- the console error and the dock message;
- the game export if it is safe to share (it contains secrets);
- the `git rev-parse HEAD` value and the check output.
