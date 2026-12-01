# Phase 16 writer log: G05 (Logic)

Pages: `docs/logic/actions.md`, `circuit.md`, `conditions.md`, `events.md`, `expressions.md`, `functions.md`,
`global-state.md`, `index.md`, `models.md`, `navigation.md`, `parameters.md`, `popups.md`, `router.md`, `variables.md`.
Every page was read top to bottom against `/home/user/nowa-3180`, and every changed fact was checked there. No new
pages, no moved pages. One heading renamed, its anchor kept (`router.md`, see below).

Checks: `site-checks.py` 0 problems; `check-videos.mjs` passes (32 embeds); `audience-check.py docs/logic/*.md`: 14 hits,
all on lines I didn't touch (`toJson`/`fromJson`, `TaskModel`, `lib/models`, `items.removeAt(0)`, `DateTime(...)`,
`isUserSignedIn()`, popups' await false positives). No new developer-only details.

**Base for diffs and counts:** `2e15707` (the plan commit). Two "WIP: phase 16 page updates in progress" commits
(`a68cfa6`, `746904d`, not mine) snapshotted my pages while I worked, so `git diff` against `HEAD` shows only the last
`router.md` edit. Use `git diff 2e15707 -- docs/logic`. I didn't commit.

## Plan rows

| Row | Page | Done | How, page:line | 3.18.0 ref |
|---|---|---|---|---|
| 3-16#17 Router not in the side bar | router, navigation | done | updated: `router.md:14` "Open the Router panel": select any screen, click the route icon (**Open Router Editor**) next to **Route Settings** in **Details**; `router.md:59` step 2 uses the same **Details**; `navigation.md:24`, `:32-35`, `:91` no longer say "Click **Router** in the sidebar". Removed the screenshot that highlights the sidebar icon (see Screenshots) | `designer/details/route_details.dart:118-137`; `core/editors/router_editor/router_editor_actions.dart:12-37`; sidebar entry removed in `2edd0cb2d` |
| 3-14-0#54 Redirect Logic bolt shows at once | router | done | updated `router.md:34` (table row: "the bolt button that takes its place") and `:60` (step 3: "A bolt button takes its place."); removed the 3.13 code-mode workaround and the link to `known-issues.md#redirect-logic-plus` | `router_block_view.dart:408-414` (`setState`) |
| 3-14-0#64 sentence case | router, models | done | updated `router.md:21` **Add sub-route**; `models.md:54` **Select all**, **Collapse all**, **Expand all** | `nowa_ui/routes/routes_tree.dart:182`; `nowa_ui/json_fields/json_fields_picker.dart:116-124` |
| 3-14-0#40 `/` in Details fields | navigation | done | updated `navigation.md:30-35` "Give a screen a path": set it in **Details** → **Route Settings** → **Path** (adds a route if there's none; a nested route must start with its parent's path, shown in red); removed the Router-panel steps and the 3.13 known-issue link; `:90` "Or type the whole path in **Path** yourself, such as `/product/:id`" replaces "use Path in the Router panel… in Nowa 3.13…" | `route_details.dart:45-57,142-150`; `go_router_routing_service.dart:113-141` ("No route shows this screen", "The path must start with '…'") |
| 3-14-0#55 caret before `}` | navigation | done | updated `navigation.md:112`: "with the cursor right before the closing `}`. Type `.id`"; the select-all warning and End/← tip removed | `core/fields/basic_fields.dart:115-141` (`_keepCaret`, caret at `offset + result.length + 1`) |
| 3-14-0#41 rename fields take every letter | variables, parameters, functions | done | updated `variables.md:37-38` (new variable selected with its name ready to edit; type and press Enter), `:108` (rename by double-click or **Details**); `parameters.md:22-23`, `:83`; `functions.md:66`. Every "t, r, v and f can trigger board shortcuts" clause and "**Details** is the safer place" removed | `nowa_ui/components/nrename_field.dart:46-47`; `core/widgets/code/declaration_list_widgets.dart:109-116` (`onAdd` starts the rename) |
| 3-14-0#56 Add Function starts the rename | functions | done | updated `functions.md:16`: "A function named `func` appears, selected, with its name ready to edit. Type a name and press Enter." | `declaration_list_widgets.dart:489-504` (`createDefaultFunction`) |
| 3-14-0#50 Create Variable... starting value | variables, expressions | done | updated `variables.md:77` and `expressions.md:30` (table row): starts with the value the property shows when that's a fixed value; otherwise **Default Value** can start empty, so check it. ("Starts empty if the property only shows its default" was wrong.) | `core/fields/field_link_menu.dart:411-439` (`linkInitializerFor`) |
| 3-14-0#52 functions in an event's link menu | events | done | updated `events.md:64`: click the event's name (such as **On Pressed**), open **LOCALS** and pick the function; or add it as a step in the event's Circuit | `core/fields/link_menu.dart` (`linkSuggestionType`, `linkMenuTypeFilter`) |
| 3-14-0#53 Circuit opens `for` / `switch`… | conditions | done | updated `conditions.md:74`: a `for` loop shows as one **For loop** node marked "Edit in code mode"; the rest stays editable; tip to prefer `forEach` / `while` kept | `code/models/block_to_circuit_visitor.dart:91-107`; `code/models/statement_node.dart:74-90` |
| 3-14-1-to-3-15-0#25 node titles name the receiver | circuit | done | added one sentence `circuit.md:66` (`emailController.clear`); updated the example `:72` "the node reads `sharedPrefs.getInt`" (was `getInt`) | `code/providers/expr_helper.dart:8-39`; `core/interpreter/suggestion.dart:481-503` (get = `sharedPrefs.getString`) |
| 3-14-1-to-3-15-0#28 await replaces onValue | circuit | done | added to `circuit.md:126`: turning **await** on for a node with **onValue** removes its **onValue** and **onError** with their steps, and undo doesn't bring them back | `code/fields/future_options.dart:10-45` (no undo record: `ignoreEvents`, no `tryRecord`) |
| 3-14-0#49 Globals lists every variable | global-state | done | updated `global-state.md:56`: lists each global state with its variables; open it from the Library to see its functions | `core/state_management/global_state_widgets.dart:59-63` (`onlyFinalVars: false`) |
| 3-14-0#62 New Model / New Global State open the file | global-state, models | done | updated `global-state.md:23` ("The new global state opens, ready for its variables and functions"), `models.md:25` ("Your new model opens, ready for its fields") | `lib/project/panels/library_panel/library_host.dart:148-154` (`_onAdded` opens the file) |
| 3-18#4 Library chips | global-state, models | done | updated `global-state.md:33`, `models.md:29`: "click **All** (the default, **Widgets**, hides …)" replaces "click **Filter** and choose **Global states** / **Models**"; merged with the old open step, so the steps renumber (one step shorter each) | `nowa_ui/library/library_panel.dart:806-825`; `nowa_ui/library/library_contract.dart:246-251` (default = Widgets) |
| 3-14-1-to-3-15-0#19 JSON uses Default Value | models | done | updated table row `models.md:38`: also used "when JSON data, such as an API's answer, leaves it out" | `core/interpreter/generators/json_generator.dart:72-84` |
| Decision 2 (Play) | events, actions, popups, navigation, router | nothing to do | my pages already say **Play** for board play; no "Instant Play" on them. `events.md:37` keeps its link text "Play your app on the board" to `test/instant-play.md` (fits the reworked page; retitle the link if G08 prefers) | |

