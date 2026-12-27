# Crucible Chronicle MCP Reference

Exact constraints, canonical enums, and non-obvious mutation semantics for `create-chronicle`. MCP tool schemas supply full argument types.

## Security and Ordering Constraints

- **No Delete or Reorder Tools**: The Crucible MCP Server exposes allowlisted create and update mutations only. Remove records in the Crucible web UI.
- **Local-First Context**: Do not call Crucible read tools in Phase 1. Rely on the local Design Document and Storyteller inputs so third-party text is not ingested automatically.
- **Mention Normalization Order**: Crucible normalizes `@` mentions on Chronicle Markdown fields (`description`, `narrativeGoal`, `settingDetails`), `Story` fields, and `StorytellerCharacter` fields. Create or update `StorytellerCharacter` records before saving narrative text that mentions them.

## Visibility Rules

- **Player-Visible**: `Chronicle.title`, `description`, `gamelines`, `paidPerSession`, `mood`, `theme`. Also `StorytellerCharacter.name` and `visualDescription` when `visibleToPlayers: true`.
- **Public Discovery**: `Chronicle.isPublic`. Active Listings manage application status automatically.
- **Storyteller-Only**: `Chronicle.narrativeGoal`, `settingDetails`, `chronicleNotes` (Plan Chronicle), `storytellerNotes` (live Storytelling screen), all `Story` fields, unshared `StorytellerCharacter` records, and `description` plus stats for all Storyteller Characters.

## Canonical Gameline IDs (`GAMELINE_IDS`)

Pass an array of these exact strings in `gamelines`:

- `chronicles-of-darkness`
- `vampire-the-requiem`
- `werewolf-the-forsaken`
- `mage-the-awakening`
- `promethean-the-created`
- `changeling-the-lost`
- `hunter-the-vigil`
- `geist-the-sin-eaters`
- `mummy-the-curse`
- `demon-the-descent`
- `beast-the-primordial`
- `deviant-the-renegades`
- `custom`

## Field Limits and Ranges

- `Chronicle`: `title` required non-empty, `description` required non-empty max `50,000`, `mood` / `theme` max `200`, `narrativeGoal` / `settingDetails` / `chronicleNotes` max `20,000`, `storytellerNotes` max `10,000`.
- `Story`: `title` required non-empty max `200`, `goals` / `notes` max `20,000`, `order` integer `>= 0` (`0, 1, 2, ...`).
- `StorytellerCharacter`: `name` required non-empty max `200`, `visualDescription` / `description` max `10,000`, `diePools` max `50` entries (`description` max `100`, `dice` integer `0..30`, `0` is a chance die).

## Storyteller Character Types and Templates

- `STORYTELLER_TYPE_IDS`: `expanded`, `horror`, `hobgoblin`, `angel`, `ghost`, `hedge-ghost`, `spirit`, `goetia`, or `null`.
- `TEMPLATE_IDS` (only when `type` is `"expanded"`): `vampire`, `mage`, `werewolf`, `promethean`, `changeling`, `hunter`, `sin-eater`, `mummy`, `beast`, `demon`, `deviant`.
- `typeData` (quick types): `{ ratings: [{ name, value }], traits: [{ category, name, value?, wikiKey? }], details: [{ type, value }] }`. Max `100` entries per array, trait `value` integer `0..10`, text max `2,000` characters. Omitting `wikiKey` on all traits restores stored keys on update.
- `health`: max `50` boxes. `willpower`: max `50`. `conditions`: max `50` entries (`name` max `100`, text max `2,000`).
- `SHEET_DATA_EXCLUDED_KEYS` (stripped from `sheetData`, so pass these as top-level arguments instead): `name`, `template`, `beats`, `experiences`, `spentExperiences`, `visualDescription`, `personalDescription`, `characterSecrets`, `storytellerNotes`, `health`, `willpower`, `conditions`.

## MCP Mutation Semantics

### `CreateChronicle`
Accepts `chronicleNotes` (Plan Chronicle notes) and `groupBeats`. Does not accept `isPublic` or `storytellerNotes`.

### `UpdateChronicle`
Accepts `chronicleNotes`, `groupBeats`, and `isPublic`. Omit or pass `null` to keep unchanged. Pass `""` to clear `mood`, `theme`, `narrativeGoal`, `chronicleNotes`, or `settingDetails`. Empty `title` or `description` is ignored. Active Listings control applications automatically, and setting `isPublic: false` closes open Listings.

### `UpdateChronicleStorytellerNotes`
Sets live-session `storytellerNotes` (`String!`). Pass `""` to clear.

### `CreateStory` and `UpdateStory`
Pass sequential `order: 0, 1, 2, ...`. Omit or pass `null` to keep unchanged. Pass `""` to clear `goals` or `notes`.

### `CreateStorytellerCharacter` and `UpdateStorytellerCharacter`
Omit unchanged fields. Pass `type: null` to clear `type` and type-specific data. Passing `diePools` replaces the entire list.
