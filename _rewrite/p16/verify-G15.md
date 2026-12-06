# Phase 16 verify log: G15 Troubleshooting

Pages: `docs/troubleshooting/index.md`, `docs/troubleshooting/known-issues.md`. Read `P16-VERIFY.md`, `P16-BRIEF.md`,
`P16-WRITE.md`, the G15 row in `p16/PLAN.md`, the register rows it names and `p16/write-G15.md`. Diffed against
`origin/main`. Code refs are in `/home/user/nowa-3180` unless a commit is named (those are in `/home/user/nowa`, and each
one was checked to be an ancestor of `e649485ea` and not of `3cb32031c`).

## What I checked

### Removed known issues: is each bug really fixed in 3.18.0?

I read the fix in the code, not the changelog. All eleven removals hold.

| Removed anchor | Fixed in 3.18.0? | Evidence |
|---|---|---|
| `#code-download-spinner` | yes | `lib/project/download_code_button.dart:110-136`: `_downloading` is reset in `finally`. 3.13 returned early on the web before resetting it (`nowa-3130`, same file `:110-125`). |
| `#pending-custom-domain` | yes | `custom_domain_section.dart:87` shows the trash icon (**Remove custom domain**) when `hasCustomDomain`, which is `_domainStatus != null \|\| customDomain != null`, so true while pending (`web_environment_manager.dart:68-70`). 3.13 used `isCustomDomainSet` (DNS done). |
| `#variables-list-rename` | yes | `nrename_field.dart:46-47` focuses through `FieldFocus`; `SetToolAction.isEnabled` is `primaryFocus is! FieldFocus` (`packages/designer/lib/src/actions/tool_actions.dart:15-17`), so V/R/T/F type. The Variables list renames with `NRenameField` (`variable_widgets.dart:187`). 3.13: plain `FocusNode`. |
| `#shift-drag` | yes | `move_tool.dart:130-132` looks the host up at the Shift-locked position (`_findHost(mapped)`, `:308-312`). Fix `591f2b0ef` (P136). |
| `#slash-in-details` | yes | `FocusAiChatAction.isEnabled` gives `/` to a focused text field (`designer_actions.dart:264-271`; binding `designer_setup.dart:77`). Fix `f4c2557ad` (P128). |
| `#detach` | yes | Detach uses `detachedTree` (`common_design.dart:189`), which replaces param references with the usage's arguments or the param defaults (`:286-320`). Fix `7d2f8789a` (P135). |
| `#new-ux-double-click` | yes (feature gone) | No experimental flags or New UX setting anywhere in `lib/` or `packages/` (only a doc comment, `top_bar_contract.dart:92`). |
| `#drag-across-app-bar` | yes | `MoveHandler` keeps the start W/H and restores it when a move makes a new position wrapper (`move_action_handler.dart:12-22,85-100`). Matches the P137 repro (widgets in a Positioned / on the board). Fix `bbe1d4d4d`. |
| `#stripe-cancel-subscription` | yes | The generated function has valid JS: `.order('created_at', { ascending: false })` (`stripe_edge_functions.dart:659`); 3.13 had `ascending: false` without braces, a syntax error. |
| `#playground-ai-toolbar` | yes | `hasPaidPlan` reads the grant only once billing `isInitialized` (`packages/ai/lib/src/agent/agent.dart:20-25`); the other reads in the chat are guarded the same way (`ai_chat_panel.dart:241`) or only run after sign-in. Fix `0de89b71d` (P50). |
| `#redirect-logic-plus` | yes | **Add Redirect Logic** calls `setState` when it adds the function (`router_block_view.dart:410-412,528-530`). Fix `9599fc70e` (P150). |

### Quoted messages: word for word against 3.18.0

