# Phase 16 writer log: G08 (Test)

Pages: `docs/test/instant-play.md`, `docs/test/index.md`, `docs/test/run.md`, `docs/test/devices.md`,
`docs/test/share.md`, `docs/test/problems.md`. Facts checked in `/home/user/nowa-3180` (paths below are relative to
it). Line numbers are the pages as they stand now.

Note on the diff base: the WIP commits `a68cfa6` and `746904d` ("WIP: phase 16 page updates in progress", not made by
me) already hold my edits. Compare against `2e15707` (the plan commit) to see all of G08's changes.

## Plan rows

| Row | Page | Done | How, where |
|---|---|---|---|
| Decision 2 | `test/instant-play.md` | yes | Reworked into one page about trying the app without a build. Title **Play your app instantly**, sidebar label **Play and Instant play**, URL unchanged. Intro names both ways (:8-11). Board Play sections kept as they were (`#play-a-screen`, `#play-any-widget`, `#switch-to-another-item`). Added `## Play the whole app with Instant play {#instant-play}` (:50-70) and `### Change what you see while it plays {#edit-while-it-plays}` (:72-85). Renamed "Know what Instant Play can't show" to "Know what Play can't show" and kept its old anchor `{#know-what-instant-play-cant-show}` (:87). `#placeholders-on-the-board-real-values-in-play` unchanged. No comments documented. |
| 3-16#1 | `test/instant-play.md` | yes | Added (:50-70): open it from the **Run on** menu, where it opens (board selection, else last played), back and forward, **Run** acts on it afterwards, playground and templates, the control table (size, what plays, **Select**, **Start over**, **Share**), edits restart it. Refs: `lib/project/run/play_hosts.dart:14-50`, `lib/project/run/run_button.dart:182-224`, `packages/nowa_ui/lib/src/run/stage_run_controls.dart:9-18,165-198,207-241`, `packages/nowa_ui/lib/src/play/play_target_menu.dart:40-64`, `packages/designer/lib/src/play_mode/play_targets.dart:224-250`, `packages/designer/lib/src/play_mode/instant_play_host.dart:285-302`, `packages/designer/lib/src/play_mode/play_view.dart:128-160` (edit restarts, start over resets values). |
| 3-16#1 | `test/run.md` | yes | Updated "Choose where to run" (:26-36): a targets table with **Instant play**, **Embedded preview** (the default) and devices; **Run** acts on the target picked last; **Hide** sits on the open target's row. Note (:13) rewritten (see 3-16#8). Ref `packages/nowa_ui/lib/src/run/run_target_menu.dart:31-65`, `lib/project/run/run_target_mapper.dart:39-56`. |
| 3-16#1 | `test/index.md` | yes | Updated the names table (:10-15, new **Instant play** row, **Share preview** and **Share** row) and the comparison (renamed "Play or Run?", old anchor `{#instant-play-or-run}` kept, :17-33). Section table row (:43). |
| 3-16#2 | `test/instant-play.md` | yes | Added `#edit-while-it-plays` (:72-85): **Select** / <kbd>V</kbd>, click, outline and size, <kbd>Shift</kbd> adds, open **Details**, <kbd>Esc</kbd> or **Select** again, Nowa AI sees the picks. Video `/videos/whats-new/3.16.1-select-edit.mp4` reused. Refs `packages/nowa_ui/lib/src/instant_play/instant_play.dart:84-100,288-325,335-370`, `packages/designer/lib/src/play_mode/instant_play_details.dart`, `packages/nowa_ui/lib/src/components/nboard_dock.dart:20` (Details starts closed), `packages/ai/lib/src/attachments/ai_attachement.dart:425-437`. |
| 3-18#1 | `test/instant-play.md` | yes | Updated the first "differences" bullet (:93): widgets from some packages show as placeholders; the limitations page says how to show a package for real (it links `code/packages.md#choose-how-the-board-shows-a-package`). |
| 3-16#5 | `test/run.md` | yes | Updated: step 5 "Back to board" → the top bar's back arrow or <kbd>Esc</kbd>, Forward returns (:22); removed "While the preview is open, **Run** reads **Hide**"; rewrote "Use the run toolbar" (:40-51): size menu (**Phone**, **Tablet**, **Full screen**) at the left, then **Hot reload** / **Hot restart**, **Start** / **Stop**, **Open in browser** / **Open on mobile**, **Run target**. Removed screenshot `test-run-1.png` (see Screenshots). Refs `lib/project/run/stage_run_mapper.dart:10-34`, `packages/nowa_run/lib/src/actions/actions_setup.dart:17-21`, `packages/nowa_run/lib/src/actions/nowa_run_actions.dart:8-45`. |
| 3-16#5 | `test/index.md` | yes | **Open on Mobile** → **Open on mobile** (:29). |
| 3-16#5 | `test/devices.md` | yes | **Open on Mobile** → **Open on mobile** (:43, :99). |
| 3-16#7 | `test/devices.md` | yes | Updated step 4-5 (:53-54): **Stop**, bolt **Hot reload**, circular arrow **Hot restart**, **Run target**; save hot reloads and keeps the app's place; **Hot restart** when a change doesn't show. Ref `packages/nowa_ui/lib/src/run/device_run_controls.dart:143-240`, `packages/core/lib/src/plugin.dart:216-232`. |
| 3-16#8 | `test/run.md` | yes | Note (:13): in the playground and a project opened from a public link, **Run** plays the app with Instant play and **Save** sits where **Deploy** would be. Ref `lib/project/top_bar_binding.dart:52-56,286-293`, `lib/project/run/run_button.dart:176-183`. |
| 3-16#8 | `test/index.md` | yes | "In the playground" row (:30): Play side "Yes: there, **Run** opens Instant play"; Run side "No: save the app to your account first". |
| 3-16#4 | `test/share.md` | yes | Added `### Share from Instant play {#share-from-instant-play}` (:67-71) and "**Share** in Instant play" in the "Choose how to share" table (:28). Tooltip notes, same **Public project** switch, what viewers get (size menu, what-plays menu, **Start over**), local and playground notes. Refs `packages/designer/lib/src/play_mode/instant_play_session.dart:81-96,124-134`, `lib/router.dart:159-173,328-341`, `lib/project/preview_page.dart:24`, `packages/designer/lib/src/play_mode/instant_play_host.dart:28-32,90-130`. |
| 3-16#10 | `test/share.md` | yes | Step 1 of "Open your project to others" (:100): account menu → **Project settings**, or <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd>, then **Project Details**. Table cell (:28): **Project settings** → **Project Details** → **Sharing**. |
| 3-14-0#98 | `test/share.md` | yes | :61 now says the "Single Screen Preview" warning shows for a screen without a route. Ref `packages/designer/lib/src/play_mode/play_mode_warning.dart:43-52`. |
| 3-17#43 | `test/share.md` | yes | :90 the app on a phone "lays out around the notch and the home indicator, as the installed app would". Ref commit `9c230ec93` (`web/index.html`). |
| 3-14-0#88 | `test/devices.md` | yes | :59 rewritten: close and reopen the **Run on** menu (it looks each time it opens); "Couldn't list emulators. Reopen this menu to try again." Ref `packages/nowa_ui/lib/src/run/run_target_menu.dart:30,102-115`, `lib/project/run/run_button.dart:688-703`. |
| 3-14-1-to-3-15-0#73 | `test/devices.md` | yes | Added `## Add run arguments {#run-settings}` with a local badge (:130-136): **Run settings** footer, the **Run** page of project settings, one argument per line with a switch each, kept off Git, "Runs with …" on hover, the restart button turns red after a change. Refs `packages/core/lib/src/settings/run_settings_page.dart:13,85-89`, `packages/nowa_ui/lib/src/run_settings/run_settings.dart`, `packages/core/lib/src/runner/run_args.dart:9-60`, `packages/core/lib/src/plugin.dart:71-75`, `packages/core/lib/src/settings/project_settings.dart:32`, `packages/nowa_ui/lib/src/run/device_run_controls.dart:118-126`, `packages/core/lib/src/runner/local_build_manager.dart:93-97`. The row in `account/project-settings.md` is G12's (see below). |
| 3-14-1-to-3-15-0#74 | `test/devices.md` | yes | Steps 4-5 (:53-54) and a new line (:57): a failed reload turns **Hot restart** red, hover to read why. Edits from outside Nowa reloading the app stay on `code/vs-code.md` (G10). |
| 3-14-1-to-3-15-0#75 | `test/devices.md` | yes | Updated :33 and :36 (**Local setup** via account menu → **Account settings** → **Local setup**; "Flutter isn't set up" row under **Devices**), :51 (spinner instead of "Looking for devices…"), :119-125 (click the **Local cache** row to open the folder; two hover buttons; **Show in folder** removed), :128 (Flutter setup later: **Local setup** in account settings). Removed screenshot `test-devices-1.png` (see Screenshots). Kept **iOS & Android devices** · "Download the desktop app" (:40): still in 3.18.0. Refs `packages/nowa_ui/lib/src/run/run_target_menu.dart:67-160`, `packages/nowa_ui/lib/src/settings/account_settings.dart:125`. |
| 3-17#26 | `test/run.md` | yes | "Read the logs" (:80-97): logs from wherever the app runs go to **Logs**; the filter button (**Show: All sources**) and a source table (**App in Nowa**, **Nowa Run**, **Local run**, **Web publish**, **Nowa**); the device-run **Log** panel has the same filter; `print` shows in **Play** or Instant play. Refs `packages/core/lib/src/providers/logger_provider.dart:38-52`, `packages/core/lib/src/panels/logs_and_errors_panel.dart:30-46`, `packages/core/lib/src/panels/logs_panel.dart:10-33,112-137`, `packages/designer/lib/src/play_mode/instant_play_session.dart:47`. No logs image or video exists in the 3.17.3 release notes. |
| 3-17#26 | `test/devices.md` | yes | :61 messages go to **Logs** "(source **Local run**)". |
| 3-17#29 | `test/run.md` | yes | New table row (:66): "Your app needs more memory", free plan **Upgrade** or **Retry**, paid plan **Retry** and **Report issue**. No memory amounts (they come from the server, and the style guide has no plan limits). The crash case added to "The app preview failed to start" (:65). Refs `packages/nowa_run/lib/src/ui/nowa_run_error_actions.dart:40-160`, `packages/nowa_run/lib/src/services/nowa_run_service.dart:118-136`. |
| 3-17#33 | `test/run.md` | yes | Step 2 (:19): removed "Nowa starts preparing the preview as soon as you open a project…". Ref `packages/nowa_run/lib/src/nowa_run_manager.dart:76-85`, `packages/nowa_run/lib/src/ui/nowa_run_overlay.dart:20-41`. |
| 3-14-0#70 | `test/run.md` | yes | :72 quote without "Exception: ". |
| 3-18#7 | `test/devices.md` | yes | Added one paragraph after the Android phone steps (:93): **Your Android files need updating**, **Update** / **Cancel**, also for an Android emulator. Refs `packages/core/lib/src/toolchain/android_files.dart:45-74`, `packages/core/lib/src/runner/run_preflight.dart:39-43`, `lib/project/run/run_button.dart:130-134`. |
| 3-14-0#26 | `test/problems.md` | yes | Added a bullet to "Fix problems that have no button" (:57): `'<package>' is in the pubspec from a source Nowa does not load, …`. Ref `packages/core/lib/src/interpreter/packages/package_service.dart:826-837`. |
| 3-14-0#68 | `test/problems.md` | no change | The register is wrong for 3.18.0: all three counts sit in one clickable area that opens **Problems**, and the latest log line opens **Logs** (`packages/nowa_ui/lib/src/status_bar/status_log.dart:22-48`, `lib/status_bar.dart:71`). `problems.md:12-14` already says this. |
| 3-14-0#69 | `test/problems.md` | yes | One sentence (:87): in the playground the tab says "Code analysis is not available for this project"; sign in and save to run a check. Ref `packages/core/lib/src/panels/problems_panel.dart:135-139`, `packages/nowa_ui/lib/src/problems/problems.dart:247-252`. |
| 3-16#37 | `test/problems.md` | yes | **Languages** added to the groups list (:20). Ref `packages/core/lib/src/localization/l10n_service.dart:665-674`. |
| 3-17#8 | `test/problems.md` | yes | The "installed but failed to load" problem now has **Fix**, so it moved from the no-button list into the one-click table (:31): **Fix** loads it again; if it still fails, try another version and check with **Run**. Ref `package_service.dart:693-711,812-818`. |
| 3-18#3 | `test/problems.md` | yes | "try another version under **Settings** → **Packages**" replaced by a link to [Change a version](../code/packages.md#change-a-version) (:31). |
| 3-18#14 | `test/problems.md` | yes | Two rows added to the one-click table (:36-37): `NFlex isn't in nowa_runtime 0.4.0. …` (**Fix** turns it into a **Row**, **Column** or **Flex**) and `<widget> moved out of nowa_runtime. Update the project for Flutter 3.50.1 to use it.` (**Fix** opens the **Update for Flutter 3.50.1** card, link `../code/packages.md#flutter-update`). Refs `packages/core/lib/src/interpreter/block_problems.dart:307-323,497-534`, `packages/core/lib/src/interpreter/block_tree.dart:4606-4613`. |

