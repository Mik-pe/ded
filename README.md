<p align="center">
  <img src="assets/cover.png" alt="ded — Terminal-First Modal Code Editor" width="100%" />
</p>

<h1 align="center">ded</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Dunder-2.6.0-cba6f7?style=flat-square" alt="Dunder 2.6.0" />
  <img src="https://img.shields.io/badge/Keymaps-Vim%20%2B%20Helix-89b4fa?style=flat-square" alt="Vim + Helix Keymaps" />
  <img src="https://img.shields.io/badge/LSP-Built--in-a6e3a1?style=flat-square" alt="Built-in LSP" />
  <img src="https://img.shields.io/badge/Themes-10%20TrueColor-f38ba8?style=flat-square" alt="10 TrueColor Themes" />
  <img src="https://img.shields.io/badge/Graphics-Kitty%20%2B%20Half--Block-94e2d5?style=flat-square" alt="Kitty Graphics & Half-Block Viewer" />
</p>

> A fast, terminal-first modal code editor written in Dunder — Vim and Helix muscle memory, real LSP intelligence, international keyboard layouts, native image viewing, and TrueColor themes in one native binary.

Zero runtime dependencies, zero plugin boilerplate, and sub-frame coalesced ANSI rendering. Launch `ded` in any terminal and start editing immediately — with full IDE features built in.

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#first-five-minutes">First five minutes</a> ·
  <a href="#features">Features</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#keybinding-reference">Keybindings</a> ·
  <a href="#development">Development</a>
</p>

![ded editing Dunder code with live LSP autocomplete, kind badges, detail card, and file explorer](assets/screenshots/lsp-autocomplete.jpg)

---

## Install

Requires **Dunder 2.6.0** or newer.

```sh
git clone https://github.com/Mik-pe/ded.git
cd ded
dunder install
```

Or build a standalone binary directly into `build/ded`:

```sh
dunder build -o build/ded
./build/ded --version
```

---

## Why `ded`

- **Keep your Vim or Helix muscle memory.** Choose Vim motions/operators/text-objects or Helix selection-first multi-cursor workflows via `--vim`, `--helix`, `:keymap`, or `config.toml` — both backed by multi-cursor search, split, align, and per-cursor yank/paste.
- **Built-in Language Server Protocol.** Auto-triggers completion on `.`, `:`, or identifier typing (`Ctrl+Space`), renders kind badges (`fn`, `mtd`, `fld`, `var`, `str`, `mod`, `kw`) alongside a side `Detail` documentation card, displays live wavy undercurls, renders configurable LSP 3.17 inlay hints (types, parameters, chaining/other), and syntax-highlights Markdown code fences inside hover popups.
- **First-class international keyboards & OS locale detection.** Inspects macOS (`HIToolbox` / `AppleLocale`) and Linux (`XKB_DEFAULT_LAYOUT` / `setxkbmap` / `localectl`) plus `LANG`/`LC_CTYPE` at startup and maps ISO punctuation keys (`ö`/`å`/`ä`, `ø`/`æ`, `ü`, `ù`, `ñ`, and macOS Option chords) cleanly.
- **View PNGs and images natively in your terminal.** Automatically probes Kitty Graphics support (`Rex` / `libghostty`, `Ghostty`, `Kitty`, `WezTerm`) with transmit-once ID caching (`a=T` + `a=p`), falling back cleanly to TrueColor `▀` half-blocks anywhere else.
- **Coalesced TrueColor speed & real ligatures.** A state-tracked `Pen` emits only changed SGR attributes (~10 KB frames), preserving unbroken UTF-8 character runs for terminal HarfBuzz ligatures (`--ligatures font`) or switching to column-exact Unicode ligatures (`→ `, `⇒ `, `≠ `, `≤ `, `≥ `, `≡ `, `∷ `, `∧ `, `∨ `).

---

## First five minutes

Open the welcome dashboard, a source file, or an image:

```sh
ded                         # Launch the startup welcome dashboard
ded .                       # Open workspace directory with File Explorer
ded src/main.ddr:42:5       # Jump directly to file, line, and column
ded --helix src/main.ddr    # Edit with Helix keybindings
ded assets/cover.png        # View a PNG directly inside ded
```

