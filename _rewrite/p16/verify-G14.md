# Phase 16 verify log: G14 (Reference: shortcuts, glossary, widgets)

Verifier, not the writer. Read `P16-VERIFY.md`, `P16-BRIEF.md`, `P16-WRITE.md`, the G14 row of `PLAN.md` and
`write-G14.md`. Diffed every G14 page against `origin/main` and checked each changed line in `/home/user/nowa-3180`
(`e649485ea`). Line refs below are the 3.18.0 code.

## What I checked

### Plan rows

Every UPDATE/ADD row in G14's plan cell is done (3-16#1, #5, #6, #9, #10, #12, #17; 3-18#4, #10, #11, #12, #13;
3-14-0#37, #40, #41, #51, #61, #63; 3-14-1-to-3-15-0#2, #3, #6, #37, #42, #43, #47, #56; 3-17#32). `reference/index.md`
needs nothing. No duplicate sections, no "now/new" or version wording added (the `now` hits left are in the Renamed
table, where they belong), headings and `{#id}` / `<Anchor>` ids are unchanged. The one heading removed,
`### Length rules in Nowa 3.13` (forms.md), has no inbound links in the docs or the app.

### Shortcuts: every added or changed key, found in the code

| Doc row | 3.18.0 binding |
|---|---|
| Sheet has six groups: General, Zoom, Tab Actions, Widgets, Designer, Layers | `core/widgets/shortcuts_cheat_sheet.dart:21-71` |
| Sheet opens from **?** (**Help**) → **Shortcuts** | `nowa_ui/side_bar/side_bar.dart:290-336` (tooltip `Help`, icon `Icons.question_mark` via `NIcons.support`) |
| Ctrl/Cmd + , opens **Project settings** | `lib/setup_general_actions.dart:33`, `lib/project/panels/panel_actions.dart:46-57`; account panel label `side_bar.dart:479-485` |
| Ctrl/Cmd + B off in code mode and while the app plays | `panel_actions.dart:40` (`!isCodeMode && !runOverlayOpen`); during Instant play the top bar is `TopBarLeading.run` with no Boards chip, so the key does nothing (`nowa_ui/top_bar/top_bar.dart:93-102`) |
| Ctrl/Cmd + K works with the Library focused | `lib/project/panels/library_panel/library_host.dart:455-457` |
| Enter / Shift + Enter / Esc layer keys | `designer/actions/navigation_actions.dart:21-24`, `selection_manager.dart:160-185` (Enter edits a single Text, Esc clears at the top) |
| Zoom + (or =), -, Shift + 1, F or Shift + 2, Shift + 0 | `navigation_actions.dart:11-20`, `designer_setup.dart:28` |
| Add auto layout Shift + A, Remove auto layout Shift + Alt + A | `designer_setup.dart:70-71`; labels `menus/widget_context_menu.dart:54-56`; Remove turns the Row/Column into a Stack, children in place (`design/auto_layout_design.dart:60`) |
| Align Alt + A/H/D, W/V/S; distribute Alt + Shift + H/V; flip Shift + H/V | `designer_setup.dart:60-69`; note under the table matches `design/arrange_design.dart:9-25` (free widgets only; one widget aligns in its holder; distribute needs 3+) |
| Alt rounds one corner, Shift turns in 15° steps, Alt / Alt + Shift on a padding | `controls/radius_control.dart:12,321`, `controls/rotation_control.dart:11,148`, `controls/padding_control.dart:11-12` |
| Ctrl/Cmd + F sets the **Full screen** frame; Esc leaves the Embedded preview, app keeps running; Shift + R restarts | `nowa_run/actions/actions_setup.dart:18-22`, `nowa_run_actions.dart:17-45`; label `nowa_ui/run/stage_run_controls.dart:13` |
| **Hot reload** / **Hot restart** labels | `lib/project/run/stage_run_mapper.dart:13`, `nowa_ui/run/device_run_controls.dart:192-235` |
| V / Esc in Instant play | `nowa_ui/instant_play/instant_play.dart:353-372` |
| Library search: typed key appends to the search | `nowa_ui/library/library_panel.dart:638-646` |
| View only: zoom keys are designer keys, off for viewers | `designer_setup.dart:152,171`; `setup_general_actions.dart:66-71` |
| `/` on the board not documented | right: `FocusAiChatAction` bumps `AiManager.chatFocusRequest`, which nothing listens to (`ai/ai_manager.dart:60-62`) |

Also re-read the unchanged rows against 3.18.0 (sidebar panel order `lib/project/side_bar_mapper.dart:10-17`, **Open
Router Editor** / **Route Settings** `designer/details/route_details.dart:124-134`, board **Play** `panels/canvas_titles.dart:360`,
chat keys `ai/ui/chat_field/ai_chat_field.dart:57-90`). All still true.

### Widgets

- **Video Player**: needs a package (file + `video_player`), Play / Instant play play it on web and macOS, Windows/Linux
  show "Plays on macOS, iOS, Android and the web", asset videos "Asset videos play in the running app", board "Designer
  mode" (`core/interpreter/declaration_info/widget_info.dart:407-470`). Correct.
