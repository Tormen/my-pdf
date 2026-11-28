# my-pdf

A PDF's pages in the terminal, fast: the first page visible, and its keys
working, as early as possible. Standalone, and as a module other tools embed
-- my-docs' `sort` shows its page through it.

    my-pdf report.pdf                    # view it: PageDown/PageUp, + - 0 zoom, the arrows pan, q quits
    my-pdf pages report.pdf              # every page small: type p9a5, Enter
    my-pdf reorder p9a5 p8b3 report.pdf  # the same without asking
    my-pdf report.pdf reorder p9-11a5    # the file first works for every verb
    my-pdf rename report.pdf "2026-11 report"   # .pdf kept, same folder
    my-pdf trash report.pdf old.pdf      # to the Trash
    my-pdf print report.pdf              # Preview's print dialog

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
- **Reordering.** `o` in the viewer, or `my-pdf pages <FILE>`, shows every
  page small with its number under it, as large as lets them all fit
  (PageDown/PageUp for more). A move is typed on the line at the bottom and
  Enter does it: `p9a5` puts page 9 after page 5, `p8b3` page 8 right before
  page 3, `p9-11a5` pages 9 to 11 after page 5. Several on one line name pages
  by the numbers shown when it was typed, so `p9a5 p8b3` is 1 2 8 3 4 5 9 6 7
  ... -- the numbers never shift mid-line. The overview is drawn again in the
  new order, numbered anew; Enter on an empty line or Esc goes back. A page
  the file does not have, or a move onto its own pages, is refused and nothing
  moves. `my-pdf reorder <MOVE>.. <FILE>` does the same without asking (the
  moves and the file in any order; `my-pdf <FILE> reorder <MOVE>..` too) and
  says the new order in one line.
- **Rename, trash, print.** In the viewer `r` renames on an edit line (Tab
  completes as far as the folders and PDFs agree, a second Tab lists them),
  `T` puts the file in the Trash and ends the viewer, `P` opens Preview's print
  dialog (waited for PRINT_TIMEOUT; cancelled is said, not an error). A bare
  new name stays in the file's folder and keeps its extension when it has
  none; a path goes where it says. A rename never goes over a file there, nor
  into a folder that is not; `u` takes it back (refused when the old name was
  taken meanwhile). The same as verbs: `rename <FILE> <NEW>`, `trash
  <FILE>..` (one missing is an ERROR line, the others still go), `print <FILE>`.
- **Nothing is lost.** A change is written whole beside the file by qpdf --
  its bookmarks and text layer kept -- then takes the file's place in one
  rename. The version it replaced goes to the Trash (TRASH): at once from the
  command line, when the viewer ends from the viewer -- until then `u` takes
  the last change back, then the one before. What a run that ended early left
  beside a file (`.<name>.my-pdf-old-<n>`, `.<name>.my-pdf-new`) goes to the
  Trash the next time the file is viewed, said in one line.
- **Fast.** The page is drawn by MuPDF's `mutool` at the window's size straight
  into memory, the margin found on those pixels, the picture sent as PNG --
  never a file, never decoded twice. While a page is shown, the next and the
  previous one are drawn behind it. When the sharp drawing takes longer than a
  quick blurry one (a busy Mac), the blurry one shows first and the sharp one
  is drawn over it; on a quiet Mac only the sharp one is shown. `-V` says how
  long the first picture took.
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
  page drawn again by the next `refresh()`), `end()` to give the screen back. A
  host checks `API`.
- **Config.** `my-pdf --create-config` prints the defaults: ZOOM_STEP,
  ZOOM_MAX, PAN_STEP, TEXT_MIN, PRINT_TIMEOUT and the paths of MUTOOL, QPDF and TRASH. Searched in
  this order: `$MY_PDF_CONFIG`, `--config`, CONFIG_SEARCH_DIR (a key of
  `/LINKS/default/site.conf`, where that file exists), `~/.my-pdf.conf`,
  `/etc`, `/usr/local/etc`.
- **Tests.** `my-pdf --run-tests [<filter>]` (TAP); mutool, qpdf and the
  terminal are stand-ins. What a terminal draws, and how fast, only a live run shows.
- **Needs** macOS and its `python3` (3.9 or later); MuPDF's `mutool` and qpdf
  (`brew install mupdf-tools qpdf` -- found in `/opt/homebrew/bin`, an Apple
  silicon Mac's; elsewhere set MUTOOL and QPDF); a `trash` command on PATH (a
  recent macOS has `/usr/bin/trash`; else set TRASH); iTerm2 or ShellFish for
  the page in the terminal; and `my_term.py` of
  [my-term](https://github.com/Tormen/my-term) beside `my-pdf`, or in
  `../lib/my-pdf/` of where it is installed.
- **Install.** Clone my-term and my-pdf into one folder -- here `my_term.py`
  is a link to `../my-term/my_term.py` -- and link `my-pdf` into a folder on
  PATH (`ln -s "$PWD/my-pdf/my-pdf" ~/bin/`): it finds `my_term.py` through
  the link.

Coming: split, append, prepend -- in the viewer, on the
command line and embedded, with the embed spec (my-docs' `e`) -- and
`--install` with an app, `--default`.

## Learned

### 2026-11-24 00:50  #FROM:/Applications/iTerm.app/Contents/Resources/Base.lproj/MainMenu.nib (iTerm2 3.7.9)

- The menu item that fills the screen is named "Toggle Full Screen" (`strings` of the nib); its key is
  not readable there, so a hint names the item, not a key.
