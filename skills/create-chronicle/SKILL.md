---
name: create-chronicle
description: Guides a Storyteller through creating a local Chronicles of Darkness Chronicle Design Document and syncing it to Crucible via MCP. Use when a user wants to brainstorm, draft, or update a Crucible Chronicle, its key locations, planned Story arcs, or foundational Storyteller Characters.
compatibility: Requires the crucible MCP server (CreateChronicle, UpdateChronicle, UpdateChronicleStorytellerNotes, CreateStory, UpdateStory, CreateStorytellerCharacter, UpdateStorytellerCharacter).
metadata:
  version: "1.3.1"
  domain: chronicles-of-darkness
  service: crucible
---

# Create a Chronicle

This skill guides a Storyteller from early premise to a synced Crucible Chronicle.

## Before Starting

1. Read [references/crucible-chronicle.md](references/crucible-chronicle.md) before calling any MCP tool.
2. Read [assets/chronicle-template.md](assets/chronicle-template.md) when starting a new Design Document.
3. Check whether the user provided an existing Design Document.
   - If the file has a non-empty `crucible.chronicleId` in YAML frontmatter, run in **Update Mode**.
   - If no file exists or `crucible.chronicleId` is empty, run in **Create Mode**.

## Phase 1: Confirm Local Workspace

1. Confirm the local Design Document path with the user. Default to `~/chronicles/<chronicle-slug>/chronicle.md`.
2. In Update Mode, read the existing local Design Document to load `crucible.chronicleId`, `crucible.storytellerCharacters`, `crucible.stories`, and current draft content.
3. Do not call Crucible read tools during Phase 1. Rely on the local Design Document and Storyteller-provided context so third-party player-authored text is never ingested automatically.

## Phase 2: Guided Creative Workshop

Walk through one step at a time. If the user provides a freeform brain-dump, extract what they gave you and ask only for missing items.

1. **Premise and Public Pitch (Player-Visible)**:
   - Ask the user for `gamelines` (using canonical IDs from `references/crucible-chronicle.md`) and brainstorm ideas for the Chronicle premise.
   - Synthesize the brainstorm ideas into a player-facing `description` in Markdown. Keep Storyteller spoilers out of `description`.
   - Generate an evocative, catchy short `title` from `description`, unless the user requests a specific title.
   - Default `paidPerSession` and `isPublic` to `false` unless the user specifically requests otherwise. Active Listings manage applications automatically, and setting `isPublic: false` closes any open Listing.
   - Ask whether players earn Beats only through Group Beats. Set `groupBeats: true` if yes. Otherwise default `groupBeats` to `false`.

2. **Mood and Theme (Player-Visible)**:
   - Ask for `mood` (the table atmosphere, up to 200 characters).
   - Ask for `theme` (the central dramatic question, up to 200 characters).
   - Optionally record inspirational media touchstones in local notes.

3. **Setting Details (Storyteller-Only) and Shared Location Cast (Player-Visible)**:
   - Ask the user for a setting concept (city or locale, active factions, supernatural power structure, and playable hooks).
   - Synthesize the setting concept with `gamelines`, `description`, `mood`, and `theme` to draft `settingDetails` in Markdown. Cut worldbuilding trivia that does not drive conflict at the table.
   - Include a Markdown list of five locations with evocative, playable details in `settingDetails` to serve as play backdrops.
   - Using the same criteria (`gamelines`, `description`, `mood`, `theme`, and setting concept), generate five `StorytellerCharacter` entries — one associated with each of the five locations.
   - Associate each character with up to one active faction in the setting.
   - Mark all five characters as shared (`visibleToPlayers: true`). Keep Storyteller spoilers out of `name` and `visualDescription`, and record each character's location tie, faction allegiance (if any), hooks, and secrets in `description`.

