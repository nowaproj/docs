# Phase 16 verifier log: G02 (Nowa AI)

Pages: `docs/ai/chat.md`, `connectors.md`, `context.md`, `external-agent.md`, `index.md`, `modes.md`, `prompting.md`,
`undo-and-history.md`. Diffed against `origin/main` (the WIP commits hold most of the writer's edits). Every changed
line checked in `/home/user/nowa-3180`; each page then read top to bottom against 3.18.0.

## What I checked

| Area | Result | 3.18.0 ref |
|---|---|---|
| Activity line (chat.md **Read the conversation**) | Right: live label with "…", elapsed after 20 s, summary of at most two things ("Built the Login screen and updated the Home page"), steps with thoughts in between, **Open** icon on a done step that changed a file or declaration, **Show N earlier steps** past 12 steps, warning when a change never worked or nothing worked, a step made good later stays calm. "Using" + tool name for connector steps. A reply can hold several lines (split by text and task cards), so "one line" became "a line" | `nowa_ui/ai_chat/chat_activity.dart:20,30-60,213-225,293-302,442-447`; `ai/ui/chat_response_mapper.dart:17,330-470,1155-1166` |
| Stop | Fixed: the stopped reply ends with "Stopped while …" **or** "You stopped this response.", never both (`stopped: stopped && blocks.lastOrNull is! _Stretch`). **Abort** / **Cancelling...** right | `chat_response_mapper.dart:219,441`; `nowa_ui/ai_chat/chat_response.dart:95-115`; `ai_chat_field.dart:283,294` |
| Retry | Right: no new message, the run goes on from where it ended. "continue with your last task" survives only in the max-turns banner (**Continue with the request**), which the docs don't cover | `ai/chat_session.dart:220-230`; `ui/content_views.dart:478-510` |
| Mode menu, thinking levels | Right: **Switch mode**, the three descriptions and hints, slider labels and tooltips, **Needs a paid plan**, **Time to level up**, **Start here**. "Deep Thinking … takes longer and uses more credits" matches the code comment and the 3.18.0 changelog | `ai/ui/chat_field/mode_menu.dart:17-69`; `ai/agent/agent.dart:39-58,85-88`; `core/widgets/nowa_dialogs.dart:103` |
| Design → Agent (Make it real gone) | Right: Design agent has `suggest_next_steps`; a suggestion whose mode differs shows the mode badge and switches mode | `ai/agent/designer_agent.dart:20-60`; `ai_chat_panel_mapper.dart:120-135`; `tools/next_steps_tool.dart` |
| Plan reads Supabase | Right: `mcpReadOnly`, Supabase only, `read_only=true` | `agent/planning_agent.dart:13`; `mcp/agent_mcp_configs.dart:9-14` |
| Tasks card | Right: progress bar, later updates as one line | `nowa_ui/ai_chat/chat_tasks.dart:36-43,93-120`; mapper `:244-262` |
| Auto-approve tools | Right: **Auto-approve tools (all connectors)** in every connector's menu, one switch per project on this device; **Connected: &lt;ref&gt;**, **Switch project…**, **Turn off MCP**, **Enable MCP** / **Manage MCP** | `nowa_ui/ai_chat/ai_chat_field.dart:333-450`; `chat_mcp_button.dart:30`; `ai/assistant_options_manager.dart:49-58,112` |
| Connectors remembered | Right (per project, this device, account still connected) | `ai/mcp/mcp_manager.dart:52-74` |
| Figma connect | Dialog closes with a snackbar on error or after 120 s. Not live-tested (same as writer); wording matches `known-issues.md#figma-connect` and `account-settings.md:64` | `core/figma/figma_auth_dialog.dart:16-28`; `core/settings/oauth_settings/auth_dialog.dart:44-75` |
| Account settings path | Right: **Account settings** → **Account details** → **Connected accounts** | `nowa_ui/side_bar/side_bar.dart:491`; `nowa_ui/settings/account_settings.dart:41,121`; `account_details.dart:62` |
| Undo dialog | Right: **Undo This Request?** / **Undo N Requests?**, file list, **Cancel**, **Continue** | `ai/checkpoints/checkpoint_warning.dart:40-55` |
| Checkpoints record moves, not Git | Right: `move_file_tool.dart` calls `startFileChange`, `git_tool.dart` doesn't | `grep startFileChange packages/ai/lib` |
| Latest chat reopens | Right (existing projects only) | `ai/last_chat.dart:7-20`; `ai/ai_manager.dart:87` |
| Context: several widgets, Instant play, one-message selection, long text files, what Nowa AI receives | Right: all selected widgets; `playFocus.active` while Instant play runs with the chat, screen on top plus **Select** picks; selection chip hidden once answered until it changes; text over 200,000 characters cut in the middle; classes over 4,000 characters go as a reference; globals map with a chat's first message, again only when someone else changed it | `ai/prompt_controller.dart:63-160,300-320`; `ai/attachments/attachment_caps.dart:10-80`; `designer/play_mode/instant_play_host.dart:175,190` |
| External agent: tool names | Right: served tools = Agent-mode tools + `search_code`, minus the excluded list (no `check_render`, `get_globals`, `api_instructions`, `spawn_explorer`, chat-card tools); board tools; `open_project` `package`. Comment tools (`list_comments`, …) only behind the debug comments flag, so correctly left out | `ai/mcp/nowa_mcp_server.dart:39-66,300-320,391-420`; `mcp_board_tools.dart:19,49,139`; `mcp_canvas_tools.dart:491-500` |
| External agent: plan-based access, web entry, calls left | Right: `external_agent` grant; web shows the desktop-app dialog; "25 of 30 calls left today/this week/this month" or "Unlimited calls", opens **Usage**; calls refused when used up | `ai/ui/chat_panel/ai_chat_panel.dart:236-252`; `ai/ui/mcp_connect_dialog.dart:23-46,109-150`; `ai/mcp/mcp_call_meter.dart:48-60` |
| External agent: file guards | Right: `.nowa/` and generated l10n refused; Info.plist / AndroidManifest editable, permissions via `set_permissions`; outside-package writes ask **Edit a file outside &lt;package&gt;?** with **Cancel** / **Allow** | `ai/tools/write_guard.dart:7-100`; `nowa_ui/edit_approval/edit_approval_dialog.dart:46-76`; `ai/mcp/mcp_backend_tools.dart:20-26` |
| Index: Git row, web search, live API calls, build logs, render checks, usage | Right: `git` in Agent mode only, refuses restore/reset/checkout -- file, branch -d/-D, push/pull/fetch/remote/clone; `web_search` and `http_request` are backend tools; `read_build_log` reads a cloud build or the last web publish; `check_render` phone + tablet; info icon "N in · N out" → **Details** with **Global Usage** | `ai/tools/git_tool.dart:10-110`; `tools/cli/cli_git.dart:8,205-209`; `ai/agent/agent.dart:150-190`; `tools/logs_tools.dart:152-175`; `tools/check_render_tool.dart:8-35`; `nowa_ui/ai_chat/ai_panel_header.dart:74-84`; `ai/ui/session_details_popup.dart:38-75` |
| Explain with AI on a failed build | Right: sends the build ID and asks Nowa AI to read its log; web publish and the run preview send the log | `core/cloud_build_v2/ui/current_build_card.dart:398-405,478-482`; `core/web_deploy/web_deploy_widgets/publishing_error.dart:75-78` |
| Labels on the unchanged parts of the pages | All found in 3.18.0 (starter chips, **Created Widgets**, **Constants updated**, **Queued**, **View Raw Data**, error cards, bug report, plan card, history list, Add context palette, **OAuth Authentication Required**, **Custom Instructions**) | grep in `packages/` |
| Constraints | No version, "now/new/improved" wording added (the Figma note's "for now" belongs to the known issue); headings and anchors unchanged on all eight pages; no duplicate sections | `git diff origin/main` |
| Checks | `site-checks.py`: 0 problems. `check-videos.mjs`: 32 embeds, 27 files valid. `audience-check.py docs/ai/*.md`: 0. Both reused videos exist in `static/videos/whats-new/` | |

## Changes I made

**chat.md**
- `~` :29 Stop: "and ends with "You stopped this response."" → "or with "You stopped this response."". The two never show together (`chat_response_mapper.dart:219`).
- `~` :45 "one line under your message" → "a line": text and task cards split a reply into several lines (`chat_response_mapper.dart:120-175`).
- `~` :51 "click **Open**" → "click its **Open** icon": it's an icon button with the tooltip **Open** (`chat_activity.dart:293-302`).

**connectors.md**
- `~` :15 Shortened the remembered-connector bullet (same facts, 8 words fewer).

**context.md** (page had grown by ~150 words)
- `~` :20 Shortened the one-message selection sentence (dropped the reason clause).
- `−` :60 Dropped "while a plain widget you selected always goes in full" (detail a user doesn't need; still true, `attachment_caps.dart:7-9`).
- `~` :64 Map paragraph: merged the "goes again" and credits sentences, dropped "Nowa AI can look at it whenever it needs to".

**external-agent.md** (page had grown by ~330 words)
- `−` The **Work in your team's monorepo** section (H2): the outside-package approval became one safeguard bullet, since it is one, and `code/import.md#work-with-a-monorepo` (G05) already covers it with the same dialog. Dropped "Nowa AI asks the same way" (on import.md). No page links to the removed heading; it didn't exist on `origin/main`.
- `~` The UI-package paragraph moved under the tool table, next to the board tools, with the video. Not limited to UI packages: in 3.18.0 the building rules every connected agent gets tell it to place what it made on the board with its `@Preview` states and to keep variants and mocks in `design/` in every project (`mcp/nowa_mcp_guidance.dart:34,62-67`, "Variants and prototypes (every project)"). Cut "for a screen, its prototype at the end" and "Your agent checks each one in a screenshot before it says it's done": guidance an outside agent may not follow, not something Nowa does.
- `~` Board row: "place widgets on a board, each in its own row with its preview states" → "place widgets on it"; dropped "and shows every preview state of a widget" (the paragraph below says it).
- `~` Calls-left sentence tightened ("Under the help text, … Click it" → "The dialog also shows … : click it").
- `~` Info.plist / AndroidManifest safeguard tightened to one sentence (same facts).
- `~` Setup row (found while reading): "the way the **Permissions** panel does" → "the way **Permissions** in project settings does". Permissions is a project settings page, not a panel (`core/settings/permissions/permission_settings.dart:12`; `account/project-settings.md` "Set permissions").
- `−` Keyword "UI package" (no longer named on the page).
- Page: 1589 → 1483 words (origin/main 1263).

**index.md** (page had grown by ~120 words)
- `~` :44 Web search folded into the previous sentence; dropped the "package's latest docs" example.
- `~` :47 "and keeps everything that uses them working" → "without breaking what uses them".
- `~` :48 "checks how the screens it built look at phone and tablet sizes" → "checks its screens at phone and tablet sizes"; "a failed cloud build" → "a failed build".
- `~` :50 APIs row: dropped "It can look up the service's docs" (web search is in the first row) and "still" (change wording); "sends the real request to see what comes back" → "tries the real request first".
- `~` :88 Errors bullet rewritten in two plain sentences (same facts: log sent for the preview and web publish; for a failed build Nowa AI reads the whole build log).

**modes.md, prompting.md, undo-and-history.md**: no changes; all plan rows done and correct.

## Word counts (origin/main → writer → after verify)

| Page | origin/main | writer (HEAD) | now |
|---|---|---|---|
| chat.md | 1405 | 1320 | 1322 |
| connectors.md | 1460 | 1519 | 1512 |
| context.md | 956 | 1107 | 1077 |
| external-agent.md | 1263 | 1589 | 1483 |
| index.md | 1698 | 1820 | 1795 |
| modes.md | 1215 | 1208 | 1208 |
| prompting.md | 2457 | 2462 | 2462 |
| undo-and-history.md | 976 | 976 | 976 |

What's left of the growth is plan ADD/UPDATE rows: the Git row and the activity-line facts (index), the Instant play bullet and the receive section (context), the calls-left line, new tools and the board-rows paragraph with its video (external-agent).

## Screenshots to retake (add to the writer's list)

| Page | Image | What's different now |
|---|---|---|
| ai/index.md | `/img/docs/ai/ai-index-1.png` | Chat field shows two chips (**Agent**, **Thinking**); 3.18 has one chip (**Agent · Thinking**). Alt text matches the old image. |

## For G11 (`code/generated-code.md`)

In addition to the writer's three notes: the building rules served to every connected agent put `@Preview` variants, mocks
and prototypes in `design/<feature>.dart` in **every** project, not only pureUI packages ("unless the project already
keeps them somewhere else"); in a pureUI package `write_top_level_code` puts them there by itself, and `lib/` never
imports or exports `design/` (`packages/ai/lib/src/mcp/nowa_mcp_guidance.dart:62-67`, `write_guard.dart` `exportRefusal`).
`generated-code.md:93` already matches the Info.plist / AndroidManifest rule.

## Couldn't confirm

- Figma linking (writer's open question 1): not testable here; the note follows the known issue.
- Whether "email `team@nowa.dev`" is still the way to get external-agent access (writer's open question 2): access is
  the `external_agent` plan grant; which plans carry it is server-side.
- "Deep Thinking takes longer": only from the code comment at `agent/agent.dart:85-86` and the changelog's credits note.

## Open questions

1. `undo-and-history.md:38` lists what checkpoints don't record (packages, fonts, Git, Figma, Supabase). `set_up_languages`
   (`tools/languages_tool.dart`) doesn't call `startFileChange` either, so a language setup may not be undone by a
   restore. Not confirmed (its writes may be recorded another way); left the list as it is.
2. `index.md` "Git" row starts with "In **Agent** mode", while the table's intro already says Design and Plan use only
   part of the list. Kept, since Git is the one row where users may expect it in every mode.
