# Commit Message and Tags

The **💬 Commit Message** section has two parts: the commit message on the left and the tag options on the right.

---

## Commit message

| Setting | Message used |
|---|---|
| ☑ **Use current date & time as commit message** (default) | The current time, for example `2026-10-05 14:32:10` |
| ☐ unticked | The text you type into the field below |

If the box is unticked and the field is empty, AGm refuses to commit and asks you to enter a message.

The message is used by **✅ Commit**, **📦 Stage & Commit**, **🚀 Stage, Commit & Push** and **⚡ Pull → Stage → Commit → Push**.

---

## Tags

Tags mark a specific commit, typically a release such as `v1.2.0`. AGm always creates **annotated** tags (`git tag -a`).

Tags are only available when **exactly one repository is checked** (or none yet). As soon as more than one repository is checked, the tag options turn grey and the hint *Tags need a single checked repository* appears.

### Way 1: Tag the new commit

1. Tick **🏷 Add a tag**.
2. Enter the tag name, for example `v1.2.0`.
3. Click **✅ Commit**, **📦 Stage & Commit**, **🚀 Stage, Commit & Push** or **⚡ Pull → Stage → Commit → Push**.

AGm then runs, for example:

```
git add .
git commit -m "<message>"
git tag -a v1.2.0 -m "<message>"
git push --progress
git push --progress origin refs/tags/v1.2.0
```

* The tag is created right after the commit.
* With a push workflow the tag is pushed right after the branch.
* If **no new commit** was created (nothing to commit), the tag is skipped and the log says `🏷 Tag skipped, no new commit was created.`
* After the run the tag box is unticked and the field is cleared, because a tag is used only once.

### Way 2: Tag the current commit

Use this to tag the commit that already exists (`HEAD`) without making a new one.

1. Tick **🏷 Add a tag** and enter the name.
2. Click **🏷 Apply tag to current commit…**.
3. AGm shows the current commit and asks:
   * **Create & Push**: `git tag -a <tag> -m <tag>` and `git push <remote> refs/tags/<tag>`
   * **Create only**: only the local tag
   * **Cancel**

This button is **disabled while the repository has uncommitted changes** (red). In that case the hint explains that the tag will be added by committing, so use Way 1.

### Tag name validation

Before anything runs, AGm checks:

* the name is not empty,
* the name is a valid Git reference (`git check-ref-format`): no spaces and none of `~ ^ : ? * [ \` or `..`,
* the tag does **not** already exist in the repository.

---

## Tag menu

**🏷 Tag ▾** in the operation grid shows the tags of all checked repositories, neatly aligned per repository:

| Entry | Shows |
|---|---|
| `git tag` | All tags, newest first |
| `git show-ref --tags` | Every tag with the full ID of the **commit** it points to and its date |
| `git describe --tags --abbrev=0` | The latest tag reachable from the current commit |

For annotated tags AGm shows the commit ID (not the ID of the tag object), so you can compare it directly with `git log`. Repositories without tags show `(no tags)`.
