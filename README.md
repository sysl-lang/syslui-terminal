# syslui-terminal

A terminal for a [syslUI](https://github.com/sysl-lang/syslui) window: a view that draws a
[`vterm`](https://github.com/sysl-lang/vterm) `Terminal` and turns keys, clicks and the wheel into
what the program in it expects. Links in the output are clickable.

```hocon
dependencies {
  syslui-terminal { git = "github.com/sysl-lang/syslui-terminal", version = "0.1.0" }
}
```

The module is `sh.sysl.ui_terminal`. A program naming this package gets syslUI and vterm with it. It
needs sysl 0.23.0, and in a `syslui-sdl` window syslui-sdl 0.3.0 or later, which delivers Ctrl
chords, Meta and the window's focus.

## With a program running in it

```scala
import sh.sysl.ui_sdl.{app, run}
import sh.sysl.ui_terminal.shell.open_shell

val sh = open_shell(1, "/bin/zsh", on_open = uri -> show_in_browser(uri)).expect("a shell")

run(app("Terminal", () -> sh.view, () -> 0x22262F, on_frame = dt -> sh.tick())).unwrap()
```

`sh.sysl.ui_terminal.shell` joins the view to a pseudo-terminal. Call `tick` once a frame; it never
waits, and `arrived` is how many bytes it showed. It reads for 8 ms at most, so a program writing without
end leaves the window its frames; while `arrived` is not 0 there may be more, so tick again at the next
frame. The terminal needs a monospaced face.

| `Shell` | |
|---|---|
| `view`, `pty` | the `TerminalView`, and the `vterm.pty.Pty` behind it |
| `tick(spend = TICK)` | shows what the program wrote, reading for about `spend`; false once it has closed its terminal |
| `resize(rows, cols)` | for a view that is not being painted; a painted one sets the size itself |
| `write(bytes)` | typed input |
| `pid()`, `fd()` | the program's process, the terminal's descriptor |
| `failure()`, `write_failure()` | why the program can no longer be read; the first input or size that could not be sent, which does not stop the reading |
| `kill(signal)`, `status()`, `close()` | a signal (`TERM`), how it ended, hang up |

## The view by itself

The view owns no process, opens nothing and touches no clipboard. It says what happened, and the
application does it.

```scala
import sh.sysl.ui_terminal.terminal_view
import sh.sysl.vterm.terminal

val view = terminal_view(terminal(24, 80), 1, bytes -> to_the_program(bytes),
                         on_resize = (rows, cols) -> tell_the_program(rows, cols),
                         on_open = uri -> show_in_browser(uri))

view.feed(output)
```

| argument | |
|---|---|
| `term: &Terminal` | the terminal shown; `view.term` is where to read its title and its bells |
| `id: int` | routes the keyboard; unique among the window's editable views |
| `on_input([]const u8)` | every byte for the program: keys, pastes, mouse reports, answers. Called while a frame is painted, so it must not wait |
| `on_resize(rows, cols)` | the size there is room for, on the first frame and whenever it changes |
| `on_open(uri)` | a link was clicked |
| `on_hover(uri)` | the link under the pointer, `""` when it leaves |
| `on_copy(text)` | text for the clipboard |
| `on_paste()` | asks for the clipboard to be handed to `paste` |

| method | |
|---|---|
| `feed(bytes)` | shows what the program wrote, and sends back what it asked for |
| `paste(text)` | a paste, bracketed when the program asked for that |
| `selected()`, `deselect()` | the selection's text; none |
| `select(from_line, from_col, to_line, to_col)`, `select_all()` | a selection made by the application; lines as `Terminal.line` numbers them, the end column excluded |
| `highlight(ranges, current)`, `clear_highlights()` | marks `vterm.TextRange`s behind their text, one of them more strongly |
| `resize(rows, cols)` | the size, for a view that is not being painted |
| `to_bottom()` | shows the newest line |
| `set_palettes(dark, light)` | the sixteen base colours for a dark theme and a light one |
| `allow_scheme(name)` | makes links of another scheme clickable |

| setting | default | |
|---|---|---|
| `view.option_as_meta` | `false` | Alt, Option on a Mac, is a Meta key: Meta+b sends ESC and `b`. Off, Option composes accents |
| `view.wheel_sends_arrows` | `true` | the wheel sends cursor keys on the alternate screen. Off, only for a program that asked with mode 1007 |

## What it does

- **Drawing.** 16, 256 and true colour, bold, italic, faint, inverse, hidden, underline (single and
  double, in a colour of its own), strike and overline; wide and combining characters; the cursor as
  a block, an underline or a bar, hollow when the view or its window does not have the keyboard. The
  default colours are the theme's `ink` and `ground`. Bold also brightens the eight base colours, as
  xterm does. The faces are the canvas's; a face that is not on the regular one's grid has its
  characters placed one at a time.
- **Clusters.** A flag, a joined emoji or a skin tone draws as one character, with mode 2027 on or
  off. With it off the character spans the columns the program counted, and the cursor covers the
  cells of whichever part the program is on. Selections and highlights take it whole.
- **Nothing blinks.** Blinking text and a blinking cursor are drawn steady.
- **Links.** What a program marked with OSC 8, and `http://` and `https://` addresses in its output,
  wrapped ones whole. The pointer underlines every piece. A click opens; where the program takes the
  mouse, a click with the shortcut key (⌘ on a Mac, Ctrl elsewhere) does.
- **Selection.** Drag, double-click for a word, triple-click for a line, Shift and a click to extend.
  Rows the terminal wrapped copy as one line. A selection stays on its text as the text scrolls.
- **Finding.** `vterm`'s `search` finds, a step a frame; `highlight` shows what it found and
  `view.term.show_line` goes to one:

  ```scala
  var q = search("error", ignore_case = true)

  val more = q.step(&*view.term)               // again next frame while true, and after output
  val found = q.ranges(&*view.term)

  view.highlight(found.view(), int(found.len()) - 1)
  ```

  Highlights stay on their text over a new size, so the frame that finds one draws them; the search
  then reads the new lines.
- **Keys.** ⌘C and ⌘V, or Ctrl-Shift-C and Ctrl-Shift-V, copy and paste. Ctrl-C is the program's.
  Shift-PageUp and Shift-PageDown go through the scrollback, and typing returns to the newest line.
- **The mouse** goes to a program that asked for it; Shift takes it back. The wheel scrolls back
  through the output, and is arrow keys on the alternate screen.
- **Focus.** A program that asked (mode 1004) is told when the view gains or loses the keyboard,
  whether to another view or because the window lost it.

**A link's text need not say where it goes.** `on_open` and `on_hover` are given the real address, and
only `http`, `https` and `mailto` are links until `allow_scheme` says otherwise.

## Not yet

- **A curly underline** is a straight one.
- **Meta and Shift with a punctuation key** sends the key's unshifted character: a chord arrives
  named by the key, and what Shift makes of `.` is the keyboard layout's to say. Letters are right.

`docs/design.md` says how it is put together.

## Tests

`sysl test .` — headless: events are sent to the view, and what it drew and sent is read back. The
shell's tests run a real `/bin/sh`.

## Licence

ISC — see `LICENSE`.
