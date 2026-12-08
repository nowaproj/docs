# Phase 16 capture log: C4 (signed-in web rows 35-42, 45, 46, 66; desktop row 51)

Captured signed in at https://app.nowa.dev, status bar **v3.18.0-95** (dashboard **v3.18.0**), on the Scale plan.
Headless Chromium (the pre-installed one, through the session proxy, analytics hosts blocked) at 1600x1000 and 2x,
session copied from the setup agent's `state.json` into localStorage (no values printed). Cropped, then scaled to at
most 1600 px wide. Highlights are the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow), one per image.

**My project:** a new cloud project **Docs demo - settings** in the **Personal** workspace (left in the account for the
user to keep or delete). Content: the coffee shop home screen from part 1 pasted in code mode ("Corner Coffee", "What
are you craving today?", Caramel Latte $4.50, Iced Matcha, an order button), a custom constant `weatherApiKey` =
`demo-key`, and Git history on two local branches: `main` ("Add the coffee menu") and `order-screen` ("Rename the order
button"), plus uncommitted edits left on `order-screen` (button text, Iced Matcha $5.20, a README line, one file staged).
Nothing was pushed and no GitHub repository was created: **Publish Branch** was never clicked. No other project was
opened (the dashboard grid and **Recents** were filtered with **Search** "Docs demo" for rank 37). C3's project
(**Docs demo - coffee shop**) shows on the dashboard capture next to mine; it was not opened. No account setting,
plan, member or billing change: **Account details** and **Git** settings were only opened to capture them. No Nowa AI
request.

**Privacy:** the account's name, email and profile picture (rank 36), the dashboard's avatar, name and email (rank 37),
the GitHub avatar and username (rank 42) and the editor sidebar's avatar (rank 46) are covered with solid grey bars and
circles drawn over the pixels (not blurred). The other crops leave the sidebar footer out. No project ID appears
(headless screenshots have no address bar; the **Bundle Identifier**, which carries part of the project ID, is not in
any crop). I looked at every image at full size before copying it into `static/`.

One slip, fixed: once I pasted the home screen code while `main.dart` was the open code tab; I discarded that change
from the **Git** panel straight away (my project, my uncommitted change).

## Rows

| Rank | Page | What I captured | File (size) | Where it is on the page |
|---|---|---|---|---|
| 35 | `publish/index.md` | Top-bar **Deploy** menu (the **Deploy** button highlighted) next to the code icon and **Run**: Web and Android Debug with **Deploy**, Android Release and iOS with **Set up** (no signing key or Apple credentials yet), Claim your Nowa Launch Benefits, Advanced build settings. On Scale no row shows **Premium** | `/img/docs/publish/publish-index-1.png` (556x668, 72 KB) | Same spot (line 48), alt text rewritten (Set up, not Premium; one highlight) |
| 36 | `account/account-settings.md` | **Account details** in the account settings window, list on the left highlighted (Account settings: Account details, Billing, Usage; Editor settings: Local setup, Git); First name, Last name, Email, profile picture covered; "Signed in with Google" (this account signs in with Google, so no **Change email**), Plan **Scale** + **View plans**, **Change password**, **Log out**, **Delete account**, Connected accounts (Figma, **Connect**) | `/img/docs/account/account-account-settings-1.png` (1600x1040, 112 KB) | Same spot (line 26), alt text rewritten |
| 37 | `account/index.md` | Whole dashboard with "Docs demo" in **Search** (grid and **Recents** both show only the two demo projects); sidebar highlighted; account row covered except the **Scale** badge and logout icon; **Design · Thinking** chip; no **Upgrade your plan** (Scale) | `/img/docs/account/account-index-1.png` (1600x1000, 168 KB) | Same spot (line 14), alt text rewritten |
| 38 | `integrations/constants.md` | Settings popup on **Constants**: General (Project Details, Deployment, Permissions, Git, Constants) and Integrations lists; **Custom Constants** with `weatherApiKey` / `demo-key` highlighted | `/img/docs/integrations/integrations-constants-1.png` (1600x702, 112 KB) | Same spot (line 37), alt text's list rewritten (no **Packages**) |
| 39 | `integrations/index.md` | The settings list alone: General (Project Details selected, Deployment, Permissions, Git, Constants), Integrations group highlighted | `/img/docs/integrations/integrations-index-1.png` (432x1140, 60 KB) | Same spot (line 69), alt text rewritten |
| 40 | `code/git.md` (branch menu) | Two shots side by side: the branch menu (Search branches, `main` with its merge and delete icons, current branch `order-screen` with the check mark, highlighted, **New branch**), then **Switch branch?** "Your local changes conflict with main." with **Cancel** / **Bring my changes** (I clicked **Cancel**). **No Local / Remote groups**: the project has no remote, and the app shows the groups only when remote-only branches exist; no ages show on local branches either | `/img/docs/code/code-git-2.png` (1600x413, 96 KB) | Same spot (line 103), alt text rewritten and says the project has no remote, so there are no Local and Remote groups |
| 41 | `code/git.md` (panel) | Git panel on `order-screen`, Git icon highlighted: **1 file not saved** row, Staged Changes (home_page.dart), Changes (README.md, home_page.dart), commit message, **Save & Commit Staged**. Taken at a 1600x640 viewport so the panel isn't a tall empty strip; the avatar and **Commit History** bar are below the crop | `/img/docs/code/code-git-1.png` (764x1060, 72 KB) | Same spot (line 38), alt text rewritten |
| 42 | `code/github.md` | Account settings, **Git Settings**: GitHub Integration row (avatar and username covered, "Personal · 19 repositories", **Manage**) and **Add account**, highlighted; Legacy Remote Credentials below | `/img/docs/code/code-github-1.png` (1600x532, 152 KB) | Same spot (line 23), alt text rewritten |
| 45 | `publish/ios.md` | **Deployment** > **iOS** of my project (opened from **Set up** on the iOS row), no credentials: Distribution Certificate, **Certificate Private Key (PEM)**, App Store Connect highlighted. Nothing typed, uploaded or saved | `/img/docs/publish/publish-ios-1.png` (1600x851, 120 KB) | Same spot (line 125), alt text names Certificate Private Key (PEM) |
| 46 | `account/help.md` | Help menu open at the bottom of the editor sidebar (Docs, Talk to an expert / Support, Shortcuts), **?** highlighted, bell and the avatar below (avatar covered with a plain grey circle) | new: `/img/docs/account/account-help-2.png` (488x668, 28 KB) | Replaces the release-notes image at line 15 (`/img/whats_new/3.16.1-sidebar-help.png` stays, the 3.16.1 release notes use it); alt text rewritten |
| 66 | `get-started/desktop-app.md` | Dashboard **Download Nowa** dialog: MacOS, Windows, Linux and "Download Nowa version: 3.18.0", highlighted together; the dimmed page outside the dialog's rounded corners filled with the overlay colour | `/img/docs/get-started/get-started-desktop-app-1.png` (912x390, 40 KB) | Same spot (line 31), alt text says 3.18.0 |
| 51 | `code/vs-code.md` | Linux desktop app (3.18.0+95, Xvfb 1600x1000) and VS Code 1.149.0 side by side: Nowa (864 px wide) in code mode on the local project `docs_demo_local`, `lib/pages/home_page.dart` (the coffee screen) open, **Open in VS Code** highlighted, status bar `v3.18.0-95`; VS Code (736 px wide), opened by that icon, with the project folder in Explorer and `home_page.dart` open | `/img/docs/code/code-vs-code-1.png` (1600x1000, 389 KB) | Same spot (line 25), alt text rewritten (home_page.dart, one highlight) |

## Rank 51: how the desktop shot was made

- **Desktop app:** started from the setup agent's unpacked 3.18.0 build with its own `HOME` in the scratch `desktop/home`,
  on `Xvfb :77` (`start-desktop.sh` hung in its window-search loop, so I stopped the script and ran the same command
  directly, then sized the window with `xdotool`). Signed in from the setup agent's saved session.
- **Flutter:** **Local setup** > **Set up automatically** started downloading Flutter 3.50.1 at about 1 MB/s (about
  25 minutes for 1.5 GB), so I stopped the app, deleted its partial download and took the documented other route: the
  same `flutter_linux_3.50.1-stable.tar.xz` fetched with curl (MD5 matches the hash Google Storage publishes),
  unpacked to `scratchpad/p16/capture-C4/sdk/flutter` (chowned to root, or git refuses the checkout), and typed into
  **Flutter SDK Path**. **Default Projects Path** points to `scratchpad/p16/capture-C4/local`. These **Local setup**
  values live in the scratch desktop install only, not in the account. Licence box ticked for the Flutter download
  only; no Android toolchain or emulator installed.
- **Local project:** **New project** > **Advanced** > **Local-only project**, named "Docs demo local", in
  `scratchpad/p16/capture-C4/local/docs_demo_local`; I wrote the coffee home screen into `lib/pages/home_page.dart`
  on disk and Nowa picked it up. Not committed.
- **VS Code:** the Linux tarball, unpacked to `scratchpad/p16/capture-C4/vscode/`. It runs here as root only with
  `--no-sandbox` and a user-data folder whose socket path is under 108 characters, so **VS code Path** points to a
  small wrapper (`vscode/wrap/code`) that adds those flags and uses a short link `/tmp/vsc4` to the scratch data folder
  (removed afterwards). Workbench settings turn off the welcome page, AI chat and workspace trust; I skipped VS Code's
  sign-in. **Open in VS Code** in Nowa then opened the folder at `home_page.dart`, as the page says.
- **Painted out (environment artifacts of running as root, not something readers see):** "[Superuser]" after the
  folder name in VS Code's title bar, and "Daemon stderr: 📎" in Nowa's status bar (the Flutter daemon's "you appear to
  be running flutter as root" warning). The Nowa sidebar avatar is covered with a plain grey circle.
- Stopped afterwards: VS Code, the desktop app, the Flutter daemon, `Xvfb :77` and my headless Chromium (CDP port 9641).
  The Flutter and VS Code archives were deleted; the unpacked SDK, VS Code and the local project stay in the scratch
  folder.

## Notes

- **Rank 40, Remote group:** in 3.18 the **Local** and **Remote** headings show only when remote-only branches exist
  (`git_details.dart`, `GitBranchesListPanel`); my project has no remote, so the menu lists `main` and `order-screen`
  with no headings and no ages. Getting the **Remote** group needs a pushed repository (the user's OK). The alt text
  says this project has no remote. Worth checking with a remote: `code/git.md` line 93 says every branch shows how long
  ago it was committed to (such as `2d`); with local branches only, none showed an age.
- **Rank 35:** on Scale the mobile rows show **Set up** (no signing key, no Apple credentials) rather than **Deploy**
  or **Premium**; the page's table already covers **Set up** and **Premium**.
- **Rank 36:** this account signs in with Google, so **Account details** shows "Signed in with Google" in place of
  **Change email**, as `account-settings.md` line 40 says. A capture with **Change email** needs an email-and-password
  account.
- **Rank 41:** the "N files not saved" tile shows only for a few seconds after a board edit before autosave writes the
  file, so the edit and the capture ran in one step.
- **Rank 46:** the old image is the 3.16.1 release-notes file; I left it in place for the release notes and added
  `account-help-2.png` for the docs page.
- A WIP commit (`5cc4829d`, not mine) already contains most of my page edits and images; what's uncommitted from me is
  rank 51 (`vs-code.md`, `code-vs-code-1.png`), the row status for 51 and this log.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
No `yarn build`, no commit, no `git stash`. No Nowa AI request, no push, no GitHub repository created.

**Counts: retaken 12 (ranks 35, 36, 37, 38, 39, 40, 41, 42, 45, 46, 51, 66), skipped 0.** Rank 40 is retaken without the
**Remote** group (no remote, by the rules for this run).
