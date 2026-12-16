---
title: Use Git
description: Keep a history of your app's code and commit, sync with GitHub, work in branches, resolve conflicts and share the work with a team, from the Git panel in cloud and local projects.
keywords: [git, github, what is git, version control, source control, repository, commit, push, pull, sync, publish branch, branch, merge, conflict, resolve conflicts, merge conflict, commit history, revert, undo commit, stage, diff, initial commit, team, collaborate, collaborators, pull request, backup, GitHub Desktop]
---

Git keeps a history of your project. You can see what changed and when, go back when something breaks, try ideas on a branch without risking your working app, keep a backup on GitHub, and work with others without overwriting each other's work. The **Git** panel brings all of this into Nowa, in cloud and local projects alike.

## Git in a minute {#git-in-a-minute}

New to Git? These are the words you'll meet on this page.

| Word | What it means |
|---|---|
| Repository | Your project's files plus the full history of the changes saved in them. |
| Commit | A saved snapshot of your files, with a short message that says what changed, such as "Add the booking screen". Your history is a list of commits. |
| Stage | Pick which changes go into the next commit. |
| Remote | A copy of the repository somewhere else, usually on GitHub. |
| Push and pull | Push sends your new commits to the remote. Pull brings in commits that are on the remote but not in your project yet, such as a teammate's. |
| Branch | A separate line of work. Build a feature on its own branch while the main version of your app stays as it is. |
| Merge | Bring the commits of one branch into another. |
| Conflict | Two versions changed the same lines of a file, so Git asks you which one to keep. |

## Before you start

