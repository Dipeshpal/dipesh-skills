# shipyard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Three agent skills for shipping software: **plan** the work, drive a real **browser**, and keep a **memory** the agent writes itself. They work in Claude Code, Codex and any agent that reads `SKILL.md`, in any project, language or framework.

Why I built it: [Shipyard: three agent skills that make coding agents ship](https://dipeshpal.in/blogs/shipyard-agent-skills-for-coding-agents).

## Skills

| Skill | What it does |
|---|---|
| [`shipyard-task-planner`](plugins/shipyard/skills/shipyard-task-planner/SKILL.md) | Takes a requirement to verified, documented code: understand, recall the repo, ask doubts, then **one plan, one approval**. It executes in parallel waves (subagents where available), updates docs with the code, verifies and hands over a manual test checklist. Never commits or pushes until asked. |
| [`shipyard-browser-control`](plugins/shipyard/skills/shipyard-browser-control/SKILL.md) | Drives a real browser with one CLI (`bc`) on Playwright, using a **copy** of your Chrome, Edge, Brave, Vivaldi, Opera, Chromium or Firefox profile, or a clean browser. It fills whole forms in one verified call and sees into shadow DOM and iframes. An optional decision model (local OpenJev-1.7B/4B, Kev-0.6B, or the hosted Jev API) can answer questions about the page or act on it, with confidence thresholds. It learns site recipes and past mistakes. Ideas from [PlayJev](https://github.com/filedcom/playjev). |
| [`shipyard-memories`](plugins/shipyard/skills/shipyard-memories/SKILL.md) | A memory the agent keeps and fixes by itself, in plain Markdown: durable facts in `MEMORY.md`, a notes file per subject, scripts for procedures it repeats, `problems/` for unfinished work. Found by search (`mem recall`), never loaded whole. Per project (`.shipyard-memories/`) or per user (`~/.shipyard-memories/`). Adapted from [mote](https://github.com/slavingia/mote) (MIT). |

### Recommended third-party skills

Optional, by other authors, listed in [`recommended-skills.txt`](recommended-skills.txt).

| Skill | Source | What it does |
|---|---|---|
| `karpathy-guidelines` | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Guidelines that cut common LLM coding mistakes. |
| `unslop` | [theclaymethod/unslop](https://github.com/theclaymethod/unslop) | Cleans up AI-sounding writing. |
| `unslop-ui` | [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Turns vibecoded, AI-looking UI into a designed interface. Upstream it is also named `unslop`, so the scripts install it as `unslop-ui` and change only the `name:` line of its `SKILL.md`. Snapshots and story videos need Playwright and FFmpeg. |
| `brag`, `brag-slim` | [latent-spaces/brag](https://github.com/latent-spaces/brag) | A short launch video of the project you just built. `brag` (≈16 MB) needs Node.js 22+, FFmpeg and `npx hyperframes`; `brag-slim` is one file and uses what the machine has. |
| `archify`, `archify-pr` | [tt-a1i/archify](https://github.com/tt-a1i/archify) (Apache-2.0) | Turns an idea, plan or codebase into an interactive diagram: architecture, workflow, sequence, ERD and more. `archify-pr` diagrams what a branch or pull request changes and needs `archify` beside it. ≈27 MB, needs Node.js; SVG export uses Chrome. |
| `ecc` (Claude Code plugin) | [affaan-m/ECC](https://github.com/affaan-m/ECC) | Agents, skills, hooks and rules for Claude Code. Other agents: use ECC's own installer. |

## Install

Pick one. Restart your agent session afterwards.

### 1. Claude Code plugin (gets updates)

```text
/plugin marketplace add Dipeshpal/shipyard
/plugin install shipyard@shipyard                 # the three shipyard skills
/plugin install andrej-karpathy-skills@shipyard   # recommended
/plugin install ecc@shipyard                      # recommended
/plugin install brag@shipyard                     # recommended (/brag + /brag-slim)
/plugin install unslop-ui@shipyard                # recommended
```

Update with `/plugin marketplace update shipyard`. `unslop`, `archify` and `archify-pr` have no plugin, so install them with the script. heydamir's plugin names its skill `unslop`; if the writing `unslop` is also installed, call the UI one by its plugin-prefixed command.

### 2. skills.sh

```bash
npx skills add Dipeshpal/shipyard                                # pick skills and agents
npx skills add Dipeshpal/shipyard --skill shipyard-task-planner  # one skill
```

skills.sh only installs skills stored in this repo. For the recommended ones, also tick **`shipyard-recommended`**, then ask your agent to *"install the shipyard recommended skills"*. It asks which ones you want and runs the script below for the agents and scope where shipyard went.

### 3. Script (Claude Code, Codex, any `SKILL.md` agent)

```bash
curl -fsSL https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.sh | bash   # macOS / Linux / WSL / Git Bash
```
```powershell
irm https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.ps1 | iex          # Windows PowerShell
```

Menus ask what to do (install, update, uninstall, list), which agents (`.claude`, `.codex`, `.agents` or a custom dir), which scope (user, project, or local and git-ignored) and which skills. Each install is recorded in `.shipyard.lock`, so **update** refreshes exactly what you installed, dependencies included.

<details>
<summary>Non-interactive flags</summary>

Append after `bash -s --` when piping from curl.

```bash
./install.sh --yes                         # everything, Claude Code user scope, no questions
./install.sh --agent claude,codex          # claude (default) | codex | agents, or all
./install.sh --project | --local           # project scope / local scope
./install.sh --dir ~/somewhere/skills      # any skills directory
./install.sh shipyard-task-planner         # only the named skill(s)
./install.sh --select                      # checkbox menu for skills only
./install.sh --no-recommended              # only this pack's own skills
./install.sh --only-recommended            # only the third-party ones
./install.sh --update [skill..]            # update everything, or the named skills
./install.sh --uninstall unslop            # remove one (--uninstall --yes removes all)
./install.sh --list                        # installed skills, agent dir, version
./install.sh --package [skill..]           # dist/<skill>.zip for Claude.ai / the Claude API
```

ECC is installed through the `claude` CLI when Claude Code is a target (asked first in interactive mode; skipped with `--no-recommended` or `--dir`).

PowerShell takes the same choices as parameters: `-Action install|update|uninstall|list -Agent claude|codex|agents -Scope user|project -Dir <path> -Skills a,b -NoRecommended -OnlyRecommended`. To pass them from the one-liner:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.ps1))) -Action install -OnlyRecommended
```

</details>

### Manual

Copy the folders under `plugins/shipyard/skills/` into `~/.claude/skills/` (or `<repo>/.claude/skills/`).

### Where each skill runs

| | Claude Code | Codex / other local agents | Claude.ai, desktop, API |
|---|---|---|---|
| `shipyard-task-planner` | ✅ uses subagents | ✅ runs sequentially | ✅ upload the zip from `--package` |
| `shipyard-browser-control` | ✅ | ✅ needs a shell | ❌ no local browser in the sandbox |
| `shipyard-memories` | ✅ | ✅ needs a shell (Python 3) | ⚠️ runs, but files are lost between chats |
| `karpathy-guidelines` | ✅ | ✅ | ✅ |
| `unslop` | ✅ | ✅ | likely ✅ (bundled Python, untested) |
| `unslop-ui` | ✅ | ✅ | ⚠️ guidance works; snapshots and videos need Node, Playwright, FFmpeg (untested) |
| `brag` / `brag-slim` | ✅ | ✅ needs a shell (Node, FFmpeg) | ❌ needs local video tools |
| `archify` / `archify-pr` | ✅ | ✅ needs Node.js | ⚠️ untested |
| `ecc` (plugin) | ✅ | ECC's own installer | ❌ |

## Use

### Planner

```text
/shipyard-task-planner add CSV export to the reports page
```

Or just describe the work: a feature, change request, refactor, pasted ticket or "plan this task". Say "just plan it" to stop after the plan. Small tasks get a shorter workflow; trivial ones skip it.

### Memory

Nothing to set up at install. Say "set up memory" in a project and the agent asks whether to keep it in the project (`.shipyard-memories/`, committed or git-ignored) or for you across projects (`~/.shipyard-memories/`), then offers a short pointer in `CLAUDE.md` / `AGENTS.md`. From then on it recalls before tasks and writes what it learns. The planner uses it too. Run it yourself with:

```bash
~/.claude/skills/shipyard-memories/scripts/mem where              # what memory exists here
~/.claude/skills/shipyard-memories/scripts/mem recall deploy staging
~/.claude/skills/shipyard-memories/scripts/mem problems           # unfinished work
```

### Browser

The script offers the one-time setup when it installs `shipyard-browser-control`. Otherwise run:

```bash
~/.claude/skills/shipyard-browser-control/scripts/bc setup      # or <project>/.claude/skills/...
```

Setup asks for a browser profile (or a standalone browser), an optional step model (Jev API key, OpenJev-1.7B ≈3.5 GB, OpenJev-4B ≈8.4 GB, Kev-0.6B ≈1.5 GB) and where lessons go. It installs Playwright (and PyTorch/OpenJev if chosen) into `~/.shipyard-browser-control/venv`. It needs `python3`; [`uv`](https://docs.astral.sh/uv/) is used when present (OpenJev needs Python 3.11+).

The browser is remembered **per project** (git root): asked once, then `bc start` opens it without asking. A work repo can use your work Chrome profile and a side project your personal Brave profile. Change it with `bc use N` (this project) or `bc use N --default` (new projects); `bc profiles` lists them.

## Make it yours

The skills defer to the repo: they read `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, rule files and CI config, and follow them over their own defaults. Put team commands, branch names and hard rules there instead of editing the skills.

## Upgrading from older versions

<details>
<summary>From the three separate plugins (before version 4)</summary>

The three skills used to be three Claude Code plugins. They are now one plugin, `shipyard`. Move over once:

```text
/plugin uninstall shipyard-task-planner@shipyard
/plugin uninstall shipyard-browser-control@shipyard
/plugin uninstall shipyard-memories@shipyard
/plugin marketplace update shipyard
/plugin install shipyard@shipyard
```

Skill names did not change. Script and `npx skills` installs are unaffected.

</details>

<details>
<summary>From <code>dipesh-skills</code> (renamed December 2026)</summary>

| Before | Now |
|---|---|
| `dipesh-task-planner-skill`, then `task-planner` | `shipyard-task-planner` |
| `dipesh-browser-control`, then `browser-control` | `shipyard-browser-control` |
| `dipesh-agent-memory`, then `agent-memory` | `shipyard-memories` |

GitHub redirects the old repo URL. The install scripts migrate older installs the next time they run (lock file, folders, recorded names), and `bc` and `mem` keep using state written under the old names. Claude Code plugin installs need a fresh start: `/plugin uninstall task-planner@shipyard` (and the other two, or `dipesh-task-planner-skill@dipesh-skills` for the oldest), then install the new names.

</details>

## Contributing

Issues and pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). `main` is protected: every change goes through a reviewed pull request.

## License

[MIT](LICENSE)

## Listed on

[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-task-planner)
[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-browser-control)
[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-memories)
