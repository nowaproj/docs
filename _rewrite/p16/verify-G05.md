# Phase 16 verifier log: G05 (Logic)

Verifier for the writer's work in `write-G05.md`. Pages: `docs/logic/actions.md`, `circuit.md`, `conditions.md`,
`events.md`, `expressions.md`, `functions.md`, `global-state.md`, `index.md`, `models.md`, `navigation.md`,
`parameters.md`, `popups.md`, `router.md`, `variables.md`. Code: `/home/user/nowa-3180` (3.18.0, read-only).

Diffed with `git diff origin/main -- docs/logic` (`origin/main` and the writer's base `2e15707` are identical for
`docs/logic`). I didn't commit or run `yarn build`, and I edited only G05 pages.

## What I checked

1. **Every changed line** in the 13 changed pages, against the code (refs below).
2. **All 16 plan rows for G05** are done: 3-16#17, 3-14-0#40, #41, #49, #50, #52, #53, #54, #55, #56, #62, #64,
   3-14-1-to-3-15-0#19, #25, #28, 3-18#4. I also checked the logic rows under **Not in the changelog** in every register.
3. **A label sweep.** I took every bold label on the 14 pages and looked for it in 3.18.0 Dart sources. Every label
   I couldn't find is one of these: a name made from a parameter (**Barrier Color**, **On Changed**...), a category
   name in capitals (**LOCALS**, **DART:CORE**...), a heading on a doc page, or an example label (**Add task**). There
   are no logic rows in `gone-labels.tsv`.
4. **The user's constraints.** Pages were updated in place, with no "now", "new" or version wording on changed lines
   and no duplicate sections. Word counts against `origin/main`: router 1602 → 1497, navigation 2461 → 2416, circuit
   2078 → 2129, conditions 1429 → 1445; the others are within ±45. `audience-check.py docs/logic/*.md` gives 14 hits,
   all on lines nobody changed in this phase.
5. **Links, anchors and media.** `site-checks.py` reports 0 problems. `check-videos.mjs` passes (31 embeds). The old
   anchor `#switch-an-older-project-to-gorouter` is kept on the renamed heading. Removing
   `logic-navigation-2.png` from `router.md` leaves no broken reference.

## The main question: can a Navigator project still switch to GoRouter in 3.18.0?

**Confirmed: no.** Nothing in 3.18.0 lets a user reach **New Router System** or **Enable GoRouter**. Evidence:

| Way in | 3.18.0 | Ref |
|---|---|---|
| Callers of `OpenRouterEditorIntent` (the only thing that opens `RouterMigrationEditor`) | Two callers. The first is the **Open Router Editor** button in **Route Settings**. The second runs only after a migration finishes. | `designer/lib/src/details/route_details.dart:133`; `core/.../router_editor/router_editor_actions.dart:34,77` |
| **Route Settings** in a Navigator project | Not shown: `if (!isGoRouter) return const SizedBox.shrink();` | `route_details.dart:17-18,118` |
| **Enable GoRouter** (`MigrateToGoRouterIntent`) | Its only caller is the button inside `RouterMigrationEditor` | `router_migration_editor.dart:33-36`; registered in `lib/setup_general_actions.dart:129` |
| Automatic migration on open | `GoRouterMigration` isn't in `MigrationService.migrations` | `core/.../migrations/migration_service.dart:24-31,253` |
| Side bar | `SideBarPanel { assistant, library, files, themes, search, git, data }`, with no Router. 3.13.0 had the `fullPanelIcons` Router entry. | `nowa_ui/.../side_bar/side_bar_contract.dart:8`; `lib/project/side_bar_mapper.dart:10-17`; `nowa-3130/lib/project/side_bar.dart:100-111` (removed in `2edd0cb2d`, 3.16.0) |
| Command palette | `showCommandPalette` lists files, widgets, templates and attachments. It has no command or intent list. | callers: `core/actions/tab_actions.dart:39`, `core/widgets/widget_picker.dart:143`, `designer/details/widget_details.dart:68`, `core/services/templates/add_template_action.dart:46`, `core/settings/sharing_settings.dart:225`, `ai/ui/attachement_menu.dart:13` |
| Shortcuts and menus | No `Shortcuts` map or `NMenuEntry` invokes either intent (grep of the whole tree) | |
| Project settings | Settings pages: Project Details, Deployment, Permissions, Git, Sync, Run, Constants, the integration pages and Firebase. None of them is about routing. | `core/settings/project_settings.dart:26-42`; `data/.../firebase_plugin.dart:79` |
| Nowa AI tools | No routing or migration tool, and the only intent the AI invokes is `StartTypingIntent` | `packages/ai/lib` (grep `migrat`, `gorouter`, `Intent()`); `ai/ai_actions.dart:7` |
| A tab restored from the last session | Only `FileEditor` tabs are saved, so a migration tab can't come back | `core/providers/editor_provider.dart:148-171` |
| Navigator node | Shows the note "To use named routes, use GoRouter navigation instead." and no button | `code/customizations/navigator_field.dart:106-115` |
| Notification actions | Only `/walkthrough`, announcement popups and URLs | `core/announcements/widgets/notification_action_handler.dart` |

