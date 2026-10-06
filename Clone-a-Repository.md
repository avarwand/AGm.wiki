# Clone a Repository

**📥 Clone Repository…** downloads a remote repository and can add it as a profile right away. No profile needs to be checked.

---

## Fields

| Field | Required | Description |
|---|---|---|
| **SSH Address** | yes | For example `git@github.com:org/repository.git` (HTTPS addresses work too) |
| **Destination Path** | yes | The parent folder. Use 📂 to browse. |
| **Repository Name** | yes | The folder that will be created inside the destination path |
| **Branch** | no | If empty, the default branch is cloned (`-b <branch>`) |
| **Depth** | no | If empty, the full history is cloned (`--depth <n>` for a shallow clone) |
| **All Submodules** | no | Adds `--recurse-submodules` |
| **SSH Passphrase** | no | The passphrase of your SSH key, if it has one |

**All Submodules:** if you only need one or some submodules, leave this off and update the repository later.

**Repository Name** is checked live: if a profile with the same name already exists, the field turns red and **Clone** is disabled.

---

## What happens

AGm runs, for example:

```
git clone --progress --recurse-submodules -b develop --depth 1 git@github.com:org/repo.git D:/Projects/repo
```

The progress bar shows the receiving and resolving phases with speed.

### Authentication

If the clone fails with an SSH authentication error (`permission denied`, `publickey`, …), AGm asks for the passphrase, removes the partly created folder and tries again. Cancel the dialog to abort.

---

## After the clone

On success AGm asks **"Add it as a profile in AGm?"**. With **Yes** the new folder becomes a profile and its status colour is shown immediately.
