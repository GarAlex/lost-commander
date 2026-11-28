# Changelog

Notable changes, newest first. Versions follow [semantic versioning]; until
1.0 the minor number is where breaking changes go.

[semantic versioning]: https://semver.org/

## Unreleased

## 0.1.6 — 2026-11-27

0.1.5 was tagged and never published: its two Linux builds stopped at a test
that had always failed there and had never been run there. Everything listed
under 0.1.5 below arrives with this release.

### Fixed

- **Windows: `%TEMP%\x` typed as a path goes where Windows would take it.**
  It was read as a folder named `%TEMP%` under wherever the pane was, and
  reported as not found. `%NAME%` is expanded there as `$NAME` already was;
  a name that is not set is left as typed, so a folder really called `%x%`
  stays reachable, and `~\` means home as `~/` does.

- **Focus mode is remembered across front-ends.** The setting has been in
  `settings.toml` since 0.1.4 and did not cross the C ABI, so a native
  front-end kept a copy of its own and the same reader found one window
  remembered and the other not. `rcmd_settings_read` and
  `rcmd_settings_save` now carry `focus_mode`.

- **Linux: deleting a file that is no longer there says which file.** The
  trash tried the home trash, took the failure for "another filesystem", and
  tried to make one at the top of the volume - so the complaint was
  `Permission denied` about a directory nobody had asked for, and as root a
  missing file left an empty `.Trash-0` at the top of the disk. It now fails
  at once, as not found, with the path; every other failure of the Linux
  trash names its file as well. This is the test that had CI and the 0.1.5
  release build failing on Linux since tests were first run there.

## 0.1.5 — 2026-11-27

### Fixed

- **Cross-device and folder-merge moves no longer delete skipped files or
  mislead Undo.** When a move falls back from `rename` to entry-by-entry copy,
  files skipped on collision stay where they were, and moved files are recorded
  as `Move` rather than `Copy` so Undo moves them back instead of removing the
  only copy.
- **Windows elevated root shell quoting.** `root_shell()` now passes a
  base64-encoded inner command with a single-quoted path instead of unquoted
  text inside `-Command`.
- **Private scratch directories.** Shell hooks, archive member extraction cache
  in `lostc-gui`, and external thumbnailer scratch directories are created with
  `tempfile` (`0o700`, `O_EXCL`) and cleaned up on drop; external thumbnailers
  now time out after 5 seconds instead of hanging the preview worker.
- **Archive safety and detection.** `archive::normalise` strips Windows drive
  prefixes, `extract_one` writes atomically via a temporary file beside the
  target, and LHA sniffing matches full 5-byte method signatures instead of
  2-byte `-l`.
- **Trash, find, diff, rename, and FFI.** Fixed UTF-8 percent-decoding and
  token path-traversal validation in Linux trash; improved macOS trash error
  messages; skipped non-regular files (FIFOs) in `find::walk` and stopped
  sibling traversal at `MAX_HITS`; bounded Myers diff memory (`MAX_EDITS` and
  active diagonal slicing); fixed UTF-8 char-boundary slicing panics in
  case-insensitive `rename::replace_all` and TUI hex colour parsing; tagged
  `rcmd_write_text` encoding-loss refusals with `would_lose: true` and capped
  `rcmd_markdown_read` reads before loading the whole file.
- **Packaging and tests.** Aligned `lost-commander-core` workspace dependency
  version, updated MSRV to Rust 1.86, fixed macOS test assumptions across all
  four crates, cleared clippy warnings, and added a cross-platform GitHub
  Actions CI workflow.

## 0.1.4 — 2026-11-11

### Added

- **Focus mode, in the graphical front-end.** `Ctrl-Shift-F`, the button at
  the right end of the toolbar, or the view menu: the panes take nearly all
  of the window, and the two things beside them fold to handles instead of
  leaving the screen. The shell becomes its own prompt line, still live - a
  command typed over the panes appears on it and runs - and opens to its
  drawer on a click or `` Ctrl-` ``, for as long as it has the keyboard. The
  places column becomes a strip with each place's name on its side, one
  click from where it goes; `F11` or the button at its top opens the column
  for one visit. The same key brings everything back, and the window opens
  next time the way it was left. `--focus` starts in it.

