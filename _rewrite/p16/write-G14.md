# Phase 16 write log: G14 (Reference: shortcuts, glossary, widgets)

Pages: `reference/glossary.md`, `reference/index.md`, `reference/shortcuts.md`, `reference/widgets/forms.md`,
`reference/widgets/index.md`, `reference/widgets/lists.md`, `reference/widgets/media.md`,
`reference/widgets/navigation.md`. Every fact checked in `/home/user/nowa-3180` (file refs below). Line numbers are
the current file. Note: the orchestrator's WIP commit `a68cfa6` already holds part of these edits; diffs and counts
below are against `2e15707` (the plan commit).

## Plan rows

| Row | Page | Done | How, where |
|---|---|---|---|
| 3-16#1 | glossary | yes | updated: **Instant Play** row is now **Instant play** (the Run on target: Select, Share) :42; new **Play** row (board Play) :52; Renamed table row :186; links go to `test/instant-play.md` ("Play your app instantly", G08's new title; Instant play row to `#instant-play`) |
| 3-16#5 | glossary, shortcuts | yes | glossary :159 **Hot reload** / **Hot restart** (sentence case), device runs have both; shortcuts :143 same labels |
| 3-16#9 | glossary | yes | Support panel :61: **?** (**Help**) → **Support** at the bottom of the side bar, round **?** only on the dashboard |
| 3-16#10 | glossary, shortcuts | yes | glossary Project settings :54 (account menu → **Project settings**, Ctrl/Cmd + ,), Firebase :128 and SHA-1 :160 (**Project settings** → …), Renamed row "Settings gear" :193; shortcuts :45 Ctrl/Cmd + , opens **Project settings** |
| 3-16#12 | glossary, shortcuts | yes | glossary: "Api panel" row replaced by **Data panel** row :30 (Api, Firestore, Supabase tabs), Supabase :143 ("**Supabase** tab of the **Data** panel"); shortcuts sidebar table was already right |
| 3-16#17 | glossary, shortcuts | yes | glossary Router :56 (editor, opened with **Open Router Editor**), Route :90; shortcuts :43 "routes in the **Router** editor" (:75 was already right) |
| 3-16#6 | shortcuts | yes | already right (Back/Forward in and out of Instant play / Embedded preview); kept |
| 3-18#4 | glossary, widgets/index | yes | glossary Library :44 (**Show packages**), Asset :76 and Renamed "Assets panel" :189 (**Assets** group, not chip), Material and Cupertino :86 (**Show packages**), Renamed row "**Built-in** / Settings → **Packages**" :194; widgets/index :12 (browse via **Show packages** → **Flutter**; no **Built-in**/**Filter**) |
| 3-14-0#40 | shortcuts, media | yes | removed: shortcuts "Two exceptions in Nowa 3.13" paragraph; media Web View "paste … in Nowa 3.13 a `/` … dropped" + known-issues link, and Markdown/Html "`/` … dropped". No `slash-in-details` link left (orchestrator's message handled) |
| 3-14-0#41 | shortcuts | yes | removed with the same paragraph (letters t, r, v, f; `variables-list-rename` link gone) |
| 3-14-0#61 | shortcuts | yes | Add a widget row :77: dropped "does nothing while the Library has the focus" (Ctrl/Cmd + K now switches the Library search to **Add...**, `library_host.dart:457`); Library search row :180: the typed letter is kept, not selected (`library_panel.dart:793`, `_typeIntoSearch`) |
| 3-14-0#63, 3-14-1-to-3-15-0#3 | shortcuts | yes | :28 six groups (**General**, **Zoom**, **Tab Actions**, **Widgets**, **Designer**, **Layers**, `shortcuts_cheat_sheet.dart:21-72`); deleted the "Two entries don't match" table (Show/Hide panels, Group/Ungroup: gone labels L14, L15) and the per-group list |
| 3-14-1-to-3-15-0#2 | shortcuts | yes | added to Design on the board: Enter / Shift + Enter / Esc layer keys :80-83 (merged with "Finish editing text"), zoom keys :84-85 (+ or =, -, Shift+1, F or Shift+2, Shift+0) (`navigation_actions.dart:10-25`) |
| 3-14-1-to-3-15-0#37 | shortcuts | yes | Flip Shift + H / V :96; mouse rows: Alt rounds one corner :125, Shift turns in 15° steps :126 (`radius_control.dart:12`, `rotation_control.dart:148`) |
| 3-14-1-to-3-15-0#42 | shortcuts | yes | align Alt + A/H/D, Alt + W/V/S, distribute Alt + Shift + H/V :93-95, note under the table (free widgets; one widget aligns in its holder, `arrange_design.dart:20-25`) |
| 3-14-1-to-3-15-0#43 | shortcuts | yes | **Add auto layout** Shift + A, **Remove auto layout** Shift + Alt + A :87-88 (`designer_setup.dart:70-71`) |
| 3-14-1-to-3-15-0#56 | shortcuts, glossary | yes | shortcuts sidebar table already right; glossary Outline :49 (panel at the top left of the board, starts closed) |
| 3-14-0#51 | forms | yes | removed "Length rules in Nowa 3.13"; :54 only **Required** has no title/remove button (`form_validator.dart:99-125`); step 4 names **Min** / **max** |
| 3-14-1-to-3-15-0#6 | forms | yes | added **Must match** row to the rules table (**Must equal**, "Values do not match", `form_validator.dart:267-300`); step 3 "Each kind of rule can be added once" |
| 3-18#13 | forms, widgets/index | yes | forms #pin-code-field: **Pin Controller** (was Controller), **Enable Active Fill** gone → **Fill Color** + state fill colors in **Pin Theme** (`pin_code_fileds.dart`); index :114 unchanged facts still true (package, `pinCode`, length up to 6) |
| 3-18#10 | media, widgets/index | yes | media table: Html and Markdown "Yes"; #html rewritten (Add Missing Dependencies, text in its **Html** field: the positional `html` param, `widget_fields.dart:421`, `package_stubs.dart:101-106`; no Shrink Wrap, no flutter_html/Problems/Fix); #markdown (Add Missing Dependencies, **Data**, **Shrink Wrap**; **Selectable** and **Style** gone, `widget_fields.dart:429-445`); both render on the board; index :133-134 |
| 3-18#11 | media, widgets/index | yes | media table Video Player "Yes"; step 1 Add Missing Dependencies; Play/Instant play show the video in the web app and macOS app, Windows/Linux "Plays on macOS, iOS, Android and the web", asset "Asset videos play in the running app" (`widget_info.dart:449-470`); index :87 "Needs a package" |
| 3-18#12 | media, widgets/index | yes | YouTube: **Video Id**; one settings table under **Controller** and **Params** (Auto Play, Mute, Start/End Seconds, Loop, Show Controls, Show Fullscreen Button, captions), player: **Aspect Ratio**, **Auto Hide Duration**; removed Flags and the gone settings incl. **On Ready**/**On Ended** (`youtube_player_library.dart:592-611,1544-1600,2146-2195`); index :88 |
| 3-17#32 | media, widgets/index | yes | media #web-view: Add Missing Dependencies; Play loads the page in the web and macOS apps; on Windows/Linux (Nowa and your app) a button opens it in the browser (`preview_web_view_io.dart`, `project_web_view.dart`); table "Yes"; index :132 "Needs a package" |
| 3-14-1-to-3-15-0#47 | lists | yes | :23 any copy of the item can be clicked, size label like `2 of 3` (`canvas_overlay_host.dart:364-375`); :71 fade still true (`list_grid_view_custom_view.dart:27`), kept |
| 3-14-0#37 | navigation | yes | :25 replaced the "fills its slot only where …" caveat: a part dragged anywhere onto the screen goes into its slot (`move_tool.dart:402-447`, `drag_rule.dart:388-400`) |
| (none) | reference/index.md | checked | nothing out of date; unchanged |

