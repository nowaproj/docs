# Phase 16 writer log: G11 (`docs/code/generated-code.md`, "What Nowa adds to your code")

One page, updated in place for Nowa 3.18.0. All 24 section anchors kept (`{#project-files}` … `{#packages}`), plus the
H3 anchor `#platform-files-nowa-rebuilds`, now explicit on the renamed heading "Platform files". No images on the
page. Every fact below was checked in `/home/user/nowa-3180`. Line numbers are the page as it stands now.

Note: two orchestrator WIP commits (`a68cfa63`, `746904dc`) already hold part of this work, so `git diff` against
HEAD shows only the later part. The counts at the end are given against HEAD (as the brief asks) and against the
phase base `2e157070`.

## Plan rows

| Row | Done | How | Where (page:line) | 3.18.0 refs checked |
|---|---|---|---|---|
| 3-14-0#9 | yes | updated: Firestore "Adding them in Nowa 3.13" → Data panel **Firestore** tab (**+** → **New collection** / **New query**, **Add sub-collection**); dropped "after **Refresh/Update apps and config files**" from Queries; the tab follows both files | :361-362 | `nowa_ui/firestore/firestore_panel.dart:144-231`, `data/.../collections_manager.dart:70-87`, `firestore_tab.dart:87-110` |
| 3-14-0#10 | yes | added `deleteAccount()` to the **Authentication** row and one bullet (returns, `requires-recent-login`, older projects get it by turning Authentication off and on) | :348, :354 | `data/.../auth/fb_auth_blocks.dart:471-495`, `fb_auth_manager.dart:36-43` |
| 3-14-0#11 | yes | removed the `google_sign_in` 7.x bullet | (was :347) | `fb_auth_blocks.dart:121-122` (`GoogleSignIn.instance.authenticate()`) |
| 3-14-0#12 | yes | Authentication off removes every function; Disconnect removes `google_sign_in` and its iOS settings; deleted the "In Nowa 3.13, disconnecting leaves…" paragraph | :355, :381 | `fb_auth_manager.dart:131-165`, `firebase_manager.dart:159-190` |
| 3-14-0#16 | yes | kept the reload-after-Connect-Apps caveat, dropped "In Nowa 3.13"; no unsaved-changes prompt documented | :340 | no save in `firebase_manager.dart` |
| 3-14-0#23 | yes | Google Pay `testEnv` follows the key (`pk_test_`); older deploys keep `true` until the next deploy (G07's note) | :415 | `core/.../stripe_supabase_service.dart:857-862` |
| 3-14-0#25 | yes | integration packages use pinned versions (no "newest from pub.dev") | :575 | `core/settings/settings_widgets.dart:92`, `package_service.dart:330-337` |
| 3-14-0#27 | yes | `nowa_runtime` / `nowa_mobile_ads` raised only when your constraint rules the needed version out; `pubspec.yaml` edited in place (comments, layout kept) | :581, :62 | `package_service.dart:299-311`, `file_system/yaml_file.dart:18-37` |
| 3-14-0#28 | yes | assets list: adds/drops only `assets/` folders, keeps your other entries; font-only folders not listed | :168 | `settings/pubspec_manager.dart:363-410` |
| 3-14-0#29 | yes | rewrote "Platform files Nowa rebuilds" → "Platform files" `{#platform-files-nowa-rebuilds}`: App Name, Bundle ID, permissions and background modes are patched in place; table now lists only what's written whole; warning reworded; "Permissions" bullet | :64-90 | `file_system/templates/platform_file_patch.dart`, `services/permissions_service.dart`, `project/rename.dart:31-93`, `package_config_service.dart:66-178` |
| 3-14-0#32 | yes | URL Scheme: no `open.my.app` host; example `myapp://products/12` | :516 | `interpreter/packages/integrations/app_links_package_config.dart:10-15,85-92` |
| 3-14-0#33 | yes | URL Scheme reaches Info.plist and the manifest on save; deleted "Check the Android manifest" | :516 | `package_config_service.dart:84-91` |
| 3-14-0#34 | yes | one `CFBundleURLTypes` array: Deep links bullet rewritten, Google sign-in bullet rewritten, no link to `deep-links.md#with-google-sign-in` any more | :505, :520 | `templates/ios/info_plist_template.dart:66-90` |
| 3-14-0#61 | yes | dropped "CustomButton … before Nowa's own **Button**" | :581 | `nowa_ui/library/library_panel.dart:451` (Nowa's picks first) |
| 3-14-0#91 | yes | Mac-certificate section: label **Certificate Private Key (PEM)**, picker `.pem`/`.key`/`.p12`, the refusal message, download `ios_distribution_certificate_key.pem`; openssl writes `ios_distribution_private_key.pem`, so the "rename to `.p12`" step is gone (5 steps → 4) | :551-562 | `cloud_build_v2/ui/ios_details.dart:146-147`, `ui/workflow_manager.dart:438-453,481`, `ui/file_picker_field.dart:77` |
| 3-14-1-to-3-15-0#16 | yes | App icon transparency: iOS icons get white where the image is transparent (gone label L16 removed) | :568 | `settings/app_icon_generator.dart:89-93,120-125` |
| 3-14-1-to-3-15-0#57 | yes | Themes: the panel lists every public `ThemeData` (top-level, getters, parameterless functions, static members), **App theme** / **App dark theme** from `main.dart`; edits go where the value is set ("Worked out in code", "Set in code"); a missing color scheme starts from `0xFF6750A4`; removed the **Default Font** / **Default Theme** bullet | :141-143 | `project/env_services/theme_service.dart:113-160`, `panels/details/theme_panel/themes_panel.dart:162-180,221-235`, `nowa_ui/themes/theme_value_origin.dart`, `themes/theme_field.dart:470-485` |
| 3-16#36 | yes | Translations rewritten: Nowa AI's ARB setup (`flutter_localizations`, `intl`, `generate: true`, `l10n.yaml`, `lib/l10n/app_<lang>.arb`, delegates on `MaterialApp`); app that translates its own way kept; old "can't add `flutter_localizations`" bullets gone; Packages bullet reworded | :174, :177, :614 | `ai/tools/languages_tool.dart`, `core/localization/l10n_service.dart:405-465`, `ai/tools/packages_tool.dart:182-190` |
| 3-16#37 | yes | generated `AppLocalizations` written on every ARB change, no Flutter run, cloud too; AI edits to generated files refused; broken ARB problem under **Languages** | :175-176 | `l10n_service.dart:640-680`, `ai/tools/write_guard.dart:88-92` |
| 3-17#15 | yes | Bundle Identifier in `project.pbxproj`: IDs that extend it follow, Watch companion ID too, other targets keep theirs | :88 | `project/rename.dart:150-180` |
| 3-17#16 | yes | AdMob table row "CocoaPods" (`enable-swift-package-manager: false`, added on enable or open, kept, not removed); also named in the `pubspec.yaml` table | :472, :60 | `settings/pubspec_manager.dart:234-250`, `integrations/admob_package_config.dart:51`, `package_service.dart:303-304` |
| 3-17#28 | yes | Nowa AI and external agents can edit `Info.plist` and the manifest; permissions via `set_permissions`; `.nowa/` and generated translations refused | :93 | `ai/tools/write_guard.dart:79-93`, `ai/mcp/mcp_backend_tools.dart:18-25` |
| 3-17#32 | yes | `nowa_runtime` no longer lists web view packages; **Web View** row (file + 3 packages, per-platform behaviour, Web View update) | :581, :604 | `core/web_view/project_web_view.dart:7-80`, `migrations/web_view_migration.dart:31,117-137` |
| 3-18#1 | yes | `.nowa/settings.json` row: `packagesFromSource` / `packagesOnPlaceholders` (and "experimental flags" removed); **Load from source** / **Use placeholders** in the Show packages bullet, plugins keep placeholders | :99, :612 | `interpreter/packages/source/package_source.dart:27-56,420`, `lib/project/panels/library_panel/library_host.dart:236-245` |
| 3-18#2 | yes | Library → **Show packages** replaces the **Packages** chip; versions (**workspace**, **git**), status, **Flutter** node, **Change version** / **Show in pubspec** / **Remove**; "the **Packages** page" → "the Library" | :612, :577 | `nowa_ui/library/library_panel.dart:299-323,819,1112-1134`, `core/library/library_service.dart:365-470`, `library_host.dart:220-229` |
| 3-18#3 | yes | no Settings → Packages page left on the page | :577 | `core/settings/project_settings.dart:26-34` |
| 3-18#6 | yes | seven starting packages; new paragraph **Material and Cupertino** (imports `package:material_ui/material_ui.dart`, older projects keep Flutter's Material until **Update for Flutter 3.50.1**, packages that need the update, what it does, link to `packages.md#flutter-update`); `nowa_runtime` 0.4.0 contents; `GlobalMaterialLocalizations.delegates`; Stripe iOS 15 Podfile and the update requirement; cloud builds' toolchain bullet | :575, :579, :581, :175, :389-390, :543 | `interpreter/packages/dart_package.dart:101-113`, `file_system/templates/common/main_dart_template.dart`, `interpreter/library.dart:381-393`, `migrations/material_ui_update.dart:32-47,200-245`, `packages/nowa_runtime/CHANGELOG.md` + `pubspec.yaml`, `localization/gen_l10n/gen_l10n_templates.dart:295-309`, `integrations/stripe_package_config.dart:11-19`, `toolchain/toolchain.dart`, `version.dart:30-35` |
| 3-18#7 | yes | added bullet "Android files for Flutter 3.50.1" (minimums, **Your Android files need updating**, **Update** targets, files, commit message, replacement of very old files, never on open) | :92 | `toolchain/android_files.dart:12-130,153-185`, `runner/run_preflight.dart:38-43`, `cloud_build_v2/ui/workflow_details_page.dart:505-509` |
| 3-18#10 | yes | **Html** row → `flutter_widget_from_html_core` (`HtmlWidget`), old `flutter_html` `Html` keeps working; new **Markdown** row (`markdown_widget`); sentence that these widgets ask in **Add Missing Dependencies** | :595, :605-606 | `widgets_to_add/widgets_to_add.dart:899-924`, `interpreter/packages/source/package_stubs.dart:90-108`, `declaration_info/widget_info.dart:300-313,427-436` |
| 3-18#11 | yes | new **Video Player** row (`video_player`, `lib/nowa/video_player_view.dart`, `VideoPlayerView`) | :603 | `core/video_player/project_video_player.dart:8-38` |
| 3-18#12 | yes | **YouTube Player** row: `youtube_player_flutter` 10, `YoutubePlayerController.fromVideoId(...)` with `YoutubePlayerParams` | :602 | `widgets_to_add.dart:520-539`, `dart_package.dart:156-160` |
| 3-18#14 | yes | `nowa_runtime` paragraph: no `NFlex` / `NowaVideoPlayer` / `Markdown`; **Problems** + **Fix** behaviour | :581 | `interpreter/block_problems.dart:307-323,497-534` |

