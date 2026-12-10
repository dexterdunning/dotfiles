# Dotfiles

Portable preferences live here. Company-specific workflows and model/MCP setup belong in a separate private checkout; credentials and runtime state stay local.

## Editor and shell symlinks

Requires GNU Stow:

```sh
./stow-all.sh
```

This stows only the editor, terminal, window-manager, tmux, and shell packages. It does **not** stow `agents`, `pi`, or `omp`. For a disposable destination, set `DOTFILES_TARGET=/path/to/empty/home`.

The shell optionally sources `~/.config/dotfiles/work.zsh` for private work setup and `~/.config/dotfiles/buildkite.zsh` for a local credential. Neither file belongs in this repository. The agent installer can link the work setup, but never installs credentials.

## New Mac: Tern and OMP

Install Tern and OMP first. From this checkout, use `tern/settings.json` for terminal preferences; use `setup-agents.py` separately for OMP. Neither step syncs sessions or credentials.

With the `tern` CLI on `PATH`, run this from the dotfiles root. It uses Tern's reported config location (normally `~/Library/Application Support/Tern`) and backs up any existing settings before replacing them:

```sh
(
  set -e
  plugins_dir=$(tern plugin dir)
  config_dir=$(dirname "$plugins_dir")
  mkdir -p "$config_dir"
  if [ -L "$config_dir/settings.json" ]; then
    printf 'Refusing to overwrite symlink: %s/settings.json\n' "$config_dir" >&2
    exit 1
  fi
  if [ -f "$config_dir/settings.json" ]; then
    backup=$(mktemp "$config_dir/settings.json.backup.XXXXXX")
    cp "$config_dir/settings.json" "$backup"
    printf 'Backed up Tern settings to %s\n' "$backup"
  fi
  cp tern/settings.json "$config_dir/settings.json"
)
```

In Tern, choose **Reload settings** from the command palette. If the CLI and GUI use different environments, use the destination shown in **Settings → Advanced → Settings file**. Keep the live file as a copy, not a symlink. To sync later UI changes back, review the diff and copy only portable preferences into `tern/settings.json`; leave host details, provider credentials, and runtime data out of Git.

For OMP, follow **Pi and OMP** below. To reproduce the `trial` profile with a separately cloned private checkout, preview and then apply:

```sh
python3 setup-agents.py --private ~/dotfiles-private --omp-profile trial
python3 setup-agents.py --private ~/dotfiles-private --omp-profile trial --apply
```

Without the private checkout, omit `--private ~/dotfiles-private` to install public defaults. Start OMP with the selected profile (`omp --profile trial` for the commands above) and authenticate on the new machine.

## Pi and OMP

Requires Python 3.11+; the installer uses only the standard library. Preview first:

```sh
python3 setup-agents.py
python3 setup-agents.py --apply
```

Add private sources explicitly when needed:

```sh
python3 setup-agents.py --private ~/dotfiles-private --omp-profile work
python3 setup-agents.py --private ~/dotfiles-private --omp-profile work --apply
```

`--omp-profile work` writes `~/.omp/profiles/work/agent/`; omit it for `~/.omp/agent/`. The private directory must exist outside this repository. It is never inferred from your machine.

Choose a provider/model and authenticate separately in each harness. The public sources do not require an internal gateway. Public OMP setup explicitly uses `always-ask` tool approvals; Pi retains its built-in `ask` project-trust default. Private overrides may choose different policies.

Install the packages listed in Pi's generated settings using your Pi version's package commands. The Python-refactor extension also needs:

```sh
(cd ~/.pi/agent/extensions/python-refactor && npm ci)
```

`open-in-nvim` requires macOS, Warp, and Neovim. `pi-vimmode.config.js` is optional configuration for the separate `pi-vimmode` package; it does not install that package. The installer does not install packages, patch dependencies, fetch gateways, or migrate authentication.

`omp/extensions/vim-jj.ts` maps `jj` within 300 ms to exit OMP's Vim insert mode. A lone `j` appears immediately; pasted text and normal-mode movement are unchanged. The installer symlinks this user-owned extension into the selected profile, outside Homebrew and managed plugin installations.

### Sources and generated files

| Public source | Optional private source | Live destination |
|---|---|---|
| `agents/.agents/AGENTS.md` | `agents/AGENTS.md` | `~/.agents/AGENTS.md` |
| Shared instructions above | `pi/AGENTS.md` | `~/.pi/agent/AGENTS.md` |
| `agents/.agents/skills/<name>` | `agents/skills/<name>` | `~/.agents/skills/<name>` symlink |
| — | `agents/skill-overrides/<name>/` | `~/.agents/skill-overrides/<name>` symlink |
| `pi/.pi/agent/settings.json` | `pi/settings.json` | `~/.pi/agent/settings.json` |
| `pi/.pi/agent/title-renamer.json` | `pi/title-renamer.json` | `~/.pi/agent/title-renamer.json` |
| `pi/.pi/agent/context-prune/settings.json` | `pi/context-prune/settings.json` | Same path under `~/.pi/agent/` |
| `pi/.pi/agent/extensions/` | `pi/extensions/` | Per-extension links under `~/.pi/agent/extensions/` |
| `omp/config.json` | `omp/config.json` | OMP `config.yml` |
| `omp/APPEND_SYSTEM.md` | `omp/APPEND_SYSTEM.md` | OMP `APPEND_SYSTEM.md` |
| `omp/extensions/`, if present | `omp/extensions/` | OMP extension links |
| — | `pi/files/` | Additional Pi support-file links |
| — | `zsh/work.zsh` | `~/.config/dotfiles/work.zsh` |