- **Html**: the field label is **Html**, not **Data**. `HtmlWidget`'s text is its positional parameter `html`
  (`core/interpreter/packages/source/package_stubs.dart:101-106`), and `BFHtml` asks for slot `0`
  (`designer/details/widget_fields.dart:403-424`), whose label is the parameter name through `camelCaseToSpaces()`
  (`core/fields/block_field.dart:214-219`, `core/utils.dart:78-79`) → "Html". Only an old flutter_html `Html` shows
  **Data** + **Shrink Wrap**. The writer's "its **Html** field" is right; the register (3-18#10) was wrong.
- **Markdown**: **Data** and **Shrink Wrap** only (`widget_fields.dart:427-442`), inserted with `selectable: false,
  shrinkWrap: true` (`widgets_to_add.dart:911-924`). Correct.
- **YouTube Player**: **Video Id**, **Auto Play**, **Start Seconds**, **End Seconds**, **Params** (`youtube_player_library.dart:592-611`),
  Params defaults (`:1543-1574`), player **Aspect Ratio** 16:9 and **Auto Hide Duration** 3 s (`:2146-2185`). I
  downloaded `youtube_player_flutter` 10.0.2 (the version Nowa adds, `core/interpreter/packages/dart_package.dart:156-159`)
  to check what the settings do: `lib/src/widgets/youtube_player.dart:145-155` overrides **Show Controls** and **Show
  Fullscreen Button** (off the web: YouTube's controls always hidden, the package draws its own with a fullscreen
  button; on the web: fullscreen button always on). **Auto Hide Duration** is how long that custom overlay stays after
  the last touch, ignored while paused or buffering, and unused on the web. See fixes.
- **Web View**: package, Play on web/macOS, a button that opens the browser on Windows/Linux in Nowa and in the app
  (`core/web_view/preview_web_view_io.dart:25-70`, `project_web_view.dart:54-55`). Correct.
- **Pin Code Field**: **Pin Controller**, **Pin Code Length** 1-6, **Pin Theme** fields incl. **Fill Color**,
  **Focused/Filled/Error Fill Color** (`core/fields/pin_code_fileds.dart:24-141`, `widgets_to_add.dart:743-754`); the Form
  section lists only `TextFormField`, `DropdownButtonFormField`, `MaterialPinFormField` (`core/fields/form_fields.dart:13-21`),
  so a new Pin Code Field gets no row. Correct.
- **Validators**: **Must match** / **Must equal** / "Values do not match", **Min** / **max**, each kind once, only
  **Required** without a title (`core/fields/form_validator.dart:40-125,207-300`). Correct.
- Library: **Show packages** tooltip and box icon (`library_panel.dart:818-823`), Flutter node with Nowa's categories
  (`core/library/library_service.dart:430-465`, `widgets_to_add.dart:96-99`), **Assets** group (`library_panel.dart:255,305-312`).
  Widget count still 45. Lists `2 of 3` label (`designer/design_experience/canvas_overlay_host.dart:364-375`). Scaffold
  parts go to their slot (`drag_rule.dart:388-400`, `move_tool.dart:402-447`). All correct.

### Glossary rows

Checked: Data panel tabs (`lib/project/panels/data_panel.dart:16`, `data/firebase/firebase_plugin.dart:38-44`,
`data/supabase/supabase_plugin.dart:24`), **Run on** / **Instant play** / **Embedded preview** (`nowa_ui/run/run_target_menu.dart:33-59`),
**Run** (`lib/project/run/run_button.dart:211`), Outline top-left dock, closed at first (`nowa_ui/project/board_workspace.dart:44-58`,
`components/nboard_dock.dart:20`), Support from **?** → **Support** and the round **?** on the dashboard
(`side_bar.dart:303-310`, `nowa_ui/dashboard/dashboard.dart:44-51`), **Project settings** in the avatar menu, Firebase
under **Integrations** (`data/firebase/firebase_settings.dart:15,29`), Settings → **Packages** gone (`core/settings/` has
no packages page), board item **Open in new tab** (`canvas_titles.dart:383`), **Share preview** (`play_mode/play_mode.dart:522`).

**External agent.** The 3.18.0 client shows **Connect External Agent** when the billing grants hold an active
`external_agent` grant: `canConnectAgent: _billing.isInitialized && _billing.hasGrantSync(EntitlementKeys.externalAgent)`
(`ai/ui/chat_panel/ai_chat_panel.dart:239-241`, menu `nowa_ui/ai_chat/ai_panel_header.dart:94-97`). The MCP server opens
and closes on the same grant, "the plan's `external_agent` grant" (`ai/mcp/external_agent_access.dart:10,88`), and the
dialog shows the plan's remaining calls (`ai/ui/mcp_connect_dialog.dart:109-132`). The entry also shows in the web app,
where it points to the desktop app (`ai_chat_panel.dart:244-254`). Nothing in the client limits it to "a few accounts":
which plans carry the grant is decided on the server, which this session can't read. So the glossary now says
"if your plan includes it", matching `ai/index.md:18` and the changelog (`change-log.md:80`).

