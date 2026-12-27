# Crucible Chapter MCP Reference

Exact constraints, canonical enums, and non-obvious mutation semantics for `create-chapter`. MCP tool schemas supply full argument types.

## Planned Chapter vs. Session Chapter

- **`PlannedChapter` (`CreatePlannedChapter`, `UpdatePlannedChapter`)**: Storyteller-only plan nested under a `Story`. Owns `Scene` records. Use this for `create-chapter`.
- **`Chapter` (`CreateChapter`, `UpdateChapter`)**: Player-visible session log with `sequence` and `sessionDate`. Do not use this in `create-chapter`.

## Security and Ordering Constraints

- **No Delete or Reorder Tools**: Crucible MCP exposes create and update mutations only. Remove records in the Crucible web UI.
- **Sequential Ordering**: `Story`, `PlannedChapter`, and `Scene` use 0-indexed `order: Int`. Call `CreateStory`, `CreatePlannedChapter`, and `CreateScene` sequentially with explicit `order: 0, 1, 2, ...`.
- **Mention Normalization**: Crucible normalizes `@` mentions on `Story`, `PlannedChapter`, `Scene`, and `StorytellerCharacter` Markdown fields. Create or update `StorytellerCharacter` records before narrative records that mention them.
- **Local-First Context**: Do not call Crucible read tools in Phase 1. Gather IDs and context from local Design Documents and Storyteller inputs.

## Field Limits and Ranges

- `Story.title`, `PlannedChapter.title`, `Scene.title`: required non-empty, max `200` characters.
- `Story.goals`, `Story.notes`, `PlannedChapter.narrativeStructure`: max `20,000` characters each.
- `Scene` Markdown fields (`overview`, `description`, `storytellerGoals`, `characterGoals`, `actions`, `hindrances`, `help`, `rollResults`, `consequences`, `other`): max `20,000` characters each.
- `Scene.dicePool`: max `500` characters.
- `Scene.mental`, `Scene.physical`, `Scene.social`: integer `0` to `5`.
- `Scene.isOptional`: boolean.
- `StorytellerCharacter`: `name` required non-empty max `200`, `visualDescription` / `description` max `10,000`, `diePools` max `50` entries (`description` max `100`, `dice` integer `0..30`, `0` is a chance die).

## Storyteller Character Types and Templates

- `STORYTELLER_TYPE_IDS`: `expanded`, `horror`, `hobgoblin`, `angel`, `ghost`, `hedge-ghost`, `spirit`, `goetia`, or `null`.
- `TEMPLATE_IDS` (only when `type` is `"expanded"`): `vampire`, `mage`, `werewolf`, `promethean`, `changeling`, `hunter`, `sin-eater`, `mummy`, `beast`, `demon`, `deviant`.
- `typeData` (quick types): `{ ratings: [{ name, value }], traits: [{ category, name, value?, wikiKey? }], details: [{ type, value }] }`. Max `100` entries per array, trait `value` integer `0..10`, text max `2,000` characters. Omitting `wikiKey` on all traits restores stored keys on update.
- `health`: max `50` boxes. `willpower`: max `50`. `conditions`: max `50` entries (`name` max `100`, text max `2,000`).
- `SHEET_DATA_EXCLUDED_KEYS` (stripped from `sheetData`, so pass these as top-level arguments instead): `name`, `template`, `beats`, `experiences`, `spentExperiences`, `visualDescription`, `personalDescription`, `characterSecrets`, `storytellerNotes`, `health`, `willpower`, `conditions`.

## MCP Tool Summary

| Tool | Semantic Notes |
|---|---|
| `CreateStory` | Pass explicit sequential `order`. |
| `UpdateStory` | Omit or `null` keeps value. Pass `""` to clear text fields. |
| `CreatePlannedChapter` | Store SAS Groundwork and Aftermath in `narrativeStructure`. Pass explicit `order`. |
| `UpdatePlannedChapter` | Omit or `null` keeps value. Pass `""` to clear `narrativeStructure`. |
| `CreateScene` | Pass MPS ratings `0..5` and explicit sequential `order`. |
| `UpdateScene` | Omit or `null` keeps value. Pass `""` to clear text fields. |
| `CreateStorytellerCharacter` | Create before narrative records that mention it. |
| `UpdateStorytellerCharacter` | Omit unchanged fields. Pass `type: null` to clear `type`. `diePools` replaces the entire list. |
