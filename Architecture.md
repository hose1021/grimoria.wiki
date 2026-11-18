# Architecture

One static application. Vite builds `dist/`; GitHub Pages serves it. There is no
backend, no database and no runtime dependency beyond the bundled code.

## Layers

```mermaid
flowchart LR
  entry["src/entry<br/>composition root"] --> ui["src/ui<br/>React shell"]
  entry --> store["src/entry/store.ts<br/>facade"]
  entry --> infra["src/infrastructure<br/>storage, platform, routing, catalog"]
  ui --> legacy["src/entry/screens<br/>help, demo"]
  ui --> app["src/application<br/>store, ports, read models"]
  legacy --> store
  store --> app
  infra --> app
  app --> core["src/core<br/>rules, model, commands"]
```

| Layer | Owns | May import |
|---|---|---|
| `src/core` | Game rules, command contracts and preparation, validated state, typed events, core ports | `core` |
| `src/application` | Store transaction, snapshots, application ports, read models, command adapter | `core` |
| `src/infrastructure` | `localStorage` storage, clock/ids/seed, routing, role catalog, bag library, preferences | `application`, `core` |
| `src/ui` | React shell, router store, legacy bridge, components, screens, translations, Tailwind entry | `core` types, `application` snapshot type, React, Radix |
| `src/entry` | Composition root: store facade, locale boot, offline registration, DOM screens | everything |

`scripts/check-types-policy.ts` enforces the direction, production/test
separation, import forms, the ban on `node:` outside scripts and tests, the
retired `js/` path and restricted assertions. It is a textual scan; review is
the second control.

## Runtime flow

```text
event → screen action → store.dispatch(command)
      → commands.ts validate/apply on a clone
      → state.applied + typed events
      → save → render
```

Screens never write `localStorage` and never call engine functions that mutate
state. The one mutation path is `store.dispatch`. `store.run` is a legacy escape
hatch for tests and import/reset; screens do not use it.

- `src/core/engine/commands.ts` is the single command registry. It runs
  Validate/Preview/Apply on a draft, checks invariants and returns `allowed`,
  `rejected` or `requires-storyteller-choice` with legal options.
- `src/core/engine/index.ts` is the stable API over domain modules: deal, night,
  BMR/S&V queues and outcomes, effects, information, day, host execution, win,
  corrections.
- `src/application/dispatch/adopt.ts` is the one conversion point from the
  engine result union to the typed store result.
- `src/entry/store.ts` is the browser composition root and facade. It wires the
  local storage and platform adapters and exposes `state`, `subscribe`,
  `dispatch`, `save`, `undo`, `run`, `reset`, `exportGame`, `importGame`.

## Role capabilities

`src/core/roles/ability.ts` is the role-side contract. A resolver receives
read-only facts — the actor, validated targets, the host's character answer, the
impairment fact and an actual-character lookup — and returns typed intents.

`src/core/engine/ability.ts` is the coordinator. It builds the context, applies
each intent through the shared mechanic and writes the impairment note. A
resolver never receives the game state, so it cannot write unrelated state, set
a winner or bypass an invariant.

`src/core/roles/registry.ts` is the single statically checked map. The type
checker fails when a supported role has no module or a module names an unknown
role. A migrated role no longer falls through to an edition branch. The Gambler
and the Pukka are migrated; the remaining branches stay in `bmr.ts`, `sv.ts` and
`night.ts` until their own reviewed slice.

Each role has `src/core/roles/<role-id>/role.ts` (id, edition, optional night
step, first-night step, death step, on-death hook, ability) and `rule.md` (rule
identifiers, matrix revision, asserting tests). `node scripts/rules-for.ts
<roleId>` prints one dossier.

## Deterministic execution

`src/core/model/ports.ts` defines the record a command needs:

```ts
export interface CommandExecutionContext {
  readonly clock: { readonly now: () => string };
  readonly rng: { readonly next: () => number };
  readonly idFactory: { readonly suffix: (length: number) => string };
}
```

`runDraft` builds one record per command from the command timestamp and the
seeded generator. The clock and the generator travel as values, never through
module state. Direct engine calls outside a command use the immutable
`systemPorts` default; a store command always passes its own ports.

Execution is deterministic: a command id is bound to a fingerprint of type,
payload and ruleset version. Preview captures the command timestamp once per id,
fingerprint and initial state; Apply reuses it, so Preview and Apply agree for
the same initial state.

## Store transaction

```text
prepare(input)            core: id, at, rulesetVersion, fingerprint
validate(state, command)  domain check on a draft
apply(state, command)     mutate the live object only on success
persist()                 storage: revision, serialized value
publish()                 new snapshot, viewVersion + 1, notify
```

- A rejected command returns before apply; nothing changes.
- A failed write restores the pre-command clone and publishes only
  `save.status = "failed"` with the unchanged game and revision.
- `getSnapshot()` returns the cached object; identity changes only at publish.
- `gameRevision` is the written revision; `viewVersion` moves on every publish.
- `src/ui/store/use-game.ts` is `useSyncExternalStore` over that snapshot, so
  there is no second state copy.

## UI shell

- `src/entry/main.ts` loads the saved locale, starts the router, builds
  `ShellPorts` and mounts `src/ui/main.tsx`.
- `src/ui/shell.tsx` resolves the path. Native screens render directly;
  `/help` and `/demo` mount through `legacy-bridge.tsx`; an unknown path falls
  back to `/table`.
- `css/app.css` is the only stylesheet. It declares the layer order, imports the
  Tailwind theme, Preflight and utilities, safelists the utilities the static
  document uses, holds the one `@theme` block and a small `@layer base` reset.
- Utilities are scanned from `src/ui` and `src/entry`, never from tests or the
  locale catalogs.
- Converted elements keep legacy class names as inert hooks for
  `scripts/browser-check.ts`; those classes carry no declarations.

## Directory map

| Path | Contents |
|---|---|
| `src/core/model/` | Schema v4, scripts, rules data, presets, support model, jinxes |
| `src/core/engine/` | Commands, night, day, death, effects, information, editions, win |
| `src/core/roles/` | One module and one `rule.md` per supported role |
| `src/application/` | Game store, dispatch adapters, read models, ports |
| `src/infrastructure/` | Storage, platform ports, routing, catalog, bag library, preferences |
| `src/ui/` | React shell, native screens, table console, i18n, shared components |
| `src/entry/` | Boot, store facade, offline registration, help and demo screens |
| `scripts/` | Strict TypeScript checks, generators and harnesses |
| `docs/` | Architecture, ADRs, rules matrix, provenance and evidence |
| `openspec/` | Spec baseline and active changes |

## Build and publication

- `BASE_PATH` is normalized once in `scripts/base-path.ts`.
- `scripts/build-offline.ts --root dist --out dist/sw.js` hashes the built
  artifact; the worker never reads the source tree.
- `scripts/build-fallback.ts --root dist` writes `dist/404.html` with the base
  baked in.
- `scripts/serve-dist.ts` reproduces GitHub Pages locally.
- The Pages workflow runs the tests, builds, generates the fallback and the
  worker, then uploads `dist/` with hidden files included so `.nojekyll` ships.

Deeper design records: [`docs/architecture.md`](https://github.com/hose1021/grimoria/blob/main/docs/architecture.md),
[ADR 0001](https://github.com/hose1021/grimoria/blob/main/docs/adr/0001-role-capability-contract.md),
[ADR 0002](https://github.com/hose1021/grimoria/blob/main/docs/adr/0002-engine-contracts.md).