## Found while reading

- **Run on menu group labels are sentence case** in 3.18.0: **Run on**, **Devices**, **Start an emulator** (`run_target_menu.dart:33,80,104`, drawn by `NMenuGroupLabel` without upper-casing, `nmenu.dart:833-843`; only a menu `header` is upper-cased). Removed "(shown as RUN ON)" (run.md) and "(shown as START AN EMULATOR)", and **DEVICES** → **Devices** (devices.md :51, :67, :70, :78, :91, :106).
- **"In Nowa 3.13" caveats** (devices.md :34, :77) reworded without the version. Checked: the Android step of the setup wizard still opens only from **Verify** while Android is missing (`packages/nowa_ui/lib/src/environment/environment_setup_wizard.dart:95-140,600-640`).
- **Router problems** (problems.md :59): the Router is no longer a side bar panel (3-16#17). Now "Fix the route in the Router (**Open Router Editor** in a screen's **Details**)", link text "Edit a route" (`packages/designer/lib/src/details/route_details.dart:134`).
- **Link options → Preview** (share.md :120): it opens code mode's played preview (**Play · App**), not "the Instant Play preview". Now "Plays the app next to the code." (`packages/core/lib/src/panels/workspace_options.dart:16-18`, `lib/project/panels/code_preview_panel.dart:151-158`).
- **"Instant Play" for board play** replaced with **Play** on my pages (share.md :21, :49; instant-play.md :33, :89; index.md).
- **Local setup** is spelled in sentence case in account settings (`account_settings.dart:125`); devices.md now says **Local setup**.

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| `test/run.md` (removed) | `/img/docs/test/test-run-1.png` | Removed: it showed the 3.13 run toolbar at the left (**Back to board**, phone, full screen, **Hot Restart**, stop, QR). In 3.18.0: back and forward arrows and the size menu (**Phone** ▾) at the left of the top bar; **Hot restart**, **Stop**, **Open on mobile** (QR, still drops down "Scan the QR" with **Open In Browser**) and the **Run target** arrow where **Run** was. A new capture of the right-hand controls with the QR dropdown open would fit "Use the run toolbar". |
| `test/devices.md` (removed) | `/img/docs/test/test-devices-1.png` | Removed: upper-case groups, the old top bar (avatar, bell, gear), a bolt that meant **Hot restart**, three icons on **Local cache** (with the folder) and the **Local environment settings** footer. In 3.18.0: **Instant play** row first, then **Embedded preview**; sentence-case **Devices** and **Start an emulator**; **Local cache** with two hover buttons; footer **Run settings** (local projects only); running device controls **Stop**, **Hot reload** (bolt), **Hot restart** (circular arrow), **Run target**. |
| `test/problems.md` | `/img/docs/test/test-problems-1.png` | Kept (the Problems content is right). The crop shows v3.13.0 and the old bottom of the left side bar (full screen and keyboard icons); 3.18.0 has **?** (Help), the bell and the avatar there. Low priority. |
| `test/instant-play.md` | `/videos/docs/test/test-instant-play-video.mp4` | Kept (board Play is unchanged). It shows the round **?** support button at the bottom right of the editor, which 3.16 removed from the editor. Low priority. |

## For other groups

- **G02** (`ai/context.md#select-what-you-want-to-change`, per 3-16#2): suggested bullet: "In [Instant play](../test/instant-play.md#edit-while-it-plays), click **Select** (or press <kbd>V</kbd>) and pick a widget in your running app. Nowa AI gets the screen you're looking at and what you picked."
- **G12** (`account/project-settings.md` pages table, per 3-14-1-to-3-15-0#73): suggested row: "| **Run** | Extra `flutter run` arguments for runs on a device (local projects, desktop app). See [Add run arguments](../test/devices.md#run-settings). |"
- **G14** (`reference/glossary.md:42`): suggested rows: "| Play | Running one screen or component right on the board, with no build. See [Play your app instantly](../test/instant-play.md). |" and "| Instant play | The **Run on** target that plays your whole app in place of the board, with no build. You can select and change what you see while it plays. See [Play the whole app with Instant play](../test/instant-play.md#instant-play). |". `reference/shortcuts.md`: Instant play keys, if wanted: <kbd>V</kbd> turns **Select** on and off, <kbd>Esc</kbd> goes back to using the app, <kbd>Shift</kbd> + click adds to the selection (`instant_play.dart:335-370`). No <kbd>C</kbd> (comments are off).
- **G15** (`troubleshooting/index.md#the-preview-wont-start`): the out-of-memory row is on `test/run.md#fix-a-preview-that-wont-start` (:66); it can link there.
- **All groups linking `test/instant-play.md`**: the page title is now **Play your app instantly**. Links still work; link text "Play your app on the board" still describes the board half. Where a page means the whole-app target, link `../test/instant-play.md#instant-play`. Pages that link it today: `ai/prompting.md:65`, `design/select-and-edit.md:90`, `design/index.md:49`, `design/boards.md:62,97`, `design/responsive.md:62,91,119`, `code/code-mode.md:77`, `code/limitations.md:85`, `integrations/supabase/auth.md:71`, `integrations/supabase/database.md:177`, `integrations/show-data.md:74`, `reference/glossary.md:42`, `reference/widgets/lists.md:73`, `guides/ship-tips.md:16`, `guides/data-and-state-tips.md:73`, `logic/events.md:37`. New anchors others can use: `test/instant-play.md#instant-play`, `#edit-while-it-plays`, `test/share.md#share-from-instant-play`, `test/devices.md#run-settings`.

### For G11

- Run arguments file (devices.md#run-settings links nothing code-side): `.nowa/run.local`, one `flutter run` argument per line, a line starting with `#` is off (the switch on the **Run** page comments it in or out), read again before each run; Nowa adds `run.local` to the project's `.gitignore` (template and on open). The **Run** page header reads "flutter run arguments for device runs, from .nowa/run.local"; field hint `--dart-define-from-file=env/dev.json`. Local projects in the desktop app only (the file isn't synced for cloud projects). Refs `packages/core/lib/src/runner/run_args.dart:9-60`, `packages/core/lib/src/project/settings_service.dart:44-45`, `packages/core/lib/src/file_system/templates/common/gitignore_template.dart:16`, `packages/core/lib/src/plugin.dart:71-75`.

## Open questions

- **Videos show the Comment button.** Both 3.16.1 release videos show the Instant play top bar with a comment toggle (badge "2"), which 3.18.0 hides (decision 7). I used `3.16.1-select-edit.mp4` on `instant-play.md` because it shows the key steps (Select, outline, Details, AI pick) and the text never mentions comments. If that's too close to "documenting" comments, remove the `<video>` at `instant-play.md:83-85`.
- **Prototypes.** The what-plays menu always shows a **Prototypes** group ("No prototypes yet. Ask the AI for one.") and **New prototype with AI**, which opens the chat with "Make a clickable prototype of " typed in (`play_targets.dart:340-347`). I describe a prototype only as "a clickable flow on demo data" (from "N states · mock data" and "Describe a flow, the AI builds it on mock data"). Whether Design mode makes prototypes on its own is server-side and not checked.
- **The App entry in Instant play** says "Real build", but picking it in Instant play plays the home screen through the interpreter (`instant_play_host.dart:293-302`). I describe it as "your whole app". Worth a product look.
- **Upgrade on the out-of-memory screen** shows only where the app offers purchases (`kShowPurchaseUi`); I didn't add that caveat.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems: 0.
- `node scripts/check-videos.mjs`: validated 32 video embeds, 27 unique MP4 files.
- `python3 -I _rewrite/tools/audience-check.py docs/test`: 12 hits, all on `problems.md`, 11 as before. The one new hit (`problems.md:57`, "pubspec") is the Problems message itself, kept as shown (R3).
- Not run: `yarn build`. Nothing committed.

## Words (against `2e15707`)

`git diff --word-diff=porcelain 2e15707 -- <page>`, `grep -c '^+'` / `grep -c '^-'` (changed chunks), then words in those chunks:

| Page | `^+` / `^-` | Words added / removed | Page words before → after |
|---|---|---|---|
| `test/devices.md` | 42 / 36 | 295 / 175 (+120) | 2430 → 2550 |
| `test/index.md` | 25 / 26 | 105 / 54 (+51) | 758 → 809 |
| `test/instant-play.md` | 51 / 25 | 547 / 57 (+490) | 882 → 1372 |
| `test/problems.md` | 11 / 8 | 213 / 33 (+180) | 1877 → 2057 |
| `test/run.md` | 51 / 35 | 377 / 186 (+191) | 1489 → 1680 |
| `test/share.md` | 19 / 14 | 177 / 29 (+148) | 1887 → 2035 |

`instant-play.md` grows because decision 2 merges Instant play into it. Its reading text, without front matter and
media, is about 1,240 words. Removed screenshots (with long alt text) offset part of the growth on `run.md` and
`devices.md`.
