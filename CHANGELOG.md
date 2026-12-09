# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Template
## [{version}] - {YYYY-MM-DD}

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security
-->

## [3.0.0] - 2026-12-10
### Added
- `security` skill with a `Vulnerabilities` extension: a secret check before every change, masked findings, leaked secrets rotated, no credentials in images, exposed workloads kept off shared identities; security sweeps reported outside the repository, versions and image digests pinned with references, slim base images and the order of fixes.
- `ops` skill with a `Diagrams` extension: infrastructure diagrams drawn from the code by one fixed routine, so that the same code gives the same diagram - one diagram per repository, deployments in the order the pipelines run them, the configuration their default values produce, tables for what a diagram cannot show, and a portable Mermaid subset with stable node IDs.
- `Dockerfiles/Claude/latex.dockerfile`: an optional LaTeX image with Tectonic, `latexindent` and LaTeX Workshop, set up to build with Tectonic; layers stack through `BASE_IMAGE`.
- `Dockerfiles`: layered Visual Studio Code settings - each optional image merges its own `vsc-settings-<layer>.json` (`hardware`, `latex`) into the base `vsc-settings.json` at build time.
- `Dockerfiles/vsc-settings.json`: general editor, formatting, Git, spelling and language settings.
- `Dockerfiles/vsc-extensions.txt`: the extensions those settings configure - Ruff, Python, spelling with a Polish dictionary, GitLens, YAML, Markdown and others; the hardware layer adds the OpenSCAD extension.
- `style` skill, `Contributing`: two branching strategies - trunk-based (squashed Pull Requests into `trunk`) and Gitflow (squashed into `develop`, merged into `main`) - with trunk-based as the default.
- `style` skill, `Contributing`: release trains - one Pull Request and one `CHANGELOG.md` per repository, a shared version and tag when released together (set by the highest level of change among them), the other repositories named in each Summary, and merges in the order of their dependencies.
- `ops` skill: inputs are required rather than given defaults inside scripts, modules or actions; a needed default is declared once, at the entry point.
- `ops` skill: every script, function, module or action names all its inputs at its top and uses only those names, so its interface is visible; copied code keeps its form.
- `ops` skill, `Notation`: the naming scheme also applies to files and generated artefacts - named from the component to the part and its kind, and identical to the identifier that produces them.
- `style` skill, `Comment`: the review of "Auto-generated:" comments - a numbered list with each comment's file, line and code, given in the reply in batches of about 30 under bold headings, each item with Markdown links to its locations, the comment in italics and the code it explains, identical comments merged into one item with every location, the prefix removed only from the comments the Operator approves by number, an approved item covering all its copies; until then a prefixed comment may still be corrected. Section headers and reference comments (a link to the source of a version, tag or digest, or the file a pinned hash belongs to) take no prefix.
- `style` skill, `Comment`: no comments on the obvious, such as a function's inputs; a file's mechanism is explained once, at its top.
- `style` skill, `Comment`: `Origin` and `Verified` fields in the attribution header for copied or adapted code - its exact source, and when and against what it was verified - without the prefix.
- `hardware` skill, `Printing`: the material and the clearance-hole series asked for before designing a part; clearance holes sized exactly from ISO 273 in the chosen series, pilot holes from one thread engagement parameter, pilot holes rounded to the printer's accuracy, and a constant hole offset, zero by default, added to every round hole after all other calculations.
- `hardware` skill, `Printing`: nut pockets sized from the nut standard (ISO 4032) and a hole class from ISO 286, coarse (H14) by default, drawn at the class's upper limit rounded down to the printer's accuracy.
- `hardware` skill, `Printing`: printed parts treated as accurate to 0.1 mm at best, with no clearance, offset or correction designed finer than that.
- `hardware` skill, `Printing`: large round openings keep their shape with a small peak, openings are cut perpendicular to the wall, and components under a printed part get a margin for print tolerance.
- `hardware` skill: previews rendered in the orientation the Operator sees the part from; `Printing`: ergonomics prioritised where possible.
- `hardware` skill, `Dimensions`: a warning to measure fragile parts without calipers where possible, and readings checked against each other before use.
- `DESIGN.md`: the reasons behind the image layers, the layered settings, and the agent having no GitHub access and leaving commits and pushes to the Operator.
- `Dockerfiles/Claude/hardware.dockerfile`: NumPy and trimesh for measuring, repairing and packing meshes.
- `Dockerfiles`: `ps`, `file` and `jq` in both base images.
- `Dockerfiles/README.md`: `--tz=local` in the `podman run` command, so the container follows the host's time zone; a zone name sets another one.

