# Output Log

The **📋 Output Log** shows everything AGm does: the commands it runs and Git's output, coloured and grouped per repository.

---

## Structure of a run

```
════════════════════════════════════════════════════
  ▶  Stage → Commit → Push
  🕐  2026-10-05 14:32:10
  📦  2 profile(s) selected
════════════════════════════════════════════════════
🔧  "My Project"
  🔗 Remote: [origin] git@github.com:me/my-project.git
  🌿 Branch: main
  🔎 Checking for large files (≥ 50 MB)…
  $ git add .
  $ git commit -m "2026-10-05 14:32:10"
    [main 4f2a9c1] 2026-10-05 14:32:10
  $ git push --progress
✅  Done
…
  All operations finished, 2026-10-05 14:32:25
```

---

## Colours

| Colour | Meaning |
|---|---|
| Gold, bold | Operation header, repository name, Done / Finished with errors |
| Light green | The command that is executed (`$ git …`) |
| Red | `fatal:` and `error:` lines, unstaged changes |
| Orange | `warning:` lines |
| Blue, bold | Hints and explanations (`hint:`, AGm tips) |
| Green | Staged changes (`git status`) |
| Light blue | Untracked files (`git status`) |
| Grey | Remote, branch, timestamps |

The three `git status` colours can be changed in [Settings](Settings).

Transient progress lines from Git (for example `Writing objects: 45%`) are not written to the log, they are shown in the progress bar instead. Only the final line of each phase is logged.

---

## Controls

| Control | Function |
|---|---|
| 🔍 slider | Text size, 7 to 22 pt |
| ↕ slider | Line spacing, 80 % to 300 % |
| `Ctrl+mouse wheel`, `Ctrl++`, `Ctrl+-` | Zoom |
| **📋 Copy Log** | Copies the whole log as plain text to the clipboard |
| **🗑 Clear Log** / `Ctrl+L` | Empties the log |

Text size, line spacing and font are saved in the config file. The font is set in [Settings](Settings).