Every quoted UI string on both pages was grepped in `lib/` and `packages/`. All match, including the changed ones:
"Flutter SDK path is not set. Please configure it in the settings." (`flutter_tool.dart:76`, the "Exception: " prefix
stripped by `userMessage`, `utils.dart:110-114`); "Your app needs more memory" (`nowa_run_error_actions.dart:158`);
`'<package>' is installed but failed to load, so nothing it defines is available: <reason>` (`package_service.dart:815`);
`<name> moved out of nowa_runtime. Update the project for Flutter 3.50.1 to use it.` (`block_problems.dart:311`,
`Toolchain.flutter = '3.50.1'`); "Unable to load project:" (`lib/project/project_page.dart:435`) under the title
**Project not loaded** (`project_opening.dart:77`); "Older than Nowa's 3.50.1; local runs may fail"
(`lib/status_bar.dart:171`); "No devices connected. Plug in a device or start an emulator." / "…set up an emulator."
(`run_target_menu.dart:99-100`); "Download the desktop app" and "Flutter isn't set up" (`:81,:90`); "Connect GitHub to
pick a repository" (`github_clone_host.dart:92`); "Failed to start Figma OAuth flow: …" (`figma_oauth_service.dart:17`,
prefix stripped by `showSnackbarError`); the two Windows Firestore texts (`queries_builder.dart:130,144`); "In board
preview is not 100% accurate, run the app to see the real output" (`play_mode.dart:553`, the warning icon in the Play
controls); "Run to preview" / "Run on a simulator/emulator or mobile device to preview" (`integration_preview_view.dart:46,69`;
Play and Instant play run in `RunMode.simulate`, so they get the second one). Messages from outside the repo ("Access to
schema is forbidden", "Unsupported operation: Unsupported invalid type InvalidType", "initState() returned a Future") are
quoted as before.

Labels checked as well: **Show packages** (tooltip, `library_panel.dart:819`), **Load from source** / **Change version**
(`library_host.dart:225-247`), **Fix** on a failed package (`package_service.dart:816`, retry `:695-711`), **Upgrade** /
**Retry** / **Report issue** on the memory error (`nowa_run_error_actions.dart:120-150`), **Update** on the Flutter card
(`material_ui_update.dart:461`), **Connect GitHub** (`github_accounts.dart:57`), **Manage your connected repositories**,
**Back to dashboard**, the round **?** on the dashboard (`dashboard.dart:44-50`) and **?** (tooltip **Help**) → **Support**
in the side bar (`side_bar.dart:300-330`), **Report an issue** / **Chat with support** (`support_dialog.dart:491,502`),
**Local setup** (`account_settings.dart:125`; `run_button.dart:642`), **Open on mobile** (`stage_run_mapper.dart:17`),
**Sync to cloud** (`project_sync_settings.dart:495`), **Use API keys**, **More** (⋯) → **Change API keys**
(`supabase_panel.dart:95,224,238`), **Connect** / **Select** (`sb_oauth_setup.dart:69`, `project_selection_dialog.dart:198`),
**Test** in the query editor (`query_test_section.dart:52`), the **Firebase** settings page (`firebase_settings.dart:15`),
**Save now** (`status_bar.dart:484`), the update dialog buttons (`update_overlay.dart`, `update_overlay_web.dart:27`).

### Plan rows

All 22 G15 rows are done (8 on index.md, 14 on known-issues.md), as the writer's log says. Nothing missing. The writer's
"found while reading" items (Project not loaded, the side bar **?**, the Flutter 3.50.1 messages, the older-Flutter warning)
are correct in substance; two needed fixes (below).

### Growth of index.md

The body (front matter excluded) grew 1942 → 2217 words with the writer's edits. I went through every addition and kept
what a user meets in 3.18.0: the memory error (free-plan previews), the package-load **Fix** and the **Change version**
route (the Settings → Packages page is gone), **Load from source** for package placeholders, the Flutter 3.50.1 problem
(every project made before 3.18 that uses the video player or Markdown), the older-Flutter warning (every local user with
Flutter older than 3.50.1), "Flutter isn't set up" in the **Run on** menu, the **Project not loaded** title, the GitHub
connect prompt and the new **?** location. I cut what users don't need to read here (list below). Result: body 1942 → 2178
(+236), whole file 2064 → 2317. known-issues.md: 2386 → 1447 (whole file).

### Constraints, links, tools

- Updated in place; no "now/new/improved", no version notes, no duplicate sections. "Older Nowa" / "Flutter 3.50.1" name the
  card and the problem, not a release.
- Anchors: every anchor linked from `docs/` (including `docs/new/`), `whats-new/`, `src/`, `static/`, `redirects.js`,
  `sidebars.js`, `_rewrite/research/app-links.txt` and the 3.18.0 app exists: `#firebase-on-windows` (redirect
  `redirects.js:38`, app `queries_builder.dart:151`), `#api-requests-blocked-in-the-browser`, `#figma-connect`,
  `#firebase-reload-after-connect`, `#invalid-type-in-status-bar`, `#update-prompts`, `#this-screen-failed-to-render`, plus
  the in-page ones. `#unable-to-load-project` and `#instant-play-is-close-not-exact` are kept explicitly. None of the 11
  removed anchors is linked from anywhere any more (the three links the writer listed are already gone from G03/G14 pages).
- `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, OK.
  `audience-check.py docs/troubleshooting`: 5 hits on index.md, all `pubspec` mentions that origin/main already had
  (lines 58, 59, 95); the writer's new `lib/` hit is gone. known-issues.md: 0.
- Neither page has images or videos.

## Changes I made

### docs/troubleshooting/index.md (8)

- `~` :29 memory bullet tightened ("ran out of memory, but your app is fine"; "Otherwise click **Retry**…"), which also
  covers apps without purchase UI, where a free plan gets **Retry** + **Report issue** (`nowa_run_error_actions.dart:122`).
- `−` :50 "A plugin (a package that talks to the phone) can't load this way and keeps its placeholders." A plugin that's
  tried fails with its reason in the tooltip ("it is a plugin…", `package_source.dart:420`), and `code/packages.md` covers it.
- `~` :50 link `../code/packages.md#how-nowa-loads-your-packages` → `#choose-how-the-board-shows-a-package`, the section
  that explains **Load from source** (G09's new heading; the old section doesn't mention it).
- `~` :59 dev-dependency message back to the origin/main quote (`… so Nowa does not load it. ...`). The second sentence,
  "Move it to dependencies to use it in lib/.", repeats the advice right after it and added a `lib/` developer detail.
- `−` :61 `<package> <version> needs the Flutter 3.50.1 update`: a red message seen only after putting the update card off
  and still adding one of six packages (`package_service.dart:416-421`, `material_ui_update.dart:32-44`); it says what to
  do, and `code/packages.md#flutter-update` covers it. Bullet now: the Problems message → **Fix** opens the card → **Update**.
- `−` :61 "You can undo the update from the **Git** panel." replaced by a link to
  [Update for Flutter 3.50.1](../code/packages.md#flutter-update), which explains undo.
- `~` :114 older Flutter: the status bar shows only Nowa's version in amber with a warning icon; "Older than Nowa's 3.50.1;
  local runs may fail" and **Local setup** are in the popup that opens when you click it (`status_bar.dart:114-190`,
  `lib/status_bar.dart:164-173`). Text said the status bar "warns" it directly.
- `−` :131 "The list loads once you're connected." (redundant). `~` :167 Still stuck: "Click **?** at the bottom of the left
  side bar, then **Support**, and choose **Report an issue** or **Chat with support**." (dropped the dashboard aside and
  "(with a project open)": that **?** is only in a project; **Get help** covers the dashboard).

