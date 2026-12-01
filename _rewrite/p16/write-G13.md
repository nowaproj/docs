# Writer log G13: Account, plans, help, workspaces

Pages: `account/account-settings.md`, `account/help.md`, `account/index.md`, `account/plans-and-usage.md`,
`account/projects.md`, `account/workspaces.md`. Every fact checked in `/home/user/nowa-3180` (refs below are relative to
it). Wording follows shared decision 3: "your avatar at the bottom of the left side bar" opens the account menu with
**Project settings**, **Account settings** and **Log out**; **?** (tooltip **Help**) at the bottom of the left side bar
holds **Docs**, **Talk to an expert**, **Support** and **Shortcuts**. No prices or credit amounts named anywhere.

Note: the orchestrator's WIP commit `a68cfa6` already contains these edits, so the diffs and word counts below are
against the plan commit `2e15707`.

## Plan rows

| Row | Page | Done | How, page:line | 3.18.0 ref |
|---|---|---|---|---|
| 3-14-0#6 | account-settings | yes | updated :51, "a **New Password** of at least 8 characters" | `core/settings/account_editor_settings/account_details/change_password.dart:68` |
| 3-14-0#99 | account-settings | yes | updated the note :64: "no browser window opens, and the dialog closes with an error message" (was "stays open until you click **Cancel**"). Kept "doesn't work right now": live status not checkable (see open questions) | `core/figma/figma_auth_dialog.dart:20-25`, `figma_oauth_manager.dart:21-41` |
| 3-16#10 | account-settings, plans-and-usage | yes | account-settings :13 (avatar at the bottom of the left side bar → **Account settings**; same menu has **Project settings**, **Log out**), :72 (**Log out**); plans-and-usage :31 (→ **Account settings**), :43 ("account menu") | `nowa_ui/side_bar/side_bar.dart:400-500` |
| 3-16#47 | account-settings | yes | table :17-24 in sentence case (**Account settings** / **Account details** / **Editor settings** / **Local setup**), new **Organization** row :22, Account details row names the plan with **View plans** and **Log out**; :32-34 **First name**, **Last name**, **Upload new image**; :40-42 "Signed in with Google", **Change email**; :50 **Change password** / **Set password**; :62 **Connected accounts**; :73 new **Log out** bullet; :92 **Delete account**. Flow inner labels (**New Email**, **OTP Code**, **Current Password**, **Delete Account**, **Account Deletion Details**) checked: still Title Case, kept | `nowa_ui/settings/account_details.dart:37-62,115-119,222-248,310`; `nowa_ui/settings/account_settings.dart:41-42,121-128`; `core/settings/account_editor_settings/account_settings_mapper.dart:36-45`; flows `account_details/change_email.dart`, `change_password.dart`, `delete_account.dart` |
| 3-17#37 | account-settings | yes | added one sentence :89: a subscription is cancelled right away, so you won't be charged again (server side, from changelog :94) | changelog 3.17.3 only |
| 3-14-1-to-3-15-0#31 | help | yes | updated :42: the local snapshot is a zip of the code without assets and other large files; if still too big the message goes without it | `core/tickets/ticket_service.dart:8-24,112-123` |
| 3-16#9 | help | yes | :8 intro; "Open the support panel" :10-17 rewritten (project: **?** (tooltip **Help**) → **Support**; dashboard keeps the round **?**; badge and "N new"); :36 step 1 `**?** → **Support**`; :48 "Open the support panel"; :52 **Talk to an expert**; :56 **Docs** in the **Help** menu; :58 **Shortcuts** (Ctrl/Cmd + .); :63 bell at the bottom of the left side bar. Added the release-notes image `/img/whats_new/3.16.1-sidebar-help.png` at :15 (alt text says the avatar replaces the gear when signed in) | `nowa_ui/side_bar/side_bar.dart:157-190,296-330,350-375`; `nowa_ui/dashboard/dashboard.dart:44-50`; `lib/project/side_bar.dart:66-68,136-137`; mobile **More** → **Support** `lib/project/nowago/mobile_view.dart:52-60,356` |
| 3-17#13 | help | yes | **Your tickets** row :23: resolved tickets last; answering a resolved one opens it again; one waiting for your answer closes after 7 days without activity (server, changelog :82, :143). 30 s polling left out | `core/tickets/ticket_mapper.dart:35-50`, `ticket_provider.dart:208` |
| 3-17#40 | help | yes | :65 a closed banner stays hidden on your other devices; added :67 **Read more** on the banner or the bell entry opens the release notes in Nowa, video in place (Windows/Linux apps play it in the browser), **Open in browser** opens the What's new page | `core/announcements/widgets/announcement_widgets.dart:30-110`, `notification_action_handler.dart:8-14`, `announcement_service.dart:48-58`; label **Read more** is the server's `actionLabel` (What's new 3.18) |
| 3-14-1-to-3-15-0#72 | workspaces, plans-and-usage, (account-settings, index, projects) | yes | added `## Organizations {#organizations}` at the end of workspaces.md :102-108 (picker above your name; **Personal**; while picked: org workspaces open to everyone, **Billing**, **Usage** and AI credits are the org's, even in personal projects; **Settings** → **Organization**: **Seats** "N of M used", **Members**, roles **Owner**/**Admin**/**Member**, **Workspaces**; owners and admins invite with **Email address** + **Admin**/**Member** + **Invite**, **Invited** until accepted via the email link, resend/cancel/**Remove from the organization**, "All N seats are taken.", owner's role and your own can't change). One paragraph in plans-and-usage :45. Also a row in account-settings :22, index :29, and the projects tip :85 | `nowa_ui/dashboard/dashboard_side_bar.dart:234-346`; `nowa_ui/organizations/organization_settings.dart`; `core/organizations/organization_settings_mapper.dart:15-54`; `lib/dashboard/dashboard_page.dart:116-128,244-252`; `lib/router.dart:357-369` (invite link → same **Invitation accepted!** page); `core/billing/billing_providers.dart:41,71-72`; `ai/services/credits_service.dart:59-66` |
| 3-16#19 | plans-and-usage | yes | :68 ring "just above the message field"; :70 one info button in the panel header (tooltip "N in · N out") opening **Details** (**Session ID**, tokens, **Credits Used** for this chat, **Global Usage**); removed **Input Tokens**/**Output Tokens**/**Session Details** and the now redundant closing sentence; :93 the strip above the message field gets **Upgrade**/**Buy credits** | `nowa_ui/ai_chat/ai_panel_header.dart:70-80`, `nowa_ui/ai_chat/ai_chat_credits.dart:8-112`, `ai/ui/session_details_popup.dart:38-75`, `ai/ui/chat_panel/ai_chat_panel_mapper.dart:140-169`, `ai_chat_panel.dart:226-238` |
| 3-17#10 | plans-and-usage | yes | :51 payment page opens in a new browser tab; "Back in Nowa, your new plan shows up on its own"; :79 **Checkout** opens a new browser tab. Pop-up-blocked fallback left out (rare) | `core/billing/checkout.dart:8-45`, `billing_providers.dart:145-152` |
| 3-14-0#70 | projects | yes | :114 dropped "Exception: " from "Chosen folder is not a nowa project or a flutter project" | `core/utils.dart:110-126`, `core/services/local_project_service.dart:116` |
| 3-14-0#81 | projects | yes | warning :107 rewritten: Nowa-created local project → folder named, **Delete Project and Files**; imported/cloned or inside a Git repo → **Remove "name" from Nowa?**, "The files stay on disk."; cloud → **Delete Project** (:104 unchanged) | `lib/dashboard/dashboard_page.dart:309-349`, `core/models/project.dart:194-197`, `core/services/local_project_service.dart:84-102`, `lib/dashboard/create_new_project/start_project_provider.dart:25-32,78-95` |
| 3-16#45 | projects | yes | :78 cards show cover (or first letter), name and "Edited 5m ago" / "Edited Jan 11"; the internal-name line is gone. Shimmer left out | `lib/dashboard/dashboard_mapper.dart:81-140`, `nowa_ui/dashboard/projects_grid.dart:62-130` |
| 3-18#19 | projects | no (optional) | not added: the server message "Give the project a name with at least one letter or number." only shows for names like `___` that pass the client rules; MINOR | server side |
| 3-14-0#7 | workspaces | yes | :73 "If you're an owner, click a member's role badge" | `core/settings/member_settings.dart:293` (`canEdit`), `lib/dashboard/side_bar/workspace_widgets.dart:409` (`canEdit: isOwner`) |
| 3-14-0#8 | workspaces | yes | :94 right-click a widget to **Copy** it or **Export as image...**; new bullet :95 the **Library** is read-only (browse and open, no add/insert/rename/move/delete/upload) | `designer/menus/widget_context_menu.dart:13-18`, `designer_board_controller.dart:434-460`, `lib/project/panels/library_panel/library_host.dart:65-80` |

