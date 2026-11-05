# Authentication

AGm never shows a console prompt for passwords. Instead it asks in its own dialogs, and only when Git really needs it.

Which method is used depends on the remote URL:

| Remote URL | Method |
|---|---|
| `git@github.com:user/repo.git`, `ssh://…` | SSH key (+ passphrase, if the key has one) |
| `https://github.com/user/repo.git` | Username + password / personal access token |

---

## No "Connect to GitHub" popups

Git for Windows comes with the **Git Credential Manager**, which can open its own sign-in windows such as *"Connect to GitHub"*. AGm switches these windows off for all Git commands it runs. Instead, **AGm asks for passwords, tokens and passphrases itself**, in its own windows described below.

Credentials that the Git Credential Manager has **already saved** in Windows are still used silently.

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

AGm passes the passphrase through the `SSH_ASKPASS` mechanism of OpenSSH: a small temporary helper reads it from an environment variable. The passphrase never appears on the command line, the helper is deleted right after the command, and no console window appears.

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

### Forget saved secrets

To remove a saved passphrase or password, select the profile, click **✎ Edit** and then **Forget** next to *🔐 Saved for this profile*. Click **OK** to confirm. AGm asks again the next time one is needed. See [Profiles](Profiles#edit-a-profile).

---

## Clone

Clone asks for the SSH passphrase or the HTTPS username and token **before the clone starts**, and only if the remote repository really needs it. A wrong entry can be corrected **up to 5 times**. Working credentials can be saved for the new profile. See [Clone a Repository](Clone-a-Repository#2-credentials-only-if-needed).

---

## Submodule Add, Reset and other single commands

These commands also detect SSH authentication errors, ask for the passphrase in a simple dialog and retry once. The passphrase entered there is not stored.
