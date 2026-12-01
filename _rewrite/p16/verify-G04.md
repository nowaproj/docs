# Phase 16 verifier log: G04 (Design: properties, layout, themes, languages)

Pages: `design/fonts-icons.md`, `design/layout.md`, `design/localization.md`, `design/properties.md`,
`design/responsive.md`, `design/theme-styles.md`, `design/themes.md`, `reference/wrappers.md`.
Diffed against `origin/main`; every changed line checked in `/home/user/nowa-3180` (`e649485ea`). Code refs are
under `packages/` unless they start with `lib/`.

## What I checked

- **Plan rows.** All 27 G04 rows in `PLAN.md` are done on the right pages (fonts-icons 2, layout 5, localization 5,
  properties 9, responsive 1, theme-styles 3, themes 6, wrappers 5). Nothing missing.
- **Localization.** **All boards** → **Language** chip (`nowa_ui/lib/src/board_settings/board_settings.dart:44-53`),
  shown with nothing selected (`designer/lib/src/details/empty_details.dart:16-18`); shows when the app has 2+
  languages or is set up with translation files (`designer/lib/src/details/language_picker.dart:19`,
  `board_details.dart:104-113`). Groups **In the app** / **Add a language**, first language marked **Default**, others
  with their English name, search by English name and tag (`language_picker.dart:27-60`). Remove: hover trash icon
  **Remove**, never on the first language, no undo record (`language_picker.dart:39-46`, `board_details.dart:64-74`,
  `core/lib/src/localization/l10n_service.dart:513-538`). Add: writes the language and switches the boards to it
  (`board_details.dart:42-62`, `l10n_service.dart:485-511`). Pick saved with the project, never the app's own locale
  (`core/lib/src/project_environment/env_manager.dart:104-124`). **Translate** / **Use plain text** / **not
  translated**, the `language · key` caption, faint fallback hint, Enter to submit
  (`nowa_ui/lib/src/translations/translatable_text_field.dart:26-84`, `designer/lib/src/details/translatable_string_field.dart:47-112`);
  Translate only for plain text without values or braces (`:79-85`); board typing changes the message in the shown
  language (`designer/lib/src/design_experience/text_custom_view.dart:58-64,138-145`). **Problems** group
  **Languages** (`l10n_service.dart:665`, `core/lib/src/panels/problems_panel.dart:116-125`); "Could not load"
  (`core/lib/src/localization/localizations_class_instance.dart:44`). RTL by itself (`l10n_service.dart:65-68`).
  AI setup (`ai/lib/src/tools/languages_tool.dart`). Video `/videos/whats-new/3.16.4-languages.mp4` exists.
- **Themes panel.** **App theme** / **App dark theme** (`core/lib/src/panels/details/theme_panel/themes_panel.dart:162-180`);
  **Set in code** (`nowa_ui/lib/src/themes/theme_value_origin.dart:63-112`); **Edit "Primary"** popup, role strip,
  bottom swatch, **Reset** only when set (`nowa_ui/lib/src/themes/color_scheme_editor.dart:288-378`); **Add color**
  menu, the new role's popup opens (`:38-45,382-408`); text style editor **Font**, **Weight** + **Italic** toggle,
  **Size**, **Line height**, **Spacing**, **Color**, **Line**, **More**, **Reset the style**
  (`nowa_ui/lib/src/themes/text_style_editor.dart:62-230`); row **Reset**, **Reset all to default**
  (`typography_editor.dart:125-133`, `theme_editor.dart:178-197`); **Widgets** search, groups, **N set**,
  **Customized**, **Back to Material's** (`widget_themes_editor.dart:61-76,140-180,311-317`); **Elevated Button**,
  **Text Field** (`core/lib/src/panels/details/theme_panel/theme_panel_fields.dart:259-327`); **Material** tab and
  **Add an extension** (`theme_editor.dart:88-114`); extension **Colors** / **Text styles** / **Other values**
  (`theme_extension_editor.dart:62,93,114`); 8-extension limit unchanged. Ctrl/Cmd+3 still opens Themes
  (`lib/setup_general_actions.dart:47-62`, `lib/project/side_bar_mapper.dart:10-17`).
- **theme-styles.** **Text style** picker, sample box, **Headline Small** label, pencil **Edit in the theme** opens
  the Themes panel (`nowa_ui/lib/src/text_style_picker/text_style_picker.dart:55-140,240-252`,
  `core/lib/src/fields/style_fields/style_fields.dart:145-160,237-281`); button theme labels
  (`core/lib/src/fields/button_fields.dart:405-462`).
- **Auto layout.** <kbd>Shift</kbd>+<kbd>A</kbd> / <kbd>Shift</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd>
  (`designer/lib/src/designer_setup.dart:70-71`), average gap, order along the spread
  (`designer/lib/src/actions/arrange_actions.dart:39-81`, `designer/lib/src/design/auto_layout_design.dart:14-74`);
  right-click **Add auto layout** only with 2+ widgets, **Remove auto layout** on a Row/Column
  (`designer/lib/src/menus/widget_context_menu.dart:52-56`).
