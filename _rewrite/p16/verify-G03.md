# Phase 16 verify: G03 (Design: board, selecting and the Library)

Verifier: did not write G03. Diffed every G03 page against `origin/main` and checked each changed line in
`/home/user/nowa-3180` (`e649485ea`). Pages: `docs/design/add-widgets.md`, `assets.md`, `boards.md`, `components.md`,
`index.md`, `library.md`, `outline.md`, `screens.md`, `select-and-edit.md`, `templates.md`.

## What I checked

- **Plan rows.** Every G03 UPDATE/ADD row in `PLAN.md` (3-14-0 #8 #30 #36-42 #44 #46 #61 #62; 3-14-1-to-3-15-0 #1 #2
  #4 #5 #23 #26 #27 #36-42 #46 #50 #55 #56; 3-16 #26 #43 #44; 3-17 #19 #20; 3-18 #2 #4) is done on the page the plan
  names. Nothing missing.
- **Shape widgets on the board**, each row against its control in `designer/lib/src/design_experience/controls/`:
  padding/margin rings show on hover, Alt drags the opposite side, Alt+Shift all four, other selected widgets take
  the padding (`padding_control.dart:11-19,276-282`); gap handles on Row/Column/Wrap, hover, other selected widgets
  (`gap_control.dart:9-60`); corner dot, Alt rounds one corner, every selected widget (`radius_control.dart:12-52`, dot
  drawn `nowa_ui/.../canvas_overlay.dart:1020`); turn from just outside a corner, Shift = 15° steps, single widget only
  (`rotation_control.dart:11-41,141-145`; zone `canvas_overlay.dart:462-464`); flip Shift+H / Shift+V
  (`designer_setup.dart:68-69`) and right-click **Flip** ▸ **Flip horizontal** / **Flip vertical**
  (`menus/widget_context_menu.dart:84-91`); shadow handle only when a shadow exists (`shadow_control.dart:6-45`);
  **Edit gradient** only with a gradient, Esc finishes (`widget_context_menu.dart:82-83`, `actions/navigation_actions.dart:31-35`,
  label "Editing gradient · Esc to finish" `canvas_overlay_host.dart:190`); locked values say "From …"
  (`canvas_control.dart:127-130`); padding, margin, shadow and gradient need to exist first (`PaddingTarget.layers`,
  `_shadowOf`, `hasGradient`). Video `/videos/whats-new/3.15.0-board-handles.mp4` + poster exist.
- **Snap, measure and align.** Guides use `colors.danger` (red) with crosses, gap distances, equal gaps marked
  (`canvas_overlay.dart:42,922-943`); Shift/Alt skip snapping on resize (`resize_tool.dart:67-77`); size label `120 × 48`
  with **Auto**/**Expand**, under the frame (`canvas_overlay_host.dart:341-354`, `canvas_overlay.dart:636-652`); Alt
  measures to the hovered widget, else the parent (`canvas_overlay_host.dart:121-127,265-270`); **Align** submenu with
  six entries and, for 3+, **Distribute horizontally** / **Distribute vertically**, single widget aligns in its parent,
  free widgets only (`widget_context_menu.dart:59-80`, `design/arrange_design.dart:14-25`); Alt+A/H/D/W/V/S and
  Alt+Shift+H/V (`designer_setup.dart:60-67`, already on `reference/shortcuts.md:93-96`); spacing drag on 2+ free
  selected widgets in one parent (`controls/selection_spacing_control.dart:16-40`). Anchor `{#snapping-and-guides}` kept.
- **Select table.** Enter / Shift+Enter / Esc (`navigation_actions.dart:21-24`, Esc clears at the top), Ctrl peek
  with Control on a Mac, 250 ms (`canvas_overlay_host.dart:111-148`), component selected whole (`selection_manager.dart:98-101`).
- **Move guard** message beside the pointer (`move_guard.dart:8-23`, `canvas_overlay_host.dart:203-206`).
- **Right-click menu** order and conditions (`widget_context_menu.dart:11-147`); **Add comment** is behind a debug flag
  (`core/.../comments_service.dart:202-209`), rightly left out. Empty-board menu (`menus/board_context_menu.dart:7-13`).
  Paste to replace is one undo record (`design/copy_paste.dart:138-146`).
- **Library chips, View, Show packages, Upload assets.** Header **Add** + **View** menu (**Tree**, **List**, **Grid**),
  chips **Widgets** (default) / **All** (all kinds + private), **Show packages** / **Show the project** box icon
  (`nowa_ui/.../library/library_panel.dart:743-825`, defaults `library_contract.dart:242-251`); default groups
  **Project** + **Assets** (Assets always, with **Upload assets**) (`library_panel.dart:296-323`); packages list =
  project, **Flutter**, packages (`library_panel.dart:298-304`, `core/.../library_service.dart:146,430-465`); search
  groups **Project**, **Assets**, **Packages** with Nowa's picks first (`library_panel.dart:255,450-456`); Grid has no
  card (`:512`); Ctrl/Cmd+K in the Library clears and switches to **Add...** (`library_host.dart:455-457`,
  `library_panel.dart:203-209`); View Only hides insert/add/upload/rename/move/delete (`library_host.dart:65-80,209-229`).
- **Outline chip** closed at first, title closes, inner edge resizes (`nowa_ui/.../components/nboard_dock.dart:15-60`,
  header tap closes); wrappers/layers icon still in the Outline (`nowa_ui/.../outline/outline.dart:101-120,245`).
- **Component Edit/Done.** **Edit** next to the name for a closed instance (`designer/.../details/widget_details.dart:351-353`,
  `nowa_ui/.../widget_name_header.dart:100-107`), **Editing <name>** bar with **Done**
  (`widget_details_panel.dart:216-226`), board dims with "Editing <name>" (`canvas_overlay_host.dart:212-221`); a
  component on its own board item is open, not closed (`selection_manager.dart:98-101`); Detach refusal
  (`design/common_design.dart:286-294`); "Not saved: removed when you close this tab." (`panels/canvas_titles.dart:96`).
- **Other pages.** Zoom menu labels (`board_toolbar.dart:218-227`); **All boards** → **Language**
  (`board_settings.dart:46-48`); Empty Page sizes from `screenSizes` incl. **iPhone 12** (`screen_sizes.dart:12-18`,
  `add_template_action.dart:286-306`); new screens centered (`add_template_designer.dart:20-42`); Route **Path** errors
  and "Set a Path to add route parameters" (`go_router_routing_service.dart:129`, `route_details.dart:45-56,162`);
  double-click name in Details to rename (`widget_name_header.dart:88-97`); **Child** row (`widget_details_panel.dart:101-122`);
  SVG paste (`design/copy_paste.dart:96-118`); file drop on the board (`design/drop_on_board.dart:10-38`); Add Missing
  Dependencies on insert vs drag (`core/.../library_actions.dart:82-91`, `designer_board_controller.dart:296-305`,
  `missing_dependency_dialog.dart:46-48`).
- **Bold labels.** Every bold label on the ten pages grepped in 3.18 code; the only misses are page sub-headings,
  examples and labels built from variables (Pick/Upload `${name}`, "Show file$plural content", etc.).
- **Constraints.** No "now/new/improved", versions or bug-fix notes in added lines; no duplicate sections; anchors kept
  (`select-and-edit.md#shape-widgets-on-the-board`, `#snapping-and-guides`, `#use-the-right-click-menu`,
  `#where-a-dragged-widget-lands`, `#undo-and-redo`, `#export-as-image` all resolve).
- **Checks.** `site-checks.py`: problems 0. `check-videos.mjs`: 31 embeds, 27 MP4s valid. `audience-check.py`: 2 hits,
  both UI text (`add-widgets.md:29` the Problems message, `library.md:27` alt text naming **Show in pubspec**).

## Changes I made

### select-and-edit.md (compacted; was +478 words over `origin/main`, now +385)

- ~ Shape intro: "Handles show their value while you drag, and…" → "Select a widget and drag its handles, as in a design tool. Each handle shows its value, and…" (labels show on hover too, `canvas_overlay.dart:653`).
- ~ Padding row: cut "Each padding and margin is its own ring, named when there are several, such as **Padding 16**" (not needed to use it); "Point at the widget's padding … drag its edge" → "Point at the padding or margin to show it, then drag a side" (margins have their own ring, `padding_control.dart:148-160`).
- ~ Turn, Flip and gradient rows shortened ("Hold Shift for steps of 15°", "right-click and choose **Flip**", "Right-click and choose **Edit gradient**").
- ~ Note under the table: "…get handles once the widget has them, so add new ones in **Details**… A value that comes from your code, such as a constant or your data, shows as locked…" → "…get handles once they're set in **Details**… A value from your code or data is locked, and its handle says where it comes from."
- ~ Snap: merged the Stack/board-item sentences; "Equal gaps … snap too, and are marked" → "snap too".
- ~ Measure: "To measure, hold Alt/Option and point at another widget" → "To measure the distance to another widget, hold Alt/Option and point at it."
- − Align: the inline Alt+A example (every key is on `reference/shortcuts.md:93-96`); now "Each has a key: see Keyboard shortcuts".
- ~ Spacing drag: "dragging the gap between two selected widgets spaces them all the same" → "Drag one gap between selected widgets, and every gap matches it" (`selection_spacing_control.dart:9-11`).
- ~ Select table: "Go one level deeper" component clause shortened to a link; "See a widget's layers" folded into one sentence; "Clear the selection" → "press Esc until nothing is selected: each press goes up one level".
- − Move: "for example because a loop in your code repeats it" (developer-ish; the message itself says why).
- − Drop table, screen row: ", even over a **Stack**" (covered by "wherever you drop it on the screen").
- − Paste to replace: "The copy takes its place, exactly as you copied it," (one undo sentence kept).

### add-widgets.md

- ~ `:27-29` "If you click **Cancel**, the widget stays but the package is still missing" was wrong for **Enter**/**Insert**: Cancel there places nothing (`library_actions.dart:86-87` only places in `onFix`; `missing_dependency_dialog.dart:46-48`). Now: "**Cancel** leaves out a widget you inserted. One you dragged stays, but the package is still missing: **Problems** lists …". Merged the "With Enter or Insert it asks before…" sentence into the first paragraph.

### boards.md

- ~ Toolbar row "Zoom level, such as **100%**": key column `+`, `-` → none. Those keys zoom; they don't open the menu the row describes (`board_toolbar.dart:205-231`).

### Other pages

No changes: library.md, assets.md, components.md, index.md, outline.md, screens.md, templates.md check out.

## Couldn't confirm in code (left as written)

- `boards.md` **Size.** bullet (a component or loose widget fits its content up to the device width; one that scrolls takes the device size): relies on register 3-14-0#36 and commit `cbf43f71f`; the sizing code (`core/lib/src/board/canvas_states.dart:65-213`) agrees in its comments, but I didn't trace the device-width cap.
- `select-and-edit.md` "Equal gaps between neighbors snap too" while moving: from `snap.dart` via the register; the overlay draws `equalGaps` (`canvas_overlay.dart:940-942`).

## Open questions

- The writer's two open questions stand: `library.md:71` preview sentence (package widgets running from source can preview, `library_service canPreview`), and `templates.md:39` (Route Settings → **Path** also adds a route). Both are still true as written.
- `library.md:25` calls **Show packages** "the box icon next to the chips": it sits at the far end of the chips row (`library_panel.dart:817-823`, after a `Spacer`). Fine as is; "at the end of the chips row" would be more exact.
- `design/index.md:37` and many AI pages say **AI Assistant** panel; the sidebar entry is **Assistant** (`lib/project/side_bar_mapper.dart:21`). Cross-cutting, not G03's to change.
- Screenshots to retake: as in `write-G03.md`; nothing new.

## Fixes per page

select-and-edit.md 12, add-widgets.md 1, boards.md 1, all other G03 pages 0.
