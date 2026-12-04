# de

`de` is a tiny inline directory explorer and navigator. It shows the current
directory, lets you walk into or out of folders, and changes the shell's working
directory only when you confirm.

![Navigating directories with de](demo/de.gif)

At normal terminal widths, the left pane lists the current directory. The right
pane previews the highlighted directory or file. Below 58 columns, `de` shows
one pane. Press `v` on a file to use the full-width inline viewer at any width.
Directory listings show modification times when enough space is available.

Press `e` to edit a regular UTF-8 file with the built-in editor.
Press `o` to open a file in its default application.
`de` has no file delete, rename, or copy commands.

## What's new in v0.11.0

- Press `/` to filter immediate child names without scanning other folders or file contents.
- Press `Ctrl-R` to switch between local and recursive search while keeping the query.
- Press `Shift+Tab` to select `Names`, `Content`, or `Both`; content search enables recursion.
- Browse folders without leaving search. Each folder change clears the query but keeps the search settings.
- Recursive search skips common dependency and generated directories. Configure `[search].exclude_dirs`, or press `Ctrl-X` to include them.
- Press `Alt+.` to toggle hidden files independently of directory exclusions.
- Startup fuzzy lookup remains recursive and still requires an explicit selection.

See the [v0.11.0 release notes](https://github.com/reyamira/de/releases/tag/v0.11.0).

## What's new in v0.10.0

- Open an existing file directly with `de PATH`, including an explicit hidden file.
- Use an argument that names no existing path for interactive fuzzy lookup below the current directory.
- Search names with fuzzy matching while content search and viewer find stay literal.
- Rank exact names first, then substrings, then other fuzzy matches, with original matched characters highlighted.
- Library callers constructing `SearchHit` must supply its new `name_rank` and `name_ranges` fields.

See the [v0.10.0 release notes](https://github.com/reyamira/de/releases/tag/v0.10.0).

## What's new in v0.7.0

- Press `f` in the file viewer to use every terminal row, or to restore its normal inline size.
- Viewer expansion keeps the reading position, subject to the new scroll limit, and resets when the viewer closes.
- Browser search offers `Both`, `Files & folders`, and `Content` scopes. Press `Shift+Tab` to change scope without clearing the query.
- Search groups matching source lines under one filename. Headers show line counts, and the footer separates name, line, and content-file counts.
- Search keeps the query at the top and shows only the active mode beside `Shift+Tab` in the footer.
- A full-row selection now stays distinct from underlined query matches.
- Search navigation stays within the filtered results. Press `Escape` before browsing folders; `Enter` still chooses or opens a result.

See the [v0.7.0 release notes](https://github.com/reyamira/de/releases/tag/v0.7.0).

## What's new in v0.6.0

- Mermaid diagrams and charts fit the rendered content width and reflow on resize.
- Press `e` for live syntax colors in the preview pane or full-width viewer. The editor supports undo, redo, and explicit save.
- Source views show original line numbers; wrapped continuation rows keep the same source identity.
- Viewer text supports drag selection and `y` copying through the terminal clipboard.
- In the viewer, `/` finds text, `n`/`N` moves between matches, and `Escape` cancels the find prompt.
- Mouse wheel and scrollbar scrolling now work in the editor without moving the caret.
- `/` searches names and text contents below the current folder. `Escape` restores the starting selection.
- Navigation change: `Enter` now accepts the selected folder, rather than the displayed folder, or views the selected file. `Ctrl-G` accepts the displayed folder.

See the [v0.6.0 release notes](https://github.com/reyamira/de/releases/tag/v0.6.0).

## What's new in v0.5.0

- `de theme edit` provides interactive editing, inherited values, input guidance,
  and safe save/cancel behavior. Built-in themes save as named custom copies.
- Separate palettes control interface, syntax, Markdown source, and rendered colors.
- Rendered Markdown supports local body, heading, and code fonts, configurable sizes,
  heading scale, line spacing, and page padding.
- Complete Browser, Source, and Rendered Markdown samples demonstrate every theme role.
  Tab cycles the editor's right panel without hiding the settings.
- Long values and theme names have visible carets and horizontal scrolling.

See the [v0.5.0 release notes](https://github.com/reyamira/de/releases/tag/v0.5.0)
and [release history](https://github.com/reyamira/de/releases) for changes between versions.

## Install

Install from crates.io with Cargo (the package is named `de-cli`, but the
installed command is `de`):

```sh
cargo install de-cli --locked
```

> `--locked` tells Cargo to use the exact dependency versions in the published
`Cargo.lock`—the same versions tested for this release—instead of resolving
newer compatible versions. It is optional, but makes the install reproducible.

Prebuilt archives for Linux and macOS on x86-64 and ARM64 are available from
[GitHub Releases](https://github.com/reyamira/de/releases). Each archive includes
`de`, this README, the MIT license, and grammar licenses and attribution files.
SHA-256 checksums accompany the archives. Extract the archive, then place `de`
somewhere on your `PATH`.

### Or Build from source

```sh
cargo build --release
export PATH="$PWD/target/release:$PATH"
de
```

### Shell integration

The `de` executable cannot change its parent shell's working directory by
itself. `de init <shell>` prints a small wrapper function to stdout; it does not
modify your shell configuration. The commands below evaluate that function in
your current shell. Add the same command to the listed startup file to enable
`de` in future shells.

#### Bash

Run now, then add the same line to `~/.bashrc`:

```bash
eval "$(command de init bash)"
```

#### Zsh

Run now, then add the same line to `~/.zshrc`:

```zsh
eval "$(command de init zsh)"
```

#### Fish

Run now, then add the same line to `~/.config/fish/config.fish`:

```fish
command de init fish | source
```

`eval` and `source` load the generated wrapper into the current shell. The
`command de` calls explicitly invoke the executable even after that wrapper is
defined. The wrapper captures the directory printed by the executable and then
asks the parent shell to `cd` there.

## Usage

```sh
de
de path/to/folder
de path/to/file.rs
de .env
de partial-name
```

With no argument, `de` browses the current directory.
An exact existing path always wins over fuzzy lookup.
An existing directory opens in the browser.
An existing file opens in the inline viewer, including an explicitly named hidden file.
From this viewer, `Escape` returns to the parent directory with the file selected.
Direct file startup does not bypass the editor's file safety rules, including its rejection of symbolic links.
`init`, `theme`, `config`, and `languages` remain subcommands.
Use `de -- config` to treat `config` as a path or fuzzy query.

If the argument does not name an existing path, `de` starts interactive fuzzy lookup below the current directory.
Lookup starts in recursive `Names` mode and always requires a selection, even for one result.
`Enter` chooses a selected folder or opens a selected file.
From that file viewer, `Escape` returns to the lookup results.
In startup lookup, `Escape` exits without changing the shell's working directory.
Lookup uses no global index and keeps the search policies and limits below.

## Controls

| Key | Action |
| --- | --- |
| `Up` / `Down`, `j` / `k` | Select an entry |
| `PageUp` / `PageDown` | Jump one visible page through the entries |
| `Right`, `l`, `Tab` | Make the previewed directory current |
| `Left`, `h`, `Backspace` | Go to the parent directory |
| `/` | Filter immediate child names in the current folder |
| `Ctrl-R` (search) | Toggle local / recursive depth, keeping the query |
| `Shift+Tab` (search) | Cycle `Names`, `Content`, `Both`; selecting content enables recursive search |
| `Ctrl-X` (search) | Include / exclude configured dependency and generated directories |
| `Alt+.` (search) | Toggle hidden files independently of recursive directory exclusions |
| `Up` / `Down`, `PageUp` / `PageDown`, `Home` / `End` (search) | Select filtered results |
| `Left`, `Right`, `Tab` (search) | Browse folders without leaving search; clear the query after navigation |
| `Enter` (search) | Enter the selected folder or view a file; startup lookup still chooses a folder |
| `s` | Toggle sorting by name or modification time |
| `Shift+S` | Toggle ascending or descending order |
| `v` | View the highlighted file inline |
| `f` (viewer) | Toggle normal inline and full terminal size |
| `e` (picker or viewer) | Edit the original file inline |
| `Ctrl-S` (editor) | Save the file |
| `Escape`, `Ctrl-Q` (editor) | Return; choose Save, Discard, or Cancel for changed text |
| `m` (Markdown/SVG viewer) | Toggle original source and rendered view |
| `R` (plain text viewer) | Toggle raw and reading layouts |
| `/` (viewer) | Find literal text in the current file |
| `n`, `N` (viewer) | Move to the next or previous match |
| `y` (viewer) | Send selected text to the terminal clipboard |
| `o` | Open the highlighted file with its default application |
| `Enter` | Choose the highlighted folder, or view the highlighted file |
| `Ctrl-G` | Choose the current header folder, including an empty folder |
| `.` | Toggle hidden entries |
| `w` | Save the current hidden and sort settings as defaults |
| `r` | Refresh |
| `Escape`, `q`, `Ctrl-C` | Cancel without changing directory |

`Enter` chooses the highlighted folder and exits.
`Right`, `Tab`, or `l` browses into that folder without exiting.
`Ctrl-G` chooses the folder in the header.
If nothing is selected, `Enter` does not exit.

Press `o` on a file to open it with the operating system's default application.
On Linux, `de` uses `xdg-open`; on macOS, it uses `open`. Opening a file exits
the picker without changing the shell's working directory. Directories continue
to use the navigation controls above.

### File previews

The right pane previews Markdown source, JSON, source code, plain text, and
supported images, including static SVG. Press `v` for the full-width viewer.
For Markdown or SVG, press `m` to switch between the rendered view and highlighted source.
Use arrows or `j`/`k` to scroll. Press `Escape` or `q` to return to the same selection.
Press `f` to use the full terminal height.
Press `f` again to restore the normal inline size.

The [viewer guide](docs/viewer.md) covers supported formats, controls, graphics
requirements, Markdown rendering, and size limits.

### Local filtering and recursive search

Press `/` to filter the current folder's immediate child names.
Local filtering matches basenames, not parent paths or file contents.
It uses the visible browser listing, including ignored and generated folders.
It does not start a recursive scan.
Names use case-insensitive fuzzy matching, with exact matches before substrings and other fuzzy matches.
Highlights mark the original matched characters, including nonadjacent characters in UTF-8 names.

`Right`, `Tab`, and `Enter` enter the selected folder without leaving search.
`Left` opens the parent, including when no results match.
Each successful folder change clears the query and shows that folder's immediate children.
The depth, content choice, and directory-exclusion override stay unchanged.
This lets each query narrow the next level without hiding all its children.
`Escape` removes the filter in the current folder.
Without navigation, it restores the selection from before search.
`Ctrl-G` chooses the current folder.
Startup fuzzy lookup remains recursive `Names`; its `Enter` chooses a folder, and `Escape` cancels lookup.

Press `Ctrl-R` to switch between local filtering and recursive search without clearing the query.
Recursive `Names` matches the full relative path, including parent directory names.
Press `Shift+Tab` to cycle `Names`, `Content`, and `Both`.
Selecting `Content` or `Both` explicitly enables recursive search.
Returning to local depth always selects `Names`.
Each new `/` search starts with local `Names` and the directory-exclusion override off.
Content matching and in-file viewer find use literal, case-insensitive text, not fuzzy matching or regular expressions.

Recursive search prunes these directory basenames before descent:
`node_modules`, `target`, `dist`, `build`, `.git`, `.venv`, and `__pycache__`.
To replace that list, add this section to `config.toml` with `de config edit`:

```toml
[search]
exclude_dirs = ["node_modules", "target", "dist", "build", ".git", ".venv", "__pycache__"]
```

Names are exact, case-sensitive directory basenames at any depth, not paths or glob patterns.
An empty list disables these directory exclusions.
`Ctrl-X` temporarily includes excluded directories; the footer shows `extras:on`.
This override does not bypass `.gitignore`, `.ignore`, or the hidden-file setting.
`Alt+.` changes hidden-file visibility separately.
Normal browsing and local filtering still reach excluded folders.
An explicitly opened search root is never pruned, even when its basename is excluded.

Recursive search uses one cancellable background worker, with no global index.
It does not follow directory symlinks or read symlink contents.
It skips binary, non-UTF-8, and oversized text contents without hiding matching names.
Results group matching source lines under one filename, with matching line counts when space permits.
The viewer opens content results at the exact source match.
Visible Markdown text opens rendered; hidden syntax and SVG matches open source.
From the viewer, `Escape` first returns to search.
To edit a result, press `Enter`, then `e`.
The footer shows depth, kind, inclusion override, and their controls.
It adds counts and progress when space permits and retains the result-limit warning.
See the [viewer guide](docs/viewer.md) for search limits and editor safety rules.

### Sorting

Name sorting is case-insensitive and alphabetical. Sort criterion and direction
are independent, so modification time can show either oldest or newest first.
Directories remain grouped above files in every mode, and the selected sort
carries into the preview pane and navigated directories.

## Configuration

Run `de config` to change settings with a live preview, or run `de theme` to
choose a theme. Run `de theme edit` to edit a theme with an interactive preview.
Press `w` in the picker to save the current hidden and sort settings as defaults.

In `de theme`, use the arrows or `h`/`j`/`k`/`l` to change themes.
Press `Tab` to cycle through the browser, Markdown source, and rendered Markdown samples.
In a Markdown sample, press `m` to switch between source and rendered views.
Use Page Up and Page Down to see examples below the visible area.
Press Enter to save the selected theme, or Esc to cancel.
The sample uses no file in your workspace.

In `de theme edit [NAME]`, use `Up`/`Down` to select a field and `Enter` to
edit it. Press `r` to reset it to the inherited value. An empty edit accepts
inheritance. Inherited fields show their actual values; accepting an unchanged
value keeps inheritance.

Press `Tab` to cycle the right panel through Browser, Markdown source, and
rendered Markdown. The fields keep focus. Use `PageUp`/`PageDown` to see
examples below the visible area. Narrow terminals hide the previews. Press `s`
to save, or `Escape` to cancel. The [configuration guide](docs/configuration.md#themes)
has more details.

The [configuration guide](docs/configuration.md) covers file locations, editing,
defaults, themes, and date and time formats.

## Development and releases

See the [development guide](docs/development.md) for dependencies, checks, demo
replay, and the stdout protocol. Maintainers can use the
[release checklist](docs/releasing.md).
