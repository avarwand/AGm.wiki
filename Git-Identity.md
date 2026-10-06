# Git Identity

Git writes a **name** and an **e-mail address** into every commit. GitHub and GitLab link commits to your account by the e-mail address. Without them, `git commit` fails.

Open the dialog with **Git → Git Identity (user.name / user.email)…** or by clicking the **👤** button at the top right of the main window.

---

## Header button

| Display | Meaning |
|---|---|
| green **👤 Your Name** | A global identity is set. The tooltip shows name and e-mail. |
| orange **👤 Set your Git name / e-mail** | No global identity, commits will fail |

---

## The dialog

### Scope

| Option | Command | Applies to |
|---|---|---|
| **Global** | `git config --global` | All repositories on this computer |
| **This repository only** | `git config --local` | Only the checked repository. Available when **exactly one** profile is checked. |

A repository setting overrides the global one. The bottom of the dialog shows the global identity and the **effective** identity in the checked repository.

### Fields

* **user.name**: for example `Jane Doe`
* **user.email**: for example `jane@example.com`

For **Global** both fields are required. If the e-mail does not contain `@`, AGm asks whether to save anyway.

For **This repository only**, an empty field **removes** the repository override, so the global value is used again.

---

## Automatic check before committing

Before **Commit**, **Stage & Commit**, the push workflows and tag creation, AGm checks whether a name and e-mail are known (globally or in every affected repository). If not, the dialog opens with an explanation, and the operation continues only after the identity has been saved.

---

## Different identities for work and private projects

Set your private identity **globally**, then check a work repository and set the work identity with **This repository only**.