- **Wrappers.** Sections closed at first with a summary, in this order: base, **Selection colors**, wrappers
  (`nowa_ui/lib/src/widget_details/widget_details_panel.dart:58-65`, `details_group.dart:30-140`,
  `designer/lib/src/details/wrapper_summary.dart`); layer outline on hover and <kbd>Ctrl</kbd> peek
  (`designer/lib/src/design_experience/canvas_overlay_host.dart:110-150,228-262`); **Simplify wrappers**
  (`widget_context_menu.dart:57-58`, `designer/lib/src/design/simplify_design.dart`, ClipRRect folds `:121-140`);
  frame Container for corners and turn (`controls/widget_frame.dart:9-27`); 32 wrappers, list unchanged since 3.13.
- **Details card.** Dock top right, **Details** open at first, folds into a chip, closed panels as header buttons,
  **Variables** above it (`nowa_ui/lib/src/project/board_workspace.dart:61-92`, `components/nboard_dock.dart:36-140`);
  not in code mode (`designer/lib/src/designer_setup.dart:193`); double-click rename, **Edit**, **Add description**
  (`nowa_ui/lib/src/widget_details/widget_name_header.dart:80-125`, `designer/lib/src/details/widget_details.dart:315-351,523`);
  context notes (`designer/lib/src/details/widget_context.dart`); arrow keys step a number
  (`core/lib/src/fields/nowa_fields.dart:240-260`); **Edit gradient** for Linear and Radial only
  (`widget_context_menu.dart:82-83`, `controls/gradient_control.dart:104-121`).
- **Responsive.** Instant play frame menu **Phone**, **Tablet**, **Desktop**, **Full screen**; Embedded preview
  without **Desktop** (`nowa_ui/lib/src/run/stage_run_controls.dart:8-25,205-240`, `lib/project/run/stage_run_mapper.dart:34`,
  `lib/project/run/play_hosts.dart:80-108`).
- **Canvas error note** (responsive.md). The 3.13 cause was "Canvas error: NoSuchMethodError … 'preferredSize'" when
  the starter home screen's Stack became a Column (`_rewrite/product-issues.md` P21). Fixed by `5d3fec7bd`, which
  is in 3.18.0: a group switch no longer lays out the Scaffold's App Bar
  (`designer/lib/src/design/widget_design.dart:24-26`, test `designer/test/widget_test.dart:195`
  "Switching a screen's Stack to a Column leaves its App Bar alone"). The starter home page is still that
  Scaffold + SafeArea + Stack (`core/lib/src/file_system/templates/common/home_page_template.dart`). Removed.
- **Constraints.** No "now/new", versions or fix talk; no duplicate sections; anchors kept (`#style-text-fields-and-buttons`
  explicit); the writer's new anchors aren't linked from elsewhere, so folding "See wrappers on the board" breaks
  nothing. Gone labels **Default Fonts** and **Override Color Role** are fixed.
- **Checks.** `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds OK.
  `python3 -I _rewrite/tools/audience-check.py <8 pages>`: Total 0.

## Changes I made

### responsive.md (4)

- − The `:::note` "On the starter app's home screen, step 1 can turn the screen gray and show a 'Canvas error'…".
  The cause is fixed in 3.18.0 (`widget_design.dart:24-26`, see above).
- ~ Try it, step 3: "Click the screen's title, open the **Screen** section and set **Size**…". Wrapper sections,
  **Screen** (the Scaffold, `designer/lib/src/details/widget_fields.dart:203-240`) included, start closed
  (`widget_details_panel.dart:63-65`).
- ~ "On the board": "click the **Screen** section in **Details** to open it and find **Size**". Same reason.
- ~ Wide/narrow step 3: "Click the **Visibility** section to open it, then click the **Visible** label…". A new wrapper's
  section is closed (same ref).

### layout.md (5)

- ~ Auto layout paragraph, 75 → 55 words: menu names in brackets after each key, "the same way" points at the
  paragraph above. Also no longer implies **Add auto layout** is in the menu for a single Stack (menu entry needs 2+
  widgets, `widget_context_menu.dart:53`).
- ~ Group padding paragraph: dropped the **Individual padding** field details (they're on `wrappers.md#padding`, now
  linked) and + "On a screen, the new section lands below **Screen**, around the whole screen, so drag it up to just
  below **Group**." **Add Wrapper** puts a wrapper outermost (`core/lib/src/interpreter/widget/designer_model.dart:577-591,653-667`),
  and a screen's chain is Stack ← Safe Area ← Scaffold, so on a screen the Padding wraps the Scaffold (the 3.13
  Group **Padding** row inserted it next to the group, 3.13 `inline_wrapper_fields.dart:32`). Found while reading.