### docs/troubleshooting/known-issues.md (1)

- `~` :26 "You can also try a query out another way:" → "You can also test a query outside the Windows app:" (the
  paragraph above already ends with "another way", and the bullets are the console and the web/macOS app).

## What I couldn't confirm

- **`#figma-connect` (server side).** The client half is fixed and the quote is exact. Whether `/auth/figma/connect` still
  fails can't be read from this repo: `nowa_server#223` was closed without merging (`docs/platform_issues/README.md`, P117).
  If the server returns a URL to Figma's "app doesn't exist" page instead of a 500, a window does open and the dialog ends
  with "Authorization timed out. Please try again." (`auth_dialog.dart:49-52`). The entry hedges with "such as". Needs a
  live test.
- **`#invalid-type-in-status-bar`**: produced outside the repo (P151); kept as is.
- **`#supabase-tables-use-keys`**: the client still fetches tables with the anon key (`supabase_manager.dart:126-139`);
  whether Supabase enforces the April 2026 change can't be checked from the code.

## Open questions / for other groups

1. **G09** (`code/packages.md`): index.md:50 links `#choose-how-the-board-shows-a-package` and index.md:61 links
   `#flutter-update`. Keep both headings, or add the old ids explicitly if you rename them. (index.md no longer links
   `#how-nowa-loads-your-packages`.)
2. Figma: a live **Connect** test decides whether `#figma-connect` and its two pointers (`ai/connectors.md:64`,
   `account/account-settings.md:64`) stay.
