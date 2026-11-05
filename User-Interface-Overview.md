# User Interface Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│ File  SSH  Profiles  Git  Help                               (menu bar)  │
├──────────────────────────────────────────────────────────────────────────┤
│ ⚡ AGm | Avarwand Git manager                           👤 Your Name     │
├────────────────────┬─────────────────────────────────────────────────────┤
│ 📁 Profiles        │ 💬 Commit Message            │ 🏷 Add a tag         │
│ Refresh  All  None │──────────────────────────────────────────────────── │
│ 🔍 Filter…         │ ⚡ Git Operations (6 × 5 button grid)               │
│ ✅ Synced 🔴 Untr. │──────────────────────────────────────────────────── │
│ ┌────────────────┐ │ [ progress bar ]                                    │
│ │ ☑ Project A    │ │──────────────────────────────────────────────────── │
│ │ ☐ Project B    │ │ ⏱ Auto-commit Timer                                 │
│ │ …              │ │──────────────────────────────────────────────────── │
│ └────────────────┘ │ 📋 Output Log                                       │
│ 3 profiles | 1 ch. │                                                     │
│ ＋Add ✎Edit ✕Remove│                                                     │
│ 📂 Import  💻 CLI  │ 🔍 zoom  ↕ spacing                    📋 Copy Log   │
│ Exit               │                                   ✅ Git is here!   │
└────────────────────┴─────────────────────────────────────────────────────┘
```

---

## Menu bar

| Menu | Entries |
|---|---|
| **File** | Load Config… (`Ctrl+O`), Save Config (`Ctrl+S`), Save Config As… (`Ctrl+Shift+S`), Reset to Default Path, Reset to Default Config, Exit (`Ctrl+Q`) |
| **SSH** | SSH Setup Assistant (new computer)…, Config the SSH…, Manage SSH Keys… |
| **Profiles** | Add Profile… (`Ctrl+N`), Select All (`Ctrl+A`), Select None (`Ctrl+Shift+D`) |
| **Git** | Git Identity (user.name / user.email)… |
| **Help** | Settings…, Manual and Info (with **Check for Updates**, see [Updates](Updates)) |

While an operation is running, the whole menu bar and all operation buttons are disabled. Only **🛑 Stop** stays active.

---

## Header

* **⚡ AGm | Avarwand Git manager**
* **👤 identity button** (top right): shows your global Git name. Green = set, orange = missing. Click to open [Git Identity](Git-Identity).

---

## Left panel: profiles

See [Profiles](Profiles).

* **Refresh**: re-checks the Git status of all profiles
* **All / None**: check / uncheck all profiles
* **Filter field**: filters by profile name
* **✅ Synced / 🔴 Untracked**: show only clean or only changed repositories
* **Profile list**: checkbox, name, path and (after the first remote operation) the remote URL
* **Count line**: `N profiles | M checked`
* **＋ Add, ✎ Edit, ✕ Remove**
* **📂 Import Folders…**, **💻 CLI**
* **Exit**

---

## Right panel

| Section | Page |
|---|---|
| 💬 Commit Message + 🏷 Add a tag | [Commit Message and Tags](Commit-Message-and-Tags) |
| ⚡ Git Operations | [Git Operations](Git-Operations) |
| Progress bar | [Git Operations](Git-Operations#progress-bar) |
| ⏱ Auto-commit Timer | [Auto-Commit Timer](Auto-Commit-Timer) |
| 📋 Output Log | [Output Log](Output-Log) |

The right panel scrolls horizontally if the window is too narrow, so button labels are never cut off.

---

## Status bar

The bottom line shows short messages, for example `Ready • 12 profiles loaded`, `Running operation…` or `Config saved → <path>`.

---

## Small screens

AGm uses the real Windows display scaling and shrinks its interface automatically on small screens, so everything fits. Large monitors stay unchanged. You can also choose a fixed **Interface size** in **Help → Settings… → 🖥 Display**, see [Settings](Settings#-display).

Windows that are still too big for the screen get a **scroll bar**, so every button stays reachable.

---

## Notifications

Some actions show a large, centred notification that fades out after about 4 seconds, for example after a successful clone, after copying the log or after loading / saving a config.
