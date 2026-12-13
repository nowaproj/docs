# Phase 16 capture log, part 2: C5 (ranks 5, 10, 19, 43, 44, 54, 60, plus two 3.18.1 retakes)

Captured signed in at https://app.nowa.dev. **The web app is 3.18.1 now** (dashboard **v3.18.1**, status bar
**v3.18.1-96**), not 3.18.0. I reported it before capturing and the orchestrator said to go ahead. I checked the source
first: 3.18.0 to 3.18.1 changes nothing in the screens these rows show (the Supabase tab, the Stripe settings, the update
card, the checkpoint line). The chat did gain **Connect your AI agent** in an empty chat, and opening a project now
starts a new chat (I saw both). The version is cropped out of every image below.

Headless Chromium at 1600x1000 and 2x, through the setup agent's sign-in helper. Images are scaled to at most 1600 px
wide; narrow crops stay at 2x. Highlights use the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow). Every PNG is
written with `-strip` and has no text, date or EXIF chunks. I looked at every image at full size, and zoomed the corners
where an avatar or a name could hide.

**Scratchpad loss.** Part-way through, another agent deleted most of `/tmp`, scratchpad included. My browser was
already signed in, so I saved its session to `scratchpad/p16/auth/state.json` and rewrote
`scratchpad/p16/auth/open-signed-in.cjs` from the setup agent's version. The folder is 700 and the files are 600. No login
value was printed.

## Projects and Supabase

- **Docs demo - Supabase**: a new cloud project in **Personal**, made with **New project**. I connected it to the
  account's Supabase with **Connect** > **Select**. It holds `getAllProfiles` and `updateProfiles` from the query
  templates, `uploadFile` from the storage templates, and a `ProfilesModel`. Those changes are in this Nowa project only.
  For rank 54, I removed `material_ui` from its Library and reloaded, which brought up the update card. Then I ran the
  card's **Update**, which committed "Before the Flutter 3.50.1 update" and left the update uncommitted, with 0
  problems. It stays connected to Supabase, for the user to keep or delete.
- **Recipe Box**: made by the dashboard prompt for rank 5 (Nowa named it; the dashboard offers no rename). Its board
  holds the four designed screens, and it saved: I reopened it to check.
- **Supabase**: the linked account has one organization (free plan) with three projects:
  - One is the owner's active project, with two tables of its own, both with 0 rows and RLS on.
  - `docs-capture` and a second paused project are paused, and Nowa shows them as **Unavailable**.

  I wanted to restore `docs-capture`, the clear test project, through the Supabase connector, but that call was refused,
  so it stays paused. That left only the owner's active project to connect to. I connected my demo project to it read-only: **Fetch Tables**,
  the template table lists, and one `information_schema.columns` query through the Supabase connector to see the
  columns.

  **Nothing was created, changed or deleted in Supabase.** No user, no row, no table, no bucket, no function, no
  migration, no **Set up backend** and no **Deploy Configuration**. No test function was run against it. No project ref,
  URL or key appears in any image or in this log.
- No owner project was opened.

## Nowa AI requests: 2

| Time (UTC) | Mode | Text | For |
|---|---|---|---|
| 2026-12-12 12:22:46 | Design · Thinking, from the dashboard | The guide's own prompt: "A recipe box app. People sign in with email and password. The home screen lists recipes with a title and a short description. Tapping a recipe opens a detail screen with the ingredients and the steps." | rank 5 |
| 2026-12-12 12:24:17 | (same run) | **Send Answers** on its **Questions** card: a ready-made collection I browse; a simple list, newest first; just the title and description; sign in and create account; fresh and airy | the run; its checkpoint serves rank 43 |

