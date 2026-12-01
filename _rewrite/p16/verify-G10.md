# Phase 16 verify: G10 (Code: Git, GitHub, import, VS Code, local projects)

Pages: `docs/code/git.md`, `docs/code/github.md`, `docs/code/import.md`, `docs/code/local-projects.md`,
`docs/code/vs-code.md`. Diffed against `origin/main`; every changed line checked in `/home/user/nowa-3180`
(3.18.0, `e649485ea`). Code refs below are relative to that checkout.

## What I checked

- **All 27 plan rows** in `write-G10.md` are done on the right pages; each changed line was re-checked in code. Rows
  3-17#2 and 3-17#3 (done by PR #31) re-checked too.
- **Save & Commit**: `lib/project/panels/git_panel/git_details.dart:679-683` ("Save & Commit Staged/All" whenever a
  file is dirty), `git_commands.dart:37-44` (`saveEdits()` before commit or sync), the "N files not saved" row
  above the list with **Save** on hover (`nowa_ui/git/git_changes.dart:79-87,107-133`). Correct.
- **Branch menu**: `nowa_ui/git/git_panel_header.dart:34-41,73-77,127-131`: **Search branches**, **Local** /
  **Remote** groups (labelled only when there are remote-only branches), **New branch** footer, **Fetch** and
  **Git settings** on hover of the branch row; recency sort and `2d`-style ages `git_details.dart:300-335`; check
  mark for the current branch `nowa_ui/components/nmenu.dart:921-923`; new-branch dialog **Branch Name** /
  **Create Branch** `git_details.dart:849-860`. Status bar `*` and sync icon `nowa_ui/git/git_branch_status.dart:30-44`.
- **50-file reload rule**: `core/file_system/bulk_change.dart:5-17` (more than 50 Dart files, or
  `.nowa/settings.json`); Git operations `git_nowa/git_manager.dart:862-874` (message `"<summary>, reloading project"`,
  summary `Switched to <branch>` `:1104`, `Merged <branch>`, `Synced N commits`; skipped with unsaved edits);
  outside changes `core/services/local_file_service.dart:264-268` ("Files changed outside Nowa, reloading project");
  pubspec/lock applied in place `:317-319`, `core/interpreter/packages/package_service.dart:452-505`. Message shown
  as a snackbar `core/providers/project_provider.dart:156-167`. git.md and vs-code.md are correct.
- **Several GitHub accounts**: `nowa_ui/github/github_accounts.dart:52-80,88-115` (**Connect GitHub**, a row per
  account, **Manage**, **Add account**), `core/settings/github_accounts_mapper.dart:14-27` ("Personal · " /
  "Organization · " + "N repository/repositories"), add-account flow `core/settings/github_integration_settings.dart:34,59`
  → `git_nowa/github_oauth/github_oauth_service.dart:21-22`.
- **"New repositories go to your personal account"**: the client has no owner choice; **Create GitHub Repository**
  prefixes the name with `gitHubUsername` from `/github/status` (`lib/project/panels/git_panel/git_remote_details.dart:66,361`)
  and posts only name + private (`github_oauth_service.dart:77-78`). Where the repository lands is decided on the
  server, which I can't see. github.md:39 already says the name comes "after your GitHub account name", which the UI
  shows, so I cut the changelog sentence (see below).
- **Delete vs remove** (local-projects.md): `lib/dashboard/dashboard_page.dart:309-349`: `keepsFilesOnRemove`
  (`core/models/project.dart:197`, imported or inside a bigger Git repo) → **Remove "name" from Nowa?** / "The files
  stay on disk." / **Remove**; otherwise "This also deletes <path> from your disk. This action cannot be reversed." /
  **Delete Project and Files**. `imported: true` is set by `LocalProjectService.addProject`
  (`core/services/local_project_service.dart:84-102`), used by local import and local clone
  (`lib/dashboard/create_new_project/start_project_provider.dart:32,91`) and by the `NOWA_PROJECT` launch option
  (`lib/launch_options.dart:58`). **Remove from list** has no confirmation (`dashboard_page.dart:206`). Correct.
- **Flutter 3.50.1 for local projects**: `core/toolchain/toolchain.dart:4`; Local setup flags an older Flutter
  (`core/environment/environment_doctor.dart:37-47`); the status bar version turns amber with "Older than Nowa's
  3.50.1; local runs may fail" or "Flutter not found" and a **Local setup** button (`lib/status_bar.dart:163-172`,
  `nowa_ui/status_bar/status_bar.dart:113-180`). Older Flutter isn't blocked, only warned about; "version 3.50.1 or
  newer" as the requirement is fair.
