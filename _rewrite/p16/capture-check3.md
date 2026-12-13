# Phase 16 capture check, part 3 (C5's signed-in screenshots)

I checked the 7 images C5 took on 3.18.1 (`_rewrite/p16/capture-C5.md`). I didn't take any of them. I opened each one
at full size with Read, then cropped and zoomed the places where small text or a face could hide (corners, the sidebar
footer, the status bar, the covered avatar, typed field values, the chat title) into
`/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/check3/`. I found where each one is
embedded and checked it against the text around it and `/home/user/nowa-3181` (3.18.1).

Checks per image: (1) privacy: no account email, name or avatar; no project of the owner's except "Docs demo ..." and
"Recipe Box"; no name, URL, ref or key of the connected Supabase project; no table names that identify the owner's
business; no GitHub username; no project ID or URL; no QR code; no text in the PNG metadata; (2) the alt text matches
what's shown and highlighted; (3) the labels match 3.18.1 and the page; (4) the highlight marks what the step names;
(5) at most 1600 px wide.

## Summary

- **Privacy: nothing leaks, so no image needed a cover and none was removed.**
  - **Avatar:** the only avatar in frame (rank 19, bottom of the sidebar) is covered by a solid grey disc. Mapped
    pixel by pixel, it's one flat colour with a clean anti-aliased edge and no ring of the photo left around it.
    Ranks 5 and 54 crop the sidebar footer out entirely (checked the left 40 px of rank 5: only the chat panel).
  - **Names that show:** the chat title "Recipe Box App: List, Detail, Login", the board name "first", the branch
    `main*`, and the AI's demo content (Basil, Mara Whitfield, `you@kitchen.com`). No project name, no organization, no
    version, no URL bar.
  - **Supabase:** no project name, URL, ref or key in any image. The only table-derived names are `getAllProfiles` and
    `updateProfiles` (rank 10) and the `signUp` panel (rank 19). `profiles` is the generic starter table almost every
    Supabase app has, so it doesn't identify the owner's business. Flagged, no action. The project's other table is
    in no image.
  - **Typed values (rank 19):** the Email field shows only `…@example.com` (the start is scrolled out of the field) and
    the Password `demo1234`, a throwaway test value. **Run** was not clicked, so no user exists.
  - **Dialog corners (external agent):** the only transparent pixels are the 724 in the four rounded corners. Their
    hidden colour is the dimmed page behind the dialog, a few pixels per corner, nothing readable.
  - **Metadata:** all 7 PNGs carry only IHDR, cHRM, bKGD, IDAT and IEND: no tEXt, iTXt, zTXt or eXIf.
- **Width and format:** all 7 are real PNGs, 556 to 1600 px wide.
- **Labels against 3.18.1:** every label in the images and alt texts is in the source:
  - **Restore Checkpoint** (`ai/lib/src/ui/content_views.dart:158`) and "Explored your project and made 5 changes"
    (`chat_response_mapper.dart:500,863`);
  - **Update for Flutter 3.50.1**, the "Before the Flutter 3.50.1 update" commit, **Review local changes** and the close
    button's **Later** tooltip (`core/lib/src/migrations/material_ui_update.dart:47,388,394,461`);
  - **Connect your AI agent**, "Agents sign in with your Nowa account. No API keys.", **Open Claude**, "Agents work on
    the project open in this window" and **Unlimited calls** (`nowa_ui/lib/src/mcp_connect/mcp_connect_view.dart:184,296,560`,
    `ai/lib/src/ui/mcp_connect_host.dart:138`);
  - the More menu (**Open Supabase**, **Tables**, **Change API keys**, **Pull backend files**, **Disconnect**) and
    **Not signed in** (`nowa_ui/lib/src/supabase/supabase_panel.dart:169,218-231`);
  - **Testing signUp**, **Testing values** and **Run test to see result** (`data/lib/src/supabase/ui/func_test_section.dart:161,181,256`);
  - the Deploy menu: **Deploy**, **Set up**, **Advanced build settings**, **Not published yet**
    (`nowa_ui/lib/src/deploy/deploy_menu.dart:56,62,98`, `lib/project/run/deploy_mapper.dart:42`);
  - the **Assistant** and **Data** panels (`nowa_ui/lib/src/side_bar/side_bar.dart:108,114`).