Gone labels for these pages (`gone-labels.tsv`): L10 (account-settings :13, plans-and-usage :31), L13 (account-settings
:39), L17 (plans-and-usage :68) all resolved. `index.md` had no plan rows; its changes are under "found while reading".

## Found while reading

- `help.md#share-feedback` :78 and `index.md` :46: the rating prompt no longer comes "from your second visit ... a
  couple of minutes after it loads". In 3.18 it asks from the third day you use Nowa, as you come back to the dashboard
  after at least 10 minutes in a project; **Cancel** puts it off 90 days ("about three months"). Rewritten.
  (`lib/dashboard/dashboard_provider.dart:74-131`; register 3-14-1-to-3-15-0#32 marked it NONE, but the page was wrong.)
- `help.md` "Join the community": removed the community forum bullet. `community.nowa.dev` doesn't resolve (DNS) from
  this session while `nowa.dev` does, and Nowa itself stopped linking it (register F4). See "For other groups".
- `help.md` :30: alt text of `account-help-1.png` no longer says the panel was opened "with the round ? button inside a
  project" (the editor has no round button now). The panel itself is unchanged (`nowa_ui/support/support_dialog.dart`).
- `help.md` keywords: added "Help menu", "release notes".
- `account-settings.md` :24 Git row: "a plan that includes Git" → "GitHub" (the page is gated by the `github` entitlement,
  "Your plan does not support git integration": `core/settings/git_settings.dart:565-569`; matches 3-17#2).
- `account-settings.md` :34: the photo's hover label **Upload new image**; keyword "account menu".
- `index.md` :23: **Upgrade your plan** "Opens the list of plans in **Billing**" (the flow's title is now **Adjust plan**
  in sentence case while the Billing button still reads **Adjust Plan**: `nowa_ui/settings/account_settings.dart:96`,
  `core/billing/widgets/current_plan_view.dart:53`).
- `index.md` :29: new row for the organization picker (dashboard sidebar, between **Settings** and your name:
  `dashboard_side_bar.dart:225-238`).
- `index.md` :38: one sentence: inside a project, help, notifications and your account sit at the bottom of the left side
  bar; the avatar opens **Project settings**, **Account settings**, **Log out**.
- `projects.md` :85 tip: also check the organization picker.
- `plans-and-usage.md` :49: **View plans** in **Account details** added to the shortcuts to the plans page.

Checked and still true (no change): dashboard sidebar items and order, **Search...**, sort menu, **Load More**, project
menu entries, **Clone Project** / **Clone to Cloud** / **Clone to Local** / **Project Sync**, Project not found screen,
name validation messages, New project dialog labels, workspace dialogs and invitation flow, support panel options and
ticket statuses, Hire an Expert dialog, Invite a friend dialog, Billing/Usage page labels, buy-credits page, out-of-credits
banner, Time to level up, Payment Successful!/Payment Failed/Close Tab, survey "Question 1 of 4", update dialog.

## Screenshots to retake

| Page | Image | What's different in 3.18.0 |
|---|---|---|
| `account/account-settings.md` :26 | `/img/docs/account/account-account-settings-1.png` | Groups and pages in sentence case (**Account settings**, **Account details**, **Editor settings**, **Local setup**); Account details now has a **Plan** row (plan badge + **View plans**) and a **Log out** row; buttons read **Change email**, **Change password**, **Delete account**; heading **Connected accounts**. Kept (layout and navigation still match); alt text describes the old capture and needs updating with the retake. |
| `account/index.md` :14 | `/img/docs/account/account-index-1.png` | Project cards show "Edited …" under the title instead of the internal name (`docs_capture_notes`); the prompt box has one mode chip (**Design · Thinking**) instead of separate **Design** and **Thinking** chips (alt text mentions "the Design and Thinking chips"); version reads v3.13.0. |

## For other groups

- **G14** `reference/glossary.md:60` "Support panel": the round **?** button exists only on the dashboard now. Suggested
  text: "The panel that **Support** in the **Help** menu opens (**?** at the bottom of the left side bar; on the dashboard,
  the round **?** button at the bottom right), with **Your tickets**, **Report an issue**, **Chat with support** and more."
- **G01** `index.md:117` links `https://community.nowa.dev/`: the host doesn't resolve from this session (checked with
  `getent hosts` and `curl`; `nowa.dev` resolves). I removed the same link from `account/help.md`; suggest removing it
  there too (and `index.md:113`, per register F4).
