# Phase 16 writer log: G15 Troubleshooting

Pages: `docs/troubleshooting/index.md`, `docs/troubleshooting/known-issues.md`. Every label and message below was checked
in `/home/user/nowa-3180` (paths relative to it). Each known issue the register calls fixed was also compared with
`/home/user/nowa-3130` or with the fix commit in `/home/user/nowa`.

Note: a `WIP: phase 16 page updates in progress` commit (`a68cfa6`) was made by someone else while I worked, and it
includes part of my edits. Diffs and counts below are against `2e15707` (the plan commit).

## Plan rows

### troubleshooting/index.md

| Row | Done | How | Where |
|---|---|---|---|
| 3-14-0#70 ("Exception: " prefix gone) | yes | updated: quote is now "Flutter SDK path is not set. Please configure it in the settings." (`packages/core/lib/flutter_tool.dart:76`; the prefix is stripped by `userMessage`, `packages/core/lib/src/utils.dart:110-114`, and in the Run preview by `packages/nowa_run/lib/src/nowa_run_manager.dart:478`) | index.md:112 |
| 3-14-0#82 (Clone from GitHub not connected) | yes | updated: the dialog says "Connect GitHub to pick a repository" and offers **Connect GitHub** in place (`lib/dashboard/create_new_project/github_clone_host.dart:90-95`, `packages/nowa_ui/lib/src/github/github_accounts.dart:57`). **Manage your connected repositories** kept (`packages/nowa_ui/lib/src/project_creation/repository_picker.dart:108`). **Time to level up** for plans without GitHub still holds (`lib/dashboard/dashboard_page.dart:368-370`) | index.md:129-134 |
| 3-14-1-to-3-15-0#75 (Run on menu) | yes | updated: "start an emulator below." → "start an emulator." (`packages/nowa_ui/lib/src/run/run_target_menu.dart:99-100`); web app row placed under **Devices**; added "Flutter isn't set up" → opens **Local setup** (`:89`, `lib/project/run/run_button.dart:642`); **Open on Mobile** → **Open on mobile** (`lib/project/run/stage_run_mapper.dart:17`) | index.md:118-119 |
| 3-16#49 (Flutter found on PATH) | yes | updated: the message appears only when Nowa finds Flutter neither in **Local setup** nor installed on the computer (`packages/core/lib/flutter_tool.dart:21-34`); path to the page per decision 3 (account menu → **Account settings** → **Local setup**, label `packages/nowa_ui/lib/src/settings/account_settings.dart:125`) | index.md:112 |
| 3-17#8 (failed package: Fix reloads it) | yes | updated: full message `'<package>' is installed but failed to load, so nothing it defines is available: <reason>` + "click **Fix** to load it again" (`packages/core/lib/src/interpreter/packages/package_service.dart:812-818`, retry `:695-711`) | index.md:60 |
| 3-17#29 (out of memory) | yes | added one bullet: "Your app needs more memory", free plan **Upgrade** / **Retry**, paid **Retry** / **Report issue** (`packages/nowa_run/lib/src/ui/nowa_run_error_actions.dart:51-59,120-160`). No memory amounts (style guide rule 9) | index.md:29 |
| 3-18#1 (packages from source) | yes | updated the placeholder section: two bullets, "a widget of yours" (Kept as code, unchanged facts) and "a widget from a package" (Library → **Show packages** → right-click → **Load from source**; a plugin keeps its placeholders). Labels: `packages/nowa_ui/lib/src/library/library_panel.dart:819`, `lib/project/panels/library_panel/library_host.dart:236-245`; plugin refusal `packages/core/lib/src/interpreter/packages/source/package_source.dart:420` | index.md:45-52, step 4 at :19 |
| 3-18#3 (Settings → Packages gone) | yes | updated: "try another version under **Settings** → **Packages**" → Library → **Show packages** → right-click → **Change version** (`library_host.dart:225-226`) | index.md:60 |

### troubleshooting/known-issues.md

Each entry the register calls fixed was checked in the code. All ten are fixed in 3.18.0 and are deleted, along with their keywords.

