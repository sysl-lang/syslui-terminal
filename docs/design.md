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

**Who has the mouse is decided at the press**, and kept to the release: the program if it asked,
unless Shift was held or a link was pressed with the shortcut key.

**A link opens at the release**, if the pointer has not moved further than a click wanders, and for
the first click of a run only. An address is passed on only if its scheme is allowed and every
character in it is one an address is written in.

## Limits

- Hovering looks for addresses around the pointer on every frame.
- A Meta chord with Shift on a punctuation key is named by the unshifted key.

**The wheel on the alternate screen** sends arrows where the view's `wheel_sends_arrows` or the
program's mode 1007 says so. The setting is on by default, unlike the mode in `vterm` and xterm,
because most Mac terminals do it and a person in `less` expects the wheel to scroll.
