# CrucibleSkills

A public library of `agentskills.io` skills for the Codex of Darkness Crucible chronicle management service.

## Prerequisites

1. Install and sign in to the `crucible` MCP Server in your agent client.
2. Keep `SAS_support_kit.pdf` in the repository root as the reference source for Storytelling Adventure System (SAS) terms.

## Skill Catalog

| Skill | Path | Target Crucible Records | Capabilities |
|---|---|---|---|
| `create-chronicle` | [SKILL.md](skills/create-chronicle/SKILL.md) | `Chronicle`, `Story`, `StorytellerCharacter` | Guided Chronicle brainstorming, local Design Document creation, review gate, and MCP create or update sync. |
| `create-chapter` | [SKILL.md](skills/create-chapter/SKILL.md) | `Story`, `PlannedChapter`, `Scene`, `StorytellerCharacter` | SAS Support Kit workshop for Planned Chapters, Scene Cards, and Cast, plus MCP create or update sync. |

## Repository Layout

```text
CrucibleSkills/
├── README.md
├── SAS_support_kit.pdf
└── skills/
    ├── create-chronicle/
    │   ├── SKILL.md
    │   ├── references/
    │   │   └── crucible-chronicle.md
    │   └── assets/
    │       └── chronicle-template.md
    └── create-chapter/
        ├── SKILL.md
        ├── references/
        │   ├── sas-methodology.md
        │   └── crucible-chapter.md
        └── assets/
            ├── chapter-template.md
            └── stc-template.md
```

## Architecture

### Shared Skill Workflow

Both skills follow a local-first workflow with an explicit user review gate before calling any MCP write tool.

```mermaid
flowchart LR
  INSPECT["1. Inspect Crucible<br/>Read-only MCP queries"] --> WORKSHOP["2. Guided Workshop<br/>Creative Q&A"]
  WORKSHOP --> LOCAL["3. Write Design Document<br/>Markdown + YAML frontmatter"]
  LOCAL --> GATE{"4. User Review Gate<br/>Approve content & writes"}
  GATE -.revise.-> WORKSHOP
  GATE -->|Approve| SYNC["5. Sync to Crucible<br/>Sequential MCP mutations"]
  SYNC --> WRITEBACK["6. Write Back IDs<br/>Update YAML frontmatter"]
```

### Crucible Planning Hierarchy and Skill Ownership

Crucible separates Storyteller planning (`PlannedChapter` and `Scene`) from player-visible session logs (`Chapter`).

```mermaid
flowchart TB
  subgraph ChronicleScope["create-chronicle Scope"]
    CHR["Chronicle<br/>Public pitch + ST settings"]
  end
  subgraph SharedScope["Shared Entities"]
    STY["Story<br/>Arc title, goals, notes"]
    STC["StorytellerCharacter<br/>Cast & stats"]
  end
  subgraph ChapterScope["create-chapter Scope"]
    PCH["PlannedChapter<br/>SAS Groundwork & Aftermath"]
    SCN["Scene<br/>MPS ratings & Scene Card fields"]
  end
  CHR --> STY
  CHR --> STC
  STY --> PCH
  PCH --> SCN
  STC -.mentioned in.-> PCH
  STC -.mentioned in.-> SCN
```
