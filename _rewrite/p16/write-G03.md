# Phase 16 writer log: G03 (Design: board, selecting and the Library)

Pages: `docs/design/add-widgets.md`, `assets.md`, `boards.md`, `components.md`, `index.md`, `library.md`,
`outline.md`, `screens.md`, `select-and-edit.md`, `templates.md`. Every fact checked in `/home/user/nowa-3180`.
Line numbers are the pages as they are now. The orchestrator's WIP commits `a68cfa63` and `746904dc` already hold most
of these edits; diff against `2e157070` to see the whole G03 change.

## Plan rows

| Register row | Page | Done | How, where |
|---|---|---|---|
| 3-14-0#8 View Only: Library read-only, right-click Copy / Export on the board | boards.md, library.md | done | updated `boards.md:96` (right-click it on the board, or its Outline row); added one sentence `library.md:90` (search, preview and open, but no add, insert, rename, move, delete) |
| 3-14-0#30 Drop from the Library offers missing packages | add-widgets.md | done | updated `add-widgets.md:27-29` (asks before the widget lands with Enter/Insert, right after the drop when dragging; **Cancel** leaves the package missing, then Problems/Hot Fix); `library.md:65` likewise |
| 3-14-0#36 Board items fit their content | boards.md | done | added **Size.** bullet `boards.md:60` |
| 3-14-0#37 Slot widgets go into the screen's slot anywhere | screens.md, select-and-edit.md | done | updated `screens.md:43`; `select-and-edit.md:42` (table row); removed the Empty Page paragraph that sent readers to Details |
| 3-14-0#38 Renaming/moving an asset updates widgets | assets.md | done | updated `assets.md:20`, `:95` (Rename row), `:100` (move); `library.md:82,88` |
| 3-14-0#39 Detach keeps values; refuses with own state | components.md | done | updated `components.md:44`; removed the 3.13 caveat and the `known-issues.md#detach` link |
| 3-14-0#40 `/` in Route Settings → Path works | screens.md | done | rewrote `screens.md:57-58` (type the path in Route Settings, error example **The path must start with '/'**, Router panel as the alternative; Route Parameters need a path) and `:61` (type a path to give a screen a route) |
| 3-14-0#41 Rename fields take every letter | add-widgets.md | done | removed the known-issues caveat `add-widgets.md:36`. Found the same caveat in `components.md` step 3 of params (removed) |
| 3-14-0#42 Shift-drag stays in the screen | select-and-edit.md | done | removed the caveat (`:27`) |
| 3-14-0#44 Long press no longer opens the menu with a mouse | select-and-edit.md | done | removed the sentence (`:26`) |
| 3-14-0#46 Empty Page device size | screens.md | done | updated `screens.md:14` (step 3) and `:20`; `templates.md:28` likewise |
| 3-14-0#61 Library search order, kept letter, Ctrl/Cmd+K, Insert key | library.md | done | `library.md:42-44` (groups **Project**, **Assets**, **Packages**, Nowa's picks first, `button` → **Button**), `:79` (removed "⌘⏎ on every system"), `:109` (keep typing), `:112` (Ctrl/Cmd+K switches to **Add...**) |
| 3-14-0#62 Add menu, kinds | library.md | done | the per-kind **Filter** is gone: `library.md:23` (**All** chip). Add menu table unchanged (still right) |
| 3-14-1#1 Zoom menu in the toolbar | boards.md | done | `boards.md:51` (replaced "There are no zoom buttons"), toolbar row `:79` |
| 3-14-1#2 Zoom and layer keys | boards.md, select-and-edit.md | done | `boards.md:47-49` (+/-, F or Shift+2, Shift+1, Shift+0); `select-and-edit.md:15` (Enter), `:20` (Shift+Enter), `:22` (Esc) |
| 3-14-1#4 View menu Tree/List/Grid | library.md | done | `library.md:12`, `:29`, `:71` (Grid has no details card) |
| 3-14-1#5 Paste to replace | select-and-edit.md | done | added `select-and-edit.md:95` and the menu row `:103` |
| 3-14-1#23 Outline names; right-click on a multi-selection | outline.md | done | `outline.md:22` (rows named by content), `:39` (menu acts on every selected row) |
| 3-14-1#26 New screens in the middle of the view | screens.md | done | `screens.md:16`; `templates.md:19` likewise |
| 3-14-1#27 Pasting SVG code | add-widgets.md, assets.md | done | added a bullet `add-widgets.md:49`; one sentence `assets.md:67` |
| 3-14-1#36-42 Handles, gradient, locked values, size label, Alt measure, guides, align/distribute | select-and-edit.md | done | added **Shape widgets on the board** `{#shape-widgets-on-the-board}` (`:59-77`: one table of 7 rows, one note, the `3.15.0-board-handles` video); renamed "Snapping and guides" to **Snap, measure and align** keeping `{#snapping-and-guides}` (`:79-85`: red guides with distances and equal gaps, size label with Auto/Expand, Alt to measure, Align/Distribute, gap drag); intro `:8` no longer says purple. Rows 43-45 (auto layout, wrapper chips, frame Container) stay with G04; the menu table links there |
| 3-14-1#46 Components closed until edited | components.md | done | rewrote "Edit inside an instance" `components.md:42` (click selects the whole instance; double-click or **Edit** in Details; board dims; **Editing ProductCard** … **Done**) and `:41` (open like a screen on its own canvas) |
| 3-14-1#50 **Child** row | add-widgets.md | done | `add-widgets.md:55` (**Child** with **+**, or **Add child...**), `:57` (picker opens from **Add child...** too) |
| 3-14-1#55 Right-click menu grouped | select-and-edit.md, outline.md | done | rewrote the table `select-and-edit.md:101-111` in the 3.18 order (Copy/Cut/Paste to replace, front/back + **Order**, Group/Ungroup, auto layout + Simplify wrappers, Align/Edit gradient/Flip, component entries, Add child/Replace with, Play/Export, Remove); removed the old screenshot and the paragraph after it; `outline.md:39` |
| 3-14-1#56 Outline on the board, closed at first | outline.md, index.md | done | rewrote `outline.md:12`; `index.md:28-31` (Outline top left of the board, Details top right, Variables next to Details) and removed `design-index-1.png` |
| 3-16#26 Board language preview | boards.md | done | added one paragraph `boards.md:39` (**All boards** → **Language**, preview only, link to localization.md) |
| 3-16#43 Components like design-tool instances | components.md, outline.md | done | `components.md:42-43` (double-click lands on the widget under the pointer; Ctrl/Cmd+click goes deep; params listed first); `outline.md:18` (a used component stays collapsed when selected) |
| 3-16#44 Layer chips gone; Ctrl peek | select-and-edit.md | done | one row `select-and-edit.md:21` (hold Ctrl, Control on a Mac). No chips anywhere on my pages |
| 3-17#19 Drop files from the computer | assets.md | done | rewrote `assets.md:84` (imports, places as its own board item, Add Missing Dependencies first, undo takes back the widget then the file); one clause `add-widgets.md:41` |
| 3-17#20 "Not saved: removed when you close this tab." | components.md | done | one paragraph `components.md:47` |
| 3-18#4 Library: Widgets/All chips, Show packages, Flutter, Assets group | library.md, add-widgets.md, assets.md, components.md | done | rewrote `library.md:10-29` ("Open the Library", "Choose where to look"), `:33`, `:42-46` (no **Recent**), `:86` (package rows); `add-widgets.md:13-14,41,48`; `assets.md:13-16,73,88`; `components.md:31-32,70` (no **Filter**) |
| 3-18#2 Packages managed in the Library (my part) | library.md | done | `library.md:8` (intro), `:25` (Show packages list), `:86` (package row menu), links to `code/packages.md` for the details |

