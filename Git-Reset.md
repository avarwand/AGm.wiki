# Git Reset

**↩ Reset** moves the current branch back to an older commit. Check exactly **one** repository and click **↩ Reset**.

---

## The Reset window

1. **Select the commit** the branch should point to. The list shows the last 10 commits (`HEAD` marks the current commit). Use **Show** to list 50, 100, 500 or all commits.
2. **Choose a mode:**

| Button | Command | What happens |
|---|---|---|
| ↩ **Soft** | `git reset --soft <commit>` | Move HEAD, **keep changes staged** |
| ↩ **Mixed** | `git reset --mixed <commit>` | Move HEAD, **keep changes unstaged** (Git's default) |
| ⚠ **Hard** | `git reset --hard <commit>` | Move HEAD, **discard changes** |

### --soft

The branch moves back. All changes of the removed commits stay **staged** in the index, ready to be committed again. Typical use: squash several commits into one.

### --mixed

The branch moves back. The changes stay in your files but are **no longer staged**, so you can review and stage them again.

### --hard

The branch, the index and the working files are reset to the selected commit. **Uncommitted changes are lost.** Untracked files are kept.

---

## Safety checks

Before resetting, AGm shows a summary:

* how many commits will be removed from the current branch,
* ⚠ how many of them are **already pushed**. After the reset a normal push will be rejected and you would need `git push --force-with-lease`, which rewrites shared history,
* for **--hard**: how many files with uncommitted changes will be discarded,
* how to undo the reset.

**Hard reset** asks a second time ("last confirmation") if commits or uncommitted changes would be lost. The default button is always **No**.

---

## Undo a reset

Directly after the reset the log shows the previous commit:

```
ℹ️  Previous HEAD was a1b2c3d. To undo: git reset --hard a1b2c3d  (or ORIG_HEAD)
```

Run this in the [CLI Window](CLI-Window):

```powershell
git reset --hard ORIG_HEAD
```

Note: changes that were **uncommitted** before a hard reset cannot be restored this way.
