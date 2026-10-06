# FAQ

### Is AGm free?

Yes, download it from the [Releases page](https://github.com/avarwand/AGm/releases).

### Which operating systems are supported?

The EXE runs on Windows. The Python script runs on Windows, Linux and macOS (Python 3.8+ with PyQt5). The SSH service helpers (Install OpenSSH, Enable & Start ssh-agent, `core.sshCommand`) are Windows features. On Linux and macOS these steps are not needed or done by your system.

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

### Where are my settings?

In `~/.agm/agmconf` unless you chose another file. See [Configuration File](Configuration-File).

### How do I move AGm to another computer?

Copy the config file and load it with **File → Load Config…**. Your SSH keys have to be set up on the new computer with the [SSH Setup Assistant](SSH-Setup-Assistant).

### How do I report a bug or request a feature?

Write to [avarwand@yahoo.com](mailto:avarwand@yahoo.com).
