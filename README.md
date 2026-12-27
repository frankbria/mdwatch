# mdwatch

> Watch a markdown file in your terminal as it's being written.

mdwatch is a small terminal viewer for markdown files that grow over time, built with
[Textual](https://textual.textualize.io/). Point it at a file and it renders each new
block as it's appended (headers, notes, code, captured output, image references) and
keeps the newest content in view. It was made for following
[showboat](https://github.com/simonw/showboat) demos live, where an agent builds a demo
document step by step, but it works for any process that appends markdown to a file.

mdwatch is early (v0.1.0) and deliberately narrow: it renders appended blocks, not a
whole markdown document. See [Limitations](#limitations).

![mdwatch showing a demo document: a header, an ISO timestamp, a note, bash code blocks with captured output panels, an image placeholder and a horizontal rule, with the LIVE status bar at the bottom](docs/images/mdwatch-demo.svg)

<sub>A headless render of mdwatch 0.1.0 (Textual's own screenshot) on a short demo file
built from real command output.</sub>

## Quick start

Requires Python 3.12 or later and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/frankbria/mdwatch.git
cd mdwatch
uv tool install .        # puts `mdwatch` on your PATH

mdwatch demo.md
```

To try it without installing, run `uv sync` and then `uv run mdwatch demo.md` from the
clone.

To see it work, run the included simulation in a second terminal. It writes a demo file
one block at a time, a few seconds apart:

```bash
# Terminal 1
mdwatch /tmp/test-demo.md

# Terminal 2 (from the clone)
./scripts/simulate_demo.sh /tmp/test-demo.md
```

If the file doesn't exist yet, mdwatch prints `Waiting for <file> to be created...` and
opens as soon as it appears.

## Usage

```text
Usage: mdwatch [OPTIONS] FILE

  Watch a markdown file live as it's being written.

Options:
  --no-follow  Don't auto-scroll to new content
  --help       Show this message and exit.
```

By default mdwatch follows the file: each new block scrolls into view and the status bar
shows **LIVE**. Press `f` or `g` to pause following (**PAUSED**) and read back; `f` or
`G` picks it up again. `--no-follow` starts paused.

### Keys

| Key | Action |
|-----|--------|
| `f` | Toggle follow mode (auto-scroll) |
| `g` | Jump to top (pauses following) |
| `G` | Jump to bottom (resumes following) |
| `o` | Open the most recent image in the file with `xdg-open` |
| `q` | Quit |

The status bar also shows the file name, the number of blocks rendered and the time of
the last update (UTC).

## What it renders

mdwatch reads the subset of markdown that showboat writes:

| In the file | Shown as |
|---|---|
| `# H1` to `###### H6` | Styled header |
| `*2026-03-04T14:30:00Z*` (an italic ISO 8601 time on its own line) | Dim italic timestamp |
| Plain lines | Paragraph |
| ```` ```bash ```` (any language tag) | Syntax-highlighted code panel |
| ```` ```output ```` | Green "output" panel |
| `![alt](path)` on its own line | Image placeholder with the path; `o` opens it |
| `---` | Horizontal rule |

Image paths are resolved relative to the markdown file.

## Limitations

These are true of v0.1.0. Check the code before relying on any of them changing.

- **Append-only.** mdwatch tracks only how long the file is, not what changed. Edits
  aren't reconciled: a shortened file (for example after `showboat pop`) changes nothing
  on screen, and a rewrite that makes the file longer can append a misleading fragment
  (replacing `old` with `replacement` shows `acement`). Restart mdwatch to re-read the file.
- **showboat image steps.** showboat records `showboat image` as a ```` ```bash {image} ````
  fence. mdwatch only recognizes a language tag made of word characters, so that line
  shows as text, and its closing fence opens a code block. The image and the notes after
  it then appear inside that block, or nothing appears until the next fenced command
  closes it. After that, rendering is normal again.
- **No inline markdown.** Paragraph text is shown as written: `**bold**`, links and lists
  aren't styled. HTML comments, such as showboat's `<!-- showboat-id: … -->` line, show as
  plain text.
- **Images aren't drawn.** They appear as a placeholder with their path. `o` uses
  `xdg-open`, so opening images works on Linux desktops only.
- **Search isn't built yet.** `/` shows "Search not yet implemented".

## Relationship to mdr

mdwatch is a companion to [mdr](https://github.com/CleverCloud/mdr), a Rust-based
markdown viewer by Clever Cloud. mdr is a general-purpose viewer with several backends
(GUI, webview, TUI) and live reload. mdwatch does one narrower thing: incremental,
append-only rendering in the terminal, for documents that grow rather than change.

## Development

```bash
uv sync                    # installs the app plus pytest and pytest-asyncio (dev group)
uv run pytest tests/ -v    # parser tests and Textual pilot tests
uv run mdwatch --help
```

The code is three modules under `src/mdwatch/`:

- `parser.py`: an incremental parser that returns only new, complete blocks on each change,
  and holds back an unclosed code fence until it's closed.
- `app.py`: the Textual app and the `click` CLI. A background thread watches the file with
  `watchfiles` and mounts new blocks on the main thread.
- `widgets.py`: one widget per block type, plus the status bar.

## License

[MIT](LICENSE)
