<p align="center">
  <img width="112" height="112" alt="Oxide" src="https://raw.githubusercontent.com/getoxide/oxide/main/assets/icons/oxide-app-icon.svg" />
</p>

<h1 align="center">Oxide</h1>

<p align="center">
  <strong>A terminal app that knows your GitHub Projects.</strong><br />
  Open as many clean terminals as you like, anywhere, and run whatever you want in them; a terminal in a Project's folder joins that Project.
</p>

<p align="center">
  <img alt="Platforms: macOS (Apple Silicon), Windows and Linux (x64 and arm64)" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg" />
  <img alt="Built with Rust and GPUI" src="https://img.shields.io/badge/built%20with-Rust%20%2B%20GPUI-orange.svg" />
</p>

<p align="center">
  <a href="https://github.com/getoxide/oxide">Oxide</a> ·
  <a href="https://github.com/getoxide/oxide/releases">Releases</a> ·
  <a href="https://github.com/getoxide/oxide/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/getoxide/oxide/blob/main/SUPPORT.md">Support</a> ·
  <a href="https://github.com/getoxide/oxide/blob/main/LICENSE">MIT License</a>
</p>

---

## What we build

**[Oxide](https://github.com/getoxide/oxide)** is a free, open-source desktop terminal app that knows your GitHub Projects. Open as many clean terminals as you like and run whatever you want in them; when a terminal is in a Project's folder, it joins that Project with its GitHub Issues, pull requests and files at hand.

Oxide does not know about agents. A terminal is a plain shell that Oxide does not interpret, so if you want an agent you type `claude`, `codex` or anything else in it, like any other command — with no Oxide launch flags, prompts, statuses or permissions.

| Plain terminals, Project-aware | GitHub and Code at hand | Native and local by default |
| :-- | :-- | :-- |
| Terminals belong to the innermost known Project containing their folder and follow you as you `cd`. Command blocks group each command, its output and exit status, while keeping your shell session persistent. | Browse a Project's files, open them in the built-in Code workspace beside your terminal, and manage GitHub Issues and pull requests through `gh` without leaving the window. | Built in Rust with GPUI and `gpui-kit`. Local SQLite state, no telemetry and no server: your code stays on your machine and only talks to GitHub through your own `gh` login. |

## What's inside

- **Projects and plain terminals.** Run a server, an agent CLI and a test watcher side by side. Switching terminals keeps each one's scrollback, working directory and running process, and Session restore brings back your terminals, folders and open files across restarts.
- **GitHub Issues and pull requests.** List, read and create Issues, and list, read, create, review, merge or auto-merge pull requests through the [GitHub CLI](https://cli.github.com).
- **Files and Code workspace.** Browse a Project's folder from the sidebar and open files in a native GPUI editor beside the terminal, with tree-sitter syntax highlighting and on-demand language servers for Rust, TypeScript/JavaScript, Python and C/C++.
- **Terminal-first shortcuts.** Customizable keyboard shortcuts with strict terminal priority, so bare `Ctrl+<letter>` and standard terminal control keys pass straight through to the PTY when a terminal has focus.
- **Rust and GPUI.** A layered architecture (`oxide-platform`, `oxide-core`, `oxide-app`) with a GPU-accelerated `vt100` terminal grid, hardened process builders and OS-specific code isolated behind platform contracts.

## Get started

Download the installer for **macOS (Apple Silicon)**, **Windows (x64 and arm64)** or **Linux (x64 and arm64, as AppImage, `.deb` or `.rpm`)** from [Releases](https://github.com/getoxide/oxide/releases), use the signed APT/DNF repositories on Linux, or build from source.

`git` is required. The [GitHub CLI](https://cli.github.com) (`gh`) is optional and enables the Issues and pull request tools.

> [!NOTE]
> Oxide is pre-release software. Expect rough edges and breaking changes between versions.

## Built in the open

Contributions are welcome. Start with [CONTRIBUTING.md](https://github.com/getoxide/oxide/blob/main/CONTRIBUTING.md) for the trunk-based branch model, local checks and pull request conventions, and look for [`good first issue`](https://github.com/getoxide/oxide/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) or [`help wanted`](https://github.com/getoxide/oxide/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22).

Oxide is MIT-licensed. The [domain language](https://github.com/getoxide/oxide/blob/main/GLOSSARY.md) and every [architecture decision](https://github.com/getoxide/oxide/tree/main/docs/adr) are written down in the repository.

---

<p align="center">
  <sub>Claude Code, Codex and Antigravity are trademarks of their respective owners. Oxide is an independent project, not affiliated with or endorsed by Anthropic, OpenAI, Google or Oxide Computer Company.</sub>
</p>
