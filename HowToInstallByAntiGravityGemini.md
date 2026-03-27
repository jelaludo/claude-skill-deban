File	Tokens	Role
SKILL.md	~1,450	Core instructions (loaded on activation)
assets/role-template.md	~150	Role schema (loaded only during INIT)
assets/index-template.md	~95	Index schema (loaded only during INIT)


The walkthrough has the full installation instructions, but the short version:

To install globally (all projects):
# Create clean skill dir with only skill files (not specs)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\deban\assets"
Copy-Item "g:\Dev\ClaudeSkills\deban\SKILL.md" "$env:USERPROFILE\.claude\skills\deban\"
Copy-Item "g:\Dev\ClaudeSkills\deban\assets\*" "$env:USERPROFILE\.claude\skills\deban\assets\"


To install per-project (from project root):
New-Item -ItemType Directory -Force ".claude\skills\deban\assets"
Copy-Item "g:\Dev\ClaudeSkills\deban\SKILL.md" ".claude\skills\deban\"
Copy-Item "g:\Dev\ClaudeSkills\deban\assets\*" ".claude\skills\deban\assets\"

Then open Claude Code and test with /deban init. It should ask for your project name, brief, and mode — then scaffold the .deban/ vault.
SKILL.md
role-template.md
index-template.md

