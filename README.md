# shipyard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Three agent skills for software delivery: plan the work, drive a real browser, and keep a memory the agent writes itself. They run in Claude Code, Codex and any agent that reads `SKILL.md`, and are not tied to any project, language or framework.

Why I built it and how the three skills fit together: [Shipyard: three agent skills that make coding agents ship](https://dipeshpal.in/blogs/shipyard-agent-skills-for-coding-agents).

| Skill | What it does |
|---|---|
| [`shipyard-task-planner`](plugins/shipyard/skills/shipyard-task-planner/SKILL.md) | Plan-first workflow for any non-trivial coding task. Takes a requirement from idea to verified, documented code: understand → recall the repo → ask doubts → **one plan, one approval** → docs alongside code → execute in parallel waves (subagents where available) → full verification → hand over with a manual test checklist. Never commits/pushes until asked; never destroys data. |
| [`shipyard-browser-control`](plugins/shipyard/skills/shipyard-browser-control/SKILL.md) | Lets the agent drive a real browser through one CLI (`bc`): finds every installed browser and profile (Chrome, Edge, Brave, Vivaldi, Opera, Chromium, Firefox), uses a **copy** of the profile you pick or a standalone browser, runs on Playwright and sees into shadow DOM and iframes. It fills whole forms in one verified call, and can use a decision model (local **OpenJev-1.7B/4B**, local **Kev-0.6B browser-use**, or the hosted **Jev API**) to `ask` yes/choose/rate questions about the page or `act` (pick, execute, verify), with confidence thresholds and no silent guessing (ideas from [PlayJev](https://github.com/filedcom/playjev)). It learns site recipes and past mistakes into project-level or user-level memory linked from `CLAUDE.md` / `AGENTS.md`. |
| [`shipyard-memories`](plugins/shipyard/skills/shipyard-memories/SKILL.md) | A memory the agent keeps and improves by itself across sessions, in plain Markdown: durable facts at the top of `MEMORY.md`, one thick notes file per subject, scripts for procedures it repeats, and `problems/` for unfinished work. Found by search (`mem recall`), never loaded whole, so the cost follows what is recalled, not what is known. Project memory (`.shipyard-memories/`, can be committed for the team) and user memory (`~/.shipyard-memories/`). It looks back after long tasks and fixes wrong notes in place. Ideas and the search adapted from [mote](https://github.com/slavingia/mote) (MIT). |

### Recommended third-party skills

Installed by `install.sh` alongside the pack (skip with `--no-recommended`). Listed in [`recommended-skills.txt`](recommended-skills.txt) — add a line there to recommend more.

| Skill | Source |
|---|---|
| `karpathy-guidelines` | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) |
| `unslop` | [theclaymethod/unslop](https://github.com/theclaymethod/unslop) — cleans up AI-sounding writing. |
| `unslop-ui` | [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — turns vibecoded, AI-looking UI (dashboards, apps, landing pages) into a designed interface. Upstream it is also called `unslop`, so the scripts install it as `unslop-ui` and change only the `name:` line of its `SKILL.md` to match; everything else, the author credit included, is kept as published. Live-site snapshots and story videos need Playwright (and FFmpeg for video) in the project where you run it. |
| `brag`, `brag-slim` | [latent-spaces/brag](https://github.com/latent-spaces/brag) — turn the project you just built into a short launch video. `brag` (≈16 MB, bundled music) renders with [Hyperframes](https://github.com/heygen-com/hyperframes) and needs Node.js 22+, FFmpeg on `PATH` and `npx hyperframes`; `brag-slim` is one file and uses whatever tools the machine already has. |
| `ecc` (Claude Code plugin: agents, skills, hooks, rules) | [affaan-m/ECC](https://github.com/affaan-m/ECC) — the scripts install it with `claude plugin install ecc@ecc` when Claude Code is a target (asked first in interactive mode; skipped with `--no-recommended` or `--dir`). Other agents: use ECC's own installer. |

## Install

### Claude Code plugin (recommended — gets updates)

```text
/plugin marketplace add Dipeshpal/shipyard
/plugin install shipyard@shipyard                 # all three skills in one install
/plugin install andrej-karpathy-skills@shipyard   # recommended
/plugin install ecc@shipyard                      # recommended (ECC harness)
/plugin install brag@shipyard                     # recommended (/brag + /brag-slim)
/plugin install unslop-ui@shipyard                # recommended (UI unslop)
```

`shipyard` is one plugin carrying all three skills: `shipyard-task-planner`, `shipyard-browser-control` and `shipyard-memories`. One install brings the whole set.

`unslop` (writing) ships no Claude plugin manifest, so get it with the script below. The `unslop-ui` plugin is heydamir's own plugin, whose skill is named `unslop`: if the writing `unslop` is also installed as a skill, run the UI one by its plugin-prefixed command (the `/` autocomplete lists it), because heydamir notes that a skill in `~/.claude/skills/unslop` takes the plain `/unslop`. The script install avoids this by naming it `unslop-ui`.

### skills.sh (`npx skills`)

```bash
npx skills add Dipeshpal/shipyard                                   # pick skills and agents interactively
npx skills add Dipeshpal/shipyard --skill shipyard-task-planner     # one skill
```

Installs this pack's own skills only; use the script below for the recommended third-party ones and the ECC plugin.

### Script (Claude Code, Codex, any agent that reads `SKILL.md` folders)

```bash
curl -fsSL https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.sh | bash          # macOS / Linux / WSL / Git Bash
```
```powershell
irm https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.ps1 | iex                 # Windows PowerShell
```

Arrow-key menus walk you through it:

1. **What to do**: install, update installed skills, uninstall, show installed.
2. **Which agents** (tick one or more): Claude Code (`.claude/skills`), Codex (`.codex/skills`), any agent using the open Agent Skills layout (`.agents/skills`), or a custom dir.
3. **Where**: user scope (`~/.<agent>/skills`), project scope (`./.<agent>/skills`, commit it for the team) or local scope (same, kept out of git).
4. **Which skills**: a checkbox list of this pack plus the recommended skills (Space toggles, `a` all/none).

Every install is recorded in `.shipyard.lock` inside the skills dir (skill, source repo, commit). **Update** refreshes exactly what you installed, in every scope, and prints `old -> new` per skill. Skills with their own dependencies (`shipyard-browser-control`) also get those upgraded, using the choices made at setup.

Non-interactive flags (append after `bash -s --` when piping from curl):

```bash
./install.sh --yes                         # everything, Claude Code user scope, no questions
./install.sh --agent claude,codex          # one or more of claude (default) | codex | agents, or all
./install.sh --project | --local           # project scope / local scope (any agent)
./install.sh --dir ~/somewhere/skills      # any skills directory
./install.sh shipyard-task-planner         # only the named skill(s)
./install.sh --select                      # checkbox menu for skills only
./install.sh --no-recommended              # only this pack's own skills
./install.sh --only-recommended            # only the third-party ones
./install.sh --update [skill..]            # update everything (or the named skills) installed by the script
./install.sh --uninstall unslop            # remove one (--uninstall --yes removes all)
./install.sh --list                        # installed skills, agent dir, version
./install.sh --package [skill..]           # dist/<skill>.zip to upload to Claude.ai / the Claude API
```

PowerShell takes the same choices as parameters: `-Action install|update|uninstall|list -Agent claude|codex|agents -Scope user|project -Dir <path> -Skills a,b -NoRecommended -OnlyRecommended`.

### Where each skill runs

| | Claude Code | Codex / other local agents | Claude.ai, Claude desktop, Claude API |
|---|---|---|---|
| `shipyard-task-planner` | ✅ (uses subagents) | ✅ (sequential fallback) | ✅ upload the zip from `--package` |
| `shipyard-browser-control` | ✅ | ✅ needs a shell on the machine | ❌ the sandbox has no local browser, profiles or display |
| `shipyard-memories` | ✅ | ✅ needs a shell (Python 3) | ⚠️ runs, but the sandbox forgets the files between chats |
| `karpathy-guidelines` | ✅ | ✅ | ✅ |
| `unslop` | ✅ | ✅ | likely ✅: it bundles Python scripts, which the sandbox can run (untested) |
| `unslop-ui` | ✅ | ✅ | ⚠️ the guidance works; live-site snapshots and story videos need Node, Playwright and FFmpeg (untested) |
| `brag` / `brag-slim` | ✅ | ✅ needs a shell (Node, FFmpeg) | ❌ needs local video tooling |
| `ecc` (plugin) | ✅ | ECC's own installer | ❌ |

Plugin installs update with `/plugin marketplace update shipyard`.

### Manual

Copy the folders under `plugins/shipyard/skills/` into `~/.claude/skills/` (or `<repo>/.claude/skills/`). Each of `shipyard-task-planner`, `shipyard-browser-control` and `shipyard-memories` is one of those folders.

Restart the session after installing.

### Upgrading from the three separate plugins

Until version 3 the three skills were three separate Claude Code plugins. They are now one plugin, `shipyard`, with the same three skills inside it, so a single install brings all of them.

If you installed the old plugins, move over once:

```text
/plugin uninstall shipyard-task-planner@shipyard
/plugin uninstall shipyard-browser-control@shipyard
/plugin uninstall shipyard-memories@shipyard
/plugin marketplace update shipyard
/plugin install shipyard@shipyard
```

The skill names did not change, so anything that calls `shipyard-task-planner`, `shipyard-browser-control` or `shipyard-memories` keeps working. Skill folders installed with `install.sh` or `npx skills` are unaffected: those routes always installed the three skills together.

### Renamed twice, in December 2026

The pack was `dipesh-skills` and is now `shipyard`, and the three skills took the `shipyard-` prefix:

| Before | Now |
|---|---|
| `dipesh-task-planner-skill`, then `task-planner` | `shipyard-task-planner` |
| `dipesh-browser-control`, then `browser-control` | `shipyard-browser-control` |
| `dipesh-agent-memory`, then `agent-memory` | `shipyard-memories` |

GitHub redirects the old repo URL, so old links keep working. The install scripts move an install of either earlier generation over the next time they run (lock file, skill folders and recorded names), so `--update`, `--uninstall` and `--list` keep working, and `bc` and `mem` keep using state, memory folders and pointer blocks written under the old names. Claude Code plugin installs are the one thing that needs a fresh start: `/plugin uninstall task-planner@shipyard` (and the other two, or `dipesh-task-planner-skill@dipesh-skills` for the oldest), then add this marketplace and install the new names.

## Use

```text
/shipyard-task-planner add CSV export to the reports page
```

or just describe the work in plain words — no ticket ID or formal spec needed. It triggers on new features, change requests, refactors, pasted tickets or user stories, "plan this task" / "break this down". Say "just plan it" to stop after the plan. Small tasks get a compressed version of the workflow; trivial ones skip it.

### Agent memory

Nothing to set up at install. Say "set up memory" in a project and the agent asks whether to keep it in the project (`.shipyard-memories/`, committed or git-ignored, your choice) or for you across projects (`~/.shipyard-memories/`), then offers to add a short pointer to `CLAUDE.md` / `AGENTS.md`. From then on it recalls before tasks and writes what it learns as it goes. You can also run it yourself:

```bash
~/.claude/skills/shipyard-memories/scripts/mem where              # what memory exists here
~/.claude/skills/shipyard-memories/scripts/mem recall deploy staging
~/.claude/skills/shipyard-memories/scripts/mem problems           # unfinished work
```

The planner uses the memory when a project has one: it recalls in its "recall the repo" phase and looks back before the hand-over.

### Browser control setup

Installing `shipyard-browser-control` through `install.sh` offers to run its one-time setup right away. Later, or after a plugin install, run:

```bash
~/.claude/skills/shipyard-browser-control/scripts/bc setup      # or <project>/.claude/skills/...
```

The setup asks which browser profile to use (or a standalone browser), which step model to use (none, Jev API key, OpenJev-1.7B ≈3.5 GB, OpenJev-4B ≈8.4 GB, Kev-0.6B browser-use ≈1.5 GB) and where lessons go. The browser you pick there becomes the machine default.

**One browser per project, asked once.** The choice is remembered per project (git root of the working directory). In a project the agent has used before, `bc start` opens that project's browser without asking. In a new project it asks you once, saves the answer, and never asks there again. So a work repo can use your work Chrome profile and a side project your personal Brave profile on the same machine. Change it any time with `bc use N` (this project) or `bc use N --default` (new projects); `bc profiles` shows which is which.

Setup then installs Playwright (plus PyTorch/OpenJev if chosen) into `~/.shipyard-browser-control/venv` and downloads the model. It needs `python3`; [`uv`](https://docs.astral.sh/uv/) is used when present, and OpenJev needs Python 3.11+, which uv provides.

## Make it yours

The skill defers to the repo: it reads `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, rule files and CI config, and follows them over its own defaults. To specialise it for a team, put commands, branch names and hard rules in those files rather than editing the skill.

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). `main` is protected: every change goes through a reviewed pull request.

## License

[MIT](LICENSE)

## Listed on

[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-task-planner)
[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-browser-control)
[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/shipyard-memories)
