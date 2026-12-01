# Phase 16 final pass

Done by the final-pass agent, following `_rewrite/P16-FINAL.md`. Every applied change was checked in
`/home/user/nowa-3180` (3.18.0, `e649485ea`). Line numbers are the pages as they stand after this pass. Nothing
committed, no `yarn build`, no `git stash`. Only pages under `docs/` were edited (none in `docs/new/` or
`docs/legacy/`). The changes of this pass are the uncommitted diff against `HEAD` (61 pages, +106/−105 lines).

## 1. Notes groups left for each other

Sources: all 15 `write-G*.md` and 15 `verify-G*.md`. "W05" means `write-G05.md`, "V05" `verify-G05.md`.

### Applied in this pass

| # | From → to | Item | Where now | Checked in |
|---|---|---|---|---|
| 1 | W04 → G03 | A translatable text keeps its link when you type over it on the board | `design/select-and-edit.md:89` | `designer/design_experience/text_custom_view.dart:58-64,138-145` |
| 2 | W04 → G03 | Language link points at the section | `design/boards.md:39` (`localization.md#preview-a-language`) | anchor exists |
| 3 | W04 → G14 | RTL glossary row: a translated app flips by itself; **Text Direction** to set it yourself | `reference/glossary.md:84` | `core/localization/l10n_service.dart:65-68` |
| 4 | W04 → G11 | Developer facts for translations made from Details: new ARB file with only `@@locale`, remove deletes ARB and generated file with no undo, **Translate** key from the text and `AppLocalizations.of(context).key`, undo removes it from every ARB file, empty translation removes its key, `preview_locale` | `code/generated-code.md:176` (new bullet in Translations) | `l10n_service.dart:483-562,587-602`, `l10n_service.dart:35` (`ofContext`), `designer/details/translatable_string_field.dart:91-112`, `board_details.dart:40-75` |
| 5 | V04 → G03 | The **Screen** section starts closed | `design/screens.md:32` ("click it to open it") | `nowa_ui/widget_details/widget_details_panel.dart:63-65` |
| 6 | W05, V05 → G11 | Drop "Don't use **Enable GoRouter**…" (unreachable in 3.18.0) | `code/generated-code.md:48` | `designer/details/route_details.dart:118,133`; `core/editors/router_editor/router_editor_actions.dart` |
| 7 | W05, V05 → G11 | Link text no longer promises a switch | `code/generated-code.md:219` ("Older projects that use the Navigator") | same |
| 8 | W05, V05 → G11 | **MATERIAL** → **MATERIAL_UI** | `code/generated-code.md:239` | `core/interpreter/libraries/material_library.dart:18-19`, `library.dart:48`; `showSearch` is in it (`material_library.dart:99`) |
| 9 | V05 → G03 | Link text "Switch an older project to GoRouter" | `design/screens.md:55` | as 6 |
| 10 | W06 → G01 | Templates no longer send every field | `guides/complete-app.md:147` | `data/supabase/templates/template_source_generator.dart:72,85` |
| 11 | W06 → G02 | **Use Keys** → **Use API keys** | `ai/connectors.md:25` | `nowa_ui/supabase/supabase_panel.dart:92` |
| 12 | W06 → G07 | **Use Keys** → **Use API keys** | `integrations/stripe.md:13` | same |
| 13 | W07 → G01 | "both App IDs" → "an App ID for each platform you ship" | `guides/ship-tips.md:68` | `core/.../integrations/admob_package_config.dart:16-51` |
| 14 | W09 → G10 | Packages on the board: built in or run from source, others placeholders, many can **Load from source** | `code/import.md:85` (link now `packages.md#choose-how-the-board-shows-a-package`) | `core/interpreter/packages/source/package_source.dart:41-56,419-421` |
| 15 | V09 → G08 (also in the brief) | "from a source Nowa does not load" is a package from another server, not Git or path | `test/problems.md:57` | `core/interpreter/packages/package_service.dart:240-247` (Git/path count as installed), `:826-835` |
| 16 | W02 → G11 | UI packages: previews, mocks and prototypes in `design/<feature>.dart`; an edit that makes `lib/` export them is refused | `code/generated-code.md:93` | `core/project/pure_ui.dart:66-82`, `ai/mcp/nowa_mcp_guidance.dart` (`_variants`), `ai/tools/write_guard.dart:103-125` |
| 17 | W03 → G04 | Right-click row links go to the sections that explain auto layout and **Simplify wrappers** | `design/select-and-edit.md:106` (`layout.md#switch-between-stack-row-and-column`, `../reference/wrappers.md#remove-a-wrapper`) | sections hold the text (`layout.md:53`, `wrappers.md:34`) |
| 18 | V02 (open question) | Checkpoints don't record setting up languages | `ai/undo-and-history.md:38` | `l10n_service.dart:409-455` writes pubspec, `l10n.yaml`, ARB and generated files and wires `MaterialApp` without `startFileChange` (`ai/checkpoints/checkpoint_service.dart:143` is the only recorder) |
| 19 | W08 → G14 | Shift + click adds in Instant play too | `reference/shortcuts.md:114` | `nowa_ui/instant_play/instant_play_layer.dart:50`, tooltip `instant_play.dart:304` |
| 20 | V03, V14, V05, V04/V06/W08 | Cross-page items (Assistant name, external agent wording, version talk, Play link texts) | see part 2 | |

