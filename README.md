# difference

this is being edited as we speak lol

![difference catching this README being edited live](resources/img.png)

Realtime, size-agnostic terminal diff watcher for any directory. Originally built in C23 on top of Vexgraph's Relational Engine (`re`) and `determinant`, and now rewritten in Vex (`vex/`) on top of `~vexlang`'s `core` and `volatile` (`vex.tui`) stack.

```sh
cd ~/path/to/project && difference
```

## Vex Rewrite (`vex/`)

The `vex-rewrite` branch adds a native Vex TUI port under `vex/` built on `core` and `vex.tui` (`volatile`):

```sh
# Build the Vex binary
/Users/vexgraph/~vexlang/language/build/vexc build -o vex/build/difference vex/DifferenceApp.vex

# Run the automated test suite (debug + ASan/UBSan)
/Users/vexgraph/~vexlang/language/build/vexc run --debug --sanitize -o vex/build/test-san vex/DifferenceTest.vex
```

### Vex Modules

| File | Responsibility |
| --- | --- |
| `vex/DiffEngine.vex` | Myers `O((N + M) * D)` line-level diff engine (`maxD = 512`) with prefix/suffix trimming and 3-line hunk grouping -- handles multi-thousand-line files without the C LCS DP cell-cap fallback |
| `vex/DifferenceCard.vex` | Per-edit card model and atomic-save event classifier (`EDIT` when a file is replaced via temp-file rename/move on save instead of falsely labeling it `MOVED`, plus `NEW`, `DELETED`, `MOVED`) |
| `vex/DifferenceApp.vex` | Main TUI app wiring `TerminalApp`, `TerminalScrollPanel`, `TerminalListView`, `TerminalDiffPanel`, live directory watching, and event feed |
| `vex/DifferenceHeaderBar.vex` | Top summary bar (watched file count, modification count, cumulative `+added -removed`) |
| `vex/DifferenceFooterBar.vex` | Bottom bar (watched directory path, Help `?`, Settings `Ctrl + O`) |
| `vex/DifferenceOverlay.vex` | Interactive Help and Settings modal overlays (all 8 settings: Collapse mode, Diff layout, Follow tail, Color, Diff icons, Context lines, Workspace limit, Max edits -- plus read-only `Vex version: vex 0.2.0` badge) |
| `vex/DifferenceTest.vex` | Automated test suite covering Myers diffing, large-file edits, hunk grouping, and atomic-save classification (9/9 passing under `--debug --sanitize`) |

## Problem it is trying to solve (it is niche)

Standard diff workflows (`git diff`, `delta`, IDE diff panels) only show the cumulative change against `HEAD` inside a git repository. When you're iterating quickly in an editor, refactoring across multiple files, or working in a directory that isn't even tracked by git, you lose the chronological story of each individual save.

It also comes up constantly when working with AI agents, especially general-purpose or mobile/non-code agent apps, that edit files directly in your directory without showing you a live diff. Instead of running `git diff` manually after every turn to see what an agent or external tool actually touched, you can keep `difference` open beside your workspace and inspect every modification as it lands.

Piping a file watcher into a plain terminal diff printer also breaks the moment you resize your terminal window next to an IDE: fixed-width side-by-side columns wrap and garble scrollback, and switching between narrow and wide layouts requires restarting the command.

`difference` solves all three: it watches a directory scope directly, records each save as its own `#1`, `#2`, `#3` delta with line diffing, and renders inside a fullscreen TUI that reflows cleanly between side-by-side and unified layouts whenever the terminal resizes.

## Features
- **Save-by-save live edit timeline**: Seeds initial text snapshots for the watched directory and diffs every subsequent save against the previous version, regardless of whether the directory is a git repo.
- **Collapsed-by-default feed & sticky diff header**: Keeps edits compact by default so large changes don't flood the viewport; expand any edit by clicking its row or pressing `Enter`/`Space` (or toggle all with `Option + O`). While reading inside a long expanded diff, its header row pins to the top of the viewport so you always know which file you're reading.
- **Line diffing (Myers in Vex, bounded LCS + inline spans in C23)**: Computes grouped hunks with configurable context lines. The Vex rewrite uses Myers `O((N + M) * D)` so edits far apart in large files stay minimal instead of falling back to a full-middle replace; the C23 version also computes inline word/character spans on paired lines.
- **Per-edit metadata**: Displays edit sequence (`#1`, `#2`, ...), colored event pill (`NEW`, `EDIT`, `DELETED`, `MOVED`), `/relative/path`, human-readable file size, `+N -M` line counts, and local `HH:MM:SS` timestamp.
- **Size-agnostic responsive TUI**: Built on `vex.tui` (`volatile`) in the Vex rewrite and `determinant` in the C23 version. Automatically switches between **side-by-side** (`>= 100` cols) and **unified** (`< 100` cols) on resize, presenting changed cell runs inside DEC 2026 synchronized frame brackets (`\x1b[?2026h` / `\x1b[?2026l`).
- **Interactive keyboard & mouse controls**: Navigate edits with `j`/`k`, `Up`/`Down`, mouse wheel, `PgUp`/`PgDn`, `d`/`u`, or `g`/`G`; scroll wide code horizontally with `h`/`l`, `Left`/`Right`, trackpad horizontal scroll, and `0` to reset; open clickable **Shortcuts** (`?`) and **Settings** (`Ctrl + O`, including ` - ` / ` + ` context-line steppers) dialogs; cycle `AUTO` / `SPLIT` / `UNIFIED` with `s`; toggle live tail with `f`; clear history with `c`; quit with `q` or `Ctrl-C`.
- **Stream fallback (C23)**: Pass `--stream` (or pipe stdout) to print diffs as a plain scrollable log instead of entering the alternate-screen TUI.
- **Noise filtering**: Skips binary files, dot-directories, build outputs (`cmake-build-*`, `build/`, `node_modules/`, `target/`, `dist/`, `__pycache__`), and editor safe-write temp files (`*.swp`, `*~`, `*___jb_tmp___`, `*___jb_old___`) by default.

