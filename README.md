<sup>This skills bundle has been generated using ['A-Skills'](https://github.com/a-mcorp/a-skills).</sup>

# A-Skills
**A-Skills** is a set of agent skills for GitHub Copilot and Claude Code, packaged with sandboxed container images and open to modular extensions.

It is a foundation to build on, not a ready-made collection: the skills set out general conventions, while the rules specific to a person, a team or a domain belong in an optional 'engram' - a drop-in module that each user, team or contributor keeps outside this repository.

It also doubles as an interface to the 'a-mcorp' repositories: load 'A-Skills', open one of them, and the assistant follows (almost) the same conventions as their Maintainer.

It is meant to elevate the user's own skills, or to study LLMs on real projects: the assistant enhances the user's knowledge, rather than replacing it. <sup>I do strongly emphasise the last part - it is a statistical model, not a magic box.</sup>

Its skills define how an assistant writes, names, comments and contributes, and its container images give that assistant a ready, sandboxed workspace.

## Metadata
<!-- - Author: {author-name}/{author-alias}. -->
- Name: 'A-Skills'.
- Purpose: A set of agent skills with sandboxed container images and their configuration, and a contribution interface for the 'a-mcorp' repositories.
- Format: Agent Skills framework / Docker Container.
- License:
  - This project's license: [GNU Affero General Public License v3.0](LICENSE), with additional terms (attribution, name) in [NOTICE](NOTICE); Copyright © 2026 Mateusz Adamczyk (M.A.)
  <!-- - Dependency-1: [{dependency-name}({license-1-name})] -->
  <!-- - Dependency-2: [{dependency-name}({license-2-name})] -->

## Features
<table>
<tr>
<th colspan="3">Features</th>
</tr>
<tr>
<td colspan="3">

- Bundled skills:
  - 'style': answer length, spelling and text formatting, comments, references, contributing, `CHANGELOG.md` and `CODEOWNERS` conventions.
  - 'ops': naming notation, Terraform and Python conventions.
  - 'security': secrets, workload isolation, vulnerability sweeps and pinned versions.
  - 'hardware': dimensions, bills of materials, 3D printing and photo conventions.
  - 'obsidian': Obsidian Markdown conventions.
- An optional 'engram': a drop-in assistant module that belongs to you, with your own granular directives and overrides, used as an extension of the bundled skills. It is kept in a repository of its own and mounted into the container, per [Dockerfiles/README.md](Dockerfiles/README.md#operator).
- Two container images: GitHub Copilot and Claude Code, each with Visual Studio Code, the desktop app and the CLI. These images will continuously receive dedicated image extensions, the first one being a **hardware** module.
- Hardened container: runs with `--cap-drop=ALL` and `no-new-privileges`, with only the selected folders mounted.
  - `--userns=keep-id` maps the container's 'agent' user to the host user, so root inside the container is not root on the host.
  - Only the chosen folders are mounted, and `/run/user/1000` is an in-memory `tmpfs` that disappears with the container.
  - `--security-opt label=disable` turns off SELinux labelling, because the default labels block the Wayland socket and `/dev/dri`, which the window needs. The isolation above still applies.
- Native Wayland window passthrough, without X11.
- Optional microphone passthrough via the host's PipeWire/PulseAudio socket, for voice input, per [Dockerfiles/README.md](Dockerfiles/README.md#microphone).
![voice commands](docs/askillsagent-podman-wayland-voice-dictation.png)
- Pre-configured Visual Studio Code settings, documented in [SETTINGS.md](Dockerfiles/SETTINGS.md).

</td>
</tr>
<tr>
<th>Podman, before logging in</th>
<th>Copilot, with the user's <code>settings.json</code></th>
<th>Claude Code, with the user's <code>settings.json</code></th>
</tr>
<tr>
<td align="center"><img src="docs/askillsagent-podman-wayland.png" alt="A-Skills Agent container with Wayland passthrough, right after provisioning" width="280"></td>
<td align="center"><img src="docs/askillsagent-podman-wayland-copilot.png" alt="A-Skills Copilot Agent container with Wayland passthrough and fully configured" width="280"></td>
<td align="center"><img src="docs/askillsagent-podman-wayland-claude.png" alt="A-Skills Claude Agent container with Wayland passthrough and fully configured" width="280"></td>
</tr>
</table>

## Setup
<table>
<tr>
<th>Dependencies</th>
<th>Usage</th>
</tr>
<tr>
<td valign="top">

  - None (Any OS, no isolation)
  - GNOME Boxes/VM (Linux, full isolation)
  - Podman/Container (Linux, full isolation)

> **Note:** The images are Linux containers only, on both Linux and Windows hosts. GUI passthrough is not possible in native Windows containers by design ([Windows-Containers #306](https://github.com/microsoft/Windows-Containers/issues/306)).

</td>
<td valign="top">

`AGENTS.md` tells the agent which skill to apply and when, while `CLAUDE.md` imports it for Claude Code. Each `SKILL.md` holds the general rules and points to its extension files, which the agent reads only when the task requires them.

To add a custom skill, create a new folder under `.github/skills/` with a `SKILL.md` file (with `name` and `description` in its frontmatter), then reference it in `AGENTS.md`.

The skills can be used in one of the following modes:
  - 'no isolation' (not recommended)
    - In this mode the skills in this repository can be used as-is and the agents roam free across the entire host operating system, performing the magic of `rm` or the like on random files :thumbsup:
    <sup>You do it at your own risk. If your fridge runs out and the electric car in the garage starts smoking, it is your problem</sup>
  - GNOME Boxes (not great)
    - In this mode the skills in this repository can be used inside a VM. GNOME Boxes offers the majority of Linux distributions in a drop-down list. The Operator can select which files on the host are shared with the guest OS. This is **not** a very performant setup, as there are significant lag and I/O issues when operating inside the guest OS's VSC and CLIs. Mostly a 'click-ops' type of setup.
    - The setup of the VM is on the Operator. This repository does not cover it.
    - This option supports simple host-mirrored configuration of the IDE and support software, along with compatibility with immutable distributions and Flatpaks.
  - Podman (recommended, works as designed)
    - In this mode the skills in this repository can be used inside a container. Podman may build one of the included `.dockerfile` images:
      - GitHub Copilot: Visual Studio Code with the GitHub Copilot extension, the GitHub Copilot App and the GitHub Copilot CLI.
      - Claude Code: Visual Studio Code with the Claude Code extension, the Claude Desktop App and the Claude Code CLI.
    - This is most likely the ideal solution, as folders can be mounted directly to the container, while leveraging the native Wayland display server. The concept offers supreme convenience at low risk.
    - This mode supports multiple entrypoints:
      - GitHub Copilot: `copilot-vsc`, `copilot-app`, `copilot-cli`, `browser`, `terminal`.
      - Claude Code: `claude-vsc`, `claude-app`, `claude-cli`, `browser`, `terminal`.

</td>
</tr>
</table>

### Installation
- clone the repository <sub>duh</sub>
- (optionally) rename the folder to `.github` or `.claude` or `.agents`, depending on the harness, per
[documentation](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) by GitHub.
  - e.g. Claude Code only loads skills natively from the `.claude/skills` directory. They still work just fine through the `AGENTS.md` instructions.
- (optionally) adjust Visual Studio Code settings per the `settings.json` snippet (pre-loaded automatically for the container-sandboxed agent).
  - **these settings are overwritten by the user-specific `settings.json` file synchronised from the logged-in user!**
#### Linux-only
- (optionally) install GNOME Boxes (e.g. Flathub)
- (optionally) install Podman Desktop (e.g. Flathub)
  - check whether the Podman socket is running
    - `systemctl --user enable podman.socket`
    - `systemctl --user start podman.socket`
    - `systemctl status --user podman.socket`
      - if the socket is dead, see [Troubleshooting](#troubleshooting).
  - build the image using Podman with `Dockerfiles/` as the context directory.
    ```bash
    # Replace 'Copilot' with 'Claude' for the Claude Code image
    podman build -f Dockerfiles/Copilot/askillsAgent.dockerfile \
      -t docker.io/library/askillsagent Dockerfiles/
    ```
  - run the image using the `podman run` command from [Dockerfiles/README.md](Dockerfiles/README.md#podman).
    - **the first start takes a while**: Visual Studio Code opens only after the entrypoint has installed the image's extensions (about 20 in the base images), one at a time, with the progress shown in the terminal running `podman run`. Later starts are quick, as the extensions stay in the `askillsagent-home` volume and only changes to the list are synced.
    - the optional image layers (hardware, LaTeX) take noticeably longer to build than the base image, as they download extra tools and their dependencies, and the resulting images are considerably larger. Their first start also installs their own extensions. A start that seems stuck is usually still working - wait for it to finish.
  - share files with the agent by placing them in the host's `$HOME/askillsagent` directory, which is mounted as `/workspaces/main-workspace` inside the container.

### Repository structure
```
.
├── .github
│   ├── skills
│   │   ├── engrams            # Optional drop-in module, mounted (not part of the repository)
│   │   ├── hardware           # Dimensions, bills of materials, 3D printing, photos
│   │   ├── obsidian           # Obsidian Markdown conventions
│   │   ├── ops                # Naming notation, Terraform, Python
│   │   ├── security           # Secrets, workload isolation, vulnerabilities
│   │   └── style              # General styling and contributing rules
│   ├── CHANGELOG_TEMPLATE     # Template for CHANGELOG.md
│   ├── CODEOWNERS_TEMPLATE    # Template for CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE  # Templates for pull requests
│   └── pull_request_template.md # Default pull request template
├── Dockerfiles
│   ├── Claude                 # Claude Code image, its hardware image and entrypoint
│   ├── Copilot                # GitHub Copilot image and entrypoint
│   ├── PROMPTS.md             # Prompts for maintaining the settings files
│   ├── SETTINGS.md            # Visual Studio Code settings reference
│   ├── vsc-claude.json        # Pre-loaded Claude Code settings
│   └── vsc-settings.json      # Pre-loaded Visual Studio Code settings
├── docs                       # Documentation assets (screenshots)
├── AGENTS.md                  # Skill workflow for all agents
├── CLAUDE.md                  # Imports AGENTS.md for Claude Code
├── LICENSE                    # AGPL-3.0
├── NOTICE                     # Copyright and the additional terms (attribution, name)
└── TO-DO.md                   # Planned work, as user stories
```

## Troubleshooting
### Podman socket
<details>
<summary>socket unresponsive</summary>

- the command starts Podman Desktop (Flatpak) in CLI mode with an `ls` command to read the socket; the `spawn` command creates a test Podman process.
- ```bash
  flatpak run --command=sh io.podman_desktop.PodmanDesktop -c \
    'ls -l $XDG_RUNTIME_DIR/podman/; flatpak-spawn --host podman --version'
  ```
- test if there are any stale connections using `podman system connection list`
- if nothing seems wrong, then congrats. Perhaps, like me, you managed to spawn so many processes on the OS that the system has random issues. I occasionally experience this in GitKraken's ["file watching failed to start for this repository"](https://help.gitkraken.com/gitkraken-desktop/common-issues/#file-watching-failed-to-start) error, but also in GNOME System Monitor's "Unable to find default local file monitor type".
- close some VSC instances or browser windows, or restart the host. Essentially increase `fs.inotify.max_user_watches` and `fs.inotify.max_user_instances`, per my [article](https://blog.amatthew.eu/diagnosing-podman-desktop).

</details>