| Key | Action |
| --- | --- |
| `Space f` | Fuzzy file finder with live split-pane syntax preview |
| `Space g` | Live workspace grep with matching line focus preview |
| `Space b` | Buffers picker with preview (`Ctrl+d` closes highlighted buffer) |
| `Space x` / `Space X` | Close current buffer / close all other buffers |
| `Space Tab` / `Ctrl+^` | Switch to previous/alternate buffer (`Space 1..9` for tabs) |
| `Space e` / `Ctrl+b` | Toggle the file explorer sidebar (`Enter`/`h`/`l` expand & open) |
| `Ctrl+p` / `F1` / `Space P` | Open the command palette |
| `Space T` | Browse 10 TrueColor themes with live code preview |
| `Space L` | Inspect detected OS/locale & switch keyboard layout (`auto`, `se`, `no`, `de`, `fr`, `es`, `us`, …) |
| `Space k` (or `K` in Vim) | Open syntax-highlighted LSP hover card |
| `Space i` | Toggle LSP inlay hints (`:ih` / `:set inlayhints`) |
| `Space a` / `Space A` | Ask headless CLI agent (`agy`, `claude`, `codex`, `copilot`, `gemini`, custom) / switch agent preset |
| `Space c` / `gcc` | Toggle language-aware line comments (`Space y` / `Space p` for OS clipboard) |

---

## Features

### Code intelligence & LSP

![Live LSP diagnostics wavy undercurl alongside syntax-highlighted hover documentation in Tokyo Night](assets/screenshots/lsp-hover-diagnostics.jpg)

`ded` speaks UTF-16 and UTF-8 LSP over JSON-RPC with versioned `didOpen`/`didChange`/`didSave` sync, stale-completion filtering, full `textEdit` replacement (without duplicating filter characters), and automatic server switching when changing languages across open buffers.

| Language | Syntax Highlighting | Auto-Detected Language Server |
| --- | --- | --- |
| Dunder (`.ddr`) | Full + multi-line state | `dunder lsp` |
| Rust (`.rs`) | Full + multi-line state | `rust-analyzer` |
| C / C++ (`.c/.h/.cpp/.hpp`) | Full + multi-line state | `clangd` |
| TypeScript / JS (`.ts/.tsx/.js/.jsx`) | Full + multi-line state | `typescript-language-server --stdio` |
| Python (`.py`) | Full + multi-line state | `pyright-langserver --stdio` |
| Go (`.go`) | Full + multi-line state | `gopls` |
| JSON, TOML, Markdown, Shell | Full + multi-line state | — |

### Fast workspace navigation & split preview

![Workspace live grep with split-pane syntax-highlighted file preview in Kanagawa Wave](assets/screenshots/split-grep-preview.jpg)

- **Split-pane syntax preview**: When terminal width is `>= 90` columns, `Space f` (Files), `Space b` (Buffers), `Space g` (Live Grep), `Space d` (Diagnostics), `Space s` (Document Symbols), and `gr` (References) open side-by-side with line numbers and a highlighted target line.
- **Buffer & Tab Bar workflows**: Click any tab to switch, click its `×` button (or middle-click) to close, use `Space b` + `Ctrl+d` to close buffers directly from the picker, `Space x` / `:bd` / `:bc` to close current, `Space X` / `:bco` to close others, and `Space Tab` / `Ctrl+^` to toggle the alternate buffer.
- **File Explorer & Git integration**: `Space e` / `Ctrl+b` opens the project tree (marking open/active/dirty files), while the gutter renders live added/modified/deleted diff marks (`▎` / `▁`) and the status bar displays the active `⎇ branch`.

### Native PNG & image viewer

![Native full-resolution PNG rendering inside ded via Kitty Graphics alongside the file explorer](assets/screenshots/image-viewer.jpg)

