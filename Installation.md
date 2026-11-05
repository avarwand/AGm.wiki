# Installation

AGm is a Windows application. It is available in two forms:

| Form | Description |
|---|---|
| **MSI installer** | Installs AGm with a Start menu entry and can be removed via *Settings → Apps* |
| **Portable EXE** | A single file, no installation needed. Ideal for USB sticks or computers without admin rights. |

Download both from the [Releases page](https://github.com/avarwand/AGm/releases).

---

## Requirements

| Requirement | Details |
|---|---|
| **Operating system** | Windows 10 or Windows 11 |
| **Git for Windows** | Always required, download from [git-scm.com/download/win](https://git-scm.com/download/win) |
| **OpenSSH client** | Only for SSH remotes (`git@github.com:…`). Included in Windows 10 / 11, the [SSH Setup Assistant](SSH-Setup-Assistant) checks it for you. |

AGm uses the Git installation on your computer to run all operations, so Git must be installed and available on the `PATH` (this is the default when installing Git for Windows).

At the bottom right of the main window AGm shows whether Git was found:

* ✅ **Git is here!** (with the Git version)
* ⚠️ **Git not found**, with a link to the Git for Windows download page

---

## Option 1: MSI installer

1. Download the `.msi` file from the [Releases page](https://github.com/avarwand/AGm/releases).
2. Double-click it and follow the setup wizard.
3. Start AGm from the Start menu.

**Update:** run the MSI of the new version. Your profiles and settings are kept, because they are stored separately in your user folder (see [Configuration File](Configuration-File)).

**Uninstall:** *Settings → Apps → Installed apps → AGm → Uninstall*. Your configuration in `C:\Users\<name>\.agm\` is not deleted, so you can remove this folder by hand if you do not need it anymore.

---

## Option 2: Portable EXE

1. Download the `.exe` file from the [Releases page](https://github.com/avarwand/AGm/releases).
2. Put it into any folder, for example `C:\Tools\AGm\`.
3. Double-click it.

**Update:** replace the EXE with the new version. Your profiles and settings are kept.

---

## Windows SmartScreen

When you start AGm for the first time, Windows may show *"Windows protected your PC"*. Click **More info** and then **Run anyway**.

---

## First start

On the first start AGm:

1. creates the hidden folder `C:\Users\<name>\.agm\` with the config file `agmconf`, see [Configuration File](Configuration-File),
2. checks whether Git is installed,
3. checks `C:\Users\<name>\.ssh\config` for entries that point to key files which no longer exist and offers to remove them,
4. tells you once if no SSH key exists on the computer yet and offers to open the [SSH Setup Assistant](SSH-Setup-Assistant). You can choose **Later** or **Don't show again**.

No console windows appear while AGm works, all Git processes run hidden in the background.

On a small screen (for example a laptop with 125 % or 150 % Windows scaling) AGm shrinks its interface automatically so everything fits. See [Settings](Settings#-display).

To be told about new versions, switch on **Check for updates automatically at startup** in **Help → Manual and Info**. See [Updates](Updates).

Next step: [Getting Started](Getting-Started)
