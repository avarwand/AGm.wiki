# Configuration File

AGm stores profiles, credentials and UI settings in one file.

---

## Location

| File | Default path | Purpose |
|---|---|---|
| `agmconf` | `~/.agm/agmconf` | The configuration |
| `.agmpointer` | `~/.agm/.agmpointer` | Remembers which config file is active |

`~` is your user folder, so the full default path is `C:\Users\<name>\.agm\agmconf`. The `.agm` folder and the pointer file are hidden.

The active path is shown in **Help → Manual and Info → Config location**.

---

## Content

The file contains JSON, **Base64 encoded**:

```json
{
  "agm_version": "1.5.2.1",
  "profiles": [
    {
      "name": "My Project",
      "path": "D:/Projects/my-project",
      "remote_name": "origin",
      "remote_url": "git@github.com:me/my-project.git",
      "credentials": { "u": "…", "p": "…", "sp": "…" }
    }
  ],
  "ui_settings": {
    "log_font": "Consolas",
    "log_zoom": 7,
    "log_spacing": 100,
    "cli_opacity": 1.0,
    "ssh_directory": "C:/Users/me/.ssh",
    "ui_scale": "auto"
  }
}
```

`credentials` only contains values when you chose **Remember** in a credential or passphrase dialog: `u` = username, `p` = password / token, `sp` = SSH passphrase.

> ⚠️ Base64 is an **encoding, not encryption**. Treat the config file like a password file and do not share it. See [Authentication](Authentication#how-secrets-are-stored).

AGm can also read a config file that contains plain (not encoded) JSON.

---

## File menu

| Entry | Shortcut | Effect |
|---|---|---|
| **Load Config…** | `Ctrl+O` | Opens another config file. It becomes the **active** config and is used on the next start too. |
| **Save Config** | `Ctrl+S` | Saves to the active file. (AGm also saves automatically after every change.) |
| **Save Config As…** | `Ctrl+Shift+S` | Saves to a new file, which then becomes the active config |
| **Reset to Default Path** | | Moves back to `~/.agm/agmconf`, **keeping** the current profiles |
| **Reset to Default Config** | | Moves back to the default path and **deletes all profiles** (cannot be undone) |

---

## Typical uses

### Keep the config in a synced folder

**Save Config As…** into a folder such as OneDrive or Dropbox. AGm remembers this path through the pointer file.

### Separate profile sets

Save one config per customer or project group and switch with **Load Config…**.

### Move to a new computer

Copy the config file to the new computer and load it with **Load Config…**. Check that the repository paths exist there, otherwise edit the profiles.

### Missing active file

If the file named in the pointer no longer exists, AGm falls back to `~/.agm/agmconf`.

---

## Update settings

The settings of the update check (automatic check on or off, time of the last check, skipped version) are not part of the config file. They are stored per Windows user in:

```
C:\Users\<name>\.avarwand\agm\settings.json
```

See [Updates](Updates).
