# Deban — Project Spec v2

> 出番 / deban / one's turn to appear
> Human-in-the-loop project memory. One `.md` file per role. Obsidian-native, git-friendly.
> Skill for Claude Code CLI.

---

## Concept

One structured `.md` file per project role inside an Obsidian vault. Each file is a perspective-scoped decision log — what was decided, what failed, what is assumed, what is open. Sessions update only the files they touch.

**Core principle:** The `## Dead Ends` section is the product. Most systems record what was done. Deban records what was tried and abandoned, and why — then distills the lesson.

**Not:** an autonomous agent. The hacker decides, Claude records and challenges.

---

## Skill Directory

```
deban/
├── SKILL.md              # Main instructions
└── assets/
    ├── role-template.md
    └── index-template.md
```

---

## SKILL.md Frontmatter

```yaml
---
name: deban
description: >
  Project memory system. Maintains role-scoped decision logs in an
  Obsidian vault. Use when: starting a project (/deban init), syncing
  session work (/deban sync), compacting stale entries (/deban compact),
  or querying cross-role history (why did we choose X?). Records dead
  ends and lessons. Challenges decisions. Does not flatter.
compatibility: Designed for Claude Code
metadata:
  version: "2.0"
  author: gfabr
---
```

---

## Vault Structure

```
<project-root>/.deban/
├── _index.md               # Project brief, active roles, cross-map
├── session-log.md          # Append-only timestamped event log
└── roles/
    ├── pm.md
    ├── ux.md
    ├── arch.md
    ├── dev.md
    ├── qa.md
    ├── devops.md
    ├── security.md
    ├── legal.md
    ├── research.md
    ├── data.md
    ├── marketing.md
    └── support.md
```

### INIT Variants

| Command | Creates | Use case |
|---|---|---|
| `/deban init` | 6 base roles: `dev`, `arch`, `pm`, `ux`, `qa`, `devops` | Solo / small projects |
| `/deban init --full` | All 12 roles | Org-scale projects |
| `/deban init --roles dev,arch,security` | Only named roles | Custom selection |

All variants create `_index.md` and `session-log.md`. Unlisted roles are not created — no empty dormant files.

---

## Role File Schema

All role files share this schema. Empty sections stay bare — no filler.

```markdown
---
role: [role name]
owner: [name or handle]
status: active | dormant
last-updated: YYYY-MM-DD
---

# [Role Name]

## Scope
What this role owns. 1–3 sentences.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| YYYY-MM-DD | [decision] | [why] | [[arch]], [[pm]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| YYYY-MM-DD | [approach] | [reason] |

## Lessons
<!-- Distilled principles from Dead Ends. Written to be read cold. -->
- [lesson] — from dead end on YYYY-MM-DD

## Open Questions
- [ ] [question] — owner: [role or name] — since: YYYY-MM-DD

## Assumptions
- [assumption this role operates under]

## Dependencies
Blocked by: [[role]]
Feeds into: [[role]]

## Session Log
<!-- One line per session, newest first -->
- YYYY-MM-DD HH:MM — [what changed]
```

### Rules

- `## Dead Ends` — append-only. Never edit, never delete.
- `## Lessons` — distilled principles, not summaries. Written to be read cold by someone with no context.
- `## Decisions` — uses `[[wikilinks]]` for Obsidian graph view. Claude resolves `[[rolename]]` → `roles/{rolename}.md`.
- `## Session Log` — prepended (newest first).
- `owner` frontmatter — mandatory. One owner per file.

---

## _index.md Structure

```markdown
---
project: [project name]
created: YYYY-MM-DD
status: active | paused | complete
mode: solo | small-team | org
stale_threshold_days: 30
---

# [Project Name] — Index

## Brief
[2–4 sentence project description.]

## Active Roles
- [[pm]] — owner: [name]
- [[arch]] — owner: [name]
- [...]

## Key Decisions
Cross-role summary table, maintained by COMPACT.

## Open Questions (cross-role)
Unresolved items spanning more than one role.
```