Opening `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, or `.bmp` loads the asset in a clean read-only viewer without binary noise or LSP overhead:

- **Kitty Graphics (`--images auto` / `kitty`)**: On startup, `ded` runs a fast runtime Kitty Graphics + DA1 probe (`_Gi=31;OK`) and checks **Rex** (`REX_SESSION`/`REX_BLOCK`/`TERM_PROGRAM=Rex`), **Ghostty**, **Kitty**, **WezTerm**, and **Konsole**. Images upload once (`a=T,f=100,t=d,i=<id>`) and re-place on redraws (`a=p,i=<id>`) when toggling sidebars or modals. Non-PNG images auto-convert via `sips` / `magick`.
- **Universal fallback (`--images blocks`)**: Scales and renders aspect-corrected TrueColor `▀` half-blocks so images preview cleanly even over plain SSH or tmux.

### Multi-cursor, Helix & Vim editing

![Multi-cursor selection across multiple lines while live-previewing Dracula in the theme picker](assets/screenshots/theme-picker-multicursor.jpg)

- Add occurrences with `Ctrl+n`, vertical cursors with `C` / `Alt+C` (`Alt+Down`/`Alt+Up`), match all in selection with `s`, split lines with `Alt+s` (`ß`), delimit-split with `S`, align vertically with `&`, and cycle primary cursors with `(`/`)`.
- Every edit (`c`, `d`, `y`, `p`, `P`, `R`, `>`, `<`, `o`, `O`, indent, auto-pairs, line comments, and Insert typing) executes synchronously across every active cursor.

### International keyboards & OS locale detection

![Keyboard Layout and System Locale picker showing live macOS Swedish - Pro auto-detection](assets/screenshots/layout-locale.jpg)

- `ded` reads your OS input source and POSIX locale (`macOS HIToolbox`, `AppleLocale`, `XKB_DEFAULT_LAYOUT`, `setxkbmap`, `localectl`, `LC_ALL`, `LC_CTYPE`, `LANG`) on startup and shows the active code (`SE`, `US`, `NO`, `DE`, `FR`, `ES`, `UK`, `CMK`, `DVK`) in the status bar and welcome screen.
- Switch layouts anytime with `Space L` or `:layout <name>`, and inspect exact OS detection details with `:locale`.

### Startup experience, themes, cursor & ligatures

![ded startup welcome dashboard with gradient ANSI shadow logo, status pills, and quick actions](assets/screenshots/welcome.jpg)

- **10 built-in TrueColor themes** (`Space T` live preview): `Catppuccin Mocha`, `Tokyo Night`, `Gruvbox Dark`, `Kanagawa Wave`, `Nord`, `Rose Pine`, `Dracula`, `One Dark`, `Solarized Dark`, `Catppuccin Latte`.
- **Configurable cursor** (`--cursor`, `:set cursor=...`): `block` (default across modes), `auto` (bar in Insert/Prompt), `bar`, or `underline`.
- **Smart typing ergonomics**: Auto-closing `()` / `[]` / `{}` / `""` with closing skip-over and empty-pair `Backspace` (`:set [no]autopairs`), vertical indent guides (`│`), and system clipboard sync (`Space y` / `Space p`).

---

## Configuration

`ded` works out of the box with zero configuration and persists settings to `~/.config/ded/config.toml` whenever you run `:config save` (or via Command Palette). CLI flags always override config file values for that session.

```toml
keymap = "helix"
theme = "Catppuccin Mocha"
tab_width = 4
line_numbers = true
relative_numbers = false
ligatures = "font"          # "font" | "unicode" | "off"
cursor = "block"            # "block" | "auto" | "bar" | "underline"
keyboard_layout = "auto"    # "auto" | "us" | "se" | "no" | "de" | "fr" | "es" | "uk" | "colemak" | "dvorak"
images = "auto"             # "auto" | "kitty" | "blocks" | "off"
indent_guides = true
auto_pairs = true
lsp = true

[lsp]
enabled = true

[lsp.servers]               # optional: override or disable ("off") LSP per language (auto-detects installed servers in PATH)
python = "basedpyright-langserver --stdio"
cpp = "clangd --background-index"

# Alternatively, configure rich per-project or global LSPs in `lsp.json` — ded automatically
# discovers `.github/lsp.json` (VS Code / Copilot `lspServers` + `fileExtensions`),
# `.vscode/lsp.json`, `.cursor/lsp.json`, `.claude/lsp.json`, `.zed/settings.json` (JSONC `lsp`),
# `.lsp.json`, `lsp.json`, `.ded/lsp.json`, `~/.copilot/lsp-config.json`, `~/.config/zed/settings.json`,
# `~/.config/ded/lsp.json`, and `--lsp-config <path>` (walking up to repo root!).
# Run `:lsp init` for a starter `lsp.json` supporting `command`, `args`, `languages`, `fileExtensions`,
# `cwd`, `root_markers`, `initialization_options`, `settings`, `env`, and `enabled`.
# Multiple LSP servers run concurrently across open buffers of different languages!

[inlay_hints]
enabled = true
types = true
parameters = true
other = true
in_insert = true            # set false to hide hints while typing in Insert mode
padding = true              # honor LSP paddingLeft / paddingRight
max_length = 32             # truncate long hints with '…' (0 = unlimited)
style = "pill"              # "pill" | "ghost" | "plain"

