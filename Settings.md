# Settings

**Help → ⚙️ Settings…** has three tabs: **📋 Output Log**, **💻 CLI** and **🖥 Display**. Every tab has a live **Preview** and a **↺ Reset to Default** button. Click **OK** to apply and save, **Cancel** to discard.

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

## 🖥 Display

| Setting | Choices | Default |
|---|---|---|
| **Interface size** | Automatic (recommended), 60 %, 70 %, 80 %, 90 %, 100 %, 110 %, 125 %, 150 % | Automatic |

**Automatic** uses the real Windows display scaling and:

* keeps the **normal size on large monitors** (for example a 24" Full HD screen),
* **shrinks the whole interface on small screens** (for example a 14" laptop with 125 % or 150 % Windows scaling), so every window and button fits.

The tab shows the automatic value for your screen and the size that is currently used.

Choose a **fixed size** if you prefer AGm larger or smaller than the automatic value.

> ⚠️ A change takes effect **after restarting AGm**.

### Windows larger than the screen

If a window is still too big for the screen, AGm makes it fit the screen and adds a **scroll bar**, so every button stays reachable.

---

## Other saved settings

AGm also remembers, without a separate setting:

* the SSH directory (**SSH → Config the SSH… → Change the path**),
* the CLI text size after zooming in the CLI window,
* whether the start-up SSH reminder should be shown again,
* the update check settings (see [Updates](Updates)).
