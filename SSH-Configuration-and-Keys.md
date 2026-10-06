# SSH Configuration and Keys

The **SSH** menu has three entries:

| Entry | Purpose |
|---|---|
| 🧭 **SSH Setup Assistant (new computer)…** | Step-by-step checklist, see [SSH Setup Assistant](SSH-Setup-Assistant) |
| ⚙️ **Config the SSH…** | SSH directory, OpenSSH / ssh-agent check, create a key, copy a public key |
| 🗝 **Manage SSH Keys…** | List, rename, move, comment, import, register and delete keys |

---

## Config the SSH

### 📁 SSH Directory

The folder where your keys are stored. Default: `~/.ssh` (for example `C:\Users\<name>\.ssh`).

* **Check Path**: checks whether the folder exists and offers to create it (on Linux / macOS with the permissions `700` that SSH requires)
* **Change the path**: choose another folder. The choice is **saved** in the config file and used by all SSH dialogs.

### 🔌 OpenSSH Service

**🔍 Check if OpenSSH is Available** shows:

* the OpenSSH version, or a hint how to install it,
* on Windows: whether the ssh-agent service is running and its startup type. If it is not running or not set to *Automatic*, the button **▶ Set ssh-agent to Automatic & Start (Admin)** appears,
* on Linux / macOS: whether an ssh-agent process is running.

### 🔑 SSH Key Management

* **🔑 Create a New SSH Key…**: see below
* **📋 Copy Public Key to Clipboard**: copies a `.pub` file from the SSH directory. With several keys you choose one from a list.

### 🧭 Open SSH Setup Assistant

Opens the assistant for the current SSH directory.

---

## Create an SSH key

| Field | Description |
|---|---|
| **Email / Comment** | Written into the key as a comment, usually your e-mail |
| **Key Type** | **ed25519 (recommended)**, rsa 4096, ecdsa (521 bit) |
| **Output Directory** | Where the key is saved (default: your SSH directory) |
| **Key Name** | Optional. Empty = `id_ed25519`, `id_rsa` or `id_ecdsa` |
| **Files that will be created** | Live preview of the private and public key path |
| **Passphrase / Confirm Passphrase** | Optional, both must match |

**🔑 Generate Key** runs `ssh-keygen`. If a key with this name already exists, AGm refuses and asks for another name, so nothing is overwritten.

### ~/.ssh/config entry

After the key is created, AGm offers to add an entry to `~/.ssh/config` (the file is created if it does not exist). This happens when a config file already exists, or when you used a non-default name or folder:

| Field | Default |
|---|---|
| **Host (alias)** | the key name |
| **HostName** | `github.com` |
| **User** | `git` |
| **IdentityFile** | the new key (read-only) |

Example result:

```
# Key: work_key
Host work_key
    HostName github.com
    User git
    IdentityFile C:/Users/me/.ssh/work_key
```

You can then use the alias in remote URLs: `git@work_key:org/repo.git`.

After that the [SSH Setup Assistant](SSH-Setup-Assistant) completes the setup automatically.

---

## Manage SSH Keys

The table lists all key pairs found in the SSH directory **and** all keys referenced by `IdentityFile` in `~/.ssh/config`:

| Column | Editable (double-click) | Effect |
|---|---|---|
| **Key Name** | yes | Renames the private and public key file, updates `# Key:`, `Host` alias (if it was the old name) and `IdentityFile` in the config |
| **Directory** | yes | Moves both key files to the new folder and updates the config |
| **Type** | no | ed25519, rsa or ecdsa |
| **Email / Comment** | yes | Rewrites the comment in the `.pub` file |

Keys shown in **orange** exist on disk but are **not registered** in `~/.ssh/config`.

### Buttons

| Button | Function |
|---|---|
| **↺ Refresh List** | Reloads the table |
| **⟲ Undo** | Undoes the last rename, move or comment change (several steps) |
| **➕ Add to Config** | Registers the selected orange key(s) in `~/.ssh/config`. AGm asks for the HostName of each key. |
| **📂 Import Key…** | Choose an existing private key anywhere on disk (and its `.pub`, if it is not next to it). AGm registers it in `~/.ssh/config`. **No files are copied.** |
| **🗑 Delete Selected Key(s)** | Deletes the key files and removes their `Host` blocks from the config. Cannot be undone. |

---

## Stale config entries

At every start AGm checks whether `IdentityFile` entries in `~/.ssh/config` point to key files that no longer exist. If so, it lists them and offers to remove those `Host` blocks.