### Changed
- The 'engram' redefined as an optional drop-in assistant module owned by the Operator, with their own granular directives and overrides that extend the skills, in `AGENTS.md`, `README.md` and `Dockerfiles/README.md`.
- `.github/skills/engrams`: no longer a git submodule; an engram is kept in a repository of its own and mounted into the folder by the `podman run` command, and git ignores the folder.
- `style` skill: the `Security` extension moved into the new `security` skill.
- `Dockerfiles`: the Visual Studio Code settings are kept in `/etc/askillsagent` and applied by the entrypoint on every start, since the home volume hid the image's copy; changes made in the settings UI last until the next start.
- `Dockerfiles`: the Visual Studio Code extensions are listed in `vsc-extensions.txt` (shared), `vsc-extensions-claude.txt` and per-layer files (`hardware`, `latex`), instead of being installed at build time, and the entrypoint syncs the home volume with the combined list on every start - extensions not on the list are removed, missing ones installed.
- All skills: the Semantic and Technical sections are kept only in each `SKILL.md`; extensions hold one list of rules under their title, and the longer ones (`Changelog`, `Contributing`, `Diagrams`) are grouped into topical sections. No rule is changed.
- Directives worded more neutrally, in impersonal commands, without changing their meaning, and examples drawn from specific projects removed (`AGENTS.md`, `hardware`, `security`, `ops`, `Terraform`, `Changelog`, `Planning`, `Printing`, `Obsidian`, `Notation`); `README.md` describes 'A-Skills' as a set of agent skills with sandboxed container images and modular extensions, and as a foundation to build on rather than a ready-made collection.
- `style` skill: the working-directory rule rewritten as a focus rule - context comes from the current project, and from elsewhere only where the Operator asks for it or allows it, or the project's structure points to it; the 'a-skills' repository is consulted whenever a directive is in question.
- `style` skill, `Contributing`: a release Pull Request into the trunk (`main`, `trunk`) follows the repository's own title pattern - "<version> - <description>" or "Release <version>" - read from its earlier releases; a Pull Request into `develop` is not a release and carries no "Release" and no version.
- `style` skill, `Contributing`: the Pull Request template rule split into the template, the release title, the release story line and `develop`; saved documentation pages count as third-party documents, never committed, and the same rules in `hardware/Dimensions.md` (datasheets) and `hardware/BOM.md` (generated files) are dropped as duplicates.
- `style` skill, `Changelog`: one rule for the long-lived branches (`trunk`, `develop`, `main`) instead of two lists of branch names; the entries are prepared on the feature branch, with the changes they describe.
- `ops` skill, `Notation`: rewritten as short imperative rules, with the repeated priority of language guidelines stated once; the deployment prefix applies to all infrastructure, pipeline and security tooling code.
- `style` skill, `Cloud`: the abbreviations list marked as Azure-only, with other providers' official lists used where they exist.
- `obsidian` skill: the special templates in `Templates` gathered into one rule, Obsidian terms written in single quotes, spelling and emphasis left to the 'style' skill, and the block-link rules shortened to one.
- `obsidian` skill: `Bases` are no longer forbidden.
- `style` skill, `Comment`: section headers that group a file's blocks count as structure, not as comments, and are allowed in `outputs.tf`, `versions.tf` and `variables.tf` too.
- `style` skill: the Terraform comment exception moved from `Comment` to `ops/Terraform.md`, and the Obsidian reference rules from `Reference` to `obsidian/Obsidian.md`.
- `ops` skill: the Python naming rule moved into the `Python` extension.
- `style` skill, `Planning`: a plan is written in Markdown, its structure left to the Operator.
- `hardware` skill, `Printing`: the support-free overhang and opening rules merged into two.
- All skills: extension titles in title case, as the `style` skill requires for headings.

### Fixed
- `Dockerfiles`: both images turn off Firefox's Wayland window-session restore by default, which crashed Firefox at startup and when clearing history.
- `Dockerfiles`: both images install a serif font (Noto Serif), so Firefox no longer falls back to a symbol font and shows Latin text as Greek letters.
- `Dockerfiles`: both images install `dbus-daemon` and start a D-Bus session in the entrypoint, so Firefox opens each new link as a tab in its running window instead of waiting for it to close.

## [2.0.1] - 2026-11-22
### Fixed
- `CHANGELOG.md`: the 2.0.0 entry condensed, as in its Pull Request.

## [2.0.0] - 2026-11-22
### Added
- `hardware` skill with `Dimensions`, `BOM`, `Printing` and `Photos` extensions: design notes in `DESIGN.md`, four CAD roles, measured dimensions, generated bills of materials and support-free printing.
- `style` skill, `Contributing` extension: branches, squashed Pull Requests into `trunk` and `main`, filled-in Pull Request templates, no personal data in code, licences, dependencies, generated files and lean templates.
- `Dockerfiles/Claude/hardware.dockerfile`: an optional hardware image with OpenSCAD (Manifold backend), F3D, `admesh` and PDF tools.
- Optional support for your own custom assistant (the 'engram'), loaded from `.github/skills/engrams` when `A_SKILLS_OPERATOR` is set.