- **Any plan, to commit.** The **Git** panel works on every plan: see your changes and diffs, commit, discard, browse your history, and undo or revert commits. **Push**, **Pull**, **Fetch**, **Sync**, **Manage Remotes** and branch actions need a plan with GitHub. On other plans they show **Time to level up** with an **Upgrade** button. See [pricing](https://nowa.dev/pricing).
- **A project in your account or on your computer.** The **Git** panel isn't available in the [playground](../get-started/playground.md).
- **A remote repository, to sync.** You can commit without one. To push and pull, see [Connect GitHub](github.md).

Cloud projects run Git on Nowa's servers. Local projects run Git on your computer, on the same repository your other tools use. Want a cloud copy and a local copy of the same app to stay in step? Git can do that too: see [Move work between a cloud and a local project](#move-work-between-a-cloud-and-a-local-project).

## Open the Git panel

Click **Git** in the left sidebar, or the branch name in the status bar, where a `*` after the name means you have uncommitted changes. A badge on the icon counts your changed files.

New projects start with a repository and an **Initial commit**, so there's nothing to set up. In a project that has no repository yet, for example a cloud [import](import.md), click **Create Git Repository...**. The new repository starts empty, so every file shows under **Changes** until you make a first commit, with a message such as "First version".

![The Git panel opened from the Git icon in the left sidebar (highlighted), on the order-screen branch: the 1 file not saved row, Staged Changes with home_page.dart, Changes with README.md and home_page.dart, a commit message in the box, and the Save & Commit Staged button, which saves the unsaved edit before it commits.](/img/docs/code/code-git-1.png)

## Commit your changes

Everything you change, on the board, in **Details** or with Nowa AI, ends up in your project's files, and the changed files are listed under **Changes**. Each one shows what happened to it: **A** (green) added, **M** (blue) modified, **D** (red) deleted or **R** renamed. Files you stage move to **Staged Changes**.

1. Type a **Commit message** that says what you changed, such as "Add the booking screen". You'll be glad of it when you scroll back through the history.
2. Click the button under the box. It reads **Commit All** and commits every change. Once you stage files, it reads **Commit Staged** and commits only those. With unsaved edits ("2 files not saved" above the list), it reads **Save & Commit All** or **Save & Commit Staged** and saves them first.
3. Wait for "Committed successfully."

A commit stays in your project until you push it, so nothing reaches GitHub yet. When you're ready to share, see [Sync with GitHub](#sync-with-github). Commit often, for example each time a screen or a fix works: small commits are easier to read and easier to undo.

Staging lets you put only some of your changes in a commit, for example to keep a new screen and an unrelated color fix apart. To stage a file, hover it and click **Stage file**. To stage everything, hover **Changes** and click **Stage changes**. **Unstage file** and **Unstage changes** do the reverse.

To pick files in a dialog, hover the branch row, click **...** and choose **Commit**. In **Create Commit**, select files under **Not Added**, click `>>` to stage them under **Added** (`<<` unstages them), type a message and click **Commit**. **Add Files...** in the same menu stages files without committing.

Commits carry a name and an email, and new projects use your account's. A local project uses the identity in its repository or in Git on your computer. When a project has none, Nowa asks for it as you commit ("You need to set your identity first"), or you can [set your identity](github.md#set-your-git-identity) ahead of time.

:::tip
Rather ask? In **Agent** mode, Nowa AI can use Git for you: try "commit my changes" or "revert my last commit". Discarding changes, deleting branches, pushing and pulling stay with you, in the **Git** panel.
:::

## Review or discard changes

- **Review.** Click a changed file to open its diff, a view of the lines that changed, in a tab. The diff opens on the first change and shows each line's old and new line number, while unchanged code folds away behind **Show N unchanged lines**. **Previous change** and **Next change** step through the edits, and the tab and a badge say whether it's the **Staged** or **Unstaged** version. **Open file** opens the file, and in code mode it jumps to the change you're reading. Another file you click opens in the same tab.
- **Discard.** Hover a file and click **Discard file changes**, or hover **Changes** (or **Staged Changes**) and click **Discard all changes**. Confirm with **Continue**.

![The diff tab of main.dart (Unstaged), next to the home_page.dart tab: the path /lib/main.dart, the change stepper at 1/2, +2 in green and -1 in red, the Unstaged badge and Open file. Below, each line shows its old and new line number: line 12 removed in red and its new version added in green, then the Show 13 unchanged lines bar (highlighted), then the added line title: 'Corner Coffee', in green.](/img/docs/code/code-git-3.png)

:::warning
Discarding puts your files back to the last commit and deletes files you added since. You can't undo it.
:::

The [Update for Flutter 3.50.1](packages.md#flutter-update) leaves its changes here for you to review: **Discard all changes** undoes it.

## Sync with GitHub

Committing saves your work in your project. Syncing shares it: your commits go up to GitHub, and anything new on GitHub comes down. When there's nothing left to commit, the button under the commit box reads **Sync**. Arrows show how many commits you'll push (↑) and pull (↓).

- **Sync** pulls first, then pushes, and shows "Sync complete".
- **Publish Branch** takes its place for a branch that isn't on the remote yet, and pushes it.
- **Push** and **Pull** in the **...** menu do one half each.

The sync icon next to the branch name in the status bar does the same, once the branch is on the remote.

Once synced, your commits show on GitHub with the name and email of your [Git identity](github.md#set-your-git-identity).

With no remote yet, **Publish Branch** and **Sync** open **Manage Remotes** so you can [create or connect a repository](github.md#connect-a-repository), while **Push** and **Pull** report "No remote repository found".

Nowa checks the remote for new commits only every few minutes. To check right away, click **Fetch** on the branch row; pulling and pushing check too. If you see "You need to provide authentication for this action" or "You need to add your credentials to access the remote repository", Nowa can't sign in to GitHub yet: connect your account, or add an access token (a password-like code you create on GitHub), as [Connect GitHub](github.md) explains.

If a **Pull** brings in changes that clash with yours, **Resolve Conflicts** opens. After a clash during **Sync**, the files appear under **Conflicts** instead; see [Resolve conflicts](#resolve-conflicts). In a local project, a pull that would overwrite uncommitted changes stops and asks you to commit first.

## Work with branches

A branch keeps one piece of work apart from the rest. Create one for each feature or fix, such as `booking-screen`, and your main branch keeps the working version of your app while you experiment. When the feature is ready, merge it back. Switching branches updates your files, so the board shows that branch's version of your app. When a switch, pull or merge changes many Dart files or Nowa's project settings, Nowa reloads the whole project instead ("Switched to booking-screen, reloading project").

Click the branch name at the top of the panel. The menu opens below it, with a **Search branches** field and your branches. A check mark marks the current branch. When the remote has branches you don't have locally yet, they're listed too, and the menu splits into **Local** and **Remote**. Branches with the newest commits come first, and every branch but the current one shows how long ago its last commit was (such as `2d`).

| To | Do this |
|---|---|
| Switch | Click a branch. Nowa saves your open edits first, and your uncommitted changes come along. If they clash with the other branch, Nowa asks "Switch branch?": click **Bring my changes** to carry them over (clashes open **Resolve Conflicts**) or **Cancel**. |
| Create | Click **New branch**, type a **Branch Name** and click **Create Branch**. The new branch starts from the current one and Nowa switches to it. Spaces become `-`. |
| Use a remote branch | Click it under **Remote**. Nowa creates a local branch that follows it. |
| Merge | Hover another branch, click **Merge into current branch**, then **Merge**. Commit or discard your changes first. |
| Delete | Hover a local branch you're not on, click **Delete branch**, then **Delete Branch**. The remote branch stays. |

![Two steps side by side: the branch menu open below the order-screen branch name, with the Search branches field, the current branch order-screen with a check mark (highlighted), main with how long ago its last commit was (8d), and New branch; then the Switch branch? dialog shown after clicking main with uncommitted changes, reading Your local changes conflict with main., with Cancel and Bring my changes. This is a cloud project with no remote yet, so the menu has no Local and Remote groups.](/img/docs/code/code-git-2.png)

A branch you delete in Nowa stays on GitHub. To delete it there too, open the repository on GitHub, choose **View all branches** in its branch menu and click the trash icon next to the branch.

In a local project you can also switch branches in another tool, such as VS Code, GitHub Desktop or a terminal (`git checkout branch-name`). Nowa notices and reloads the files that changed: see [What syncs and when](vs-code.md#what-syncs-and-when).

## Resolve conflicts

A conflict happens when both sides changed the same lines of a file. After a **Pull**, a merge or **Bring my changes**, **Resolve Conflicts** opens by itself and shows one file at a time. Two read-only panes hold the whole file, so you can compare before you choose: **Local** is your version and **Remote** is the one coming in.

1. Read both panes, then click **Accept Local** or **Accept Remote** to keep that version. You choose per file, not per line.
2. Repeat for each file. Nowa stages the resolved files.
3. Commit as usual.

To reopen it, or to open it after a **Sync**, expand **Conflicts** and hover a file for **Resolve conflict**, or the section for **Resolve all conflicts**.

## Browse and undo history

Expand **Commit History** at the bottom of the panel (**Refresh Commits** reloads it). Click a commit to see its message, whether it's **Pushed** or **Not Pushed**, and its changed files, then click a file for its diff. Right-click a commit for actions:

| Action | What it does |
|---|---|
| **Copy SHA** | Copies the commit's ID. |
| **Undo commit** | Takes back your latest commit and moves its changes to **Staged Changes**. It works only on the latest commit, and only before you push it. |
| **Revert commit** | Undoes the changes of the commit you picked with a new commit, so it also works on older and pushed commits. If the undo clashes with later changes, **Resolve Conflicts** opens; commit to finish. |

Both are greyed out when they can't run. Neither works on a repository's first commit. With the **View Only** role the menu has only **Copy SHA**. With uncommitted changes they stop with "Commit or discard your changes first".

## Work with a team {#work-with-a-team}

A Nowa [workspace](../account/workspaces.md) shares cloud projects with your teammates, so you can [work on a project together](../account/work-together.md) at the same time. You share its Git too, so when one of you switches branches, the project switches for everyone. Git and GitHub are for working apart: several people change the same app, each in their own project, and bring the work together. Your project is a normal Flutter repository, so teammates can work in Nowa or in their own editor, and Nowa needs no extra branches of its own.

1. One person connects the project to a GitHub repository: [create or connect a repository](github.md#connect-a-repository).
2. On GitHub, they invite the others. For a repository in their personal account: open the repository, click **Settings**, then **Collaborators** in the "Access" section of the sidebar. Click **Add people**, pick a teammate and confirm. Each teammate accepts the invitation GitHub sends them by email.
3. Each teammate [connects their own GitHub account](github.md#connect-github) and creates their project with [Clone from GitHub](import.md#clone-from-github): a cloud project, or a local one with **Local-only** in the desktop app. That list only shows repositories the teammate's own GitHub connection reaches, so a repository in someone else's account may be missing. If it is, clone it with another Git tool, such as GitHub Desktop, and open the folder with [Import project](import.md#import-a-project-from-a-folder) as a local-only project. That tool can also push and pull for it if Nowa's **Git** panel can't sign in to it.
4. Everyone works on their own branch, commits, and clicks **Sync** to share (**Publish Branch** the first time). Sync before you start working too, so you build on the latest version.

When a feature is finished, merge its branch in Nowa, or open a pull request on GitHub: a page where the team reviews and discusses a branch before it's merged. After a merge on GitHub, switch to the branch it went into and click **Sync** to bring the result into your project. If two people changed the same lines, Nowa shows the clash when you pull, sync or merge: see [Resolve conflicts](#resolve-conflicts).

## Move work between a cloud and a local project

Git shares work between a cloud project and a local one without overwriting either, unlike [Project Sync](local-projects.md#link-a-cloud-copy-with-project-sync), which copies every file one way. A common setup: the cloud project for **Deploy**, the local one for VS Code and your simulators, and the GitHub repository in the middle as the copy everyone shares.

![A diagram of that setup: the GitHub repository (Remote Repo) at the top, linked to two copies below it, a cloud project (Cloud Repo, opened with Nowa in the cloud, for one-click deployment and access from anywhere) and a local project (Local Repo, opened with the desktop app, for working beside your editor and hot reload on simulators).](/img/git/git-setup-explanation.png)

1. In the first project, commit your changes.
2. Open **Manage Remotes** and create a GitHub repository. Nowa pushes your commits to it.
3. Create the other kind of project with [Clone from GitHub](import.md#clone-from-github) and pick that repository. To make it a local project, tick **Local-only**.
4. From then on, commit in either project and click **Sync** to push your work and pull the other side's.

## Next steps

- [Connect GitHub](github.md): connect your account, or use an access token.
- [Use Nowa with VS Code](vs-code.md): work on a local project in Nowa and your editor at once.
- [Import an existing Flutter project](import.md): bring in an app you already have, from a folder or from GitHub.