## 0.1.3 — 2026-11-11

### Fixed

- **A copy onto a file that is already there no longer waits for ever on the
  native front-ends.** The worker stops at a collision and asks; the two Rust
  front-ends answered, and the C ABI carried neither the question nor an
  answer - so through it a copy or move onto an existing name sat at nothing
  until it was stopped. A job request may now say `"conflicts"`: `"ask"`
  (the question arrives in the progress reply as `asking`, and
  `rcmd_job_answer` takes the answer), `"overwrite"`, `"newer"`, or `"skip"`.
  Saying nothing means skip - the answer that destroys nothing - and the
  skipped are counted.

- **The cursor stays where it was when its file goes.** A reload whose
  cursor row had vanished - after a delete, a move, a rename - sent the
  cursor to the top of the listing; it now rests on the row that took the
  place.

- **Going up lands on the folder just left, in the graphical front-end
  too.** `..` clicked or entered put the cursor on the first row; it now
  rests on the directory that was just left, as Backspace and the terminal
  front-end already did.

- **Graphical front-end:** the toolbar's Trash button asks, as F8 does - it
  deleted on one click; the shell is no longer sent a `cd` on the end of a
  half-typed line or into a running program; Left and Right no longer run or
  rub out what is typed at the prompt; Escape in the text and hex editors
  asks before throwing away unsaved work, and a background copy's overwrite
  question no longer replaces an open editor; Escape on the overwrite
  question stops the copy instead of doing nothing; digits typed into the
  hex editor's offset box are no longer also typed into the file; and under
  a tree an operation takes only the files the pane draws.

## 0.1.2 — 2026-08-18

### Added

- **The tree stops reading folders it has not opened.** Painting a folder's
  arrow used to read that folder's children - a readdir and a run of stats
  per visible row - so revealing a path through a directory of 24,000
  entries cost half a second, repaid on every fold. Every folder now offers
  an arrow until it is opened, and an empty one corrects itself on opening,
  which is Finder's own behaviour; the same reveal now measures 122 ms, and
  the ABI reply no longer stats directory rows at all. The autofs guard
  went with the eager peek it protected: nothing reads an unopened folder
  any more, so a trigger like /home is only touched when deliberately
  opened - which is a mount request, which is what opening it means.

- **A copy is the system's copy.** On macOS, a same-volume copy is an APFS
  clone - constant-time, as Finder's is; the benchmarked 1 GiB copy fell
  from seconds to under a millisecond - landing on the temporary name and
  renamed over, so the whole-file-or-old-file guarantee is unchanged. Where
  bytes must move, the loop now also carries the modification date (Unix)
  and extended attributes (macOS) across, as the system does. Chunks grew
  from 128 KiB to 4 MiB; throughput sits at parity with `cp`, and cancel is
  still read between chunks.

## 0.1.1 — 2026-08-12

### Added

- **The graphical window carries the project icon.** The same two-panels
  design the Linux desktop entry points at, decoded from a PNG shipped in
  the crate and handed to the viewport - so the taskbar shows lost-commander
  rather than a generic window.

- **The C ABI caught up with the engine.** Ten new entry points expose what
  the engine grew this release: command history (here-first, narrowed),
  the account's generation counter, folder history, pins, the undo plan and
  its application - the same JSON crosses both ways, so what was approved
  is what runs - the trash (list, restore, purge), saved workspaces (the
  same file every front-end writes, so a session saved in one opens in
  any), placeholder expansion with the engine's own quoting, shell
  discovery with the recorded-or-not flag, and per-shell `cd` lines
  including the WSL spelling. Every journal entry point now shares one
  handle per directory, so a job's records are in the memory the next
  history read sees and the generation actually moves.