4. **Narrative Goal and Planned Story Arcs (Storyteller-Only)**:
   - Ask for or draft `narrativeGoal` in Markdown to capture the central Chronicle tension and end-state questions.
   - If the user provides a narrative goal, break it into consistent story arcs and present them as a Markdown list of Stories.
   - Map each Story in that list to a structured `Story` entry (`title`, `goals`, `notes`, sequential `order`) in the Design Document so Phase 4 syncs each arc individually.
   - If the user does not provide a narrative goal, drafting initial `Story` arcs remains optional (typically 1 to 3 arcs).

5. **Key Narrative Cast and Private Storyteller Notes (Storyteller-Only)**:
   - Synthesize three key narrative personages (such as faction leaders, patrons, or primary antagonists) as `StorytellerCharacter` entries using `narrativeGoal`, the setting concept, `gamelines`, `description`, `mood`, `theme`, and the active factions already established in Step 3.
   - Do not mark these three characters as shared (`visibleToPlayers: false`). Keep details lean here and expand chapter-specific NPCs later.
   - Draft `chronicleNotes` for long-term Plan Chronicle notes (saved through `CreateChronicle` or `UpdateChronicle`).
   - Draft `storytellerNotes` for live-session Storytelling screen notes, safety lines, house rules, chronicle-level New Elements, and hidden twists (saved through `UpdateChronicleStorytellerNotes`).

## Phase 3: Write Local Design Document and Review Gate

1. Write the Design Document to the confirmed path using `assets/chronicle-template.md`.
2. Validate every field length, enum value, and numeric bound against `references/crucible-chronicle.md`.
3. Present a concise review summary to the user:
   - Separate **Player-Visible** fields (`title`, `description`, `mood`, `theme`, `gamelines`, `paidPerSession`, `isPublic`, plus `name` and `visualDescription` for `StorytellerCharacter` entries where `visibleToPlayers: true`) from **Storyteller-Only** fields (`settingDetails`, `narrativeGoal`, `chronicleNotes`, `storytellerNotes`, `Story` arcs, unshared `StorytellerCharacter` entries where `visibleToPlayers: false`, and private `description` and stats for all characters).
   - List the exact MCP mutations you plan to execute.
4. Warn the user that the Crucible MCP Server exposes no delete tools. In Update Mode, if the user removed a local `Story` or `StorytellerCharacter` that already has a Crucible ID, tell them to delete that record in the Crucible web UI.
5. Stop and wait for explicit user approval before calling any MCP mutation.

## Phase 4: Sync to Crucible and Write Back IDs

Execute MCP mutations in this exact order:

1. **Chronicle**:
   - In Create Mode, call `CreateChronicle` (`title`, `description`, `gamelines`, `paidPerSession`, `groupBeats`, `mood`, `theme`, `narrativeGoal`, `chronicleNotes`, `settingDetails`). Store the returned `id` as `crucible.chronicleId`.
   - In Update Mode, call `UpdateChronicle` with `id` and all changed fields.
2. **Private Live-Session Storyteller Notes**:
   - If `storytellerNotes` is non-empty or changed in Update Mode, call `UpdateChronicleStorytellerNotes` with `id` and `storytellerNotes`.
3. **Visibility Flag (Create Mode)**:
   - If `isPublic` is `true` in Create Mode, call `UpdateChronicle` because `CreateChronicle` does not accept `isPublic`.
4. **Foundational Storyteller Characters**:
   - Create or update all `StorytellerCharacter` records — both the five shared location characters (`visibleToPlayers: true`) and the three unshared narrative personages (`visibleToPlayers: false`) — before `Story` records so Crucible mention normalization resolves `@` mentions cleanly.
   - Call `CreateStorytellerCharacter` for entries without an ID, or `UpdateStorytellerCharacter` for entries with an existing `stcId`.
5. **Planned Story Arcs**:
   - Call `CreateStory` or `UpdateStory` sequentially for each `Story` using explicit `order: 0, 1, 2, ...` to prevent duplicate auto-assigned order values.
6. **Write Back IDs**:
   - Update the local Design Document YAML frontmatter with `crucible.chronicleId`, `crucible.storytellerCharacters`, `crucible.stories`, and `crucible.lastSyncedAt`.
