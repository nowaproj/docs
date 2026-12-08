# Phase 16 capture, part 2: setup

What the capture agents can use for the rows in `screenshots-to-retake.md` that aren't **retaken** yet, and which of
them can be done here. No secret values and no email address in this file. The account's name, email and avatar show
at the bottom left of the dashboard and the editor sidebar, and on **Account details**: cover them in every image.

## Signed-in session

- **Signed in: yes.** https://app.nowa.dev, the dashboard shows **v3.18.0** next to the bell (the web build's
  `version.json` is 3.18.0, build 95). Check the editor's status bar in your own project before you capture.
- **Session folder:** `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/auth/` (mode
  700, files 600). Never copy it into the repo.
  - `state.json`: Playwright `storageState`. The app keeps its session in localStorage (`flutter.token`, valid until
    2026-12-15, and `flutter.refresh_token`); it keeps nothing in IndexedDB.
  - `open-signed-in.cjs`: launches Chromium (SwiftShader GL, the session proxy, analytics hosts blocked, consent
    cookie set) at 1600x1000 with that session and returns `{ browser, context, page }`. If the app still lands on
    `/signin`, it signs in again with `NOWA_EMAIL` / `NOWA_DESIGNER_PASSWORD` (read in the script, never printed) and
    saves the fresh session back to `state.json`. Tested both ways: from `state.json`, and with no state file (fresh
    sign-in); both ended on the dashboard.

  ```js
  const { open } = require('/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/auth/open-signed-in.cjs');
  const { browser, page } = await open({ scale: 2 });          // dashboard; pass { url } for another page
  ```

  Self-test: `node open-signed-in.cjs [url] [preview.png]` prints the path and `signed in: yes/no` (the optional
  preview is 240 px wide, too small to read a name).

## Plan

**Scale** (a paid plan, currently a trial billed through Stripe). From the plan's grants and the app's own screens:

