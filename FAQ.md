# FAQ

### Is AGm free?

Yes, download it from the [Releases page](https://github.com/avarwand/AGm/releases).

### Which operating systems are supported?

AGm is made for Windows 10 and Windows 11. It is available as an MSI installer and as a portable EXE, see [Installation](Installation).

### Can I install AGm with WinGet?

Yes. AGm is **WinGet Verified**. Run:

```powershell
winget install --id Avarwand.AGm -e
```

Update later with `winget upgrade --id Avarwand.AGm -e`. See [Installation](Installation#option-1-winget-recommended).

### What does "WinGet Verified" mean?

AGm is published in Microsoft's official WinGet community repository. Before a version is published there, Microsoft checks it automatically: the manifest, an installation test and a malware scan.

### Does AGm replace Git?

No. AGm runs the real `git` command in the background. Everything it does, you could also do in a terminal, and your repositories stay normal Git repositories.

### Can I see which commands AGm runs?

Yes. Every command is printed in the Output Log as `$ git …` before it runs.

### Which files does Stage All add?

`git add .`, which means all new, modified and deleted files in the repository, except files listed in `.gitignore`.

### Does AGm change anything without asking?

Push, the push workflows, Stash Pop, Reset, Submodule Remove, profile removal and config reset all ask for confirmation. The Auto-Commit Timer commits without asking, but only after you started it, and it never pushes.

### Are my passwords safe?

Only if you choose **Remember**, they are stored in the config file, **Base64 encoded, not encrypted**. They are never written to the command line. For the best security use ssh-agent for SSH and a token with limited rights for HTTPS. See [Authentication](Authentication).

### Can I work with several GitHub accounts?

Yes. Create one SSH key per account, register each with its own Host alias in `~/.ssh/config` (AGm offers this when creating or importing a key) and use the alias in the remote URL, for example `git@work_key:company/repo.git`. Set the matching name and e-mail per repository in [Git Identity](Git-Identity).

### Why is my parent repository red after I committed the submodule?

The parent records which commit of the submodule it uses. Check both and commit together: AGm commits the submodule first, then the parent.

### Can I use AGm with GitLab, Bitbucket, Gitea or my own server?

Yes, AGm works with any Git server. The large-file limits (50 / 100 MB) follow GitHub's rules, other servers may have different limits.

### Does AGm go online?

Only when you use a function that needs it. **Pull, Push, Fetch, Clone** and the **SSH test** connect to your own Git servers. The **update check** asks GitHub for the latest release, only when you click **Check for Updates** or have switched on the automatic check. AGm collects no data. See [Updates](Updates).

### AGm is too big for my laptop screen

AGm shrinks automatically on small screens. If you want it even smaller or larger, choose an **Interface size** in **Help → Settings… → 🖥 Display** and restart AGm. See [Settings](Settings#-display).

### Can I keep working while AGm runs a long Push or Clone?

Yes. All Git work runs in the background, so the window stays responsive. Buttons that would start a second operation are disabled until the current one finishes, and **🛑 Stop** is always available. See [Git Operations](Git-Operations#background-processing).

### Where are my settings?

In `~/.agm/agmconf` unless you chose another file. See [Configuration File](Configuration-File).

### How do I move AGm to another computer?

Copy the config file and load it with **File → Load Config…**. Your SSH keys have to be set up on the new computer with the [SSH Setup Assistant](SSH-Setup-Assistant).

### How do I report a bug or request a feature?

Write to [avarwand@yahoo.com](mailto:avarwand@yahoo.com).