- **Drag and drop in the graphical view.** Rows drag between the panes as
  a copy - the safe verb, with the destination visibly under the pointer -
  and Shift at release makes it a move, as on every desktop. A marked row
  drags the whole marked set; an unmarked one goes alone; ".." is a door,
  not a thing. Rows dropped on a rail workspace copy to its folder, whose
  name is written on the row. Files dropped in from outside land in the
  pane they were dropped on.
- **The viewer walks and wraps.** `n` and `p` step to the next and
  previous file in the panel without going back to the listing, skipping
  directories - the reader asked for the next thing to *read* - and `w`
  toggles wrapping long lines, one setting for the session, as in every
  pager anyone already knows.
- **Markdown rendered in the terminal view.** F3 on a markdown file shows
  the document rather than the markup: headings underlined, lists hung at
  their depth, quotes barred, code kept exactly as written, tables padded
  into columns. No colour and no bold, because the terminal may not have
  them - structure carried by characters is structure everywhere. `e` still
  shows the raw bytes, as it does for everything else. The rendering is
  `markdown::plain` in the engine, beside the parse that was always there -
  which closes the last "not built for the terminal yet" row in the table.
- **Undo and folder history in the terminal view.** `Alt-Z` offers the
  same reversal plan the window shows - through the confirm dialog, listing
  every step and every refusal - and `Alt-H` reads this folder's last week
  into the viewer. Same engine, same account, drawn with what the terminal
  already had.
- **The trash is a place.** `Alt-B`, and a row in the places column:
  everything deletion kept, each with where it came from and when. Restore
  puts a thing back - refusing a taken seat, remaking its home if that has
  gone - and purge and *Empty the trash* are named not reversible. On the
  XDG side this reads the same trashinfo files deletion writes; on Windows
  it is the same Shell COM dance deletion already does. And undo grew up
  with it: `Ctrl-Z` over a delete now restores from the trash instead of
  calling it not built yet.
- **Undo, out of the account.** `Ctrl-Z` in the graphical view reads the
  last file operation from the journal and offers its reversal: a copy's
  products removed, a move or rename sent back, a made directory removed if
  empty. The whole plan is shown before anything moves - every step, and
  every item that cannot be reversed with its reason: a copy changed since
  is refused rather than taken, a permanent delete is named irreversible, a
  trashed file is called safe where it is until restoring is built, a run
  too large to record every item is refused whole. The reversal is recorded
  as what it literally did, which is what makes undoing an undo work with
  no special machinery.
- **Ctrl-click runs a history or pinned line** in the window; the plain
  click keeps pasting to the command line, because pasting is the safe verb.
  A pinned template expands against the cursor before it runs.
- **WSL in the shell picker.** On Windows the picker offers the default WSL
  distribution when `wsl.exe` is present, and the panel-to-shell `cd`
  translates the path - `C:\src` becomes `/mnt/c/src` - because a `cd` with
  the Windows spelling would fail on every single directory.
- **Empty states that teach.** The places column says how to fill it
  (`Ctrl-D`), and the empty history column says what will appear there.
- **The command palette.** `Ctrl-Shift-P` in the graphical view: every
  action, searchable by name or key, arrows to choose, Enter to run. It is
  the discoverability answer for everything that has no button - `Alt-H`,
  `Ctrl-Shift-O`, select-by-pattern - without adding chrome. One table
  serves the keyboard, the key bar and the palette, and naming an action for
  the palette is enforced by an exhaustive match: adding one without a name
  refuses to compile.
- **The quick filter.** `Alt-F` narrows the listing as you type - `Ctrl-F`
  finds on the disk, this filters what is already on screen. The F-keys act
  on what the filter leaves visible, so filter plus `Ctrl-A` is "mark all
  the `.log` files"; a mark made before the filter went on survives being
  hidden by it, because a filter must never be a way to lose marks; and a
  change of directory takes the filter off, since a filter is about the
  folder it was typed in. Shown in the pane's heading while it is on.
