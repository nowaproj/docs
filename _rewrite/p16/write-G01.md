# Phase 16 writer log: G01 (Get started, home and guides)

Pages: `get-started/cloud-and-local.md`, `create-account.md`, `desktop-app.md`, `editor-tour.md`, `first-app.md`,
`mobile.md`, `playground.md`, `welcome.md`, `guides/ai-tips.md`, `complete-app.md`, `data-and-state-tips.md`,
`design-tips.md`, `index.md`, `ship-tips.md`, and the docs home `index.md`. Every label below was checked in
`/home/user/nowa-3180`. Line numbers are in the pages as they are now. Diff base: `2e15707` (the orchestrator's WIP
commits `a68cfa6` and `746904d` already hold part of this work).

Wording choice: decision 3 says "left side bar", but these pages and `_rewrite/glossary.md` say "sidebar" (206 uses
in the docs against 26), so I wrote "your avatar at the bottom of the left sidebar". Use one spelling across groups
if you want it consistent.

## Plan rows

| Page | Row | Done | How, where |
|---|---|---|---|
| cloud-and-local | 3-16#5 | yes | updated :27 (table) and :43: **Hot restart**, **Hot reload**, **Open in browser**, **Open on mobile**; the controls are "in the top bar" |
| create-account | 3-14-0#6 | no change needed | sign-up and reset already say 8 characters (:13, :24, :50). Sign-in doesn't check length, and the page doesn't claim it does |
| create-account | 3-16#10 | yes | updated :63: avatar at the bottom of the left sidebar → **Log out** |
| desktop-app | 3-14-0#87 | yes | updated :82: the dialog says about 2 GB. I dropped the per-OS sizes because I can't check them for Flutter 3.50.1. Removed the Linux "may look frozen" sentence (:85) |
| desktop-app | 3-14-1-to-3-15-0#75 | yes | updated :66: "Flutter isn't set up" under **Devices** in the **Run on** menu replaces **Local environment settings** (`run_target_menu.dart:89`, `run_button.dart:642`) |
| desktop-app | 3-16#10 | yes | updated :61: in a project, avatar at the bottom of the left sidebar → **Account settings** |
| desktop-app | 3-16#47 | yes | updated :59, :61-62, :64 (alt), :82, :91, :105: **Local setup**, **Editor settings**, **Account settings** (`account_settings.dart:41-42,125`). The page itself is still titled **Environment** (`local_setup.dart:78`) |
| desktop-app | 3-17#25 | yes | added to the new paragraph at :99: in a local project the status bar version turns amber; click it for **Local setup** (`nowa_ui/status_bar/status_bar.dart:115-185`) |
| desktop-app | 3-17#31 | yes | :82 "Nowa installs the same Flutter version it runs on" (`flutter_installer.dart:53-61`); :99 "outdated" means older than Nowa's (`environment_doctor.dart:39-46`); :104 for your own SDK, pick Nowa's version and read it from the status bar tooltip |
| desktop-app | 3-18#8 | yes | :99 one paragraph: **Update Flutter SDK** / "Flutter SDK is outdated", the dialog row reads **Outdated** with **Update** (`environment_setup_mapper.dart:68`, wizard `:566`), the same for a Nowa-installed **Android toolchain** with an older Java ("(NEW JDK 21)", `environment_doctor.dart:70`), and the amber status bar |
| editor-tour | 3-14-1-to-3-15-0#56 | yes | removed the **Outline** row from the sidebar table. Layout list item 5 (:16). The section is now "Details, Variables and the Outline {#details-and-variables}" (:68-84): docked panels, chips or header buttons, drag to widen (`board_workspace.dart`, `nboard_dock.dart`) |
| editor-tour | 3-16#6 | yes | :27 Back and Forward lead the top bar while the app plays (`top_bar_mapper.dart:44-49`, `play_hosts.dart:26-50`) |
| editor-tour | 3-16#8 | yes | :32 in the playground and for guests, **Run** opens Instant play and **Save** replaces **Deploy** (`top_bar_binding.dart:52-56,290`) |
| editor-tour | 3-16#9 | yes | removed callout 8 "Support button" and the overview screenshot. :13 says help, notifications and account are at the bottom of the sidebar. :49 lists the footer. :117 the **Help** menu: **Docs**, **Talk to an expert**, **Support**, **Shortcuts** (`side_bar.dart:296-330`) |
| editor-tour | 3-16#10 | yes | removed the Avatar, Bell and Gear top-bar rows. :12 main actions are now **Run** and **Deploy**. :118 account menu: **Project settings** (Ctrl/Cmd + ,), **Account settings**, **Log out**, and the signed-out gear (`side_bar.dart:400-500`) |
| editor-tour | 3-16#11 | yes | :118 project settings open in a popup. Removed "Click **Back** to return" and the old paragraph that compared the code mode and Settings **Back** with the history arrow |
| editor-tour | 3-16#12 | yes | :45 a **Data** row (6) with its **Api**, **Firestore** and **Supabase** tabs, which reopen on the last tab used (`data_panel.dart`, `panel.dart:30`), replaces the Api (7) and Supabase (8) rows |
| editor-tour | 3-16#17 | yes | removed the **Router** row. :47 one sentence: the Router opens from a screen's **Route Settings** in **Details** (`route_details.dart:134`) |
| editor-tour | 3-16#26 | yes | :72 board settings add **Language** for an app in several languages (`board_settings.dart:46-48`) |
| editor-tour | 3-16#50 | yes | :132 **Data Sources** → "The **Data** icon." (`onboarding_step.dart:100-104`). The **Project Settings** extra step needed no change |
| editor-tour | 3-17#25 | yes | :101 the version item: click for details, turns amber for a missing or old Flutter in a local project |
| editor-tour | 3-17#26 | yes | :107 the **Logs** filter, e.g. **App in Nowa**, **Local run** (`logs_panel.dart:113-137`, `logger_provider.dart:38-46`) |
| editor-tour | 3-18#3 | yes | :118 dropped **Packages** from the General pages. :41 the Library row adds "manage the packages your app uses" |
| first-app | 3-14-1-to-3-15-0#66 | yes | :42 "You should see" now describes the chat's summary line and **Suggested next steps** (`ai_chat_next_steps.dart`). Step 5 is now "## 5. Make it work {#5-make-it-real}" (:72-82): switch the chip to **Agent** and ask, or pick a **Suggested next steps** entry marked **Agent** (badge = mode label, `ai_chat_panel_mapper.dart:130`). Removed the screenshot |
| first-app | 3-16#5 | yes | :92 back arrow or <kbd>Esc</kbd> replaces **Back to board**. :93 **Open on mobile** (still the QR icon, `stage_run_controls.dart:270`) |
| mobile | 3-17#24 | yes | :42 on the free plan, **Thinking** and **Deep Thinking** show a lock in **Model** (`chips.dart:516-520`) |
| playground | 3-14-0#5 | yes | :39 quotes "This playground is too large to keep in your browser. Save it to your account to keep your changes." (`playground_manager.dart:60`) |
| playground | 3-16#8 | yes | :15 **Run** and **Save** at the top right. :17 **Run** opens Instant play. :19 "running the real app in the editor or on a device, sharing a link" replaces **Run** in the account-only list. :46 **Deploy** next to **Run** after saving |
| ai-tips | 3-14-0#2 | yes | :75 **Auto-approve tools (all connectors)**, in the menu of a connector's button once it's on (`ai_chat_field.dart:342-351,436`) |
| ai-tips | 3-17#24 | yes | :15 "(**Thinking** and **Deep Thinking** need a paid plan)" |
| complete-app | 3-14-1-to-3-15-0#66 | yes | :24 wait until the chat sums up what it built. :26 the **Suggested next steps** entry marked **Agent** replaces **Make it real**. Removed the screenshot |
| complete-app | 3-16#5 | yes | :127 **Open on mobile** |
| complete-app | 3-16#17 | yes | :72 "in the **Router** panel" removed (the link explains it). :116 select the screen, click **Open Router Editor** (route icon next to **Route Settings** in **Details**) |
| data-and-state-tips | 3-14-0#9 | yes | :62 open a query from the **Firestore** tab of the **Data** panel, then **Run Test**. Kept the Windows limit (`queries_builder.dart:110`). Removed the two "Nowa 3.13" pointers and the link to `#add-collections-and-queries` |
| ship-tips | 3-16#1 | yes | :3 description. :16 **Play** links "Play your app instantly". :17 new **Instant play** row (`instant-play.md#instant-play`) |
| ship-tips | 3-16#5 | yes | :19 **Open on mobile** |
| welcome | (decision 2) | yes | :21 **Play** is board play, and **Instant play** plays the whole app in place of the board |
| index.md (home) | 3-18#10 | n/a | That row (Markdown/Html widgets) is about `reference/widgets/index.md` (G14), not the home page. On the home page I fixed what was wrong instead: :114 help is **?** at the bottom of the left sidebar, then **Support** (3-16#9, gone-labels F4). :75 "Preview and test" card: "Play your app with no build". Removed the dead **Community** link (see Open questions) |
| guides/index, design-tips | none | read | guides/index needed no change. For design-tips, see "Found while reading" |

