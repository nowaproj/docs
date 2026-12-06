# Writer log G12: Publish and project settings

Pages: `account/project-settings.md`, `publish/index.md`, `publish/builds.md`, `publish/android.md`, `publish/ios.md`,
`publish/web.md`, `publish/download-code.md`. Every fact checked in `/home/user/nowa-3180` (refs below are relative to it).
Wording for project settings follows the shared decision 3 and the other groups: "open the account menu (your avatar at
the bottom of the left side bar) and click **Project settings**, or press Ctrl/Cmd + ,"; later mentions on a page use
the path **Project settings** → **Deployment** / **Project Details** / **Permissions**.

## Plan rows

| Row | Page | Done | How, page:line | 3.18.0 ref |
|---|---|---|---|---|
| 3-14-0#29 | project-settings | yes | updated: :47 (App Name / Bundle ID now only write their own lines), :87 warning (a permission change touches only its entry; an **Integrations** page change still rebuilds the whole file) | `core/file_system/templates/platform_file_patch.dart`, `core/services/permissions_service.dart:82-101`, `core/project/rename.dart:64-91`, `package_config_service.dart:66-91` |
| 3-14-0#70 | project-settings | yes | updated :74, "Icon must be 1024x1024 or smaller" (no "Exception: ") | `core/utils.dart:110-126`, `core/settings/app_icon_generator.dart` |
| 3-14-0#71 | project-settings, publish/index | yes | updated project-settings:54 (full new message), index:31 (paraphrased "Nowa says the identifier is invalid", the table cell already says what the message says) | `core/settings/project_detail_settings.dart:105` |
| 3-14-1-to-3-15-0#16 | project-settings | yes | updated :74, one sentence: transparent areas of iOS icons become white | `core/settings/app_icon_generator.dart:90-91,120-125` |
| 3-14-1-to-3-15-0#73 | project-settings | yes | added table row **Run** :25 (local projects, desktop app), links `test/devices.md` | `core/settings/project_settings.dart:32`, `run_settings_page.dart:13`, `plugin.dart:72-75` |
| 3-16#10 | project-settings, publish/* | yes | updated every "gear / Settings" path: project-settings:12, index:26,38,68,81,82, builds:14, android:32,166, ios:47,120,177, web:19 | `nowa_ui/side_bar/side_bar.dart:400-500`, `lib/setup_general_actions.dart:33` |
| 3-16#11 | project-settings | yes | updated "Open project settings" :10-14 (popup, opens on **Project Details**, close by clicking outside or Esc); heading renamed, old anchor kept `{#open-app-settings}`; intro :8 says "Project settings" instead of "App Settings" | `core/settings/project_settings.dart:82-104` (`showNowaDialog`, `barrierDismissible: true`), `nowa_ui/settings/project_settings.dart:24` (title **Settings**) |
| 3-16#18 | project-settings | yes | removed `#experimental-flags` section and its keywords | no `experimental_flags_dialog.dart`; `project_detail_settings.dart` |
| 3-18#3 | project-settings | yes | removed the **Packages** row; one sentence at :28 points to the Library ("Looking for packages? ...") | `core/settings/project_settings.dart:26-34` |
| 3-14-0#10 | android, ios | yes | updated store-rules **Accounts** bullets android:161, ios:196: with Firebase, a "Delete account" button + `deleteAccount` (link to G07's `#functions-nowa-adds`); Supabase's functions don't include one | `data/firebase/auth/fb_auth_blocks.dart:470-495`; no Supabase equivalent |
| 3-14-0#90 | android, ios | yes | updated android:50, ios:141: **Later**, then the download icon on the card | `core/cloud_build_v2/ui/warning_dialogs.dart:24-27` |
| 3-14-1-to-3-15-0#76 | builds, index | yes | builds:20 "Needs a connected repository"; index:55 status list | `lib/project/run/deploy_mapper.dart:66` |
| 3-17#27 | builds | yes | updated :60 (Nowa AI reads the build's log itself; you can ask it why the last build failed); ios:202 wording | `core/cloud_build_v2/ui/current_build_card.dart:399-405`, `ai/tools/logs_tools.dart:152`, tool in all three agents (`agent.dart:169`, `designer_agent.dart:45`, `planning_agent.dart:37`) |
| 3-17#30 | builds | yes | added two sentences in `#what-runs-behind-the-scenes` :70, no version numbers | `core/toolchain/toolchain.dart`, `core/version.dart:35` (server side mapping, per changelog/What's new) |
| 3-18#7 | builds | yes | added one paragraph in `#start-a-build` :24 (dialog **Your Android files need updating**, **Update** / **Cancel**, very old projects get new files) | `core/toolchain/android_files.dart:45-74`, `core/runner/run_preflight.dart:40-43`, `workflow_details_page.dart:492-516` (`startCloudBuild`, used by Build and the Deploy menu) |
| 3-18#18 | builds | yes | updated :41, **Waiting** in the status list | `core/cloud_build_v2/models/build_models.dart:159` |
| 3-14-0#94 | download-code | yes | removed the spinner paragraph | `lib/project/download_code_button.dart:111-135` |
| 3-14-0#93 | index | yes | updated :57, **Set up** opens that row's tab; also ios:173 (was "opens on the Android tab") | `lib/project/run/deploy_button.dart:65,168-176` |
| 3-14-0#91 | ios | yes | updated :141 (`.pem` download), :147 (reuse file; a Nowa key file ending in `.p12` still works), :149 (field **Certificate Private Key (PEM)**, picker `.pem`, `.key`, `.p12`), :152 (Mac `.p12` → "This file isn't a PEM private key", nothing saved; the red icon/refresh text is gone) | `cloud_build_v2/ui/ios_details.dart:146-147`, `workflow_manager.dart:438-481` |
| 3-14-0#92 | ios | yes | removed "change the identifier ... click the pencil and Save" at :127 (pencil kept for a new API key); rewrote the troubleshooting **bundle ID** bullet :206 (current identifier must match the registered App ID) | `workflow_manager.dart:243-282` (`_syncBundleId` on every build start) |
| 3-14-0#95 | web | yes | updated :71, trash icon works while pending; removed the "no way to remove a pending domain / ask support" text | `web_deploy/.../custom_domain_section.dart:73-98`, `web_environment_manager.dart` (`hasCustomDomain`) |

