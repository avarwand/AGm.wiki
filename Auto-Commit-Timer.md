# Auto-Commit Timer

The timer commits all checked repositories that have changes, automatically, at a fixed interval. It is useful as a "safety net" for work in progress.

---

## Use

1. Check the repositories that should be committed automatically.
2. Tick **Enable** in **⏱ Auto-commit Timer**.
3. Set the interval: **every** `1` to `9999` **minutes** or **hours** (default: 60 minutes).
4. Click **▶ Run Timer**.

**▶ Run Timer** is only active when **Enable** is ticked **and** at least one profile is checked.

While the timer runs:

* the button turns red: **■ Stop Timer**,
* the interval fields are locked,
* a countdown shows the next run, for example `next in 42m 07s`.

Click **■ Stop Timer** (or untick **Enable**) to stop it.

---

## What happens at every tick

1. AGm runs `git status --porcelain` for every **checked** repository.
2. Repositories **without** changes are skipped. If none has changes, the log says:
   `⏱ [2026-10-05 14:00:00] Auto-commit check, no changes found in any checked repo.`
3. For repositories **with** changes AGm runs **Stage & Commit** (`git add .` + `git commit`) with the current date and time as the commit message.

The timer only commits, it **does not push**.

If another Git operation is running at that moment, the tick is skipped and logged.

---

## Notes

* The repositories that are checked **at the moment of the tick** are used.
* The timer runs as long as AGm is open.
* Git identity must be set, otherwise the commits fail. See [Git Identity](Git-Identity).
