# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Doom Emacs configuration repository called "yukimacs-doom" - a literate configuration using org-mode. The configuration is authored in `config.org` and tangled to `config.el`.

## Essential Commands

### Doom Emacs Management
- `doom sync` - Synchronize package changes after modifying `init.el` or `packages.el`. Must be run from command line, then restart Emacs
- `doom upgrade` - Update Doom Emacs and packages
- `doom doctor` - Diagnose configuration issues
- `doom build` - Rebuild byte-compiled files

### Package Management
After adding/removing packages in `packages.el`, always run `doom sync` from the terminal.

## Architecture

### Configuration Structure

This is a **literate configuration** using Org-mode:
- `config.org` - Primary source file containing all configuration with documentation
- `config.el` - Tangled output from `config.org` (generated, do not edit directly)
- `init.el` - Doom modules and feature flags
- `packages.el` - Package declarations

**IMPORTANT**: Always edit `config.org`, not `config.el`. The `.el` file is generated via org-babel tangling.

### Key Configuration Areas

#### Shell Configuration
Fish is the interactive shell, which is non-POSIX. `shell-file-name` is forced to `bash` so Emacs' internal shell calls keep working, while `ghostel-shell` and `explicit-shell-file-name` are set to `/usr/bin/fish` for interactive terminals. The terminal is the `ghostel` module (replaces vterm); its native module is auto-downloaded on first use.

#### Font Configuration
Uses "Aporetic Sans Mono" font (size 15). Font settings control doom-font, doom-variable-pitch-font, and doom-big-font.

#### Theme
Default theme is `doom-tokyo-night`. Multiple alternatives are commented out in config.org under the "Theme" section.

#### Dashboard
Uses Doom's built-in `dashboard` module with a custom splash image (`fancy-splash-image` points at a yukimacs banner under `banners/`).

#### Org-roam Setup
- Directory: `~/Notes`
- Two capture templates: "default" (d) and "project" (p)
- Dailies templates: "default daily" (d) and "task" (t)
- Custom search function `bms/org-roam-rg-search` bound to `C-c rr`
- Key bindings:
  - `C-c n l` - org-roam-buffer-toggle
  - `C-c n f` - org-roam-node-find
  - `C-c n i` - org-roam-node-insert
  - `C-c n t` - org-roam-tag-add

#### LaTeX Configuration
- Uses zathura as PDF viewer
- cdlatex enabled with TAB key for snippets
- LaTeX auto-activating snippets (laas) configured

#### Python Configuration
- Module flags: `(python +lsp +pyright +uv +tree-sitter)`. Note `+basedpyright` and `+ruff` are NOT valid flags; the module's only flags are `+conda +cython +lsp +poetry +pyenv +pyright +tree-sitter +uv`
- LSP server: basedpyright, selected via `lsp-pyright-langserver-command` (the `+pyright` flag installs `lsp-pyright`; basedpyright is chosen by configuration, not a flag). If `ty` is installed, lsp-mode prefers it automatically
- Notebooks: `code-cells` (replaces the deprecated `ein` module); `.ipynb` conversion needs `jupytext`
- Formatting: ruff, registered via `(set-formatter! 'ruff ...)`, run automatically through the `(format +onsave)` editor module flag

#### Custom Keybindings
- `SPC = c/i/p` - Quick access to config.org, init.el, packages.el
- `SPC t i` - Toggle imenu-list sidebar (overrides the indent-guides toggle)
- `SPC t k` - Toggle keycast in the header line
- `C-x 2/3` - Split and automatically focus new window
- `C-x t t` - Open treemacs

### Important Customizations

1. **Dashboard**: Doom's dashboard module enabled with a custom yukimacs splash image
2. **LSP Performance**: `lsp-lens-enable` set to nil for better performance
3. **Indent guides**: `:ui indent-guides` module (indent-bars), with custom styling applied in `after! indent-bars`
4. **Window behavior**: Auto-focus on newly split windows
5. **Format on save**: Enabled editor-wide via `(format +onsave)`; Python files are formatted with ruff

## Module Configuration (init.el)

Key enabled modules:
- Completion: corfu (+orderless +icons), vertico
- UI: doom, dashboard, indent-guides, ligatures, modeline, nav-flash, treemacs
- Editor: evil, snippets, multiple-cursors, format (+onsave), whitespace (+guess +trim)
- Emacs: undo (undo-fu + vundo), dired, vc
- Term: ghostel
- Tools: LSP (lsp-mode), magit, docker, debugger (dape), tree-sitter (built-in treesit)
- Languages: Python (+lsp +pyright +uv +tree-sitter), Rust, Go, JavaScript, C/C++ (all +lsp +tree-sitter), LaTeX, Org, Haskell, web
- Org: +pretty +roam +pandoc +present +dragndrop

## External Dependencies

- basedpyright and ruff (Python LSP and formatting)
- uv (Python package/venv management, used by the `python` module's `+uv` flag)
- Aporetic font family (`ttf-aporetic` on Arch)
- jupytext (optional, for opening `.ipynb` files with code-cells)
- zathura (PDF viewer for LaTeX)
- External programs for dired: nsxiv (images), mpv (audio/video), suggested via `!`/`&` through `dired-guess-shell-alist-user`
- fish (default interactive shell; bash is also required for Emacs' internal shell calls)
- `claude-agent-acp` (ACP agent binary for agent-shell; installed via `npm install -g @agentclientprotocol/claude-agent-acp`). The npm global prefix is set to `~/.local` so globals land on `PATH` without sudo

## Development Workflow

1. Edit configuration in `config.org`
2. If adding/removing packages, also update `packages.el`
3. If changing Doom modules, update `init.el`
4. Run `doom sync` from terminal
5. Restart Emacs or reload configuration

## Notes

- This configuration uses literate programming - documentation and code are interleaved in `config.org`
- The configuration is designed for daemon mode usage
