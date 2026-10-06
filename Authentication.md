# Authentication

AGm never shows a console prompt for passwords. Instead it asks in its own dialogs, and only when Git really needs it.

Which method is used depends on the remote URL:

| Remote URL | Method |
|---|---|
| `git@github.com:user/repo.git`, `ssh://…` | SSH key (+ passphrase, if the key has one) |
| `https://github.com/user/repo.git` | Username + password / personal access token |

---

## SSH

### Recommended: ssh-agent

The most comfortable way is to load your key into **ssh-agent** once. Then no passphrase is needed for push and pull. The [SSH Setup Assistant](SSH-Setup-Assistant) does this for you.

### Passphrase dialog

If an SSH operation fails with an authentication error, AGm:

1. first retries with the passphrase **stored in the profile** (if any),
2. otherwise opens **🔑 SSH Key Passphrase Required** with the profile name and remote,
3. retries the command (at most two attempts per command).

Options in the dialog:

* **Show passphrase**
* **Remember for this profile** (ticked by default)

A wrong passphrase always leads to a new prompt.

A stored passphrase is supplied automatically from the start, so you are not asked again.

### How it works

AGm passes the passphrase through the `SSH_ASKPASS` mechanism of OpenSSH: a small temporary helper script reads it from an environment variable. The passphrase never appears on the command line, and the helper is deleted right after the command. On Windows this also means that no console window appears.

---

## HTTPS

If an HTTPS push, pull or fetch fails with an authentication error (for example `Authentication failed`, `403`), AGm opens **🔐 Git Credentials Required**:

* **Username**: your GitHub / GitLab user name
* **Password / Token**: for GitHub use a **personal access token**, normal passwords are not accepted anymore
* **Show password**
* **Remember credentials for this profile** (ticked by default)

The command is then retried once. If you cancel, the repository is skipped.

Stored credentials are given to Git through a temporary credential helper and environment variables, so they never appear on the command line or in a file.

---

## How secrets are stored

Remembered usernames, passwords / tokens and SSH passphrases are saved **per profile** in the [Configuration File](Configuration-File).

> ⚠️ **Important:** they are only **Base64 encoded**, not encrypted. Anyone who can read your config file can decode them. Do not share your config file, and prefer ssh-agent or your system's Git credential manager on shared computers. You can always untick **Remember** to keep secrets in memory only for the current operation.

---

## Clone, Submodule Add, Reset and other single commands

These commands also detect SSH authentication errors, ask for the passphrase in a simple dialog and retry once. The passphrase entered there is not stored.