`index.md`, `actions.md` and `popups.md` had no plan rows; their only change is the category rename below.

## Found while reading

1. **Switching an older project to GoRouter is no longer reachable.** The Router sidebar entry was the only caller of
   `OpenRouterEditorIntent` in a Navigator project; **Route Settings** (the other caller) hides itself when the project
   isn't GoRouter (`route_details.dart:118`), so **New Router System** / **Enable GoRouter** can't be opened in 3.18.0
   (`router_editor_actions.dart:33-36` is dead for users; no shortcut, menu, command palette or AI tool reaches it).
   Rewrote `router.md` "Switch an older project to GoRouter" as **"Older projects that use the Navigator"**, anchor kept
   with `{#switch-an-older-project-to-gorouter}` (`router.md:91-93`): older projects, and one saved from the **Simple app**
   playground (`core/playground/playground_starter.dart:10`, `createDefaultBundle`), use the Navigator, have no
   **Route Settings** and no Router panel, and Nowa doesn't switch an existing project; projects created from the
   dashboard use GoRouter (`projects_view_provider.dart:275-278`). The `:::warning` went with the steps. Also updated the
   front-matter description, `router.md:10`, `:54` (Before you start), `navigation.md:10`, `:24` ("Select a screen: in a
   GoRouter project, its **Details** shows **Route Settings**", the routing service is picked from the app's code:
   `core/plugin.dart:144`) and `:145`.
