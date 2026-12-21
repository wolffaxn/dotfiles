# AGENTS.md

## Project Overview

`wolffaxn/dotfiles` is a personal dotfiles repository managed with **chezmoi** (minimum version `2.70.5`), targeting primarily macOS (`darwin`) with declarative Homebrew packages, XDG tool configurations, hardened post-quantum SSH/GnuPG setups (`PQ.md`), external AI skill repositories, and automated lifecycle scripts.

- **Dotfile Manager:** `chezmoi` (`>= 2.70.5`, `.chezmoi.toml.tmpl`, `.chezmoiexternal.toml`, `.chezmoiignore`)
- **Package Management:** Declarative macOS Homebrew bundle (`.chezmoidata/packages.yaml` via `.chezmoiscripts/run_once_install_homebrew_packages.sh.tmpl`)
- **Tooling & Configs:** Shell/terminal (`zsh`, `fish`, `ghostty`, `tmux`, `starship`), editors (`nvim`, `Code`), VCS/Dev (`git`, `gh`, `jj`, `lazygit`, `direnv`, `docker`, `cargo`, `rustup`, `uv`), and local CLI scripts (`private_dot_local/bin/`)
- **CI/CD & Maintenance:** GitHub Actions (`.github/workflows/ci.yml` for YAML, TOML, and shell syntax checks), Dependabot (`.github/dependabot.yml`), `.github/CODEOWNERS`, and `.github/stale.yml`

## Repository Structure

- `.chezmoi.toml.tmpl`, `.chezmoiversion` — Chezmoi configuration template (`name`, `email`, `gpg_keyid`, `hostname`, `code --wait` editor) and minimum chezmoi version (`2.70.5`)
- `.chezmoidata/packages.yaml` — Declarative macOS Homebrew taps, formulae, and casks
- `.chezmoiexternal.toml`, `.chezmoiignore` — External Git skill checkouts (`sota`, `superpowers` into `~/.local/share/skills/`) and paths excluded from `$HOME` deployment
- `.chezmoiscripts/` — Lifecycle scripts (`run_once_*`, `run_onchange_*`, `run_after_*`) for Homebrew installation, macOS defaults, Dock layout, Neovim setup, Git `pre-push` hook installation, remote URL switching, and skill symlinking
- `dot_config/` — XDG configurations deployed to `~/.config/` (`atuin`, `aws`, `azure`, `bat`, `btop`, `cargo`, `Code`, `direnv`, `docker`, `fish`, `gh`, `ghostty`, `git`, `github-copilot`, `homebrew`, `jj`, `karabiner`, `lazydocker`, `lazygit`, `nvim`, `opencode`, `starship.toml`, `tmux`, `uv`, `yamllint`, `zsh`, etc.)
- `dot_zshenv`, `dot_ackrc`, `dot_editorconfig`, `empty_dot_hushlogin` — Top-level `$HOME` dotfiles
- `private_dot_ssh/`, `private_dot_gnupg/` — Mode-restricted SSH (`config`, `config.d/`) and GnuPG (`gpg.conf`, `gpg-agent.conf.tmpl`, `dirmngr.conf`, `scdaemon.conf`) configs; cryptographic policy documented in `PQ.md`
- `private_dot_copilot/` — Copilot CLI configuration (`lsp-config.json`)
- `private_dot_local/bin/` — Executable helper scripts (`git-sync`, `git-update`, `nix-build`, `sync-forks`, `mlx-server.tmpl`, `ollama-server.tmpl`)
- `scripts/macos/` — Standalone macOS helper scripts (`brew.sh`)
- `.github/` — `workflows/ci.yml` (YAML, TOML, and `bash -n` validation), `dependabot.yml` (weekly `github-actions` updates with 7-day cooldown), `CODEOWNERS`, `stale.yml`

## Build, Run & Verification Commands

### Chezmoi Inspection & Dry-Run

```sh
chezmoi status                             # Show differences between source state and $HOME
chezmoi diff                               # Preview exact file changes before applying
chezmoi apply --dry-run --verbose          # Dry-run apply including lifecycle scripts
chezmoi execute-template < <file.tmpl>     # Test rendering a Go template file
chezmoi verify                             # Verify target state matches source state
```

### Bootstrap & Apply

```sh
chezmoi init --apply wolffaxn              # Initial bootstrap on a new machine (from README.md)
chezmoi apply                              # Apply source state and run triggered .chezmoiscripts/
```

## Conventions & Important Details

- **Chezmoi source naming:** Preserve chezmoi filename attributes (`dot_` → `.`, `private_` → `0700`/`0600`, `executable_` → `+x`, `empty_` → keep empty file, `.tmpl` → Go template evaluated with `.chezmoi.*` and `[data]`).
- **Deployment exclusions (`.chezmoiignore`):** Repo-only files (`AGENTS.md`, `LICENSE`, `README.md`, `scripts`, `PQ.md`, external skill dirs) are excluded via `.chezmoiignore` so `chezmoi apply` does not deploy them to `$HOME`.
- **GitHub Actions hardening:** All third-party actions in `.github/workflows/` are pinned to 40-character commit SHAs with explicit minimal `permissions:` and `persist-credentials: false` on read-only jobs.
- **Lifecycle script semantics (`.chezmoiscripts/`):** `run_once_*` executes once per machine; `run_onchange_*` re-runs whenever the rendered script content changes; `run_after_*` executes on every `chezmoi apply`.
- **Git `pre-push` hook:** `run_after_install-git-hooks.sh.tmpl` copies `~/.config/git/template/hooks/pre-push` into `.git/hooks/pre-push` on apply.
- **Security & secrets:** Never commit private keys, shell history, or runtime state (`.gitignore` excludes `.gnupg/private-keys-v1.d`, `.ssh/id_*`, `.ssh/known_hosts`, `.config/zsh/.zsh_history`, etc.). Preserve the post-quantum SSH and GnuPG hardening documented in `PQ.md`.
- **Commit style:** Use concise, single-line English Conventional Commits with component scopes (`feat(chezmoi): ...`, `feat(ssh): ...`, `feat(gpg): ...`, `feat(ghostty): ...`, `chore(tmux): ...`, `docs: ...`).

## Agent Guidelines

- Always edit files in the chezmoi source tree rather than deployed target files in `$HOME`.
- Keep changes minimal, preserve chezmoi attribute prefixes (`private_`, `executable_`, `.tmpl`), and never weaken SSH/GPG cryptographic settings without explicit user confirmation.
- After editing templates or dotfiles, verify with `chezmoi diff` and `chezmoi apply --dry-run --verbose`; do **not** run `chezmoi apply` unless explicitly asked, as it mutates `$HOME` and triggers `.chezmoiscripts/`.
- Update this `AGENTS.md` whenever repository structure, lifecycle scripts, or conventions change.
