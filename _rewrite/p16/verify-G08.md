# Phase 16 verification: G08 (Test)

Verifier, not the writer. Pages: `docs/test/instant-play.md`, `docs/test/index.md`, `docs/test/run.md`,
`docs/test/devices.md`, `docs/test/share.md`, `docs/test/problems.md`. Diffed against `origin/main` (the WIP commits
`a68cfa6`, `746904d` hold the writer's edits; my fixes are uncommitted on top). Code paths are relative to
`/home/user/nowa-3180`.

## What I checked

- **Plan rows.** Every G08 row in `PLAN.md` (decision 2; 3-14-0#26, #68, #69, #70, #88, #98; 3-14-1-to-3-15-0#73,
  #74, #75; 3-16#1, #2, #4, #5, #7, #8, #10, #37; 3-17#8, #26, #29, #33, #43; 3-18#1, #3, #7, #14) is done. 3-14-0#68
  "no change" is right: the three counts open **Problems**, the latest line opens **Logs**, errors come from Problems
  and warnings and infos from the logs (`packages/nowa_ui/lib/src/status_bar/status_log.dart:22-48`,
  `lib/status_bar.dart:115,205-207`).
- **Every changed line against 3.18.0:**
  - **Run on menu** (`packages/nowa_ui/lib/src/run/run_target_menu.dart:31-160`, `lib/project/run/run_target_mapper.dart`):
    group **Run on** with **Instant play** first, then **Embedded preview**, each with **Hide** while open; **Devices**
    (sentence case), **Start an emulator**, **Local cache** (row opens the folder, two hover buttons **Clear the local
    cache**, **Re-download everything and run again**), footer **Run settings** (local projects, not on web). In the web
    app **Devices** still shows **iOS & Android devices** · "Download the desktop app" (`:67-83`): kept on run.md and
    devices.md. "Flutter isn't set up" opens **Local setup** (`run_button.dart:642`). "Couldn't list emulators. Reopen
    this menu to try again." (`:114`); the menu refetches on open. Default target is the Embedded preview
    (`packages/core/lib/src/panels/panel.dart:87`).
  - **Instant play** (`lib/project/run/play_hosts.dart:14-50`, `run_button.dart:176-224`,
    `packages/nowa_ui/lib/src/run/stage_run_controls.dart:9-242`, `lib/project/run/stage_run_mapper.dart`): frame menu
    **Play on** with **Phone**, **Tablet**, **Desktop**, **Full screen** (the Embedded preview has no Desktop); what-plays
    pill opens **Prototypes** / **Screens** / **App** and **New prototype with AI**, which types "Make a clickable
    prototype of " into the chat (`play_target_menu.dart`, `play_targets.dart:224-347`); right side **Start over**,
    **Share**, **Run target**. Opens on the board selection, else what was picked last (`instant_play_host.dart:285-302`).
    Edits restart it after 400 ms; **Start over** also resets the scope's values (`play_view.dart:129-157`). Back and
    Forward in the top bar (`top_bar.dart:297-303`). Playground and guests get **Run** that only opens Instant play, and
    **Save** instead of Deploy (`top_bar_binding.dart:50-56,288-293`; guests = public projects opened by non-members,
    `project_provider.dart:1100-1116`).
  - **Select, V, Shift, Esc** (`packages/nowa_ui/lib/src/instant_play/instant_play.dart:84-110,280-392`,
    `instant_play_layer.dart:43-66`, `instant_play_overlay.dart:11-16`): icon toggle with tooltip "Select, to edit it or
    ask the AI about it · Shift adds", <kbd>V</kbd> toggles, <kbd>Esc</kbd> goes back to using the app, <kbd>Shift</kbd>
    (or <kbd>Ctrl</kbd>/<kbd>Cmd</kbd>) adds; the overlay draws the box and size; the **Details** dock shows once
    something is picked and starts closed (`nboard_dock.dart:20`); the AI gets picks only while Select is on
    (`instant_play_host.dart:253-256`). The Comment tool only shows behind a debug flag: nothing about it on the pages.
  - **Hot reload / Hot restart**: Embedded preview one restart button, **Hot reload** (local) or **Hot restart** (cloud),
    <kbd>Shift</kbd> + <kbd>R</kbd>, <kbd>Esc</kbd> back, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>F</kbd> full screen
    (`stage_run_mapper.dart:10-20`, `packages/nowa_run/lib/src/actions/actions_setup.dart:18-22`). Device run: **Stop**,
    bolt **Hot reload**, circular arrow **Hot restart**, **Run target**; a failed reload turns **Hot restart** red with
    the reason in its tooltip (`device_run_controls.dart:143-240`); changed run arguments or pubspec call
    `needsNewRun` (`local_build_manager.dart:93-97`, `run_args.dart:56`).
  - **Logs source filter**: tooltip **Show: All sources**; **App in Nowa**, **Nowa Run**, **Local run**,
    **Web publish**, **Nowa** (`logger_provider.dart:38-52`, `logs_panel.dart:112-137`); the floating **Log** panel has
    the same filter (`logs_panel.dart:10-33`); Console Logs tab order **Pub get**, filter, **Clear**
    (`logs_and_errors_panel.dart:30-46`); Instant play logs as **App in Nowa** (`instant_play_session.dart:47`).
  - **Memory screen**: "Your app needs more memory"; free plan **Upgrade** + **Retry** (only with `kShowPurchaseUi`),
    otherwise **Retry** + **Report issue**; crash goes to "The app preview failed to start"
    (`packages/nowa_run/lib/src/ui/nowa_run_error_actions.dart:40-160`, `nowa_run_service.dart:118-136`).
  - **Share from Instant play**: tooltip "Share · Opens for project members" / "Opens for anyone" / "Sync the project
    to the cloud to share it" / "Save your app to share it", then "Link copied"; link `/preview/<id>?view=chat&screen=…`;
    viewers get the frame menu, the what-plays menu and **Start over** (`instant_play_session.dart:81-134`,
    `lib/router.dart:158-173,328-341`, `instant_play_host.dart:28-32,90-146`).
  - **Run settings**: footer **Run settings** opens the **Run** project-settings page ("flutter run arguments for device
    runs, from .nowa/run.local"), one switch per line above the text field, hint `--dart-define-from-file=env/dev.json`,
    "Runs with …" tooltip on the device **Run** button (`run_settings_page.dart:13,87`,
    `packages/nowa_ui/lib/src/run_settings/run_settings.dart`, `device_run_controls.dart:118-126`).
  - **Problems**: **Languages** group (`l10n_service.dart:665`), failed-to-load row with **Fix**, the "source Nowa does
    not load" message (`package_service.dart:812-837`), `NFlex` and `moved out of nowa_runtime` rows and the
    **Update for Flutter 3.50.1** card (`block_problems.dart:307-323,497-534`, `material_ui_update.dart:386`), playground
    message "Code analysis is not available for this project" + "Sign in and save your project to run a code check."
    (`problems_panel.dart:135-139`, `problems.dart:249-252`), **Open Router Editor** (`route_details.dart:134`).
  - **Other**: Android dialog **Your Android files need updating** with **Update** / **Cancel**
    (`android_files.dart:45-74`, `run_preflight.dart:39-43`); **Local setup** in account settings
    (`account_settings.dart:125`, `side_bar.dart:483-491`); "Single Screen Preview" only without a route
    (`play_mode_warning.dart:43-52`); `viewport-fit=cover` (`web/index.html:21-23`); Linux pane **Open in Browser**,
    QR popup "Scan the QR" / "Open In Browser", **Start App**, "Restart failed — showing the previous version" all still
    in the code.
- **Read each page top to bottom** for things the plan and writer missed (one found, on share.md, below). Gone-labels
  list: none of its four G08 rows is left; no "Instant Play", "Back to board", "DEVICES", "Open on Mobile", gear or
  **Settings** → **Packages** on G08 pages.
- **Constraints.** Updated in place, no duplicate sections, no "now/new"/version wording in added text (only UI labels
  and Problems messages, R3). Anchors kept: `#know-what-instant-play-cant-show`, `#instant-play-or-run`,
  `#read-the-logs`, `#choose-where-to-run`, `#fix-a-preview-that-wont-start`; new `#instant-play`,
  `#edit-while-it-plays`, `#share-from-instant-play`, `#run-settings` are linked from other pages and resolve.
- **Checks.** `python3 -I _rewrite/tools/site-checks.py`: problems: 0. `node scripts/check-videos.mjs`: 31 video
  embeds, 27 unique MP4 files (one embed fewer: the release video I removed; the file is still used by What's new).
  `python3 -I _rewrite/tools/audience-check.py docs/test`: 12 hits, all on `problems.md`, all Problems messages shown
  as is (R3), same as the writer reported.

## Changes I made

### `test/instant-play.md` (orchestrator decisions 1 and 2, plus tightening)

- − The `<video>` with `/videos/whats-new/3.16.1-select-edit.mp4` (it shows the Comment button 3.18.0 hides; decision
  7). The Select text stays.
- ~ Description shortened; keywords: dropped the duplicate `play-while-edit` and `select while playing`, `start over`
  (both are on the page).
- ~ Intro sentence and the **Instant play** bullet tightened.
- − Play a screen, step 3: "While an item plays, scrolling over it scrolls your app, not the board." (the **This screen
  is capturing scroll** row says it).
- ~ Step 4, the play-controls sentence, the board-size sentence (link text now "resize it first"), **Play any widget**
  (the gating sentence merged in), and the keyboard sentence under **Switch to another item**, each said in fewer words.
- ~ Instant play intro: "The side panel stays beside it, so Nowa AI is one click away" folded into "with Nowa AI
  still at your side".
- ~ Step 1 "Your app starts in a second" → "at once" (it waits for the project's packages first,
  `instant_play_host.dart:156-226`; "a second" isn't a promise the code makes).
- − "In the playground and in templates, **Run** always opens it." (`run.md`'s note and `index.md`'s playground row
  already say it).
- ~ Control table: "What plays (its name)" (the pill names a prototype or a screen); **Start over** "Starts your app
  again from the beginning, with its data reset."
- − Edit steps, step 3: "Your app shows each change as you make it." (an edit restarts what plays,
  `play_view.dart:129-135`, which the sentence under the table already says).
- ~ The Nowa AI sentence, the first paragraph of "Know what Play can't show" and the hand-written-code bullet
  tightened.
- − "These placeholders are only there to help you design." ~ The **Play** paragraph after it shortened.
- Words: 1,372 → 1,208 (`wc -w`, front matter and alt text included; about 1,090 reading words). `origin/main` 882.

### `test/run.md`

- − "One target runs at a time." Not true: hiding the Embedded preview or switching to Instant play or a device leaves
  the preview session running in the background (`play_hosts.dart:14-20` only sets `runOverlayOpen = false`;
  `nowa_run_actions.dart:16-22`; step 5 of the page says so). The sentence before it already says **Run** acts on the
  target picked last.
- ~ Devices row: "In the web app, **Devices** shows" → "The web app shows **iOS & Android devices** with "Download the
  desktop app" instead" (row kept, `run_target_menu.dart:67-83`).
- ~ Note: "build and run it for real" → "run it for real". Toolbar intro: "the size menu … the preview's own buttons"
  → "its size menu … its own buttons".
- ~ Memory row: "Your app used more memory than your plan's preview has. The app itself is fine." / "Click **Retry**.
  On a free plan, **Upgrade** gets you a bigger preview. On a paid plan, click **Report issue** if it keeps happening."
  Same facts, fewer words (`nowa_run_error_actions.dart:118-148`).
- ~ The five-row log-source table became one sentence after the steps ("The filter's sources are …"), joined with the
  **Log** panel sentence. Same labels and meanings (`logger_provider.dart:38-46`).
- Words: 1,680 → 1,627. `origin/main` 1,489.

### `test/share.md`

- ~ **Found while reading**: "Visitors … **Run** and **Deploy** aren't available to them" was wrong for 3.18.0.
  Visitors of a public project link get **Run**, which plays the app with Instant play, and **Save** where
  **Deploy** would be. Now "**Run** plays the app with [Instant play](instant-play.md#instant-play), and **Deploy**
  isn't there." (`lib/project/top_bar_binding.dart:50-56,288-293`; `GuestProject` registers `SandboxSession`,
  `packages/core/lib/src/providers/project_provider.dart:1100-1116`; `lib/sandbox/sandbox_save.dart:34`.)
- − Bullet "Let people review your screens and flows without installing anything." (repeats the intro and the client
  bullet).
- ~ "Share from Instant play" tightened: tooltip text kept; "The same switch as above decides"; viewers get "your app
  on its own, on what you were playing, with menus to change its size and what plays, and **Start over**".
- Words: 2,035 → 2,012. `origin/main` 1,887.

### `test/problems.md`

- ~ Failed-to-load row: "If it still fails, [try another version](../code/packages.md#change-a-version). **Run**
  shows whether the real app still builds."
- ~ Moved-out row: the Flutter update link moved inline ("which needs [the Flutter update](../code/packages.md#flutter-update)
  first. **Fix** opens its **Update for Flutter 3.50.1** card."); the trailing "See …" removed.
- ~ Source bullet: "and the board can't draw" → "so the board can't draw".
- Words: 2,057 → 2,043. `origin/main` 1,877. The rest of the growth is two new one-click rows, the "source Nowa does
  not load" message and the playground sentence, all plan rows; I kept them.

### `test/devices.md`

- ~ Run arguments: the switches are a list above the text field, one per argument, not "next to each one" in the field
  (`packages/nowa_ui/lib/src/run_settings/run_settings.dart:23-36`). Now "On the **Run** page of your project settings,
  type one argument per line. Each one gets a switch to turn it on or off, and the list stays on your computer, out of
  Git." Second paragraph: hover **Run**; **Hot restart** turns red.
- ~ Android files paragraph: "too old for Flutter, Nowa asks first, on a phone or an emulator: **Your Android files
  need updating**" (the separate emulator sentence folded in).
- Words: 2,550 → 2,536. `origin/main` 2,430.

### `test/index.md`

- No change. Checked: names table, "Play or Run?" (`{#instant-play-or-run}` kept), playground row, section table.
  809 words (`origin/main` 758).

## Couldn't confirm

- **Server-side**: memory amounts (left out of the page on purpose), and whether templates always open as guest
  projects (the code comment says "the playground and templates"; templates open through `/redirect-to-project/<id>`,
  which a non-member opens as a `GuestProject`, `lib/project/project_page.dart:440`).
- **"Your app starts at once"** in Instant play is the page's own wording for interpreted play; the first open waits
  for the project's packages to load (`instant_play_host.dart:157,217-226`), with a loading spinner.

## Open questions

- **Upgrade on the memory screen** only shows where the app offers purchases (`kShowPurchaseUi`); elsewhere a free plan
  sees **Retry** and **Report issue**. Not added (same call as the writer).
- **The App entry in Instant play** reads "Real build" but plays the home screen interpreted
  (`instant_play_host.dart:293-302`); the page says "your whole app". Product question, carried over from the writer.
- **Release video**: `whats-new` still uses `3.16.1-select-edit.mp4`; nothing for docs pages to do. A fresh capture of
  Select in Instant play without the Comment toggle would be a good fit for `instant-play.md#edit-while-it-plays` later.
- **Screenshots to retake** (from the writer's list, still valid): `test-run-1.png` and `test-devices-1.png` were removed
  and would be worth recapturing; `test-problems-1.png` and the board Play video show older chrome (low priority).