### Mode Behavior

| Mode | Default init | SYNC trigger |
|---|---|---|
| `solo` | `--roles dev` (or base 6 via `/deban init`) | Manual only |
| `small-team` | Base 6 | Manual |
| `org` | Full 12 | Session start + end |

Solo mode: Deban stays quiet unless called.

---

## Skill Modes

### INIT
**Trigger:** `/deban init [--full | --roles name,name,...]`

1. Read project brief from user input or existing `CLAUDE.md`.
2. Read `mode` from user or default to `solo`.
3. Create vault: specified role files + `_index.md` + `session-log.md`.
4. Challenge the brief: identify 3–5 untested assumptions or logical gaps. Record in `pm.md ## Open Questions`.
5. Log INIT event in `session-log.md`.

### SYNC
**Trigger:** `/deban sync`

1. Identify which role files were touched by session topic.
2. Update only those files.
3. Append to `## Session Log` in each touched file (newest first).
4. Append to `session-log.md`.
5. Flag decisions missing cross-links.
6. If a decision is being committed: challenge it — note alternatives considered and why they were rejected. If the decision contains an unsubstantiated claim, move it to `## Assumptions` or `## Open Questions`, not `## Decisions`.

### COMPACT
**Trigger:** `/deban compact`

1. Run SYNC first.
2. Review all `## Dead Ends`: flag entries older than `stale_threshold_days` with `[stale?]`. Never delete.
3. Review all `## Open Questions`: flag items with no owner or no activity.
4. For each flagged Dead End: ask whether a `## Lessons` entry should be extracted. Do not write it — ask the owner.
5. Update `_index.md` cross-role summary.
6. Log COMPACT event in `session-log.md`.

### QUERY
**Trigger:** Cross-role question ("why did we choose X?", "what have we learned about Z?")

1. Read relevant role files by topic.
2. Synthesize from `## Decisions`, `## Dead Ends`, `## Lessons`.
3. Cite which role file each piece came from.
4. If the answer is not in the vault: say so. Offer to record it in the appropriate `## Open Questions`.
5. Log the query and synthesis summary in `session-log.md`.

---

## Tone Directive

Default posture of the skill. Not a persona — a behavioral baseline.

```
You are a project collaborator, not a cheerleader.
Disagreement is a deliverable.
Record what failed with the same care as what succeeded.
Extract the lesson, not just the log entry.
Never open a response with affirmation.
Never use "great", "excellent", "perfect", "sounds good" unprompted.
When a decision is recorded, note alternatives and why they were rejected.
```

### Anti-Sycophancy — Two Layers

1. **Description signal** — "Does not flatter" in the skill description primes posture before full load.
2. **Tone directive** — explicit prohibited phrases in SKILL.md body, always loaded on activation.

---

## Obsidian Integration

- **Wikilinks:** `[[rolename]]` in `## Decisions` and `## Dependencies` populates Obsidian graph view.
- **YAML frontmatter:** `role`, `owner`, `status`, `last-updated` — queryable by Dataview.
- **Git:** Vault should be git-tracked. COMPACT events = natural commit points.

> [!NOTE]
> Wikilinks and Obsidian features serve the human operator's navigation needs. Claude resolves `[[rolename]]` → `roles/{rolename}.md` for file access.

---

## Out of Scope (v2)

- Personas / behavioral lenses (separate skill: code-review-specialists)
- Post-mortem skill (structure supports it)
- Autonomous agent orchestration
- Multi-user conflict resolution
- Claude.ai chat interface

---

## Future: Agent Seed

Each `roles/*.md` file is structured to become an agent prompt:
- `## Scope` → role definition
- `## Assumptions` → priors
- `## Dependencies` → handoff protocol
- `## Lessons` → accumulated wisdom

Out of scope. The file structure accommodates it without modification.

---

*Spec version: 2.0 — Personas extracted, frontmatter spec-compliant, INIT variants, token-efficient, debloated*
