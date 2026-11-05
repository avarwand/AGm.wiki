# Clone a Repository

**📥 Clone Repository…** downloads a remote repository and can add it as a profile right away. No profile needs to be checked.

---

## Fields

| Field | Required | Description |
|---|---|---|
| **Repository Address** | yes | SSH, for example `git@github.com:org/repository.git`, or HTTPS, for example `https://github.com/org/repository.git` |
| **Destination Path** | yes | The parent folder. Use 📂 to browse. |
| **Repository Name** | yes | The folder that will be created inside the destination path |
| **Branch (optional)** | no | If empty, the default branch is cloned (`-b <branch>`) |
| **Depth (optional)** | no | If empty, the full history is cloned (`--depth <n>` for a shallow clone) |
| **All Submodules** | no | Adds `--recurse-submodules` |
| **SSH Passphrase** | no | Optional. AGm asks for it if one is needed. |

**All Submodules:** if you only need one or some submodules, leave this off and update the repository later.

**Repository Name** is checked live: if a profile with the same name already exists, the field turns red and **Clone** is disabled.

---

## What happens

### 1. Access check

Before anything is downloaded, AGm checks whether it can reach the remote repository (`git ls-remote`):

```
🔎  Checking access to the remote repository…
```

AGm first tries **without** any password or passphrase. This works when:

* the SSH key is already loaded in **ssh-agent** or has no passphrase,
* the HTTPS credentials are already saved in the **Windows Credential Manager**,
* the repository is **public**.

In these cases you are not asked for anything, and a passphrase typed into the Clone window is simply not needed.

### 2. Credentials, only if needed

If the remote repository requires authentication, AGm asks **before the clone starts**:

| Address | Dialog |
|---|---|
| SSH | **SSH passphrase** of your key |
| HTTPS | **Username** and **password / personal access token** |

The dialog shows the attempt number, for example *Attempt 2 of 5 · 4 attempts left*.

* A wrong passphrase or password is asked for again, **up to 5 attempts**.
* After the 5th wrong attempt the clone is cancelled and **all files it created are removed**.
* **Cancel** stops the clone, and its files are removed as well.

Optionally tick **Remember for this profile (if it is added after cloning)**. Credentials that **really worked** are then saved in the new profile.

### 3. Clone

AGm runs, for example:

```
git clone --progress --recurse-submodules -b develop --depth 1 git@github.com:org/repo.git D:/Projects/repo
```

The progress bar shows the receiving and resolving phases with speed. **🛑 Stop** (or `Esc`) stops the clone at any time, and the partly created folder is removed.

No "Connect to GitHub" window of the Git Credential Manager appears, see [Authentication](Authentication#no-connect-to-github-popups).

---

## After the clone

On success AGm asks **"Add it as a profile in AGm?"**. With **Yes** the new folder becomes a profile, its status colour is shown immediately, and the remembered credentials (if any) are stored with it.
