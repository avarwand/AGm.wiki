# Release Notes

All downloads: [Releases page](https://github.com/avarwand/AGm/releases)

---

## 1.4.75.1

### New

* **Processing order:** checked repositories are processed by nesting level. Pull / Fetch / Status run parents first, then submodules. Stage / Commit / Push run the deepest submodules first, so every parent commits the new submodule state. The order is shown in the log.
* **Progress bar:** live progress of Push, Pull, Fetch and Clone with phase, percentage, transfer speed and repository *x of y*.
* **Large-file check:** before every push AGm looks for files ≥ 50 MB (warning) and ≥ 100 MB (GitHub rejects these) and lets you push anyway, skip the repository or stop. Tip: Git LFS.
* **Add a tag:** tag the new commit (Commit, Stage & Commit, push workflows, the tag is pushed too) or tag the current commit with **🏷 Apply tag to current commit…** (Create & Push or Create only). Only with one checked repository.
* **🏷 Tag ▾:** list all tags, tags with their commit, latest tag.
* **Git identity:** **Git → Git Identity…** sets `user.name` / `user.email`, global or for one repository. Your name is shown at the top right. AGm asks for it before the first commit if it is missing.
* **↩ Reset:** move the branch to an older commit with `--soft`, `--mixed` or `--hard`, with checks for already pushed commits and a second confirmation for hard resets.
* **⬇ Pull ▾:** `--no-rebase`, `--rebase` and `--ff-only`, each explained in the menu.
* **SSH Setup Assistant:** an 8-step checklist for SSH on a new computer, with automatic setup after creating a key and a reminder at start-up if no key exists.
* **Diff window:** zoom, resizable sections and search with match counter.
* **Manual and Info:** search (`Ctrl+F`) and zoom.
* **📋 Copy Log** button.
* **Submodule Add / Remove** are disabled while a checked repository has uncommitted changes.
* Repository names are shown in double quotes, for example `"My Project"`.

### Improved

* Status colours are checked in parallel and never block running Git processes.
* Automatic `--set-upstream` when a branch has no upstream yet.
* Hint with the `git remote set-url` command when the server reports a moved repository.
* Secrets are passed to Git through the environment, never on the command line.
* Processes without output for 300 s are stopped automatically.
