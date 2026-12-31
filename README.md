# my-pdf

A PDF's pages in the terminal, fast: the first page visible, and its keys
working, as early as possible. Standalone, and as a module other tools embed
-- my-docs' `sort` shows its page through it.

    my-pdf report.pdf                    # view it: PageDown/PageUp, + - 0 zoom, the arrows pan, q quits
    my-pdf pages report.pdf              # every page small: type p9a5, Enter
    my-pdf reorder p9a5 p8b3 report.pdf  # the same without asking
    my-pdf report.pdf reorder p9-11a5    # the file first works for every verb
    my-pdf split report.pdf 3 7          # report p1-2.pdf, report p3-6.pdf, report p7-12.pdf
    my-pdf append report.pdf annex.pdf   # annex's pages after report's
    my-pdf prepend report.pdf cover.pdf  # cover's pages before report's
    my-pdf rename report.pdf "2026-11 report"   # .pdf kept, same folder
    my-pdf trash report.pdf old.pdf      # to the Trash
    my-pdf print report.pdf              # Preview's print dialog
    my-pdf unlock letter.pdf             # asks its password once; opens without it from then on

- **Viewing.** In iTerm2 or ShellFish -- the terminal names itself, over ssh
  too (my-term's `my_term.py` asks it) -- my-pdf takes the whole screen, as
  `less` does: the page on the left, trimmed to what is printed on it and as
  tall as the window, its name, number and the keys beside it. PageDown and PageUp go to the next and
  the previous page (Fn+Down and Fn+Up on a laptop) and stop at the first and
  the last; `+` (or `=`) zooms in, `-` out, around the middle, `0` fits again;
  the arrows pan two fifths of what is shown and stop at the page's edge. Each
  press draws the page over the last: no flicker. After `q` the screen is as it
  was. Inside tmux it needs `set -g allow-passthrough on` (iTerm2's; ShellFish
  through tmux is not seen to draw yet). Another terminal, or a window too
  small: the file opens in Quick Look, and one line says why. The page is drawn by kitty's graphics protocol, which stretches a
  picture to its cells: each is cut to their shape, white beyond the page.
- **Reordering.** `g` (grid) in the viewer, or `my-pdf pages <FILE>`, shows every
  page small with its number under it, as large as lets them all fit
  (PageDown/PageUp for more), the keys below them. `p` opens the move line at
  the bottom -- only that line changes while a move is typed -- and Enter does
  it: `p9a5` puts page 9 after page 5, `p8b3` page 8 right before page 3, `p9-11a5` pages 9 to 11 after page 5. Several on one line name pages
  by the numbers shown when it was typed, so `p9a5 p8b3` is 1 2 8 3 4 5 9 6 7
  ... -- the numbers never shift mid-line. The overview is drawn again in the
  new order, numbered anew; Esc leaves the move line, then the overview. A page
  the file does not have, or a move onto its own pages, is refused and nothing
  moves. `my-pdf reorder <MOVE>.. <FILE>` does the same without asking (the
  moves and the file in any order; `my-pdf <FILE> reorder <MOVE>..` too) and
  says the new order in one line.
- **Notes.** `w` in the viewer or the overview opens an editor for a note about
  the page (Ctrl+S saves it, Ctrl+C throws it away), then you go on; `b`,
  send [b]ack, is the same, and the viewer ends (the overview: back to the
  viewer) -- unless nothing was written. Each note is said when the viewer ends,
  with the file and the page, and handed at once to NOTE_COMMAND as its last
  argument, e.g.
  `NOTE_COMMAND="my-notes add"` runs `my-notes add "/path/bill.pdf, page 2: too
  dark"`; one that fails is said with its exit status. No NOTE_COMMAND: only said.
- **Rename, trash, print.** In the viewer `r` renames on an edit line (Tab
  completes as far as the folders and PDFs agree, a second Tab lists them),
  `T` puts the file in the Trash and ends the viewer, `P` opens Preview's print
  dialog (waited for PRINT_TIMEOUT; cancelled is said, not an error). A bare
  new name stays in the file's folder and keeps its extension when it has
  none; a path goes where it says. A rename never goes over a file there, nor
  into a folder that is not; `u` takes it back (refused when the old name was
  taken meanwhile). The same as verbs: `rename <FILE> <NEW>`, `trash
  <FILE>..` (one missing is an ERROR line, the others still go), `print <FILE>`.
- **Split, append, prepend.** In the viewer `x` (cut) asks `split before pages:` on
  an edit line, the page shown filled in (from page 2 on): Enter splits there,
  or more pages are typed (`3 7`). The parts are written beside the file,
  `<name> p1-2.pdf`, `<name> p3-6.pdf`, `<name> p7-12.pdf` -- never over a file
  there -- and the file goes to the Trash. `a` and `p` ask for another PDF
  (Tab completes) and put its pages after or before the file's; that PDF goes
  to the Trash. `u` takes each back. The same as verbs, `split <FILE>
  <PAGE>..`, `append <FILE> <OTHER>..`, `prepend <FILE> <OTHER>..` (the OTHERs
  in the order given), each one line: `report.pdf -> report p1-2.pdf, ...
  (pages 1-2, ...; the file to the Trash)`.
- **Unlock.** `my-pdf unlock <FILE>..` writes a PDF locked by a password anew
  without it: the password is asked at the terminal, not shown, again when it is
  wrong, and Return alone leaves the file locked (an ERROR line; the others go
  on). One typed for a file is tried on the next ones first. Without a terminal
  it is read from standard input, a line a try, so a password manager can hand it
  over. It is never kept, shown or on a command line. A PDF that opens but forbids changes
  needs no password: the ban is lifted. The locked version goes to the Trash.
  The viewer and the other verbs name this verb at a locked file.
- **Nothing is lost.** A change is written whole beside the file by qpdf --
  its bookmarks and text layer kept -- then takes the file's place in one
  rename, readable by whom the file was. The version it replaced goes to the Trash (TRASH): at once from the
  command line, when the viewer ends from the viewer -- until then `u` takes
  the last change back, then the one before. What a run that ended early left
  beside a file (`.<name>.my-pdf-old-<n>`, `.<name>.my-pdf-new`) goes to the
  Trash the next time the file is viewed, said in one line.
- **Fast.** The page is drawn by MuPDF's `mutool` at the window's size straight
  into memory, the margin found on those pixels, the picture sent as PNG --
  never a file, never decoded twice. While a page is shown, the next and the
  previous one are drawn behind it. When the sharp drawing takes longer than a
  quick blurry one (a busy Mac), the blurry one shows first and the sharp one
  is drawn over it; on a quiet Mac only the sharp one is shown. The first page's
  mutool starts before the rest of my-pdf loads, so the two run side by side.
  `-V` says how long the first picture took; `-D` prints the first screen's
  timing in ms (mutool started, drawing done, loaded, terminal found, first
  screen) and whether the early drawing was used.
- **As a module (API 3).** Another tool loads this file (the installed `my-pdf`)
  and embeds its `Pane`: `Pane.of(settings)` gives the pane and `""` -- or None
  and why, for the host to say in one line, the value that decided beside it,
  asked in this order: a stream that is no terminal (`stdout is a pipe, not the
  terminal`), a terminal that draws no pictures (`not iTerm2 or ShellFish (no
  XTVERSION answer, TERM_PROGRAM=Apple_Terminal)`, `iTerm2 inside tmux,
  passthrough off -- set -g allow-passthrough on`), a window under TEXT_MIN + 20
  columns or 10 rows (`window 60 columns, the page needs 80 -- make it wider
  (iTerm2: Toggle Full Screen)`); `show(pdf, page)`,
  `act(key)` for the page keys (True: it was one), `wait(fd)` where it would block
  on a key (it returns when one is there, each sharper drawing drawn meanwhile),
  `refresh()` before a key is read, `ahead(pdf)` to draw a next document's page behind, `column(stream)` to
  write beside the page (lines start at its edge, a long one wrapped there and
  going on `at.indent` -- 2 -- spaces in; the
  column stays where `show` put it, and a line that moves the screen up has the
  page drawn again by the next `refresh()`), `end()` to take the pictures off, give the screen back
  and send the old versions to the Trash. The edit functions are on only where the
  host says, in one spec: `pane.functions("e-split,append,prepend,reorder",
  own="TrP")` -- comma-separated `<function>` or `<function>=<keys>`, keys in a
  row a cascade, an optional `<prefix>-` for all: that one is `e x`, `e a`,
  `e p`, `e g`; `split=es,trash=eT` names each; `all` is every function on its
  viewer key (`g r T x a p P`, off the house's `o` ok and `s` skip), `e-all` all behind `e`. An unknown function, a
  key used twice, a cascade that starts another, or one on a page key or on
  the host's own keys (`own`) is an ERROR when the host starts. Then
  `do(key, fd, put)` runs one (None: not one of them) and `undo()` takes the
  last back, each answering a `Did`: the line to say, the file shown now
  (None after trash), the files made and gone. A host checks `API`.
- **The app.** `my-pdf --install` says whether mutool and qpdf are there
  (MUTOOL, QPDF) and whether `/Applications/my-pdf.app` is this my-pdf's (its
  build id, every file of it readable by every user), and what it would do;
  `my-pdf --install go`, as root, first runs
  `brew install` for the missing ones (mupdf-tools, qpdf), then builds the app
  there, readable by every user whatever root's umask: an AppleScript applet (osacompile, signed ad hoc)
  whose "Open With > my-pdf" -- or a double-click, once it is the default --
  opens an iTerm2 window running this `my-pdf` on the file. The app it
  replaces goes to the Trash; a failed build changes nothing. The first time,
  macOS asks whether my-pdf may control iTerm2. Its icon is `my-pdf.icns`,
  beside `my-pdf` or in `../lib/`, built from `my-pdf-icon.svg` (see Learned).
- **The default for PDFs**, per user: `my-pdf --default`, as you, makes
  my-pdf.app what opens your PDFs, one line naming the app before and after;
  `my-pdf --no-default` gives them back to Preview, only when my-pdf.app had
  them. Before `--install go`, `--default` says so and changes nothing. macOS
  may ask on the Mac's screen first: both wait up to 60s for the change.
- **Config.** `my-pdf --create-config` prints the defaults: ZOOM_STEP,
  ZOOM_MAX, PAN_STEP, TEXT_MIN, PRINT_TIMEOUT, NOTE_COMMAND and the paths of MUTOOL, QPDF and TRASH.
  Searched in this order: `$MY_PDF_CONFIG`, `--config`, CONFIG_SEARCH_DIR (a key of
  `/LINKS/default/site.conf`, where that file exists), `~/.my-pdf.conf`,
  `/etc`, `/usr/local/etc`.
- **Tests.** `my-pdf --run-tests [<filter>]` (TAP; `--list` prints the run list
  `<title> TAB <function>`, `--titles <FILE>` runs exactly FILE's titles for
  `my-rollout gate`); mutool, qpdf, the terminal and LaunchServices are stand-ins;
  on a Mac one test builds the app for real, into a temp folder. What a terminal
  draws, and how fast, only a live run shows.
- **Needs** macOS and its `python3` (3.9 or later); MuPDF's `mutool` and qpdf
  (`brew install mupdf-tools qpdf` -- found in `/opt/homebrew/bin`, an Apple
  silicon Mac's; elsewhere set MUTOOL and QPDF); a `trash` command on PATH (a
  recent macOS has `/usr/bin/trash`; else set TRASH); iTerm2 or ShellFish for
  the page in the terminal, iTerm2 for the app; and `my_term.py` of
  [my-term](https://github.com/Tormen/my-term) beside `my-pdf`, or in
  `../lib/my-pdf/` of where it is installed.
- **Install.** Clone my-term and my-pdf into one folder -- here `my_term.py`
  is a link to `../my-term/my_term.py` -- and link `my-pdf` into a folder on
  PATH (`ln -s "$PWD/my-pdf/my-pdf" ~/bin/`): it finds `my_term.py` through
  the link. Then `sudo my-pdf --install go` for mutool, qpdf and the app.

## License

GPL-3.0 -- see `LICENSE`.

## Learned

### 2026-12-31 08:13  #FROM:`log show` of lsd and CoreServicesUIAgent (macOS 27.0, a `my-pdf --default` that ended in ERROR 105)

- `LSSetDefaultRoleHandlerForContentType` returned 0 while the old app still opened PDFs. 10 s later
  CoreServicesUIAgent logged `sendAction:` (a control used), then lsd `setting handler for content type
  com.adobe.pdf ... -> 0`, and the new app was set. So 0 means the request was taken, not that it is done.
- Not in the log, inferred from it: CoreServicesUIAgent showed a dialog and somebody confirmed it.

### 2026-11-30 02:50  #FROM:/usr/bin/osacompile (macOS 27.0, a real `--install go` into a temp folder)

- `-o` makes an app bundle only when the name ends in `.app`; any other name gets a compiled script,
  a plain file.
- A `tell application id "..."` block naming an app that is not installed does not compile: `Can't get
  application id "com.googlecode.iterm2". (-1728)`. A block compiled at run time (`run script "..." with
  parameters {...}`) compiles anywhere.
- An `on open` script gives a droplet: `Contents/MacOS/droplet`, `Resources/droplet.icns`, `Assets.car`,
  `Scripts/main.scpt`, `droplet.rsrc`; its Info.plist has CFBundleIconFile and CFBundleIconName
  "droplet" -- Assets.car wins over CFBundleIconFile, so both go for an icon of one's own. Its
  CFBundleDocumentTypes is `*`, role Viewer; the bundle comes signed ad hoc.

### 2026-11-30 02:34  #FROM:CoreServices (ctypes, macOS 27.0)

- `LSSetDefaultRoleHandlerForContentType` is there (deprecated, working);
  `LSCopyDefaultRoleHandlerForContentType("com.adobe.pdf")` gave `com.apple.Preview` on the Mac tried.

### 2026-11-30 02:32  #FROM:qlmanage, magick, iconutil (macOS 27.0)

- `qlmanage -t -s 1024` renders `my-pdf-icon.svg` faithfully; ImageMagick's own SVG renderer fails
  on its fonts.

`my-pdf.icns` was built from that: the 1024 px rendering cut to a rounded square (a magick
`roundrectangle 100,100 923,923 185,185` mask, CopyOpacity), scaled to 16-512 px and their @2x,
then `iconutil -c icns`. Rebuild it the same way when the SVG changes.

### 2026-11-24 00:50  #FROM:/Applications/iTerm.app/Contents/Resources/Base.lproj/MainMenu.nib (iTerm2 3.7.9)

- The menu item that fills the screen is named "Toggle Full Screen" (`strings` of the nib); its key is
  not readable there, so a hint names the item, not a key.
