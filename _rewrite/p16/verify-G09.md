# Phase 16 verifier log: G09 (Code: packages, files, limitations)

Pages: `docs/code/packages.md`, `limitations.md`, `files.md`, `index.md`, `code-mode.md`, `custom-code.md`. Diffed
against `origin/main` (WIP commits `a68cfa6` and `746904d` hold the writer's edits). Every changed line checked in
`/home/user/nowa-3180`; each page then read top to bottom against 3.18.0 (bold labels grepped). Code refs below are
relative to `/home/user/nowa-3180`. Not committed, no `yarn build`.

## What I checked

| Area | Result | 3.18.0 ref |
|---|---|---|
| Library packages view: **Show packages** / **Show the project** (box icon right of **Widgets** and **All**), **Packages** heading with **Add package** (+), list order project → **Flutter** → pubspec packages with version | Right | `nowa_ui/lib/src/library/library_panel.dart:255,296-305,323,806-825`; `core/lib/src/library/library_service.dart:362-399,452-461` |
| Right-click menu: **Change version** (<kbd>F2</kbd>, pub.dev versions only), **Show in pubspec** (code mode at the line), **Remove** + confirm text; View Only gets no add, change, remove or source entries (**Show in pubspec** stays) | Right | `lib/project/panels/library_panel/library_host.dart:64-80,196-230,290-330` |
| Git / path rows show **git** / **workspace**, no **Change version**; `sdk:` packages have no row | Right | `library_service.dart:385,404-418`; `library_host.dart:292-296` |
| Status icons and tooltips: bolt **Built into Nowa**, code **Runs from source**, warning **Runs from source, with problems**, square **Placeholders**, red **Could not load from source: …**, red **Not loaded: …**, warning for a version Nowa doesn't ship | Right | `library_panel.dart:1100-1140`; `core/lib/src/interpreter/packages/package_service.dart:107-140` |
| **Load from source** / **Use placeholders** / **Retry loading from source** / **Copy diagnostics**; choice saved in `.nowa/settings.json` (shared) | Right | `library_host.dart:235-258`; `package_source.dart:31-80` |
| The 14 default source packages | Right: `animate_do`, `animated_text_kit`, `badges`, `dotted_border`, `flutter_html`, `flutter_rating_bar`, `flutter_slidable`, `flutter_spinkit`, `flutter_staggered_animations`, `flutter_widget_from_html_core`, `like_button`, `markdown_widget`, `percent_indicator`, `shimmer`; `fl_chart`, `flutter_quill`, `flutter_markdown_plus` opt-in because they load slowly; plugins refused | `package_source.dart:38-56,419-421` |
| Built-in examples (`provider`, `go_router`, `google_fonts`) | Right (`libraries` / `loadLibraries` set → `isBuiltIn`) | `dart_package.dart:65-215`; `package_config.dart:89` |
| New Package dialog, "Adding `<name>`..." card at the bottom right, loading progress card | Right | `core/lib/src/library/add_package_dialog.dart:60-160`; `package_service.dart:286-291,340`; `lib/project/banners/package_loading_banner.dart`, `nowa_banner_host.dart:14`; `nowa_ui/lib/src/project/project_page.dart:76` |
| **Update for Flutter 3.50.1** card: offered on every open until done, **Update** / **Set up Git & update**, "Before the Flutter 3.50.1 update" commit, packages and Android files, check, **Fix with AI**, **Review changes**, close = **Later**, "`<name>` needs this update.", package refused if put off | Right | `core/lib/src/migrations/material_ui_update.dart:32-47,64-125,189-232,350-536`; `core/lib/src/plugin.dart:46`; `package_service.dart:416-423`; `core/lib/src/widgets/fix_with_ai_button.dart:59` |
| Stripe, **YouTube Player**, **Pin Code Field** need the update | Right: their pinned releases (`flutter_stripe` ^15, `youtube_player_flutter` ^10, `pin_code_fields` ^10) are in `_onMaterialUi`; **Enabled** and widget insertion go through `addPinnedPackage` → `_addToPubspec` | `material_ui_update.dart:32-44`; `core/lib/src/settings/settings_widgets.dart:92`; `package_service.dart:328-336`; `widgets_to_add.dart:539,754` |
| **Page indicator migration** and **Web View update**: one button, **Migrate** | Right | `migration_service.dart:121-150,205-250`; `web_view_migration.dart:13-140` |
| `nowa_runtime` raised only when the constraint rules out the needed version, held on projects not on `material_ui` | Right | `package_service.dart:300-306`; `version.dart:30` |
| Packages changed outside Nowa (Git pull, Nowa AI, local watcher), "Could not apply the packages changed outside Nowa:" in Logs; **Pub get** in Logs | Right | `package_service.dart:451-460`; `git_manager.dart:884`; `ai/lib/src/tools/data_file_check.dart:98`; `local_file_service.dart:319`; `core/lib/src/panels/logs_and_errors_panel.dart:80` |
| Package problems (**Fix** reloads a failed package; another host has no **Fix**) | Right | `package_service.dart:800-840` |
| limitations: play-controls warning, placeholders, stand-in values and log lines, skipped code kept, Dart table, mixins, "These do work", extendable Flutter classes, `TextStyle` warning, `part of`, status bar error count | Right, except the two lines fixed below | `play_mode.dart:553`; `mock_dynamic.dart:148`; `declaration_hybrid.dart:37`; `ast_to_block_visitor.dart:955-975,1660-1765`; `declaration_runtime.dart:432-480`; `block_problems.dart:409`; `block_tree.dart:8826-8846`; `block_object.dart:255-330,354`; `lib/status_bar.dart:71` |
| files: Library description, new model opens and widens the list, Files tree right-click **New File...** / **New Board...** / **Import asset...** / **New Folder...**, hidden dot folders, `.gitignore` in local search, **Replace in file** (no confirm), Symbols file on every row | Right | `library_host.dart:133-160`; `files_tree_host.dart:16,368-384,470-490`; `file_service.dart:285-287`; `search_panel.dart:392`; `search_host.dart:217-245` |
| code-mode: `<>` at the right of the top bar, next to **Run**; **Play · App** links `test/instant-play.md#instant-play` (anchor exists on G08's page) | Right | `nowa_ui/lib/src/top_bar/top_bar.dart:120-135`; `lib/project/top_bar_binding.dart:288-292`; `lib/project/run/play_hosts.dart:52-60` |
| index: only changed code rewritten, `@NowaGenerated` + runtime import on first visual edit, whole-file fallback | Right | `core/lib/src/interpreter/source_printer.dart:5-37` |
| custom-code: `material_ui` imports, **Variant** section on a board canvas, `geolocator` stand-in | Right | `core/lib/src/interpreter/library.dart:383-393`; `designer/lib/src/details/canvas_variants.dart:10-20`; `variant_section.dart:30` |
| Labels still present on the unchanged parts of code-mode, custom-code, index (28 labels grepped) | All present | |
| Plan rows | All 28 G09 rows done (see `write-G09.md`) | |
| Constraints | Updated in place, no duplicate sections, no "now / new" wording left (one "now" removed, below), no Nowa version numbers left | |
| Links, anchors, media | Kept anchors `#open-the-packages-page`, `#page-indicator-migration`, `#change-a-version`, `#how-nowa-loads-your-packages`; `#flutter-update` and `#choose-how-the-board-shows-a-package` resolve (4 and 3 inbound links). `/img/whats_new/3.18-library-packages.png` exists and its alt text matches the image | |
| Checks | `site-checks.py`: 0 problems. `check-videos.mjs`: 31 embeds, 27 MP4s OK. `audience-check.py` on the six pages: 0 | |

## Changes I made

### `docs/code/packages.md` (orchestrator decisions 1 and 2): 1,903 → 1,626 words (origin/main: 1,334)

Both new sections kept. The cuts remove lists and repeats:

- `~` "New projects start with seven": the seven-package list → three examples (`material_ui`, `cupertino_ui`, `nowa_runtime`). The full list is on `generated-code.md:575`.
- `~` "See your packages" paragraph: the icon sentence merged into the list sentence; `−` "To find one, type its name in the search box."
- `~` Add step 4 shortened; `−` "Nowa adds the package to `pubspec.yaml`, loads it …, and refreshes **Problems**." (repeats the intro).
- `~` The three dialog messages → "If a field is empty, or the package is already installed or isn't on pub.dev, the dialog says so."
- `~` **Add Missing Dependencies** paragraph shortened (the link to Add widgets stays).
- `~` Change a version: the `flutter pub get` sentence merged into step 2; the git/workspace note shortened.
- `~` Remove: `flutter pub get` merged; View Only line → "see the packages but not change them".
- `~` Board table: Bolt row three examples instead of six, "the tooltip names both" dropped; "Fourteen popular packages, such as …" (five names) → "Popular packages such as `shimmer`, `badges` and `percent_indicator`"; `flutter_quill` dropped; the **Could not load from source** sentence shortened; `−` "**Run** always shows every package for real." (said in Next steps and on limitations.md).
- `~` How Nowa loads: the first bullet shortened, and the two quoted **Problems** messages (another host, dev dependency) replaced by "if your code imports one, **Problems** tells you": both are quoted in full on `test/problems.md:56-57` and `troubleshooting/index.md:59`. **Not loaded** bullet shortened.
- `−` "(`^0.4.0` in Nowa 3.18)" from the `nowa_runtime` bullet (decision 2). The fact is on `generated-code.md:581`.
- `~` "moves packages … to their new releases" → "to their releases for Flutter 3.50.1".
- `~` "Some package releases need the update, such as `go_router` 18 or `flutter_stripe` 15, which Stripe uses." → "Turning on Stripe or adding a **YouTube Player** or **Pin Code Field** needs the update too, as does a recent release of some packages, such as `go_router`." No-code path first, no version numbers (refs above). The majors stay on `generated-code.md:579`.
- `~` "Other updates for older projects" intro: "a few things your project now keeps itself" → "things that older versions of `nowa_runtime` came with, such as the dots of a Page View or the Web View" (no "now").
- `−` the quoted Page indicator notice text (the bullet says the same) and `~` its failure quote → "a red message says why".
- `~` Web View bullet: the three package names → "the packages the web view needs" (listed on `generated-code.md:604`); `−` "the project stays as it was": the packages are added before the step that can fail, so a failed update can leave them in the pubspec (`web_view_migration.dart:70-82`).
- `~` **Show in pubspec** merged into the first sentence of "Edit pubspec.yaml yourself".

### `docs/code/limitations.md`: 2 fixes

- `~` `super(...)` line: "To a widget, a `State` or a Flutter class, it passes on only its named arguments" → "… or most Flutter classes …". The bridged `Color`, `ScrollController`, `RenderShiftedBox` and `TextSelectionGestureDetectorBuilder` get positional arguments too (`TakesSuperArguments`: `core/lib/src/interpreter/bridge_render.dart:39-45,1271,1305,1413`; `declaration_runtime.dart:2133-2136`).
- `~` `catch` line (writer's open question 1): "The object a `catch` gives you isn't the one that was thrown, so reading its fields gives `null`." → "When a `catch` catches an object of a class you wrote, reading its fields gives `null`." `throw` throws the instance itself (`block_tree.dart:2142-2144`), but `CatchClause.mapScope` wraps it in a new `ValueObject` (`block_tree.dart:2111-2116`). A field read on that wrapper finds the class's field through its type and declares it afresh (`scope.dart:70-95`, `block_object.dart:66-75`), so it reads the field's default, `null`. A thrown Flutter or Dart object (`FormatException`) keeps its fields, because its getters run on the wrapped value. So the line only holds for your own classes.

### Other pages

No changes: `files.md`, `index.md`, `code-mode.md` and `custom-code.md` are right as the writer left them.

## Writer's open questions

1. **`catch` fields**: answered from the code. The limitation is real for your own classes only. Line narrowed (above).
2. **`part` not followed**: kept. A file's imports see another file's declarations through `NamespaceLibrary`, filtered by the declaration's own file (`library.dart:177-209`, `declaration_runtime.dart:156`). Nothing adds a part's declarations to its library's window. A part reads its library's imports (`block_tree.dart:8826-8846`). The line stays as written.
3. **Git/path packages in cloud projects**: not checked (no server). The page keeps "(in a local project, from where `flutter pub get` put them)", which is true for every local package (`package_service.dart:442-447`, `_resolvesFromLock`).
4. **Hand edits to `pubspec.yaml` in code mode**: kept the **Pub get** advice. `syncWithPubspec` has three callers (Git, Nowa AI, the local watcher), none on a save in Nowa.
5. **Length**: done (decision 1).
6. **`^0.4.0`**: removed (decision 2).

## Couldn't confirm

- Whether the Instant play controls show the same "In board preview is not 100% accurate…" warning as board Play (`limitations.md:16` says "the play controls"). The string exists only in `play_mode.dart:553`, which is board Play. Code mode's preview has "Play mode is not 100% accurate, run the app to see the real output" (`code_preview_panel.dart:209`). The line is generic enough to stay.

## For other groups

- **G08, `test/problems.md:57`**: "`'<package>' is in the pubspec from a source Nowa does not load …`: the package comes from somewhere other than the usual package site, such as a Git repository or a folder" is wrong. Git and path packages are loaded: they are in `installedPackages` (`package_service.dart:240-247`), so they never get this problem. The message is for a package hosted on another server (`isDeclared` = a map entry that isn't installed, `package_service.dart:826-835`). Suggested: "…: the package comes from a package server other than pub.dev, and the board can't draw anything from it. **Run** shows whether the real app builds with it."
- **G11**: nothing new. `generated-code.md:575,579,581,604` already hold what I cut from packages.md (the seven packages, the majors that need the update, `nowa_runtime` 0.4.0, the Web View packages). The writer's note on `packagesFromSource` / `packagesOnPlaceholders` and the 14 default packages still stands.
- The writer's notes for G10 and G15 still stand. The anchors they name all exist.

## Screenshots to retake

Same as the writer's list (`write-G09.md`). Nothing to add.

## Fixes per page

| Page | Fixes |
|---|---|
| `docs/code/packages.md` | 17 (length and wording cuts listed above; one unverified claim removed) |
| `docs/code/limitations.md` | 2 |
| `docs/code/files.md` | 0 |
| `docs/code/index.md` | 0 |
| `docs/code/code-mode.md` | 0 |
| `docs/code/custom-code.md` | 0 |