2. **Circuit category MATERIAL is now MATERIAL_UI.** Category names come from the library URI
   (`core/interpreter/library.dart:48`, upper-cased in `core/fields/link_menu.dart:335`), and the built-in Material
   library's URI is `package:material_ui/material_ui.dart` (`core/interpreter/libraries/material_library.dart:18-19`;
   3.13 had `package:flutter/material.dart`). Same library object for projects not updated, so every project shows
   **MATERIAL_UI**. Updated `circuit.md:45`, `conditions.md:56`, `actions.md:124`, `popups.md:48`, `:93`, `:94`, `:100`.
   `showDialog`, `showModalBottomSheet`, `showBottomSheet`, the date/time/range pickers and `showAboutDialog` are all
   still in it. **DART:CORE**, **SERVICES**, **NOWA_RUNTIME**, **DART:ASYNC** are unchanged.
3. **Variables is a docked panel.** With **Details** open (the default), **Variables** is an icon button in the
   **Details** header (tooltip **Variables**); it opens as a card above **Details**; with every panel closed, both are
   chips. Updated `variables.md:28` (wording matches `get-started/editor-tour.md:70`).
   `nowa_ui/project/board_workspace.dart:61-90`; `nowa_ui/components/nboard_dock.dart:36-40,108-131`.
4. Checked and unchanged (no edit): Router editor labels (**Add Route** → **Route**, **Delete route**, **Remove Route**,
   **Router Configuration**, **Initial Location**, **Remove # in URLs**, **Full Path**, **Screen**, **Edit Function**,
   **Add Query Parameter**, **Screen Parameters**); add-node menu (**All nodes for this circuit**, its five top items,
   **LOCALS**, **GLOBALS**, **OPERATORS**, **SHARED PREFERENCES**, **GENERAL**, **EXPRESSIONS**); Circuit node menu
   (**Remove**, **Move up**, **Move down**); **Future Options**; **Hot Fix** / **Dependencies**; link menu items and
   **Link** title; **Select type** / **As List** / **show more...** / **Load More**; Conditional / Math / Logical popups;
   **Custom Expression...** dialog (**Eval**); **Create...** / **Pick a constructor** / **Default**; Generate Models
   steps, **Save and Open**, `lib/models`, `Root`; New Model / New Global State dialog (**Class name**, **Path**,
   **Submit**); Globals (**Create global state**, **Pick global state**, **Detach global state**, **Open in new tab**);
   **Notifier Builder**, **Visibility**, **Dismissible**, **Refresh Indicator** wrappers; button **+** / **Edit** with
   bolt, **Enabled** / **Compute** and its error text; widget picker still opens on **Components**; board **Play**
   routing (`designer/play_mode/play_mode.dart:269-285,467-491`, unchanged); status-bar log line opens **Logs**
   (`nowa_ui/status_bar/status_log.dart:37-49`); **Project Details** → **Shared Preferences** → **Clear**;
   `showMediaPicker` options and **Choose Source**; the in-use dialog on remove.
5. In a global state's functions, **GLOBALS** no longer lists **Navigator**, **GoRouter**, **Media Query** and **Show
   snackbar** (only where a screen context exists: `core/state_management/global_state_suggestions.dart`).
   `navigation.md:141` already says a global state's functions can't use Navigator or GoRouter nodes, so no edit.

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| `router.md` (was `:16`, **removed**) | `/img/docs/logic/logic-navigation-2.png` | Highlights the **Router** sidebar icon, which 3.18.0 doesn't have. New capture: a screen selected, **Route Settings** in **Details** with the route icon (**Open Router Editor**) highlighted, then **Router Settings** (Routes list, Type, Redirect Logic, Full Path, Path, Screen, Route Parameters). No release-notes image covers it. |
| `parameters.md:60` | `/img/docs/logic/logic-parameters-1.png` | Shows **Variables** as a separate collapsed bar above **Details**, and the old Details header with the pencil (**Rename**) button. In 3.18.0, **Variables** is an icon in the **Details** header and the name is renamed by double-click. The highlighted **Page Title** field is still right. Alt text says "The Variables tile above Details is collapsed": change it with the retake. |
| `variables.md:32` | `/img/docs/logic/logic-variables-1.png` | Minor: 3.13 tiles. The 3.18.0 cards have an icon in each header and closed panels as header icons. Content (Params / Variables / Functions, Name / Type / Default Value / Remove) is still right. |
| `models.md:56` | `/img/api2/post/model-select-data.jpg` | The **Select Data** step was rebuilt: **Select all**, **Collapse all**, **Expand all** (alt text still says "Select All", matching the old image). |

