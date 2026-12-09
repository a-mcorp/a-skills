# AGENTS.md

## Repository structure
```
.
├── .github/skills                 # Custom skills for GitHub Copilot and Claude Code
```

## Workflow
- Apply the `style` skill from `.github/skills/style` to every user interaction and agentic task.
- Apply the 'engram' from `.github/skills/engrams` to every user interaction, but only when the `A_SKILLS_OPERATOR` environment variable is set. An 'engram' is an optional drop-in assistant module owned by the Operator, holding their own granular directives and overrides that extend these skills; its overrides take precedence over them. Read the variable once at the start of the session (e.g. `echo "$A_SKILLS_OPERATOR"`), and load only the module whose file or folder name matches its value (case-insensitive, ignoring hyphens and spaces); for a folder, load its `core.md`, and its extensions as the core lists them. When the variable is unset or no module matches, load none.
- Apply the `ops` skill from `.github/skills/ops` to every user interaction involving programming, architecture design and DevOps, SecOps and CloudOps tools.
- Apply the `security` skill from `.github/skills/security` to every change to a codebase, and to every user interaction involving secrets, confidential data, access, vulnerabilities and pinned versions of images and tools.
- Apply the `hardware` skill from `.github/skills/hardware` to every user interaction involving devices, CAD, 3D printing, electronics, measurements and bills of materials.
- Apply the `obsidian` skill from `.github/skills/obsidian` to every user interaction involving the Obsidian editor and its Markdown files.