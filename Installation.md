# Installation

AGm is available in two forms:

| Form | For whom | Needs Python? |
|---|---|---|
| **Windows EXE** | Most Windows users | No, everything is bundled |
| **Python script** (`AGm x.y.z.py`) | Windows, Linux, macOS | Yes, Python 3.8 or newer |

Download both from the [Releases page](https://github.com/avarwand/AGm/releases).

---

## Requirements

### Git (always required)

AGm runs the real `git` command in the background, so Git must be installed and available on the `PATH`.

* **Windows:** [Git for Windows](https://git-scm.com/download/win)
* **Linux:** `sudo apt install git` (Debian / Ubuntu), `sudo dnf install git` (Fedora), …
* **macOS:** `xcode-select --install` or `brew install git`

At the bottom right of the main window AGm shows whether Git was found:

* ✅ **Git is here!** (with the Git version)
* ⚠️ **Git not found**, with a link to the Git download page

### OpenSSH (only for SSH remotes)

If your remotes look like `git@github.com:user/repo.git`, you also need an OpenSSH client and an SSH key. The [SSH Setup Assistant](SSH-Setup-Assistant) checks and sets up everything step by step.

---

## Option 1: Windows EXE

1. Download the EXE from the [Releases page](https://github.com/avarwand/AGm/releases).
2. Put it into any folder, for example `C:\Tools\AGm\`.
3. Double-click it.

Nothing else is needed. No console windows will pop up, all Git processes run hidden.

> **Windows SmartScreen:** an unsigned EXE may trigger the message "Windows protected your PC". Click **More info** and then **Run anyway**.

---

## Option 2: Python script

1. Install Python 3.8 or newer ([python.org](https://www.python.org/downloads/)).
2. Download `AGm x.y.z.py`.
3. Start it:

```bash
python "AGm 1.4.75.1.py"
```

On Linux / macOS use `python3` if `python` points to Python 2.

### Automatic dependency installation

AGm needs only one library: **PyQt5**. If it is missing, AGm installs it automatically on the first start:

```
============================================================
[AGm] Missing libraries, installing now …
[AGm] Installing PyQt5 (Qt5 GUI framework) …
[AGm] ✅  PyQt5 installed successfully.
[AGm] ✅  All dependencies satisfied, starting AGm …
```

On Linux AGm first tries `pip install --break-system-packages` (needed on newer distributions) and, if that fails, retries without this flag.

If the automatic installation fails, install PyQt5 yourself and start AGm again:

```bash
pip install PyQt5
```

On some Linux distributions the package manager version works better:

```bash
sudo apt install python3-pyqt5
```

---

## Building your own EXE (optional)

The script is prepared for PyInstaller (it detects the frozen state and skips the dependency check). A typical build command:

```bash
pip install pyinstaller PyQt5
pyinstaller --onefile --windowed --name AGm "AGm 1.4.75.1.py"
```

The EXE is created in the `dist` folder.

---

## First start

On the first start AGm:

1. creates the folder `~/.agm/` (hidden on Windows) with the config file `agmconf`, see [Configuration File](Configuration-File),
2. checks whether Git is installed,
3. checks `~/.ssh/config` for entries that point to key files which no longer exist and offers to remove them,
4. tells you once if no SSH key exists on the computer yet and offers to open the [SSH Setup Assistant](SSH-Setup-Assistant). You can choose **Later** or **Don't show again**.

Next step: [Getting Started](Getting-Started)