## For other groups

- **G11** (`code/generated-code.md`): `:233` "**MATERIAL** also has `showMenu`…" → **MATERIAL_UI** (found-while-reading 2).
  `:48` "Don't use **Enable GoRouter** in the Router panel for this": **Enable GoRouter** can't be opened in 3.18.0
  (found-while-reading 1), so the clause can go. `:218` "To move one to GoRouter, see [Switch an older project to
  GoRouter](../logic/router.md#switch-an-older-project-to-gorouter)": the anchor still resolves, but the link text
  promises a switch; suggest "See [Older projects that use the Navigator](../logic/router.md#switch-an-older-project-to-gorouter)."
- **G07** (`integrations/deep-links.md:48`): "An older project that uses Navigator shows **Enable GoRouter** in the
  **Router** panel, which lists deep linking as built in for GoRouter…" is wrong in 3.18.0 (no way to open it). Suggest:
  "An older project that uses Navigator has no route paths for links to point to: see [Older projects that use the
  Navigator](../logic/router.md#switch-an-older-project-to-gorouter)."
- **G15** (`troubleshooting/known-issues.md`): my pages no longer link `#slash-in-details` or `#redirect-logic-plus`, so
  both sections can be deleted without breaking links from `logic/`.
- **G03** (`design/screens.md:57`): `navigation.md` now sets a path in **Details** → **Route Settings** → **Path** (row
  3-14-0#40); `screens.md:57` still sends readers to the Router panel for it. Same row on their side.
- **G14** (`reference/glossary.md:55`, Router: "The sidebar panel that…") and **G01** (`get-started/editor-tour.md:54`,
  Router row) are already in their plan (3-16#17). Use "open it from a screen's **Route Settings** (**Open Router
  Editor**)" to match `router.md:14`.

## Open questions

1. **Product gap, for the team:** with the sidebar entry gone, a Navigator project (older, or saved from the **Simple
   app** playground) has no way to reach **Enable GoRouter**. The docs now say Nowa doesn't switch an existing project.
   If the team wants switching back (for example via **Route Settings** in Navigator projects), `router.md#switch-an-older-project-to-gorouter`
   is the place to restore the three steps.
2. I didn't suggest Nowa AI for the switch: Nowa detects GoRouter from the app's code at load (`core/plugin.dart:144`),
   but whether an AI-written router matches what the Router panel expects (`globals/router.dart`) isn't verifiable here.

## Totals

Pages changed: 13 of 14 (`index.md` unchanged). Words, `2e15707` → now: 23,111 → 22,938 (−173).

| Page | `--word-diff=porcelain` +/− lines | Words before → after |
|---|---|---|
| actions | +2 / −2 | 1965 → 1965 |
| circuit | +5 / −3 | 2078 → 2122 |
| conditions | +5 / −5 | 1429 → 1449 |
| events | +4 / −4 | 1202 → 1215 |
| expressions | +5 / −6 | 1651 → 1645 |
| functions | +4 / −6 | 1160 → 1123 |
| global-state | +14 / −14 | 1402 → 1410 |
| index | 0 / 0 | 937 → 937 |
| models | +13 / −14 | 1397 → 1412 |
| navigation | +28 / −29 | 2461 → 2416 |
| parameters | +7 / −8 | 1262 → 1230 |
| popups | +5 / −5 | 2828 → 2828 |
| router | +26 / −32 | 1602 → 1492 |
| variables | +17 / −19 | 1737 → 1694 |