## Found while reading

- `screens.md:74`: the Details **Rename** pencil is gone; rename by double-clicking the name at the top of **Details** (`nowa_ui/widget_details/widget_name_header.dart:88-97`).
- `screens.md:77`: "with the **Outline** floating at the top left" removed (every board has it now).
- `components.md:54`: "Expand **Variables** above **Details**" → open **Variables** next to **Details** at the top right of the board (`nowa_ui/project/board_workspace.dart`, `components/nboard_dock.dart`).
- `components.md` params step 3: the t/r/v/f caveat (fixed in 3.14.0, row 3-14-0#41) removed.
- `select-and-edit.md:31`: added one sentence for moves the board refuses ("… is repeated by a loop in the code. Move it in the code editor.", `designer/design_experience/move_guard.dart:19-20`, register 3-14-1#39).
- `index.md:29`: the toolbar has the zoom level; `index.md:30`: with nothing selected Details shows the board's settings (language too).
- `library.md:8,33`: the search covers project, assets and packages whatever **Show packages** says, and the chips no longer hide while searching (`nowa_ui/library/library_panel.dart:264-292,800-825`).

## Screenshots to retake

| Page | Image | What's different in 3.18.0 |
|---|---|---|
| select-and-edit.md | `img/docs/design/design-select-and-edit-2.png` (removed from the page) | Right-click menu is grouped: Copy, Cut, Paste to replace / Bring to front, Send to back, Order ▸ / Group … / Create component, Replace with... / Play, Export as image... / Remove |
| select-and-edit.md | `videos/docs/design/design-select-and-edit-1.mp4` (kept) | Guides are red with distances now (the video shows purple 3.13 guides); drop behaviour is unchanged |
| library.md | `img/docs/design/design-library-1.png` (replaced by `/img/whats_new/3.18-library-packages.png`) | Header: **Add** and **View**; **Widgets** / **All** chips and **Show packages** instead of four source chips and **Filter**. A capture of the default view (Project and Assets groups, **Upload assets**) would suit "Open the Library" |
| library.md | `img/docs/design/design-library-2.png` (removed) | Search groups are **Project**, **Assets**, **Packages**; no **Built-in** heading; `button` highlights **Button** first |
| add-widgets.md | `img/docs/design/design-add-widgets-1.png` (removed) | Same as above |
| add-widgets.md | `videos/docs/design/design-add-widgets-video.mp4` (kept) | Shows the four chips, **Filter** and the Packages/Built-in groups; the Ctrl/Cmd+K → type → Enter flow is unchanged |
| index.md | `img/docs/design/design-index-1.png` (removed) | Outline sits on the board (chip, closed at first), not in the side bar; top bar has no gear; Variables and Details are cards |
| assets.md | `img/docs/design/design-assets-1.png` (kept) | Highlighted Add menu → **Upload Assets...** is right; the chips row is old, and the Assets heading now has an **Upload assets** button |
| components.md | `img/docs/design/design-components-2.png` (kept) | Highlighted row menu is right; chips row and Filter are old |
| outline.md | `img/docs/design/design-outline-2.png` (kept) | Outline starts closed (chip); top bar has no gear; Variables/Details are cards |

## For other groups

- **G04** (`design/layout.md#rows-and-columns`, `reference/wrappers.md#padding`): the board handles live at `../design/select-and-edit.md#shape-widgets-on-the-board`; guides, size label, Alt measure and Align/Distribute at `../design/select-and-edit.md#snapping-and-guides` (heading now "Snap, measure and align"). The right-click table links `layout.md` (auto layout) and `../reference/wrappers.md` (Simplify wrappers) without anchors; point me at anchors if you add them.
- **G14** (`reference/shortcuts.md`): `select-and-edit.md:85` says every align key is on the shortcuts page (Alt/Option + A/H/D/W/V/S, Alt/Option + Shift + H/V, `designer/designer_setup.dart:60-67`). Please make sure they're listed, plus Shift+H / Shift+V flip and Enter / Shift+Enter / Esc for layers.
- **G08** (`test/instant-play.md`): `boards.md:66,102`, `index.md:47`, `select-and-edit.md:110` link the page with the text "Play your app on the board" and mean board **Play**. Fine if the page keeps covering board Play under a new title; tell me if the link text should follow the new title.
- **G09** (`code/packages.md`): `library.md:25,86` link the page without an anchor for adding, updating and removing packages from **Show packages**.
- **G11**: nothing new.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 32 embeds valid.
- `audience-check.py` on my pages: 2 hits, both UI text: `add-widgets.md:29` (the Problems message `'<package>' is imported but is not in the pubspec.`, unchanged from before) and `library.md:27` (alt text naming the menu entry **Show in pubspec**).
- Incident: once, at about 13:10, I ran `git stash` / `git stash pop` in the shared tree to compare the audience check with the committed pages. The pop succeeded and the stash list is empty, and the same files were modified before and after (`code/generated-code.md`, `design/index.md`, `design/screens.md`, `design/templates.md`, `design/themes.md`, `reference/widgets/index.md`), but for those few seconds those files read as `HEAD`. If another writer saw an edit to one of them fail around then, that's why. I won't stash again.

## Open questions

- Library previews: `library.md:71` still says Nowa's own widgets, screens, components and most assets show a preview and "other rows show an icon". Package widgets that run from source may preview too in 3.18 (`core/library/library_actions.dart:13-55`, `canPreview`); I left the sentence as it was.
- `templates.md:39` still says to add routes for a multi-file template's screens in the Router panel. Typing a path in Route Settings now adds a route too (`designer/details/route_details.dart:45-56`), so this could point at `screens.md#name-the-route`. I left it because it's still true.
