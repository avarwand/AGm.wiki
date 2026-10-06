# Settings

**Help → ⚙️ Settings…** has two tabs. Every tab has a live **Preview** and a **↺ Reset to Default** button. Click **OK** to apply and save, **Cancel** to discard.

All settings are stored in the [Configuration File](Configuration-File).

---

## 📋 Output Log

| Setting | Range | Default |
|---|---|---|
| **Font Family** | Any installed font (type or choose) | Consolas |
| **Text Size** | 7 to 22 pt | 7 pt |
| **Line Spacing** | 80 % to 300 % | 100 % |

Text size and line spacing can also be changed directly below the log.

---

## 💻 CLI

| Setting | Range | Default |
|---|---|---|
| **Window Opacity** | 10 % to 100 % | 100 % |
| **Background Colour** | Colour picker | `#0d1117` |
| **Tab Name Background** | Colour picker | `#161b22` |
| **CLI Text Size** | 7 to 28 pt | 11 pt |
| **Text Colour** | Colour picker | `#c9d1d9` |

### Status colours

Used for `git status` output in **both** the Output Log and the CLI window:

| Setting | Default |
|---|---|
| **Untracked files** | `#89dcff` (light blue) |
| **Staged changes** | `#40c057` (green) |
| **Unstaged changes** | `#f38ba8` (red) |

---

## Other saved settings

AGm also remembers, without a separate setting:

* the SSH directory (**SSH → Config the SSH… → Change the path**),
* the CLI text size after zooming in the CLI window,
* whether the start-up SSH reminder should be shown again.
