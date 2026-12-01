# Verifier log G13: Account, plans, help, workspaces

Pages: `account/account-settings.md`, `account/help.md`, `account/index.md`, `account/plans-and-usage.md`,
`account/projects.md`, `account/workspaces.md`. Diffed against `origin/main`. Every changed line checked in
`/home/user/nowa-3180` (refs relative to it). Server-only facts checked against `docs/new/change-log.md`.

## What I checked

- **Account menu** (`nowa_ui/side_bar/side_bar.dart:400-500`): avatar at the bottom of the left side bar, tooltip
  **Account**, opens a panel with name and plan badge, then **Project settings** (shows Ctrl/⌘ + ,), **Account settings**,
  **Log out**. Signed out, a gear (**Settings**) instead. All wording on the pages matches.
- **Sentence-case labels** (`nowa_ui/settings/account_settings.dart:41-42,121-128`, `account_details.dart:37-62,115-119,
  241,248,310`): groups **Account settings** / **Editor settings**; pages **Account details**, **Billing**, **Usage**,
  **Organization** (only with an organization picked: `account_settings_mapper.dart:40`, `account_editor_settings.dart:139`),
  **Local setup**, **Git**. **First name**, **Last name**, **Upload new image**, "Signed in with Google", **Change email**,
  **View plans**, **Change password** / **Set password**, **Log out**, **Delete account**, **Connected accounts**. Flow inner
  labels still Title Case (**New Email**, **Verify Email**, **Verify OTP**, **Current Password**, **New Password**,
  **Repeat New Password**, **Submit**, **Delete Account**, **Account Deletion Details**): page keeps them. 8-character rule
  `change_password.dart:68`.