- **Checks:** `python3 -I _rewrite/tools/site-checks.py`: problems 0. No `yarn build`, no commit, no `git stash`.

## Per image

| Image (size) | Page | Privacy | Against the page | Result |
|---|---|---|---|---|
| `guides/guides-complete-app-1.png` (1560x978) | `guides/complete-app.md:26`, step 1 after "…sums up what it built." | Sidebar and status bar cropped; chat title and AI demo content only | Board highlighted with the four screens, the summary with the Basil name, the four screens, the look and the design-preview note, as the alt says. SignInPage carries the house icon, as the alt says. The step's "wait until the chat sums up what it built" is what it shows. It has no **Suggested next steps**, and the text after it only mentions them as a shortcut, so nothing contradicts | ok |
| `integrations/integrations-supabase-connect-2.png` (760x860) | `integrations/supabase/connect.md:133`, after the **More** menu table | Function names from the starter `profiles` table only | More menu (5 items, no **Set up backend**, which only shows with migration files) and the hover **Run** both highlighted, as the alt says. The menu covers **+**, which the alt doesn't claim to show | ok |
| `integrations/integrations-supabase-auth-1.png` (1600x937) | `integrations/supabase/auth.md:48`, under step 2 | Avatar covered (solid disc); email scrolled to `…@example.com` | The second highlight is the whole **Testing values** box (Email, Password and **Run** inside it), not the **Run** button alone, as the alt said. Step 2 is about Testing values, so the highlight is right and the alt was wrong | **alt fixed**: "Testing values (highlighted) … above the Run button" |
| `ai/ai-undo-1.png` (690x744) | `ai/undo-and-history.md:23`, after step 4 | Chat text only | Answers message, checkpoint line highlighted with bookmark, dotted line and **Restore Checkpoint** on hover (steps 1-2), then "Explored your project and made 5 changes", as the alt says | ok |
| `code/code-packages-2.png` (972x540) | `code/packages.md:73`, after the section's first paragraph | `main*` branch only | Card text, **Review local changes**, **Update** and the close button (**Later**) highlighted, as the alt says; the steps below match | ok |
| `ai/ai-external-agent-1.png` (1360x1108) | `ai/external-agent.md:28`, after step 5 | Public MCP URL only; no token in the web app's Nowa MCP | Agent list highlighted (step 3), Claude picked, the Claude Code command and Claude app steps, the bottom line, as the alt says. The page already gives both "25 of 30 calls left today" and **Unlimited calls** | ok |
| `publish/publish-index-1.png` (556x600) | `publish/index.md:48`, after step 3 | Top bar right part only | **Deploy** highlighted; Web and Android Debug with **Deploy**, Android Release and iOS with **Set up**, then **Advanced build settings**; no launch-benefits row, as the alt says | ok |

## Worth knowing

- **C5's log names the Supabase project.** `_rewrite/p16/capture-C5.md` (lines 29-34, 63-64) names the owner's active Supabase
  project, its organization and both its table names. No image does, but `_rewrite/` isn't ignored by Git, so the
  name would reach the public repository with the log. I didn't change another agent's log; the orchestrator may want
  to replace the names with "the owner's active project" before anything is committed. This report doesn't name it.
- `ai/ai-undo-2.png`, just below rank 43 on the same page, comes from the earlier coffee shop run
  (`lib/components/category_chips.dart`), while `ai-undo-1.png` now shows the recipe box run. Each alt text is right for
  its own image, so I left it; a reader may notice the two runs differ.

**Counts: images checked 7; privacy fixes 0; other fixes 1 (the `supabase/auth.md` alt text); removed 0.**
