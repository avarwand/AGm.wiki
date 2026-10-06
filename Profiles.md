# Profiles

A **profile** is a local Git repository known to AGm. It has:

* a **name** (shown in double quotes in the log, for example `"My Project"`)
* a **path** to the repository folder
* automatically detected **remote name and URL**
* optionally stored **credentials** (HTTPS username / token, SSH passphrase)

Profiles are saved in the [Configuration File](Configuration-File).

---

## Checked vs. selected

This is the most important concept in AGm:

| | How | Used for |
|---|---|---|
| **Checked** | Tick the checkbox in the row | All Git operations, CLI, Auto-commit Timer, Tag, Reset, Diff, Submodules |
| **Selected** | Click on the row (Ctrl+click / Shift+click for several) | **✎ Edit** (exactly 1 selected) and **✕ Remove** (1 or more selected) |

---

## Add a profile

Click **＋ Add** or use **Profiles → Add Profile…** (`Ctrl+N`).

| Field | Description |
|---|---|
| **Profile Name** | Any name, for example `My Project` |
| **Repo Path** | The repository folder. **Browse…** fills in the name automatically from the folder name if the name is empty. |

While you type the path, AGm validates it:

* ✅ **Valid Git repository detected.**
* ⚠️ **Path does not exist.**
* ⚠️ **No .git folder found, may not be a Git repo.**

A `.git` **file** (as used by submodules and worktrees) is accepted as well.

A path can only be added once. If it already exists, AGm shows **Duplicate**.

---

## Import many folders at once

Click **📂 Import Folders…**.

1. Click **➕ Add Folder…**. A folder browser opens in which you can select **several folders** with `Ctrl` / `Shift`.
2. Every folder becomes a row: **Profile Name** (editable with a double-click), **Path**, **Status** (✅ Git repo or ⚠️ No .git found).
3. Remove unwanted rows with **✕ Remove Selected**.
4. Click **Import All →**.

Folders whose path already exists as a profile are skipped. The status bar reports, for example, `✅ 5 profile(s) imported. (2 duplicate(s) skipped)`.

---

## Edit a profile

Select exactly **one** row and click **✎ Edit**. You can change the name and the path.

## Remove profiles

Select one or more rows and click **✕ Remove**. AGm lists the profiles and asks for confirmation. Only the profile is removed from AGm, the repository on disk is not touched.

---

## Status colours

After start-up, after every operation and when you click **Refresh**, AGm runs

```
git --no-optional-locks status --porcelain
```

for all profiles **in parallel** (up to 16 at the same time). `--no-optional-locks` makes sure the check never waits for or blocks a Git process that is running at the same moment.

| Colour | Meaning |
|---|---|
| 🟢 green name and background | Clean, nothing to commit |
| 🔴 red name and background | Modified, staged or untracked files |
| no colour | Not checked yet, or folder / repository not found |

---

## Search and filter

* **🔍 Filter by profile name…**: shows only profiles whose name contains the text
* **✅ Synced**: shows only clean repositories
* **🔴 Untracked**: shows only repositories with changes

The two checkboxes exclude each other and can be combined with the name filter. Hidden profiles are not counted in the count line.

---

## Count line

`12 profiles | 3 checked`: the number of visible profiles and how many of them are checked.

---

## Remote information

At the beginning of every operation AGm reads the push remote (`git remote -v`) of each repository and shows it in the log:

```
🔗 Remote: [origin] git@github.com:user/repo.git
🌿 Branch: main
```

If the remote name or URL changed, it is saved in the profile and shown in the profile row after the path (`path → remote URL`).

---

## Open the folder

**Double-click** a profile row to open the repository folder in Explorer (Windows), Finder (macOS) or the default file manager (Linux, `xdg-open`).

---

## CLI button

**💻 CLI** opens one terminal tab for each checked profile. See [CLI Window](CLI-Window).
