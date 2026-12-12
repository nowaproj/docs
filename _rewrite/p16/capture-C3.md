# Phase 16 capture log, part 2: C3 (ranks 1, 2, 4, 5, 11, 16, 43)

Captured signed in at https://app.nowa.dev with the setup agent's session (`open-signed-in.cjs`), status bar
**v3.18.0-95**. Headless Chromium 1600x1000 at 2x, scaled to at most 1600 px wide (the narrow chat crop stays at 2x).
Highlights drawn as the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow); the tour overview uses numbered
orange badges 1 to 7 instead, like the old image's callouts.

## Demo project

**Docs demo - coffee shop**, a new cloud project in the **Personal** workspace (made with **New project** on the
dashboard). No other project was opened, changed or deleted; no account settings, plans, members or billing touched.
The project stays in the account for the user to keep or delete.

In it: the Design run below built **Corner Coffee** (HomePage "What are you craving today?" with Caramel Latte and
Iced Matcha, DrinkDetailsPage with Small / Medium / Large and **Order now**, OrderConfirmationPage "Your coffee is in"),
a warm cream and caramel theme, and the `DrinkPhoto` and `HomeGreeting` widgets. I also set its **Bundle Identifier**
to `com.cornercoffee.app`: the generated one ended in six characters of the project ID.

## Nowa AI requests

| Time (UTC) | Mode | Text | For |
|---|---|---|---|
| 2026-12-08 16:19 | Design · Thinking | "A coffee shop app called Corner Coffee. The home screen asks "What are you craving today?" and lists drinks such as Caramel Latte and Iced Matcha with prices. Tapping a drink opens its details with an Order now button." | ranks 2, 5 |
| 2026-12-08 16:21 | (same run) | **Send Answers** on the **Questions** card the first reply ended with (5 questions: straight to a confirmation, just size, drinks only, no account, warm and cosy) | the Design run itself; its checkpoint serves ranks 16 and 43 |

The Design prompt's reply only asked five questions and ended its turn, and **Send Answers** goes out as a new message
(`tool_inline_views.dart` calls `session.sendMessage()`), so it counts as a second request. To stay at 2, I sent
**no Agent request**: the Design run's own checkpoint (on the answers message) gave ranks 16 and 43 what they need.
The run took about 8 minutes, ended with **Created Widgets** and no **Suggested next steps** (it didn't call
`suggest_next_steps`), and changed nothing outside the project.

## Rows

| Rank | Page | What I captured | File (size) | Where it is on the page |
|---|---|---|---|---|
| 1 | `get-started/editor-tour.md` | Whole editor after the Design run, numbered 1 to 7: top bar (Run, Deploy), sidebar (Assistant, Library, Themes, Search, Git with its 9+ badge, Data; Fullscreen, ?, bell, avatar), side panel (Assistant conversation), board with the three screens, Outline chip and Details panel (Variables button in its header), board toolbar, status bar (v3.18.0-95, `main*`). The avatar is covered with a grey disc | `/img/docs/get-started/get-started-editor-tour-1.png` (1600x1000, 647 KB) | Re-added under the intro, above "The layout at a glance" |
| 2 | `get-started/first-app.md` | Editor after the Design run (sidebar strip and status bar cropped): three screens on the board, chat summary and **Created Widgets**, the mode menu open from **Design · Thinking** with **Agent** highlighted, slider on Thinking. The run offered no **Suggested next steps**, so this shows step 5's other route (mode chip > **Agent**) | `/img/docs/get-started/get-started-first-app-2.png` (1560x978, 631 KB) | Re-added in step 5, after the list, before "You should see" |
| 4 | `test/run.md` | Top of the editor with the embedded preview running Corner Coffee: back/forward and **Phone** ▾ highlighted, **Hot restart**, **Stop**, **Open on mobile**, **Run target** highlighted, the **Scan the QR** drop-down open with the QR code blurred (it encodes the run's address) and **Open In Browser** | `/img/docs/test/test-run-1.png` (1600x678, 360 KB) | Re-added after the table in "Use the run toolbar" |
| 5 | `guides/complete-app.md` | Same moment as rank 2 without the menu: the three designed screens highlighted, the chat's summary (with its "Honest state: this is a design preview with demo data" note) and **Created Widgets**. It's the coffee shop run, not Recipe Box: the alt text says so | `/img/docs/guides/guides-complete-app-1.png` (1560x978, 610 KB) | Re-added in step 1, after the Design-mode paragraph, before "Details:" |
| 11 | `account/project-settings.md` | **Settings** popup (opened with Ctrl + ,) on **Project Details**, list highlighted: **General** (Project Details, Deployment, Permissions, Git, Constants) and **Integrations** (Google Maps … Firebase); fields, App Icon tiles, Shared Preferences | `/img/docs/account/account-project-settings-1.png` (1600x963, 190 KB) | Replaces the `CAPTURE` placeholder |
| 16 | `ai/undo-and-history.md` | **Restore Checkpoint** on the Design run: the **Undo This Request?** dialog with its explanation line, the file list (README.md, lib/components/…) and **Cancel** / **Continue** highlighted. Then **Cancel**: nothing was restored | `/img/docs/ai/ai-undo-2.png` (1600x593, 173 KB) | Re-added after the step 4 image |
| 43 | `ai/undo-and-history.md` | Chat panel: the answers message, the checkpoint line highlighted (bookmark, dotted line, **Restore Checkpoint** on hover), then the activity lines (Thought it through, Explored your project and made 2 changes, Updated your app's code) | `/img/docs/ai/ai-undo-1.png` (690x1140, 160 KB) | Same spot, alt text rewritten (no Agent chips, no Thinking process) |

All 7 rows are marked **retaken** (C3) in `screenshots-to-retake.md`, with a note on ranks 2, 5, 16 and 43.

## Privacy

Every image was checked before embedding: no name, email or avatar (the avatar is covered in rank 1 and cropped out
of the others), no URL in frame, the QR code blurred, and the Bundle Identifier changed so no part of the project ID
shows. The status bar shows only the package name `docs_demo___coffee_…`.

## Worth knowing

- Rank 2's row asked for **Suggested next steps** with an **Agent** entry. This Design run didn't offer any; a later run
  that does could replace the image (it would take another AI request).
- Rank 5 shows the coffee shop demo in the Recipe Box guide. If that reads wrong, a Recipe Box Design run would fix it
  (another AI request).
- In **Project Details**, Project Name, App Name and Bundle Identifier are drawn in dark brown on the dark popup, hard to
  read: they seem to take the project's own theme text color (the Design run set a cream and brown theme). Probably
  a Nowa bug; the image shows it as it is.
- The embedded preview kept running after I left it; **Stop** didn't seem to take. It's the demo project's run only.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
No `yarn build`, no commit, no `git stash`.

**Counts: retaken 7, skipped 0. AI requests: 2 (one Design prompt plus its Questions answers), no Agent request.**
