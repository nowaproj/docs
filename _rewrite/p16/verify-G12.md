# Verifier log G12: Publish and project settings

Pages: `account/project-settings.md`, `publish/index.md`, `publish/builds.md`, `publish/android.md`, `publish/ios.md`,
`publish/web.md`, `publish/download-code.md`. Changes read with `git diff origin/main -- <pages>`; every changed line
checked in `/home/user/nowa-3180` (refs relative to it). Then each page read top to bottom against 3.18.0.

## What I checked

### The points the orchestrator asked about

| Claim on the page | Verdict | 3.18.0 ref |
|---|---|---|
| Account menu: avatar at the bottom of the left side bar → **Project settings** (also **Account settings**, **Log out**) | Correct. The avatar sits in the side bar footer, after help and the bell; its menu lists **Project settings** (with the shortcut shown on the right), **Account settings**, **Log out**. | `packages/nowa_ui/lib/src/side_bar/side_bar.dart:137,179-186,399-497` |
| Signed out: the gear (**Settings**) in that spot opens the settings | Correct: `user == null` → `NIconButton(tooltip: 'Settings', onPressed: openSettings)`. | `side_bar.dart:404-416` |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd> | Correct. `AdaptiveActivator(LogicalKeyboardKey.comma): OpenProjectSettingsIntent()` (Cmd on Mac, Ctrl elsewhere) → `ProjectSettings.openSettings`. Not in the View Only shortcut map, so View Only members use the menu. | `lib/setup_general_actions.dart:33`, `packages/core/lib/src/inputs.dart:22-25`, `lib/project/panels/panel_actions.dart:50-58`, display string `lib/project/side_bar.dart:137` |
| Popup over the project, opens on **Project Details** | Correct: `showNowaDialog`; no page named `General`, so the first page (**Project Details**) opens. Popup title **Settings**. | `packages/core/lib/src/settings/project_settings.dart:79-104`, `project_settings_mapper.dart:6-14`, `packages/nowa_ui/lib/src/settings/project_settings.dart:24` |
| Close: click outside or <kbd>Esc</kbd> | Correct by the code. `showNowaDialog` defaults to `barrierDismissible: true`; the project settings dialog has no close button (unlike Account settings), and the 40/24 px margin around it is barrier. Esc: `MaterialApp.router` is built without a `shortcuts:` override, so Flutter's default Escape → `DismissIntent` applies, and the dialog route's dismiss action is enabled because the route is barrier-dismissible. No app-level Shortcuts above the root navigator claim Escape (the board's and Play's Escape bindings are local to those views). Not tried in a live app. | `packages/core/lib/src/widgets/nowa_dialogs.dart:20-35`, `lib/main.dart:126-135`, `packages/nowa_ui/lib/src/settings/settings_dialog.dart:39-70` |
| iOS key is a PEM file | Correct. Download `ios_distribution_certificate_key.pem`; field label **Certificate Private Key (PEM)**; picker `pem`, `key`, `p12`; a file is accepted when its text contains `PRIVATE KEY-----` (so an old Nowa download named `.p12`, which holds PEM text, works); a binary Mac `.p12` throws "This file isn't a PEM private key (it should start with -----BEGIN ... PRIVATE KEY-----). A .p12 export can't be used: export the private key as PEM, or use Generate." before anything is saved. The quote on the page is the message's start. | `packages/core/lib/src/cloud_build_v2/ui/ios_details.dart:144-170`, `workflow_manager.dart:438-481`; 3.13.0 file name `.p12`: `nowa-3130 …/workflow_manager.dart:450` |
| **Your Android files need updating** | Correct: title, **Cancel** (build doesn't start, nothing written), **Update** (`MigrateButton` applies, closes, build goes on); not dismissible by clicking outside. Text for very old files: "Flutter … can't build these files, so Nowa will replace them. Changes made to them by hand will be lost." Runs only for Android workflows and only when the branch built is the checked-out one; fixed on the page (see below). | `packages/core/lib/src/toolchain/android_files.dart:46-78,150-199`, `runner/run_preflight.dart:40-43`, `cloud_build_v2/ui/workflow_details_page.dart:492-514`, `lib/project/run/deploy_button.dart:145-153` |
| Toolchain sentence (`builds.md` "What runs behind the scenes") | Kept. It's server-side: the client sends no versions and the project's `codemagic.yaml` still says `flutter: stable` / `java: 17`, so the server must pick them. Supported by the changelog (3.17.3: "a project builds with the Flutter, Java and Xcode of the Nowa release that last updated it"; 3.18.0: "every project you open builds on it in the cloud, with Java 21 and Xcode 26.6") and What's new 3.17.3 ("Your app builds in the cloud with the same Flutter that runs it in Nowa, and a new Flutter or Xcode reaches your project with a Nowa update … never by surprise"). The page says "your version of Nowa"; strictly it's the release that last opened the project (`plugin.dart:182-183` raises the project's files version on open), which is the same thing for anyone on the current release. | `packages/core/lib/src/toolchain/toolchain.dart`, `packages/core/lib/version.dart:35`, `packages/core/lib/src/file_system/codemagic_file.dart:18,38`, `docs/new/change-log.md:22,76`, `whats-new/2026-11-16-3-17-3.md:37` |

### The other changed lines

All true in 3.18.0:

- `project-settings.md`: page list and order (Project Details, Deployment, Permissions, Git, Project Sync, Run, Constants; no Packages, no Experimental flags) `project_settings.dart:26-34`; **Run** only for local projects in the desktop app (`!kIsWeb` and `RunArgsService`, registered only when `model.isLocal`, `plugin.dart:70-73`); Bundle Identifier message `project_detail_settings.dart:105` (thrown string, shown as is, `nowa_fields.dart:1264-1265`); icon message without "Exception: " (`app_icon_settings.dart:72-77` → `showSnackbarError` → `userMessage`, `utils.dart:110-118`); iOS icons filled with white (`app_icon_generator.dart:88-93,118-123`); App Name / Bundle ID patched in place (`project/rename.dart:40-92,143-149`); permission toggles patch one entry (`permissions_service.dart:82-101`) while an integration token rewrites its whole template file (`package_config_service.dart:66-91` → `writeTemplate`, `file_template.dart:20-24`; Maps, AdMob, Deep Links tokens have `applyTo`). Removed screenshot replaced by a `CAPTURE` placeholder, the convention other pages use.
- `publish/index.md`: **Needs a connected repository** (`deploy_mapper.dart:66`), **Set up** opens that row's tab (`deploy_button.dart:65,168-176`), local project notice **Cloud build is not available on local projects** / **Sync to cloud** (`project_sync_settings.dart:493-495`).
- `publish/builds.md`: **Waiting** (`build_models.dart:159`); Debug mode off when opened from Project settings (`deployment_settings.dart:160-172`, only the Deploy menu's Android Debug row sets it); **Explain with AI** prompts ask Nowa AI to read the build log, and `read_build_log` is in all three agents (`current_build_card.dart:399-405,474-482`, `ai/lib/src/tools/logs_tools.dart:152-156`, `agent.dart:169`, `designer_agent.dart:45`, `planning_agent.dart:37`).
- `publish/android.md` / `ios.md`: **Later** in **Important!** (`warning_dialogs.dart:24-27`), download icons **Download Signing Key** / **Download Certificate** (`android_signing_key_card.dart:89`, `ios_details.dart:93`); `deleteAccount` added with Firebase Authentication (`data/lib/src/firebase/auth/fb_auth_manager.dart:42`), no Supabase equivalent; link target `integrations/firebase/auth.md` "## Functions Nowa adds" exists; iOS builds sync `BUNDLE_ID` to the current Bundle Identifier (`workflow_manager.dart:266-282`), anchor `#register-your-bundle-id` exists; **Change credentials** / **Discard changes** (`ios_details.dart:270`).
- `publish/web.md`: trash icon (**Remove custom domain**) shows whenever `hasCustomDomain`, pending included (`custom_domain_section.dart:86-98`, `web_environment_manager.dart:70`).
- `publish/download-code.md`: spinner paragraph removed (a fix; nothing replaces it). Remaining labels match `lib/project/download_code_button.dart`.

### Plan coverage

All 22 plan rows for G12 are done (checked each against its register row). The six `gone-labels.tsv` rows for these pages are gone. A scan of every bold label on the seven pages against the 3.18.0 code found nothing stale (the misses are Apple's and Google's own labels, Circuit's category name and labels built with string interpolation, which I checked by hand).

### Constraints

- Updated in place; no "new/now", version numbers or bug-fix wording in changed lines; no duplicate sections.
- Words vs `origin/main`: project-settings 2292 → 2117, index 1342 → 1366, builds 1127 → 1270, android 2349 → 2397, ios 3081 → 3088, web 1091 → 1064, download-code 571 → 537. `builds.md` grows because of the Android-files dialog (it blocks a build, so readers need it) and the two toolchain sentences the plan asked for.
- `audience-check.py`: one hit, `codemagic.yaml` at `builds.md:70`, already on `origin/main`.
- `site-checks.py`: 0 problems. `check-videos.mjs`: passes. Anchors kept (`#open-app-settings` on the renamed heading; nothing linked to the removed `#experimental-flags` except G15's known issue, already in the writer's log).

## Changes I made

| Page | Change | Reason | Code ref |
|---|---|---|---|
| `account/project-settings.md:25` | `~` **Run** row: "Extra options Nowa adds when it runs your app on a device" → "Your own extra options for when Nowa runs your app on a device"; link `[Run on a device or emulator](../test/devices.md)` → `[Add run arguments](../test/devices.md#run-settings)` | The options are the user's own `flutter run` arguments from `.nowa/run.local`, not something Nowa adds; the devices page has a section for exactly this, with a stable anchor. | `runner/run_args.dart:10-31`, `settings/run_settings_page.dart:9-13`, `docs/test/devices.md:130` |
| `publish/builds.md:24` | `~` "Before an Android build, Nowa checks that your project's Android build files suit …" → "Before an Android build of the branch you have checked out, Nowa checks that its Android build files suit …" | The check only runs when the branch built is the checked-out one; a build of another branch is built as it is. | `workflow_details_page.dart:505-509` |

## What I couldn't confirm

- <kbd>Esc</kbd> and the shortcut weren't tried in a live app (see the table above for the code path). On the web on a Mac, I didn't check whether the browser ever keeps <kbd>Cmd</kbd> + <kbd>,</kbd> for its own settings; the app shows that shortcut in the account menu, so the page matches the app.
- The toolchain sentence rests on the changelog and What's new; the server side isn't in this repo.

## Open questions

- **Product issue: the PEM error may be hidden behind the popup.** The certificate card's **Save** reports errors with `showSnackbarError(null, …)` (`ios_details.dart:163-166`). With no context, the message goes to the project page's messenger (`LocalNotificationService`, `lib/project/project_page.dart:251-252`), which sits under the settings popup and its scrim, so on a small window the red "This file isn't a PEM private key …" bar is mostly covered. Build-start errors were moved into the popup's own messenger in 3.16.3 (`project_settings.dart:139-148`); this one wasn't. The page keeps "Nowa says … and saves nothing" because the message is shown and nothing is saved; the card also stays on **Generate** with its warning icon. Worth a one-line fix in the app (pass `context`), or for the orchestrator to note in `_rewrite/product-issues.md`.
- Screenshots to retake: I agree with the writer's three (`publish-index-1.png`, `publish-ios-1.png`, the placeholder `account-project-settings-1`). The `publish-ios-1.png` alt text says "the Certificate Private Key field", which describes the old image correctly; update it with the retake.

## Fixes per page

`account/project-settings.md` 1, `publish/builds.md` 1, `publish/index.md` 0, `publish/android.md` 0, `publish/ios.md` 0,
`publish/web.md` 0, `publish/download-code.md` 0.