### Already done by the target group (checked, no change needed)

| From → to | Item | Where |
|---|---|---|
| W01 → G13 | Community forum bullet removed | `account/help.md:68-73` |
| W01 → G08 | Keep `#instant-play`, `#placeholders-on-the-board-real-values-in-play` | `test/instant-play.md:48,93` |
| W02 → G11 | Info.plist / manifest editable, `.nowa/` and generated l10n refused | `code/generated-code.md:93,175` |
| W03 → G14 | Align, distribute, flip, Enter / Shift + Enter / Esc keys | `reference/shortcuts.md:80-96` |
| V04 → G14 | **Add auto layout** / **Remove auto layout** keys | `reference/shortcuts.md:87-88` |
| W05 → G07 | Deep links: no **Enable GoRouter** | `integrations/deep-links.md:48` (V07) |
| W05 → G15 | `#slash-in-details`, `#redirect-logic-plus` deleted | `troubleshooting/known-issues.md` |
| W05 → G03 | Path in **Route Settings** | `design/screens.md:57` |
| W05 → G14, G01 | Router opens from **Open Router Editor** | `reference/glossary.md:56`, `get-started/editor-tour.md:47` |
| W06 → G01 | Supabase tab labels, **Pull backend files**, testing in the tab | `guides/complete-app.md:41-104`, `ship-tips.md:44`, `data-and-state-tips.md:60` |
| W06 → G02 | Supabase tab of the Data panel | `ai/connectors.md:52` |
| W06 → G14 | Data panel and Supabase rows | `reference/glossary.md:30,143` |
| W06 → G15 | **Use API keys**, **More** (⋯) → **Change API keys** | `troubleshooting/known-issues.md:89` |
| W06 → G11 | Supabase groups, **Pull backend files**, templates, constants, Nowa AI and `http` | `code/generated-code.md:216-221,259` |
| W07 → G15 | `#firebase-on-windows` rerouted, `#firebase-reload-after-connect` without version, `#stripe-cancel-subscription` deleted | `troubleshooting/known-issues.md` |
| W07 → G01 | Firestore testing, Google Pay | `guides/data-and-state-tips.md:62`, `ship-tips.md:68` |
| W07 → G14 | Admob Banner row (no change needed) | `reference/widgets/index.md:131` |
| W07, V07 → G11 | Firestore tab, Stripe `testEnv`, deep links, Phone scheme, push background modes, `restorePurchases`, keys emptied on re-enable | `code/generated-code.md:269,351-377,415,516` |
| W08 → G02, G12, G14, G15, G11 | Instant play bullet; **Run** settings row; Play and Instant play glossary rows; memory error link; `run.local` | `ai/context.md:17`; `account/project-settings.md:25`; `reference/glossary.md:42,52`; `troubleshooting/index.md:33`; `code/generated-code.md:104` |
| W09 → G10, G15, G11 | `#flutter-update` link; `#choose-how-the-board-shows-a-package` link; Library instead of the Packages page | `code/git.md:69`; `troubleshooting/index.md:50`; `code/generated-code.md` |
| W10 → G09, G13, G15, G01, G11 | anchors; delete wording; Connect GitHub; **Editor settings** / **Local setup**; settings.json `version` | `code/git.md:69`; `account/projects.md:107`; `troubleshooting/index.md:129-134`; `get-started/desktop-app.md`; `code/generated-code.md:99` |
| W11 → G12 | **Certificate Private Key (PEM)** | `publish/ios.md:149` |
| W12 → G15, G11 | No link left to `#experimental-flags`; MainActivity, `BUNDLE_ID`, PEM | `code/generated-code.md:88,546` |
| W13 → G14, G01, G02/G15, G10 | Support panel row; community link removed; Figma wording consistent on three pages; delete wording consistent | `reference/glossary.md:61`; `index.md`; `ai/connectors.md:63-65`, `account/account-settings.md:64`, `known-issues.md#figma-connect` |
| W14 → G11, G04 | Widget rows; number arrow keys | `code/generated-code.md:600-607`; `design/properties.md:40` |
| W15 → G09, G08, G07, G11, G03/G14 | Anchors kept; `In Nowa 3.13` gone; no links left to removed known-issue anchors | link check below |
| W15 (register discrepancy) | **iOS & Android devices** stays | `test/devices.md:40`, `test/run.md:34`, `troubleshooting/index.md:118` |

