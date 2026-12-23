# syslui-terminal design

The second of the three stages `vterm`'s design names: the view between the core, which knows nothing
of a window, and a program that is a terminal. `forgeide` docks it, through avin-lang/ui.

```
the program's output ──► feed ──► vterm.Terminal ──► rows laid out ──► syslUI Canvas
keys, mouse, wheel, paste ──► vterm's encoders ──► on_input ──► the program
```

| file | what |
|---|---|
| `view.sysl` | `TerminalView`: the frame, keys, the pointer, links, scrolling |
| `layout.sysl` | a row of cells as runs of text and bars of colour, and when one still stands |
| `selection.sysl` | places that follow their rows; words, lines, and the text between two places |
| `palette.sysl` | a program's colours to a canvas's |
| `highlight.sysl` | ranges the owner marked, and what of them is in sight |
| `shell/shell.sysl` | `Shell`: the view joined to `vterm.pty`, a module of its own because it needs POSIX |

## Decisions

**The view does nothing but say.** Bytes, a new size, a link, text for the clipboard are each a
callback. The surface has no type parameter in it, so another language can wrap it.

**State is the view's, not the tree's.** An application makes one `TerminalView` and returns the same
one from every build of its tree, as it does a code editor.

**The view's size decides the terminal's.** The scrollbar's strip is always kept: a column that went
away when the first line scrolled off would reflow everything. A view given less than two columns or
a row is one being hidden, and is left as it was.

**A column's width is measured over 1024 characters.** A canvas measures in whole points, and at an
advance of 8.4 the eightieth column would be 32 points out. Columns are placed by the fractional
advance, each rounded once.

**A row is drawn in runs.** One fill for each stretch of one background, one text for each stretch of
one colour. A wide character, one with combining marks, and one whose own advance is not a cell's are
drawn alone, so none can push what follows off the grid. syslUI paints a whole frame every time, so
what is saved is the laying out: a row's runs are kept until its cells change, and follow it as it
scrolls. A run is of one style too. Whether a style's face is on the regular one's grid is asked once
a frame, and only when a cell of it is laid out; one that is not has no runs.

**Nothing blinks.** A blinking cell or cursor would need a frame drawn on a clock in a view that is
otherwise still; both are drawn steady.

**Rows are one line where `vterm` says so** (`Terminal.continues`), for copying, words and links.

**A row's storage is its name.** Line numbers change under a full scrollback, but a row keeps its
storage from the screen to the end of the scrollback, so an end of a selection holds the row. When
the row is gone -- scrolled out, reflowed, on the other screen -- the selection is dropped rather than
moved to other text.

**A highlight is held by line id and first row.** A search can find hundreds of thousands of places,
so they are not each looked for every frame: they are kept in order of `lines_dropped() + line`, the
ones near the view are found by halving, and each is checked against its row, which is looked for
on the screen if a scroll region moved it. A highlight is on cells, not on text: a program that
writes over them keeps the mark until the owner highlights again. A reset lets them all go.

**Highlights are carried over a new size.** A painted view learns its size inside the frame that draws
it, after the owner's turn, and a search answers nothing until it has read the new lines, so telling
the owner could not fill that frame. The view carries them: a reflow keeps the written characters and
their order, so each end is held as the number of written cells from it to the newest, which also
stands when the oldest lines are trimmed. The alternate screen is cut rather than reflowed, so a range
on it stays on its cells; the scrollback behind it is reflowed with a screen that cannot be seen, so
ranges there are let go.

**A character drawn by itself is kept to its cells** (`Canvas.text_in`), as is the cursor's; a run is
drawn with `text`, since fitting it would move all of it for one character from another face. The
Powerline separators are always by themselves.

**One character is one thing to the eye, whatever it is to the program.** Without mode 2027 a flag, a
joined emoji or a skin tone is in several cells, and `vterm`'s `cluster_at` puts them together: it is
drawn once, centred over all the columns the program counted, in its first cell's pen, background and
lines included. A selection, a highlight, a double-click and a drag take it whole. Only a cell marked
as joined is asked about, so other text costs nothing more.

**The cursor covers what the program says it is on**, the cells of one part, and the character stays
where it is drawn. A block shows the piece of the picture over it, with the ground as its ink for a
glyph of outlines. So a line editor's cursor is where its next erase acts, and nothing moves or
changes size as the cursor passes.

**Padding is no part of the text.** The column a wide character did not fit in (`Terminal.padded`) is
not copied and does not end a word. A wrapped row's other blanks, written or not, are copied.

**A failure to send does not stop `Shell` reading.** A program that has ended refuses input while what
it wrote last is still unread. Linux ends such a terminal's output with `EIO`, which `vterm.pty` takes
as its end.

**Highlights are the theme's warning colour** mixed into the ground, so neither is the selection's:
35 parts in 100, and 65 with a ring for the current one. They are drawn over the selection, so that a
match inside one can be seen.

**Who has the mouse is decided at the press**, and kept to the release: the program if it asked,
unless Shift was held or a link was pressed with the shortcut key.

**A link opens at the release**, if the pointer has not moved further than a click wanders, and for
the first click of a run only. An address is passed on only if its scheme is allowed and every
character in it is one an address is written in.

## Limits

- Hovering looks for addresses around the pointer on every frame.
- A Meta chord with Shift on a punctuation key is named by the unshifted key.
- A colour emoji needs a colour face among the canvas's fallbacks; without one its parts are drawn as
  the faces have them, fitted to the character's cells.
- A canvas does not shape text, so the parts of an Indic or other joining script that make one
  cluster are drawn side by side at their own advances, centred over the cluster's columns.

**The wheel on the alternate screen** sends arrows where the view's `wheel_sends_arrows` or the
program's mode 1007 says so. The setting is on by default, unlike the mode in `vterm` and xterm,
because most Mac terminals do it and a person in `less` expects the wheel to scroll.