- **Pinned commands.** `pin cargo test` on the command line - the file
  manager's own verb, like `cd` - keeps that line on top of the current
  folder's history until the same `pin` takes it off. The reuse of commands
  made deliberate rather than incidental: a project's build command stops
  having to be re-earned every twenty history entries. Kept as typed, so a
  `%f` template stays a template; right-click pins and unpins in the window;
  stored in `pinned.toml`, the eighth kept thing, because a pin is a choice
  and history is a record.
- **Search over everything that has been run.** `Alt-R` in the terminal view
  is a shell-style reverse search across the whole account, here first -
  something no shell's own `Ctrl-R` can do, because no shell knows where you
  were standing. Typing narrows, `Alt-R` steps, Enter takes the line without
  running it, Escape gives back exactly what was typed. In the window the
  history column grows a filter box that narrows it as you type, and `Alt-R`
  puts the keyboard there, bringing the column up if it was hidden. `Ctrl-R`
  stays what it has been since Norton: re-read the panels.
- **`%f`, `%s` and `%d` on the command line**, in both front-ends: the file
  under the cursor, the marked names (or the cursor file when nothing is
  marked - the same reading of "the selection" as every F-key), and the other
  pane's directory, each quoted for the shell; `%%` is a literal percent and
  any other `%` passes through, because `100%done` is a name somebody has.
  While a placeholder is on the line the status row shows what will actually
  run, so Enter is never a surprise, and the account records the expanded
  line - the version worth offering back later. Lines the program builds for
  itself are never expanded.
- **Workspaces by key, and by name.** `Alt-1`..`Alt-9` jump to a workspace by
  position, `Alt-0` bounces to the one that had the window before this one -
  the two-window bounce that Alt-Tab means everywhere else - and `Ctrl-Tab`
  still walks them in order. Double-click a rail entry to name it, since two
  workspaces on the same folder are otherwise indistinguishable; the name is
  workspace state, saved and restored with the rest, and deliberately not
  copied by a fork. Rows drag to reorder, the wide rail grows a close cross,
  and middle-click still closes in either width.

### Changed

- **The account is held in memory.** The journal reads each stream's files
  once and appends in step from then on; the history column and the folder
  history pane refilter when the account's generation moves rather than
  re-reading the files once a second. The files on disk are untouched - the
  memory is only ever what they would say, and the cache is shared with the
  worker thread that records a copy, so nothing it writes is missed.

- **One shell per workspace.** The drawer's `+` and `-` are gone: a workspace
  has a shell, not a collection of them, so the two operations left are
  *replace* - the picker names what is running, another kind swaps it, the
  same kind again restarts it - and *clean*, which wipes the screen and the
  scrollback. A fork opens its own shell of the same kind rather than sharing
  the process, closing a workspace ends its shell, and a command typed while
  the shell is running something is refused with a reason rather than typed
  into whatever is running.
- **Restoring a workspace restores its shell** - the kind and the directory,
  opened when the window next comes up, so a shell-only window comes back as
  a shell-only window rather than an empty one. The process and its
  scrollback are gone, as they must be; the account holds what was run.
- **Workspaces are saved automatically** as they change - opened, closed,
  switched, moved, a shell replaced - and the *Save workspaces* menu item is
  gone. A session written only on request or on a clean exit is one lost to
  a crash or a window closed with the mouse.

- **Recent locations moved out of `bookmarks.toml` into `recent.toml`, and are
  written as they happen.** They were saved only on a clean exit, so a crash
  or a window closed with the mouse lost them - and every step into a
  directory rewrote the file holding the things you had deliberately saved.
  Six things are kept now and each has its own file: settings, bookmarks,
  recent locations, the windows, what you ran, and what was done to files. An
  old bookmarks file with recents inside it still gives them up.

- **Either half of the window can have all of it.** `Ctrl-O` gives it to the
  shell and `Ctrl-Shift-O` to the panes, and the same key hands it back; both
  are on the view menu. `Ctrl-O` used to fold the drawer away, which is the
  opposite of what it means in this program's own terminal front-end and in
  every commander since Norton - it is "let me see the shell" now.
  `Ctrl-Alt-O` took over the old job of choosing between a shell that stays
  and a one-shot command line.