### Rejected

| From → to | Item | Why |
|---|---|---|
| W03 → G09 | Anchors for `design/library.md:25,86` links to `code/packages.md` | The page's first four sections are exactly see, add, change and remove; no single anchor fits both links. |
| W09 → G14 | Link `media.md#web-view` to the **Web View update** | Optional; the notice has one button and says what it does. Keeps the page short. |
| W10 → G11 | Fonts in workspace packages | `generated-code.md` has no workspace-package section, and a new section isn't allowed; G11 declined too. |
| W02 → G11 | Monorepo "edit outside the package" approval | Already on a code page: `code/import.md:79` (and `ai/external-agent.md`). |
| V02 → G11 | `design/` folder "in every project" | A building rule Nowa gives connected agents, not something Nowa enforces or writes; `ai/external-agent.md:86` says it. Only the enforced UI-package part went in (row 16). |
| V14 → G11 | `youtube_player_flutter` 10 ignores `showControls` / `showFullscreenButton` off the web | Third-party package behaviour, not what Nowa adds; `media.md` no longer promises those settings. |
| V14 → orchestrator | "if your plan includes it" for external agents | Replaced by the team's wording (part 2). |
| V07 (open) | Tip on `firebase/auth.md` to turn **Authentication** off and on to get `deleteAccount()` | Turning it off removes every sign-in function and provider; risky advice on a user page. `generated-code.md:355` keeps it for developers. Listed as a product issue. |
| V03 (open) | "the box icon next to the chips" → "at the end of the chips row" | It sits in the chips row; the wording isn't wrong. |
| V01 (open) | Playground **Save to keep changes** label | Rare state; `playground.md:39` quotes the message. |
| W01 (open) | Name Flutter 3.50.1 on `desktop-app.md` | The page points to the status bar, which won't go stale. |
| V06 (open) | `integrations/index.md:74` cURL tip | Still true. |
| V04, V06, W03, W08 | Change every "Play your app on the board" link text (9 board-Play links) | They describe board Play, the page's first section, so they don't read wrong. Only `responsive.md:68` (an Instant play paragraph) changed. |
| V14 (open) | Layer keys in the **Outline** need board focus | Edge case. |
| W06 (open) | "One Supabase authorization covers all projects" | Server-side; the neutral sentence is true either way. |
| W06, V06 (open) | `backend.md:57` `schema_migrations_pkey` stop | Can't be confirmed or ruled out from the client code; kept. |
| W15, V15, W02, W13 (open) | Live Figma test | Not done: needs a live account. The three pages agree and hedge. |

