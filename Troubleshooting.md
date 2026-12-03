# Troubleshooting

## Start-up

### "Git not found" at the bottom right

Git is not installed or not on the `PATH`. Install [Git for Windows](https://git-scm.com/download/win) and restart AGm.

### The MSI installation fails

Installing with the MSI may need administrator rights. Ask your administrator, or use the portable EXE, which needs no installation.

### "Windows protected your PC"

Click **More info → Run anyway**.

---

## Profiles

### A profile stays without colour

The folder does not exist or is not a Git repository. Check the path with **✎ Edit**.

### "Not a Git repository (no .git folder or file)"

The path points to a normal folder. Choose the folder that contains `.git`.

### Edit / Remove is grey

These buttons work on **selected** rows (click the row), not on checked ones. **Edit** needs exactly one selected row.

### Submodule Add / Remove is grey

A checked repository has uncommitted changes (red). Commit or stash them first. Also exactly one repository must be checked.

### Submodule Remove fails when the folder name contains spaces

**Known issue in 1.5.2.1:** for a submodule such as `Software/A PDF Converter`, Submodule Remove reads only part of the name (the log shows names like `Softw`), and the 7 steps fail. Nothing is deleted.

Until a version with the fix is available, remove the submodule in the [CLI Window](CLI-Window) of the main repository. Keep the double quotes around the path:

```
git submodule deinit -f -- "Software/A PDF Converter"
git rm -f -- "Software/A PDF Converter"
rmdir /s /q ".git\modules\Software\A PDF Converter"
```

Then commit the change with **📦 Stage & Commit**.

### The tag box is grey

More than one repository is checked. Tags work with exactly one repository.

### "Apply tag to current commit…" is grey

The tag box must be ticked, a tag name entered, exactly one repository checked, and that repository must be clean (green).

### AGm does not fit on the screen

Open **Help → Settings… → 🖥 Display**, choose a smaller **Interface size** (or *Automatic*) and restart AGm. Windows that are still too big get a scroll bar.

### Repositories on a USB stick turn red with "dubious ownership"

Fixed in 1.5.2.1: AGm marks the repositories of its profiles as safe automatically. Click **Refresh**. If the error still appears, update Git for Windows.

---

## Installation and updates

### "Check for Updates" shows an error

AGm could not reach GitHub. Check your internet connection, firewall or proxy, and try again later. You can always look at the [Releases page](https://github.com/avarwand/AGm/releases) yourself.

### WinGet: "No package found matching input criteria"

Update the WinGet sources, then try again:

```powershell
winget source update
winget install --id Avarwand.AGm -e
```

If `winget` itself is not found, install or update **App Installer** from the Microsoft Store.

### WinGet installs an older version than the Releases page

A new version appears in WinGet a little later, because Microsoft validates it first. Check with `winget show --id Avarwand.AGm -e`, or install the newest build from the [Releases page](https://github.com/avarwand/AGm/releases).

---

## Push / Pull

### SSH: "Permission denied (publickey)"

* the public key is not added to your GitHub / GitLab account, or
* the key is not loaded into ssh-agent, or
* Git uses its own `ssh.exe` instead of Windows OpenSSH (step 6 of the assistant).

Open **SSH → SSH Setup Assistant** and work through steps 3 to 8.

### SSH: "Host key verification failed"

The server's key in `~/.ssh/known_hosts` does not match. Remove the old entry:

```powershell
ssh-keygen -R github.com
```

### HTTPS: "Authentication failed" although the password is correct

GitHub no longer accepts account passwords for Git. Create a **personal access token** and enter it as the password.

### A "Connect to GitHub" window appears

Not from AGm anymore: since 1.5.2.1, AGm switches off the windows of the Git Credential Manager and asks for passwords and tokens itself. If you still see such a window, it comes from another program, such as Git in a terminal.

### Clone: "5 wrong attempts, the clone was cancelled"

The passphrase or password was rejected 5 times, so AGm removed the files of the clone. Check the key or token and start the clone again. For GitHub over HTTPS use a **personal access token**, not your account password.

### Wrong stored credentials / passphrase

AGm asks again automatically when the stored value is rejected. The new value replaces the old one if **Remember** is ticked. To remove a saved value, use **Forget** in **✎ Edit** profile.

### "has no upstream branch"

AGm fixes this automatically with `git push --set-upstream <remote> <branch>`.

### Push rejected after a Git Reset

The removed commits were already pushed. Only if you really want to overwrite the remote history:

```powershell
git push --force-with-lease
```

### Push fails with "large files detected", HTTP 413 or "remote end hung up"

A file is too large. See [Large File Check](Large-File-Check).

### "No response for 300 s, process stopped"

Git produced no output for 5 minutes (network problem, a prompt waiting for input, or a server that does not respond). Try the command in the [CLI Window](CLI-Window) to see what happens.

### Pull reports a conflict

Resolve the conflicted files, then `git add` them and `git commit` (merge) or `git rebase --continue` (rebase) in the CLI window.

---

## Commits

### "Please tell me who you are"

Set your identity: [Git Identity](Git-Identity).

### "Nothing to commit, skipped."

There were no changes. This is not an error.

### A parent repository stays red after committing its submodule

Check the parent and the submodule together. AGm then commits the submodule first and the parent afterwards, so the parent records the new submodule commit.

---

## SSH tools

### "Enable & Start (Admin)" does nothing

The administrator prompt was cancelled, or your account has no administrator rights. Run PowerShell **as Administrator**:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

### ssh-add: "UNPROTECTED PRIVATE KEY FILE"

AGm fixes the permissions automatically. Manually:

```powershell
icacls <key> /inheritance:r
icacls <key> /grant:r %USERNAME%:F
```

---

## Still stuck?

Copy the log with **📋 Copy Log** and send it to [avarwand@yahoo.com](mailto:avarwand@yahoo.com), together with your AGm version and operating system. Remove private paths or URLs first if needed.