- **The two halves are independent while only one is showing.** A `cd` in a
  shell nobody can see no longer moves a pane nobody is looking at, and the
  pane walking off while the window belongs to the shell was the same
  surprise from the other end. They fall back into step when both return, and
  the half that had the window wins, because that is where the work just
  happened. Typing a command, walking the history or sending a name to the
  prompt brings the shell back by itself.

- **The window is four sectors and two seams.** The places list moved to the
  right, and the shell now sits directly under the panes and exactly as wide
  as them - it was a panel of its own running the full width, so it was wider
  than the panes by exactly the sidebar, and the two things that belong
  together were the two that did not line up. What was run here moved out of
  the shell drawer and under the places list, to that list's width. One seam
  runs the whole height and one the whole width, and both are remembered;
  before, each panel had an edge of its own. The second pane splits the
  top-left sector and nothing else, and a tree splits a pane inside that, so
  no arrangement of the panes moves the shell.

- **It opens with one panel now**, in both front-ends, which is XTree's
  arrangement rather than Norton's: a tree and its files with the whole width
  to show them in. Two panels is the right shape for a copy and the wrong one
  for the rest of the time. `Tab` asks for the second — it used to do nothing
  when there was only one — and `F12` folds it away, leaving whichever panel
  you were reading.
- **`F5` and `F6` in the graphical view ask where, in a field**, prefilled
  with the other pane's directory when there is one. It used to copy straight
  to wherever the other pane happened to be, with nothing shown and nothing to
  change; with one pane that would have been a copy into a directory the
  reader never saw. The terminal view has always asked. Extracting from an
  archive goes through the same field.
- **A folder comparison opens the second panel** rather than reading one that
  is not on screen. It changes nothing on disk, so it does not ask first.

### Added

- **Workspaces, in a rail of their own.** A tab is a window rather than a
  directory: it carries its two panes, how they are arranged, what each is
  drawing, which one you were in, which halves of the window are on show, and
  the shell that was standing there - down to the cursor, the marks and the
  scroll position. `Ctrl-T` forks the one you are in. The rail replaces the
  two tab strips that used to be drawn in the panes and in the shell drawer
  and knew nothing of each other.
- **Workspaces can be saved and are opened again next time.** *Save
  workspaces* on the view menu writes them to `workspaces.toml` beside the
  settings; starting with no arguments opens them. A shell is not saved,
  because the process is gone and its scrollback with it - its directory is,
  and the account already holds what was run there. A window whose directory
  has since gone is named rather than opened as an error.

- **A row of function keys under the panes in the graphical view**, as in every
  commander since Norton. It had none, which left `F5` a secret kept from
  anybody who had not read the key list. What it says is read out of the same
  table the keyboard uses, so it cannot drift: `F9` is *Select* in this
  front-end rather than *Sort*, and the bar says so because it is asking
  rather than remembering. The toolbar folds it away.
- **Folder history, in the other pane** (`Alt-H`): what was copied in, moved
  out, renamed, deleted or created here, newest first, with failures kept -
  "why is this file not here" is answered by the attempt that failed as often
  as by the one that worked. The journal screen answers "what did I do today";
  this answers "why does this folder look like this", which is the question
  you have while looking at it.
- **A here/all filter on the history column**, which is what makes it a
  history rather than a list of five things. It opens on `here` - the
  commands from the directory the shell is standing in - and `all` is the
  rest, this directory first, with the ones from elsewhere drawn dimmer and
  naming their folder on hover. Reading the account is not repeated when the
  filter changes: the column holds all of it and shows the half you asked
  for.
- **What was run here, beside the shell in the graphical view.** The terminal
  view has had this column since it got a shell screen; the drawer now has it
  too, on by default and off with `hist`. Clicking a line puts it on the
  command line without running it.

### Changed