Count: 19 applied in this pass (plus the cross-page items in part 2), 27 rows (about 45 notes) confirmed as already done by the target group, 17 rejected.

## 2. Consistency across pages

### "Exception: " prefix

Checked each display path in 3.18.0. `showSnackbarError` and `userMessage` strip the prefix (`core/lib/src/utils.dart:110-118`); text put on screen with `toString()` keeps it.

| Quote | Path | Verdict |
|---|---|---|
| `account/project-settings.md:74` "Icon must be 1024x1024 or smaller" | `app_icon_settings.dart:75` → `showSnackbarError` | right without |
| `account/projects.md:114` "Exception: Chosen folder is not a nowa project or a flutter project" | `lib/project/missing_project_folder.dart:76-84` shows `e.toString()` | right with (V13) |
| `code/packages.md:85` page indicator failure | now "a red message says why", no quote | n/a |
| `code/import.md:42` "No pubspec.yaml here — …" | dialog text, not an exception | right |
| `test/run.md:72` "Flutter SDK path is not set…" | preview: `nowa_run_manager.dart:478` → `userMessage` | right without |
| `troubleshooting/index.md:112` same message | preview strips it, but the local code check stores `error.toString()` (`core/services/analyze_result_store.dart:36`, shown by `panels/problems_panel.dart:144-145`) | **changed**: "the preview says "…", and the code check in **Problems** says the same after "Exception:"" |
| `integrations/firebase/auth.md:45` "Must Enable Google Authentication on Firebase" | `setup/views/auth_management_view.dart:101` → `showSnackbarError` | right without |
| `publish/ios.md` "This file isn't a PEM private key" | `ios_details.dart:163-166` → `showSnackbarError` | right without |

### External agent access

Team wording (open to a few accounts for now; email `team@nowa.dev`). The app shows **Connect External Agent** when the
account has the `external_agent` grant (`ai/ui/chat_panel/ai_chat_panel.dart:239-241`, `ai/mcp/external_agent_access.dart`).