32 of 32 rows done.

## Found while reading

- **Settings paths** (plan decision 3): "**Settings** → **Integrations**" → "**Project settings** → **Integrations**" (:270, :338, :610). `core/settings/project_settings_mapper.dart:31-32`.
- **Library** (decision 5): "The Library's **Project** chip shows…" → "The Library shows…" (:110).
- **Data panel** (decision 4): Supabase groups are **Auth** and **Edge functions** in the **Data** panel's **Supabase** tab; **Pull backend files** is in the tab's **More** menu; **Set up backend** (:292, :305, :311). `nowa_ui/supabase/supabase_panel.dart:220-261`.
- **`.nowa` in Files**: deleted "The **Files** tree in code mode doesn't list folders whose names start with a dot" (code mode shows `.nowa` since 3.15; `lib/project/panels/files_panel/files_tree_host.dart:15-16`).
- **`.nowa/run.local`** added to the `.nowa` table (:104); `runner/run_args.dart:9-60`, `plugin.dart:71-75`, `templates/common/gitignore_template.dart:16`. Matches G08's note.
- **`.nowa/settings.json`**: also `preview_locale` (`project_environment/env_manager.dart:104-125`) and the project files `version` that the build server reads (`version.dart:33-35`).
- **Create Theme Setup**: its dialog now lists the right files (only the missing ones), so the "dialog lists `lib/global/theme.dart`" sentence is gone (:147). `file_system/widgets/previews/main_preview/theme_setup_view.dart:56-64`.
- **Circuit** (register 3-14-0#53): `for`, `switch`, `break`, `continue`, local functions and destructuring show as one **Edit in code mode** node; the rest stays editable (:186). `code/lib/src/models/block_to_circuit_visitor.dart:91-107`.
- **Constants** (register 3-17#36): non-`String` constants show and save as code (:259). `interpreter/packages/package_config/app_constants_service.dart:44-81`.
- **REST APIs** (register 3-17#39): one bullet, Nowa AI tries the request and writes it with `http`, not in collections (:253). `ai/tools/instruction_tools.dart:66-90`.
- **RevenueCat** (register 3-14-0#24): `restorePurchases()` row; `MainActivity` only has its base class switched (:449, :456). `integrations/revenuecat_package_config.dart:66-121`, `templates/android/main_activity_template.dart:25-43`.
- **Stripe**: Android deploy switches only `MainActivity`'s base class (`stripe_supabase_service.dart:939`), "In Nowa 3.13" dropped from Remove Stripe (behaviour unchanged, `StripeManager` still only created on deploy) (:424, :431).
- **Push notifications**: background modes are now patched into `Info.plist` when notifications are turned on (no "next rebuild" wait); they leave only at the next whole write (:372, :377). `package_config_service.dart:150-178`, `integrations/firebase_package_config.dart:47-61`.
- **Firebase Gradle**: "rebuilds" → "writes … again" to match the new Platform files wording (:381).

### Taken from other groups' "For G11"

Their logs were already in when I finished, so I added what fits and checked each in 3.18.0:

- G06: Supabase template naming (`getAllUserProfiles`) and null-stripped inserts/updates (:290; `data/.../templates/supabase_template_manager.dart:16-22`, `template_source_generator.dart:72,85`); Supabase tab labels; constants; Nowa AI + `http`.
- G07: Firestore tab follows both files; older Stripe deploys keep `testEnv: true`; RevenueCat `restorePurchases()` arrives by turning RevenueCat off and on.
- G08: `.nowa/run.local`.
- G09: link the update to `packages.md#flutter-update`; Web View update linked to `packages.md#page-indicator-migration` (G09 renamed that section "Other updates for older projects" and kept the anchor; link text updated).
- G10: settings.json `version` and the build toolchain.
- G12: Bundle Identifier rewrites `MainActivity.kt` (hand edits lost) (:88); `BUNDLE_ID` updated before each iOS build (`ui/workflow_manager.dart:243-283`) (:546).
- G14: Pin Code Field's `pinCode` is a `PinInputController` (`declaration_info/widget_info.dart:584-590`).
- Not added: G10's workspace-package facts (fonts declared relative to the package, `nowa_runtime` added to a package's pubspec). Workspace packages have no section on this page and G10 put the `nowa_runtime` clause on `code/import.md`; the `TextStyle(..., package:)` part I didn't verify.

## Screenshots to retake

None: the page has no images.

## For other groups

- **G07** (`integrations/firebase/firestore.md`): I link `#add-collections-and-queries` (now "See [Add collections and queries](…)"). Keep that anchor.
- **G09** (`code/packages.md`): I link `#flutter-update`, `#page-indicator-migration` and `#how-nowa-loads-your-packages`. Keep those anchors.
- **G12** (`publish/ios.md`): I link `#apple-distribution-certificate` and `#use-a-key-you-already-have`; the step there should name the field **Certificate Private Key (PEM)**.
- **G08** (`test/run.md#fix-a-preview-that-wont-start`), **G05** (`logic/router.md#start-on-login-or-home`, `#switch-an-older-project-to-gorouter`, `logic/functions.md#lifecycle`), **G06** (`integrations/supabase/database.md#edit-code`, `#live-queries`, `supabase/backend.md#disconnect-supabase`, `integrations/constants.md#use-a-constant`), **G12** (`account/project-settings.md#set-permissions`): anchors I link; all resolve today.

## Open questions

1. **Cloud build toolchain** (:543, :99): "builds use Flutter 3.50.1, Java 21 and Xcode 26.6 … picked by the files `version`" rests on `toolchain/toolchain.dart` (the release's toolchain), the comment on `projectFilesVersion` ("nowa_server finds the project's toolchain by it", `version.dart:33-34`) and the changelog. The server side isn't in this repo.
2. **Page length**: 9,137 → 9,985 words (+9%). The growth is new developer facts the user asked for (material_ui, `nowa_runtime` 0.4.0, Android files, ARB translations, Web View / Video Player / Markdown rows, `run.local`, AdMob CocoaPods, `restorePurchases`) plus the other groups' facts. I trimmed the rewritten passages twice; the old 3.13 workaround text that went (Deep links, Firebase, Firestore, certificate rename step) offsets part of it.
3. "Adding one of these widgets asks first in **Add Missing Dependencies**" (:595): every row has a `PackageDependency` / `FileDependency` in `widget_info.dart` and the integration configs; the dialog itself shows only when something is missing.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 32 embeds, 27 MP4s, OK.
- Audience check: not run on this page (`docs/code/` is outside its scope by design).
- Link check (script): 62 relative links, all files and anchors resolve; 25 explicit anchors on the page.
- No `yarn build`, no commit.

## Summary

- Pages changed: `docs/code/generated-code.md`.
- Rows done: 32 / 32.
- Words: `git diff --word-diff=porcelain docs/code/generated-code.md`: +139 / -145 against HEAD (which already holds part of this work in the WIP commits); +223 / -199 against the phase base `2e157070`. Page 9,137 → 9,985 words (`wc -w`).
