---
name: ops
description: Enforce the general operations guidelines.
---
<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->

# Semantic
- Follow the language's official guidelines first, as set by its technical committee or an equivalent body, then the Operator's conventions. Report conflicts and unclear guidelines to the Operator.

# Technical
- Fail fast on missing inputs instead of hiding defaults inside scripts, modules or actions. Declare a needed default once, at the entry point.
- Give every script, function, module or action a visible interface: name all of its inputs at its top, before any other statement, and use only those names below (e.g. a shell function assigns each positional argument to a named variable first). Code copied from elsewhere keeps its original form.
- Make every pipeline run identifiable: show its orchestrator, mode and deployment in its display name and, where the platform supports them, in tags. Default to a mode that changes nothing.

# Extensions
- Read `.github/skills/ops/Notation.md` for naming conventions.
- Read `.github/skills/ops/Terraform.md` when working with Terraform files.
- Read `.github/skills/ops/Python.md` when working with Python files.
- Read `.github/skills/ops/Diagrams.md` when drawing a diagram of deployments or infrastructure.
