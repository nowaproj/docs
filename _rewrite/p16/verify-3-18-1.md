# Verify: the 3.18.1 doc updates

Verifier for the 3.18.1 pass (register and log: `_rewrite/p16/changes-3-18-1.md`). Code: `/home/user/nowa-3181`
(`b314a26b8f`). Changes read with `git diff dbd0a905 -- docs`, only the pages in the register's **Applied** table (other
agents' screenshots, `CAPTURE` comments and Firestore/Firebase notes ignored). Paths below: `nowa_ui/…`, `core/…`,
`ai/…` = `packages/<pkg>/lib/src/…`.

## What I checked

| Claim on the pages | Verdict | Code ref |
|---|---|---|
| **Connect your AI agent** button above the field, only in an empty chat; **⋮** holds only **Custom Instructions**; **+** is **New chat** | Right | `nowa_ui/ai_chat/ai_chat_panel.dart:59-71,108-127`; `nowa_ui/ai_chat/ai_panel_header.dart:85-95` |
| Dialog: title, close, URL with copy button (check, **Copied**), "Agents sign in with your Nowa account. No API keys.", Local's key line | Right | `nowa_ui/mcp_connect/mcp_connect_view.dart:130-191,587-670` |
| Agent list **Claude** (Code, desktop, web) / **ChatGPT** (Codex, ChatGPT) / **Cursor** / **VS Code** (Copilot) / **Other**, and every install step in the table (Claude Code command with `--scope user` then `/mcp`; **Open Claude** → **Settings › Connectors**, **Add custom connector**, **Connect**; Codex `add … && login`; **Open ChatGPT** → **Plugins**, **Add custom MCP server**, **OAuth**, **@Nowa**; **Add to Cursor** then **Settings › Tools & MCP** › **Connect**; **Install in VS Code**, sign in; Other: remote server over **HTTP**) | Right | `mcp_connect_view.dart:198-411`; deep links `ai/ui/mcp_connect_host.dart:127-134` |
| Local MCP: no sign-in steps, Claude app and ChatGPT app hidden, only coding agents | Right | `mcp_connect_view.dart:223-224,263-265,278-303,316-338` |
| "The link didn't open. Install the app, or add the URL in its MCP settings." when a one-click link fails | Right | `mcp_connect_view.dart:403-407`; `mcp_connect_host.dart:114-121` |
| Tabs **Nowa MCP** / **Local MCP** when the account has both | Right (desktop with the `local_mcp` grant and a hosted URL) | `mcp_connect_view.dart:153-163`; `mcp_connect_host.dart:72-76,89` |
| Status line "Agents work on the project open in this window" / "Connecting this window…" / "This window can't connect: …" | Right | `mcp_connect_view.dart:552-563` |
| Calls left ("25 of 30 calls left today", "Unlimited calls") opens **Usage** | Right | `mcp_connect_host.dart:46,106-112,136-146`; `core/settings/account_editor_settings/mobile_settings_page.dart:28` |
| Local MCP on loopback, token kept across launches, port 4680 message | Right | `ai/mcp/mcp_access.dart:64-88`; `mcp_connect_host.dart:96-98` |
| Nowa MCP address `https://mcp.nowa.dev/mcp` (screenshot alt text) | Right: answers 401 with `www-authenticate: Bearer resource_metadata="https://mcp.nowa.dev/.well-known/oauth-protected-resource/mcp"` (checked live); the client takes the URL from the server's welcome | `core/realtime/realtime_client.dart:73,195`; `ai/mcp/mcp_relay.dart:12`; `nowa_ui/design/mcp_connect.dart:5` |
| Opening a project starts a new chat; old ones in **Chat history** | Right | commit `2ec56e952` (`openLastChat` removed from `ai/ai_manager.dart`, `last_chat.dart` deleted) |
| **Set up VS Code** with **Download VS Code**, **Set its folder in Local Setup**, **Open in Nowa instead**; other failures show an error | Right (from **Open in VS Code** in code mode and in the details panel) | `nowa_ui/environment/vscode_setup_dialog.dart:45-87`; `core/file_system/actions/edit_code_io.dart:20-59`; `lib/project/download_code_button.dart:43-56`; `core/widgets/code_editor/code_editor_details.dart:43` |
| Nowa looks in the **VS Code Path** folder first, then the usual places, inside the Mac app too; defaults unchanged; label **VS Code Path** | Right | `core/runner/vscode.dart:13-54`; `core/settings/editor_settings/local_setup.dart:35,234` |
| Patched files (`Info.plist`, `AppDelegate.swift`, `build.gradle(.kts)`, `settings.gradle(.kts)`, Groovy too; owned keys removed; string lists merged; `CFBundleURLTypes` owned) vs written whole (manifest, Podfile, `web/index.html`) | Right | `core/file_system/templates/file_template.dart:26-46`; `…/ios/info_plist_template.dart:13-35`; `…/ios/app_delegate_swift_template.dart:12-37`; `…/android/gradle_package_lines.dart`; `…/platform_file_patch.dart:151-183`; `…/android/manifest_template.dart:4` (not patched); `core/interpreter/packages/package_config/package_config_service.dart:86-92,113-119,143-156,190-206` |
| Push off keeps background modes; Firebase disconnect takes the plugin out of both Gradle files; export compliance key kept | Right | `package_config_service.dart:351-358` (`UIBackgroundModes` isn't an owned snippet); `packages/data/lib/src/firebase/setup/fb_setup_manager.dart:269-270` |
| Podfile `platform :ios` never below 15.0; Google Maps and RevenueCat ask 14.0 | Right | `core/toolchain/toolchain.dart:11`; `package_config_service.dart:374-384`; `…/integrations/revenuecat_package_config.dart:22`, `google_maps_package_config.dart:19` |
| R8 line added before each Android build or device run when `gradle.properties` doesn't set it, commit "Keep R8 keep rules as before AGP 9" | Right; commit only on the same clean-Git terms as the Android update | `core/toolchain/android_files.dart:47-48,98-118,132-145`; `toolchain.dart:22-25`; `core/runner/run_preflight.dart:40-43` |
| Translation delegates on `material_ui`, upgraded when the project opens | Right | `core/localization/l10n_service.dart:170,463-503` |
| Numbered placeholder list items `[title 0]`… | Right (format `[name index]`; model fields carry the item's number) | `core/interpreter/mock.dart:271-281,328,382-393,437` |

Also: `site-checks.py` 0 problems; `check-videos.mjs` 31 embeds valid; `audience-check.py` finds nothing new on the user
pages (its 6 hits on `revenuecat.md` and `glossary.md` predate this pass). Anchors: every heading and `{#id}` on the changed
pages kept; no link points at a removed anchor.

**External agent access.** Kept the team's wording ("open to a few accounts for now: email `team@nowa.dev`"). The 3.18.1
client doesn't clearly show the button to every signed-in user: it shows it when the server's welcome carries an MCP URL
or the account has `local_mcp` (`ai/ui/chat_panel/ai_chat_panel.dart:282-286`). Every signed-in window connects to the
server "plan or not" (commit `a803b4a79`), but `mcpUrl` is optional in the welcome (`realtime_client.dart:32`) and the
server, not the client, decides who it serves (`nowa_mcp`). So whether everyone sees the button is the server's call.

## Changes I made

### `ai/external-agent.md` (7)

Body (without front matter and image alt text) was +201 words over `dbd0a905`; now +176. No step dropped.

- `~` Before you start: "an account that has access to connecting agents" → "an account that can connect agents" (reads better; team wording on access kept).
- `~` Nowa MCP and Local MCP bullets tightened. Local MCP's "URL stays the same, so you set up your agent once" moved up here from the paragraph below.
- `~` Steps 3 and 4 merged (6 → 5 steps). Step 2 now says the URL has its copy button at the top: step 3 had put the URL's copy button on the right, where only the commands' are (`mcp_connect_view.dart:165-169`).
- `~` Step 4 also says the status line explains why a window can't connect. The calls paragraph said "If your window can't connect, that line says why instead", but the status and the calls left sit side by side and the calls line doesn't change (`mcp_connect_view.dart:564-581`).
- `~` Table: "With **Nowa MCP**" and "**Nowa MCP** only" taken out of the cells; one sentence under the table covers Local MCP (only coding agents have steps, no sign-in).
- `~` Link-failure sentence shortened; quotes "The link didn't open" and points to [Add Nowa to Cursor].
- `−` The paragraph "**Local MCP** listens only on your own computer…": its facts are in the Local MCP bullet (same computer, URL unchanged) and step 4 (keep Nowa open). Server-not-running opener "This is about **Local MCP**." → "With **Local MCP**, the full message is…".

### `code/generated-code.md` (2)

- `~` "Turning an integration off takes its lines out again" + ", except background modes, which stay in `UIBackgroundModes`": they're not an owned snippet, so they're never removed (`package_config_service.dart:351-358`; `info_plist_template.dart:22-26`). Matches the push-off bullet further down.
- `~` R8 commit: "with Git, it commits that alone, on the same terms, as …": `_keepR8Rules` commits only through `_cleanGit` (nothing staged, the file had no other change), like the Android update (`android_files.dart:98-118,132-145`).

### `design/responsive.md` (1)

- `~` List row: "each with its own number in its text, such as…" → "with numbered text, such as…" (shorter, same wording as `show-data.md`).

### `_rewrite/p16/changes-3-18-1.md`

- `+` Screenshots to retake: `integrations/show-data.md:34`, `integrations-show-data-1.png` shows `[title]` three times; the text under it now says `[title 0]`… Alt text ("title in brackets") is still true, so the image stays.

## Pages checked with no fix

`ai/index.md`, `ai/undo-and-history.md` (line 60 only), `account/plans-and-usage.md`, `reference/glossary.md`,
`code/vs-code.md`, `get-started/desktop-app.md`, `account/project-settings.md`, `integrations/google-maps.md`,
`integrations/revenuecat.md`, `integrations/show-data.md`: every changed line matches 3.18.1, in place, no version or
"now/new" talk, voice matches.

## Couldn't confirm

- Who can connect, and whether the button shows for accounts without `nowa_mcp` (server; see above).
- What an agent sees when Nowa MCP calls run out (server-side message): the page keeps "Nowa refuses your agent's calls until the period resets".
- The Claude and ChatGPT settings paths (**Settings › Connectors**, **Plugins**, **Add custom MCP server**) are quoted from Nowa's dialog, not checked in those apps.

## Notes and open questions

- The register's Screenshots table still says `ai-external-agent-1.png` was removed for a `CAPTURE` comment. Another agent has since put a retaken screenshot on the page (the 3.18.1 dialog, web app, Nowa MCP, Claude picked, "Unlimited calls"); I checked its alt text against the image and left both as they are.
- `revenuecat.md:49` and `google-maps.md:34` say the app "needs iOS 15 or later" once the integration is on. True, but iOS 15 is Flutter 3.50.1's minimum for every app now, so the integration no longer raises it. Left as written; the sentences could go if the team wants the pages shorter.
- Glossary **MCP** row names **Nowa MCP** but not **Local MCP**. Not wrong, so left.