- **Quick view and folder history came off the panes' own view switch.** That
  switch is list / grid / tree - three ways of drawing *this* pane's own
  directory. The other two are about the folder in the *other* pane, so
  choosing one from a pane's own header put an answer in the pane you were
  standing in about somewhere you were not. They are `F3` and `Alt-H`, both
  act on the opposite pane, and both are on the toolbar's view menu. A pane
  showing either now names the folder it is showing and drops the switch,
  which would otherwise offer to redraw a directory that pane is not showing.

- **The shell screen lists what was run in this directory**, beside it, with
  the one `Alt-P` is offering marked. A shell's own history is one list with
  no idea where you were; this is the half that is about here.
- **`Alt-P` and `Alt-N` walk what has been run**, offering what was run here
  before what was run anywhere else, and saying where when it differs. This
  works with any shell — the line is known before it is handed over, so it
  needs no hook, which is what makes it the first shell feature that is not
  poorer on `cmd`.
- **A tab says who opened it, by colour.** One the program opened on your
  behalf is drawn in the colour marks use, in both front-ends — so finding
  three of them later, you can tell which you asked for.
- **`Alt-Enter` opens where an entry happened**, as new tabs rather than by
  moving the panels — so looking at what a command did costs you nothing. A
  copy opens *both* ends, which is the question anybody asks afterwards: what
  do A and B look like now? Anything that has since been deleted or is on an
  unmounted disk is named rather than silently skipped.
- **A command can be taken back out of the account.** `Enter` on a command in
  the journal puts it on the command line, with a note saying where it
  originally ran if that is not where you are. It is not run: a line
  remembered from a week ago, in another directory, is exactly where an `rm`
  goes wrong.

- **Both front-ends can find the machine's drives.** The graphical one lists
  them in the sidebar; the terminal one has a third tab in `Ctrl-B`, beside
  Saved and Recent. Drives say how much room is left.
- **The sidebar shows what the machine has**: drives and volumes, then Home,
  Desktop, Documents, Downloads, Pictures, Music and Videos. Without them the
  only route to a second drive was typing its letter — and on Windows there is
  no root to walk up to that would reveal one, since `C:` and `D:` are two
  trees rather than two directories.

- **A shell that stays running under the terminal view.** One shell for the
  session rather than one per command, so `cd` means something: the directory
  it leaves you in is where the next command runs. `Ctrl-O` swaps between the
  panels and the shell's own screen, and keys go straight to it while it is
  showing.
- **A Windows directory reported by a shell is usable.** A `file://` URI
  always begins its path with a slash, so `C:\src` arrived as `/C:/src` —
  which looks like a path, is not one, and fails by silently not existing.
  PowerShell reports exactly that, so the panel refused to follow it and said
  nothing. Found by driving a real PowerShell rather than by reading code.
- **The terminal view honours the configured shell.** `shell` in
  `settings.toml` was read and then ignored there, so the setting the
  graphical view respects did nothing. It matters on Windows, where the
  machine's own answer is `cmd` and `cmd` has no seam for the hook.
- **A shell that cannot be asked where it is gets told instead.** `cmd` and
  `dash` have no seam to hook, so each command is now preceded by a `cd` to
  the directory the panel is showing — Far Manager's model on Windows, and
  for the same reason: half-sharing a directory is worse than not sharing
  one. A hooked shell is left alone, since sending it back would undo a `cd`
  the reader meant.
- **The graphical view's shell and panes follow each other.** A `cd` in the
  visible shell moves the active pane; moving a pane, or switching to the
  other one, sends the shell after it. Previously `cd here` was the only
  connection and it pointed one way.
- **A terminal tab can be pinned**, with the checkbox beside `cd here`. A
  pinned shell is left where it is: it stops following the panes and they
  stop following it — for a build running in one directory while you work in
  another. Without it, coupling the two means a shell you cannot keep still.
- **The graphical view follows its shell too.** A `cd` in the visible shell
  moves the active pane, which it never did before — it had `cd here` and
  nothing the other way.
- **`Ctrl-O` opens onto a line** naming the shell and saying whether it
  shares the directory and is recorded, or does neither.
