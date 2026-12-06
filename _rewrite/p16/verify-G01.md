# Phase 16 verifier log: G01 (Get started, home and guides)

Verifier: not the writer. Diffed every G01 page against `origin/main` (`git diff origin/main -- <page>`), read the
whole of each page against `/home/user/nowa-3180` (3.18.0, `e649485ea`), and checked the plan rows and the writer's
log (`write-G01.md`). At the start, `editor-tour.md` and `playground.md` held uncommitted edits on top of the WIP
commits. They were the writer's last trimming pass (the log came after them), so I verified them as part of the
work.

## What I checked, and where it stands

| Area | Verdict | Code refs |
|---|---|---|
| Editor tour: top bar (logo, starting-point and package chips, Back/Forward, Boards chip, Upgrade, `<>`, Run/Deploy; Run + Save for playground and guests) | True, after 2 fixes (below) | `nowa_ui/top_bar/top_bar.dart`, `lib/project/top_bar_mapper.dart:44-50`, `top_bar_binding.dart:52-56,286-291`, `run/play_hosts.dart:26-50`, `navigation_history.dart:43` (50 places) |
| Editor tour: sidebar panels and number shortcuts (Assistant 1, Library 2, Themes 3, Search 4, Git 5, Data 6; no Git, so one lower, in playground and guest projects; Files in code mode) | True | `lib/project/side_bar_mapper.dart:10-17`, `setup_general_actions.dart:46-62`, `core/models/project.dart:162` |
| Editor tour: Data panel (Api, Firestore, Supabase tabs, reopens on the last tab) | True | `lib/project/panels/data_panel.dart`, `firebase_plugin.dart:38-44`, `supabase_plugin.dart:24`, `lib/main.dart:49-59` |
| Editor tour: bottom of the sidebar (Enter/Exit Fullscreen on web, **?** Help menu: Docs, Talk to an expert, Support, Shortcuts; bell; avatar → Project settings (Ctrl/Cmd + ,), Account settings, Log out; signed out, a gear) | True, after 1 fix | `nowa_ui/side_bar/side_bar.dart:139-505`, `nicons.dart:11` (question mark) |
| Editor tour: Details, Variables and Outline docked on the board (Outline top left, Details open, Variables closed, chips or header buttons, drag the inner edge, hide under 600 px) | True | `nowa_ui/project/board_workspace.dart:37-96`, `components/nboard_dock.dart:36-140`, `designer/designer_setup.dart:183-203` |
| Editor tour: board settings (Show Grid, Board Color, Reset, Language) and the zoom-level row | True | `nowa_ui/board_settings/board_settings.dart:28-51`, `designer/details/language_picker.dart:19`, `board_toolbar.dart:205-237` |
| Editor tour: status bar (name → ID, version click → details, amber, counts → Problems, latest line → Logs, Git, Save options) and the Logs source filter | True | `nowa_ui/status_bar/status_bar.dart:40-160`, `status_log.dart:22-50`, `lib/status_bar.dart:135-173`, `core/panels/logs_panel.dart:111-137`, `logger_provider.dart:38-46` |
| Editor tour: project settings popup, account settings, welcome tour (Data Sources → Data icon; Project Settings step → avatar) | True | `core/settings/project_settings.dart:82-104`, `nowa_ui/settings/account_settings.dart:41-42`, `lib/project/onboarding/onboarding_step.dart:62-133` |
| First app: chip shows mode and level, paid levels clamp to Instant on the free plan | True | `lib/dashboard/dashboard_page.dart:55-57`, `ai/ui/chat_field/mode_menu.dart:69` |
| First app step 5: no Make it real card; **Suggested next steps** with an **Agent** badge; a pick fills the field, switches the mode, never sends | True, after 1 fix to the order of the steps (below) | `nowa_ui/ai_chat/ai_chat_next_steps.dart`, `ai/ui/chat_panel/ai_chat_panel_mapper.dart:120-133`, `ai_chat_panel.dart:457-464`, `ai/tools/next_steps_tool.dart` |
| First app step 6: back arrow or Esc, **Open on mobile** (QR) | True | `nowa_run/actions/nowa_run_actions.dart:17-22`, `lib/project/run/stage_run_mapper.dart:17`, `nowa_ui/run/stage_run_controls.dart:257-270` |
| Desktop app: Local setup path (dashboard Settings, or avatar → Account settings → Editor settings → Local setup; page titled Environment), "Flutter isn't set up" under Devices | True | `nowa_ui/settings/account_settings.dart:41-42,125`, `core/settings/editor_settings/local_setup.dart:78,151-159,178`, `nowa_ui/run/run_target_menu.dart:87-91` |
| Desktop app: Flutter version handling (installs Nowa's version, Outdated/Update, Update Flutter SDK, Android toolchain with an older Java, amber status bar with Local setup) | True, after 1 fix: only an older Flutter is flagged | `core/environment/flutter_installer.dart:52-60`, `environment_doctor.dart:39-46,62-70`, `environment_setup_mapper.dart:56-73`, `nowa_ui/status_bar/status_bar.dart:143-152` |
| Desktop app: download size (about 2 GB), about 10 GB of tools, no spaces | True | `nowa_ui/environment/environment_setup_wizard.dart:228,364` |
| Playground: Run (opens Instant play, no arrow), Save (Deploy after saving), the too-large message, what waits for an account (running for real, sharing, code check) | True | `top_bar_binding.dart:286-291`, `run/run_button.dart:188-216`, `sandbox/sandbox_save.dart:34`, `playground/playground_manager.dart:28-60`, `designer/play_mode/instant_play_session.dart:83-95`, `core/panels/problems_panel.dart:135-139` |
| Guides: complete-app (Data → Supabase tab, Auth, More → Tables, Testing as, Add query → Query Templates, Open Router Editor, Open on mobile, Project settings) | True, after 1 fix | `nowa_ui/supabase/supabase_panel.dart:104,130,169,220-238,257`, `designer/details/route_details.dart:122-135`, `sb_add_function_dialog.dart:76` |
| Guides: ai-tips (paid levels, connectors stay on per project and device, Auto-approve tools (all connectors), activity lines with Open) | True, after 1 fix | `ai/mcp/mcp_manager.dart:52-66`, `nowa_ui/ai_chat/ai_chat_field.dart:436`, `chat_activity.dart:26-30,306-313`, `ai/ui/chat_response_mapper.dart:95-110,447-466` |
| Guides: data-and-state-tips, design-tips, ship-tips (Firestore tab, Text style picker tabs, Play/Instant play rows, Share, Pull backend files, Project settings, Google Pay by key) | True | `firestore_tab.dart:149-166`, `query_test_section.dart:85`, `text_style_picker.dart:71`, `stripe_supabase_service.dart:857-861`, `play_mode.dart:608-613` |
| Home page: help line, Preview and test card, Community link removed | True. `community.nowa.dev` doesn't resolve (`getent hosts` empty) and 3.18 no longer links it (3.13 did in `help_icon.dart`) | `nowa_ui/side_bar/side_bar.dart:293-330` |
| Gone labels (`gone-labels.tsv`) on G01 pages | All 12 rows resolved. "Make it real" stays only as a search keyword in `first-app.md` | |
| Plan rows | All done. 3-18#10 named `index.md` by mistake (it's `reference/widgets/index.md`, G14); the writer's home-page fixes stand in for it | |
| "sidebar" | One word everywhere on G01 pages ("left sidebar", "dashboard sidebar", "Sidebar and panels"); no "side bar" | |

## Changes I made

| Page | Change | Why | Code ref |
|---|---|---|---|
| `get-started/editor-tour.md:27` | − "they lead the top bar:" from the Back/Forward row | The Nowa logo and chips still come first while the app plays. What changes is that the Boards chip gives way to the run controls. The arrows sit where they always are. | `nowa_ui/top_bar/top_bar.dart:68-105` |
| `get-started/editor-tour.md:32` | ~ Run row: "**Run** runs your real app in the editor (Run your app). The arrow next to it opens the **Run on** menu, where you can pick a device (desktop app) or Instant play, which plays your whole app with no build." | The old sentence ("picks where: in the editor, on a device, or with Instant play, with no build") put Instant play beside "in the editor", though both play in the editor. It also stacked two "with" phrases. Embedded preview is the default target, and devices are desktop-only (web shows "Download the desktop app"). | `core/panels/panel.dart:87`, `nowa_ui/run/run_target_menu.dart:31-91` |
| `get-started/editor-tour.md:118` | ~ "a gear opens the settings" → "a gear opens project settings" | The signed-out gear calls `ProjectSettings.openSettings`. | `nowa_ui/side_bar/side_bar.dart:404-417`, `lib/project/side_bar.dart:66-67` |
| `get-started/first-app.md:42` | ~ "a line that sums up what Nowa AI built" → "a short summary of what Nowa AI built" | The end of a run shows activity lines (one per stretch of work) and usually Nowa AI's own closing message. "A line" promised one exact thing. | `ai/ui/chat_response_mapper.dart:95-110` |
| `get-started/first-app.md:76-78` (step 5) | ~ the Suggested next steps entry comes first, then switching the chip and typing as the fallback, then "Click send, then watch the steps" | Real usability bug: the **Agent** badge only shows while the chat is in another mode. A reader who followed step 1 as written (switch to Agent first) would find no entry "marked **Agent**". | `ai/ui/chat_panel/ai_chat_panel_mapper.dart:129-130` ("Only worth flagging when picking it moves the user somewhere else") |
| `get-started/desktop-app.md:99` | ~ "Local projects need the Flutter version Nowa runs on, so Nowa calls an older one outdated" → "Nowa needs a Flutter at least as new as the one it runs on, and calls an older one outdated" | Only an older Flutter is flagged, and a newer one passes. Device runs of cloud projects also use this Flutter. | `core/environment/environment_doctor.dart:39-46` |
| `guides/complete-app.md:135` | ~ "open **Project settings** (your avatar at the bottom of the left sidebar, or Ctrl/Cmd + ,)" → "open **Project settings** from your avatar at the bottom of the left sidebar (or press Ctrl/Cmd + ,)" | The old wording read as if the avatar itself were Project settings. It opens the account menu. | `nowa_ui/side_bar/side_bar.dart:418-498` |
| `guides/ai-tips.md:81` | ~ "When Nowa AI is done, one line sums up what it changed: click it" → "Nowa AI's work shows as short lines that sum up what it did: click one" | Each stretch of tool calls between two of Nowa AI's messages is its own line, so a run can show several. | `ai/ui/chat_response_mapper.dart:95-110`, `nowa_ui/ai_chat/chat_activity.dart:26-30` |

No media changed. No anchors changed: `#details-and-variables` and `#5-make-it-real` stay explicit, and every inbound
anchor to G01 pages (`#setting-up-flutter-sdk`, `#install-on-linux`, `#macos-install-xcode`, `#welcome-tour`,
`#publish-checklist`, `#test-in-the-right-place`, `#keep-a-way-back`, `#keep-secrets-out-of-your-app`...) still
resolves. G01's outbound anchors on G08's page (`instant-play.md#instant-play`,
`#placeholders-on-the-board-real-values-in-play`) exist.

## Couldn't confirm

- Whether a Design run always ends with **Suggested next steps**. The agent prompts are server-side, and the tool is
  optional ("Offer the user 1-3 optional shortcuts"). The pages say "often" and give a fallback, so nothing is
  promised.
- The exact text of Nowa AI's closing message after a Design run (server-side). That's why the pages say "a short
  summary".

## Open questions (no change made)

1. **Board settings Language** (`editor-tour.md:72`, "for an app in several languages"). The picker also shows for an
   app localized with ARB files that has only one language, so you can add languages
   (`language_picker.dart:19`, `canAdd`). That's close enough for a tour. G04's `localization.md` has the details.
2. **Playground Save label.** When the playground gets too large to keep in the browser, the button reads **Save to
   keep changes** (`sandbox_save.dart:34`, `playground_manager.dart:28`). `playground.md` quotes the message but
   step 1 still says **Save**. It's a rare case, so I left it.
3. **Editor tour length**: 2298 → 2424 words (+126, about +180 of text once you count the removed 55-word screenshot
   alt). Each addition replaces something that moved (Data panel, docked Outline, bottom of the sidebar, Help and
   account menus). The zoom-level row (+17) is the only addition that isn't a replacement. Cut it if the page must
   not grow.
4. **"Created Widgets" card.** It still exists (`ai/ui/chat_panel/summary_card.dart:66-205`, shown for components
   Nowa AI adds without placing them). `ai-tips.md` doesn't need it. It's G02's call for `ai/chat.md`.
5. **Screenshots to retake**: I agree with the writer's list (editor overview with callouts, first-app step 5,
   complete-app step 1, playground top bar, desktop download dialog version). Retaking the editor overview matters
   most, because the tour now has no picture.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0.