| Feature | Available? |
|---|---|
| Thinking levels | Yes. The mode menu's slider has **Instant**, **Thinking**, **Deep Thinking**, no lock. |
| Git and GitHub | Yes (GitHub integration granted; **Git settings** shows the GitHub account, not "Your plan does not support git integration"). |
| Deploy: web | Yes, unlimited. Custom domain granted (don't connect one). |
| Android and iOS builds | Yes, unlimited cloud builds. The **Deploy** menu shouldn't show **Premium** on these rows. |
| Code download, premium templates, extra credits | Yes (don't buy credits). |
| Nowa AI | 0 % of the plan's allowance used at setup. The 3-request cap still applies. |

## Projects and workspaces

Two workspaces: **Personal** (5 projects) and a second, team workspace (8 projects). All 13 are the owner's: don't open
them. Make your own demo project in **Personal**. The dashboard's **Recents** list and project grid show the owner's
project names and thumbnails, so crop them or filter the grid with **Search** where a row shows the dashboard.

During setup one click landed on a **Recents** entry and opened one of the owner's projects for a few seconds. Nothing
in it was clicked or changed; I went straight back to the dashboard. I also switched the dashboard to the second
workspace to count its projects and switched back to **Personal**.

## Connected services

Checked read-only, on the settings pages and with the same status requests the app makes. Nothing was connected,
disconnected or changed.

| Service | State | What it means for the rows |
|---|---|---|
| GitHub | Connected in **Account settings** > **Git**: one account, "Personal · 19 repositories", **Manage**, **Add account**. | Rows that only show the GitHub account row work. Pushing the demo project would create a repository in the owner's GitHub: ask first. |
| Supabase | The account has a Supabase link: 1 organization, 3 Supabase projects. Whether a Nowa project is connected to one wasn't checked (it means opening the owner's projects). | Connecting your demo project to one of those Supabase projects is possible, but they're the owner's backends. Get the user's OK first, change nothing in them (no migrations, tables, users or **Deploy Configuration**), and cover project refs and keys. |
| Figma | Not connected (**Account details** > **Connected accounts** shows **Figma** with **Connect**). | Rows that need Figma can't be done. |
| Firebase | Nothing linked. Firebase connects per project through Google sign-in, and there's no Google account to use. | Rows that need Firebase can't be done. |
| Stripe | Nothing linked (keys go in each project's settings; there are no keys to use). | Stripe pages show, but nothing that needs keys. |

## Desktop app

**Runs: yes.**

- **Display:** `Xvfb` was already installed. I added `libegl1`, `libegl-mesa0` and `libgles2` with apt (the app links
  `libEGL.so.1`), plus `xdotool` and `x11-utils` to drive and inspect the window.
- **Download:** the dashboard's **Download Desktop App** dialog reads "Download Nowa version: 3.18.0". Its Linux file,
  `Nowa-v3.18.0-linux-x64.tar.gz` (57 MB, SHA-256 matches the hash the server publishes), is unpacked in
  `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/desktop/app/nowa/` (build 3.18.0+95).
- **Start:** `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/desktop/start-desktop.sh`
  starts `Xvfb :77` (1600x1000) if needed, then the app with its own `HOME` in `desktop/home` (mode 700), and sizes the
  window to 1600x1000 at 0,0. It renders with software GL (Impeller). Screenshot with
  `DISPLAY=:77 import -window root out.png`; click with `DISPLAY=:77 xdotool mousemove X Y click 1`.
- **Signed in:** it reached the sign-in screen, I signed in with `xdotool` (typing from the environment variables), and
  the dashboard shows **v3.18.0**. The session survives a restart.
- **Not set up:** no Flutter SDK, no VS Code, no Android SDK or emulator. Local projects need the Flutter SDK
  (**Local setup** > **Set up automatically** downloads about 2 GB, about 10 GB in all; the download host is
  reachable). VS Code's Linux download is reachable too. Neither is installed.

## Rows not yet retaken

Categories: **Web app** (doable with this account in the web app), **Desktop app**, **Service missing** (needs a
service the account lacks), **Phone/emulator**, **Not needed**. *User's OK* marks a row that would touch something of
the owner's (their Supabase backends, their GitHub, their projects): ask before doing it.

| Rank | Page | Category | Notes |
|---|---|---|---|
| 1 | `get-started/editor-tour.md` | Web app | Your demo project: **Run** and **Deploy**, the full sidebar with **Git**, the avatar (cover it). |
| 2 | `get-started/first-app.md` | Web app | One Design request (AI request 1). Use a Recipe Box prompt so rank 5 shares it. |
| 4 | `test/run.md` | Web app | **Run** > **Embedded preview** in your demo project. |
| 5 | `guides/complete-app.md` | Web app | Same Design request as rank 2 (Recipe Box). |
| 10 | `integrations/supabase/connect.md` | Web app, *user's OK* | Needs your demo project connected to one of the owner's 3 Supabase projects. Open the **More** menu only to look; cover refs. |
| 11 | `account/project-settings.md` | Web app | Settings popup of your demo project on **Project Details**. |
| 16 | `ai/undo-and-history.md` | Web app | One Agent request (AI request 2), then the undo dialog and **Cancel**. |
| 17 | `test/devices.md` | Phone/emulator | Device controls need a running device or emulator. The **Run target** menu itself (groups, **Local cache**, **Run settings**) shows in the desktop app without one. |
| 19 | `integrations/supabase/auth.md` | Web app, *user's OK* | Needs Supabase connected and a test user to test as; adding one changes the owner's backend. |
| 20 | `integrations/firebase/firestore.md` | Service missing | Firebase. |
| 35 | `publish/index.md` | Web app | **Deploy** menu in your demo project. On Scale the rows show deploy buttons, not **Premium**: the alt text must change. |
| 36 | `account/account-settings.md` | Web app | **Account details**: cover the name, email and avatar. |
| 37 | `account/index.md` | Web app | Dashboard: cover the account row; the owner's project names show in **Recents** and the grid. |
| 38 | `integrations/constants.md` | Web app | Full settings list of your demo project. |
| 39 | `integrations/index.md` | Web app | Same as rank 38. |
| 40 | `code/git.md` (branch menu) | Web app | Local branches in your demo project. The **Remote** group needs a remote: pushing creates a repository in the owner's GitHub (*user's OK*). |
| 41 | `code/git.md` (panel) | Web app | Git panel of your demo project with unsaved files. |
| 42 | `code/github.md` | Web app | **Account settings** > **Git**: the GitHub account row with **Manage**, and **Add account**. Cover the GitHub username and avatar. |
| 43 | `ai/undo-and-history.md` | Web app | Checkpoint line from the same Agent request as rank 16. |
| 44 | `ai/connectors.md` (approval card) | Web app, *user's OK* | Needs Supabase connected and an Agent request that asks for a Supabase tool. Capture the card, then **Deny**. Do it as the rank 16/43 request to stay within 3 AI requests. |
| 45 | `publish/ios.md` | Web app | **Deployment** > iOS of your demo project, no Apple credentials; upload nothing. |
| 46 | `account/help.md` | Web app | Help menu in the sidebar; cover the avatar. |
| 51 | `code/vs-code.md` | Desktop app | Needs a local project (install the Flutter SDK through **Local setup**) and VS Code (download it to the scratch folder). |
| 53 | `ai/connectors.md` (Figma menu) | Service missing | Figma isn't connected (and linking was failing). |
| 54 | `code/packages.md#flutter-update` (optional) | Web app, *user's OK* | Needs a project made before 3.18; only the owner's projects are that old. Opening one (look only, then **Later**) needs their OK. |
| 57 | `integrations/firebase/connect.md:46` | Service missing | Firebase (Google sign-in). |
| 58 | `integrations/firebase/connect.md:85` | Service missing | Firebase connected. |
| 60 | `integrations/stripe.md:130` | Web app, *user's OK* | Needs Supabase connected and a products table in that Supabase project; don't click **Deploy Configuration** (it creates tables and functions there). |
| 66 | `get-started/desktop-app.md` | Web app | Dashboard's **Download Desktop App** dialog ("Download Nowa version: 3.18.0"); crop to the dialog. |
| 67 | `ai/chat.md` | Not needed | Replaced; image unused. |

## Counts

30 rows not yet retaken:

| Category | Rows | Ranks |
|---|---|---|
| Web app | 23 (18 without asking; 5 need the user's OK) | 1, 2, 4, 5, 11, 16, 35, 36, 37, 38, 39, 40, 41, 42, 43, 45, 46, 66; with OK: 10, 19, 44, 54, 60 (and rank 40's **Remote** group) |
| Desktop app | 1 | 51 |
| Service missing | 4 | 20, 53, 57, 58 |
| Phone/emulator | 1 | 17 |
| Not needed | 1 | 67 |

Nowa AI: ranks 2 and 5 share one Design request; ranks 16, 43 and (with OK) 44 can share one Agent request. That's
2 of the 3 allowed.
