# Internationalization

## UI languages

| Code | Locale | Role |
|---|---|---|
| `ru` | Russian | Default UI language |
| `en` | English | Full UI catalog |
| `az` | Azerbaijani | Incomplete coverage; do not assume every key |

The choice is stored in `pg.lang`. `src/entry/main.ts` reads it at boot and
defaults to `ru` when the key is missing or storage fails.

## UI strings

`src/ui/i18n/strings.ts` holds the keyed catalogs:

```text
src/ui/i18n/locales/ru.ts
src/ui/i18n/locales/en.ts
src/ui/i18n/locales/az.ts
```

`t(key, vars)` resolves a key in the active locale. Fallback order: active
locale, then English, then the key itself. `{name}` placeholders are replaced
from `vars`.

`translationProblems()` reports keys whose placeholder set differs from English.
`missingTranslations()` reports keys absent from a catalog. The i18n test covers
both.

### Adding a string

1. Add the key to `ru.ts`, `en.ts` and `az.ts`.
2. Keep the same `{placeholder}` names in every locale.
3. Use `t("key")` in a screen; do not inline user-facing text.
4. Run `node --test src/ui/i18n/strings.test.ts` and `npm run typecheck`.
5. Inspect the changed labels in all three locales.

Do not put role names or abilities in the UI catalogs. They come from the role
catalog.

Escape at the rendering boundary. Do not embed markup in an ordinary label.

## Role catalogs

Role names, abilities, team and art come from the locale catalogs in
`public/assets/data/<locale>.js`, loaded into `window.PG.roles`. Screens read
them through `src/infrastructure/catalog/role-catalog.ts`; a role name or ability
is never hardcoded.

`src/infrastructure/catalog/locale-files.ts` maps the three UI codes to catalog
files:

| UI code | Catalog file |
|---|---|
| `en` | `en_GB.js` |
| `ru` | `ru_RU.js` |
| `az` | `az_AZ.js` |

The artifact contains 27 catalog files, but only these three are requested by the
app and precached by the service worker. The rest stay fetchable.

The catalog also drives role art: `imageFor()` resolves the good or evil image
under `assets/img/roles/` from the role's image list.

## Role sheet

`/sheet` follows the current UI language. `/sheet/ru`, `/sheet/en` and
`/sheet/az` force one language. The sheet is read-only: its scenario filter and
Travellers toggle are reading preferences and never change the saved game.

The sheet uses the catalog's names, abilities and art. It shows the 72 standard
roles and, behind a separate toggle, the five reference Travellers.

## Product terminology

Keep product and domain terminology in its intended language: "Storyteller",
"Townsfolk", "Outsider", "Minion", "Demon", "Traveller" are game terms. The
Russian UI may translate surrounding copy, but the catalog's role names are
canonical for the selected locale.

## Verification

```sh
node --test src/ui/i18n/strings.test.ts
node --test src/ui/screens/sheet-scenarios.test.ts
npm run typecheck
```

For a visual change, switch the language in the running app and inspect the
affected route. The browser check includes a languages scenario.

## Adding a UI language

This is a larger change than adding a key:

1. Add a catalog file under `public/assets/data/`.
2. Add the code to `LOCALE_FILES` so the loader and the offline generator agree.
3. Add an i18n locale module and wire the language switch.
4. Decide whether `/sheet/<code>` is supported; the shell currently accepts
   `ru`, `en` and `az` only.
5. Update the browser language scenario.
6. Keep the default at `ru` unless the product decision changes.