- **Update for Flutter 3.50.1**: card title `core/migrations/material_ui_update.dart:384-386`; commits pending
  changes as "Before the Flutter 3.50.1 update" and leaves the update uncommitted `:46-47,124-151`.
- **Nowa AI and Git**: `ai/tools/git_tool.dart:10-93` (refuses restore/reset/checkout -- file, branch -d/-D),
  `ai/tools/cli/cli_git.dart:8,205-207` (push/pull/fetch refused), Agent mode only `ai/agent/agent.dart:145-172`.
- **Revert / Undo**: local revert commits itself `git_nowa/local/local_git_service.dart:914-926`; both refuse with
  "Commit or discard your changes first" `git_manager.dart:1055-1075`, `git_service.dart:125-127`,
  `git_commit_actions.dart:37,91`; conflicts open **Resolve Conflicts** `:40-47`.
- **Identity**: `FixIdentityIssuePopup` with "You need to set your identity first" and the identity form
  (`git_details.dart:1169-1192`), raised for local (`local_git_service.dart:23`) and cloud (`git_manager.dart:704-706`).
- **Local pull guard**: `local_git_service.dart:1232-1242`.
- **GitHub page**: settings path `nowa_ui/side_bar/side_bar.dart:433-496`, `nowa_ui/settings/account_settings.dart:41-42,120-127`,
  <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd> `lib/setup_general_actions.dart:33`; SSH in **Add Existing
  Repository** for local projects `git_remote_details.dart:236`; **Access Token** / **SSH Key** tabs, fields and
  hint "usually git" `core/settings/git_settings.dart:395-534`; key order agent → added keys → default keys
  `local_git_service.dart:356-395`; "Connect GitHub to pick a repository" `lib/dashboard/create_new_project/github_clone_host.dart:90-95`;
  "Authorization timed out. Please try again." `core/settings/oauth_settings/auth_dialog.dart:49-53`.
- **Import page**: pubspec message `nowa_ui/project_creation/import_project_dialog.dart:77-81`; typed path read after a
  400 ms pause `lib/dashboard/create_new_project/import_project_host.dart:121-140`; edit approval
  `nowa_ui/edit_approval/edit_approval_dialog.dart:46-76`, `ai/tools/write_guard.dart` (also used by the MCP board
  tools, so it covers connected agents); first board `core/file_system/initial_board.dart:4-22`; version raise
  `core/plugin.dart:181-185`, `core/version.dart:33-35`; minimal rewrite `core/interpreter/source_printer.dart:5-37`;
  `nowa_runtime` added to a package's pubspec `core/settings/pubspec_manager.dart:329-347`.
- **VS Code page**: hot reload on outside saves and "pubspec.yaml changed: stop and run again"
  `core/plugin.dart:65-69,233-257`, `core/runner/local_build_manager.dart:92-96`; Git panel refresh on focus
  `git_manager.dart:214,251-263`; **Save options** / **Auto save** / **Save every** / **Keep mine** / **Reload** labels.