- ~ Stack **Text Direction** row: two sentences merged.
- ~ **Gap** row: "You can also drag it on the board, between two widgets." (dropped the switch-to-Fixed detail).
- ~ Size label sentence, 33 → 20 words: "such as `120 × 48`, or `Auto × 48` for a width that fits its content"
  (`canvas_overlay_host.dart:362-376`).

### properties.md (6)

- ~ Open the Details panel: "except in code mode" up front, fold/open/resize in one sentence, "Its header also opens
  **Variables**." 70 → 60 words.
- ~ Name row: rename and **Edit** in two short clauses (same facts).
- ~ How it's built row: "when the widget repeats or shows on a condition".
- ~ Color row: "To shape a Linear or Radial gradient on the board…".
- ~ Selection colors row: "Every color used inside the selection, such as a screen."
- ~ See it on the board bullet: 37 → 27 words.

### themes.md (8)

- − "The panel edits any theme, however your project's code writes it." (overclaim: **Set in code** values can't be
  edited, `theme_value_origin.dart:63-72`) and "A value that comes from elsewhere in your code says where" (the notes
  explain themselves). Paragraph 45 → 28 words.
- ~ Intro and front-matter `description`: "the look of its buttons and text fields" → "its buttons, fields and other
  widgets". **Widgets** covers every widget theme (`theme_panel_fields.dart:259-327`). Found while reading.
- ~ **Add color**: dropped "and its popup opens" (true, `color_scheme_editor.dart:38-45`, but not needed).
- ~ Text style steps 2-3: "click a style to open its editor"; **Italic** is a toggle button, not a switch
  (`text_style_editor.dart:128-135`); shorter sample sentence.
- ~ Widgets steps: two example groups instead of all seven; sample sentence folded into step 2.
- ~ Selection colors sentence: "an icon marks each color that doesn't come from the theme" (tooltip "Written as a
  value, not taken from the theme", `selection_colors_section.dart:100`).
- ~ Extensions paragraph: tabs, sections and shared tiles in two sentences.
- ~ **Add an extension**: dropped the light-theme example.

### wrappers.md (4)

- − Heading "See wrappers on the board": its two sentences now end "Reorder wrappers", where the page talks about
  layers. No links pointed at it.
- ~ Simplify paragraph, 65 → 50 words (same facts).
- ~ Padding bullet: "You can also drag it on the board: point at the selected widget's padding and drag its edge."
- ~ Text Direction: "A translated app flips for these languages by itself." (was 25 words).

### localization.md (1)

- ~ Search example `arab` → `ar`: `arab` isn't a code; the search matches own name, English name and tag
  (`language_picker.dart:66-67`).

fonts-icons.md and theme-styles.md: checked, no changes.

## Words (`wc -w`, origin/main → writer → now)

| Page | origin/main | writer | now |
|---|---|---|---|
| fonts-icons | 910 | 892 | 892 |
| layout | 2574 | 2725 | 2672 |
| localization | 504 | 950 | 950 |
| properties | 1568 | 1767 | 1724 |
| responsive | 1782 | 1841 | 1793 |
| theme-styles | 1457 | 1486 | 1486 |
| themes | 2339 | 2506 | 2411 |
| wrappers | 3001 | 3169 | 3117 |

What's left of the growth is the plan's ADD rows (localization's three new sections, Details notes, auto layout,
Simplify, layers, **Add an extension**) plus the screen padding fix.

## Couldn't confirm in the app (code only)

- On a screen, **Add Wrapper** → **Padding** lands outside **Screen** and must be dragged up to sit inside the screen
  (`designer_model.dart:577-591`). Read from the code, not tried; worth one look.
- The layer outline label reads like `Padding · 16` (`design_experience/widget_layers.dart:34-41`); the pages say
  only "with what it sets".

## Open questions and notes for others

- **G08 / orchestrator:** responsive.md links `../test/instant-play.md` three times with the text "Play your app on the
  board". If G08 retitles that page ("Play your app instantly"), update these link texts.
- **G03, `design/screens.md:32`** ("In **Details**, the **Screen** section holds the screen's frame"): the section
  starts closed like every wrapper section (`widget_details_panel.dart:63-65`); suggest "…the **Screen** section
  (click it to open it) holds…". Also `screens.md:55,68` assume it's open.
- **G14, `reference/shortcuts.md`:** <kbd>Shift</kbd>+<kbd>A</kbd> **Add auto layout**,
  <kbd>Shift</kbd>+<kbd>Alt</kbd>/<kbd>Option</kbd>+<kbd>A</kbd> **Remove auto layout** (if not already there).
- Screenshots to retake: the writer's list stands (`design-themes-1.png`, `design-themes-2.png`, the themes video,
  `design-layout-1.png`, `design-fonts-icons-1.png`).
- Writer's open question on **Kept as code** (`properties.md:31`): still in 3.18.0 (`widget_details.dart:706`); text
  is right as is.

## Fixes per page

responsive 4, layout 5, properties 6, themes 8, wrappers 4, localization 1, fonts-icons 0, theme-styles 0. Total 28.
