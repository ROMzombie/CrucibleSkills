# SAS Cast Structure Template

Use this structure for each new or updated Storyteller Character in a Planned Chapter.

## Variant A: Non-Combatant or Quick NPC (`type: null`)

### <Name, Role> (Example: Evelyn, the Suspicious Librarian)
- **localKey**: `stc-1`
- **existingStcId**: `""`
- **visibleToPlayers**: `false`
- **pinned**: `false`
- **type**: `null`

#### Visual Description (`visualDescription`, max 10,000 chars)
- `<Short vivid statement 1.>`
- `<Short vivid statement 2.>`
- `<Short vivid statement 3.>`

#### Storyteller Description (`description`, max 10,000 chars)
- **Quotes**:
  - (`<Skill/Power>`) `"<Line 1>"`
  - (`<Skill/Power>`) `"<Line 2>"`
  - (`<Skill/Power>`) `"<Line 3>"`
- **Personality Mechanics**: Virtue `<Virtue>`, Vice `<Vice>` — `<1 to 2 sentences on how these drive the character.>`
- **Background**: `<Brief touchstone facts only.>`
- **Storytelling Hints**: `<Direct shop talk on the character's narrative purpose and portrayal.>`
- **Character Relationships**:
  - `<Name>` (`<Concept>`): `<Relationship note.>`

#### Die Pools (`diePools`)
- `Research (5 dice)` — `<Short behavior cue on how the character uses this pool.>`

---

## Variant B: Combatant or Supernatural NPC (`type: "expanded"` or `"horror"` / `"hobgoblin"` / `"angel"` / `"ghost"` / `"hedge-ghost"` / `"spirit"` / `"goetia"`)

### <Name, Role>
- **localKey**: `stc-2`
- **existingStcId**: `""`
- **visibleToPlayers**: `false`
- **pinned**: `true`
- **type**: `expanded`
- **sheetTemplate**: `vampire`

#### Visual Description (`visualDescription`)
- `<Short vivid statement 1.>`
- `<Short vivid statement 2.>`

#### Storyteller Description (`description`)
- **Quotes**: 3 situational lines.
- **Personality Mechanics**: Virtue and Vice with brief explanation.
- **Background**: Brief touchstone facts.
- **Storytelling Hints**: Tactical role, narrative purpose, and portrayal notes.
- **Character Relationships**: Ties to PCs and Cast.

#### Statistics
- **Health**: `<Boxes>`
- **Willpower**: `<Temporary / Permanent>`
- **Conditions**: `<Active Conditions>`
- **Die Pools** (pre-calculated):
  - `Brawl Attack (8 dice)`
  - `Social Manipulation (7 dice)`
- **Sheet Data or Type Data**:
  - For `type: "expanded"`, omit `SHEET_DATA_EXCLUDED_KEYS` from `sheetData` and pass `health`, `willpower`, and `conditions` as top-level arguments.
  - For `horror`, `hobgoblin`, `angel`, `ghost`, `hedge-ghost`, `spirit`, or `goetia`, populate `typeData` (`ratings`, `traits`, `details`).
