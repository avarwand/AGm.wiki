# SSH Setup Assistant

**SSH → SSH Setup Assistant (new computer)…**

To push and pull over SSH (`git@github.com:…` addresses) your computer needs an SSH key pair, the key must be loaded into ssh-agent, and the **public** key must be added to your account on GitHub / GitLab. The assistant shows all of this as a checklist. Every row shows its current state:

✅ done · ⚠️ needs attention · ❌ missing · ℹ️ information · ➖ not needed

Work from top to bottom. **↺ Re-check all** checks everything again. All commands are written to the **Log** area at the bottom.

---

## The 8 steps

### 1. Git installed

Shows the Git version. If Git is missing: install [Git for Windows](https://git-scm.com/download/win).

### 2. OpenSSH client

Checks `ssh`, `ssh-keygen` and `ssh-add`. AGm prefers the built-in Windows OpenSSH (`C:\Windows\System32\OpenSSH\`), because only that one talks to the Windows ssh-agent service.

If it is missing: **Install OpenSSH (Admin)…** runs (with an administrator prompt):

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

or install it via *Settings → System → Optional features → OpenSSH Client*.

### 3. ssh-agent service: Automatic + Running

The ssh-agent is a Windows service that is disabled by default. **Enable & Start (Admin)** runs, with an administrator prompt (UAC):

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

### 4. SSH key pair

Lists the keys found in your SSH directory and in `~/.ssh/config`. Select the key you want to use in the drop-down.

* **Create…**: create a new key (ed25519 recommended), see [SSH Configuration and Keys](SSH-Configuration-and-Keys#create-an-ssh-key)
* **Import / Manage…**: register or manage existing keys

### 5. Key loaded into ssh-agent

**ssh-add selected key** runs, inside the key's folder:

```powershell
ssh-add <Private-Key-Name>
```

If the key has a passphrase, AGm asks for it. If OpenSSH refuses the key because its file permissions are too open (`UNPROTECTED PRIVATE KEY FILE`), AGm restricts the permissions automatically with `icacls` and tries again.

**Remove all keys** runs:

```powershell
ssh-add -D
```

It removes every key from ssh-agent. Afterwards the passphrase is asked again the next time a key is needed. This is useful on a shared computer, or to test that a passphrase still works.

### 6. Git uses Windows OpenSSH

Git for Windows ships its own `ssh.exe`, which **cannot see** keys in the Windows ssh-agent. **Configure** runs:

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

### 7. Public key added to GitHub / GitLab

* **📋 Copy public key**: copies the `.pub` file of the selected key
* **GitHub ↗**: opens github.com → Settings → SSH keys → New
* **GitLab ↗**: opens gitlab.com → Preferences → SSH Keys

Paste the key there and save it.

### 8. Test the connection

Choose the server (`github.com`, `gitlab.com`, `bitbucket.org` or a Host alias from your `~/.ssh/config`) and click **▶ Test**. AGm runs:

```powershell
ssh -T git@github.com
```

A successful greeting turns the row green: *Connected to github.com, SSH works. You can push now.* If it fails, AGm explains the most likely reason (key not added, key not loaded, network / host name problem, host key verification).

New host keys are accepted automatically on the first connection (`StrictHostKeyChecking=accept-new`).

---

## Automatic setup after creating a key

When you create a key with **SSH → Config the SSH… → Create a New SSH Key…**, AGm automatically:

1. enables and starts the ssh-agent service (step 3),
2. loads the new key (step 5),
3. offers to configure `core.sshCommand` (step 6),
4. copies the public key to the clipboard (step 7).

You only need to paste the key on GitHub / GitLab and click **▶ Test**.

---

## Reminder at start-up

If no SSH key exists on the computer, AGm tells you once at start-up and offers to open the assistant. Choose **Don't show again** if you only use HTTPS remotes.
