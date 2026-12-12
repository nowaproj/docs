# Phase 16 capture check, part 2 (signed-in screenshots)

I checked the 19 rows marked **retaken** (C3) or (C4) in `screenshots-to-retake.md`: C3 ranks 1, 2, 4, 5, 11, 16, 43 and
C4 ranks 35, 36, 37, 38, 39, 40, 41, 42, 45, 46, 51, 66. All 19 are PNGs. I didn't take any of them. I opened each one at
full size with Read. Then I cropped the places where small text could hide (sidebar footers, status bars, covered fields,
the QR code, dim field values, title bars) and zoomed them with a contrast stretch, into
`/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/check2/`. I also found every place each
image is embedded and checked it against the text next to it and `/home/user/nowa-3180` (3.18.0).

Checks per image: (1) privacy: no account email or name, no avatar photo, no GitHub username or repository name, no
project of the user's except "Docs demo ..." ones, no project ID or URL, no readable QR code, no Supabase ref, key,
token or path with a username, and no text in the PNG metadata; (2) the alt text matches what's shown and highlighted;
(3) the 3.18.0 UI, with labels that match the page and the source; (4) the highlight marks what the step names; (5) at
most 1600 px wide.

## Summary

- **Privacy: nothing leaks, so no image needed a privacy fix.**
  - **Covers:** the covers are solid, drawn over the pixels, with nothing peeking out at the edges, even contrast-stretched. They hide the name, email and profile picture (rank 36), the dashboard avatar, name and email (rank 37), the GitHub avatar and username (rank 42) and the editor sidebar avatar (ranks 1, 46, 51).
  - **QR code:** the QR code in rank 4 is blurred past recovery. Inside it, neighbouring pixels differ by at most 6 grey levels, and the smallest features are about 30 px across, while a module is about 8 px.
  - **Names that show:** project names are only **Docs demo - coffee shop**, **Docs demo - settings** and `docs_demo_local`, and the package names `docs_demo___coffee_shop` and `docs_demo_local`. The Bundle Identifier is `com.cornercoffee.app`. "Personal · 19 repositories" (rank 42) names no account.
  - **Elsewhere:** there's no URL or address bar in any image. VS Code shows only the project folder name, and its accounts icon is signed out. None of the 19 PNGs has a text, iTXt, zTXt or EXIF chunk.
- **Width and format:** all 19 are real PNGs, 432 to 1600 px wide.
- **Labels against 3.18.0:** every label is in the source. Examples:
  - mode menu descriptions (`ai/lib/src/ui/chat_field/mode_menu.dart:17-29`);
  - **Scan the QR** and **Open In Browser** (`nowa_run/lib/src/ui/nowa_run_play_tools.dart:33,78`) and **Run target** / **Hot restart**;
  - **Undo This Request?** and its line (`ai/lib/src/checkpoints/checkpoint_warning.dart:45-53`), and the activity lines (`chat_response_mapper.dart:462,863,923`);
  - the Deploy menu rows, **Set up** and **Claim your Nowa Launch Benefits** (`nowa_ui/lib/src/deploy/deploy_menu.dart:65-109`). Set up shows from `missingConfiguration`, as rank 35's alt says (`lib/project/run/deploy_mapper.dart:66-75`);
  - "Signed in with Google" in place of **Change email**, and **Change password** / **Set password** (`nowa_ui/lib/src/settings/account_details.dart:45,241-248`);
  - **Search branches**, **New branch**, **Merge into current branch**, **Delete branch** and the **Switch branch?** dialog (`git_panel_header.dart:75-184`, `lib/project/panels/git_panel/git_details.dart:787-794`);
  - **Add account**, **Manage** and **Legacy Remote Credentials** (`github_accounts.dart:72,115`, `core/lib/src/settings/git_settings.dart:278,320`);
  - the Help menu (`nowa_ui/lib/src/side_bar/side_bar.dart:305-318`);
  - **Open in VS Code** (`lib/project/download_code_button.dart:54`);
  - Variables as a dock panel shown as an icon in the Details header (`board_workspace.dart:78-83`).
