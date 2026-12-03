# Crucible Chronicle MCP Reference

This reference lists the exact Crucible MCP tools, visibility rules, enums, and validation bounds for `create-chronicle`.

## Security and Deletion Constraints

- **No Delete or Reorder Tools**: The Crucible MCP Server exposes allowlisted create and update mutations only. Removing a record requires the Crucible web UI.
- **Local-First Context**: This skill does not call Crucible read tools to fetch remote Chronicle or roster data. Work from the local Design Document and Storyteller-provided inputs so third-party player-authored text is never ingested automatically.
- **Mention Normalization Order**: Crucible runs `normalizeMentions` on Chronicle Markdown fields (`description`, `narrativeGoal`, `settingDetails`), `Story` fields (`goals`, `notes`), and `StorytellerCharacter` fields (`visualDescription`, `description`). Create or update `StorytellerCharacter` records before saving narrative text that mentions them.

## Visibility Matrix

| Field | Tool | Audience |
|---|---|---|
| `title`, `description`, `gamelines`, `paidPerSession` | `CreateChronicle`, `UpdateChronicle` | Player-Visible (Public if `isPublic: true`) |
| `mood`, `theme` | `CreateChronicle`, `UpdateChronicle` | Player-Visible |
| `isPublic`, `acceptingApplications` | `UpdateChronicle` | Public Discovery |
| `narrativeGoal`, `settingDetails` | `CreateChronicle`, `UpdateChronicle` | Storyteller-Only |
| `storytellerNotes` | `UpdateChronicleStorytellerNotes` | Storyteller-Only |
| `Story` (`title`, `goals`, `notes`, `order`) | `CreateStory`, `UpdateStory` | Storyteller-Only |
| `StorytellerCharacter.name`, `visualDescription` | `CreateStorytellerCharacter`, `UpdateStorytellerCharacter` | Player-Visible when `visibleToPlayers: true` |
| `StorytellerCharacter.description` and stats | `CreateStorytellerCharacter`, `UpdateStorytellerCharacter` | Storyteller-Only |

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

- `Chronicle.title`: required, non-empty string.
- `Chronicle.description`: required, non-empty Markdown string, max `50,000` characters.
- `Chronicle.mood`: max `200` characters.
- `Chronicle.theme`: max `200` characters.
- `Chronicle.narrativeGoal`: max `20,000` characters.
- `Chronicle.settingDetails`: max `20,000` characters.
- `Chronicle.storytellerNotes`: max `10,000` characters.
- `Story.title`: required, non-empty, max `200` characters.
- `Story.goals`, `Story.notes`: max `20,000` characters each.
- `Story.order`: integer `>= 0`. Pass `0, 1, 2, ...` sequentially.
- `StorytellerCharacter.name`: required, non-empty, max `200` characters.
- `StorytellerCharacter.visualDescription`, `StorytellerCharacter.description`: max `10,000` characters each.
- `StorytellerCharacter.diePools`: max `50` entries. Each `description` is non-empty and max `100` characters. Each `dice` value is an integer from `0` to `30` (`0` means a chance die).

## Storyteller Character Types and Templates

- `STORYTELLER_TYPE_IDS`: `expanded`, `horror`, `angel`, `ghost`, `spirit`, `goetia`, or `null` (quick or non-combatant).
- `TEMPLATE_IDS` (only when `type` is `"expanded"`): `vampire`, `mage`, `werewolf`, `promethean`, `changeling`, `hunter`, `sin-eater`, `mummy`, `beast`, `demon`, `deviant`.
- `typeData` (for `horror`, `angel`, `ghost`, `spirit`, `goetia`): `{ ratings: [{ name, value }], traits: [{ category, name, value? }], details: [{ type, value }] }`. Max `100` entries per array. Trait `value` is an integer `0..10`. Text is max `2,000` characters.
- `health`: max `50` boxes. `willpower`: max `50`. `conditions`: max `50` entries (`name` max `100` characters, text max `2,000` characters).
- `SHEET_DATA_EXCLUDED_KEYS` (stripped from `sheetData` — pass these as top-level arguments instead): `name`, `template`, `beats`, `experiences`, `spentExperiences`, `visualDescription`, `personalDescription`, `characterSecrets`, `storytellerNotes`, `health`, `willpower`, `conditions`.

## MCP Mutation Semantics

### `CreateChronicle`
Inputs: `title: String!`, `description: String!`, `gamelines: [String!]`, `paidPerSession: Boolean`, `mood: String`, `theme: String`, `narrativeGoal: String`, `settingDetails: String`.
Does not accept `isPublic`, `acceptingApplications`, or `storytellerNotes`.

### `UpdateChronicle`
Inputs: `id: ID!`, `title: String`, `description: String`, `isPublic: Boolean`, `acceptingApplications: Boolean`, `gamelines: [String!]`, `paidPerSession: Boolean`, `mood: String`, `theme: String`, `narrativeGoal: String`, `settingDetails: String`.
- Omit or pass `null` to keep a field unchanged.
- Pass `""` to clear `mood`, `theme`, `narrativeGoal`, or `settingDetails`.
- Empty `title` or `description` is ignored.
- Setting `isPublic: false` also sets `acceptingApplications: false`.

### `UpdateChronicleStorytellerNotes`
Inputs: `id: ID!`, `storytellerNotes: String!`.
Pass `""` to clear private Storyteller notes.

### `CreateStory` and `UpdateStory`
- `CreateStory`: `chronicleId: ID!`, `title: String!`, `goals: String`, `notes: String`, `order: Int`.
- `UpdateStory`: `id: ID!`, `title: String`, `goals: String`, `notes: String`, `order: Int`. Omit or pass `null` to keep unchanged. Pass `""` to clear `goals` or `notes`.

### `CreateStorytellerCharacter` and `UpdateStorytellerCharacter`
- `CreateStorytellerCharacter`: `chronicleId: ID!`, `name: String!`, `visualDescription: String`, `description: String`, `visibleToPlayers: Boolean`, `pinned: Boolean`, `type: String`, `typeData: JSON`, `diePools: [DiePoolInput!]`, `health: JSON`, `willpower: JSON`, `conditions: JSON`, `sheetTemplate: String`, `sheetData: JSON`.
- `UpdateStorytellerCharacter`: `id: ID!` plus any optional fields above. Omit unchanged fields. Do not pass `null` unless clearing a field (`type: null` clears `type` and resets type-specific data). Passing `diePools` replaces the entire list.
