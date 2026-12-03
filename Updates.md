# Updates

AGm can tell you when a new version is available on GitHub. **Nothing is downloaded or installed automatically.**

---

## Update with WinGet

If you installed AGm with WinGet, one command updates it:

```powershell
winget upgrade --id Avarwand.AGm -e
```

`winget upgrade` without a name lists every installed program that has an update, AGm included. A new AGm version appears in WinGet a little later than on GitHub, because Microsoft validates it first. See [Installation](Installation#option-1-winget-recommended).

---

## Check manually

1. Open **Help → Manual and Info**.
2. Click **Check for Updates** at the bottom.

AGm asks GitHub for the latest release (`api.github.com`). While it checks, a small *Checking for updates…* window is shown.

* If you already have the newest version: *You have the latest version (v1.5.2.1).*
* If a newer version exists, the update window opens (see below).

---

## Check automatically at startup

Tick **Check for updates automatically at startup** in **Help → Manual and Info**.

* AGm then checks in the background when it starts, **at most once per 24 hours**.
* You only see something when a new version exists that you have not skipped.
* This option is **off** by default.

---

## The update window

**🎉 A new version is available!**

| Shows | Example |
|---|---|
| **New version** | v1.6.0.0 |
| **Installed version** | v1.5.2.1 |
| **Release date** | 20 November 2026 |

| Button | Effect |
|---|---|
| **⬇ Download** | Opens the release page on GitHub in your browser |
| **Later** | Closes the window, you are reminded again next time |
| **Skip this version** | This version is not shown again by the automatic check. A newer one is. |

Install the new version as described in [Installation](Installation), or run `winget upgrade --id Avarwand.AGm -e`. Your profiles and settings are kept.

---

## Privacy

The update check only sends a normal web request to GitHub. No personal data and no information about your repositories is sent. Without the automatic check, AGm only contacts GitHub when you click **Check for Updates**.

The update settings (automatic check, time of the last check, skipped version) are stored in `C:\Users\<name>\.avarwand\agm\settings.json`.
