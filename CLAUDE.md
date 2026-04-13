# CLAUDE.md

## Project

Kilo is a minimal terminal text editor written in a single C source file (`kilo.c`). It was written by Salvatore Sanfilippo (antirez) with the explicit design goal of staying under 1000 lines as counted by `cloc` (which excludes blank lines and comments; the raw file is ~1308 lines). It has zero external dependencies and drives the terminal directly with VT100 escape sequences — no curses, no ncurses.

---

## Build and Run

```sh
make          # produces ./kilo
make clean    # removes the binary
```

Compiler flags: `-Wall -W -pedantic -std=c99`

On Linux, `_POSIX_C_SOURCE 200809L` is defined automatically by the source file.

```sh
./kilo <filename>    # opens existing file or creates a new one
```

A filename argument is mandatory — there is no scratch-buffer mode.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Ctrl-S` | Save |
| `Ctrl-Q` | Quit (press 3× to force-quit with unsaved changes) |
| `Ctrl-F` | Interactive search (arrows to step through matches, `ESC` to cancel) |
| Arrow keys | Move cursor |
| `Page Up` / `Page Down` | Scroll by screen |
| `Home` / `End` | Start / end of line |
| `Backspace` / `Delete` | Delete character |
| `Enter` | Insert newline (splits line at cursor) |
| `Ctrl-C` | Silently ignored (intentional — prevents accidental quit) |

---

## Architecture

Everything lives in `kilo.c`. There are no other source files.

### Section layout (marked with `===` dividers in the comments)

1. Syntax highlight type `#define`s and the `editorSyntax` struct
2. Core data structs: `erow`, `hlcolor`, `editorConfig`
3. **Syntax highlight database** (`HLDB`) — all language definitions live here
4. Low-level terminal handling
5. Syntax highlight color scheme and per-row highlight logic
6. Editor row implementation
7. Editor operations (insert/delete char and row, newline)
8. File I/O
9. Terminal update (append buffer + `editorRefreshScreen`)
10. Find mode
11. Editor events / keypress handling
12. `main`

### Key data structures

```c
// One line of the file
typedef struct erow {
    int idx;            // zero-based row index (kept in sync for multi-line comment tracking)
    int size;           // length of chars (raw content)
    int rsize;          // length of render (TABs expanded to 8-space stops)
    char *chars;        // raw content
    char *render;       // screen-ready content
    unsigned char *hl;  // per-character highlight type (HL_* constants)
    int hl_oc;          // flag: row ends inside an open multi-line comment
} erow;

// Global editor state — one instance, always named E
struct editorConfig {
    int cx, cy;             // cursor position in screen coordinates
    int rowoff, coloff;     // scroll offsets
    int screenrows, screencols;
    int numrows;
    int rawmode;
    erow *row;              // heap array of all rows
    int dirty;              // unsaved-change counter (nonzero = modified)
    char *filename;
    char statusmsg[80];
    time_t statusmsg_time;
    struct editorSyntax *syntax; // NULL if no language matched
};

static struct editorConfig E; // the one global state instance

// Syntax language descriptor
struct editorSyntax {
    char **filematch;                     // NULL-terminated; dot-prefix = extension, no dot = substring
    char **keywords;                      // NULL-terminated; trailing | → keyword2 color
    char singleline_comment_start[2];
    char multiline_comment_start[3];
    char multiline_comment_end[3];
    int flags;                            // HL_HIGHLIGHT_STRINGS | HL_HIGHLIGHT_NUMBERS
};

// Append buffer — batches all escape sequences into one write() to avoid flicker
struct abuf { char *b; int len; };
```

### Core call flow

```
main()
  initEditor()                    — zero E, query terminal size, register SIGWINCH handler
  editorSelectSyntaxHighlight()   — match filename against HLDB, set E.syntax
  editorOpen()                    — read file into erow array, call editorUpdateRow per row
  enableRawMode()
  loop:
    editorRefreshScreen()         — build full frame into abuf, single write() to stdout
    editorProcessKeypress()       — read one key, dispatch to editing/navigation functions
```

### Display pipeline

`editorRefreshScreen()` hides the cursor, homes to `\x1b[H`, iterates every visible row applying syntax colors from `row->hl`, renders a two-line status bar (filename + position | message), then repositions the cursor — all accumulated in an `abuf` and flushed in one `write(STDOUT_FILENO, ...)` call.

