# Phase 16 capture log: C1 (get-started, design, guides, ai, index)

Captured signed out at https://app.nowa.dev/playground, status bar **v3.18.0-95**. Headless Chromium 1600x1000 at 2x
(scaled to at most 1600 px wide), highlights drawn as the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow).
Videos recorded at 1600x1000, 1x, cropped, H.264 High 4.1, 30 fps, yuv420p, faststart, no audio.

Demo content (nothing private): the Starter app's home screen rebuilt in code mode as "Corner Coffee" ("What are you
craving today?", Caramel Latte $4.50, Iced Matcha $5.20, Order now), Primary set to coffee brown (`6F4E37`), a
`DrinkCard` component made from the Caramel Latte card, and three generated demo assets (`latte.jpg`, `logo.png`,
`matcha.jpg`). Status bar, error toasts ("Could not open the last chat") and the sidebar footer (gear) are cropped
out of every image and video. No sign-in, no Save, no AI prompts sent.

## Rows

| Rank | Page | What I captured | File (size) | Where it is on the page |
|---|---|---|---|---|
| 3 | `design/index.md` | Whole editor (sidebar strip and status bar cropped): Library panel, Outline open on the board, Caramel Latte card selected, Details card with the Variables icon in its header; Outline and Details highlighted | `/img/docs/design/design-index-1.png` (1600x1001, 192 KB) | Re-added under "The tools you work with", above the table |
| 6 | `design/select-and-edit.md` | Right-click menu of the selected heading text, grouped (Copy, Cut, Paste to replace / Bring to front, Send to back, Order / Group / Flip / Create component, Replace with... / Play, Export as image... / Remove); menu highlighted | `/img/docs/design/design-select-and-edit-2.png` (800x1388, 80 KB) | Re-added at the end of "Use the right-click menu" |
| 7 | `design/library.md` | Library in add mode, `button` typed: Packages heading (47), Nowa's **Button** first and highlighted | `/img/docs/design/design-library-2.png` (684x876, 60 KB) | Re-added after step 3 of "Add something to the board" |
| 8 | `design/add-widgets.md` | Same search, after one ↓ and ↑: **Button** highlighted with its details card (preview, Button, Widget · Buttons) | `/img/docs/design/design-add-widgets-1.png` (1272x956, 84 KB) | Re-added after "You need an open board..." in "Add a widget from the Library" |
| 13 | `ai/modes.md` | Mode menu (Design, Plan, Agent checked) with the thinking-level slider on Instant and locks on Thinking and Deep Thinking; chip reads **Agent · Instant**; menu highlighted | `/img/docs/ai/ai-modes-1.png` (676x524, 52 KB) | Same spot (line 21), alt text rewritten |
| 14 | `ai/index.md` | Assistant panel on first open, chat field highlighted (one **Agent · Instant** chip). Shot at a 1600x720 viewport so the panel isn't a very tall strip; the sidebar is left out because its footer (gear) sits level with the chat field | `/img/docs/ai/ai-index-1.png` (684x1312, 76 KB) | Same spot (line 14), alt text rewritten (no sidebar, no Assistant-icon highlight now) |
| 15 | `get-started/playground.md` | Top of the editor with the starting-point menu open (Starter app checked, Simple app, Empty app, Templates "No templates to show", See all projects); menu and **Run** + **Save** highlighted | `/img/docs/get-started/get-started-playground-1.png` (1600x308, 84 KB) | Same spot (line 25), alt text rewritten |
| 23 | `design/themes.md` | Themes panel next to the Edit "Primary" popup: reset icon (role set), no back arrow, swatch at the bottom; HEX (6F4E37) and OP highlighted | `/img/docs/design/design-themes-2.png` (1440x1466, 196 KB) | Same spot (line 62), alt text rewritten |
| 24 | `design/themes.md` | Themes panel: theme list, Colors tiles highlighted, **Add color**, Brightness, Mode, Typography with Default Font (Roboto) | `/img/docs/design/design-themes-1.png` (766x1236, 68 KB) | Same spot (line 25), alt text rewritten |
| 25 | `design/themes.md` (video) | Old take did show the 3.13 popup (back arrow, **Preview**) and **Add Color**. New take: Themes icon, Primary tile, drag the hue handle purple → teal → orange while the Oat milk switch and Order now button recolor, click outside to close | `/videos/docs/design/design-themes-video.mp4` (1280x760, 16.4 s, 204 KB) | Same embed, unchanged |
| 26 | `design/add-widgets.md` (video) | Ctrl / Cmd + K (key badge), type `button`, Enter (badge): Button lands at the pointer; then drag **Icon Button** from the list into the screen. New chips (**Widgets**, **All**), Packages group | `/videos/docs/design/design-add-widgets-video.mp4` (960x760, 16.9 s, 228 KB) | Same embed, unchanged |
| 27 | `design/select-and-edit.md` (video) | Drag a tile inside a Stack screen: purple stack outline, red guides with distances (79, then 40) as it lines up with the other tile, then the drop | `/videos/docs/design/design-select-and-edit-1.mp4` (440x560, 14.4 s, 64 KB) | Same embed; `maxWidth` changed from 456px to 440px to match |
| 28 | `design/library.md` (optional) | Default Library view: Library icon highlighted, Widgets/All chips and Show packages, Project (pages/HomePage, DrinkCard) and Assets (Upload assets on the heading, three files) | `/img/docs/design/design-library-1.png` (764x872, 44 KB) | New image under "Open the Library"; the `3.18-library-packages.png` stand-in stays where it is (Show packages paragraph). The page now has three images |
| 30 | `design/layout.md` | Group section for the home screen after switching to a Row: layout buttons highlighted, Alignment, Main Axis Size, Spacing, Gap, Children; no Padding row (switched back with undo afterwards) | `/img/docs/design/design-layout-1.png` (480x572, 28 KB) | Same spot (line 55), alt text rewritten |
| 31 | `design/assets.md` | Library Add menu from **+** (highlighted) with **Upload Assets...** (highlighted); Project and Assets groups beside it. The menu covers the Assets heading's upload button | `/img/docs/design/design-assets-1.png` (944x860, 72 KB) | Same spot (line 22), alt text rewritten |
| 32 | `design/components.md` | Right-click menu of the `DrinkCard` row (Insert, Open, Rename, Delete, Show in code), highlighted | `/img/docs/design/design-components-2.png` (788x952, 52 KB) | Same spot (line 68), alt text rewritten (DrinkCard instead of ProductCard) |
| 33 | `design/outline.md` | HomePage opened on its own: Outline open at the top left (highlighted), Details card with the Variables icon, top bar Back/Forward, Boards chip and HomePage chip (highlighted together) | `/img/docs/design/design-outline-2.png` (1600x1001, 240 KB) | Same spot (line 16), alt text rewritten |
| 48 | `design/fonts-icons.md` | Fonts popup from Default Font, highlighted: Import, Search with the filter button, **Browse Google Fonts** link, list with Roboto selected | `/img/docs/design/design-fonts-icons-1.png` (1360x1016, 96 KB) | Same spot (line 20), alt text rewritten |
| 52 | `ai/context.md` | Add context palette (highlighted) from the chat field's **+** (highlighted): UPLOAD, FROM YOUR APP (MyApp, AppState, AppConstants, HomePage, DrinkCard), key hints; chat toolbar shows the single **Agent · Instant** chip | `/img/docs/ai/ai-context-1.png` (1600x1354, 204 KB) | Same spot (line 33), alt text rewritten |

All 19 rows are marked **retaken** (C1) in `screenshots-to-retake.md`.

## Not mine, but asked about

- **Rank 1, `get-started/editor-tour.md` overview**: its Capture column says *Signed in* (callouts need **Deploy**, the
  **Git** icon and the avatar, which the playground doesn't show), so per the brief I left it on the list. The new
  `design-index-1.png` shows the 3.18 layout without those three and could stand in until someone signed in retakes
  it, if the tour's text is adjusted to match.
- No `guides/` or `index.md` row has Capture = Playground (ranks 5 and 2 need an account).

## Notes for whoever captures next

- `Ctrl`+`K` sometimes leaves the first keys unfocused: the search shows "ton" for `button`. Check
  `document.activeElement` is an `INPUT` (press Shift or an arrow until it is) before typing, or open add mode with
  the **Widget** tool. A lost `t` switches on the Text tool and the next board click drops a "Write something" text.
- Right-click menus open at the pointer and are pushed up from the bottom; right-click high on the screen so the menu
  clears the toolbar.
- In playground shots the sidebar footer (gear) is level with the chat field and the toolbar, so panel shots leave
  the sidebar strip out.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
No `yarn build`, no commit, no `git stash`.

**Counts: retaken 19, skipped 0.**