- **G02** `ai/connectors.md` (:59-63) and **G15** `troubleshooting/known-issues.md#figma-connect` (:130): in 3.18.0 a
  failed Figma start no longer waits up to 2 minutes or needs **Cancel**: the dialog shows the error and closes
  (`core/figma/figma_auth_dialog.dart:20-25`). I wrote: "Connecting Figma doesn't work right now: no browser window
  opens, and the dialog closes with an error message."
- **G10** `code/local-projects.md#remove-from-list-or-delete`: `account/projects.md:107` now says a Nowa-created local
  project's **Delete** names the folder with **Delete Project and Files**, and an imported or cloned one (or one inside a
  Git repository) gets **Remove "name" from Nowa?** / "The files stay on disk." Please keep the two pages consistent.
- **For G11**: nothing.

## Open questions

1. Figma connect (3-14-0#99): whether linking works live depends on the server; not testable here. The note keeps
   "doesn't work right now" with the 3.18 dialog behavior. If it works, delete the note on this page and in G02/G15.
2. Server-side facts taken from the changelog only: subscription cancelled on account deletion (3.17.3), ticket closing
   after 7 days and reopening on reply (3.17.0/3.17.3), organization AI credits used in personal projects (3.15.0), and
   the banner label **Read more** (What's new 3.18).
3. Community forum: removed on the strength of the DNS failure; confirm with the team that the forum is gone.
4. The Help menu image is a 3.16.1 capture showing the signed-out gear instead of the avatar; the alt text says so. Retake
   it signed in if the team prefers.