- **`Alt-O` picks the shell**, and says which of them can be recorded. It
  matters most on Windows, where the machine's answer is `cmd` and `cmd` has
  no seam to hook — so without a way to choose, the shared directory was
  unreachable and unexplained.
- **`cd` is quoted the way each shell quotes.** `cd 'C:\src'` is an error in
  `cmd`, which has no single quotes at all, and `cmd` will not cross drives
  without `/d`. PowerShell doubles a quote inside a name where a POSIX shell
  escapes it.
- **The directory is shared both ways.** A `cd` in the shell moves the panel;
  moving the panel `cd`s the shell. The shell reports where it is through the
  `OSC 133` hook the graphical view already used — read rather than guessed
  at. A shell with no seam to hook still runs; the two simply stop following
  each other.

## 0.1.0 — 2026-08-01

First release.

### Licence

MPL-2.0. Changes to these files stay open, so improvements to the engine come
back; linking the code from a larger work of your own is explicitly allowed
and puts no licence on that work, which matters because the engine is meant to
be driven through a C ABI by front-ends it knows nothing about.

### Fixed before release

- **The status line shows what the program says.** `info` wrote to a field
  that only errors were ever read from, so roughly forty messages — including
  the opening line naming the help and quit keys — were composed and drawn
  nowhere.
- **The key bar reads `F1`, not `1`.** The bare number is the Commander
  convention and everybody who grew up with it reads it as the function key,
  but that was knowledge the bar assumed rather than supplied.
- **There is more than one way to quit the terminal view.** `F10` is the
  Commander key and stays, but a terminal may keep it for its own menu and
  never pass it on — GNOME Terminal does — which left a reader with no way
  out at all. `Ctrl-Q` always works.
- **`Ctrl-C` does something.** In raw mode it arrives as a keystroke rather
  than a signal, so it was being swallowed. It now cancels a running copy, or
  clears the command line, or quits when there is neither.
- **`Ctrl-Z` suspends** on Unix, giving the terminal back before it stops so
  the shell is usable afterwards. `fg` resumes. Windows has no job control.
- The manual said `F10` "is the only way to quit". It was, and that was the
  bug.

### The program

Two front-ends over one engine, running unchanged on Linux, macOS and
Windows:

- **`lostc`** — a terminal UI: two panels, function keys, and a command line
  under them that runs in the directory being shown. `Ctrl-O` hides the
  panels and shows what the shell has printed, with the terminal's own
  scrollback — the panels are drawn on the alternate screen, so nothing has
  to be captured for that to work.
- **`lostc-gui`** — a graphical view: a sidebar of places, a breadcrumb trail,
  per-pane views, and a real shell in a drawer.

### What it does

- Copy, move, delete and compare, with live progress and a cancel
- Reading `zip`, `tar` (gz/xz/bz2), `7z` and `lha` archives as directories
- Folder compare and synchronise; a duplicate finder
- Find by name and by contents
- Quick view of text, markdown, images and raw bytes, and a byte editor
- The directory tree above the files, XTree's arrangement, with tags that
  survive walking to another directory. Both front-ends show the row the
  arrows move and, separately, the directory the listing belongs to, plus a
  count of what is tagged out of sight
- Tabs, bookmarks, network locations, permissions, trash
- A journal of what was done, including commands run
- Named colour schemes, among them Norton Commander and XTree Gold

### For people building on it

- `lost-commander-core` is the engine with no user interface attached: the
  crate boundary is what guarantees it, since it depends on no windowing
  library.
- `lost-commander-ffi` is a C ABI for front-ends that are not written in
  Rust. Values cross as JSON, the caller polls, nothing unwinds into C, and
  every string and handle has one owner and one way back.

### Known gaps

- The terminal front-end has no shell of its own beyond the command line:
  no `Ctrl-O` to the shell's screen, and no shared current directory. That is
  a gap rather than a decision — it is what Norton and Midnight Commander do.
- Markdown renders in the graphical view and shows as markup in the terminal
  one. The parse is in the engine, so what is missing is drawing.
- Archives are read-only.