### Changed
- Licence changed to AGPL-3.0-or-later, with attribution and name terms in `NOTICE`; the previous `LICENSE.md` held the LGPL-3.0 text, contradicting the GPL-3.0 in `README.md`.
- `style` skill, `Changelog`: versions chosen by their effect on users, every merge into the trunk is a release, tags are checked before versioning, and projects created from a template start their own changelog.
- `style` skill, `Comment`: attribution headers in source code and configuration; skill files carry a one-line origin comment.
- `style` skill: British spelling, typography and plain wording; directives written as neutral, general rules.
- `ops` skill, `Notation`: words in full, plural collections, entry points named after what the script does.
- `style` skill, `Cloud` and `Planning`: Cloud resource types capitalised; `TO-DO.md` limited to work on the project.
- `obsidian` skill: tables allowed where they give a clearer view.
- `README.md`: 'A-Skills' described as an agent system for the 'a-mcorp' repositories, in the layout of the templates, with screenshots in `docs/`; links point to 'a-mcorp'.
- `Dockerfiles`: attribution headers, and reviewed comments without the "Auto-generated:" prefix.
- Pull Request templates: a checkbox for changes written with the help of an assistant.

## [1.0.0] - 2026-11-12
### Added
- `style` skill with `Cloud`, `Comment`, `Reference`, `Codeowners`, `Changelog`, `Planning` and `Security` extensions.
- `ops` skill with `Notation`, `Terraform` and `Python` extensions.
- `obsidian` skill with the `Obsidian` extension.
- `AGENTS.md`, applying the `style` skill to every agent task and the `ops` and `obsidian` skills to matching tasks, and `CLAUDE.md` importing it.
- `.github/CODEOWNERS`, with `CODEOWNERS_TEMPLATE`, `CHANGELOG_TEMPLATE` and `PULL_REQUEST_TEMPLATE` directories.
- Default `.github/pull_request_template.md` with "Summary", "Changelog", "Examples", "Testing" and "Comments" sections.
- Fedora-based `askillsAgent.dockerfile` image under `Dockerfiles/Copilot`, with Visual Studio Code, GitHub Copilot App, GitHub Copilot CLI and `git`.
- Fedora-based `askillsAgent.dockerfile` image under `Dockerfiles/Claude`, with Visual Studio Code, the Claude Code extension, Claude Desktop App and Claude Code CLI.
- Downloaded installers and cached `.vsix` packages are removed in the same image layer, to keep both images small.
- Firefox as the default browser, with a `vscode://` URL handler and dark mode in the container.
- Optional microphone passthrough for both images through the host's PipeWire/PulseAudio socket, with `alsa-plugins-pulseaudio`, `pulseaudio-libs` and `sox` installed and the default ALSA device routed to that socket in `/etc/asound.conf`, documented in `Dockerfiles/README.md`.
- `entrypoint.sh` for each image, with `copilot-vsc`/`claude-vsc` (default), `copilot-app`/`claude-app`, `copilot-cli`/`claude-cli`, `browser` and `terminal` sub-commands.
- `Dockerfiles/vsc-settings.json` shared by both images, with Copilot settings listed before Claude Code settings.
- `Dockerfiles/vsc-claude.json` with Claude Code settings for the Claude image, enabling voice dictation in tap mode by default.
- `Dockerfiles/SETTINGS.md` with Claude Code and GitHub Copilot extension settings as tables, with ToC and references.
- `Dockerfiles/README.md` with the Podman run command and per-image commands, and `Dockerfiles/PROMPTS.md`.
- `README.md` note that the images are Linux containers only, since native Windows containers do not support GUI passthrough by design.
- `README.md` with metadata, features, setup, usage, repository structure, Podman socket troubleshooting and example screenshots of both images.
- `TO-DO.md` with the planned SELinux confinement of the container.
- `.gitignore` excluding `Dockerfiles/PERSONAL.md`.
- `CHANGELOG.md`.

### Security
- Containers run with `--cap-drop=ALL`, `no-new-privileges` and `--userns=keep-id`, with only the selected folders mounted and `/run/user/1000` as an in-memory `tmpfs`.
- `openssl3-libs` is installed in both images, so Visual Studio Code can verify extension signatures on Fedora 45+.
- The optional PulseAudio socket mount gives the container access to all host audio devices, hence it is left out of the default `podman run` command.
- Known issue: SELinux labelling is disabled with `--security-opt label=disable`, because the default labels block the Wayland socket and `/dev/dri`. Confinement is planned in `TO-DO.md`.
