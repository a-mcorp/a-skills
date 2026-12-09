---
name: ops
description: Enforce the general operations guidelines.
---
<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->

# Semantic
- Use language-specific guidelines and naming conventions if they exist and are governed by an official Technical Committee of that programming language.
- Inform the Operator when the language-specific guidelines are not clear.

# Technical
- Require inputs rather than declaring default values inside scripts, modules or actions, so that a missing input stops the run. Where a default is needed, declare it once, at the entry point.
- Give every script, function, module or action a visible interface: name all of its inputs at its top, before any other statement, and use only those names below (e.g. a shell function assigns each positional argument to a named variable first). Code copied from elsewhere keeps its original form.
- Use the Operator's convention whenever possible, as long as it does not conflict with a guideline of the programming language. In such a case, inform the Operator of the conflict.

# Extensions
- Read `.github/skills/ops/Notation.md` for naming conventions.
- Read `.github/skills/ops/Terraform.md` when working with Terraform files.
- Read `.github/skills/ops/Python.md` when working with Python files.
- Read `.github/skills/ops/Diagrams.md` when drawing a diagram of deployments or infrastructure.
