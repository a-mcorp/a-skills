---
name: security
description: Enforce the security guidelines for secrets, confidential data, access and vulnerabilities.
---
<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->

# Semantic
- Never print a full secret. Report each finding with its file and line, and mask its value, showing at most its first and last 4 characters, and none for values shorter than 16 characters.
- Treat a secret that has been committed or pushed as leaked: removing it from the codebase is not enough, as it must be rotated. Inform the Operator immediately.

# Technical
- Before completing any change to a codebase, check every addition in the work context for secrets and potentially secret values: the branch's changes against the branch it merges into, and the staged, unstaged and untracked files.
- Treat as secrets: passwords, API keys, tokens (e.g. access tokens, signed URLs, JWTs), client secrets, connection strings, storage keys, private keys, certificates, and URLs with embedded credentials or tokens.
- Treat as potentially secret: account, tenant and principal IDs, the IP ranges of outside networks (e.g. VPNs, external proxies), internal host names, personal email addresses and long random-looking strings. Flag them for review instead of removing them, and add a note to those already present in the target branch, as they are likely there for a reason.
- Notify the Operator of hardcoded Operator-specific variables, paths or confidential data found in the files.
- Never add secrets to the codebase. Pass them through the platform's secret store (e.g. CI/CD secrets or variable groups, a key vault), mark them as secret there, and mark the variables and outputs that carry them as sensitive. Pass them to workloads as secrets referenced by name, never as plain environment values, which anyone with read access to the workload's configuration can see.
- Never pass credentials to an image build through build arguments or environment variables, as both remain readable in the image's configuration and history. Pass them to the container at run time.
- Prefer identity-based authentication over keys and passwords wherever a resource supports it.
- Never give a workload exposed to the internet an identity or a credential shared with other workloads, as a vulnerability in its image or application would expose everything they can reach. Give it credentials of its own, each limited to the access it needs and none reaching confidential resources, or none at all.
- Treat a workload as exposed whenever requests from the internet reach it, also through a proxy that only forwards them. Only a gateway that authenticates or filters the callers keeps it private.

# Extensions
- Read `.github/skills/security/Vulnerabilities.md` when asked for a security sweep, when pinning versions of images, tools or pipeline components, and when choosing base images.
