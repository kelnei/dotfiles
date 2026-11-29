# AGENTS.md

Guidelines for agentic coding agents working in this repository.

---

## Security: No Secrets

This is a **public repository**. Never commit secrets of any kind, including:

- API keys, tokens, or credentials
- Passwords or passphrases
- Private SSH keys or certificates
- Environment variables containing sensitive values

If a tool requires credentials at runtime, it must read them from outside the repo
(e.g. environment variables set manually, a secrets manager, or `~/.config/<tool>/credentials`
that is not tracked here). Never add such files to a stow package.

For shell-level secrets (API keys, tokens), place them in `~/.bashrc.secrets.d/<name>.sh`.
This directory is created by `01-dirs.sh` and sourced by `03-secrets.sh` on every
shell startup, interactive or not. It is not tracked by git.

---

## Repository Overview

A personal dotfiles repository managed with [GNU Stow](https://www.gnu.org/software/stow/).
Files are organized into stow packages (top-level directories). Each package's internal
directory tree mirrors `$HOME` exactly. Stowing a package creates symlinks in `$HOME`.

```
~/.dotfiles/
  bash/        -> ~/.bashrc, ~/.bashrc.d/
  git/         -> ~/.gitconfig, ~/.gitignore
  ghostty/     -> ~/.config/ghostty/config
  install/     -> ~/.local/bin/recipe_install, ~/.local/bin/recipe_check, ~/.local/bin/recipe_update,
                  ~/.local/share/install/recipes/*, ~/.local/share/install/checks/*
  nvim/        -> ~/.config/nvim/
  starship/    -> ~/.config/starship.toml
  systemd/     -> ~/.config/systemd/user/*.service
  tmux/        -> ~/.tmux.conf
  wireplumber/ -> ~/.config/wireplumber/wireplumber.conf.d/*.conf
```

To stow a package:
```bash
stow --dir=$HOME/.dotfiles --target=$HOME <package>
```

To restow all packages after adding files:
```bash
stow --dir=$HOME/.dotfiles --target=$HOME --restow bash git ghostty install nvim starship systemd tmux wireplumber
```

---

## No Build, Lint, or Test Commands

This is a shell/config repository. There is no build system, test suite, or linter.
Validation is done by sourcing or running scripts manually:

```bash
# Test bash config by sourcing
source ~/.bashrc

# Test a single install recipe
recipe_install gh

# Dry-run stow to check for conflicts without making changes
stow --dir=$HOME/.dotfiles --target=$HOME --simulate <package>
```

### Formatting

`.sh` files are formatted with `shfmt`. A `.editorconfig` at the repo root configures
2-space indentation and is picked up automatically when no CLI flags are passed.

```bash
# format all .sh files
shfmt -w bash/.bashrc.d/
```

Install recipes and the `bootstrap` script have no `.sh` extension, so editorconfig is
not applied automatically. Pass `-ln bash -i 2` explicitly:

```bash
# format install recipes and bootstrap
shfmt -w -ln bash -i 2 bootstrap install/.local/bin/recipe_install install/.local/bin/recipe_check install/.local/bin/recipe_update install/.local/share/install/recipes/ install/.local/share/install/checks/
```

---

## Stow Package Conventions

- Package names are **single lowercase words** (e.g. `bash`, `git`, `install`, `starship`)
- The directory tree inside each package **mirrors `$HOME` exactly**
- New tools that write to `~/.config/` go in `<package>/.config/<tool>/config-file`
- New install recipes go in `install/.local/share/install/recipes/<recipe-name>`
- After adding files to a package, restow it:
  ```bash
  stow --dir=$HOME/.dotfiles --target=$HOME --restow <package>
  ```

---

## Bash Config: `.bashrc.d/` Structure

`.bashrc` simply sources all `*.sh` files in `~/.bashrc.d/` in glob (alphabetical) order.
Files are numbered with a two-digit prefix to control load order:

| Prefix | Purpose |
|---|---|
| `01` | Directory bootstrap (`~/code`, `~/.bashrc.secrets.d`) |
| `02` | PATH exports and env variables |
| `03` | Secrets — sources `~/.bashrc.secrets.d/*.sh` for machine-local secret exports |
| `04` | Environment a non-interactive shell also needs (fnm) |
| `05` | Interactive gate — stops the loop in a non-interactive shell |
| `10` | History |
| `20` | Shell options |
| `30` | Prompt |
| `40` | Aliases and shell functions |
| `50` | Interactive tool integrations (completions, fzf) |
| `60+` | Reserved for future tool-specific additions |

Files `01`–`04` run in every shell, including scripts and the non-interactive shells
that coding agents start. Everything after `05-interactive.sh` is interactive-only.

**Critical ordering rule:** anything that must be on `$PATH` before another file uses it
must be in a file with a lower prefix number. For example, `~/.local/bin` is added in
`02-path.sh` so that `30-prompt.sh` can call `starship`.

When adding a new tool integration, create a new `.bashrc.d/` file with the appropriate
prefix rather than modifying an existing file.

---

## Shell Script Style Guide

### Shebang and Safety Flags

Every executable script must start with:
```bash
#!/usr/bin/env bash
set -euo pipefail
```

Sourced `.bashrc.d/` files do **not** use `set -euo pipefail` — they run in an
interactive shell context where `-e` and `-u` would cause unexpected exits.

### Variables

- All variables are **UPPERCASE**
- Always double-quote variables used in paths or commands: `"$HOME/.local/bin"`
- Use `${VAR}` brace syntax for string operations: `"${LATEST#v}"`
- Declare constants at the top of the script before any logic
- Use `$HOME` instead of hardcoded `/home/<user>` paths for portability

### Functions

- Use `name() {` style — no `function` keyword
- Function names are **lowercase**
- No `local` variables (keep functions simple)

### Error Handling

- Rely on `set -euo pipefail` for implicit error propagation — no explicit `if`/`||`/trap
- No `die()` helper or `trap` statements
- Do not suppress errors with `|| true` unless explicitly necessary

### Downloading Files

Use `curl -fsSL` for all downloads. Exception: use `curl --proto '=https' --tlsv1.2 -sSf`
when security is critical (e.g. bootstrapping a toolchain like rustup).

### Install Script Pattern

All install scripts follow this three-phase structure:

```bash
#!/usr/bin/env bash
set -euo pipefail

INSTALL_DIR="$HOME/.local/bin"

echo "Installing latest <tool>..."
# ... install command ...

echo "<tool> $("<binary>" --version) installed to $INSTALL_DIR/<binary>"
```

- Announce what is being installed before starting
- Confirm the installed version at the end using the binary itself
- Always fetch the **latest** version — no pinned versions

### Comments

- Lowercase, no trailing period
- On their own line, not inline
- Describe intent, not mechanics

```bash
# correct
# fnm must come before claude (npm dependency)

# incorrect
export PATH="$HOME/.local/bin:$PATH" # add local bin to PATH
```

---

## Adding a New Tool

1. Create a recipe in `install/.local/share/install/recipes/<tool>`:
   - Follow the install script pattern above
   - Use `curl -fsSL` and always install the latest version
   - Install binaries to `$HOME/.local/bin` where possible
   - Never hardcode `amd64`/`x86_64` in download URLs - recipes must also work on
     arm64 (DGX Spark). Source `_lib.sh` and use `ARCH=$(recipe_arch deb|uname|x64)`
     to match the upstream asset's naming scheme, verifying the arm64 asset exists
2. Create a matching check in `install/.local/share/install/checks/<tool>` that
   sources `_lib.sh` and calls `check_version <tool> "$INSTALLED" "$LATEST"` - this
   is what `recipe_install` uses to detect "already installed" and what
   `recipe_update` uses to detect "update available"
3. If the tool needs PATH or env vars, add them to `bash/.bashrc.d/02-path.sh`
4. If the tool needs shell initialization (e.g. `eval "$(tool init bash)"`), create
   `bash/.bashrc.d/<prefix>-<tool>.sh` with the appropriate numeric prefix
5. Add the new recipe to the `all` recipe (or `run_gui` if it's a GUI app) in
   dependency order, add the matching check to the `CHECKS`/`GUI_CHECKS` arrays in
   `checks/all`, and add the tool name to the `ALL_RECIPES`/`GUI_RECIPES` arrays in
   `recipe_update` - all three lists should stay in the same order
6. Restow affected packages
7. Commit each logical change separately

Usage:
```bash
recipe_install <recipe>           # install one recipe (skips if already installed)
recipe_install <recipe> [recipe]  # install multiple recipes
recipe_install --list             # show available recipes
recipe_install all                # install everything not yet installed

recipe_check <recipe>             # check one recipe for an available update
recipe_check all                  # check every recipe

recipe_update <recipe>            # update one recipe (no-op if already up to date)
recipe_update <recipe> [recipe]   # update multiple recipes
recipe_update --list              # show recipes that support updating
recipe_update all                 # update everything that's out of date
```

---

## Git Commit Style

- Conventional Commits subject: `<type>(<scope>): <summary>`
- Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `build`, `style`
- Scope is the stow package (`bash`, `git`, `install`) or the tool the change
  is about (`cli-proxy-api`); omit it only for a change with no single home,
  such as a lockfile update
- Summary in lowercase imperative present tense: `add`, `remove`, `update`,
  `fix`, `move`, `switch`
- No trailing period; keep the subject under 72 columns
- Add a body, wrapped at 72 columns, that states the reason, the trade-offs,
  the affected area, and what was tested. Skip it only when the subject says
  everything, such as a lockfile update
- The message must stay useful on its own: no references to temporary files,
  local URLs, or the process that found the problem
- Put mechanical changes (formatting, renames, lockfile updates) in their own
  `chore`, `build`, or `style` commit

```
# correct
fix(install): send User-Agent header on GitHub API curl requests

GitHub's API rejects requests with an empty User-Agent; curl's default
already satisfies that, but set an identifiable value explicitly.

# correct, subject only
chore: update nvim-pack-lock.json

# incorrect
Add install script for fnm.
add fnm installation
feat: Add fnm installation.
```

---

## PATH Conventions

All PATH exports live in `bash/.bashrc.d/02-path.sh`. When adding a new entry:

- Prepend to PATH (use `$PATH` at the end) unless load order requires otherwise
- Use `$HOME` not `~` in exported variables
- Group with a comment matching the tool name

```bash
# <tool name>
export PATH="$HOME/.<tool>/bin:$PATH"
```