## Found while reading

- `cloud-and-local.md:52`: **Project Sync** opens from the account menu → **Project settings** → **Project Sync** (3-16#10).
- `desktop-app.md:91`: dropped "in Nowa 3.13". The Android screen still only opens while the toolchain is missing (`environment_setup_wizard.dart:629`, `environment_setup_mapper.dart:116`).
- `editor-tour.md:64`: a new toolbar row for the zoom level and its menu (3-14-1-to-3-15-0#1, `board_toolbar.dart:205-237`).
- `editor-tour.md:32`: the **Run** row names the **Run on** targets, including Instant play (3-16#1).
- `first-app.md:5`: keywords. "Instant Play" → **Play**, added "Agent mode". I kept "Make it real" as an old name people may search for (R7).
- `first-app.md:24-25`: the chip shows the mode and the level ("such as **Design · Thinking**"). On the free plan it shows **Instant**, because `dashboard_page.dart:57` clamps the level. Thinking and Deep Thinking need a paid plan (3-17#24).
- `first-app.md:48`: the **Outline** is opened at the top left of the board, not from the sidebar (3-14-1-to-3-15-0#56).
- `playground.md:19`: the code check now says to sign in and save first, no longer "Unauthorized" (3-14-0#69, `problems_panel.dart:135-139`). "pages in **Settings**" → "pages in project settings".
- `ai-tips.md:74`: connectors stay on for the project on this device while their account is connected (3-14-1-to-3-15-0#68, `mcp_manager.dart:52-60`). The old text said they switch off when you reopen.
- `ai-tips.md:81`: the **Writing code** cards are gone. The chat sums up the run in one line: click it for every step, and **Open** on a change (3-14-1-to-3-15-0#65, `chat_activity.dart:306-313`).
- `complete-app.md:41-62, 95-96`: Supabase is a tab of **Data** (**Data** → **Supabase** → **Connect**). Other labels: **Auth** (was Authentication), **More** (⋯) → **Tables**, **Testing as** (no colon), **+** (**Add query**) → **Query Templates** (3-16#12, 3-16#13, `supabase_panel.dart`, `sb_add_function_dialog.dart:76`).
- `complete-app.md:135-139`: **Project settings** replaces **Settings** for **Project Details**, **Permissions** and **Deployment** (3-16#10).
- `data-and-state-tips.md:60`: Supabase testing happens in the **Supabase** tab of the **Data** panel.
- `design-tips.md:19`: "**Text Styles** lists their text styles in groups" → "the **Text style** picker gives each extension's text styles a tab of their own" (3-14-1-to-3-15-0#59, `text_style_picker.dart:71`). The color picker's extension tabs next to **Material** are still right (`color_fields.dart:770-774`).
- `ship-tips.md:20,22`: the share row covers **Share preview** and Instant play's **Share** (3-16#4), and the accuracy note covers **Play** and **Instant play** (same interpreter).
- `ship-tips.md:44`: **Pull backend files** is in the **More** (⋯) menu of the **Supabase** tab (3-16#13).
- `ship-tips.md:66-67`: **Project settings** → **Project Details** / **Permissions**.
- `ship-tips.md:68`: Google Pay. Removed "ask Nowa AI to switch Google Pay to production" and "each deploy puts the test setting back". With live keys, Google Pay uses Google's real environment by itself once Google has approved the app (3-14-0#23, `stripe_supabase_service.dart:861`). This matches G07's `stripe.md:75,162`.

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| `get-started/editor-tour.md` (was at :10, **removed**) | `/img/docs/get-started/get-started-editor-tour-1.png` | 3.13 layout: gear in the top bar; sidebar Outline, Api, Supabase and Router icons; round **?** at the bottom right. Retake the whole editor with callouts 1-7. The top bar has **Run** and **Deploy**. The sidebar has Assistant, Library, Themes, Search, Git and Data, with Fullscreen, ?, the bell and the avatar at the bottom. The board shows the Outline chip at the top left and Details/Variables at the top right. Then put the image back under the intro |
| `get-started/first-app.md` (step 5, **removed**) | `/img/docs/get-started/get-started-first-app-2.png` | Shows the removed **Your app design is complete** card. Retake: the editor after a Design run, with **Suggested next steps** above the chat field (an entry with the **Agent** badge) |
| `guides/complete-app.md` (step 1, **removed**) | `/img/docs/guides/guides-complete-app-1.png` | Same removed card. Retake: Recipe Box after the Design run, with the chat's summary line and **Suggested next steps** |
| `get-started/playground.md:25` (kept) | `/img/docs/get-started/get-started-playground-1.png` | The starting-point menu is still right. But the top bar shows the gear and only **Save**, and 3.18 shows **Run** then **Save** with no gear. The sidebar also shows the old Outline, Api and Supabase icons. The alt text says "the Save button at the top right is highlighted" |
| `get-started/desktop-app.md:31` (kept, cosmetic) | `/img/docs/get-started/get-started-desktop-app-1.png` | The dialog reads "Download Nowa version: 3.13.0". Nothing else changed |

No release-notes media was a good fit for the removed images. `3.15.0-ai-activity-line` shows an Agent request, not
the end of a Design run.

## For other groups

- **G13** (`account/help.md:66`, and "community" in its keywords): `community.nowa.dev` has no DNS record. `getent
  hosts` returns nothing for it while `nowa.dev`, `www.`, `docs.` and `app.nowa.dev` resolve, and the proxy answers
  502. Nowa 3.18 no longer links it anywhere (its help links are Discord, YouTube and team@nowa.dev:
  `completion_dialog.dart:19-20,58`, `support_panel.dart:67`). I removed it from the home page. Suggest deleting
  the bullet "- The [community forum](https://community.nowa.dev/) for questions and answers." at help.md:66.
- **G08** (`test/instant-play.md`): my pages link `#instant-play` (editor-tour.md:32, playground.md:17,
  ship-tips.md:17) and `#placeholders-on-the-board-real-values-in-play` (data-and-state-tips.md:73). Please keep both
  anchors. FYI: register row 3-14-0#68 says the warning and info counts open **Logs**. In 3.18 one tap target wraps
  all three counts and opens **Problems** (`nowa_ui/status_bar/status_log.dart:22-35`), so `test/problems.md:12` is
  right as it stands.
- **For G11:** nothing.

## Open questions

1. **Flutter version number.** `desktop-app.md` says "the Flutter version Nowa runs on" and points to the status bar
   for the exact number. It doesn't write 3.50.1, so the page won't go stale with the next release. Add "(3.50.1 for
   Nowa 3.18)" if you'd rather name it.
2. **Suggested next steps "often appear"** (first-app.md:42). The Design agent has the tool, but calling it is
   optional (`next_steps_tool.dart`, "Offer the user 1-3 optional shortcuts"), so I didn't promise it.
3. Where purchases are hidden, the locked levels' tooltip reads "Not available on your account", not "Needs a paid
   plan" (`mode_menu.dart:68`). I didn't document that case.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0.
- `node scripts/check-videos.mjs`: OK (32 embeds, 27 files).
- `audience-check.py` on all 15 pages: one hit, `complete-app.md:73` `SupabaseService`. It was already there at
  `2e15707` (a Circuit search term the reader types), so it isn't new.

## Words (`git diff --word-diff=porcelain 2e15707 -- <page>`: `^+` / `^-` counts; page words before → after)

| Page | + | - | words |
|---|---|---|---|
| get-started/cloud-and-local.md | 11 | 10 | 1031 → 1048 |
| get-started/create-account.md | 3 | 3 | 849 → 853 |
| get-started/desktop-app.md | 20 | 21 | 1748 → 1812 |
| get-started/editor-tour.md | 56 | 50 | 2298 → 2417 (the removed screenshot alt was ~55 of the old words) |
| get-started/first-app.md | 23 | 25 | 1674 → 1691 |
| get-started/mobile.md | 1 | 0 | 811 → 827 |
| get-started/playground.md | 10 | 10 | 787 → 842 |
| get-started/welcome.md | 1 | 1 | 1202 → 1212 |
| guides/ai-tips.md | 11 | 10 | 1331 → 1366 |
| guides/complete-app.md | 29 | 26 | 2452 → 2440 |
| guides/data-and-state-tips.md | 4 | 2 | 1325 → 1322 |
| guides/design-tips.md | 3 | 2 | 1275 → 1281 |
| guides/index.md | 0 | 0 | 723 → 723 |
| guides/ship-tips.md | 22 | 18 | 1271 → 1315 |
| index.md | 2 | 5 | 476 → 479 |
