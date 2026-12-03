# Getting Started

This page takes you from an empty AGm to your first batch push in about five minutes.

> Not installed yet? Run `winget install --id Avarwand.AGm -e`, or see [Installation](Installation) for the Installer and Portable version.

---

## 1. Set your Git identity

Git writes a name and an e-mail address into every commit. At the top right of the main window AGm shows your current identity:

* green **👤 Your Name**: everything is fine
* orange **👤 Set your Git name / e-mail**: nothing is set yet, commits would fail

Click it and enter `user.name` and `user.email`. Details: [Git Identity](Git-Identity).

---

## 2. Add your repositories

You have three ways:

| Way | When to use |
|---|---|
| **＋ Add** (left panel) or **Profiles → Add Profile…** (`Ctrl+N`) | Add a single repository |
| **📂 Import Folders…** | Add many repositories at once |
| **📥 Clone Repository…** | Download a remote repository and add it as a profile |

A *profile* is just a name plus the path of a local Git repository. More: [Profiles](Profiles).

After adding, each profile is coloured automatically:

* 🟢 **green**: the working tree is clean
* 🔴 **red**: there are modified, staged or untracked files

---

## 3. Check the repositories you want to work with

Every profile row has a **checkbox**. Operations always run on the **checked** profiles.

* **All** checks all profiles (`Ctrl+A`)
* **None** unchecks all profiles (`Ctrl+Shift+D`)

> **Checked vs. selected:** the *checkbox* decides which repositories an operation runs on. *Selecting* a row (clicking on it, highlighted) is only used for **Edit** and **Remove**.

---

## 4. Run an operation

Try **📊 Status** first. The output appears in the [Output Log](Output-Log), coloured:

* blue: untracked files
* green: staged changes
* red: unstaged changes

---

## 5. Commit and push everything in one click

1. In **💬 Commit Message**, keep **Use current date & time as commit message** ticked, or untick it and type your own message.
2. Click **🚀 Stage, Commit & Push**.
3. Confirm the list of repositories.

AGm now runs, for every checked repository:

```
git add .
git commit -m "<message>"
git push --progress
```

The progress bar shows the current phase, percentage, transfer speed and which repository (`x/y`) is being processed.

If a push needs a password, token or SSH passphrase, AGm asks for it. See [Authentication](Authentication).

---

## 6. Stop at any time

Press **Esc** or click **🛑 Stop**. The running Git process is ended immediately.

---

## What next?

* [Git Operations](Git-Operations): every button explained
* [Pull Options](Pull-Options): `--no-rebase`, `--rebase` or `--ff-only`?
* [Commit Message and Tags](Commit-Message-and-Tags)
* [SSH Setup Assistant](SSH-Setup-Assistant)
