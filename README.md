# CrucibleSkills

A public library of `agentskills.io` skills for the Codex of Darkness Crucible chronicle management service.

## Prerequisites

1. Install and sign in to the `crucible` MCP Server in your agent client.
2. Read the extracted SAS Support Kit guides in [resources/](resources/README.md) as needed (no PDF required).

## Skill Catalog

| Skill | Path | Target Crucible Records | Capabilities |
|---|---|---|---|
| `create-chronicle` | [SKILL.md](skills/create-chronicle/SKILL.md) | `Chronicle`, `Story`, `StorytellerCharacter` | Guided Chronicle brainstorming, local Design Document creation, review gate, and MCP create or update sync. |
| `create-chapter` | [SKILL.md](skills/create-chapter/SKILL.md) | `Story`, `PlannedChapter`, `Scene`, `StorytellerCharacter` | SAS Support Kit workshop for Planned Chapters, Scene Cards, and Cast, plus MCP create or update sync. |

## Repository Layout

```text
CrucibleSkills/
├── README.md
├── resources/
│   ├── README.md
│   ├── sas-cast-guide.md
│   ├── sas-glossary.md
│   ├── sas-scene-guide.md
│   └── sas-story-process.md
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

## Skill Installation

Install each skill directory (`skills/create-chronicle/` and `skills/create-chapter/`) with its `references/` and `assets/` subdirectories intact. Configure and sign in to the `crucible` MCP Server in your agent harness before using either skill.

### Option 1: Multi-Harness CLI (`npx skills`)

Use the open `skills` CLI to install from GitHub into supported harnesses:

```bash
# Install all skills into the current project
npx skills add ROMzombie/CrucibleSkills

# Install all skills globally across projects
npx skills add ROMzombie/CrucibleSkills -g

# Install a single skill
npx skills add ROMzombie/CrucibleSkills --skill create-chapter
```

### Option 2: Manual Installation by Harness

Copy `skills/create-chronicle/` and `skills/create-chapter/` into your harness's project or global skills directory:

| Harness | Project Scope | Global Scope |
|---|---|---|
| **Antigravity** | `.agents/skills/<skill-name>/` | `~/.gemini/config/skills/<skill-name>/` |
| **Claude Code** | `.claude/skills/<skill-name>/` | `~/.claude/skills/<skill-name>/` |
| **Codex (OpenAI)** | `.codex/skills/<skill-name>/` (or `.agents/skills/<skill-name>/`) | `~/.codex/skills/<skill-name>/` (or `~/.agents/skills/<skill-name>/`) |
| **Cursor** | `.cursor/skills/<skill-name>/` | `~/.cursor/skills/<skill-name>/` |
| **Gemini CLI** | `.gemini/skills/<skill-name>/` (or `.agents/skills/<skill-name>/`) | `~/.gemini/skills/<skill-name>/` (or `~/.agents/skills/<skill-name>/`) |
| **GitHub Copilot (VS Code and CLI)** | `.github/skills/<skill-name>/` (also reads `.agents/skills/` and `.claude/skills/`) | `~/.copilot/skills/<skill-name>/` (or `~/.agents/skills/<skill-name>/`) |
| **Windsurf** | `.windsurf/skills/<skill-name>/` (or `.agents/skills/<skill-name>/`) | `~/.windsurf/skills/<skill-name>/` |

#### Manual Copy Examples

**Bash (macOS / Linux):**

```bash
git clone https://github.com/ROMzombie/CrucibleSkills.git /tmp/CrucibleSkills
mkdir -p .agents/skills
cp -r /tmp/CrucibleSkills/skills/create-chronicle .agents/skills/
cp -r /tmp/CrucibleSkills/skills/create-chapter .agents/skills/
rm -rf /tmp/CrucibleSkills
```

**PowerShell (Windows):**

```powershell
git clone https://github.com/ROMzombie/CrucibleSkills.git $env:TEMP\CrucibleSkills
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Recurse -Force $env:TEMP\CrucibleSkills\skills\create-chronicle .agents\skills\
Copy-Item -Recurse -Force $env:TEMP\CrucibleSkills\skills\create-chapter .agents\skills\
Remove-Item -Recurse -Force $env:TEMP\CrucibleSkills
```

> **Multi-Harness Tip:** Installing to `.agents/skills/` at your repository root lets Antigravity, Codex, Gemini CLI, GitHub Copilot, and Windsurf share one copy of the skills.
