# Git Operations

All buttons in **⚡ Git Operations** work on the **checked** profiles. The grid has five rows:

| Row | Buttons |
|---|---|
| 1. Inspect | 📊 Status · 🌿 Branches · 📜 Log ▾ · 🔎 Blame · 🔍 Diff Stat · ⚡ Diff |
| 2. Remote | ⬇ Pull ▾ · ⬆ Push · 🔄 Fetch · 🔄 Fetch All · 📥 Clone Repository… |
| 3. Local changes | ➕ Stage All · ✅ Commit · 📦 Stage & Commit · 📌 Stash · 📤 Stash Pop · 📋 Stash List |
| 4. Workflows | 🚀 Stage, Commit & Push · ⚡ Pull → Stage → Commit → Push |
| 5. Other | ↩ Reset · ➕ Submodule Add · ➖ Submodule Remove · 🏷 Tag ▾ · 🗑 Clear Log · 🛑 Stop |

---

## Command reference

| Button | Git command(s) | Needs |
|---|---|---|
| 📊 **Status** | `git status` | 1+ checked |
| 🌿 **Branches** | `git branch -a -vv` | 1+ checked |
| 📜 **Log ▾** → Log | `git log -N` | 1+ checked |
| 📜 **Log ▾** → Log --oneline | `git log --oneline -N` | 1+ checked |
| 📜 **Log ▾** → Log --oneline --graph | `git log --oneline --graph -N` | 1+ checked |
| 🔎 **Blame** | `git blame <file>` | uses the first checked profile |
| 🔍 **Diff Stat** | `git diff --stat <old> <new>` | exactly 1 checked |
| ⚡ **Diff** | `git diff <old> <new>` | exactly 1 checked |
| ⬇ **Pull ▾** | `git pull --no-rebase` / `--rebase` / `--ff-only` | 1+ checked |
| ⬆ **Push** | `git push --progress` | 1+ checked, confirmation |
| 🔄 **Fetch** | `git fetch --progress` | 1+ checked |
| 🔄 **Fetch All** | `git fetch --all --progress` | 1+ checked |
| ➕ **Stage All** | `git add .` | 1+ checked |
| ✅ **Commit** | `git commit -m "<message>"` | 1+ checked |
| 📦 **Stage & Commit** | `git add .` + `git commit` | 1+ checked |
| 📌 **Stash** | `git stash` | 1+ checked |
| 📤 **Stash Pop** | `git stash pop` | 1+ checked, confirmation |
| 📋 **Stash List** | `git stash list` | 1+ checked |
| 🚀 **Stage, Commit & Push** | `git add .` → `git commit` → `git push` | 1+ checked, confirmation |
| ⚡ **Pull → Stage → Commit → Push** | `git pull` → `git add .` → `git commit` → `git push` | 1+ checked, confirmation |
| ↩ **Reset** | `git reset --soft/--mixed/--hard <commit>` | exactly 1 checked |
| 🏷 **Tag ▾** | `git tag`, tags with commit, latest tag | 1+ checked |

---

## Inspect

### 📜 Log ▾

Choose the format, then choose how many entries you want to see: **All commits**, 5, 10 (default), 15, 20, 30, 50 or 100.

### 🔎 Blame

Choose a file inside the first checked repository. The output is coloured: every commit ID gets its own colour, so you can see at a glance which lines belong to the same commit.

### 🔍 Diff Stat and ⚡ Diff

Both open the visual commit picker. See [Diff and Diff Stat](Diff-and-Diff-Stat).

---

## Remote

### ⬇ Pull ▾

Three variants, each explained directly in the menu. See [Pull Options](Pull-Options).

### ⬆ Push

Before pushing, AGm:

1. asks for confirmation (list of repositories),
2. runs the [Large File Check](Large-File-Check),
3. pushes with live progress.

**Missing upstream:** if Git reports `has no upstream branch`, AGm automatically runs

```
git push --progress --set-upstream <remote> <branch>
```

with the detected remote name and the current branch.

**Moved repository:** if the server reports that the repository was moved, AGm shows the command to update the address once:

```
git remote set-url origin <new address>
```

