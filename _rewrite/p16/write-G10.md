# Phase 16 writer log: G10 (Code: Git, GitHub, import, VS Code, local projects)

Pages: `docs/code/git.md`, `docs/code/github.md`, `docs/code/import.md`, `docs/code/local-projects.md`,
`docs/code/vs-code.md`. Every label and behavior below was checked in `/home/user/nowa-3180` (3.18.0, `e649485ea`).
No headings, anchors, images or URLs changed. `site-checks.py`: 0 problems. `check-videos.mjs`: passes.
`audience-check.py` on the five pages: 0.

## PR #31 (docs repo) already did

Checked against 3.18.0 and left as they are:

- **Git on every plan** (`3-17#2`): `git.md:26`, `github.md:14`, `import.md:22,52`. The Git panel has no plan
  gate (`lib/project/panels/git_panel/git_details.dart:29`); Push, Pull, Manage Remotes, Fetch, branch actions and
  Sync call `requireGithub`, which opens **Time to level up** (`git_commands.dart:16-20`, `git_details.dart:156-161,
  398,412,482`); the Git settings still say "Your plan does not support git integration" with **Upgrade**
  (`core/settings/git_settings.dart:37`, `billing/widgets/entitlement_consumer.dart:93`). **Clone from GitHub** is
  gated the same way (`lib/dashboard/dashboard_page.dart:369-376`).