### Syntax highlighting pipeline

`editorUpdateRow()` → `editorUpdateSyntax()`: for each row, walk `row->chars` left-to-right filling `row->hl[]` with `HL_*` type bytes. Multi-line comment state propagates through `hl_oc`; changing a row triggers re-highlighting of subsequent rows via a forward loop inside `editorUpdateSyntax`.

### Save strategy

`editorSave()` flattens all rows with `editorRowsToString()`, then does `ftruncate()` + a single `write()` — simple and atomic enough for a small editor without a temp-file rename strategy.

---

## Code Style and Conventions

- Functions are `camelCase`; constants and macros are `UPPER_CASE`.
- Single global `E` of type `struct editorConfig` holds all editor state.
- Manual `malloc`/`realloc`/`free` throughout; no wrappers.
- Section boundaries are marked with `/* === ... === */` comment banners.
- C99 (`-std=c99`); generous inline comments — the code is meant to be read.
- `goto` used sparingly for error-exit paths (e.g., `writeerr:` in `editorSave`).

---

## Extending: Adding Syntax Highlighting for a New Language

All syntax definitions live near the top of `kilo.c` in the `HLDB[]` array. To add a new language:

1. Declare a `char *<LANG>_HL_extensions[]` array (NULL-terminated). Dot-prefixed entries match file extensions (`.py`); entries without a dot match anywhere in the filename.

2. Declare a `char *<LANG>_HL_keywords[]` array (NULL-terminated). Words with a trailing `|` are colored as "keyword2" (types/builtins); words without `|` are "keyword1" (control flow, etc.).

3. Add an entry to `HLDB[]`:
   ```c
   {
       <LANG>_HL_extensions,
       <LANG>_HL_keywords,
       "//",          /* single-line comment start (2 chars, or "" for none) */
       "/*", "*/",    /* multi-line comment start/end (2 chars each, or "" for none) */
       HL_HIGHLIGHT_STRINGS | HL_HIGHLIGHT_NUMBERS
   }
   ```

4. `HLDB_ENTRIES` is computed via `sizeof` — it updates automatically.

Note: highlighting is separator-bounded word matching only; there is no regex or pattern engine.

---

## Testing

There is no automated test suite. All testing is manual:

- Open a file, edit it, save it, verify the result on disk.
- Test syntax highlighting by opening a `.c` file.
- Test search with `Ctrl-F` (forward/backward navigation, ESC to cancel).
- Verify the 3-press quit warning fires when there are unsaved changes.
- Resize the terminal window to exercise the `SIGWINCH` / `handleSigWinCh` path.

The `TODO` file lists "testing and stability to reach usable level" as the top priority for future work.

---

## Gotchas and Constraints

- **Line count goal**: The headline is "under 1000 lines" as measured by `cloc` (code lines only — blank lines and comments excluded). Keep this in mind before adding large features; prefer tight, commented code over verbose abstraction.
- **No external dependencies**: Only standard POSIX headers are allowed (`termios.h`, `unistd.h`, `fcntl.h`, `signal.h`, `sys/ioctl.h`, and standard C99 headers). Do not add library dependencies.
- **No libcurses**: Terminal control is done entirely through hand-written VT100/ANSI escape sequences. Do not introduce curses.
- **Single file**: All code lives in `kilo.c`. There is no header, no module split.
- **`E.dirty` is a counter, not a bool**: It is incremented on each modification. Only `editorOpen` and `editorSave` should reset it to `0`.
- **Tab rendering**: Tabs in `row->chars` are expanded to 8-space stops in `row->render`. Cursor X position arithmetic must account for this expansion (see the `cx` computation in `editorRefreshScreen`).
- **Cursor coordinates are screen-relative**: `E.cx`/`E.cy` are screen positions; actual file position is always `E.rowoff + E.cy` / `E.coloff + E.cx`.
- **`editorOpen` accepts a non-existent filename**: `ENOENT` is silently tolerated (creates a new file on first save); other `fopen` errors are fatal.
- **SIGWINCH handling**: Terminal resize re-queries the window size and redraws immediately. Always update dimensions via `updateWindowSize()`, not by assigning to `E.screenrows`/`E.screencols` directly.
