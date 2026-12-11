<p align="center">
  <img src="assets/cover.png" alt="ded — Terminal-First Modal Code Editor" width="100%" />
</p>

# ded

A terminal-first modal code editor written in **Dunder** (`2.6.0`), featuring syntax highlighting, built-in Language Server Protocol (LSP) integration, dual **Vim** + **Helix** keybindings (with first-class **Swedish keyboard** support), **multi-cursor** editing, **10 TrueColor themes** with live preview, **File Explorer sidebar**, **Command Palette**, **Live Workspace Grep** with split-pane code preview, **Git branch & gutter diffs**, **coalesced ANSI rendering with font/Unicode ligatures**, and persistent `~/.config/ded/config.toml` settings.

## Build & Install

```sh
dunder build -o build/ded
# Or install onto PATH:
dunder install
```

## Usage

```sh
ded [OPTIONS] [FILE ...]
```

### CLI Options

| Flag | Description |
| --- | --- |
| `-k`, `--keymap <vim\|helix>` | Initial keymap (`vim` default) |
| `--vim` / `--helix` | Start directly in Vim or Helix mode |
| `--theme <name>` | Initial color theme (e.g. `mocha`, `tokyo`, `gruvbox`, `kanagawa`, `nord`, `rose`, `dracula`, `onedark`, `solarized`, `latte`) |
| `--ligatures <font\|unicode\|off>` | Ligature mode: `font` (unbroken HarfBuzz runs), `unicode` (`→` `⇒` `≠` `≤` `≥` `≡` `∷` `∧` `∨`), or `off` |
| `--cursor <block\|auto\|bar\|underline>` | Cursor shape (`block` default; `auto` switches to bar in Insert) |
| `--layout <auto\|us\|se\|no\|de\|fr\|es\|uk\|colemak\|dvorak>` | Keyboard layout & locale detection (`auto` default via macOS HIToolbox / Linux XKB / `LANG`) |
| `--images <auto\|kitty\|blocks\|off>` | Native PNG/image viewer (`auto` uses Kitty Graphics when supported, else TrueColor `▀` half-blocks) |
| `--lsp <command>` | Override LSP server command |
| `--no-lsp` | Disable Language Server integration |
| `-V`, `--version` | Show version |
| `-h`, `--help` | Show CLI help |

## DX, Layout & Ligatures

