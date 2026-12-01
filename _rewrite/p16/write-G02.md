# Phase 16 writer log: G02 (Nowa AI)

Pages: `docs/ai/chat.md`, `connectors.md`, `context.md`, `external-agent.md`, `index.md`, `modes.md`, `prompting.md`,
`undo-and-history.md`. Every fact checked in `/home/user/nowa-3180` (refs below). PR #31's 3.17 edits (several chats,
queued messages, Chat history icon, mode menu with slider, paid thinking levels) were checked and kept as they are.

Note: the orchestrator's WIP commit `a68cfa6` took in most of these edits while I worked; diffs and counts below are
against `2e15707` (the plan commit).

## Plan rows

| Row | Page | Done | How, page:line | 3.18.0 ref |
|---|---|---|---|---|
| 3-14-1-to-3-15-0#65 activity line | chat.md | yes | Updated: **Read the conversation** rewritten for the live line, its summary, steps with **Open**, **Show N earlier steps**, warning icon (chat.md:43-56); old screenshot `ai-chat-1.png` replaced by the 3.15.0 activity-line video (:47-49); **Stop a request** now says "Stopped while …" / "You stopped this response." (:29) | `nowa_ui/ai_chat/chat_activity.dart:30-330,450`, `chat_response.dart:94-115`, `ai/ui/chat_response_mapper.dart:13-17,330-470` |
| 3-14-1-to-3-15-0#65 | modes.md | yes | Updated: Tasks card + one-line updates (:55); Think Mode note no longer names **Thinking process** (:72) | `nowa_ui/ai_chat/chat_tasks.dart:7-50,96-140`; mapper `:237-262` |
| 3-14-1-to-3-15-0#66 Make it real gone | modes.md, prompting.md | yes | Updated: Design mode's end card replaced by "Keep refining / Make it work" with **Suggested next steps** and the **Agent** badge (modes.md:33-36); table row **Design**, then **Agent** (:79); prompting.md:24 | `ai/tools/next_steps_tool.dart:1-60`, `ai/ui/chat_panel/ai_chat_panel_mapper.dart:130`, `nowa_ui/ai_chat/ai_chat_next_steps.dart:45-107` |
| 3-14-1-to-3-15-0#66 | chat.md | no change needed | chat.md:64-71 (**Suggested next steps**, mode badge) already right | |
| 3-14-1-to-3-15-0#67 Plan reads Supabase | modes.md, connectors.md | yes | Updated: modes.md:40, :53; connectors.md:14 | `ai/agent/planning_agent.dart:8-15`, `ai/mcp/agent_mcp_configs.dart:9-14`, `ai/agent/designer_agent.dart:14` |
| 3-14-1-to-3-15-0#68 connectors remembered | connectors.md | yes | Updated :15 | `ai/mcp/mcp_manager.dart:52-71` |
| 3-14-0#2 Auto-approve in every menu | connectors.md | yes | Updated :16, :74, :76 (capture comment), :93-94, :98; added the row to the Supabase menu table (:35) | `nowa_ui/ai_chat/ai_chat_field.dart:405-445`, `ai/assistant_options_manager.dart:53-56` |
| 3-14-0#99 Figma connect | connectors.md | yes, not live-tested | Updated step 2 (:60: the dialog closes and says why) and the note (:63-65). Live test not possible here; wording matches G13 (`account-settings.md:64`) and G15 (`known-issues.md#figma-connect`). See open questions | `core/figma/figma_auth_dialog.dart:16-28`, `core/settings/oauth_settings/auth_dialog.dart:44-73` |
| 3-16#12 Data panel | connectors.md | yes | Updated :53 (**Supabase** tab of the **Data** panel) | `ai/tools/instruction_tools.dart:154`, `nowa_ui/side_bar/side_bar.dart:107-115` |
| 3-16#19 panel header | chat.md | no change needed | chat.md:39 already right | |
| 3-16#19 | index.md | yes | Updated **Usage and credits** (:95): ring above the chat field, info icon "N in · N out", **Details**, **Global Usage** | `nowa_ui/ai_chat/ai_panel_header.dart:74-84`, `ai_chat_credits.dart:8-45`, `ai/ui/session_details_popup.dart:38-80` |
| 3-14-1-to-3-15-0#21 several widgets | context.md | yes | Updated :15 | `ai/prompt_controller.dart:290-299` |
| 3-16#2 Select in Instant play | context.md | yes | Added one bullet (:17), linked to G08's `test/instant-play.md#edit-while-it-plays` | `ai/prompt_controller.dart:138-144,309-320`, `designer/play_mode/play_focus.dart`, `instant_play_host.dart:175,255` |
| 3-16#20 what Nowa AI receives | context.md | yes | Updated :58-64 (big classes as a pointer, map with a chat's first message and again only after your changes) | `ai/attachments/attachment_caps.dart:10,36-80`, `ai_attachement.dart:148-167`, `ai/prompt_controller.dart:66-80` |
| 3-17#19 drop images on the chat | context.md | yes | Updated :37 | `ai/ui/chat_panel/ai_chat_panel.dart:490-492` |
| 3-14-1-to-3-15-0#7 edit approval | external-agent.md | yes | Added in new section **Work in your team's monorepo** (:95-97) | `ai/tools/write_guard.dart:7-60`, `nowa_ui/edit_approval/edit_approval_dialog.dart:46-76` |
| 3-14-1-to-3-15-0#8 UI package | external-agent.md | yes | Added (:99-106) with the 3.14.1 board-rows video. Not marked Enterprise (see 3-17#34) | `core/project/pure_ui.dart:66-82`, `ai/mcp/nowa_mcp_guidance.dart:34,63`, `ai/mcp/mcp_board_tools.dart:136-150` |
| 3-14-1-to-3-15-0#9 MCP tools | external-agent.md | yes | Updated table: Projects (package), Board (`list_boards`, `get_board`, `place_on_board`, states in screenshots) (:78-80) | `ai/mcp/nowa_mcp_server.dart:300-330,390-420`, `mcp_board_tools.dart:10-60`, `mcp_canvas_tools.dart:490-500` |
| 3-16#39 move files | external-agent.md, index.md | yes | Editing row adds `move_file`, `set_up_languages` (external-agent.md:82); index.md:47 | `ai/tools/move_file_tool.dart`, `ai/agent/agent.dart:150-190` |
| 3-17#27 build logs | external-agent.md, index.md | yes | `read_build_log` (external-agent.md:82); index.md:48 and :88 | `ai/tools/logs_tools.dart:152-165`, `core/cloud_build_v2/ui/current_build_card.dart:470-482` |
| 3-17#28 Info.plist / AndroidManifest | external-agent.md | yes | Updated safeguard (:90): can edit them, permissions via `set_permissions`, Nowa's own project settings and generated translation files refused. index.md:47 already says "your app's iOS and Android setup" | `ai/tools/write_guard.dart:62-90`, `ai/mcp/mcp_backend_tools.dart:20-26` |
| 3-17#34 access by plan | external-agent.md, index.md | yes | Removed the Enterprise badge and "Enterprise only" (:10, :14, keywords); web entry points to the desktop app (:18); calls left and refused calls (:48); index.md:18 | `ai/ui/chat_panel/ai_chat_panel.dart:236-252`, `ai/ui/mcp_connect_dialog.dart:109-150`, `ai/mcp/mcp_call_meter.dart:48-60`, `ai/mcp/external_agent_access.dart` |
| 3-17#39 web search, live API calls | index.md, external-agent.md, undo-and-history.md, prompting.md | yes | index.md:44 (web search), :50 (APIs); external-agent.md:93; undo-and-history.md:38 (dropped "generated API code"); prompting.md:117 | `ai/ui/chat_response_mapper.dart:772-779,1104-1115`, `ai/tools/instruction_tools.dart:66-90`, `nowa_mcp_server.dart:39-52` (api tools excluded) |
| 3-18#9 Git tool | index.md, external-agent.md | yes | Added a **Git** row (index.md:51, Agent mode only, refusals); `git` in the Editing row (external-agent.md:82) | `ai/tools/git_tool.dart:10-100`, `ai/agent/agent.dart:172-173` |
| 3-16#18 load packages | index.md | yes | Dropped the experimental-setting sentence (:49) | `ai/tools/packages_tool.dart` |
| 3-18#16 Deep Thinking credits | modes.md | yes | "It takes longer and uses more credits." (:65). No model named | `ai/agent/agent.dart:85-88` (comment: "the extra time and credits Deep Thinking costs"), changelog 3.18.0 |
| 3-14-0#1 Restore dialog | undo-and-history.md | yes | Updated step 3 (:20): **Undo This Request?** / **Undo 3 Requests?**; removed `ai-undo-2.png` (it showed the old title and body) | `ai/checkpoints/checkpoint_warning.dart:40-55` |
| 3-14-1-to-3-15-0#69 latest chat reopens | undo-and-history.md | yes | Added one sentence (:58) | `ai/last_chat.dart:7-20`, `ai/ai_manager.dart:87-89` |