**Rejected push:** if the push is rejected or aborted in a way that is typical for very large files, AGm explains how to use Git LFS or how to remove the file from the commit.

### 📥 Clone Repository…

See [Clone a Repository](Clone-a-Repository).

---

## Local changes

* **Commit** uses the message from the **💬 Commit Message** section. See [Commit Message and Tags](Commit-Message-and-Tags).
* If there is nothing to commit, AGm logs `ℹ️ Nothing to commit, skipped.` and this is **not** counted as an error.
* Before a commit AGm checks that `user.name` and `user.email` are set. If not, it opens [Git Identity](Git-Identity) first.
* Before a commit AGm warns (without blocking) about files ≥ 50 MB.

---

## Workflows

**🚀 Stage, Commit & Push** and **⚡ Pull → Stage → Commit → Push** run the whole chain per repository. If a tag is enabled, it is created after the commit and pushed after the push.

---

## Other

* **↩ Reset**: [Git Reset](Git-Reset)
* **➕ Submodule Add / ➖ Submodule Remove**: [Submodules](Submodules). Both are disabled while a checked repository has uncommitted changes (red).
* **🏷 Tag ▾**: [Commit Message and Tags](Commit-Message-and-Tags#tag-menu)
* **🗑 Clear Log**: empties the Output Log (`Ctrl+L`)
* **🛑 Stop**: stops the running operation immediately (`Esc`). Stop also works for **Clone**, **Blame**, **Reset** and **Submodule Add**. AGm ends Git together with all its helper processes (for example `ssh.exe`), so no file stays locked.

---

## Processing order

With several checked repositories, AGm takes care of parent repositories and submodules:

* **Pull, Fetch, Status, Log, …**: parent repositories first, then their submodules, then submodules of submodules.
* **Stage, Commit, Push** (and the workflows, Tag): the deepest submodules first, then their parents. This way each parent stages and pushes the **new** submodule commit and does not stay red.

If the checked repositories have different nesting levels, the order is printed at the top of the log:

```
📚 Processing order, submodules first, then their parent repositories:
        ↳ "lib-core"  (level 1)
    "main-app"  (level 0)
```

---

## Progress bar

The bar below the operation grid shows:

```
Push  "My Project"  (2/5)  Writing objects 63%  ·  1.24 MiB/s   63%
```

* operation name
* current repository and its position (`x/y`)
* Git phase (Enumerating, Counting, Compressing, Writing / Receiving objects, Resolving deltas, …)
* transfer speed (when Git reports it)
* overall percentage across all repositories

Push, Pull, Fetch and Clone are tracked in detail. Other commands advance the bar per command.

The text stays readable on the filled part of the bar as well as on the empty part.

---

## Timeouts

A Git process that produces **no output for 300 seconds** is stopped automatically, and the log shows `❌ No response for 300 s, process stopped.`

---

## Background processing

AGm never freezes while Git works:

* **Every operation runs in the background.** Status, Pull, Push, Commit, the workflows, Clone, Reset, Blame, the submodule tools, CLI commands and the update check each run in their own background thread, and the window stays usable.
* **Status colours are checked in parallel**: up to 16 repositories at the same time, depending on your computer. Each profile is coloured as soon as its result arrives. The check uses `--no-optional-locks`, so it never waits for or blocks a running Git operation.
* **Repositories are processed one after the other, on purpose.** This keeps the [processing order](#processing-order) of submodules and main repositories correct and the log readable.
* **Questions with a time limit:** when a password or a decision is needed, the operation waits for your answer: up to 5 minutes for a password or passphrase, and 15 minutes for the [Large File Check](Large-File-Check). Without an answer, the repository is skipped, so AGm never hangs.
* **Clean stop:** **🛑 Stop** ends Git together with all its helper programs (such as `ssh.exe`), so no file stays locked.

---

## Closing AGm during an operation

If you close AGm while an operation is still running, AGm asks:

> A Git operation is still running. Abort it and exit?

* **Yes** stops the operation and closes AGm.
* **No** keeps AGm open, and the operation continues.

---

## Result per repository

Every repository ends with **✅ Done** or **❌ Finished with errors**. At the end of the whole run AGm prints a line with the date and time, then refreshes the status colours of all profiles.
