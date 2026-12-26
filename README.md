# A text editor, built from scratch

A terminal text editor in pure Python and `curses`, with every line stored as a **persistent rope**. I built it to find out what really happens between pressing a key and seeing a character: cursor math, undo history, scrolling, and how to edit text without copying it.

![The editor running in a terminal](screenshots/editor-demo.png)

<details>
<summary>Another screenshot: editing code</summary>

![Editing code in the editor](screenshots/code-demo.png)

</details>

## Run it

You need Python 3 and nothing else on macOS or Linux.

```bash
git clone https://github.com/mohsinakh/text-editor.git
cd text-editor
stty -ixon        # lets Ctrl+S and Ctrl+Q reach the editor
python3 main.py
```

Many terminals use `Ctrl+S` to pause output, so without `stty -ixon` the screen can appear to freeze when you save. If that happens, press `Ctrl+Q` to resume.

On Windows, run `pip install windows-curses` first, skip the `stty` line, and start it with `python main.py`.

## Controls

| Key | Action |
|---|---|
| Type, `Enter`, `Backspace` | Edit text |
| Arrow keys | Move the cursor |
| `Ctrl+O` or `F2` | Open a file |
| `Ctrl+S` | Save, asking for a name the first time |
| `Ctrl+U` / `Ctrl+R` | Undo / redo |
| `Ctrl+Q`, `Ctrl+C` or `Esc` | Quit straight away, **without asking to save** |

## How the text is stored

The storage went through three versions, and each one showed why the next was needed.

1. **A list of strings.** Simple, but undo meant copying the whole buffer on every keystroke.
2. **A buffer per line with its own cursor.** An experiment along the lines of a gap buffer, kept in `gap_buffer.py`. Undo still copied whole lines.
3. **A persistent rope per line.** This is what the editor uses now.

A rope is a binary tree whose leaves hold small pieces of text. An edit never changes the existing tree. It builds new nodes along the path to the edit and shares all the others with the old version:

```text
before:      root               after typing in B:    root'
            /    \                                   /     \
           A      B                                 A       B'
                                          (same A as before)
```

That makes undo simple. Before each edit, the editor remembers the current root of every line. Undo puts those roots back, and no text is copied.

Two more details:

- **Leaves hold up to 64 characters** before they split, so short lines stay as a single node.
- **Trees are rebalanced regularly.** Typing 3,000 characters at the end of a line without rebalancing gives a tree 92 levels deep. Rebalancing brings it down to 7.

## How the code is organized

```text
main.py                  starts curses and runs the main loop
editor/
├── rope_tree.py         the persistent rope: insert, delete, split, concat, rebalance
├── buffer.py            lines, editing operations, undo and redo
├── cursor.py            cursor position and scrolling
├── input_handler.py     maps keys to actions
├── render.py            draws the visible part of the file
├── file_manager.py      open and save prompts
├── constants.py         rebalance and scroll settings
└── gap_buffer.py        the earlier experiment, no longer used
test_gap.py              a small script that exercises gap_buffer.py
```

`buffer.py` and `rope_tree.py` know nothing about the screen, so the text engine can be used without curses:

```python
from editor.buffer import TextBuffer

buf = TextBuffer()
for ch in "hello":
    buf.save_state()
    buf.insert_char(ch)

buf.undo()
print(buf.get_text_lines())  # ['hell']
```

## Known limits

- Only printable ASCII can be typed, and there is no copy, paste or search yet.
- Opening a file that does not exist closes the editor with an error.
- An undo step stores one reference per line, so it grows with the number of lines, though not with their length.
- Node lengths are recalculated rather than cached, so finding a position in a very long line costs more than the O(log n) a rope can reach.

## Next

- Cache node lengths in the rope
- Ask before quitting with unsaved changes
- Search and replace, copy and paste, word jumps
- Syntax highlighting

## License

MIT. Learn from it, fork it, take it apart.

---

[Mohsin Abbas](https://github.com/mohsinakh) · [Portfolio](https://mohsinkhan.online) · [LinkedIn](https://www.linkedin.com/in/mohsin-abbas-7252b126b)