## Found while reading

- **Retry** no longer sends "continue with your last task" or replays the first message: it continues the turn the run
  ended on, with no new message (chat.md:79). `ai/chat_session.dart:220-230` (3.13: `nowa-3130/.../chat_session.dart:229-236`).
- **Open in New Tab** on chat rows, **Code cards**, **Show raw code** and the **Tool is running** tooltips are gone
  (covered by the rewrite of chat.md:43-56).
- A selection goes with one message: once Nowa AI answers, its chip goes away until the selection changes (context.md:20).
  Very long text files are cut in the middle (context.md:42). Both from #3638 (3.15.0), not in the changelog.
  `ai/prompt_controller.dart:130-135`, `ai/attachments/attachment_caps.dart:12-30`.
- Checkpoints also record files Nowa AI moves or renames; its Git commands aren't recorded (undo-and-history.md:38).
  `ai/tools/move_file_tool.dart` calls `startFileChange`, `ai/tools/git_tool.dart` doesn't.
- Account settings path for Figma: avatar at the bottom of the left sidebar → **Account settings** → **Account details**
  → **Connected accounts** (connectors.md:78; decision 3). `nowa_ui/side_bar/side_bar.dart:433-496`,
  `nowa_ui/settings/account_details.dart:62`, `core/figma/figma_settings_section.dart:67`.
