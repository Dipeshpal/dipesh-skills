---
name: shipyard-recommended
description: "Installs the third-party skills the shipyard pack recommends (karpathy-guidelines, unslop, unslop-ui, brag, brag-slim, archify, archify-pr) and the ECC Claude Code plugin, for people who installed shipyard with `npx skills add Dipeshpal/shipyard`, which can only fetch skills stored in the shipyard repo itself. Use when the user asks to install, add, update or check the shipyard recommended skills, says \"install the recommended skills\", or has just installed shipyard through skills.sh and wants the rest. Skip when they already ran shipyard's install.sh / install.ps1, which installs these itself."
---

# Shipyard recommended skills

`npx skills add Dipeshpal/shipyard` installs only the skills that live in the shipyard
repo. The recommended ones live in other people's repos, so this skill fetches them with
shipyard's own installer. The installer renames heydamir's `unslop` to `unslop-ui` so it
can sit beside the writing `unslop`, records every install in `.shipyard.lock` so updates
work later, and installs ECC through the `claude` CLI.

| Skill | Source | Notes |
|---|---|---|
| `karpathy-guidelines` | multica-ai/andrej-karpathy-skills | guidelines that reduce common LLM coding mistakes |
| `unslop` | theclaymethod/unslop | cleans up AI-sounding writing |
| `unslop-ui` | heydamir/unslop (CC BY 4.0) | turns AI-looking UI into a designed interface; snapshots and videos need Playwright, FFmpeg |
| `brag` | latent-spaces/brag | launch video of the project; about 16 MB, needs Node.js 22+, FFmpeg, `npx hyperframes` |
| `brag-slim` | latent-spaces/brag | one-file version of `brag` |
| `archify` | tt-a1i/archify (Apache-2.0) | ideas, plans or code as interactive diagrams; about 27 MB, needs Node.js, Chrome for SVG export |
| `archify-pr` | tt-a1i/archify (Apache-2.0) | diagrams of a branch, diff or pull request; needs `archify` installed beside it |
| `ecc` (plugin) | affaan-m/ECC | Claude Code only: agents, skills, hooks, rules |

## Steps

1. **Ask which ones.** Show the table and ask which to install. All of them is the
   default. These are third-party skills that run with the agent's full permissions, so
   give the source of each and let the user drop any.
2. **Find where shipyard went.** Install beside the shipyard skills. Look for a
   `shipyard-*` folder in `~/.claude/skills`, `~/.agents/skills` and `~/.codex/skills`
   (user scope), and in the same folders under the current project (project scope). Map
   each folder to an installer agent: `.claude` is `claude`, `.agents` is `agents`,
   `.codex` is `codex`. If none is found, or the result is unclear, ask.
3. **Run the installer** with only the recommended set. Pass the chosen skill names; leave
   the names out to install all of them. ECC installs only when `claude` is one of the
   agents and the `claude` CLI is on `PATH`.

   macOS, Linux, WSL, Git Bash:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.sh \
     | bash -s -- --only-recommended --agent claude,agents [--project] [skill ...]
   ```

   Windows PowerShell:
   ```powershell
   & ([scriptblock]::Create((irm https://raw.githubusercontent.com/Dipeshpal/shipyard/main/install.ps1))) `
     -Action install -OnlyRecommended -Agent claude,agents [-Scope project] [-Skills a,b]
   ```

   `irm ... | iex` cannot pass parameters, so keep the scriptblock form. Run the installer
   with these parameters, never bare: without them it opens interactive menus, which an
   agent shell cannot answer.
4. **Report** what the installer printed: each skill and the directory it went into, and
   anything skipped (for example ECC when `claude` is not on `PATH`). New skills load in the
   next session, so tell the user to restart the agent.

## Updating and removing

The same installer, given the same agents and scope:

- update: `install.sh --update` / `install.ps1 -Action update`
- remove one: `install.sh --uninstall <skill>` / `install.ps1 -Action uninstall -Skills <skill>`

`npx skills update` does not cover these, because skills.sh did not install them.
