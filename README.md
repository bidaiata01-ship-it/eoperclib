# clip.eo

Copy text to the clipboard from eo, like `pyperclip.copy` in Python. Written in eo, with no changes to the language.

```eo
from clip {Copy}

var copier @Copy = Copy()
copier.copy "Hello World"      # now Ctrl+V pastes it anywhere
```

Or without an object:

```eo
import clip
clip.copy "Hello World"
```

## Copy

| | |
|---|---|
| `copier.copy(text)` | Copies the text and returns `true`, or `false` with the reason in `copier.error` |
| `copier.clear()` | Empties the clipboard |
| `copier.ready()` | `true` if the program is running in a terminal |
| `copier.last` | The last text copied |
| `copier.history` | Everything copied, in order |
| `copier.count` | How many copies worked |
| `copier.log = true` | Prints `[clip] ...` when a copy fails |

Arabic and emoji are copied correctly.

## How it works

eo can't reach the Windows clipboard on its own, so the library prints a special terminal code (OSC 52), and the terminal puts the text on the clipboard.

- It works in **Windows Terminal** (the default terminal in Windows 11) and most modern terminals.
- It doesn't work in the old black console (conhost), or when the output isn't a terminal (for example, `eo main.eo > out.txt`). Then `copy` returns `false`.
- In the VS Code terminal it depends on your VS Code version and settings.
- There is no `paste`: terminals don't let programs read the clipboard, for safety. Pasting needs a new built-in function in eo.
