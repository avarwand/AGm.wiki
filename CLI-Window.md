# CLI Window

The CLI window is a small terminal inside AGm, with **one tab per repository**. Use it for anything the buttons do not cover: resolving conflicts, `git rebase -i`, `git lfs`, `git remote set-url`, …

---

## Open

1. Check one or more profiles.
2. Click **💻 CLI**.

A tab opens for every checked repository (an already open repository is just brought to the front). The profiles are unchecked again afterwards.

The window stays open independently of the main window. Closing the last tab hides it.

---

## Using the terminal

* Type a command and press `Enter`. The command runs in the repository folder.
* Any shell command works, not only Git commands.
* The prompt shows the folder name: ` my-project $ `
* While a command runs, the input is locked. Commands that wait for keyboard input are not supported (use `-m` for commit messages, for example).

### Autocomplete

Start typing and a list of 50+ common Git commands appears (`git status`, `git push --force-with-lease`, `git rebase -i HEAD~`, `git submodule update --init --recursive`, …). Press `Tab` to accept.

### History

`↑` / `↓` walk through the commands you entered in this tab.

### Clear

Type `clear` or `cls`, press `Ctrl+L`, or click **Clear**.

---

## Colours

* `git status`: untracked, staged and unstaged files in the same colours as the Output Log
* `git blame`: every commit ID gets its own colour
* Error output: red
* Exit codes other than 0 are shown as `[exit N]`

---

## Shortcuts

| Key | Action |
|---|---|
| `Enter` | Run the command |
| `Tab` | Autocomplete |
| `↑` / `↓` | Command history |
| `Ctrl+L` | Clear the terminal |
| `Ctrl++` / `Ctrl+-` / `Ctrl+wheel` | Zoom (7 to 28 pt, saved) |
| `Ctrl+W` | Close the current tab |
| `Ctrl+1` … `Ctrl+9` | Switch to tab 1 … 9 |

---

## Appearance

Opacity, background, tab colour, text colour, text size and status colours are set in **Help → Settings… → 💻 CLI**. See [Settings](Settings).