- **Coalesced ANSI Renderer & Ligatures**: State-tracked `Pen` only emits SGR diffs, cutting frame output and keeping adjacent ASCII operators intact for terminal **font ligatures** (`--ligatures font`), or switching cleanly to column-exact **Unicode ligatures** (`->` `→ `, `=>` `⇒ `, `!=` `≠ `, `<=` `≤ `, `>=` `≥ `, `==` `≡ `, `::` `∷ `, `&&` `∧ `, `||` `∨ ` via `--ligatures unicode` or `:set ligatures=unicode`).
- **File Explorer Sidebar (`Space e` / `Ctrl+b`)**: Collapsible tree sidebar with expand/collapse (`Enter`/`l`/`h`/`Space`), quick open, and mouse click support.
- **Command Palette (`Ctrl+p` / `F1` / `Space P`)**: Fuzzy action launcher for switching themes, keymaps, ligature modes, saving config, formatting, and more.
- **Live Grep & Split-Pane Code Preview (`Space g`, `Space f`)**: Workspace text search and fuzzy file picker with side-by-side syntax-highlighted preview and focus line highlighting.
- **Git Branch & Diff Gutter**: Shows current `⎇ branch` in the statusline and live `▎` / `▁` added/modified/deleted gutter marks.
- **Native Terminal Image Viewer (`--images auto|kitty|blocks`)**: Open `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, and `.bmp` directly inside `ded` — automatically uses **Kitty Graphics** in Kitty / Ghostty / WezTerm, or renders crisp TrueColor **`▀` half-blocks** in any terminal.
- **Cross-Platform Keyboard Layouts & Locale (`Space L` / `:layout` / `:locale`)**: Automatically inspects OS input source & locale (macOS `HIToolbox`/`AppleLocale`, Linux `XKB`/`localectl`, `LC_CTYPE`/`LANG`) and normalizes locale ISO keys (`se`, `no`, `de`, `fr`, `es`, `uk`, `colemak`, `dvorak`).
- **Indent Guides, Auto-Pairs & Line Comments**: Smart `()`/`[]`/`{}`/`""` auto-closing/skip-over/backspace cleanup, vertical indent guides (`│`), language-aware `Space c` / `gcc` / `Ctrl+c` commenting, system clipboard (`Space y` / `Space p`), and persistent `~/.config/ded/config.toml` (`:config save`).

## Themes & Live-Preview Picker

Open the Theme Picker anytime with `Space T` or `:theme`. As you navigate up/down or fuzzy-filter, the editor updates live on the left so you can preview themes in real time (`Enter` keeps, `Esc` cancels).

Included themes:
`Catppuccin Mocha` · `Tokyo Night` · `Gruvbox Dark` · `Kanagawa Wave` · `Nord` · `Rose Pine` · `Dracula` · `One Dark` · `Solarized Dark` · `Catppuccin Latte`

## Keymaps (`--vim` / `--helix`, `:keymap`, or `config.toml`)

### Shared & Leader (`Space`)

- `Ctrl+s` — Save buffer
- `Ctrl+o` / `Ctrl+i` — Jump list backward / forward
- `Ctrl+Space` (Insert) — Trigger LSP completion (auto-triggers on `.` and `:`)
- `Space e` (or `Ctrl+b`) — Toggle File Explorer sidebar
- `Ctrl+p` / `F1` / `Space P` — Command Palette
- `Space f` — Fuzzy file picker (with split preview)
- `Space g` — Live workspace grep (with split preview)
- `Space b` — Open buffer picker
- `Space c` / `gcc` (Vim) / `Ctrl+c` (Helix) — Toggle language-aware line comments
- `Space y` / `Space p` — Copy to / paste from system clipboard
- `Space d` — Workspace diagnostics picker
- `Space s` — LSP document symbols picker
- `Space T` — Live-preview **Theme Picker**
- `Space L` (or `:layout` / `:locale`) — **Keyboard Layout & System Locale** picker
- `Space k` (or `K`) — LSP hover popup
- `Space =` — LSP format document
- `Space /` — Search forward
- `Space w` — Save buffer
- `[d` / `]d` (or `åd` / `äd`) — Previous / next diagnostic
- `[b` / `]b` (or `åb` / `äb`) — Previous / next buffer

### Multi-Cursor (Helix & Vim)

- `Ctrl+n` — Select word under cursor, then add next matching occurrence
- `C` / `Alt+C` (or `Alt+Down` / `Alt+Up`) — Add cursor below / above
- `s` — Select all matches inside current selections (or whole file)
- `S` — Split current selections on delimiter
- `Alt+s` (or macOS `ß`) — Split multi-line selection into one cursor per line
- `(` / `)` — Cycle primary selection backward / forward
- `,` / `Alt+,` — Keep only primary cursor / remove primary cursor
- `&` / `_` — Align selections vertically / trim surrounding whitespace
- Per-cursor yank/paste (`y`/`p`/`P`/`R`), `o`/`O`, `>`/`<`, `~`, and Insert `Home`/`End`/`Ctrl+w` all operate across every cursor

### Swedish Keyboard Support (Helix & Vim)

Works directly on Swedish ISO keyboards (both with and without macOS Option-as-Meta):
- `ö` → `;` (collapse selections to cursor)
- `Ö` → `Alt+;` (flip selection anchor & head)
- `å` → `[` (e.g. `åd` prev diagnostic, `åb` prev buffer)
- `ä` → `]` (e.g. `äd` next diagnostic, `äb` next buffer)
- `Space /` → search forward (without needing `Shift+7`)
- macOS Option-composed aliases: `∂` (`Alt+d`), `ç` (`Alt+c`), `Ç` (`Alt+C`), `ß` (`Alt+s`), `…` (`Alt+;`), `≤` (`Alt+,`)

### Vim Mode

- Motions: `h/j/k/l`, `w/W/b/B/e/E`, `0/^/$`, `gg/G`, `%`, `{/}`, `f/F/t/T` + `;`/`,`
- Operators: `d`, `c`, `y`, `>`, `<` with motions, doubled (`dd/cc/yy/>>/<<`), and text objects (`iw/aw/i"/a"/i(/a{/i[`)
- Visual (`v`, `V`), Multi-cursor (`Ctrl+n`, `Alt+Down/Up`), Insert (`i/I/a/A/o/O`), Undo/Redo (`u` / `Ctrl+r`), Search (`/`, `?`, `n`, `N`, `*`), Hover (`K`), Goto (`gd`, `gr`, `gt`, `gT`)

### Helix Mode (Selection-First & Multi-Cursor)

- Selection-first motions: `w/W`, `b/B`, `e/E`, `f/F/t/T`, `x`/`X` (line select & extend), `v` (toggle Select mode)
- Edits: `d` / `Alt+d`, `c` / `Alt+c`, `y`, `p`/`P`, `R`, `r<ch>`, `i/a/I/A/o/O`, `u`/`U`
- Goto (`g`): `gg`, `ge`, `gh`, `gl`, `gs`, `gd`, `gr`, `gn`, `gp`
- Match (`m`): `mm`, `mi<obj>`, `ma<obj>`

### Ex Commands

`:w`, `:q`, `:q!`, `:wq`, `:x`, `:e <file>`, `:new`, `:bn`, `:bp`, `:bd`, `:tree`, `:grep [query]`, `:palette`, `:comment`, `:clip`, `:config save`, `:keymap vim|helix`, `:theme [name]`, `:fmt`, `:diag`, `:sym`, `:lsp [restart|stop|info]`, `:set ligatures=font|unicode|off|cursor=block|auto|bar|underline|layout=auto|se|no|de|fr|es|uk|us|images=auto|kitty|blocks|off|[no]indentguides|[no]autopairs|[no]number|[no]relativenumber|tabwidth=N`, `:layout [name]`, `:locale`, `:help`

## Language Servers & Syntax Highlighting

- **Syntax highlighting (TrueColor + incremental multi-line cache)**: Dunder (`.ddr`), Rust (`.rs`), C/C++ (`.c/.h/.cpp/.hpp`), TypeScript/JavaScript (`.ts/.tsx/.js/.jsx`), Python (`.py`), Go (`.go`), JSON, TOML, Markdown, Shell.
- **LSP auto-detection**: `dunder lsp` (Dunder), `rust-analyzer` (Rust), `clangd` (C/C++), `typescript-language-server --stdio` (TS/JS), `pyright-langserver --stdio` (Python), `gopls` (Go).
