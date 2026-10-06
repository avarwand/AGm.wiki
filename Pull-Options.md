# Pull Options

The **⬇ Pull ▾** button offers three ways to bring remote changes into your local branch. All three first **fetch** from the remote; they differ in how the changes are **integrated**.

| Option | Short | Result |
|---|---|---|
| `git pull --no-rebase` | Fetch + Merge | Merge commit if the branches diverged, history preserved |
| `git pull --rebase` | Fetch + Rebase | Linear history, your local commits get new IDs |
| `git pull --ff-only` | Fetch + Fast-Forward only | Updates only if you have no local commits of your own, otherwise stops |

---

## git pull --no-rebase

*Fetch + Merge + Preserve History*

Fetches the latest changes from the remote repository and merges them into the current local branch. If the local and remote branches have diverged, Git creates a merge commit to combine the two histories. The existing commit history and branching structure are preserved.

**Use it when** you want the safest, most familiar behaviour and do not mind merge commits.

---

## git pull --rebase

*Fetch + Rebase + Preserve a Linear History*

Fetches the latest changes from the remote repository and then reapplies your local commits on top of the updated remote branch. The local commits are recreated with new commit IDs, resulting in a linear history without a merge commit.

Rebase does **not** mean staging changes.

**Use it when** you like a clean, linear history and your local commits have not been pushed yet.

---

## git pull --ff-only

*Fetch + Fast-Forward Only*

Fetches the latest changes from the remote repository and updates the current branch only when the update can be done by a fast-forward. This normally means that the remote branch has new commits while the local branch has no new commits of its own.

If the branches have diverged, Git stops without merging or rebasing, and nothing is changed.

**Use it when** you only want to "catch up" and never want Git to create a merge or rewrite anything automatically.

---

## Pull inside the full workflow

**⚡ Pull → Stage → Commit → Push** uses a plain `git pull`, so Git's own configuration decides between merge and rebase (`pull.rebase`, `pull.ff`). If Git asks you to choose a strategy, set it once, for example:

```powershell
git config --global pull.rebase false   # merge (like --no-rebase)
```

---

## Conflicts

If a pull leads to a conflict, the log shows Git's message and the repository ends with **❌ Finished with errors**. Resolve the conflict in the [CLI Window](CLI-Window) or in your editor, then commit (`--no-rebase`) or continue the rebase (`git rebase --continue`).