| Row | Anchor | Done | Evidence in 3.18.0 |
|---|---|---|---|
| 3-14-0#3 | `#playground-ai-toolbar` | removed | `packages/ai/lib/src/agent/agent.dart:23-24` reads the grant only once billing `isInitialized` (fix `0de89b71d`, P50); no other `getGrantSync` in the chat |
| 3-14-0#9 | `#firebase-on-windows` | updated | Windows limit and both quotes still there (`packages/data/lib/src/firebase/firestore/queries_builder/ui/queries_builder.dart:110-160`, and the app links to this anchor through the redirect at `:151`). The "In Nowa 3.13 you can't pick a query" bullet is now "In the web app or the macOS desktop app": open the query from the **Firestore** tab of the **Data** panel and use **Test**. Step 2 says "Run your app in the **Embedded preview**" (Run can now act on Instant play). Firebase platforms unchanged (`packages/data/lib/src/firebase/setup/fb_setup_manager.dart:122-135`) |
| 3-14-0#16 | `#firebase-reload-after-connect` | updated | still true: no save after Connect Apps (`grep` finds no `save` in `packages/data/lib/src/firebase/`). Dropped "In Nowa 3.13"; "**Settings** → **Integrations** → **Firebase**" → "the **Firebase** page of your project settings". **Save now** and the check-mark icon hold (`packages/nowa_ui/lib/src/status_bar/status_bar.dart:394-405,484`) |
| 3-14-0#21 | `#stripe-cancel-subscription` | removed | `packages/core/lib/src/integrations/stripe/stripe_edge_functions.dart:659` `.order('created_at', { ascending: false })` (3.13: `ascending: false` without braces) |
| 3-14-0#39 | `#detach` | removed | `packages/designer/lib/src/design/common_design.dart:281-300` replaces param references with the usage's arguments or defaults (fix `7d2f8789a`, P135) |
| 3-14-0#40 | `#slash-in-details` | removed | `packages/designer/lib/src/actions/designer_actions.dart:264-270`: the `/` shortcut gives way to a focused text field (fix `f4c2557ad`, P128) |
| 3-14-0#41 | `#variables-list-rename` | removed | `packages/nowa_ui/lib/src/components/nrename_field.dart:46-47` uses `FieldFocus` (3.13: plain `FocusNode`) |
| 3-14-0#42 | `#shift-drag` | removed | `packages/designer/lib/src/design_experience/move_tool.dart:130-132` looks up the host at the Shift-locked position (fix `591f2b0ef`, P136) |
| 3-14-0#43 | `#drag-across-app-bar` | removed | `packages/designer/lib/src/design_experience/move_action_handler.dart:11-22,85-100` restores the drag's starting W and H (fix `bbe1d4d4d`, P137) |
| 3-14-0#54 | `#redirect-logic-plus` | removed | `packages/core/lib/src/editors/router_editor/router_block_view.dart:410-412,528-530` `setState` on add (fix `9599fc70e`, P150) |
| 3-14-0#94 | `#code-download-spinner` | removed | `lib/project/download_code_button.dart:110-136` resets `_downloading` in `finally` (3.13 returned early on the web) |
| 3-14-0#95 | `#pending-custom-domain` | removed | `packages/core/lib/src/web_deploy/web_deploy_widgets/custom_domain/custom_domain_section.dart:87` shows **Remove custom domain** when `hasCustomDomain`, which is true while pending (`web_environment_manager.dart:70`; 3.13 needed DNS set up) |
| 3-14-0#99 | `#figma-connect` | updated (kept) | Client half fixed: on a failed start the dialog closes and shows the error (`packages/core/lib/src/figma/figma_auth_dialog.dart:18-27`, `packages/core/lib/src/settings/oauth_settings/auth_dialog.dart:46-75`); the error text is "Failed to start Figma OAuth flow: <status>" (`packages/core/lib/src/figma/figma_oauth_service.dart:13-19`). Server half not checkable (see Open questions). Wording now "closes with an error, such as …", the same choice G02 (`ai/connectors.md:64`) and G13 (`account/account-settings.md:64`) made |
| 3-16#18 | `#new-ux-double-click` | removed | no experimental flags or New UX anywhere in `packages/` or `lib/` (only a comment at `packages/nowa_ui/lib/src/top_bar/top_bar_contract.dart:92`) |