Which routing a project uses is decided once, when it opens, from `MaterialApp.router` (`core/plugin.dart:141-144`).
Only a code change followed by reopening the project would make Nowa treat a project as GoRouter. That's a code edit,
by hand or by an AI agent, not a Nowa option, and I couldn't check that hand-written code would work with the Router
panel. Where projects come from:
- New projects from the dashboard and prompt-to-app use `createGoRouterBundle` (`projects_view_provider.dart:82-87,275-278`;
  `start_project_provider.dart:17-19`; `prompt_to_app_page.dart:60`).
- The **Simple app** playground uses `createDefaultBundle`, which is Navigator (`playground_starter.dart:10`). Saving it
  uploads the files as they are (`lib/playground/playground_save.dart:16-21`).
- Imported and cloned projects keep their own code (`start_project_provider.dart:38-50`).

So `router.md#switch-an-older-project-to-gorouter` (now "Older projects that use the Navigator") and the
`navigation.md` lines that no longer offer a switch are right. I made one wording fix (below).

## Writer's claims I confirmed (no change needed)

- `router.md:14`, `:59`, `navigation.md:32-35`, `:91`: open the Router from a screen's **Route Settings** → route
  icon, tooltip **Open Router Editor** (`route_details.dart:124-136`). **Route Settings** sits in the Scaffold's
  **Details** (`designer/details/widget_fields.dart:246-251`).
- `navigation.md:33`: **Path** adds a route if the screen has none (`route_details.dart:49-55`). `:35`: the
  error text for a nested route, "The path must start with '…'", shows on the field
  (`core/project/env_services/go_router_routing_service.dart:113-131`).
- `navigation.md:112`: after you pick a `$` value, the caret sits before the closing `}` (`core/fields/basic_fields.dart:115-131`).
- `router.md:34`, `:60`: **Add Redirect Logic** turns straight into the bolt button (`router_block_view.dart:408-414`).
- `router.md:21`: **Add sub-route** tooltip (`nowa_ui/.../routes/routes_tree.dart:182`). `models.md:54`: **Select
  all**, **Collapse all**, **Expand all** (`nowa_ui/.../json_fields/json_fields_picker.dart:116-126`, the picker the
  Generate Models dialog uses: `core/model_generator/.../selecting_data_section.dart:78`).
- **MATERIAL_UI** in `circuit.md:45`, `conditions.md:56`, `actions.md:124`, `popups.md:48,93,94,100`. A library
  category's name is `lib.name` (`core/interpreter/services/suggestion_service.dart:25`): the last URI segment
  (`core/interpreter/library.dart:48`), upper-cased (`core/fields/link_menu.dart:335`). Material's URI is
  `package:material_ui/material_ui.dart` (`material_library.dart:19`). A project not updated to material_ui gets the
  same library through `legacyDesignLibraries` (`library.dart:383-386`), so every project shows **MATERIAL_UI**.
  `showDialog`, `showModalBottomSheet`, `showBottomSheet`, the date, time and range pickers, `showAboutDialog` and
  `showMenu` are all in it.
- `conditions.md:74`: the **For loop** node has the subtitle **Edit in code mode** (`code/models/block_to_circuit_visitor.dart:91`;
  `statement_node.dart:76-90`).
- `circuit.md:126`: turning **await** on replaces the `.then(...)` call, which removes **onValue**, **onError** and
  their steps (`code/fields/future_options.dart:10-39`). It runs inside `ignoreEvents` and records nothing. Undo only
  replays recorded actions (`core/providers/undo.dart:209-236,294`), so <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd>
  can't restore them.
- `circuit.md:66`, `:72`: node titles name the object the step acts on (`code/providers/expr_helper.dart:8-39`, used by
  `code/models/expr_node.dart:15-19,41-45`). Shared Preferences' **get** is `sharedPrefs.getString`
  (`core/interpreter/suggestion.dart:498-502`).
- `events.md:64`: an event's link menu lists functions under **LOCALS** (`core/interpreter/suggestion.dart:466-472`;
  `link_menu.dart:438-451`).
- `variables.md:77`, `expressions.md:30`: a new variable's starting value comes from `linkInitializerFor`
  (`core/fields/field_link_menu.dart:411-439`). It uses a constant the field already holds, else the parameter's own
  bool, number or enum default, else empty for a nullable type, else the type's default.
- `variables.md:37-38`, `:108`, `parameters.md:22-23`, `:83`, `functions.md:16`, `:66`: adding a variable, param or
  function selects it and opens its name field (`core/widgets/code/declaration_list_widgets.dart:109-116,489-504`). A
  double-click renames it (`core/widgets/code/variable_widgets.dart:39,124`). The rename field takes every key
  (`nowa_ui/.../components/nrename_field.dart:45-47`).
- `variables.md:28`: **Variables** and **Details** are docked panels at the top right of the board. A closed panel
  appears as an icon in the top open card's header, with its title as the tooltip. Order: Comments, Variables, Details
  (`nowa_ui/.../project/board_workspace.dart:61-90`; `nowa_ui/.../components/nboard_dock.dart:113-131,320,340-350`).
