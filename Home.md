<div align="center">

# AGm 1.5.2.1
<br>

</div>


**A**varwand **G**it **m**anager is a desktop tool for managing many Git repositories at the same time from one clean interface, without touching the command line.
Check the repositories you want, click an operation (Status, Pull, Push, Stage → Commit → Push, …) and AGm runs it on every checked repository, one after the other, with a coloured live log and a progress bar.


**Install with WinGet** (WinGet Verified ✅):

```powershell
winget install --id Avarwand.AGm -e
```

**Download:** [Releases page](https://github.com/avarwand/AGm/releases/tag/v1.5.2.1) (Installer and Portable version). See [Installation](Installation).

---

## What AGm can do

| Area | Highlights |
|---|---|
| **Installation** | **WinGet** (`winget install --id Avarwand.AGm -e`, WinGet Verified), MSI installer or Portable EXE. |
| **Profiles** | Add, edit, remove and bulk-import repositories. Live colouring: 🟢 clean, 🔴 uncommitted changes. Search and quick filters. |
| **Batch Git operations** | Status, Branches, Log, Blame, Diff, Diff Stat, Pull (3 modes), Push, Fetch, Stage, Commit, Stash, full workflows. |
| **Commit and tags** | Automatic date/time commit message or your own message, optional tag on the new commit or on the current commit. |
| **History tools** | Visual commit picker, coloured side-by-side line numbered diff, Git Reset (soft / mixed / hard) with safety checks. |
| **Submodules** | Correct processing order for parent repositories and submodules, Submodule Add with ghost-state repair, clean 7-step Submodule Remove. |
| **Clone** | Clone over SSH or HTTPS with branch, depth and submodules. Credentials are asked only if needed, before the clone starts, with up to 5 attempts. |
| **Safety** | Large-file check before every push (≥ 50 MB warning, ≥ 100 MB blocking), confirmations for push and stash pop. |
| **Authentication** | SSH key passphrase and HTTPS username / token dialogs, stored per profile on request, with a **Forget** button. No "Connect to GitHub" popups. |
| **SSH tools** | SSH Setup Assistant for a new computer, SSH key creation, key manager with undo, `~/.ssh/config` handling. |
| **Git identity** | List of all identities on the computer, each one editable or removable, and **New identity** for any repository. |
| **Auto-commit timer** | Commits all checked repositories with changes at a fixed interval. |
| **CLI window** | A terminal with one tab per repository, autocomplete and history. |
| **Customisation** | Fonts, sizes, line spacing, colours, CLI opacity, and **Interface size** for small screens, all saved in the config file. |
| **Updates** | **Check for Updates** button and an optional automatic check at startup. |
| **USB and exFAT drives** | Repositories on exFAT / FAT32 drives work without "dubious ownership" errors. |
| **Never freezes** | All Git work runs in the background, and the status of all repositories is checked in parallel. |

---

## New in 1.5.2.1

Better display on small screens, a new **Interface size** setting, no more "Connect to GitHub" popups, a smarter **Clone** with HTTPS support, exFAT / FAT32 support, an **update check**, a new **Git Identity** window, and more. See the [Release Notes](Release-Notes).

---

## Where to start

1. [Installation](Installation): requirements and how to run AGm
2. [Getting Started](Getting-Started): your first profiles and your first push in 5 minutes
3. [SSH Setup Assistant](SSH-Setup-Assistant): if you push over SSH on a new computer

Use the sidebar on the right to find every topic.

---

## Support

* E-mail: [avarwand@yahoo.com](mailto:avarwand@yahoo.com)
* Releases: [github.com/avarwand/AGm/releases](https://github.com/avarwand/AGm/releases)

© 2026 Avarwand