- **Checks:** `python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27
  files, passed. Both were run after my edits.
- **Result:** 19 checked. 0 privacy fixes. 4 other fixes: 3 alt texts and 1 page-text fix. 1 image removed from its page
  (rank 5), and its row went back to the team list.

## The two calls

### `guides/complete-app.md` step 1 (rank 5): removed

The guide follows one running example, Recipe Box. Step 1's prompt asks for sign-in with email and password, a recipe
list and a detail screen. The paragraph right above the image says "no one can sign in and the recipes are made up" and
points to a **Suggested next steps** entry. Step 2 goes on with "Turn the recipe card into a component".

The image highlights the coffee shop's HomePage, DrinkDetailsPage and OrderConfirmationPage: the app itself is what it
shows. It has no sign-in screen, no recipes and no **Suggested next steps**. Only the alt text said it was a different
app, and sighted readers never see that. The text around it doesn't read right, so the image comes off.

`get-started/first-app.md`, linked right below as "Details", already shows the same Design run (rank 2).

- Page: the image and its blank line are removed, so the page is back to its text from before C3.
- File: `static/img/docs/guides/guides-complete-app-1.png` is restored to the version from before C3 (`5cc4829d^`). It's the old 3.13 capture, unused, as it was while the row said **removed**. It shows only demo content and the generic placeholder avatar.
- Row 5 is back to **removed**, with the reason. A retake needs a Recipe Box Design run with the guide's own prompt, because the coffee shop run can't serve it.

### `code/git.md:93` (branch ages)

The page said the branch menu lists branches "the most recently committed to first, with how long ago (such as
`2d`)", under **Local** and **Remote**. In 3.18.0:

- **Ages:** they come from `GitManager.branchTimes`. `updateBranches(times: true)` only fills that in when the service
  is a supported `LocalGitService` (`git_nowa/lib/src/git_manager.dart:619-629`). That's local projects in the desktop
  app (`git_utils.dart:4-5`). Cloud projects use `NetworkGitService`, so they get no ages. Their branches fall back to
  alphabetical order (`_byRecency`, `git_details.dart:300-326`).
- **The current branch:** it never shows an age, because the check mark takes its place (`git_panel_header.dart:50-52`).
- **The headings:** **Local** and **Remote** only appear when there are remote-only branches (`:35-42`).

C4's capture (a cloud project, no remote) fits all of this: `main`, `order-screen`, no headings, no ages.

New text: "The menu opens below it, with a **Search branches** field and your branches. A check mark marks the current
branch. When the remote has branches you don't have locally yet, they're listed too, and the menu splits into
**Local** and **Remote**. In a local project, the most recently committed to come first, and every branch but the
current one shows how long ago (such as `2d`). In a cloud project, they're in alphabetical order, with no ages."

The rank 40 alt now says it's a cloud project with no remote, "so the menu has no Local and Remote groups and no
branch ages". Row 40 notes this too.

## Fixes

| Rank | File | Problem | Fix |
|---|---|---|---|
| 1 | `get-started/get-started-editor-tour-1.png` (`get-started/editor-tour.md:10`) | The avatar was described as "greyed out here", which reads as disabled, but it's covered with a plain disc. The Boards chip shows the board's name, **first** (`editor-tour.md:28`; part 1 fixed the same wording on ranks 3 and 15). | Alt: "the Boards chip at the left, the chip showing the board's name, first" and "the account avatar, covered here". |
| 36 | `account/account-account-settings-1.png` (`account/account-settings.md:26`) | The alt said "Signed in with Google where Change email would be for an account that signs in with Google". That's backwards: a Google account is what gets the line. | Alt: "Signed in with Google in place of Change email, because this account signs in with Google". |
| 40 | `code/code-git-2.png` (`code/git.md:103`) | Page text claimed ages for every branch (see above). The alt didn't say why no ages show. | Page text at `:93` rewritten. Alt: "This is a cloud project with no remote yet, so the menu has no Local and Remote groups and no branch ages." Row 40 updated. |
| 5 | `guides/guides-complete-app-1.png` (`guides/complete-app.md`) | Coffee shop result in the Recipe Box walkthrough (see above). | Removed from the page, the old file restored, row 5 back to **removed**. |

## Rows checked with no change needed

| Rank | File (size) | Embedded at | Notes |
|---|---|---|---|
| 2 | `get-started/get-started-first-app-2.png` (1560x978) | `get-started/first-app.md:80` | Mode menu from **Design · Thinking**, **Agent** highlighted, slider on Thinking. The guide's example is a habit tracker, but here the menu is what the image shows, and the alt says it's a coffee shop run. It illustrates step 5's item 2 (no **Suggested next steps** in this run). Kept. |
| 4 | `test/test-run-1.png` (1600x678) | `test/run.md:53` | Two highlights (left group, right group), as the row and the alt describe. QR blurred past recovery (see Summary). |
| 11 | `account/account-project-settings-1.png` (1600x963) | `account/project-settings.md:30` | Settings list highlighted, matches the **General** table and the **Integrations** line (Project Sync and Run don't show for a web cloud project, as the text below says). Dim values read "Docs demo - coffee shop", `docs_demo___coffee_shop`, `com.cornercoffee.app`. |
| 16 | `ai/ai-undo-2.png` (1600x593) | `ai/undo-and-history.md:25` | Two highlights (file list for step 3, Cancel/Continue for step 4), both named in the alt. |
| 43 | `ai/ai-undo-1.png` (690x1140) | `ai/undo-and-history.md:23` | Bookmark, dotted line, **Restore Checkpoint**, then the three activity lines, as the alt and steps 1-2 say. |
| 35 | `publish/publish-index-1.png` (556x668) | `publish/index.md:48` | **Deploy** highlighted. Rows and **Set up** reason match the source. |
| 37 | `account/account-index-1.png` (1600x1000) | `account/index.md:14` | Sidebar highlighted, every item in the table that shows on Scale; only the two Docs demo projects in **RECENTS** and the grid. Thumbnails show only coffee shop content. |
| 38 | `integrations/integrations-constants-1.png` (1600x702) | `integrations/constants.md:37` | **Custom Constants** with `weatherApiKey` / `demo-key` and the X highlighted; no **Packages** in the list. |
| 39 | `integrations/integrations-index-1.png` (432x1140) | `integrations/index.md:69` | Integrations group highlighted, same seven pages the text lists. |
| 41 | `code/code-git-1.png` (764x1060) | `code/git.md:38` | Git icon highlighted; **1 file not saved**, Staged Changes, Changes, **Save & Commit Staged**, matching "Commit your changes" step 2. |
| 42 | `code/code-github-1.png` (1600x532) | `code/github.md:23` | Account row and **Add account** highlighted; avatar and username covered; matches step 4 ("Personal · 3 repositories" style). |
| 45 | `publish/publish-ios-1.png` (1600x851) | `publish/ios.md:125` | **App Store Connect** highlighted (Key ID, Issuer ID, Private Key File, Browse, Save), as steps 1-4 above it say. Field label **Certificate Private Key (PEM)**. |
| 46 | `account/account-help-2.png` (488x668) | `account/help.md:15` | **?** highlighted; Docs, Talk to an expert, Support, Shortcuts; avatar covered. |
| 51 | `code/code-vs-code-1.png` (1600x1000) | `code/vs-code.md:25` | **Open in VS Code** highlighted next to the preview toggle; VS Code shows `docs_demo_local` and `home_page.dart` at the same code. No "[Superuser]" or daemon warning left, no path with a username. |
| 66 | `get-started/get-started-desktop-app-1.png` (912x390) | `get-started/desktop-app.md:31` | MacOS, Windows, Linux and "Download Nowa version: 3.18.0", highlighted together as the alt says. |

## Notes for the team

- **Rank 43:** the AI's reply text in the image reads "structurefirst." and "app'stheme first." with the spaces
  missing. That's how Nowa rendered the streamed reply (worth a look as a possible bug in joining streamed text). It's
  not the subject of the image, so I kept it. A clean retake needs another AI request.
- **Rank 11:** Project Name, App Name and Bundle Identifier are drawn in dark brown on the dark popup, so they're hard
  to read. C3 saw the same thing: it looks like the fields take the project's own theme text color. It's probably a Nowa bug.
- **Ranks 36, 37, 42:** the cover bars roughly follow the length of the text they hide. That isn't readable, but a
  retake could use fixed-width bars.
- **`docs/new/change-log.md:357`** (3.15.0) says the branches menu "shows how long ago each branch's last commit was,
  most recent first", without saying that's local projects only. It's a release note, so I left it.
- **Git history:** the coffee shop version of `guides-complete-app-1.png` stays in WIP commit `5cc4829d`. It shows
  nothing private, so the history needs no change.
- **Rank 2:** a later Design run that offers **Suggested next steps** with an **Agent** entry would match step 5's
  item 1 better (C3's note).

Nothing committed, no `yarn build`, no `git stash`.

**Images checked: 19 (all PNGs). Privacy fixes: 0. Other fixes: 4 (3 alt texts on ranks 1, 36 and 40, and 1 page-text
fix at `code/git.md:93`). Removed: 1 (rank 5, `guides/complete-app.md`, row back to removed).**
