# Submodules

AGm supports repositories that contain submodules in three ways: correct processing order, adding and removing.

Both **➕ Submodule Add** and **➖ Submodule Remove** need **exactly one** checked repository (the parent), and both are **disabled while a checked repository has uncommitted changes** (red). Commit or stash them first; the tooltip tells you which repository is the reason.

---

## Submodules as profiles

A submodule folder contains a `.git` **file** instead of a `.git` folder. AGm accepts both, so you can add submodules as normal profiles.

### Processing order

When parent repositories and their submodules are checked together:

* **Pull / Fetch / Status / …**: parents first, then submodules, then submodules of submodules
* **Stage / Commit / Push / workflows**: the deepest submodules first, then the parents, so every parent records the **new** submodule commit

Details: [Git Operations: Processing order](Git-Operations#processing-order).

---

## ➕ Submodule Add

| Field | Description |
|---|---|
| **Submodule SSH URL** | For example `git@github.com:org/lib.git` |
| **Submodule Name** | Name of the folder that will be created |
| **Desired Sub-path** | Folder inside the repository (📂 browse, stored as a relative path). Empty = repository root. |
| **SSH Passphrase** | Optional |

AGm runs:

```
git submodule add <url> <sub-path>/<name>
```

If SSH authentication fails, AGm asks for the passphrase and tries once more.

On success AGm offers to **add the submodule as a profile**.

### Ghost state repair

If an earlier removal was incomplete, Git may say that the path `already exists in the index`, even though the folder is gone. AGm detects this "ghost state" and offers:

> Clean up and retry?

With **Yes**, AGm removes all leftover entries (the same steps as Submodule Remove) and then repeats the add automatically.

---

## ➖ Submodule Remove

The window lists all entries of `.gitmodules` (number, name / key, path). Use the filter field to search by name or path, select one entry and click **Remove the Submodule**. After a confirmation AGm runs 7 steps:

| Step | Action |
|---|---|
| 1/7 | Remove the section from `.gitmodules` |
| 2/7 | Stage `.gitmodules` |
| 3/7 | Remove the section from `.git/config` |
| 4/7 | `git submodule deinit -f <path>` |
| 5/7 | Delete `.git/modules/<name>` |
| 6/7 | Delete the submodule folder |
| 7/7 | `git rm --cached <path>` |

Read-only files are handled automatically.

**Afterwards:**

* commit the change in the parent repository (for example with **📦 Stage & Commit**) to finish the removal,
* if an AGm profile pointed to the removed submodule folder, it is removed automatically.

This cannot be undone, so AGm asks for confirmation first.

> ⚠️ **Known issue in 1.5.2.1:** Submodule Remove fails when the submodule's folder name contains spaces. See [Troubleshooting](Troubleshooting#submodule-remove-fails-when-the-folder-name-contains-spaces) for the commands to remove it by hand.
