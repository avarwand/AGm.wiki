# Installation

AGm is a Windows application. You can get it in three ways:

| Way | Description |
|---|---|
| **WinGet** (recommended) | One command installs AGm, and one command updates it later. **WinGet Verified** ✅ |
| **MSI installer** | Installs AGm with a Start menu entry and can be removed via *Settings → Apps* |
| **Portable EXE** | A single file, no installation needed. Ideal for USB sticks or computers without admin rights. |

The MSI installer and the Portable EXE are on the [Releases page](https://github.com/avarwand/AGm/releases).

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

## Option 1: WinGet (recommended)

AGm is available in **WinGet**, the Windows Package Manager that comes with Windows 10 and Windows 11.

> ✅ **WinGet Verified**: AGm is published in Microsoft's official WinGet community repository. Every version there has passed Microsoft's automatic validation (manifest check, installer test and malware scan) before it is published.

**Install:** open **Terminal**, **PowerShell** or **Command Prompt** and run:

```powershell
winget install --id Avarwand.AGm -e
```

You don't need to download or extract anything.

| Task | Command |
|---|---|
| Install | `winget install --id Avarwand.AGm -e` |
| Update to the newest version | `winget upgrade --id Avarwand.AGm -e` |
| Show details and the version WinGet offers | `winget show --id Avarwand.AGm -e` |
| Uninstall | `winget uninstall --id Avarwand.AGm -e` |

`-e` (`--exact`) makes sure exactly this package is used.

> ℹ️ A new AGm version appears in WinGet a little later than on GitHub, because Microsoft validates every version first. `winget show` tells you which version WinGet currently offers. If you want a newer build right away, use the [Releases page](https://github.com/avarwand/AGm/releases).

Your profiles and settings are kept when you update or uninstall, because they are stored separately in your user folder (see [Configuration File](Configuration-File)).

---

## Option 2: MSI installer

1. Download the installer from the [Releases page](https://github.com/avarwand/AGm/releases).
2. If the download is an archive, extract it first with **[7-Zip](https://www.7-zip.org/download.html)** or **[WinRAR](https://www.win-rar.com/download.html?&L=0)**.
3. Double-click the `.msi` file and follow the setup wizard.
4. Start AGm from the Start menu.

**Update:** run the MSI of the new version. Your profiles and settings are kept, because they are stored separately in your user folder (see [Configuration File](Configuration-File)).

**Uninstall:** *Settings → Apps → Installed apps → AGm → Uninstall*. Your configuration in `C:\Users\<name>\.agm\` is not deleted, so you can remove this folder by hand if you do not need it anymore.

---

## Option 3: Portable EXE

1. Download the Portable version from the [Releases page](https://github.com/avarwand/AGm/releases).
2. If the download is an archive, extract it first with **[7-Zip](https://www.7-zip.org/download.html)** or **[WinRAR](https://www.win-rar.com/download.html?&L=0)**.
3. Put the `.exe` file into any folder, for example `C:\Tools\AGm\`.
4. Double-click it.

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