Private paths in this table are relative to `--private`. JSON objects merge recursively; private arrays and scalar values **replace**, not append to, public values. Instructions are concatenated public first, private second. OMP accepts the generated JSON syntax in its YAML configuration file.

Edit source files, then rerun setup. Live settings are independent generated files so a harness cannot write through a symlink into the public sources. Harness-side preference changes must be moved back into the appropriate source before reinstalling.

Reusable skill implementations stay public, including feature-stack planning, PR/worktree mechanics, TDD, slides, feedback, worklogs, Datadog, and rollout tracking. Only workflows whose substance is internal remain in the private `agents/skills/` tree. Each skill has one implementation; public/private full skill names must be distinct.

Optional local policy, data sources, and real project examples live under private `agents/skill-overrides/<name>/instructions.md` with any supporting files beside it. The installer links these directories into `~/.agents/skill-overrides/<name>`. Public skills explicitly read their matching supplement when present and work without it. Supplements do not override repository policy or safety requirements; they are not separate skills or duplicate bodies.

The installer composes `~/.agents/skills` and repairs existing Pi/Claude/Cursor/Codex skill links and Claude command links that point into these trees. It leaves unrelated resources and harness-local copies alone; it does not enable every skill in every harness.

Existing managed paths are preserved under numbered entries in `~/.local/state/dotfiles/backups/<timestamp>/`. Stowed directory roots are detached without modifying their sources. Unmanaged files are retained. Omitting `--private` is **not** a private-resource removal command; use a fresh home to exercise a public-only setup.

Auth, live MCP configuration, sessions, caches, and databases are not imported. Do not put them in `pi/files/` or any source tree. `.gitignore` is a guardrail, not a secret scanner, and does not remove tracked files or historical exposure. Review Git history before sharing; exposed credentials must be revoked, not merely deleted from the latest version.

### Opt-in coordinator mode

Say `coordinator mode on: <objective>` or invoke the shared `coordinator-mode` skill (OMP: `/skill:coordinator-mode`). Say `coordinator mode off` to restore inline-first behavior. This is an instruction-based workflow, not a native OMP setting or a separate profile.

The main agent owns decisions, dependencies, integration and completion; bounded workers handle substantial execution, including a single implementation task. Small questions and inspections stay inline. Worker reasoning defaults to medium, with high available for difficult implementation/review; keep the main model unchanged. The two-worker limit, no-nesting rule and approval boundaries remain unchanged.

Feature work loads `feature-verification` (OMP: `/skill:feature-verification`) before implementation: define acceptance scenarios, prove the smallest authorized verification path is runnable, then exercise the actual changed API/UI/CLI surface and capture expected/actual results. Record missing account, fixture, authentication or service prerequisites before coding; independent implementation may proceed within scope with runtime verification explicitly blocked. Require a separate read-only reviewer, preferably from a different model family, before completion. Runtime proof and review are complementary, not interchangeable; private model routing remains private.

OMP enables `task.perCallModel` so the coordinator can explicitly select another already-configured route for review; this does not approve arbitrary models. Keep selection within the task/slow role policy. The high effort ceiling is a limit, not a new default, and the effective level may be lower when a model does not support medium.

Optional domain recipes belong in `~/.agents/skill-overrides/feature-verification/instructions.md`. Existing browser workflows must use the active harness's real tools/authentication and prove the selected checkout; local frontend plus production backend is not local fullstack proof. Include checks, reviewer verdict and evidence in an authorized PR or return local artifacts when publication is not authorized. Background availability does not grant broader autonomy.

Substantial feature work reuses the existing plan/handoff's task map or tracker, adding a `Task ledger` section only when needed. Keep one source for scope, dependencies, observed worker/worktree/model state, revision-bound evidence, review dispositions, fix-round count and next action. Native todos are the live checklist; checkpoints link the tracker instead of duplicating it. Resume reconciles actual state before dispatch, so an unreachable worker or a stale checkbox never triggers blind replay. No separate board extension is required.

Reviews return evidence-backed findings for coordinator triage. Each accepted fix round includes the author's fix, affected verification and targeted re-review; at most two rounds are allowed per task, preserved across sessions and worker changes. Remaining blocking findings stop execution with evidence and options, not another automatic retry. Earlier anti-spiral stops still apply.

Review verdicts and scenario results identify the exact head SHA and, for dirty worktrees, a snapshot or digest of the relevant changes and untracked inputs. After edits or restacking, assess the delta and refresh affected review/runtime evidence; carry old evidence forward only with recorded equivalence of changes and dependency context. Track implementation, review, runtime verification and CI independently. An incomplete review is not a clean verdict.

An existing planning session can read `~/.agents/skills/coordinator-mode/SKILL.md`, `~/.agents/skills/feature-verification/SKILL.md` and `~/.agents/skills/handoff-prompt/SKILL.md` fresh from disk, then update its existing tracker and acceptance scenarios. This does not restart planning, activate execution, change models or expand permissions. Skill discovery/tool/provider changes may need restart; checkpoint and resume the same workstream if so. For execution, say `coordinator mode on: implement <approved slice> from <plan>; <local seeding/verification permissions>; <publication limits>; stop for consequential design decisions`. Reports distinguish implemented/reviewed/runtime-verified/CI-passing work and end with **Needs you** and **Next** (action and owner). `pause` stops new dispatch while active work is reconciled.

### Verification

Disposable install (no model calls or package installation):

```sh
HOME_DIR=$(mktemp -d)
python3 setup-agents.py --home "$HOME_DIR" --apply
```

Migration regression test:

```sh
python3 -m unittest discover -s tests -v
```