- `ai/external-agent.md:14` "an account that has access to external agents. It's open to a few accounts for now: … email `team@nowa.dev`"; `:18` "Until your account has access"; `:23` menu location.
- `ai/index.md:18` "if your account has access to it (it's open to a few accounts for now)".
- `reference/glossary.md:38` "open to a few accounts for now (email `team@nowa.dev`)" (V14's "if your plan includes it" reverted).
- `account/plans-and-usage.md:23` is the source; only its panel name changed.

### Words

- **sidebar**: all 32 "side bar" outside quotes → "sidebar", in 25 pages (publish ×5, code ×3, account ×6, test ×2, integrations ×9, glossary, troubleshooting). None left.
- **Assistant**: the sidebar labels the panel **Assistant** (`nowa_ui/side_bar/side_bar.dart:108`); its header reads **AI Assistant** until the chat gets a name (`nowa_ui/ai_chat/ai_panel_header.dart:25`). Pages now say "the **Assistant** panel" and put the **⋮** menu "at the top of the **Assistant** panel"; **AI Assistant** stays only where it quotes the header (`ai/index.md:18`, glossary term `:17`) and in alt texts of old captures. Changed: `ai/chat.md:12`, `ai/index.md:10` (heading "Open the Assistant panel", old anchor `{#open-the-ai-assistant}` kept), `:12`, `:89`, `ai/prompting.md:150`, `ai/external-agent.md:18,23`, `design/index.md:37`, `account/plans-and-usage.md:23,66`, `test/instant-play.md:79`, `test/problems.md:49`, `test/share.md:120`, `test/run.md:76`, `integrations/supabase/connect.md:46`, `supabase/backend.md:53`, `reference/shortcuts.md:147`, `get-started/welcome.md:56`, `editor-tour.md:14,40`, `first-app.md:30,36`, `guides/ai-tips.md:60`, `reference/glossary.md:17,38,183,184` ("AI panel").
- **Imported or cloned**: `account/projects.md:107` drops "or one inside a Git repository" (only an import or clone records a surrounding repository: `core/services/local_project_service.dart:97`, `core/models/project.dart:197`). `get-started/cloud-and-local.md:37` was still the old rule ("**Delete** on a local project erases its folder"): now "a local project you created in Nowa … one you imported or cloned only leaves your list" (`lib/dashboard/dashboard_page.dart:309-349`).

### Router

All pages agree with `logic/router.md#switch-an-older-project-to-gorouter`. Changed: `design/screens.md:55` and
`code/generated-code.md:48,219` (part 1). Already right: `integrations/deep-links.md:48`, `reference/glossary.md:56,90`,
`get-started/editor-tour.md:47`, `logic/navigation.md:24`. Search keywords on `router.md:5` (Enable GoRouter, migrate to
GoRouter) stay: they lead to the section that says there's no option.

### Play page links

39 links to `test/instant-play.md`. One read wrong: `design/responsive.md:68`, in the **In Instant play** paragraph, said
"Play your app on the board" → "[Play the whole app with Instant play](../test/instant-play.md#instant-play)". The others
fit the title or the section they point at.

### Version talk

- `logic/navigation.md:20` "New projects (since Nowa 3.5)" → "New projects".
- `ai/modes.md:72` "Older versions had a "Think Mode" toggle. It's gone" → "Looking for "Think Mode"? There's no separate toggle".
- `publish/web.md:74` "The separate Development mode from older versions is gone, as What's New explains" → "There's no separate Development mode."
- Kept on purpose: the glossary's **Renamed** table and `reference/shortcuts.md` "If you used an older version" (their job), "for now" in the team's external agent and Figma wording, package versions on code pages.

### `test/problems.md:57`

Done (part 1, row 15).

## 3. Last read

Run over every page changed in phase 16 (113 pages, `git diff origin/main -- docs`):

- **Repeated sentences**: a script compared every pair of sentences of 45+ characters on each page where one sits on a changed line (similarity ≥ 0.82). 22 pairs, all deliberate: parallel steps (`supabase/connect.md:37,70`, `popups.md:48,100`, `expressions.md:29-30`, `navigation.md:91,97`, `widgets/index.md:132,135`), the shortcut note repeated in the "older version" table (`shortcuts.md:103,247`), and "If Nowa shows **Add Missing Dependencies**, click **Add**." as step 1 of each widget section on `reference/widgets/media.md` (kept: readers land on those sections from the widget index).
- **Old UI next to new**: every label in `gone-labels.tsv` searched again (only false positives and alt texts of images listed for retaking), plus the old labels this phase replaced (gear, Back to board, Packages page, Filter, Built-in, Api/Supabase panel, Make it real, Hot Restart, Open on Mobile, DEVICES, Local Setup, Editor Settings, Account Settings, Generate a Query, Show in folder, Instant Play, …). Found and fixed:
  - `reference/widgets/media.md:22` still said a dragged widget gets no **Add Missing Dependencies** and that **Hot Fix** adds the package. In 3.18.0 a drop opens the dialog too (`designer/design_experience/designer_board_controller.dart:296-305`). Now "with <kbd>Enter</kbd>, **Insert** or by dragging it onto a screen". Same gap closed on `reference/widgets/index.md:15`.
  - Project settings paths: 18 lines on 11 integration pages still said "**Settings** → **Integrations** / **Project Details** / **General** / **Deployment**", while every other page (and decision 3) says **Project settings**. On the dashboard, **Settings** opens account settings, so the old path could send readers to the wrong place. Normalized to "**Project settings** → …": `firebase/auth.md:18,37,117`, `firebase/notifications.md:18`, `firebase/connect.md:15,49,73,99`, `google-sign-in.md:13`, `google-maps.md:26`, `revenuecat.md:13`, `stripe.md:46,180`, `constants.md:22`, `index.md:18`, `supabase/auth.md:87`, `supabase/connect.md:56,93`. The Supabase dashboard's own **Settings** → **API Keys** (`supabase/connect.md:81,143`) stays.
- **Links to removed anchors**: a link checker over every relative `.md` link and `#anchor` in `docs/` (explicit `{#id}`, `<Anchor id>`, and heading slugs): 0 problems. None of the 11 removed known-issue anchors, `#experimental-flags` or the renamed headings is linked without its kept id.
- **Checks** (after all edits): `python3 -I _rewrite/tools/site-checks.py` → problems: 0. `node scripts/check-videos.mjs` → 31 embeds, 27 MP4 files, OK. `python3 -I _rewrite/tools/audience-check.py --summary` → Total 101, the same as before this pass (no new developer details on non-code pages).

## Pages changed in this pass (61)

`account/`: account-settings, help, index, plans-and-usage, project-settings, projects.
`ai/`: chat, connectors, external-agent, index, modes, prompting, undo-and-history.
`code/`: generated-code, github, import, local-projects, vs-code.
`design/`: boards, index, responsive, screens, select-and-edit.
`get-started/`: cloud-and-local, editor-tour, first-app, welcome. `guides/`: ai-tips, complete-app, ship-tips.
`integrations/`: admob, constants, deep-links, firebase/auth, firebase/connect, firebase/firestore, firebase/notifications,
google-maps, google-sign-in, index, revenuecat, stripe, supabase/auth, supabase/backend, supabase/connect.
`logic/navigation`. `publish/`: android, builds, index, ios, web.
`reference/`: glossary, shortcuts, widgets/index, widgets/media.
`test/`: devices, instant-play, problems, run, share. `troubleshooting/index`.
Most are one-line changes ("sidebar", Assistant panel, settings path).

## 4. Product issues found in phase 16

Bugs and gaps in Nowa 3.18.0 itself, from all phase 16 logs and this pass. Not page edits. Paths are under
`/home/user/nowa-3180/packages/` unless they start with `lib/`.

| # | What | Where in the code | Who hits it | Source | Verified |
|---|---|---|---|---|---|
| 1 | A Navigator project can't switch to GoRouter any more: the sidebar Router entry is gone, and **Route Settings** (the other way into the Router editor and **Enable GoRouter**) hides itself in Navigator projects. `RouterMigrationEditor` is unreachable. | `designer/lib/src/details/route_details.dart:118,133`; `core/lib/src/editors/router_editor/router_editor_actions.dart:12-37`; removed in `2edd0cb2d` | Owners of older projects, and anyone who saves the playground's **Simple app** starter (`core/lib/src/playground/playground_starter.dart:10`): no deep links, real web addresses or redirects | W05, V05 | yes (code) |
| 2 | **Packages:** in a Circuit node's Dependencies section opens nothing: it asks for a settings page named "Packages", which 3.18.0 removed, and unknown names are ignored. | `core/lib/src/fields/expression_builder/expression_dependencies.dart:108`; `core/lib/src/settings/project_settings.dart:26-34,174-179` | Anyone clicking that title | V05 | yes (code) |
| 3 | **Set up backend** on a **Use API keys** connection: cancelling the authorization shows "This project's backend is already set up." | `data/lib/src/supabase/migrations/sb_backend_setup_flow.dart:26-29`; `data/lib/src/supabase/ui/sb_panel.dart:237-241` | Supabase users connected with keys | V06 | yes (code) |
| 4 | Label mismatch: the Supabase tab says **Use API keys**, the page **Change API keys** opens still says **Use Keys**. | `nowa_ui/lib/src/supabase/supabase_panel.dart:92`; `data/lib/src/supabase/ui/sb_setup/sb_oauth_setup.dart:69-75` | Anyone changing Supabase keys | W06, V06 | yes (code) |
| 5 | Instant play's **App** entry says "Real build", but picking it plays the home screen interpreted. | `designer/lib/src/play_mode/play_targets.dart:229`; `designer/lib/src/play_mode/instant_play_host.dart:293-302` | Instant play users | W08, V08 | yes (code) |
| 6 | The iOS certificate key error ("This file isn't a PEM private key…") goes to the project page's messenger, under the settings popup and its scrim, so it's mostly hidden. | `core/lib/src/cloud_build_v2/ui/ios_details.dart:163-166` (`showSnackbarError(null, …)`); `lib/project/project_page.dart:251-252` | Anyone picking a Mac `.p12` or a wrong file | V12 | yes (code) |
| 7 | <kbd>/</kbd> on the board does nothing: it bumps `chatFocusRequest`, which nothing listens to. | `designer/lib/src/designer_setup.dart:77`; `ai/lib/src/ai_manager.dart:55-62` | Anyone expecting `/` to focus the chat | W14, V14 | yes (code) |
| 8 | **Restore Checkpoint** doesn't undo a language setup: `set_up_languages` writes the pubspec, `l10n.yaml`, ARB and generated files and wires `MaterialApp` without recording them. Docs now say so. | `ai/lib/src/tools/languages_tool.dart:28-30`; `core/lib/src/localization/l10n_service.dart:409-455`; recorder `ai/lib/src/checkpoints/checkpoint_service.dart:143` | Anyone who restores after "make my app available in …" | V02, final pass | yes (code) |
| 9 | Older projects keep old generated integration code: Firebase `deleteAccount()` is added only when **Authentication** is turned on; RevenueCat's `restorePurchases` only when the package is added; Stripe's Google Pay `testEnv` and the fixed `stripe-cancel-subscription` only on **Deploy Configuration**. No migration. | `data/lib/src/firebase/auth/fb_auth_manager.dart:33-42`; `core/lib/src/interpreter/packages/integrations/revenuecat_package_config.dart:56-62`; `core/lib/src/integrations/stripe/services/stripe_supabase_service.dart:366-439` | Projects that set these up before 3.14. Docs cover Stripe (`stripe.md:128`) and RevenueCat (`revenuecat.md:112`); Firebase has no safe user path (see the V07 row under Rejected) | W07, V07 | yes (code) |
| 10 | Turning RevenueCat, Stripe or Google Sign-In off and on empties their keys (known P179, still in 3.18.0). | `core/lib/src/interpreter/packages/package_config/package_config_service.dart:148-151`; `app_constants_service.dart:45-53` | Anyone who toggles an integration | V07 | yes (code) |
| 11 | Linking Figma fails (known P117, server `/auth/figma/connect`; `nowa_server#223` closed unmerged). The 3.18.0 client closes the dialog with "Failed to start Figma OAuth flow: …". | `core/lib/src/figma/figma_oauth_service.dart:13-19`; `core/lib/src/figma/figma_auth_dialog.dart:16-28` | Anyone linking Figma | W02, W13, W15 | client yes; server not live-tested |
| 12 | A failed **Web View update** can leave its packages in the pubspec: they're added before the step that can fail. | `core/lib/src/migrations/web_view_migration.dart:70-82` | Older projects with a Web View | V09 | yes (code) |
| 13 | Padding for a screen's content lands around the whole Scaffold: with the Group's **Padding** row gone, **Add Wrapper** → **Padding** wraps outermost, so users must drag it under **Group**. | `core/lib/src/interpreter/widget/designer_model.dart:577-591`; `designer/lib/src/details/group_details.dart` | Anyone padding a screen | V04 | code only, not tried |
| 14 | The generated `codemagic.yaml` says `java: 17`, while the toolchain and changelog say cloud builds use Java 21; the server presumably overrides it. Confusing for developers who read the file. | `core/lib/src/file_system/codemagic_file.dart:38`; `core/lib/src/toolchain/toolchain.dart` | Developers reading their build config | V11 | server side unconfirmed |
| 15 | Casing mismatch: the plans flow is titled **Adjust plan**, the Billing button reads **Adjust Plan**. | `nowa_ui/lib/src/settings/account_settings.dart:96`; `core/lib/src/billing/widgets/current_plan_view.dart:53` | Cosmetic | W13 | yes (code) |

Outside the app: `community.nowa.dev` doesn't resolve (W01, W13, V01); 3.18.0 no longer links it, and the docs no longer do.
Confirm with the team that the forum is gone.

## Screenshots

`_rewrite/p16/screenshots-to-retake.md`: 67 rows from all logs, deduplicated, ranked, each marked playground (signed
out) or signed in.