- **Read top to bottom**: grepped ~70 other labels on the five pages in 3.18.0 (Git panel, history, conflicts,
  remotes, import/clone dialogs, Project Sync, Project not found, Local setup fields, "Cloud build is not available
  on local projects" / **Sync to cloud** from `core/settings/project_sync_settings.dart:493-495`). All present.
  `gone-labels.tsv` rows for these pages are fixed (General Settings ×2, old pubspec quote) or false positives
  (Hybrid approach).
- **Constraints**: edits are in place, no "now/new"/version history wording, no duplicate sections, headings and
  anchors unchanged, voice matches. Word counts against `origin/main` after my fixes: git 2519 → 2669 (+150, was
  +216), github 2299 → 2387 (+88, was +106), import 1657 → 1727 (+70), local-projects 1681 → 1715 (+34), vs-code 1275
  → 1367 (+92). The remaining growth is plan rows with no old text to replace (Save & Commit, branch menu, reload
  rule, several accounts, SSH keys, monorepo edit approval).
- **Checks**: `python3 -I _rewrite/tools/site-checks.py`: 0 problems. `node scripts/check-videos.mjs`: passes (the
  five pages have no videos). `audience-check.py` on the five pages: 0. Link `packages.md#flutter-update` resolves
  (G09's section exists).

## Changes I made

### code/git.md (10)

- `~` :42, :45: cut the separate sentence about the "2 files not saved" tile and folded it into step 2 ("With unsaved
  edits ("2 files not saved" above the list), it reads **Save & Commit All** or **Save & Commit Staged** and saves
  them first"); dropped "so nothing is left out". Same facts, fewer words (`git_changes.dart:79-87`,
  `git_details.dart:679-683`).
- `~` :57 tip: kept two example prompts instead of three, tightened the last sentence (`git_tool.dart:10-14`).
- `−` :62 (old line) "To open the file itself, hover it and click **Open file**.": a hover button with its own tooltip; not
  needed to use the panel.
- `~` :69 Flutter update: one sentence, link now points at `packages.md#flutter-update` (G09's section exists), the
  how-to-discard repeat cut (the Discard bullet just above says it) (`material_ui_update.dart:124-151`).
- `~` :75 Sync bullet back to "**Sync** pulls first, then pushes": the panel only shows **Sync** when nothing is
  unsaved (any dirty file turns the button into **Save & Commit**, `git_details.dart:679-692`), so "saves your edits"
  told the reader nothing.
- `~` :79 status bar sync: one shorter sentence, no longer two "Once…" sentences in a row
  (`git_branch_status.dart:41-44`).
- `~` :85 **Fetch**: dropped "at the top of the panel".
- `~` :87 local pull guard: "stops instead and asks you to commit them first" → "stops and asks you to commit first".
- `~` :91 reload rule: one clearer sentence, dropped "once" (`git_manager.dart:869-873`).
- `−` :111 "(after **Bring my changes**, your own changes)": "**Local** is your version" already says it.

### code/github.md (2)

- `−` :25 "New repositories you create from Nowa go to your personal account.": only the changelog states it; the
  client has no owner choice and shows your GitHub username before the name (`git_remote_details.dart:66,361`), and
  :39 already says the name comes "after your GitHub account name". Where the server creates it can't be checked here.
- `−` :126 "(found through `HOME`, or `USERPROFILE` on Windows)": an environment-variable detail a user doesn't need;
  "the `.ssh` folder of your home folder" covers both (`local_git_service.dart:383-395`).

### code/import.md (1)

- `~` :87 "only when a release changes the tools your app builds with" → "only for a release that has to update your
  project": the code raises `projectFilesVersion` "only with a migration" (`core/version.dart:33-35`), which is
  broader than a toolchain change.

### code/local-projects.md (1)

- `~` :96 "One you imported, opened or cloned" → "One you imported or cloned": "opened" is the `NOWA_PROJECT` launch
  option (`lib/launch_options.dart:48-58`), not something a user does in the app.

### code/vs-code.md (0)

No changes. All edited lines are correct.

## Couldn't confirm

- Where **Create GitHub Repository** creates the repository when you have several accounts (server side). Cut from
  github.md as above; :39 describes what the dialog shows.
- Cloud pulls and uncommitted changes: the overwrite guard is in the local Git service only, so git.md keeps "In a
  local project". The server may guard cloud pulls too.
- Cloud **Revert commit** making its own commit: the confirmation says so for both kinds ("This will create a new
  commit…", `git_commit_actions.dart:24-28`), but the cloud side runs on the server.
- That an agent connected through MCP goes through the same "Edit a file outside…?" prompt: `guardWrite` is called
  from `ai/mcp/mcp_board_tools.dart` and the shared edit/write tools, so it looks right, but I didn't trace every MCP
  write path.

## Open questions

- git.md:93 says the menu lists branches under **Local** and **Remote**. The labels only appear when there are
  remote-only branches (`git_panel_header.dart:36-37`); otherwise it's one unlabelled list. Left as is: the sentence
  reads naturally and **Remote** is only relevant when it shows.
- Screenshots to retake are as the writer listed (`code-git-1.png`, `code-git-2.png`, `code-github-1.png`,
  `code-vs-code-1.png`); their alt text describes the old images, so it should change with the new shots.
- Writer's notes for G09 (packages.md anchor) are resolved: git.md links `packages.md#flutter-update`. Notes for G13
  and G15 still apply; if G13 copies the Delete wording, use "imported or cloned" rather than "imported, opened or
  cloned".

## Fixes per page

git.md 10, github.md 2, import.md 1, local-projects.md 1, vs-code.md 0.
