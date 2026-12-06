# Phase 16 writer log: G09 (Code: packages, files, limitations)

Pages: `docs/code/packages.md`, `docs/code/limitations.md`, `docs/code/files.md`, `docs/code/index.md`,
`docs/code/code-mode.md`, `docs/code/custom-code.md`. All facts checked in `/home/user/nowa-3180` (refs below are
relative to it). A WIP commit (`a68cfa6`) picked up part of these edits mid-way; diffs and counts below are against
`2e15707` (the plan commit). Not committed, no `yarn build`. `site-checks.py`: 0 problems; `check-videos.mjs`: OK;
`audience-check.py` on the six pages: 0.

## Plan rows

| Page | Row | Done | How | Where (page:line) | Code ref |
|---|---|---|---|---|---|
| code-mode | 3-16#10 (gear gone) | yes | updated | code-mode:13 "`<>` at the right of the top bar, next to **Run**" | `nowa_ui/lib/src/top_bar/top_bar.dart:133`, `lib/project/top_bar_binding.dart:288-292` (Run/Deploy, or Run/Save in the playground) |
| code-mode | Decision 2 (Instant Play naming) | yes | updated | code-mode:77 **Play · App** "played the way [Instant play](../test/instant-play.md#instant-play) plays it" (it is the whole app, so Instant play is right) | `lib/project/panels/code_preview_panel.dart:153` |
| custom-code | 3-14-1-to-3-15-0#49 (Variant section) | yes | added one bullet | custom-code:94 **On a board.** … **Variant** section in **Details** | `nowa_ui/lib/src/widget_details/variant_section.dart:30`, `designer/lib/src/details/canvas_variants.dart:12-60` |
| custom-code | 3-18#6 (material_ui imports) | yes | updated samples + 1 sentence | custom-code:22, :82 `package:material_ui/material_ui.dart`; :46 one sentence (older projects import `package:flutter/material.dart`, link `packages.md#flutter-update`) | `core/lib/src/interpreter/library.dart:383-393`, `material_ui_update.dart` |
| files | 3-14-0#60 (Symbols file on every row) | yes | updated | files:114 "Each row also shows its file." | — |
| files | 3-14-0#62, 3-18#4 (Library filter) | yes | updated | files:48 (new model/global state opens, list widens; **All** to find it later); files:14 (Library description: **All**, **Show packages**) | `lib/project/panels/library_panel/library_host.dart:133-160` (`_onAdded`, `_showAdded`), `nowa_ui/lib/src/library/library_panel.dart:806-825`, `library_contract.dart:251` |
| files | 3-14-1-to-3-15-0#14 (New File/New Folder on a folder) | yes | updated + 2 table rows | files:15 (right-click a folder), files:64-65 menu table | `lib/project/panels/files_panel/files_tree_host.dart:477-485` |
| files | 3-14-1-to-3-15-0#79 (dot folders) | yes | updated | files:25 (hides `.dart_tool`, `.idea` at top; lists `.nowa`, `.vscode`) | `files_tree_host.dart:16`, `core/lib/src/services/file_service.dart:288` |
| files | 3-16#48 (Replace in file) | yes | added one sentence | files:106 | `nowa_ui/lib/src/search/search_panel.dart:392`, `lib/project/panels/search_host.dart:239-243` (no confirm dialog) |
| files | 3-17#12 (.gitignore in local search) | yes | updated | files:97 | `core/lib/src/services/local_file_service.dart:572-600` (the panel never sets a folder, so "unless you search inside it" left out) |
| index | 3-17#6 (code stays as written) | yes | updated | index:37, :39, :41 (only changed code rewritten; first visual edit adds `@NowaGenerated` + runtime import if needed; comments, blank lines, imports, order kept; whole-file fallback) | `core/lib/src/interpreter/source_printer.dart:5-37` |
| limitations | 3-14-0#58 (several catch clauses) | yes | removed bullet | old :64 gone | `core/lib/src/interpreter/block_tree.dart:1994-2002` |
| limitations | 3-14-0#59 (skipped code kept) | yes | updated | limitations:34 | `interpreter/visitors/ast_to_block_visitor.dart:204-223` (`KeptSource`) |
| limitations | 3-14-0#68 (error count opens Problems) | yes | updated | limitations:65 | `lib/status_bar.dart:71` |
| limitations | 3-16#30 (generators, `when`, records, `super(...)`) | yes | removed table row, updated rows/lines | generator row removed; :41 (`when` gone, list/map pattern kept); :44 "These do work" (generators, nested record/object destructuring, `when` guards, records compare by value); :58 `super(...)` narrowed; records bullet removed | `ast_to_block_visitor.dart:1230-1250, 1660-1790`, `declaration_runtime.dart:2131-2190`, `block_object.dart:255-270` |
| limitations | 3-17#18 (PopupRoute, SingleChildLayoutDelegate) | yes | updated | limitations:48 (list of extendable Flutter classes) | `declaration_runtime.dart:432-480` (`bridgeFactories`) |
| limitations | 3-18#1 (packages for real) | yes | updated | limitations:3, :8, :10, :14 (table), :22 (placeholder row → **Load from source** or **Run**), :26 (stand-ins: "a package on placeholders") | `library_host.dart:203-214`, `package_service.dart:96-140` |
| limitations | Decision 2 (Instant Play naming) | yes | updated | :3, :8, :10 "the board and [Play]"; :16 "play controls"; :77 next-steps link text "Play your app instantly" (G08's new title) | `designer/lib/src/play_mode/play_mode.dart:553` |
| packages | 3-16#10, 3-18#2, 3-18#3 (Library, Settings page gone) | yes | rewritten | packages:10-49 (See / Add / Change a version / Remove, all from the Library; old anchor kept as `{#open-the-packages-page}`); screenshot replaced :19 | `nowa_ui/lib/src/library/library_panel.dart:255-325, 806-825, 1100-1135`; `library_host.dart:186-300`; `core/lib/src/library/library_service.dart:364-425`; `core/lib/src/library/add_package_dialog.dart:90-160` |
| packages | 3-14-0#26 (git/path read-only; other host) | yes | updated, note removed | packages:41 (**git** / **workspace**, no **Change version**); :67 (another host → its own Problems message, no **Fix**); old :::note deleted | `library_host.dart:292-296`, `library_service.dart:417-423`, `package_service.dart:826-835` |
| packages | 3-14-0#27, 3-18#6 (`nowa_runtime`, seven packages) | yes | updated | packages:17 (seven packages), :71 (raised only when your version rules out `^0.4.0`; not-updated projects keep theirs) | `dart_package.dart:96-104`, `pubspec_template.dart:45`, `package_service.dart:300-306` |
| packages | 3-14-0#70 ("Exception: " prefix) | yes | updated | packages:89 quote without "Exception: " | `migration_service.dart:139`, `utils.dart` (`showSnackbarError`) |
| packages | 3-16#18 (load packages switch gone) | yes | removed | tip :101; keywords | `ai/lib/src/tools/packages_tool.dart` |
| packages | 3-17#7 (outside pubspec changes) | yes | updated | packages:96 (Git pull, Nowa AI, local editor; message "Could not apply the packages changed outside Nowa:") | `package_service.dart:451-510`; callers `git_manager.dart:884`, `local_file_service.dart:319`, `ai/.../data_file_check.dart:98` |
| packages | 3-17#8 (Fix reloads a failed package) | yes | updated | packages:70 (+ row shows **Not loaded**) | `package_service.dart:812-818`, `:700-716` |
| packages | 3-17#32 (Web View update) | yes | added bullet in the renamed migration section | packages:85-90 ("Other updates for older projects", anchor `#page-indicator-migration` kept) | `core/lib/src/migrations/web_view_migration.dart:13-140` |
| packages | 3-18#1 (from source) | yes | added section (replaces the old "Built-in support or placeholders" bullet) | packages:51-63 "Choose how the board shows a package" | `core/lib/src/interpreter/packages/source/package_source.dart:41-56, 419-421`; `library_host.dart:203-226` |
| packages | 3-18#5 (Flutter 3.50.1 card) | yes | added section | packages:73-83 "Update for Flutter 3.50.1" `{#flutter-update}` | `core/lib/src/migrations/material_ui_update.dart:32-47, 108-160, 355-523`; `plugin.dart:46`; `package_service.dart:416-421` |
| packages | 3-18#15 (page indicator: Migrate only) | yes | updated | packages:87-89 (one button, **Migrate**) | `migration_service.dart:207-221` |

## Found while reading

- **limitations.md, more Dart now works** (not all in the register): `super.method()` runs the parent (`block_tree.dart:7388-7398`), `'$item'` uses your `toString()` (`block_object.dart:354-358`), your own `operator []` and `[]=` work (`block_object.dart:308-321`): the three bullets are removed. `Color`, `ShapeBorder`, `ScrollController`, `ScrollBehavior`, `Tween`, `Curve`, `RenderBox` and more are extendable now, so the old example `HexColor extends Color` was wrong: replaced by `BrandStyle extends TextStyle` (TextStyle has no bridge) in :48 and in the Problems example :65. `AutomaticKeepAliveClientMixin` is ignored and `RestorationMixin` supported, so the mixin row now names `RouteAware` (`ast_to_block_visitor.dart:955-973`). A `part of` file uses its library's imports (`block_tree.dart:8828-8846`): :52.
- **limitations.md:54** packages bullet shortened to a link to `packages.md#how-nowa-loads-your-packages` (it repeated that section).
- **files.md:14** Library description named chips that are gone (part of 3-18#4).
- **files.md:109** the warning said **Replace all**; it now covers both replace buttons.
- **index.md:60** "In this section" row for Add packages now says "in the Library, and choose how the board shows them".
- **custom-code.md:62-63** "placeholder unless built-in support" → built in or runs from source; `geolocator` is a plugin (`integrations/geolocator_package_config.dart`, no libraries), so the stand-in sentence now says why.
- **packages.md:26** the old "Loading packages..." under the table is now a card at the bottom right ("Adding `<name>`...", `lib/project/banners/package_loading_banner.dart`, `package_service.dart:358`); :71 progress card on open.
- **packages.md:49** View Only can see packages but not add, change, remove or load from source (`library_host.dart:67-80, 196-212`).

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| `docs/code/limitations.md` | `/img/docs/code/code-limitations-1.png` (**removed** from the page) | Showed `AutomaticKeepAliveClientMixin` as "Unsupported mixin"; 3.18 ignores that mixin and draws the widget. Retake with a `State` class `with RouteAware`: the light blue placeholder and **Kept as code** "Unsupported mixin: RouteAware. Supported mixins for State classes are: [TickerProviderStateMixin, WidgetsBindingObserver, SingleTickerProviderStateMixin, RestorationMixin]". Capture request `_rewrite/captures/requests/W9.md:12` needs the same change. |
| `docs/code/packages.md` | `/img/docs/code/code-packages-1.png` (**replaced** by `/img/whats_new/3.18-library-packages.png`) | The Settings → Packages page no longer exists. Optional new capture: the **Update for Flutter 3.50.1** card for the new section. |
| `docs/code/files.md` | `/img/docs/code/code-files-1.png` (kept) | The **Add** menu is still right, but the header shows the old **Project / Packages / Built-in / Assets** chips (now **Widgets** / **All** and **Show packages**), no **Assets** group, and the old side bar. Alt text says "Only the Project chip is on". |
| `docs/code/code-mode.md` | `/img/docs/code/code-code-mode-1.png` (kept) | Highlighted parts (Files tree, download and **Show preview**, **Play · App**) are right, but the top bar shows the old gear (the `<>` now sits next to **Run**), the old side bar icons, and `import 'package:flutter/material.dart'` (new projects import `material_ui`). |

## For other groups

- **G10, `code/import.md:85`**: "Popular packages have built-in support on the board. Others still work when you **Run**, but their widgets show as placeholders on the board." → "Packages built into Nowa, and popular ones that run from source, show for real on the board. Others show as placeholders until you choose **Load from source** in the Library, and always work when you **Run**. See [Add packages](packages.md#choose-how-the-board-shows-a-package)."
- **G10, `code/git.md:69`**: link `[Update for Flutter 3.50.1](packages.md)` → `packages.md#flutter-update`.
- **G15, `troubleshooting/index.md:50`**: the **Load from source** bullet links `../code/packages.md#how-nowa-loads-your-packages`; the matching section is `../code/packages.md#choose-how-the-board-shows-a-package`.
- **Anchors on my pages** others can use: `code/packages.md#open-the-packages-page` (kept, heading now "See your packages"), `#choose-how-the-board-shows-a-package` (new), `#flutter-update` (new), `#page-indicator-migration` (kept, heading now "Other updates for older projects", also covers the **Web View update** notice: useful for G14 `reference/widgets/media.md#web-view`), `#how-nowa-loads-your-packages`, `#change-a-version` (kept).

## For G11 (`code/generated-code.md`)

- `:576` "from an integration, the **Packages** page or Nowa AI" → "from an integration, the Library or Nowa AI".
- `.nowa/settings.json`: `packagesFromSource` / `packagesOnPlaceholders` list only what differs from the default (`package_source.dart:27-80`). The 14 packages on by default: `animate_do`, `animated_text_kit`, `badges`, `dotted_border`, `flutter_html`, `flutter_rating_bar`, `flutter_slidable`, `flutter_spinkit`, `flutter_staggered_animations`, `flutter_widget_from_html_core`, `like_button`, `markdown_widget`, `percent_indicator`, `shimmer` (my page names six as examples).
- Flutter 3.50.1 update (`material_ui_update.dart:108-245`): commit "Before the Flutter 3.50.1 update" (or a new repo with everything committed); rewrites every Dart file of the package except dot folders and `build`, `android`, `ios`, `macos`, `windows`, `linux`, `web`; `flutter_localizations` delegates become `...GlobalMaterialLocalizations.delegates`; adds `video_player` / `markdown_widget` when the code used Nowa's old ones; rewrites the iOS Podfile when an updated package needs a newer iOS (`flutter_stripe` 15: iOS 15); the update stays uncommitted.

## Open questions

1. **`catch` object fields** (limitations:59): kept. The catch scope still wraps what was thrown the same way as in 3.13 (`block_tree.dart:2095-2101`); I couldn't run the interpreter here (no Flutter SDK) to see whether reading a field of an interpreted exception now works.
2. **`part` files**: kept "`part` isn't followed". A part reads its library's imports, but I found no code that adds a part's declarations to its library's scope.
3. **Git and path packages in cloud projects** (packages:67): kept the 3.13 claim "in a local project Nowa loads them from where `flutter pub get` put them"; cloud behavior not checked.
4. **Hand edits to `pubspec.yaml` in code mode**: no `syncWithPubspec` call on an in-Nowa save was found, so the **Pub get** advice (packages:94) stays.
5. **Length of `packages.md`**: 1,334 → about 1,900 words. Two whole features had no home (from source, the Flutter 3.50.1 update; plan rows 3-18#1 and 3-18#5); I cut the old note, the "Built-in support" bullet, the **Later** step and long package lists to compensate. The orchestrator may want to judge.
6. **"(`^0.4.0` in Nowa 3.18)"** (packages:71) follows the page's old pattern "(`^0.2.0` in Nowa 3.13)". Drop the version if the "no version numbers" rule should cover it too.

## Counts

| Page | `--word-diff=porcelain` `^+` / `^-` (vs `2e15707`) | Words (wc) before → after |
|---|---|---|
| `code/packages.md` | 117 / 104 | 1,334 → ~1,900 |
| `code/limitations.md` | 54 / 51 | 1,506 → 1,387 |
| `code/files.md` | 21 / 17 | 1,861 → 1,973 |
| `code/index.md` | 15 / 15 | 990 → 1,041 |
| `code/code-mode.md` | 4 / 4 | 1,483 → 1,484 |
| `code/custom-code.md` | 10 / 6 | 1,610 → 1,676 |

## Orchestrator note (via G15) checked

**iOS & Android devices** (Run on menu) and the anchors `test/instant-play.md` and `test/devices.md#no-emulators-listed`:
none of my pages names that label or links `devices.md`. My links into `test/instant-play.md` point at the page
(limitations:8, :77) and at `#instant-play` (code-mode:77), which G08's page defines. Nothing to change.