Entries that stay, checked again:

| Anchor / heading | Result |
|---|---|
| `#api-requests-blocked-in-the-browser` | holds: API tests still use `Dio` from the browser (`packages/data/lib/src/api/model/request_func.dart:193`); the only CORS proxy is for images (`packages/core/lib/src/utils.dart:152`) |
| Continue with Apple | holds: `lib/auth/auth_page.dart:123` (`NPlatform.isIOS \|\| NPlatform.isWeb`) |
| Google Maps | holds; added **Instant play** (non-designer scope shows the second message: `packages/core/lib/src/interpreter/packages/integrations/integration_preview_view.dart:27-78`) |
| Ads | holds: `packages/nowa_mobile_ads/lib/src/widgets/nowa_ad_banner_widget.dart:20-35` |
| `#instant-play-is-close-not-exact` | heading renamed to "Play and Instant play are close, not exact" (decision 2), **old anchor kept explicitly**. Tooltip unchanged (`packages/designer/lib/src/play_mode/play_mode.dart:553`). Points to the Embedded preview or a device instead of **Run** (Run may act on Instant play) |
| Linux | holds: `packages/nowa_run/lib/src/ui/nowa_run_preview.dart:144,180-186`; `lib/dashboard/overlays/update_overlay.dart:140-153`, `packages/core/lib/src/services/version_service.dart:39` |
| `#invalid-type-in-status-bar` | kept unchanged: the error comes from outside the repo (P151), so 3.18.0 can't be checked in code; "No issues detected" holds (`packages/nowa_ui/lib/src/problems/problems.dart:282`) |
| `#supabase-tables-use-keys` | still true: tables are still fetched with the anon key unless OAuth is authorized (`packages/data/lib/src/supabase/supabase_manager.dart:126-139`). Labels updated: **Use Keys** → **Use API keys** (`packages/nowa_ui/lib/src/supabase/supabase_panel.dart:95`), "click ⋮ → **Change API Keys**" → "in the **Supabase** tab of the **Data** panel, click **More** (⋯) → **Change API keys**" (`:224,:238`), then **Connect** (`packages/data/lib/src/supabase/ui/sb_setup/sb_oauth_setup.dart:69`) and **Select** (`project_selection_dialog.dart:198`). "Error fetching tables", **Query Templates** and **No Tables Found** hold |
| `#await-in-initstate` | still true: turning on **await** still makes the enclosing function async (`packages/code/lib/src/fields/future_options.dart:10-36`), with no problem check for `initState`. Dropped "In Nowa 3.13". **InitState Function** label holds (`packages/core/lib/src/widgets/code/declaration_list_widgets.dart:454`) |

No new known issue was added. The 3.18.0 problems that users will hit have a home on index.md instead (see below), and the
platform limits for Video Player and Web View on Windows and Linux are on `reference/widgets/media.md` (G14).

## Found while reading (index.md)