[agent]
provider = "auto"           # "auto" | "agy" | "claude" | "codex" | "copilot" | "gemini" | "custom" | preset name
command = ""                # custom command template ({prompt}, {instruction}, {file}, {lang}, {line}, {selection}, {model})
model = ""                  # optional model override (--model or {model})
timeout_secs = 120          # max generation time in seconds (0 = unlimited)
context_lines = 40          # lines before/after cursor included as context (0 = off)
strip_fences = true         # strip accidental ```lang ... ``` markdown fences

[agent.presets]             # optional: define or override any CLI agent!
ollama = "ollama run qwen2.5-coder:14b"
fast = "claude -p --model haiku --output-format text {prompt}"

[syntax]
enabled = true
bold_keywords = false       # render keywords/control in bold
italic_comments = true      # render comments in italic
italic_keywords = false
# syntax_dir = "~/.config/ded/syntaxes"  # drop-in *.toml language files (also loads .ded/syntaxes/*.toml)

[syntax.extensions]         # optional: override or add extension -> language mappings
h = "cpp"
mdx = "markdown"

[syntax.filenames]          # optional: override or add exact filename -> language mappings
MyTaskfile = "makefile"

[syntax.styles]             # optional: override token styles (bold/italic + #RRGGBB or theme palette color)
keyword = "bold mauve"
comment = "italic #6c7086"