## Shortcuts page: every key checked

Checked against `shortcuts_cheat_sheet.dart`, `setup_general_actions.dart`, `designer_setup.dart`,
`navigation_actions.dart`, `nowa_run/actions/actions_setup.dart`, `instant_play.dart:354-372`, `library_panel.dart`,
`library_host.dart`, `nsearch_field.dart`, `ntree.dart`, the chat field, Circuit, code editor and tab bindings (the last
ones unchanged since 3.13). Kept as right: General table (Save, Undo/Redo, Action History, copy/cut/paste, remove key,
Ctrl/Cmd + O, Ctrl/Cmd + ., Back/Forward), sidebar panels 1-6, Ctrl/Cmd + P, Shift + R, Instant play V and Esc, chat,
pickers, Library search rows, Circuit, code-mode tabs, code editor, "When a shortcut does nothing", "If you used an
older version".

Found while reading (shortcuts):
- Esc in the **Embedded preview** now goes back to the board, app still running (`nowa_run_actions.dart:17-26`;
  in 3.13 it did nothing): added row :139.
- Ctrl/Cmd + F sets the **Full screen** frame (`FullScreenAppAction`): row :138 reworded.
- Ctrl/Cmd + B: "(not in code mode or the Run view)" → "(not in code mode or while your app plays)" :47
  (`panel_actions.dart:40`; the Boards chip isn't in the top bar while the app plays).
- Padding handle modifiers: Alt drags the opposite side too, Alt + Shift all four (`padding_control.dart:12,294`): row :127.
- View only: "Panning and zooming with the mouse or trackpad still work" :236 (the zoom keys are designer keys, off for viewers).
- Not added: `/` on the board (bound to FocusAiChatIntent, but nothing listens to `chatFocusRequest` in 3.18.0, so it
  does nothing); Up/Down in Details number fields (3-14-1-to-3-15-0#15, G04's `design/properties.md`).

## Found while reading (other pages)

- glossary :38 External agent: "Enterprise" out of date (3-17#34) → "open to a few accounts for now", "the **⋮** menu
  of the **AI Assistant** panel" (`ai_chat_panel.dart:239-255`, `ai_panel_header.dart:94`).
- glossary :57 Run: now the top-bar button that runs on the **Run on** target (Instant play, Embedded preview, a device).
- glossary :44 Library: **Show packages** holds Nowa's widgets and your packages.
- glossary Renamed table: added "Settings gear in the top bar" and "**Built-in** in the Library, Settings → **Packages**".
- forms :33 "the **Fields** settings of your theme" is gone (3.15 widget themes) → **Text Field** under **Widgets** in
  **Themes**, linking G04's `design/themes.md#style-text-fields-and-buttons`.
- forms :66 a new Pin Code Field (`MaterialPinField`) gets no validator row in a Form: only `MaterialPinFormField` is
  listed (`form_fields.dart:13-21`) → "every Text Field and Dropdown menu inside it".
- widgets/index :15 the "Nine widgets need a package" list is now 13 (Video Player, Web View, Html, Markdown added):
  replaced the list with "their rows below say so"; Page View dots still don't ask.
- widgets/index :131, :135, :136 and glossary: "**Settings** (… under **Integrations**)" → "**Project settings**".
- media :8 "A few need a package" → "Most need a package"; :39 **Assets** chip → **Assets** group.
- lists :73, shortcuts :143, glossary: link text "Play your app on the board" → G08's new title "Play your app instantly".

## Screenshots to retake

- `reference/widgets/forms.md`, `/img/docs/reference/reference-forms-2.png`: Details for a group still shows the
  group's own **Padding** row (gone in 3.15, now a Padding wrapper section) and the old stacked Variables/Details
  panels (now board cards, closed panels as icons in the open card's header). Content (formKey, Form validators) is right.
- `reference/widgets/forms.md`, `/img/docs/reference/reference-forms-1.png` and `reference/widgets/lists.md`,
  `/img/docs/reference/reference-lists-1.png`: same old Variables/Details panel frame (collapsed **Variables** row
  above Details). Content still right; low priority.
- No images on the shortcuts or glossary pages. `reference-media-2.png` (board stand-ins) is still right.

## For other groups

- **For G11** (`code/generated-code.md`): Video Player adds `lib/nowa/video_player_view.dart` (`VideoPlayerView`,
  `VideoPlayerViewController`: **Auto Play**, **Show Controls Bar**, `allowFullScreenButton`) and `video_player`
  ^2.11.0; Web View adds `lib/nowa/nowa_web_view.dart` + `webview_flutter`, `webview_flutter_web`, `url_launcher`;
  Html is `flutter_widget_from_html_core` ^0.17.4 `HtmlWidget(html)`, Markdown is `markdown_widget` ^2.3.2+8
  `MarkdownWidget(selectable: false, shrinkWrap: true)`; YouTube Player uses `YoutubePlayerController.fromVideoId`
  with `YoutubePlayerParams` (youtube_player_flutter 10); Pin Code Field is `MaterialPinField` with
  `PinInputController` (pin_code_fields 10). None of these file or package names went on the reference pages.
- **G08**: I link `test/instant-play.md` as "Play your app instantly" and the Instant play glossary row to
  `#instant-play`; if the title or that anchor changes, these links need the same change.
- **G04**: `design/properties.md` is the home for the number-field arrow keys (3-14-1-to-3-15-0#15); the shortcuts page
  doesn't list them.

## Open questions

- Html's Details field: in 3.18.0 code, `HtmlWidget`'s text is its positional `html` parameter, so the label is
  **Html** (the register says **Data**). I wrote "its **Html** field"; worth a glance in the app.
- YouTube **Auto Hide Duration**: described from its name as how long the controls stay before hiding (3 s default);
  no package docs in this session to confirm. **Auto Full Screen**, **Keep Alive** and the vertical-drag setting were
  left out on purpose.
- Esc in the Embedded preview and Shift + R depend on the preview having keyboard focus (same as before); not noted.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 32 embeds, 27 MP4s, OK.
- `audience-check.py` on my pages: 4 hits, all pre-existing (glossary `pubspec.yaml` term ×3, navigation Problems
  message ×1); media went from 1 to 0.

## Size (against `2e15707`; `--word-diff=porcelain` chunks added / removed, then total words)

| Page | +chunks | -chunks | words before → after |
|---|---|---|---|
| reference/glossary.md | 44 | 34 | 5059 → 5268 |
| reference/index.md | 0 | 0 | 343 → 343 |
| reference/shortcuts.md | 37 | 21 | 3352 → 3521 |
| reference/widgets/forms.md | 16 | 19 | 2143 → 2068 |
| reference/widgets/index.md | 18 | 16 | 2854 → 2835 |
| reference/widgets/lists.md | 2 | 1 | 2379 → 2394 |
| reference/widgets/media.md | 36 | 53 | 2657 → 2408 |
| reference/widgets/navigation.md | 5 | 3 | 2043 → 2016 |

Shortcuts grew by the 3.14.1-3.15 keys that had no home (zoom, layers, align, distribute, flip, auto layout, three
handle modifiers, Esc in the preview); glossary by the new **Data panel** and **Play** rows and two Renamed rows.