- **Rating prompt** (`lib/dashboard/dashboard_provider.dart:74-131`): asks only once the dashboard has been opened on 3
  different days, 2 s after you return to the dashboard from a project that was open at least 10 minutes; showing it
  puts it off 90 days; rating it ends it. help.md ("three different days ... after a while in a project ... about three
  months") and index.md ("once you've used Nowa on a few days") are right. Dialog labels `feedback_dialogs.dart:46`,
  `content_dialogs.dart:33-49`, `common_dialog_widgets.dart:84`.
- **Help menu** (`side_bar.dart:296-330`): **?** with tooltip **Help**, red badge for unread replies; entries **Docs**,
  **Talk to an expert**, **Support** ("N new" when replies wait), **Shortcuts**. **Shortcuts key**: the menu shows
  `commandControlKey('.')` (`lib/project/side_bar.dart:136`) and the binding is `AdaptiveActivator(period)` = Ctrl on
  Windows/Linux, ⌘ on macOS (`lib/setup_general_actions.dart:34`, `core/inputs.dart:22-25`): <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> +
  <kbd>.</kbd> is right. **Talk to an expert** opens the Hire an Expert dialog, **Docs** opens docs.nowa.dev
  (`lib/project/side_bar.dart:66-68`). Dashboard keeps the round **?** at bottom right (`nowa_ui/dashboard/dashboard.dart:44-50`);
  mobile editor **More** → **Support** (`lib/project/nowago/mobile_view.dart:52-60,356`).
- **Organizations** (`nowa_ui/dashboard/dashboard_side_bar.dart:229-346`, `nowa_ui/organizations/organization_settings.dart`,
  `core/organizations/organization_settings_mapper.dart`): picker between **Settings** and your name, only when you belong
  to an organization, entries **Personal** + organizations; switching reloads projects/workspaces, billing and usage
  (`lib/dashboard/dashboard_page.dart:116-128`, `projects_view_provider.dart:222`); AI runs and credit reads carry the
  picked organization in any project (`ai/agent/agent_runner.dart:344`, `ai/ai_manager.dart:74,115`). Settings page:
  **Seats** "N of M used", **Members**, roles **Owner**/**Admin**/**Member** (assignable: Admin, Member), invite form
  (**Email address**, role, **Invite**) for owners and admins only, replaced by "All N seats are taken." when full,
  **Invited** for pending, resend/cancel/remove icons, **Workspaces** ("Everyone at <org>"). Invite email link →
  `/organization/invite/accept` (`lib/router.dart:357-369`).
- **Projects**: delete dialog (`lib/dashboard/dashboard_page.dart:309-349`, `core/models/project.dart:197`,
  `local_project_service.dart:102` marks added/cloned projects `imported`), "Edited …" labels
  (`lib/dashboard/dashboard_mapper.dart:117-140`), Project not found screen (below).
- **Plans and usage**: info button tooltip "N in · N out" and **Details** popup (`nowa_ui/ai_chat/ai_panel_header.dart:72-82`,
  `ai/ui/session_details_popup.dart:38-75`), ring and labels above the field (`ai/ui/chat_panel/ai_chat_panel_mapper.dart:140-169`,
  `nowa_ui/ai_chat/ai_chat_credits.dart`), its **Upgrade**/**Buy credits** button only when out of credits (fits the section it's
  in) going to plans or buy-credits (`ai/ui/chat_panel/remaining_credits_view.dart:49-56`), checkout tab and plan refresh
  (`core/billing/checkout.dart`, `billing_providers.dart:145-152`), **Upgrade your plan** → Billing's plans flow
  (`dashboard_page.dart:234`).
- **Help page**: support panel labels (`nowa_ui/support/support_dialog.dart`, 2 tickets before "Show all"), snapshot
  rules (`core/tickets/ticket_service.dart:7-24,112-123`), ticket order (`ticket_mapper.dart:34-52`), banners (max 2,
  `notification_banner.dart:9,22`; dismiss synced to server, `announcement_service.dart:48-58`), release-notes popup with
  **Open in browser** / **Got it!** and in-place video (`announcement_widgets.dart:22-110`, `notification_action_handler.dart:6-34`).
- **Workspaces**: owner-only role menu (`lib/dashboard/side_bar/workspace_widgets.dart:418`, `member_settings.dart:293`),
  View Only right-click **Copy** / **Export as image...** (`designer/menus/widget_context_menu.dart:13-18`), read-only
  Library (`lib/project/panels/library_panel/library_host.dart:63-80`), workspace dialog labels.
- **Changelog-only facts**, all stated plainly there, so kept: account deletion cancels the subscription right away
  (change-log.md:94); a ticket waiting on your reply closes after 7 days without activity, replying opens it again
  (:82, :143); with an organization picked, Nowa AI uses its credits also in personal projects (:328, and the client
  code above agrees); the banner button **Read more** (:55; the label itself comes from the server).
- **Community forum**: removal stands (no DNS, no link in 3.18.0).
- **Constraints**: no version/"now"/"new feature" wording, no appended sections or duplicates (Organizations is the one
  planned ADD; plans-and-usage keeps one line pointing to it), anchors unchanged plus `{#organizations}`, headings
  unchanged. Gone labels for these pages (General Settings, Input Tokens, Output Tokens, Session Details, Google SignedIn)
  all gone. Bold labels on all six pages grepped in 3.18.0: only formatted strings unmatched (`Make ${role}`,
  `Clone to ${...}`, `Sort: ...`, `Use <folder>`).
- **Tools**: `python3 -I _rewrite/tools/site-checks.py` → problems: 0; `node scripts/check-videos.mjs` → 32 embeds valid;
  `python3 -I _rewrite/tools/audience-check.py docs/account/*.md` → Total: 0.

## Changes I made

### `account/projects.md` (1)

- `~` :114 put "Exception: " back: "Nowa says "Exception: Chosen folder is not a nowa project or a flutter project"".
  The Project not found screen doesn't go through `userMessage`/`showSnackbarError`: `_relocate` shows `e.toString()` in an
  `NCallout` (`lib/project/missing_project_folder.dart:76-84`, `nowa_ui/project/project_opening.dart:104-122`), and
  `relocateProject` throws `Exception('Chosen folder ...')` (`core/services/local_project_service.dart:113-117,157-158`).
  Register 3-14-0#70 was wrong for this screen. The line is now identical to `origin/main`.

### `account/help.md` (5)

- `−` :17 ", and **Support** says how many are new": the "N new" is visible in the menu; nothing to learn.
- `−` :23 "resolved ones last" (Your tickets row): list order, not something a user acts on. Reopen and 7-day close kept.
- `~` :42 snapshot sentences merged: "the snapshot leaves out assets and other large files, and if it's still too big,
  your message goes without it" (same facts, fewer words; `ticket_service.dart:7-24`).
- `~` :65-67 cut "and it stays hidden on your other devices too" (a dismissed banner staying dismissed is the expected
  behaviour) and the Windows/Linux parenthetical; Read more sentence shortened to "opens the release notes, video included,
  right inside Nowa. **Open in browser** opens them in What's new."
- `~` :15 alt text of `/img/whats_new/3.16.1-sidebar-help.png` shortened, still says the gear in the capture is the
  signed-out state and your avatar replaces it.

### `account/workspaces.md` (2)

- `~` Organizations section (:102-108) tightened: picker sentence merged; dropped the "4 of 5 used" example, the
  **Remove from the organization** tooltip, the link back to workspace invitations, and "The owner's role, and your own,
  can't be changed here."; "All N seats are taken." → "Once every seat is taken, you can't invite anyone else." (the form
  is replaced: `organization_settings.dart:113-121`); bullet label **Invite and manage people** → **Invite people**.
  163 words, was about 200.
- `~` :95 View Only Library bullet: "you can browse and open what's in it, but not add, rename, move or delete anything"
  (shorter; same facts, `library_host.dart:63-80`).

### `account/account-settings.md`, `account/index.md`, `account/plans-and-usage.md` (0)

All changed lines confirmed; no fixes.

## Word counts vs `origin/main`

| Page | origin/main | now | change |
|---|---|---|---|
| account-settings | 1120 | 1212 | +92 |
| help | 949 | 1100 | +151 (was +196) |
| index | 824 | 897 | +73 |
| plans-and-usage | 1712 | 1763 | +51 |
| projects | 1770 | 1771 | +1 |
| workspaces | 1037 | 1233 | +196 (was +228); the Organizations section, a planned ADD, is 163 of it |

The rest of help.md's growth is the Help menu (where **?** is, **Support**, **Talk to an expert**, **Docs**,
**Shortcuts**), the image, the ticket close/reopen facts and the release-notes sentence: each something a user needs.

## Couldn't confirm

- Whether Figma **Connect** works live (server side). The note "doesn't work right now ... the dialog closes with an error
  message" matches the 3.18.0 dialog when the start fails (`core/figma/figma_auth_dialog.dart:20-26`).
- **Read more** as the banner label: server data; taken from the changelog (:55), which states it plainly.
- Subscription cancellation on deletion, the 7-day ticket close and reopen-on-reply: server side; changelog states them
  clearly, kept as written.

## Open questions and notes for others

1. **Register 3-14-0#70 is not universal.** Only messages shown through `showSnackbarError`/`userMessage` lose
   "Exception: ". Errors put on screen with `e.toString()` keep it (the Project not found screen above). Groups that
   dropped the prefix from other quotes (`project-settings.md`, `code/packages.md`, `code/import.md`, `test/run.md`,
   `troubleshooting/index.md`, `integrations/firebase/auth.md`) should check each display path.
2. The Help menu image is a 3.16.1 signed-out capture (gear labelled **Settings**). Retake signed in, if the team wants it
   to match what most users see.
3. Screenshots to retake (from the writer log) still apply: `account-account-settings-1.png` (sentence case, Plan and
   Log out rows) and `account-index-1.png` (cards say "Edited …", one mode chip); their alt texts describe the old captures.