- index.md:19: the conversation shows a live line that sums up the steps, not a line per step.

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| ai/undo-and-history.md | `/img/docs/ai/ai-undo-2.png` (removed from the page) | Dialog title is **Undo This Request?** / **Undo N Requests?**; body "This undoes this request … and puts back the following files. Edits you made to them since are lost. Your messages stay, and Reapply Checkpoint brings the AI's changes back." Re-add after step 4 once retaken. |
| ai/chat.md | `/img/docs/ai/ai-chat-1.png` (replaced by the video, now unused) | Thinking process rows, step icons and Writing code cards are gone: one activity line, opened to show its steps with **Open**. |
| ai/undo-and-history.md | `/img/docs/ai/ai-undo-1.png` | Checkpoint line is right; below it the old collapsed Thinking process and step rows (now the activity line). |
| ai/connectors.md | `/img/docs/ai/ai-connectors-2.png` | Approval card is right; above it the old Thinking process rows. |
| ai/modes.md | `/img/docs/ai/ai-modes-1.png` | Shows two chips (Agent, Thinking) and a menu without the thinking-level slider; 3.18 has one chip (**Agent · Thinking**) and the slider under the modes. |
| ai/context.md | `/img/docs/ai/ai-context-1.png` (low priority) | Palette is right; the chat toolbar behind it shows the old two chips. |
| ai/connectors.md | capture `ai-connectors-1` (still a placeholder) | Menu label is now **Auto-approve tools (all connectors)**; capture comment updated. Waits for Figma linking to work. |

## For other groups

- **G11** (`code/generated-code.md`):
  - Nowa AI and connected agents may edit `Info.plist` and `AndroidManifest.xml`; writes to `.nowa/` are refused
    ("Nowa's own project state"), and so are writes to generated l10n files (edit the ARB files instead)
    (`packages/ai/lib/src/tools/write_guard.dart:62-90`). Same as register 3-17#28.
  - UI (pureUI) packages: a workspace member, or a package with a `design/` folder, with no `lib/main.dart`
    (`packages/core/lib/src/project/pure_ui.dart:66-82`). Agents put `@Preview` functions, mocks (`mock*` functions or
    variables, `*Mock`, `*Mocks`, `*MockData`, `*SampleData` classes), `*Prototype` widgets and preview helpers in
    `design/<feature>.dart`; an edit that would make a `lib/` file export `design/` is refused
    (`write_guard.dart` `exportRefusal`).
  - In a monorepo, a write outside the package being edited needs the user's **Allow**; a path outside the project is
    refused (`write_guard.dart:7-60`).
- No text changes needed on other groups' pages: `guides/ai-tips.md:75`, `reference/glossary.md:38`,
  `account/plans-and-usage.md:23`, `account/account-settings.md:64` and `troubleshooting/known-issues.md#figma-connect`
  already match these pages.

## Open questions

1. **Figma linking** (3-14-0#99) couldn't be tested live. The note follows platform issue P117 (still "Live" in
   `nowa/docs/platform_issues/README.md`, server fix never merged) and no fix in the 3.14-3.18 changelogs. If linking
   works now, delete the note at connectors.md:63-65 and the known issue.
2. **"email team@nowa.dev to get access"** (external-agent.md:14) is kept from the 3.13 page; access is now a plan grant
   (`external_agent`), and which plans include it is server-side. Confirm the email route is still right.
3. **Deep Thinking "takes longer"**: from the code comment at `ai/agent/agent.dart:85-88` and the 3.18 changelog's
   credit note; no client-side timing to check.