- **"Unable to load project" screen is now titled "Project not loaded"**, with the message "Unable to load project: <id>…" in a callout (`packages/nowa_ui/lib/src/project/project_opening.dart:60-90`, `lib/project/project_page.dart:435`). Heading renamed to "Project not loaded", **old anchor kept** as `{#unable-to-load-project}`. Support route updated: there's no side bar on that screen, so it's **Back to dashboard**, then the dashboard's round **?** → **Chat with support** (`packages/nowa_ui/lib/src/dashboard/dashboard.dart:44-50`, `packages/nowa_ui/lib/src/support/support_dialog.dart:502`).
- **Still stuck?**: "Click **?** and choose **Report an issue**…" → **?** at the bottom of the left side bar → **Support** (dashboard: round **?**), then **Report an issue** / **Chat with support** (`packages/nowa_ui/lib/src/side_bar/side_bar.dart:296-330`). Same wording as G13's `account/help.md`.
- **Flutter 3.50.1 update** (3-18#5, #14, not in G15's rows): added one bullet to "A package is missing or failed to load" for `<package> <version> needs the Flutter 3.50.1 update` (`packages/core/lib/src/interpreter/packages/package_service.dart:416-421`) and the problem `<name> moved out of nowa_runtime. Update the project for Flutter 3.50.1 to use it.` (`packages/core/lib/src/interpreter/block_problems.dart:307-322`), with the card's **Update** button, its place (bottom right, `packages/nowa_ui/lib/src/project/project_page.dart:76`) and undo from the **Git** panel (`packages/core/lib/src/migrations/material_ui_update.dart:349-470`). Every user who opens a project made before 3.18 and adds one of those packages hits this.
- **Older local Flutter** (3-18#8, not in G15's rows): one sentence under "Flutter SDK path is not set": the status bar version turns amber with "Older than Nowa's 3.50.1; local runs may fail", and its popup has **Local setup** (`lib/status_bar.dart:163-172`, `packages/nowa_ui/lib/src/status_bar/status_bar.dart:114-185`).
- Full wording for the dev-dependency message (was cut with "..."): `'<package>' is a dev dependency, so Nowa does not load it. Move it to dependencies to use it in lib/.` (`package_service.dart:831`). The audience check flags `lib/` in it: it's the message as Problems shows it (R3).
- Checked and unchanged: Problems/Logs from the status bar, **Fix with AI** (`packages/core/lib/src/widgets/fix_with_ai_button.dart:59`), the preflight messages (`packages/core/lib/src/runner/run_preflight.dart:78-114`), the Run error screens, "This screen failed to render" / **Reload screen** (`packages/designer/lib/src/error_boundary.dart:267,280`), **Kept as code**, "Main file is not found", the AI chat errors, **Time to level up** → **Billing** (`packages/core/lib/src/widgets/nowa_dialogs.dart:93-117`, `account_settings.dart:122`), Preview Not Available (`lib/router.dart:465-467`), Project not found (`project_opening.dart:113-160`), safe mode and **Nothing is open** (`packages/nowa_ui/lib/src/dashboard/projects_grid.dart:297`, `packages/nowa_ui/lib/src/project/empty_workspace.dart:32-49`), Sync to cloud (`packages/core/lib/src/settings/project_sync_settings.dart:493-498`), the update dialogs, Version out of date, No Internet Connection, We'll Be Right Back and Maintenance in Progress (`lib/router.dart:404-455`, `lib/update_required_screen.dart`).

## Register discrepancy

- `changes-3-14-1-to-3-15-0.md` row 75 says the web app's **Devices** group "holds one row 'Download the desktop app'" and lists "iOS & Android devices" (`test/devices.md:40`, `troubleshooting/index.md:114`) as wrong. In 3.18.0 the row's label is still **iOS & Android devices**, with "Download the desktop app" (or "Flutter isn't set up") as its subtitle (`packages/nowa_ui/lib/src/run/run_target_menu.dart:68-91`). I kept the label. **G08** (`test/devices.md`, `test/run.md`) and **G01** (`get-started/desktop-app.md`) should not remove it.

## Removed anchors and who links them

Removed from `known-issues.md`: `#code-download-spinner`, `#pending-custom-domain`, `#variables-list-rename`, `#shift-drag`, `#slash-in-details`, `#detach`, `#new-ux-double-click`, `#drag-across-app-bar`, `#stripe-cancel-subscription`, `#playground-ai-toolbar`, `#redirect-logic-plus`.

`grep -rn` across `docs/`, `whats-new/`, `src/`, `static/`, `redirects.js`, `sidebars.js` and the 3.18.0 app code, as of the end of my run (the links that `reference/shortcuts.md`, `logic/navigation.md` and `logic/router.md` had are already gone):

| Removed anchor | Still linked from | Owner | What the register says to do |
|---|---|---|---|
| `#detach` | `docs/design/components.md:44` | G03 | 3-14-0#39: delete "In Nowa 3.13 the values you set on that instance are lost…" and the link |
| `#variables-list-rename` | `docs/design/add-widgets.md:40` | G03 | 3-14-0#41: delete "The name field in the **Variables** list is an exception: see [Known issues]…" |
| `#slash-in-details` | `docs/reference/widgets/media.md:145` | G14 | 3-14-0#40: delete "Paste the address rather than typing it: in Nowa 3.13 a `/` you type in **Details** is dropped (see …)" |

No link points to the other eight. Kept anchors: `#firebase-on-windows` (redirect `redirects.js:38` and the app at `queries_builder.dart:151`), `#api-requests-blocked-in-the-browser`, `#instant-play-is-close-not-exact` (explicit, heading renamed), `#firebase-reload-after-connect`, `#invalid-type-in-status-bar`, `#supabase-tables-use-keys`, `#figma-connect`, `#await-in-initstate`. On index.md every anchor stays (`#unable-to-load-project` explicit; `#update-prompts` and `#this-screen-failed-to-render` are linked from `account/index.md:41` and `test/problems.md:104`).

## For other groups

- **G09** (`code/packages.md`): index.md:50 links `#how-nowa-loads-your-packages`. Keep that heading or add `{#how-nowa-loads-your-packages}`. index.md:61 links only `../code/packages.md` for the Flutter 3.50.1 update. Once your "Update for Flutter 3.50.1" section has an anchor, the orchestrator can add it there: change `[Add packages](../code/packages.md)` at index.md:63 or add "See [Update for Flutter 3.50.1](../code/packages.md#<anchor>)." at the end of index.md:61.
- **G08**: known-issues.md:71 links `../test/instant-play.md` (link text "Play and Instant play"), and index.md:121 links `test/devices.md#no-emulators-listed`. Keep both pages and that anchor. See also the register discrepancy above.
- **G07** (`integrations/firebase/firestore.md`): known-issues.md:33 links `#test-a-query`. Keep that heading.
- **G11** (`code/generated-code.md:337`): "In Nowa 3.13, if you reload the page or close Nowa soon after **Connect Apps**…" is still true in 3.18.0, but "In Nowa 3.13" should go (register 3-14-0#16, already in G11's rows).

## For G11

Nothing new.

## Screenshots to retake

None. Neither page has images or videos.

## Open questions

1. **Figma linking in 3.18.0 (live check needed).** I couldn't test **Connect** for Figma here (no browser, and `nowa_server` isn't reachable). The entry keeps "doesn't work right now" and "fails for every account" from the phase 13 live check, plus the 3.18.0 client behaviour. If a live test shows linking works, delete `#figma-connect` and the notes that link it (`ai/connectors.md:64`, `account/account-settings.md:64`). A read-only count of Figma links made since 13 Oct in the ops database would also answer it. I didn't run that query because it wasn't asked for.
2. **Supabase "from April 2026"** (`#supabase-tables-use-keys`): the sentence repeats what Supabase announced, as verified in phase 14. Whether Supabase enforces it today can't be checked from the code. The client behaviour is unchanged.
3. **`#invalid-type-in-status-bar`**: the cause is outside the repo (P151), so I couldn't confirm it still happens in 3.18.0. It's kept as is.

## Counts

- Pages changed: 2.
- Plan rows done: 22 of 22 (index.md 8, known-issues.md 14). Known issues removed: 11 (10 fixed + New UX). Updated: 4 (`#firebase-on-windows`, `#firebase-reload-after-connect`, `#supabase-tables-use-keys`, `#figma-connect`), plus 3 light touches (`#instant-play-is-close-not-exact`, Google Maps, `#await-in-initstate`). Added: 0 entries.
- `git diff --word-diff=porcelain 2e15707 -- <page>`, lines `^+` / `^-`: index.md 42 / 32; known-issues.md 32 / 56.
- Words (wc -w, whole file, before → after): index.md 2064 → 2386 (+322: the memory, package placeholder and Flutter 3.50.1 bullets, and the full messages); known-issues.md 2386 → 1446 (−940). Both pages together: 4450 → 3832.