- `node scripts/check-videos.mjs`: 31 embeds, 27 files, OK.
- `python3 -I _rewrite/tools/audience-check.py` on all 15 pages: 1 hit, `complete-app.md:73` `SupabaseService`. It was
  already on `origin/main`, and it's a Circuit search term the reader types.
- No `yarn build`, no commit. Only G01 pages and this log were touched.

## Words (page words, `origin/main` → now)

| Page | Before | After | Δ |
|---|---|---|---|
| get-started/cloud-and-local.md | 1031 | 1048 | +17 |
| get-started/create-account.md | 849 | 853 | +4 |
| get-started/desktop-app.md | 1748 | 1816 | +68 |
| get-started/editor-tour.md | 2298 | 2424 | +126 |
| get-started/first-app.md | 1674 | 1706 | +32 |
| get-started/mobile.md | 811 | 827 | +16 |
| get-started/playground.md | 787 | 842 | +55 |
| get-started/welcome.md | 1202 | 1212 | +10 |
| guides/ai-tips.md | 1331 | 1367 | +36 |
| guides/complete-app.md | 2452 | 2442 | −10 |
| guides/data-and-state-tips.md | 1325 | 1322 | −3 |
| guides/design-tips.md | 1275 | 1281 | +6 |
| guides/index.md | 723 | 723 | 0 |
| guides/ship-tips.md | 1271 | 1315 | +44 |
| index.md | 476 | 479 | +3 |

## Fixes per page

editor-tour 3, first-app 2, desktop-app 1, complete-app 1, ai-tips 1. All other G01 pages: 0.
