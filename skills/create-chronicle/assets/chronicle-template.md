---
schemaVersion: 1
kind: chronicle-design
crucible:
  chronicleId: ""
  lastSyncedAt: ""
  stories: []
  # Example:
  # - localKey: story-1
  #   storyId: ""
  #   title: ""
  storytellerCharacters: []
  # Example:
  # - localKey: stc-1
  #   stcId: ""
  #   name: ""
title: ""
gamelines:
  - chronicles-of-darkness
isPublic: false
paidPerSession: false
groupBeats: false
mood: ""
theme: ""
---

# <Chronicle Title>

## Player-Facing Description

<!-- Public pitch shown to players. Keep Storyteller secrets out of this section. Max 50,000 characters. -->

## Setting Details (Storyteller-Only)

<!-- City or locale, active factions, power structures, and playable hooks. Max 20,000 characters. -->

### Key Locations

- **<Location 1>**: <!-- Evocative backdrop details and playable hooks. -->
- **<Location 2>**: <!-- Evocative backdrop details and playable hooks. -->
- **<Location 3>**: <!-- Evocative backdrop details and playable hooks. -->
- **<Location 4>**: <!-- Evocative backdrop details and playable hooks. -->
- **<Location 5>**: <!-- Evocative backdrop details and playable hooks. -->

## Narrative Goal (Storyteller-Only)

<!-- Central Chronicle tension and end-state questions. Max 20,000 characters. -->

## Chronicle Notes (Plan Chronicle, Storyteller-Only)

<!-- Long-term planning notes stored on Chronicle.chronicleNotes. Max 20,000 characters. -->

## Live-Session Storyteller Notes (Storyteller-Only)

<!-- Safety lines, house rules, chronicle-level New Elements, and hidden twists stored on Chronicle.storytellerNotes. Max 10,000 characters. -->

## Planned Story Arcs (Storyteller-Only)

<!-- Each arc from the Phase 2 Step 4 Story list maps to a Story subsection below and syncs via CreateStory or UpdateStory. -->

### Story 1: <Story Title>
- **localKey**: `story-1`
- **order**: `0`
- **Goals**:
- **Notes**:

## Foundational Cast

### Shared Location Cast (visibleToPlayers: true)

#### <Location Character Name>
- **localKey**: `stc-1`
- **visibleToPlayers**: `true`
- **pinned**: `false`
- **type**: `null`
- **Visual Description (Player-Visible if visibleToPlayers is true)**:
- **Storyteller Notes and Background (Storyteller-Only)**: <!-- Record location tie, optional single faction allegiance, hooks, and secrets. -->
- **Die Pools**:
  - `Skill or Action (X dice)`

### Private Narrative Cast (visibleToPlayers: false)

#### <Narrative Personage Name>
- **localKey**: `stc-6`
- **visibleToPlayers**: `false`
- **pinned**: `false`
- **type**: `null`
- **Visual Description (Player-Visible if visibleToPlayers is true)**:
- **Storyteller Notes and Background (Storyteller-Only)**: <!-- Record role in the narrative goal, faction tie, hooks, and secrets. -->
- **Die Pools**:
  - `Skill or Action (X dice)`
