Deban Skill — Build Walkthrough
What Was Built
Three files that comprise the complete Deban skill:

File	Size	Purpose
SKILL.md
5,782 bytes (~1,450 tokens)	Core instructions: frontmatter, tone, 4 commands, rules
role-template.md
605 bytes	Template for role files (loaded only during INIT)
index-template.md
379 bytes	Template for _index.md (loaded only during INIT)
Token budget: SKILL.md body is ~1,450 tokens — well under the 5,000 token recommendation. Templates are loaded via progressive disclosure (only when referenced).

How to Install in Claude Code
You have two options depending on whether you want Deban available globally or per-project.

Option A: Global Install (available in all projects)
bash
# Copy the skill folder to your global Claude skills directory
cp -r g:\Dev\ClaudeSkills\deban ~/.claude/skills/deban
On Windows, that's:

powershell
Copy-Item -Recurse "g:\Dev\ClaudeSkills\deban" "$env:USERPROFILE\.claude\skills\deban"
IMPORTANT

Only copy the skill files, not the spec files. The directory Claude reads should contain:

~/.claude/skills/deban/
├── SKILL.md
└── assets/
    ├── role-template.md
    └── index-template.md
Do not include 
deban-spec.md
 or 
deban-spec-v2.md
 — those are design docs, not skill files.

Option B: Project-Level Install (available only in one project)
bash
# From your project root
mkdir -p .claude/skills
cp -r g:\Dev\ClaudeSkills\deban .claude/skills/deban
On Windows:

powershell
# Run from your project root
New-Item -ItemType Directory -Force ".claude\skills"
Copy-Item -Recurse "g:\Dev\ClaudeSkills\deban" ".claude\skills\deban"
NOTE

Same rule — only copy 
SKILL.md
 and assets/, not the spec files.

Testing
Once installed, open Claude Code and try:

Check skill is loaded: Ask Claude "what skills do you have?" — it should list deban with its description.
Test INIT: /deban init — should ask for project name, brief, and mode, then create .deban/ directory with role files.
Test SYNC: After some work, /deban sync — should identify touched roles and update only those files.
Test QUERY: "Why did we choose X?" — should search role files and synthesize an answer.
What's Next
Separate skill project: Code review specialists / personas (Steve, John, Bruce, etc.)
Optional: deban-postmortem skill that reads the full vault with the Coroner lens
Iterate: Run Deban on a real project, observe where Claude drifts from the procedures, tighten SKILL.md accordingly