The run took about 6 minutes. It ended with a summary (the app is "Basil", four screens, "All of this is design preview
only…") and **Created Widgets** (BrandBadge, RecipeListItem). It offered no **Suggested next steps**, and its Tasks card
stayed at 6 of 7. It made no Agent request and used no connector.

## Rows

| Rank | Page | What I captured | File (size) | Where it is on the page |
|---|---|---|---|---|
| 5 | `guides/complete-app.md` | Editor after the Recipe Box run, with the sidebar strip and status bar cropped. On the board, highlighted: HomePage ("The recipe box": Lemon Herb Roast Chicken, Miso Butter Mushrooms on Toast, Slow-Braised Short Rib Ragù, Cacio e Pepe), SignInPage (home icon, "Welcome back."), CreateAccountPage, and RecipeDetailPage (placeholder ingredients and steps). In the chat, the summary from its first line to the design-preview note | `/img/docs/guides/guides-complete-app-1.png` (1560x978, 517 KB; old unused file overwritten) | Re-added in step 1, after "…sums up what it built." |
| 10 | `integrations/supabase/connect.md` | **Supabase** tab of Docs demo - Supabase: search field; **Auth** reading **Not signed in** with signIn, signUp, signOut; **Queries** with getAllProfiles (SELECT) and updateProfiles (UPDATE); **Storage** with uploadFile. The **More** (⋯) menu is open and highlighted (Open Supabase, Tables, Change API keys, Pull backend files, Disconnect), and the hover **Run** on getAllProfiles is highlighted. The menu covers **+**, and **Testing as** can't show without a test user | `/img/docs/integrations/integrations-supabase-connect-2.png` (760x860, 69 KB; old unused file overwritten) | New, after the **More** menu table in "Find your way around the Supabase tab" |
| 19 | `integrations/supabase/auth.md` | `signUp` selected under **Auth** (highlighted), still **Not signed in**. Below, the **Testing signUp** panel: "Run test to see result", and **Testing values** with an Email ending in `@example.com` and the Password `demo1234` typed in, above **Run** (highlighted). **Run** was not clicked. The avatar is covered with a grey disc | `/img/docs/integrations/integrations-supabase-auth-1.png` (1600x937, 114 KB; old unused file overwritten) | New spot: under step 2 of "Test sign-up and sign-in" (the row said after step 6, which needs **Testing as**) |
| 43 | `ai/undo-and-history.md` | The answers message, then the checkpoint line (highlighted: bookmark, dotted line, **Restore Checkpoint** on hover), then the reply's first activity line, "Explored your project and made 5 changes". Cropped there: below it is a Tasks card stuck at 6 of 7, which would read as still running. No reply text is in frame, so there's no missing-space bug to show | `/img/docs/ai/ai-undo-1.png` (690x744, 115 KB) | Same spot (line 23), alt text rewritten (recipe box app, one activity line) |
| 54 | `code/packages.md#flutter-update` | The **Update for Flutter 3.50.1** card at the bottom right: its text, "Your changes are committed first as "Before the Flutter 3.50.1 update"…", **Review local changes**, and **Update** (highlighted), with the close button (**Later**) also highlighted. Taken in Docs demo - Supabase with `material_ui` removed, so no owner project was opened. A real older project may also show "It also updates your Android files…" | new: `/img/docs/code/code-packages-2.png` (972x540, 76 KB) | New, after the section's first paragraph, before step 1 |
| 44 | `ai/connectors.md` | **Skipped.** The approval card needs an **Agent** request with the Supabase connector on. That would be a third AI request, outside the allowance of about 2, and the connector would act on the owner's active project, which isn't a test project | n/a | Image kept |
| 60 | `integrations/stripe.md:130` | **Skipped.** the owner's active project has no products table, only two tables of its own (priced in `amount_cents`, which the page warns against). Creating a table wasn't allowed, and the test projects are paused. The current image's labels still match the 3.18 source (`stripe_settings.dart:225-608`: 3. Business Table, 4. Map Fields, From Column / Fixed Value, Currency Column, Deploy Configuration) | n/a | Image kept |

### Two extra rows (asked by the orchestrator, no AI)

| Page | What I captured | File (size) | Where |
|---|---|---|---|
| `ai/external-agent.md` | **Connect your AI agent**, opened from the button above the message field of an empty chat in Docs demo - Supabase. It shows **Nowa MCP** (the web app has no **Local MCP** tab): the URL `https://mcp.nowa.dev/mcp` with its copy button, "Agents sign in with your Nowa account. No API keys.", and the agent list (highlighted) with **Claude** picked. Then the Claude Code command, the Claude app steps with **Open Claude**, and at the bottom "Agents work on the project open in this window" and **Unlimited calls** (Scale). Nothing is account-specific. Cropped to the dialog with transparent rounded corners | `/img/docs/ai/ai-external-agent-1.png` (1360x1108, 174 KB; old file overwritten) | Replaces the `CAPTURE` comment after step 6 |
| `publish/index.md:48` | The **Deploy** menu, as C4 did it (Deploy button highlighted, code icon and **Run** beside it): Web and Android Debug with **Deploy**, Android Release and iOS with **Set up**, then **Advanced build settings**. **Claim your Nowa Launch Benefits** is gone. I collapsed **Details** first so nothing peeks out beside the menu | `/img/docs/publish/publish-index-1.png` (556x600, 52 KB) | Same spot, alt text without the launch-benefits entry. Row 35 notes the retake |

`screenshots-to-retake.md`: ranks 5, 10, 19, 43 and 54 are marked **retaken** (C5) and rank 35 is marked retaken
again. Ranks 44 and 60 are marked skipped (C5), each with its reason.

## Worth knowing

- **`ai/external-agent.md`** says the bottom line shows calls left "such as "25 of 30 calls left today"". On Scale it
  reads **Unlimited calls**, and the alt text says so. The page could mention both.
- **Rank 19 and Testing as**: an image with **Testing as** needs a test Supabase project running (`docs-capture` or
  a second paused project restored) and one test user in it. Rank 60 needs the same project with a products table (`id`,
  `price`, `currency`).
- **3.18.1 seen in the app**: opening Recipe Box again started a new, empty chat, with the Design conversation in **Chat
  history**, and the mode chip switched to **Agent · Thinking**. `ai/undo-and-history.md:60` is listed for this in
  `changes-3-18-1.md` (row 4).
- **The Design run's summary** calls the home screen "The recipe box (home)", but on the board the home icon is on
  **SignInPage**. That's the AI's wording, not something the image needs to fix.
- **Background browsers**: the session's 30-minute background limit stopped my first browser after its last capture.
  I stopped the second with `pkill -f "node server.cjs"`, then by PID. Earlier only my own processes matched that
  command, but if another agent started one with the same command line, it would have stopped too.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
No `yarn build`, no commit, no `git stash`. I only touched the pages my rows name, plus `ai/external-agent.md` and
`publish/index.md`, each re-read right before its edit.

**Counts: retaken 7 (ranks 5, 10, 19, 43, 54, plus the external-agent dialog and the Deploy menu), skipped 2 (ranks 44 and
60). AI requests: 2. Supabase changes: none.**
