# Git Identity

Git writes a **name** and an **e-mail address** into every commit. GitHub and GitLab link commits to your account by the e-mail address. Without them, `git commit` fails.

Open the window with **Git → Git Identity (user.name / user.email)…** or by clicking the **👤** button at the top right of the main window.

---

## Header button

| Display | Meaning |
|---|---|
| green **👤 Your Name** | A global identity is set. The tooltip shows name and e-mail. |
| orange **👤 Set your Git name / e-mail** | No global identity, commits will fail |

---

## Identities on this computer

The upper part of the window lists **every identity** AGm can find, in one table:

| Column | Content |
|---|---|
| **Scope** | System, Global or Local (one repository) |
| **Repository** | The repository, for local identities |
| **user.name** | The name |
| **user.email** | The e-mail address |

The repositories of all your profiles are read in the background, so the window opens immediately.

| Button | Function |
|---|---|
| **➕ New identity** | Give any repository its **own user** (name + e-mail) |
| **✎ Edit** | Load the selected identity into the fields below |
| **🗑 Remove** | Remove `user.name` and `user.email` from the selected scope |
| **↺ Refresh** | Read all identities again |

**Double-click** a row to edit that identity.

---

## Set or change an identity

### Scope

| Option | Command | Applies to |
|---|---|---|
| **System** | `git config --system` | All users of this computer |
| **Global** | `git config --global` | All repositories of your Windows user |
| **This repository only** | `git config --local` | One repository, chosen from the list of your profiles |

A repository setting overrides the global one, and the global one overrides the system one. The bottom of the window shows the **effective** identity of the selected repository.

> ℹ️ There can be only **one global user** on this computer. To use another name in a repository, give that repository its own identity.

### Fields

* **user.name**: for example `Jane Doe`
* **user.email**: for example `jane@example.com`

For **Global** both fields are required. If the e-mail does not contain `@`, AGm asks whether to save anyway.

For **This repository only**, an empty field **removes** the repository override, so the global value is used again.

---

## New identity for a repository

1. Click **➕ New identity**.
2. Choose the repository.
3. Enter the name and e-mail.
4. Save.

---

## Automatic check before committing

Before **Commit**, **Stage & Commit**, the push workflows and tag creation, AGm checks whether a name and e-mail are known (globally or in every affected repository). If not, the window opens with an explanation, and the operation continues only after the identity has been saved.

---

## Different identities for work and private projects

Set your private identity **globally**, then click **➕ New identity**, choose a work repository and enter the work identity.
