# Contributing to ordna-herdr-bridge

Single source of truth for humans + AI agents. `CLAUDE.md` and `AGENTS.md` symlinks to this file.

## Overview

- Bridge hands tasks from [Ordna](https://ordna.sh/) (Git-native Markdown task board) to [Claude Code](https://claude.com/claude-code) inside [Herdr](https://herdr.dev), one isolated Git worktree per task.
- Dependency-free Node.js (built-ins only). Written for Windows 11 + PowerShell 7, support repos inside WSL.
- Status: pre-release (README badge `0.1.0-pre-release`, tags `v0.1.1`..`v0.1.5`). No test suite, linter, formatter, CI config in repo.
- User docs in [README.md](README.md); keep README and this file consistent.

## Project structure

```
bin/ordna-herdr.mjs            the bridge (CLI, board hook listener, worktree/agent orchestration)
bin/patch-ordna-sidebar.mjs    patch for installed ordna-cli: removes the 20-tag cap in the TUI sidebar
bin/patch-ordna-tables.mjs     patch for installed ordna-cli: markdown tables in the TUI task detail
bin/ordna-tables.snippet.js    code injected by patch-ordna-tables.mjs
ordna-herdr.ps1                PowerShell shim: runs bin/ordna-herdr.mjs
projects.json.example          registry template (projects.json is local and git-ignored)
.ordna/config.yaml             Ordna config for single-repo mode (storage: file)
tasks/                         single-repo mode only; *.md are git-ignored (only .gitkeep tracked)
.cocoindex_code/               CocoIndex index and settings (fully git-ignored, regenerated locally)
```

- Tasks normally in separate task repo (`tasksRoot` in `projects.json`, or env `ORDNA_TASKS_ROOT`); this repo = bridge only.
- Data flow: Ordna TUI `g` key -> local HTTP listener (127.0.0.1, random port + token, alive only while `board` runs) -> `bin/ordna-herdr.mjs` -> `ordna-core` API (task state), `herdr` CLI (worktree/workspace/agent), `git`.
- Bridge imports `ordna-core` from global npm install of `@frehilm/ordna-cli` (`%APPDATA%\npm\node_modules\...`); override with env `ORDNA_CORE` (full path of `ordna-core/dist/index.js`).

## Tech stack

Versions project tested with (README, "Requirements"):

- Node.js 24, built-ins only, ES modules (`.mjs`)
- Ordna CLI `@frehilm/ordna-cli` 0.4.0, `storage: file`
- Herdr 0.9.5, Claude Code 2.1.x, Git 2.45, PowerShell 7.6 (shim only)
- No `package.json`, no lockfile, no npm dependencies

## Setup

```powershell
git clone git@github.com:spinellifabio/ordna-herdr-bridge.git
cd ordna-herdr-bridge
Copy-Item projects.json.example projects.json   # local registry; set "tasksRoot" and projects
```

- Task repo: separate repo with `ordna init`; its `.ordna/config.yaml` need `statuses: [todo, in-progress, blocked, review, done]` and `storage: file`.
- Optional shortcut: `function ordh { & "$PWD\ordna-herdr.ps1" @args }` (do not name it `oh`, built-in alias of `Out-Host`).
- Without PowerShell (macOS/Linux, unverified): `node bin/ordna-herdr.mjs <command>` and set `ORDNA_CORE`.

## Commands

Run as `.\ordna-herdr.ps1 <command>` or `node bin/ordna-herdr.mjs <command>`; all work from any directory.

```powershell
node bin/ordna-herdr.mjs board                       # Ordna TUI, `g` on a task = start
node bin/ordna-herdr.mjs create "Title" [-P project] [-p high|medium|low] [-t tag]
node bin/ordna-herdr.mjs start T-001 [--plan|--normal]
node bin/ordna-herdr.mjs status [T-001]
node bin/ordna-herdr.mjs show T-001                  # status + focus Herdr session
node bin/ordna-herdr.mjs resume T-001
node bin/ordna-herdr.mjs stop T-001
node bin/ordna-herdr.mjs sync                        # reconcile Ordna statuses with Herdr
node bin/ordna-herdr.mjs report T-001 review --note "..." [--pr URL]
node bin/ordna-herdr.mjs project add <id> <path> [--name N] [--isolation worktree|none] [--instructions T] [--base-ref R] [--branch-prefix P] [--trust-worktrees] [--profile P] [--id-prefix X]
node bin/ordna-herdr.mjs project list
node bin/ordna-herdr.mjs gc                          # WSL only: drop orphaned safe.directory entries
```

Syntax check after editing bridge (no other build/test/lint step):

```powershell
node --check bin/ordna-herdr.mjs
```

Re-apply ordna-cli patches after every `npm i -g @frehilm/ordna-cli` (both safe to re-run):

```powershell
node bin/patch-ordna-sidebar.mjs
node bin/patch-ordna-tables.mjs
```

Plain `ordna ...` commands (list, show, move, assign, commit, web) work on current directory only: run inside task repo.

## Conventions

- Code style: dependency-free Node, ES modules, child processes spawned with argument arrays (never shell string, so paths with spaces safe).
- Code, identifiers, comments in English.
- Commits: Conventional Commits `<type>(<scope>): <description>`, scope e.g. `herdr`, `board` (see `git log`). No emoji.
- Branches: Git Flow naming (`feature/*`, `release/*`, `hotfix/*`); history shows `Merge branch 'hotfix/0.1.5'` into `main`. No `develop` branch, no `gitflow` git config now: confirm before creating branches.
- Releases: annotated tags `vX.Y.Z` on `main` (`v0.1.2`..`v0.1.5` annotated).
- Task branches made by bridge: `<branchPrefix><id>-<feature name>` (feature name = title slugified, max 40 chars), e.g. `feature/T-001-add-login-form`; default prefix `ordna/`. Git Flow projects set `baseRef: develop`, `branchPrefix: feature/`.
- Task ids: project `idPrefix` (uppercase alnum, default `T`) applies in `create` only, via a separate `core.createContext` with `config.idPrefix` overridden; with `storage: file` each prefix has its own counter in the shared task repo (`hybrid` shares one). Rest of the bridge is prefix-agnostic: never assume `T-`.
- Line endings: keep each file's existing endings; `*.sh` must be LF. Task files (`T-*.md`) must be LF.

## Agent rules

Bridge safety rules (keep true when changing code):

- Bridge never runs `push`, `merge`, branch/worktree deletion; agent prompt forbids them too.
- Task never `done` because agent idle: agent reports `review`, `done` always human decision.
- Claude "trust this folder" dialog in new worktree never auto-approved: task become `blocked`.
- Refuse run in repo with local changes when isolation off (`isolation: none` or tag `inplace`).
- `projects.json`, `tasks/*.md`, `board-errors.log`, `.ordna/run/` local and git-ignored: never commit.
- Concurrent starts guarded by unique Herdr agent names and lock file in `.ordna/run/`.

Working in this repo:

- Read file before edit; grep all callers before change function in `bin/ordna-herdr.mjs`.
- Prompt sent to agent = fixed text in `buildPrompt` (`bin/ordna-herdr.mjs`); per-project additions go in project `instructions`.
- Windows and WSL both must keep working (WSL repos use `git` through `wsl.exe` and worktree in `<repo>.worktrees/<id>`).
- Paths in `projects.json` use forward slashes; WSL repos use `//wsl.localhost/<distro>/...`.

### Ordna task format (when editing task files)

- One Markdown file per task: `tasks/<id>.md`, id = `idPrefix` + zero-padded number (`T-001`); board derived from files, Git = history.
- Frontmatter keys: `id` (must match filename), `title`, `status`, `assignee`, `priority` (`high|medium|low|null`), `tags`, `depends_on`, `created_at`, `updated_at` (bump `updated_at` every edit). Unknown keys preserved on write (bridge stores run metadata this way).
- Body sections: `## Goal`, `## Acceptance Criteria` (`- [ ]` / `- [x]` checkboxes = source of truth for progress), `## Notes`, `## Progress` (append-only log).
- Statuses here: `todo`, `in-progress`, `blocked`, `review`, `done` (from `.ordna/config.yaml`). Ordna rejects `done` while `depends_on` task not `done`.
- Check `storage:` in `.ordna/config.yaml` before touch task files: `file` and `hybrid` keep files on disk; `namespace` stores tasks as git blobs, use CLI only.
- Ordna CLI: `ordna list [-s status] [-a assignee] [-t tag]`, `ordna show <id>`, `ordna create <title> [-a] [-p] [-t] [-d] [-s]`, `ordna move <id> <status>`, `ordna assign <id> [name]`, `ordna commit -m "msg"` (never runs automatically), `ordna board`, `ordna web`. Exit code `1` = user-visible error.
- Generic Ordna agent guide regenerate with `ordna skill install`.

## Testing

- No automated tests. Verification manual against throwaway repos (one Windows, one WSL) with real Herdr and Claude Code sessions; see README, "Tested and not tested".
- Not verified: parallel tasks on different projects, `isolation: none`, agents other than Claude Code, macOS/Linux.

## Contribution workflow

1. Branch from `main` following Git Flow naming above (ask before create branches).
2. Smallest coherent change; update README and this file if behavior, commands, conventions change.
3. Run `node --check bin/ordna-herdr.mjs`, try affected command against throwaway project.
4. Commit with Conventional Commits message; no push, merge, tag without explicit request.