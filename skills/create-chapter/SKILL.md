---
name: create-chapter
description: Guides a Storyteller through crafting a Planned Chapter, its SAS Scenes, and its Storyteller Characters using the Storytelling Adventure System (SAS) process, then syncs them to Crucible via MCP. Use when designing, writing, or updating a Crucible Planned Chapter.
compatibility: Requires the crucible MCP server (CreateStory, CreatePlannedChapter, UpdatePlannedChapter, CreateScene, UpdateScene, CreateStorytellerCharacter, UpdateStorytellerCharacter).
metadata:
  version: "1.1.0"
  domain: chronicles-of-darkness
  methodology: sas
  service: crucible
---

# Create a Chapter

This skill guides a Storyteller through writing a local SAS Design Document and syncing it to Crucible as a **Planned Chapter** (`PlannedChapter`), its **Scenes** (`Scene`), and its **Cast** (`StorytellerCharacter`).

> [!IMPORTANT]
> Target `PlannedChapter` (Storyteller-only plan under a `Story` that owns `Scene` records). Do not call `CreateChapter` (`Chapter` is a player-visible post-session log).

## Before Starting

1. Read [references/sas-methodology.md](references/sas-methodology.md) and [references/crucible-chapter.md](references/crucible-chapter.md) before drafting or calling MCP tools.
2. Read [assets/chapter-template.md](assets/chapter-template.md) and [assets/stc-template.md](assets/stc-template.md) when starting a new Design Document.
3. Check whether the user provided an existing Design Document.
   - If `crucible.plannedChapterId` is non-empty in YAML frontmatter, run in **Update Mode**.
   - Otherwise, run in **Create Mode**.

## Phase 1: Local Context and Story Selection

1. Confirm the local Design Document path with the user. Default to `<chronicle-folder>/chapters/<chapter-slug>.md`.
2. Gather `crucible.chronicleId`, existing `Story` IDs, and existing `StorytellerCharacter` IDs from the local Chronicle Design Document (for example, `<chronicle-folder>/chronicle.md`), the existing Chapter Design Document in Update Mode, or directly from the Storyteller.
3. Do not call Crucible read tools during Phase 1. Rely on local Design Documents and Storyteller-provided context so third-party player-authored text is never ingested automatically.
4. Ask the user to **select an existing `Story`** (using its local `storyId`) or **define a new `Story`** (`title`, `goals`, `notes`, and `order`).
5. Confirm the target `PlannedChapter` `order` (defaulting to `0` for a new Story, or the next sequential index from local chapter documents).
6. Keep all chapter-level SAS Groundwork and Aftermath on `PlannedChapter.narrativeStructure`, not on `Story.notes`.

## Phase 2: SAS Guided Workshop

Follow the Storytelling Adventure System (SAS) structure from `references/sas-methodology.md`. Walk through one section at a time, or extract details from a user brain-dump and ask only for missing pieces.

### Step 1: Introduction and Groundwork

1. **Adventure Ratings**:
   - Count total Scenes (including optional Scenes).
   - Set overall MPS ratings (`Mental`, `Physical`, `Social` from `0` to `5`) as an overall impression, not a mathematical average.
   - Set target `XP Level` for the group.
2. **Introduction (Optional)**: Note chapter-specific mood, theme, or inspirational sources.
3. **The Treatment**:
   - Write a one-paragraph synopsis of the core conflict.
   - Write a frank roadmap of the chapter that marks every twist, reversal, and branching turning point. Never hide surprises in later Scenes.
4. **Background and Set-Up**:
   - Include only backstory that directly drives this chapter's conflict.
   - Detail PC motives, patrons, rumors, and lead-in hooks before Scene 1.
5. **New Elements and Storytelling Mechanics (Optional)**:
   - List reusable rules objects (Merits, powers, items) under **New Elements**.
   - List chapter-wide subsystems (such as an alert track) under **Storytelling Mechanics**.

### Step 2: The Cast

1. Focus only on key characters. Skip generic background extras.
2. Give minor named NPCs distinct roles (for example, "Evelyn, the Suspicious Librarian", not "A Librarian").
3. Reuse existing `StorytellerCharacter` records from the local Chronicle Design Document or Storyteller-provided `stcId` entries where possible.
4. For each new or updated Storyteller Character, draft using `assets/stc-template.md`:
   - `visualDescription`: 2 to 4 short, modular statements without trait lists.
   - `description`: **Quotes** (3 situational lines), **Personality Mechanics** (Virtue and Vice plus 1 to 2 sentences), **Background** (brief touchstones only), **Storytelling Hints** (direct shop talk on narrative purpose), and **Character Relationships**.
   - **Statistics**: Choose **Non-Combatant** (lean `diePools`, `type: null`) or **Combatant / Supernatural** (`type`, `typeData` or `sheetTemplate` + `sheetData`, `health`, `willpower`, `conditions`, and pre-calculated `diePools`). Keep 5-dot traits rare.