[syntax.languages.cuda]     # optional: define custom languages (supports `extends` inheritance!)
name = "CUDA C++"
extends = "cpp"
extensions = ["cu", "cuh"]
keywords = ["__global__", "__device__", "__host__"]
types = ["dim3", "float4"]
```

Drop-in syntax files in `~/.config/ded/syntaxes/*.toml` or `<project>/.ded/syntaxes/*.toml` are loaded automatically (reload live with `:syntax reload`, or run `:syntax dump <lang>` to inspect any built-in language's TOML definition).

---

## Keybinding Reference

<details>
<summary>CLI Options</summary>

| Flag | Description |
| --- | --- |
| `-k`, `--keymap <vim\|helix>` | Initial keymap (`vim` default, or `config.toml`) |
| `--vim` / `--helix` | Start directly in Vim or Helix mode |
| `--theme <name>` | Initial color theme (`mocha`, `tokyo`, `gruvbox`, `kanagawa`, `nord`, `rose`, `dracula`, `onedark`, `solarized`, `latte`) |
| `--ligatures <font\|unicode\|off>` | Ligature rendering mode (`font`, `unicode`, `off`) |
| `--cursor <block\|auto\|bar\|underline>` | Cursor shape (`block` default) |
| `--layout <name>` | Keyboard layout (`auto`, `us`, `se`, `no`, `de`, `fr`, `es`, `uk`, `colemak`, `dvorak`) |
| `--images <auto\|kitty\|blocks\|off>` | Image viewer protocol (`auto` probes Kitty Graphics, else half-blocks) |
| `--inlay-hints <on\|off\|pill\|ghost\|plain>` | LSP inlay hints mode/style (`pill` default) |
| `--no-inlay-hints` | Disable LSP inlay hints |
| `--agent <name>` | Active headless CLI agent (`auto`, `agy`, `claude`, `codex`, `copilot`, `gemini`, `custom`, or preset) |
| `--agent-cmd <command>` | Custom headless CLI agent command template |
| `--agent-model <model>` | Optional model override passed to the CLI agent |
| `--syntax <lang\|off>` | Override buffer language or disable syntax highlighting |
| `--no-syntax` | Disable syntax highlighting |
| `--syntax-dir <path>` | Directory containing custom `*.toml` syntax definitions |
| `--lsp <command>` | Override LSP server command |
| `--lsp-config <path>` | Load an additional `lsp.json` configuration file |
| `--no-lsp` | Disable Language Server integration |
| `--update` / `ded update` | Self-update `ded` from the latest GitHub Release (with SHA-256 verification) |
| `--check-update` / `ded update --check` | Check if a newer GitHub Release is available |
| `-V`, `--version` | Print version and exit |
| `-h`, `--help` | Print CLI help and exit |

</details>

<details>
<summary>Leader, Multi-Cursor, Vim, Helix & International Layout Shortcuts</summary>

#### Shared & Leader (`Space`)
- `Ctrl+s` — Save buffer
- `Ctrl+o` / `Ctrl+i` — Jump list backward / forward
- `Ctrl+^` / `Space Tab` — Switch to previous/alternate buffer
- `Ctrl+Space` (Insert) — Trigger LSP completion (auto-triggers on `.`, `:`, and 2+ identifier chars)
- `Space e` / `Ctrl+b` — Toggle File Explorer sidebar
- `Ctrl+p` / `F1` / `Space P` — Command Palette
- `Space f` / `Space g` / `Space b` — Files picker / Workspace Live Grep / Buffers picker (`Ctrl+d` closes)
- `Space x` / `Space X` / `Space n` — Close current buffer / close other buffers / new scratch buffer
- `Space 1..9` / `Alt+1..9` — Jump directly to tab 1..9
- `Space q` — Quit editor
- `Space c` / `gcc` (Vim) / `Ctrl+c` (Helix) — Toggle language-aware line comments
- `Space y` / `Space p` — Copy to / paste from OS clipboard (`pbcopy`/`pbpaste`, `wl-copy`/`xclip`)
- `Space d` / `Space s` — Diagnostics picker / Document symbols picker
- `Space T` / `Space L` — Live-preview Theme picker / Keyboard Layout & Locale picker
- `Space k` (or `K`) / `Space i` / `Space =` — LSP hover / toggle inlay hints / format document
- `Space a` / `Space A` — Ask headless CLI agent (inserts at cursor or replaces selection; `Esc` cancels) / switch CLI agent preset
- `Space /` / `Space w` — Search forward (live match preview) / save buffer
- `[d` / `]d` (or `åd` / `äd`) — Previous / next diagnostic
- `[b` / `]b` (or `åb` / `äb`) — Previous / next buffer

#### Multi-Cursor (Helix & Vim)
- `Ctrl+n` — Select word under cursor, then add next matching occurrence
- `C` / `Alt+C` (or `Alt+Down` / `Alt+Up`) — Add cursor below / above
- `s` / `S` / `Alt+s` (macOS `ß`) — Select matches inside selections / split on delimiter / split lines
- `(` / `)` — Cycle primary cursor backward / forward
- `,` / `Alt+,` (`≤`) — Keep only primary cursor / remove primary cursor
- `&` / `_` — Align selections vertically / trim surrounding whitespace

#### International ISO Normalization (Normal / Visual / Select)
- **Swedish (`se`)**: `ö` → `;`, `Ö` → flip, `å` → `[`, `ä` → `]`, macOS Option (`∂`, `ç`, `Ç`, `ß`, `…`, `≤`)
- **Norwegian/Danish (`no`)**: `ø` → `;`, `Ø` → flip, `å` → `[`, `æ` → `]`
- **German (`de`)**: `ö` → `;`, `Ö` → flip, `ü` → `[`, `ä` → `]`
- **French (`fr`)**: `ù` → `;`, `^` → `[`, `$` → `]`
- **Spanish (`es`)**: `ñ` → `;`, `Ñ` → flip, `´` → `[`, `+` → `]`

#### Vim Highlights
- Motions: `h/j/k/l`, `w/W/b/B/e/E`, `0/^/$`, `gg/G`, `%`, `{/}`, `f/F/t/T` + `;`/`,`
- Operators: `d`, `c`, `y`, `>`, `<` + motions, doubled (`dd/cc/yy/>>/<<`), text objects (`iw/aw/i"/a"/i(/a{/i[`), `gcc`
- Modes & Actions: `v`, `V`, `i/I/a/A/o/O`, `u`/`Ctrl+r`, `/`/`?`/`n`/`N`/`*`, `K`, `gw` (jump to word), `gd`, `gr`, `gt`, `gT`

#### Helix Highlights
- Selection-first motions: `h/j/k/l`, `w/W/b/B/e/E`, `f/F/t/T`, `x`/`X`, `v` (Select extend)
- Actions: `d` / `Alt+d`, `c` / `Alt+c`, `y`, `p`/`P`, `R`, `r<ch>`, `;` (`ö`), `Alt+;` (`Ö`/`…`), `u`/`U`
- Goto (`g`): `gg`, `ge`, `gh`, `gl`, `gs`, `gw` (jump to word), `gd`, `gr`, `gn`, `gp`  |  Match (`m`): `mm`, `mi<obj>`, `ma<obj>`

</details>

<details>
<summary>Ex Commands</summary>

`:w [path]`, `:wa`, `:q`, `:q!`, `:qa`, `:wq`, `:wqa`, `:x`, `:e <file[:line[:col]]>`, `:new`, `:bn`, `:bp`, `:b#`, `:bd [N]`, `:bc [N]`, `:bco`, `:bca`, `:noh`, `:tree`, `:grep [query]`, `:palette`, `:comment`, `:clip`, `:config save`, `:keymap vim|helix`, `:theme [name]`, `:lang [name]`, `:ft [name]`, `:syntax [on|off|toggle|reload|info|list|dump [lang]|bold-keywords|italic-comments|italic-keywords]`, `:layout [name]`, `:locale`, `:fmt`, `:diag`, `:sym`, `:lsp [restart [all]|stop [all]|reload|running|servers|init|info|set <lang> <cmd>]`, `:update [check|force]`, `:ih [on|off|toggle|refresh|info|style|types|params|other|insert|padding|maxlen]`, `:ai <prompt>`, `:agent [use|picker|cmd|model|stop|info|<prompt>]`, `:set ligatures=font|unicode|off`, `:set cursor=block|auto|bar|underline`, `:set layout=<name>`, `:set images=auto|kitty|blocks|off`, `:set [no]syntax`, `:set syntax=<lang|on|off|toggle>`, `:set ft=<lang>`, `:set [no]inlayhints`, `:set inlayhints=pill|ghost|plain|off`, `:set inlayhintmaxlen=N`, `:set agent=<name>`, `:set agentcmd=<cmd>`, `:set agentmodel=<m>`, `:set agenttimeout=N`, `:set agentcontext=N`, `:set [no]agentstripfences`, `:set [no]indentguides`, `:set [no]autopairs`, `:set [no]number`, `:set [no]relativenumber`, `:set tabwidth=N`, `:help`

</details>

---

## Development

`ded` is written purely in Dunder (`2.6.0`) with an acyclic module structure:

| Module | Responsibility |
| --- | --- |
| [`src/main.ddr`](src/main.ddr) | CLI flags, config merge, event/LSP/render loop |
| [`src/editor.ddr`](src/editor.ddr) | Editor state, pickers, explorer, grep, completions, Ex commands |
| [`src/render.ddr`](src/render.ddr) | Coalesced `Pen` ANSI renderer, ligatures, undercurls, overlays, image viewport |
| [`src/buffer.ddr`](src/buffer.ddr) | UTF-8 & UTF-16 buffer, undo/redo, multi-cursor selections & edits |
| [`src/lsp.ddr`](src/lsp.ddr) | Multi-LSP `LspManager` (concurrent servers across buffers), `lsp.json` loader (`initializationOptions`, `settings`, `workspace/configuration`, `env`, `root_markers`), PATH auto-discovery (45+ languages) |
| [`src/updater.ddr`](src/updater.ddr) | GitHub Releases self-updater (`ded update`, `:update`) with semver check, SHA-256 verification & atomic binary replacement |
| [`src/agent.ddr`](src/agent.ddr) | Headless CLI agent presets (`agy`, `claude`, `codex`, `copilot`, `gemini`, custom), template engine & async runner |
| [`src/highlight.ddr`](src/highlight.ddr) / [`src/syntax_defs.ddr`](src/syntax_defs.ddr) | Configurable `SyntaxRegistry`, TOML drop-in loader, style overrides & 11 incremental lexers for 60+ languages (incl. Markdown embedded code fences) |
| [`src/keymap_vim.ddr`](src/keymap_vim.ddr) / [`src/keymap_helix.ddr`](src/keymap_helix.ddr) | Vim & Helix modal keymaps + dispatch ([`src/dispatch.ddr`](src/dispatch.ddr)) |
| [`src/theme.ddr`](src/theme.ddr) | 10 TrueColor themes & live theme metadata |
| [`src/layout.ddr`](src/layout.ddr) | OS keyboard layout & system locale detection + ISO normalization |
| [`src/image.ddr`](src/image.ddr) | Runtime Kitty Graphics probe, PNG/BMP decoders, Base64, half-block raster |
| [`src/git.ddr`](src/git.ddr) | Git branch detection & unified diff gutter parser |
| [`src/config.ddr`](src/config.ddr) | Persistent `~/.config/ded/config.toml` parser & serializer |
| [`src/term.ddr`](src/term.ddr) | Raw mode, Kitty/DA1 probe, SGR mouse, ESC timeout & input decoder |

Run formatting, static checks, and all 22 unit/integration tests (including live `dunder lsp`):

```sh
dunder fmt --check
dunder check --agent --diagnostics-only
dunder test
```
