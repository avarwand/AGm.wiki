# Diff and Diff Stat

Both features compare **two commits** of one repository. Check exactly **one** profile, then click **⚡ Diff** or **🔍 Diff Stat**.

---

## Commit picker

The window *Select 2 Commits to Compare: "Repository"* lists the commits, newest first:

| Column | Content |
|---|---|
| # | Running number |
| Commit ID | Short commit hash |
| Message | Commit subject (tooltip shows the full message and author) |
| Date | `YYYY-MM-DD HH:MM` |

* **Show:** Last 10 (default), Last 50, Last 100, Last 500 or All. The bottom line shows `Showing N of M commits`.
* Click a commit, then **Ctrl+click** a second one. A third selection is ignored, only two can be selected.
* **Double-click** any cell to copy its text to the clipboard.
* When exactly two commits are selected, **⚡ Run Diff** / **📊 Run Diff Stat** becomes active.

The older of the two selected commits is always used as the "from" side, the newer as the "to" side.

---

## Diff Stat window

Shows `git diff --stat <old> <new>`:

* the summary line (`3 files changed, 42 insertions(+), 5 deletions(-)`) on top,
* one line per file, file names in blue, `+` in green and `-` in red.

---

## Diff window

A coloured, readable version of `git diff <old> <new>`.

### Upper section

* summary: `🔀 old → new | N files changed, …`
* the file list with change bars
* **🔍 Search** with **▲ Prev**, **▼ Next**, **✕** (clear) and a counter `3 of 17`. The search updates while you type, `Enter` jumps to the next match.

### Lower section: the diff

| Element | How it looks |
|---|---|
| 📄 **File header** | One bar per changed file |
| ℹ️ **Blob change** | Old → new object ID and the file mode explained in words (regular file, executable file, symbolic link, gitlink (submodule)) |
| 📤 / 📥 **Old / new file** | Including "file was created" / "file was deleted" |
| 🔍 **Hunk header** | Translated to plain English, for example *Hunk, from line 12 in 'index.html', 4 old line(s) → line 12, 6 new line(s)* |
| Added lines | Green background, `+` |
| Removed lines | Red background, `-` |
| Context lines | Grey |
| Line numbers | Two columns: old line number and new line number |
| ⚠️ Binary files | Highlighted notice |

### Resize and zoom

* **Drag the bar** between the upper section and the diff to give either part more room.
* Zoom with **−** / **+** / **Reset**, `Ctrl++`, `Ctrl+-`, `Ctrl+0` or `Ctrl+mouse wheel` (60 % to 300 % of the default size). The scroll position and the current search match are kept when zooming.
* The window can be maximised.