Gone labels for these pages (`gone-labels.tsv`): all six resolved (L3, L7, L8, L9, L18 x2).

## Found while reading

- `project-settings.md:30`: the screenshot showed the old full-screen settings (top-bar gear, **Packages**, **Experimental flags**). The text update makes it wrong and no release-notes image shows the popup, so it's **removed** and replaced by a capture placeholder `account-project-settings-1`.
- `project-settings.md:12`: signed out (guest/playground), the side bar shows a gear (**Settings**) instead of the avatar, which opens the settings directly (`side_bar.dart:405-416`). Added half a sentence.
- `project-settings.md:5`: keywords: dropped "experimental flags, new UX", added "project settings", "run settings".
- `builds.md:14`: "It's off whenever you open the page from **Settings**" → "from **Project settings**" (still true: only the Deploy menu's **Android Debug** row turns **Debug mode** on, `deploy_button.dart:170`).
- `ios.md:120,173,202`: see rows above (Set up tab, Explain with AI wording).
- Checked and still right in 3.18.0: Deploy menu rows, footer and labels (`nowa_ui/deploy/deploy_menu.dart`), locked tab (lock + **Upgrade**), Deployment tabs and **Debug mode** note, signing key card, App Store Connect fields, **Important!** certificate warning, build card labels and hints (`workflow_details_page.dart:365-368`), quota dialog, web publish statuses, **Your Project has Problems**, custom domain labels, **Download Files**, code download popup and plan check, local-project **Sync to cloud** notice, phone **Build** button, permissions list, Constants labels, Sharing and **Make this project public?**, status-bar **Project ID** popup, **Shared Preferences** **Clear**, `codemagic.yaml` **Reset to default** bar.
- Not documented on purpose: the Deploy menu shows **Unavailable** instead of **Premium** only when Nowa runs as the iOS/Android app (`billing_models.dart:4`, `kShowPurchaseUi`); the "The build couldn't be started: ..." snack bar.

## Screenshots to retake

| Page | Image | What's different in 3.18.0 |
|---|---|---|
| `publish/index.md:48` | `/img/docs/publish/publish-index-1.png` | The menu itself matches, but the top bar around it still shows the avatar, bell and gear, which are gone (they're at the bottom of the left side bar). |
| `publish/ios.md:125` | `/img/docs/publish/publish-ios-1.png` | The certificate field is labelled **Certificate Private Key (PEM)**, not **Certificate Private Key**. Alt text still reads correctly. |
| `account/project-settings.md:30` | removed `/img/docs/account/account-project-settings-1.png` | Needs a new capture of the **Settings** popup (placeholder in the page): no top bar gear, no **Packages**, no **Experimental flags**. |

## For other groups

- **G15** `troubleshooting/known-issues.md:106` still links `../account/project-settings.md#experimental-flags`, which no longer exists. The plan already asks G15 to delete that known issue (`#new-ux-double-click`); until then the link is broken.

## For G11

- Changing the **Bundle Identifier** removes the old Kotlin folder and writes `MainActivity` again from Nowa's template (`core/project/rename.dart:228-239`, `MainActivityTemplate.writeForBundleId`), so hand edits to `MainActivity` are lost. The settings files themselves (Gradle `namespace`/`applicationId`, `PRODUCT_BUNDLE_IDENTIFIER`, manifest label, plist name) are patched in place. The user page only says the settings files keep the rest.
- iOS: every cloud build updates the saved `BUNDLE_ID` variable to the current Bundle Identifier before starting (`workflow_manager.dart:266-282`).
- iOS certificate key: the download is `ios_distribution_certificate_key.pem`; Nowa accepts any file whose text contains `PRIVATE KEY-----` (`.pem`, `.key` or a Nowa `.p12` that holds PEM text), so the "rename it to `.p12`" step in `#publishing` isn't needed (already in register row 3-14-0#91).

## Open questions

- Closing the popup with <kbd>Esc</kbd>: the popup is a standard dismissible dialog (`showNowaDialog`, `barrierDismissible: true`) and Nowa maps no other action to Esc at app level, so Flutter's default dismiss applies. Not tried in a live app.
- The toolchain sentence in `builds.md:70` rests on the 3.17.3/3.18 changelog and What's new: the server maps `projectFilesVersion` to the toolchain, which can't be checked in this repo.

## Word counts (git diff --word-diff=porcelain, lines `+` / `-`; page words before → after)

| Page | + | − | Words |
|---|---|---|---|
| `account/project-settings.md` | 41 | 45 | 2292 → 2119 |
| `publish/index.md` | 11 | 9 | 1342 → 1366 |
| `publish/builds.md` | 14 | 7 | 1127 → 1264 |
| `publish/android.md` | 7 | 5 | 2349 → 2397 |
| `publish/ios.md` | 32 | 30 | 3081 → 3088 |
| `publish/web.md` | 6 | 7 | 1091 → 1064 |
| `publish/download-code.md` | 1 | 2 | 571 → 537 |

Checks: `site-checks.py` 0 problems; `check-videos.mjs` passes; `audience-check.py` on my pages: 1 hit, `codemagic.yaml` at
`builds.md:70`, which was already there (no new hits; `deleteAccount` is written without parentheses, as Circuit shows it).
