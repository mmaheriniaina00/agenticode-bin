<div align="center">

<img src="agenticode.svg" width="96" alt="agenticode logo">

# agenticode

**The code editor built around your AI agent.**

The agent's terminal is the main screen. Everything else (files, git, tasks) is there to steer it and check its work.

[![Release](https://img.shields.io/github/v/release/mmaheriniaina00/agenticode-bin?include_prereleases&label=release&color=1a9fa5)](https://github.com/mmaheriniaina00/agenticode-bin/releases)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-1a9fa5)](#install)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-1a9fa5?logo=rust)](https://www.rust-lang.org/)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-1a9fa5)](LICENSE)

[Install](#install) · [Features](#features) · [Multi-repo](#multi-repo-workspaces)

</div>

---

## Why agenticode?

Most editors bolt an agent onto an IDE as a plugin. agenticode turns that around: **the agent comes first**, and the editor is there to drive it.

|  | Agent plugin in an IDE | Agent CLI alone | **agenticode** |
|---|:---:|:---:|:---:|
| Agent runs natively, no adapter layer | ✗ | ✓ | ✓ |
| See what the agent changed, file by file | ~ | ✗ | ✓ |
| One isolated worktree per task, in every repo | ✗ | ✗ | ✓ |
| Work across several repositories at once | ~ | ✗ | ✓ |
| Native, GPU-rendered, no Electron | ✗ | ✓ | ✓ |

## Features

### 🤖 The agent is the main screen
- **Claude Code** runs in a fast native terminal, with hooks and MCP wired in. **Antigravity** (`agy`) works too.
- Put the agent in the middle, or in a side column next to your code.
- The agent can act on the editor through MCP tools: create tasks, run project commands, turn modules on.
- No agent installed? The editor, git and tasks still work.

### 🌿 Tasks in their own worktrees
- Each task gets its **own git worktree and branch in every repository**, so parallel tasks never collide.
- Every agent turn that changes files becomes a commit, so you can always go back.
- Give each task its own instructions (with `@file` mentions); they are sent to the agent at every session.
- Each task keeps its own tabs, restored on relaunch.

### 🔀 Git across every repository
- The Git panel follows the current task and shows only the repositories that changed: *Staged* / *Changes*, commit and push.
- ✦ **AI commit**: the agent writes the commit message.
- **Git graph** over all repositories, with author, branch and path filters, file history and blame.
- Side-by-side diffs, and changed lines marked in the editor gutter.
- Branches: switch, merge, rebase, delete.

### ✏️ A fast editor, when you need one
- Tree-sitter highlighting, multi-cursor, find and replace, split panes.
- Fuzzy file search (`Ctrl K`) and one palette for commands (`>`), symbols (`@`) and project text (`#`).
- Rendered Markdown preview, with sortable tables.

### 🧩 Modules, per project
Turn on only what a project needs; everything is off by default.
- **Language servers**: Rust (rust-analyzer), TypeScript / JavaScript, downloaded for you.
- **Databases**: browse and query PostgreSQL from a side panel.
- **Commands ▶**: save your project's commands (`cargo test`, `pnpm dev`, …) and run them in one click.

### 🎨 Calm by design
- Catppuccin Mocha and Latte themes, a compact interface with nothing in the way.
- App-wide zoom, custom fonts and keyboard shortcuts, English and French.

## Install

> [!NOTE]
> agenticode is in **beta**. Expect bugs, and please [report them](https://github.com/mmaheriniaina00/agenticode-bin/issues).

You need [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (or Antigravity) on your `PATH` to use the agent.

### Linux (x86_64)

Download `agenticode-*-x86_64-linux.tar.xz` from [Releases](https://github.com/mmaheriniaina00/agenticode-bin/releases), then:

```sh
tar -xf agenticode-*-x86_64-linux.tar.xz
cd agenticode-*-x86_64-linux
scripts/install.sh   # installs into ~/.local: app menu entry + `agc` command
```

Open a folder with `agc .` (or `agc path/to/folder`). Arch users can install `agenticode-bin` from the AUR.

Needs glibc 2.35+ (Ubuntu 22.04+, Debian 12+, Fedora 36+, Arch) and a Vulkan GPU.

### Windows 10 / 11 (x86_64)

Download and run `agenticode-*-x86_64-windows-setup.exe` from [Releases](https://github.com/mmaheriniaina00/agenticode-bin/releases). It installs for your user only, with no admin rights needed.

<details>
<summary><b>Upgrade and uninstall</b></summary>

- **Upgrade**: install a newer release on top of the current one.
- **Uninstall on Linux**: right-click agenticode in the app menu → *Uninstall*, or run `agc uninstall` (keeps your settings) or `agc uninstall --purge` (also deletes settings, recent folders and logs).
- **Uninstall on Windows**: *Settings → Apps*.

</details>

## Multi-repo workspaces

Open a single repository and it just works. To group several repositories, add `.agenticode/workspace.toml` to any folder:

```toml
name = "shop"

[[repo]]
name = "api"
path = "../api"        # relative to the workspace
base = "main"          # base branch for tasks
setup = "cargo fetch"  # run when a task worktree is created

[[repo]]
name = "web"
path = "../web"
preset = "pnpm"        # presets: cargo, pnpm, npm, uv, poetry
```

## Source code

The source repository is private for now: this repository only hosts the release binaries. Bug reports and ideas are welcome in [Issues](https://github.com/mmaheriniaina00/agenticode-bin/issues).

## License

[GPL-3.0](LICENSE). The UI is built on [GPUI](https://www.gpui.rs/), from Zed (Apache-2.0).