- **Dashboard Upload/Download/Sync** (`3-17#3`): `local-projects.md:43,65`. **Upload to cloud...** for an unlinked
  local project, **Download to local...** for an unlinked cloud project in the desktop app, **Sync...** once linked
  (`lib/dashboard/dashboard_mapper.dart:97-103`, `nowa_ui/dashboard/projects_grid.dart:307-319`). Only the
  settings path in `local-projects.md:65` needed changing (row 3-16#10 below).

## Plan rows

| Plan row | Page | Done | How, where |
|---|---|---|---|
| 3-14-0#64 | git.md | yes | updated: **Stage changes** / **Unstage changes** (:50), **New branch** (:98), **Resolve all conflicts** (:117). Branch menu's **Local** / **Remote** groups in :93 (with 3-14-1#77). |
| 3-14-0#77 | git.md | yes | removed the "panes are the other way round after **Bring my changes**" paragraph; :111 now says **Local** is your version (after **Bring my changes**, your own changes). `local_git_service.dart:609-614`. |
| 3-14-0#78 | git.md | yes | updated :127 (**Revert commit** makes a new commit; clashes open **Resolve Conflicts**, commit to finish) and :129 (with uncommitted changes they stop with "Commit or discard your changes first"). `local_git_service.dart:914-926`, `git_manager.dart:1055-1075`, `git_service.dart:125-127`. |
| 3-14-0#79 | git.md | yes | updated :54: a project without an identity (local included) asks for it as you commit ("You need to set your identity first", `git_details.dart:1187`). Same in github.md:82. |
| 3-14-1#29 | vs-code.md | yes | updated :76: the Git panel updates when files change outside Nowa and each time you come back to Nowa (`git_manager.dart:214,257-266`). git.md#open-the-git-panel left as is (the outside-tools paragraph at git.md:107 already links to vs-code.md). |
| 3-14-1#77 | git.md | yes | updated :34 (`*` after the branch in the status bar = uncommitted changes), added :79 (status bar sync icon with the same arrows), :85 (**Fetch** on the branch row), :93 (Local/Remote groups, most recent first, how long ago, check mark), :62 (**Open file**). `nowa_ui/git/git_branch_status.dart:32-81`, `git_panel_header.dart:39-77,130`, `git_changes.dart:242`. |
| 3-14-1#78 | git.md | yes | added one sentence at :87: in a local project a pull that would overwrite uncommitted changes stops and asks you to commit first (`local_git_service.dart:1242`). |
| 3-16#40 | git.md | yes | updated :42 (the "2 files not saved" tile, click to save), :45 (**Save & Commit All** / **Save & Commit Staged** saves first), :75 (**Sync** saves your edits first). The Switch row (:97) already said Nowa saves first. `git_details.dart:679-693`, `nowa_ui/git/git_changes.dart:107-133`, `git_manager.dart:681-687`. |
| 3-17#7 | git.md, vs-code.md | yes | git.md:91: a switch, pull or merge that changes more than 50 Dart files or Nowa's project settings reloads the project once ("Switched to booking-screen, reloading project"). vs-code.md:55 rewritten: the old "more than 10 files" rule is gone; >50 Dart files or `.nowa/settings.json` reload with "Files changed outside Nowa, reloading project", not with unsaved edits; a changed `pubspec.yaml`/`pubspec.lock` loads added, removed or changed packages without a reload. `core/file_system/bulk_change.dart:5-21`, `local_file_service.dart:264-268,317-319`, `git_manager.dart:862-874`, `package_service.dart:451-458`. |
| 3-18#5 | git.md | yes | added :69: the **Update for Flutter 3.50.1** leaves its changes for review after committing yours; **Discard all changes** under **Changes** undoes it (`core/migrations/material_ui_update.dart:46-47,124-151`). Links to `packages.md` (no anchor: G09's section doesn't exist yet). |
| 3-18#9 | git.md | yes | added a tip at :56-58: in **Agent** mode Nowa AI uses Git (example prompts); discarding, deleting branches and push/pull stay in the Git panel. `ai/tools/git_tool.dart:10-93`, `ai/agent/agent.dart:145-172` (Agent mode tools only). Second admonition on the page (with the discard warning). |
| 3-14-0#80 | github.md | yes | updated :58 (local projects accept SSH addresses in **Add Existing Repository**, `git_remote_details.dart:236`), :125 (**Access Token** tab), :126 (agent, then keys you added, then default keys via `HOME` or `USERPROFILE`; add a key, passphrase too, on the **SSH Key** tab: **Username** (usually `git`), **Public Key Path**, **Private Key Path**, **Passphrase**, **Add Credentials**). Removed the "only `http://` and `https://`, set SSH up outside Nowa" bullet. `core/settings/git_settings.dart:433-534`, `local_git_service.dart:357-395`. |
| 3-14-0#82 | github.md | yes | fix table :132: "Connect GitHub to pick a repository", click **Connect GitHub** right there (`lib/dashboard/create_new_project/github_clone_host.dart:90-95`). Also import.md:51. |
| 3-16#10 | github.md, local-projects.md, vs-code.md | yes | github.md:18 and vs-code.md:40 (account menu → **Account settings**, **Editor settings**), github.md:29 and :78 (account menu → **Project settings**, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd>), local-projects.md:65 (same, then **Project Sync**). `nowa_ui/side_bar/side_bar.dart:433-496`, `lib/setup_general_actions.dart:33`. |
| 3-16#27 | github.md | yes | updated step 4 (:21, "Personal · 3 repositories"), added :25 (**Add account**, a row per account, "Organization · 12 repositories", new repositories go to your personal account), :27 (**Manage** next to the account). `nowa_ui/github/github_accounts.dart:44-115`, `core/settings/github_accounts_mapper.dart:14-27`. Screenshot kept, listed below. |
| 3-16#47 | github.md, vs-code.md, import.md, local-projects.md | yes | **Editor settings** (github.md:18, vs-code.md:41), **Local setup** (vs-code.md:41, import.md:59,68, local-projects.md:31). `nowa_ui/settings/account_settings.dart:41-42,92-97`. |
| 3-14-0#70 | import.md | yes | the "Exception: " quote is gone with the rewrite of :42 (row 85). |
| 3-14-0#84 | import.md | yes | updated :83: opens `first.board`, otherwise the first board by name; creates an empty `first` only when there's none (`core/file_system/initial_board.dart:4-22`). |
| 3-14-0#85 | import.md | yes | updated :42: "No pubspec.yaml here — Nowa can only import a Flutter project folder." (`nowa_ui/project_creation/import_project_dialog.dart:80`). |
| 3-14-1#7 | import.md | yes | added bullet :79 to `#work-with-a-monorepo`: "Edit a file outside shop_app?", **Allow** (that file, until you close the project), **Cancel**. `nowa_ui/edit_approval/edit_approval_dialog.dart:46-76`. |
| 3-14-1#10 | import.md | yes | one clause in :89: in a workspace package Nowa adds `nowa_runtime` to that package's `pubspec.yaml` so it builds (`core/settings/pubspec_manager.dart:329-347`). Fonts part → For G11. |
| 3-16#46 | import.md | yes | updated :31: Nowa reads a typed or pasted path as soon as you stop typing (`lib/dashboard/create_new_project/import_project_host.dart:121-140`). The "listed under its package's name" part left out (small). |
| 3-17#6 | import.md, vs-code.md | yes | import.md:89 and vs-code.md:64 rewritten: only the code you change is rewritten; comments, blank lines, formatting, import order stay; first visual change to your class adds `@NowaGenerated` and the `nowa_runtime` import. Dropped "turns relative imports into `package:` imports, reorders constructor parameters, writes `16` as `16.0`". `core/interpreter/source_printer.dart:5-37`. |
| 3-14-0#81 | local-projects.md | yes | rewrote `#remove-from-list-or-delete` (:92-102): Delete erases the folder only for a project created in Nowa (dialog names the folder, **Delete Project and Files**); imported, opened or cloned projects get **Remove "name" from Nowa?** / "The files stay on disk." / **Remove**. New warning: read the confirmation. Old "one exception…" paragraph removed. :43 says "for a project you created in Nowa". `lib/dashboard/dashboard_page.dart:309-349`, `core/models/project.dart:197`, `local_project_service.dart:84-102`, `start_project_provider.dart:32,91`, `launch_options.dart:58`. |
| 3-17#25 | local-projects.md | yes | :15: the Nowa version in the status bar turns amber when Flutter is missing or older; click it, then **Local setup** (`nowa_ui/status_bar/status_bar.dart:113-185`, `lib/status_bar.dart:165-172`). |
| 3-18#8 | local-projects.md | yes | :15: Flutter 3.50.1 or newer (`core/toolchain/toolchain.dart:4`, `environment_doctor.dart:37-47`). |
| 3-14-1#74 | vs-code.md | yes | updated :72: running from Nowa, saving in Nowa or in VS Code hot reloads the app; a `pubspec.yaml` change can't hot reload, so Nowa asks you to stop and run again (`core/plugin.dart:65-69,233-257`, `runner/local_build_manager.dart:92-96`). |

Rows: 27 plan rows (32 page-row pairs), all done. Plus 3-17#2 and 3-17#3 verified as done by PR #31.

## Found while reading

- git.md:93: the current branch has a check mark, not a star (`nowa_ui/components/nmenu.dart:923`).
- github.md:137: the GitHub wait now ends with "Authorization timed out. Please try again."
  (`core/settings/oauth_settings/auth_dialog.dart:49-53`); the fix-table row quotes it.
- import.md:87: "Nowa no longer raises the `version` in `.nowa/settings.json`…" was no longer true: 3.18.0 raises it to
  `3.18.0` when you open an older project (`core/version.dart:33-35`, `core/plugin.dart:181-185`). Now: Nowa changes
  it only when a release changes the tools your app builds with, so most updates don't touch the file.
- local-projects.md:5, github.md:4: keywords added (Download to local; Add account, several GitHub accounts, GitHub
  organization, SSH key, passphrase).
- vs-code.md: the old table row about "Save a file in VS Code" is still right. The hot reload from VS Code saves is
  in the Run paragraph (:72).

## Screenshots to retake

| Page | Image | What's different in 3.18.0 |
|---|---|---|
| code/git.md | `/img/docs/code/code-git-1.png` | The left rail is the 3.13 one. 3.18 has Assistant, Library, Themes, Search, Git, Data, with help and the account avatar at the bottom. The panel itself still matches. Could show the "N files not saved" tile and **Save & Commit All**. |
| code/git.md | `/img/docs/code/code-git-2.png` | Branch menu: a check mark (not a star) on the current branch, **New branch** (not **New Branch**), **Local** / **Remote** groups and branch ages. Old rail. The alt text names the star and **New Branch**: update it with the new shot. |
| code/github.md | `/img/docs/code/code-github-1.png` | GitHub Integration shows "1 repositories connected"; 3.18 shows the account row ("Personal · 1 repository", **Manage**) and an **Add account** button. The settings nav uses 3.13 labels (**Account Settings**, **Account Details**, **Editor Settings**, **Local Setup**); 3.18 has **Account settings**, **Account details**, **Billing**, **Usage**, **Editor settings**, **Local setup**, **Git**. Update the alt text with it. |
| code/vs-code.md | `/img/docs/code/code-vs-code-1.png` | The Nowa half shows the 3.13 top bar (bell, gear), the old rail, `v3.13.0-79` in the status bar, and `package:flutter/material.dart` imports. The **Open in VS Code** icon is still where the text says. |

## For other groups

- **G09** (`code/packages.md`): git.md:69 links `[Update for Flutter 3.50.1](packages.md)` with no anchor. Once
  your section exists, point it at its anchor (for example `packages.md#update-for-flutter-3501`, or the `{#id}` you
  give it).
- **G13** (`account/projects.md:104-107`, row 3-14-0#81): match local-projects.md#remove-from-list-or-delete. Delete
  erases the folder only for a local project created in Nowa; the dialog then names the folder ("This also deletes
  <path> from your disk. This action cannot be reversed.") with **Delete Project and Files**; for an imported,
  opened or cloned one it asks **Remove "name" from Nowa?**, "The files stay on disk.", **Remove**.
- **G15** (`troubleshooting/index.md:124-128`, row 3-14-0#82): same wording as github.md:132: **Clone from GitHub**
  says "Connect GitHub to pick a repository", with **Connect GitHub** right there.
- **G01** (`get-started/desktop-app.md`): these pages now say **Editor settings** and **Local setup** (3-16#47).

## For G11

- Fonts added to a workspace package are declared relative to that package (`assets/fonts/X.ttf`), fonts older
  versions declared from the workspace root move into the package, and the package's font is used as
  `TextStyle(fontFamily: 'Nunito', package: 'my_ui')`. When a saved file of a workspace package imports
  `nowa_runtime` and the package doesn't depend on it, Nowa adds it and logs "Added nowa_runtime to the dependencies
  of <package>" (`core/settings/pubspec_manager.dart:329-347`; register 3-14-1#10).
- Opening a project raises `.nowa/settings.json` `version` to `projectFilesVersion` (`3.18.0` in 3.18.0), and only a
  release with a migration raises that constant; the server picks the build toolchain from it
  (`core/version.dart:33-35`, `core/plugin.dart:181-185`).

## Open questions

- **Cloud pulls and uncommitted changes**: the guard that stops a pull from overwriting uncommitted changes is in
  the local Git service only; cloud pulls run on the server and can't be checked here. git.md:87 says "In a local
  project".
- **"New repositories you create from Nowa go to your personal account"** (github.md:25) comes from the changelog;
  the client only shows the `/github/status` account's login as the name prefix. Server side, not verifiable here.
- **Create Git Repository... in a cloud project**: git.md:36 says the new repository starts empty. That's true
  locally (`local_git_service.dart:55-58`); Nowa AI's `git init` says "Initialized a repository with a first commit
  of the project" (`ai/tools/cli/cli_git.dart:40-43`), which may mean the server commits in cloud projects. Left
  as is.