### Step 3: Scenes and Scene Cards

1. Enforce SAS scene discipline. Anchor every Scene in a specific time and place with an active conflict or player choice.
2. Move overarching character goals to **The Cast** and pre-chapter history to **Background and Set-Up**.
3. For each Scene (`order: 0, 1, 2, ...`), draft every Crucible `Scene` field:
   - `title`, `isOptional`, and MPS ratings (`mental`, `physical`, `social` from `0` to `5`).
   - `overview`: Synopsis, trigger, and central conflict.
   - `description`: Short modular sentences to drop into play, not a wall of read-aloud text.
   - `storytellerGoals`: Narrative purpose, the key player choice, and antagonist goals.
   - `characterGoals`: Immediate PC objectives in this Scene.
   - `actions`: Player approaches, clues, NPC tactics, and the **Key Action**.
   - `dicePool`: Key Action dice pool string (max 500 characters).
   - `hindrances`: Colorful obstacles with modifiers in parentheses, such as `Slippery Road (-1)`.
   - `help`: Clever-play advantages with modifiers in parentheses, such as `Cover (+2 DV)`.
   - `rollResults`: Concrete outcomes for Dramatic Failure, Failure, Success, and Exceptional Success.
   - `consequences`: Effects that change future Scenes inside this chapter.
   - `other`: Extra Scene Card cues (timers, arrivals, props).
4. Generate a compact **Scene Card** block in the local document for each Scene. Every fact on a Scene Card must already appear in the Scene body.

### Step 4: Aftermath

1. Detail consequences that radiate outside this chapter as seeds for future chapters or Stories.
2. List 3 or 4 specific actions or decisions for end-of-chapter Beat or Experience awards.

## Phase 3: Write Local Design Document and Review Gate

1. Write the Design Document to the confirmed path using `assets/chapter-template.md`.
2. Validate every field length, MPS rating (`0..5`), and `StorytellerCharacter` bound against `references/crucible-chapter.md`. Confirm `PlannedChapter.narrativeStructure` fits within `20,000` characters.
3. Present a concise review summary to the user:
   - Target `Chronicle`, `Story` (existing or new), and `PlannedChapter` title.
   - Cast creates and updates (noting `visibleToPlayers`).
   - Scene sequence table (`order`, `title`, `isOptional`, `Mental/Physical/Social`).
   - Exact list of planned MCP mutations.
4. Warn the user that the Crucible MCP Server exposes no delete tools. In Update Mode, if the user removed a local Scene or Storyteller Character that has a Crucible ID, tell them to delete it in the Crucible web UI.
5. Stop and wait for explicit user approval before calling any MCP mutation.

## Phase 4: Sync to Crucible and Write Back IDs

Execute MCP mutations in this exact order:

1. **Parent Story (If New)**:
   - Call `CreateStory` with `chronicleId`, `title`, `goals`, `notes`, and explicit next `order`. Store `crucible.storyId`.
2. **Storyteller Characters**:
   - Create or update all chapter `StorytellerCharacter` records before `PlannedChapter` and `Scene` records so Crucible mention normalization resolves `@` mentions cleanly.
   - Store each `stcId` in `crucible.storytellerCharacters`.
3. **Planned Chapter**:
   - Assemble `narrativeStructure` Markdown from Adventure Ratings, Introduction, The Treatment, Background and Set-Up, New Elements, Storytelling Mechanics, and Aftermath.
   - Call `CreatePlannedChapter` (with `storyId`, `title`, `narrativeStructure`, and explicit next `order`) or `UpdatePlannedChapter` in Update Mode. Store `crucible.plannedChapterId`.
4. **Scenes (Sequential)**:
   - For each Scene in order (`0, 1, 2, ...`), call `CreateScene` (if no `sceneId`) or `UpdateScene` (if `sceneId` exists) sequentially with explicit `order`.
   - Store each `sceneId` in `crucible.scenes`.
5. **Write Back IDs**:
   - Update the local Design Document YAML frontmatter with `chronicleId`, `storyId`, `plannedChapterId`, `storytellerCharacters`, `scenes`, and `lastSyncedAt`.
