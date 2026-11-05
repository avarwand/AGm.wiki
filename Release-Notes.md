# Release Notes

All downloads: [Releases page](https://github.com/avarwand/AGm/releases)

---

## 1.5.2.1

### New

1. **Better display on small screens**: the real Windows scaling is used, and the interface shrinks automatically so everything fits (large monitors stay unchanged).
2. New setting **"Interface size"** (Settings > Display): Automatic or a fixed size from 60 % to 150 %. See [Settings](Settings#-display).
3. Windows that are too big for the screen get a **scroll bar**, so every button stays reachable.
4. **No more "Connect to GitHub" popups**: AGm asks for passwords, tokens and passphrases itself. See [Authentication](Authentication#no-connect-to-github-popups).
5. **Clone**: credentials are asked only if needed and before the clone starts.
6. **Clone**: up to 5 attempts for a wrong passphrase or password; after the 5th, all created files are removed.
7. **Clone**: HTTPS addresses are supported, and working credentials can be saved for the new profile. See [Clone a Repository](Clone-a-Repository).
8. Repositories on **exFAT / FAT32 drives** no longer turn red with "dubious ownership". See [Profiles](Profiles#repositories-on-usb-sticks-and-exfat--fat32-drives).
9. **Update check**: "Check for Updates" button and an optional automatic check at startup (once per 24 hours).
10. **Update window** with new and installed version, release date, Download, Later and "Skip this version". See [Updates](Updates).
11. **Git Identity**: list of all identities, each one can be edited or removed.
12. **Git Identity**: "New identity" button to give any repository its own user. See [Git Identity](Git-Identity).
13. **"Forget" button** in Edit Profile to remove a saved passphrase or password.
14. **"Remove all keys"** button in the SSH Setup Assistant (ssh-add -D).
15. **Progress bar** text stays readable on the filled part.
16. The **Stop** button now also stops Clone, Blame, Reset and Submodule Add.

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