## Changes I made

`reference/glossary.md`
- ~ External agent: "Desktop app, open to a few accounts for now" → "Desktop app, if your plan includes it" (client
  gating above; "a few accounts" can't be confirmed in the code).
- ~ Data panel: shortened to "The sidebar panel with the **Api**, **Firestore** and **Supabase** tabs, where you connect
  REST APIs and work with your databases." (size).
- − Instant play: dropped "**Select** a widget there to edit it or ask Nowa AI about it, or **Share** a link." (a
  definition doesn't need the feature list; `test/instant-play.md` has it).
- ~ Library: folded the appended sentence into the definition: "…models and more, and your assets. **Show packages**
  lists Nowa's built-in widgets and your packages." (said the same thing twice).
- − Play: dropped "instantly" (size).
- ~ Project settings and the Renamed "Settings gear" row: "the account menu (your avatar …)" → "your avatar at the
  bottom of the left side bar" (size; the avatar button's tooltip is **Account**, `side_bar.dart:433`).
- − Run: dropped "(your real, compiled app inside Nowa)", which repeats the Embedded preview row.

`reference/widgets/media.md`
- ~ Intro: "Most take … assets. Most need a package, and a few show…" → "Most take … assets, and most need a package.
  A few show…" (two "Most" sentences in a row).
- − YouTube table row **Show Controls**, **Show Fullscreen Button**: the player overrides both
  (`youtube_player_flutter` 10.0.2 `youtube_player.dart:145-155`), so the row promised settings that don't do what it said.
- ~ YouTube: cut **Auto Hide Duration** (only the phone/desktop custom controls use it, not the web; not something users
  need) and said instead "The player comes with its own controls, including a fullscreen button." (true on every platform
  by default).

`reference/shortcuts.md`
- ~ Mouse row "Drag a padding on two opposite sides, or on all four" → "Drag two opposite paddings at once, or all four"
  (clearer; `padding_control.dart:11-12`).

No changes needed on `reference/index.md`, `widgets/forms.md`, `widgets/index.md`, `widgets/lists.md`,
`widgets/navigation.md`.

## Size (words, `origin/main` → now)

| Page | Before | After |
|---|---|---|
| reference/glossary.md | 5059 | 5222 (writer 5268) |
| reference/shortcuts.md | 3352 | 3519 (writer 3521) |
| reference/widgets/media.md | 2657 | 2377 (writer 2408) |
| reference/widgets/forms.md | 2143 | 2068 |
| reference/widgets/index.md | 2854 | 2835 |
| reference/widgets/lists.md | 2379 | 2394 |
| reference/widgets/navigation.md | 2043 | 2016 |
| reference/index.md | 343 | 343 |

Shortcuts stays +167: every added row is a real 3.18.0 key with no other home (layer keys, zoom keys, auto layout,
align, distribute, flip, three handle modifiers, Esc in the preview), and most are on the in-app sheet. Glossary stays
+163 for the **Data panel** and **Play** rows, the Router's new place, the **Run on** targets and two Renamed rows,
all needed.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 MP4s, OK.
`audience-check.py` on the 8 pages: 4 hits, all pre-existing (glossary `pubspec` ×3, navigation ×1). No anchors changed.

## Couldn't confirm

- Which plans include `external_agent` calls, and whether only "a few accounts" have it: server-side.

## For the orchestrator

- **`ai/external-agent.md:14`** (G02) still says "It's open to a few accounts for now: to get access, email
  `team@nowa.dev` and the Nowa team will set you up." The 3.18.0 client only checks the plan's `external_agent` grant;
  the "few accounts" claim comes from the old Enterprise-only notes (What's new 3.12, 3.12.3) and
  `account/plans-and-usage.md:23` (on `origin/main` since PR #31), and the code can't confirm it. Unless the team confirms
  it, cut that sentence there and in `plans-and-usage.md:23` ("It's open to a few accounts for now, and its dialog…" →
  "Its dialog…"), so all four pages say "if your plan includes it". I didn't edit either page.
- **`code/generated-code.md`** (G11): the YouTube Player row could note that `youtube_player_flutter` 10 ignores
  `showControls` / `showFullscreenButton` off the web (it draws its own controls) and forces the fullscreen button on the
  web; a custom look goes through the player's `builder`.

## Open questions

- Shortcuts "Design on the board" says these keys work "in the **Outline** panel" too, but Enter, Shift + Enter and Esc
  (layer keys) need the board itself to have focus (`navigation_actions.dart:88-98`). Left as is: a small edge case.
- `sideBarIconShortcut()` (`shortcuts_cheat_sheet.dart:89-93`) would show Ctrl + Alt + number on the web, but nothing
  calls it; the real binding is Ctrl/Cmd + number everywhere (`setup_general_actions.dart:46-62`), as the page says.
