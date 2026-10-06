# Large File Check

GitHub rejects every file larger than **100 MB** and warns above **50 MB**. Many other Git servers have similar limits. A push that contains such a file usually fails after a long upload. AGm checks this **before** pushing.

---

## When the check runs

| Operation | Behaviour |
|---|---|
| Push, Stage Commit & Push, Pull → Stage → Commit → Push | **Blocking** for files ≥ 100 MB |
| Stage All, Commit, Stage & Commit | **Warning only** |

---

## What is checked

1. **Working tree:** modified, staged and untracked files (not ignored ones), because `git add .` would stage them.
2. **Unpushed commits:** every file in local commits that are not on the remote yet.

The log lists all files ≥ 50 MB:

```
🔎 Checking for large files (≥ 50 MB)…
    ⛔ "data/video.mp4": 245.3 MB (uncommitted change)
    ⚠️ "assets/big.psd": 61.0 MB (unpushed commit)
```

---

## The decision dialog

If files ≥ 100 MB would be pushed, AGm asks:

| Button | Effect |
|---|---|
| **Skip this repository** (default) | This repository is not pushed, the others continue |
| **Push anyway** | Push as requested |
| **Stop everything** | The whole run stops |

If nobody answers within 15 minutes, the repository is skipped.

---

## How to fix large files

### Use Git LFS

```powershell
git lfs install
git lfs track "*.mp4"
git add .gitattributes
```

### Remove the file from the next commit

```powershell
git rm --cached path/to/file
echo "path/to/file" >> .gitignore
git commit --amend
```

### The file is already in an older commit

```powershell
git lfs migrate import --include="path/to/file"
```

Use the [CLI Window](CLI-Window) for these commands.