- `global-state.md:23`, `models.md:25`: a file made from the Library's **Add** menu opens
  (`lib/project/panels/library_panel/library_host.dart:148-154`; `lib/project/panels/files_panel/add_lib_menu.dart:26-31,63-80`).
  `global-state.md:33`, `models.md:29`: the **Widgets** and **All** chips, with **Widgets** the default
  (`nowa_ui/.../library/library_panel.dart:806-816`; `library_contract.dart:243-251`).
- `global-state.md:56`: **Globals** lists all of a global state's variables (`core/state_management/global_state_widgets.dart:61-63`).
- `models.md:38`: when JSON leaves a field out, the model falls back to its **Default Value**
  (`core/interpreter/generators/json_generator.dart:68-83`).
- `actions.md:80`: **Project Details** → **Shared Preferences** → **Clear** (`core/settings/project_detail_settings.dart:45-66`).

## Changes I made

| Page | Change | Reason, code ref |
|---|---|---|
| `router.md:93` | ~ "Nowa doesn't switch an existing project to GoRouter" → "Nowa has no option to switch an existing project to GoRouter" | Nowa has no option for it (evidence above). The old wording also seemed to rule out switching by editing the code, which works in principle (`core/plugin.dart:141-144`). |
| `router.md:21` | ~ "Hover a route and click **+** (**Add sub-route**) to nest…" → "Hover a route, click **+** (**Add sub-route**) and choose **Route** to nest…" | The **+** opens the same **Add Route** popup as the header button, where you pick **Route** (`router_block_view.dart:202-206`; `router_context_menus.dart:23-32`). |
| `router.md:5` | ~ keyword `Add Sub-Route` → `Add sub-route` | Matches the label (`routes_tree.dart:182`). |
| `conditions.md:74` | ~ "Other kinds, such as a `for` loop, show as one **For loop** node marked "Edit in code mode"" → "A `for` loop shows as one **For loop** node marked **Edit in code mode**" | `for` is the only other kind of loop. A `do`-`while` loop is a `WhileStatement` and shows as a **While** node (`core/interpreter/block_tree.dart:1686,1693`). The style guide puts UI labels in bold. |
| `circuit.md:150` | ~ "To see the details, click a section title: it opens that part of the project settings." → "click **Permissions:**, which opens the permissions in the project settings (`#set-permissions`). Packages are managed in the Library: see [Add packages](../code/packages.md)." | Missed by the plan and the writer: the Settings → **Packages** page is gone (plan decision 5). **Packages:** still calls `ProjectSettings.openSettings(key: 'Packages')` (`core/fields/expression_builder/expression_dependencies.dart:49`). No page has that name (`core/settings/project_settings.dart:26-42`), and `_navigate` ignores unknown names (`:174-179`), so it doesn't open a Packages page. **Permissions:** opens the **Permissions** page (`core/settings/permissions/permission_settings.dart:12`). |
| `events.md:37` | ~ link "[Play your app on the board](../test/instant-play.md)" → "[Play a screen](../test/instant-play.md#play-a-screen)" | Plan decision 2: **Play** plays one screen or component, and G08 renamed the page to "Play your app instantly". The anchor exists (`test/instant-play.md:13`). |

After the fixes: `site-checks.py` reports 0 problems, `check-videos.mjs` passes, and `audience-check.py` finds no new
hits.

## What I couldn't confirm

- Whether a hand-written GoRouter setup (`MaterialApp.router` + `lib/globals/router.dart`) behaves fully in the Router
  panel after reopening. The docs don't suggest it, and that's right for this audience.
- `router.md:14` "**Router Settings** opens in the workspace". It's the router file's view name
  (`router_block_view.dart:26`), shown as the view chip in the top bar (`lib/project/top_bar_mapper.dart:105-118`). I
  didn't run the app to see where the view sits.

## Open questions

1. **Product gap (same as the writer's):** a Navigator project has no way into **Enable GoRouter** in 3.18.0.
   `router_editor_actions.dart:33-36` and `router_migration_editor.dart` can't be reached. If the team brings switching
   back, for example through **Route Settings** in Navigator projects, restore the steps at
   `router.md#switch-an-older-project-to-gorouter`.
2. `navigation.md:20` still says "New projects (since Nowa 3.5)". The line predates this phase. Keep it or drop the
   version?

## For other groups (not edited by me)

- **G03** `design/screens.md:55`: the link text "Switch an older project to GoRouter" promises a switch that doesn't
  exist. Suggest "For an older project, see [Older projects that use the Navigator](../logic/router.md#switch-an-older-project-to-gorouter)."
- **G11** `code/generated-code.md:48` ("Don't use **Enable GoRouter** in the Router panel…") can lose that clause: the
  button can't be reached. `:218` should get the same link text as above. `:238` **MATERIAL** → **MATERIAL_UI**.
- Other pages that say a **Dependencies** section title opens "that part of" the settings: none found beyond `circuit.md`.

## Fixes per page

router 3, circuit 1, conditions 1, events 1; actions, expressions, functions, global-state, index, models, navigation,
parameters, popups, variables 0.