## Dogfooding Across Vexgraph

`difference` is intentionally built directly on Vexgraph's own lower layers to stress-test them under real application workloads instead of relying only on isolated unit tests:

- **`~vexlang` (`core`, `volatile` / `vex.tui`)**:
  - Exercises `TerminalApp`, `TerminalScrollPanel`, `TerminalListView`, `TerminalDiffPanel`, `String`, and `Array` in a live fullscreen TUI under both release (`-O2`) and `--debug --sanitize`.
- **Relational Engine (`re`: `io/file`, `nio/arena`)**:
  - Exposed and fixed a pre-existing `CFStringRef` bug in `FileEventWatcher_start`.
  - Drove the addition of `FileWatchProps` (latency, debounce, recursion, directory/hidden/pattern/extension filters) and rich `FileWatchEvent` metadata (`relativePath`, `timestampNs`, `epochSeconds`, `fileSize`), with `Memory_alloc` confined strictly to `FileEventWatcher_init`.
  - Stress-tested `MemoryArena` against a ~477 MiB workspace, highlighting how non-reclaiming bump blocks (`> 4 KiB`) require separating resettable scratch arenas from auto-compacting persistent arenas.
- **`determinant` (`ui/panel`, `ui/surface`, `ui/compositor`, `events`)**:
  - Added a reusable, zero-alloc `TerminalDiffPanel` widget supporting both `FILE *` streaming and horizontally scrollable `TerminalCanvas` TUI painting so other Vexgraph TUIs (such as `semicolon`) can drop in responsive diff views directly.
  - Surfaced and fixed pre-existing bugs across `determinant`'s TUI stack (`terminal_surface.c`, `terminal_compositor.c`, `terminal_canvas.c`, `terminal_input.c`): static-inline getter collisions with public declarations, a latent `u32 **` pointer-indirection bug in `TerminalSurface`'s `emitRun`/`adoptFront`, a stray `oop/oop.h` include in `terminal_compositor.c`, and readonly-qualifier/unused-helper warnings, allowing `difference` to present natively through `TerminalSurface` + `TerminalCompositor` under `-Wall -Wextra -Werror`.
- **Workspace laws**: Built and verified at zero regressions against `./tools/lint` (`Relational Memory Law`, `String Law`, `Semantic Consistency Law`, `Living Documentation Law`, and `alloc_gate`).

## Future
- **Real `@@ -old,cnt +new,cnt @@` hunk headers & inline highlight spans in `vex/DiffEngine.vex`**: Bring line-range hunk headers and paired-line inline word/character highlighting into the Vex Myers engine.
- **Reusable compacting/growable arena helper in Relational Engine (`re`)**: Lift the scratch-arena + persistent-compaction pattern developed in `SnapshotStore` into `re` so other apps handling variable-sized buffers don't have to hand-roll it.
- **Cross-platform file watching**: Add Linux (`inotify`) and Windows (`ReadDirectoryChangesW`) backends to Relational Engine (`re`)'s `FileEventWatcher` and `~vexlang`.
- **Richer TUI navigation**: Jump between edits (`n`/`p`), filter by path or extension inside the TUI, and inspect an edit's full file context on demand.
- **Native `b` build target**: Link macOS framework flags cleanly through `tools/b` so `b build` / `b run` replaces the `tools/difference` wrapper script.

## Scope and Limitations

- **macOS only (for now)**: Live watching depends on macOS FSEvents.
- **Disk-save driven**: Only changes flushed to disk (e.g., `Cmd+S` or IDE auto-save) trigger diffs; unsaved in-memory editor buffers are not visible.
- **Text files up to 256 KiB (C23) / `maxD = 512` edits (Vex Myers)**: The C23 LCS DP caps at `4,000,000` cells (falling back to a full-middle replace when edits sit >~2,000 lines apart); the Vex Myers engine handles multi-thousand-line files cleanly as long as the actual edit count stays within `maxD = 512`.
- **In-memory history cap**: The TUI retains recent edits in memory and does not persist history to disk after exit.
- **Not a VCS or merge tool**: `difference` does not read git commits, stage hunks, or apply patches -- it is strictly a live observational diff viewer for a watched directory scope.
