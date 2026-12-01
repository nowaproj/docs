# Phase 16 capture log: C2 (test, logic, code, integrations, reference, account, publish, troubleshooting)

Captured signed out at https://app.nowa.dev/playground, status bar **v3.18.0-95**. Headless Chromium, 1600x1000 at 2x,
cropped and scaled to at most 1600 px wide. Highlights are the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow,
about 6 px padding), one per image unless noted. The video was recorded at 1600x1000 with the skill's pointer and click
ripple, then cropped to the board, H.264 High 4.1, 30 fps, yuv420p, faststart, no audio.

Demo content (nothing private): the Starter app's home screen rebuilt in code mode as "Corner Coffee" ("What are you
craving today?", **Hot drinks** / **Cold drinks** section titles from a `SectionTitle` component with a `title` param,
Caramel Latte $4.50, Iced Matcha $5.00, Order now, which shows "Order placed! Ready in 5 minutes."), a `CheckoutPage`
("Almost there!", Name for the order and Phone fields, Place order), a sample coffee order JSON for Generate Models, a
`quantity` variable, and, for the limitations row only, a temporary `OrderStatus` widget whose `State` uses
`with RouteAware`. The sidebar footer (gear) is cropped out or covered in every image; no "Could not open the last
chat" or error toasts in frame. No sign-in, no Save, no AI prompts. AdMob, Stripe and Google Maps were switched on
only for their shots, then off again.

## Rows

| Rank | Page | What I captured | File (size) | Where it is on the page |
|---|---|---|---|---|
| 9 | `integrations/supabase/connect.md` | Data panel on the **Supabase** tab (next to Api and Firestore), not connected: "Supabase isn't connected", **Connect**, **Use API keys**; Data icon highlighted | `/img/docs/integrations/integrations-supabase-connect-1.png` (768x1240, 59 KB; the unused old file overwritten) | Re-added after step 5 of "Connect with your Supabase account", where the old image was |
| 12 | `logic/router.md` | HomePage selected (Starter app, GoRouter), Details scrolled to **Route Settings** (Path `/home-page`, Route Parameters, This is the home screen); route icon (**Open Router Editor**) highlighted | `/img/docs/logic/logic-router-2.png` (1480x1680, 146 KB), new | New image at the end of "Open the Router panel" |
| 18 | `test/instant-play.md#edit-while-it-plays` | Instant play (from **Run**) with **Select** on (highlighted); the heading outlined with its size (280.5 × 31), Details beside the app showing its Text settings; no Comment toggle | `/img/docs/test/test-instant-play-2.png` (1600x1126, 200 KB), new | New image after step 4 of "Change what you see while it plays" |
| 21 | `integrations/admob.md` | AdMob settings page, Enabled on, note "add the App ID of each platform you publish to"; Android App ID and iOS App ID fields highlighted | `/img/docs/integrations/integrations-admob-1.png` (1600x560, 115 KB) | Re-added after the "Your app doesn't run on a platform whose App ID is empty" paragraph (end of "Turn on AdMob") |
| 22 | `code/limitations.md` | `OrderStatus` (State `with RouteAware`) drawn as the light blue kept-as-code placeholder under Order now and selected; Details **Kept as code** box (highlighted) reading "Unsupported mixin: RouteAware" with the supported list | `/img/docs/code/code-limitations-1.png` (1456x1500, 211 KB) | Re-added under the "What shows as a placeholder" table. `_rewrite/captures/requests/W9.md:12` changed to `with RouteAware` as the row asked |
| 29 | `logic/parameters.md` | A `SectionTitle` copy (Cold drinks) selected; Details with breadcrumbs, **Edit**, and the **Section Title** section with its **Title** field (highlighted) | `/img/docs/logic/logic-parameters-1.png` (1448x1184, 142 KB) | Same spot (line 60), alt text rewritten (no Variables tile) |
| 34 | `code/files.md` | Library **Add** menu from **+** (highlighted): New Widget... to Upload Assets...; Widgets chip, Project and Assets groups beside it | `/img/docs/code/code-files-1.png` (1040x780, 80 KB) | Same spot (line 33), alt text's chip sentence rewritten |
| 47 | `reference/widgets/forms.md` | Group of two Text Fields wrapped in a Form: Variables lists name, phone, formKey (formKey highlighted); Details **Form** section (highlighted) with name validator (Required + Min length) and phone validator. Two highlights, as the old image had | `/img/docs/reference/reference-forms-2.png` (504x1850, 111 KB) | Same spot (line 75), alt text rewritten |
| 49 | `logic/models.md`, `integrations/rest-api/index.md` | Generate Models, **Select Data** step for a coffee order: **Select all** (partly ticked) with **Collapse all** / **Expand all** row highlighted; pickupTime and customer unticked, preview keeps id, status, items | `/img/docs/logic/logic-models-3.png` (1600x1088, 129 KB), new | Replaces `/img/api2/post/model-select-data.jpg` at both spots (models step 3, REST API step 2), one shared alt text. The old JPG is now unused by the docs |
| 50 | `code/code-mode.md` | Code mode: `<>` (highlighted) next to **Run** and **Save**, Files tree, `home_page.dart` importing `material_ui`, preview pane (Play · App) with the coffee home screen | `/img/docs/code/code-code-mode-1.png` (1600x820, 288 KB) | Same spot (line 18), alt text rewritten |
| 55 | `integrations/rest-api/index.md` (optional) | Api tab with no collections; **+** next to search (highlighted) with its menu: New collection, Import from Swagger, Import from Postman, Import from Xano | `/img/docs/integrations/integrations-rest-api-3.png` (1152x1180, 80 KB), new | Replaces the `3.16.1-data-panel.png` stand-in after step 4 of "Create a collection" |
| 56 | `logic/variables.md` | Variables card for HomePage (highlighted) with `quantity` (int) selected, Details below with Name, Type int, Default Value 1, Remove | `/img/docs/logic/logic-variables-1.png` (520x940, 54 KB) | Same spot (line 32), alt text rewritten |
| 59 | `integrations/stripe.md` | Stripe settings page, Enabled on; Merchant Name, Country Code (US), Publishable Key highlighted; Purchase Types with One-Time selected; "Connect to Supabase..." at the bottom | `/img/docs/integrations/integrations-stripe-1.png` (1600x1126, 186 KB) | Same spot (line 44), alt text adjusted (one highlight now, not the purchase-type buttons) |
| 61 | `integrations/google-maps.md` | Google Maps settings page, Enabled on; Android, iOS and Web API Key fields (AIza placeholder) highlighted | `/img/docs/integrations/integrations-google-maps-1.png` (1600x692, 137 KB) | Same spot (line 39), alt text adjusted |
| 62 | `test/problems.md` | Console on Problems, From Nowa, Packages group with "'url_launcher' is imported but is not in the pubspec." and **Fix**; status bar (v3.18.0-95) with counts 1, 0, 0 highlighted. The Console covers the sidebar footer | `/img/docs/test/test-problems-1.png` (1100x1040, 64 KB) | Same spot (line 16), alt text adjusted (only the counts are highlighted now) |
| 63 | `test/instant-play.md` (video) | Board Play: hover HomePage's title bar, **Play** tooltip, click; board zooms in, orange border, play controls; tap **Order now** (snack bar "Order placed! Ready in 5 minutes."); **Stop** in the play controls; toolbar returns. No **?** button | `/videos/docs/test/test-instant-play-video.mp4` (740x924, 13.7 s, 249 KB) | Same embed, unchanged |
| 64 | `reference/widgets/forms.md` | Bottom of Details for the Name field (controller `name`): **name validator** block (highlighted) with Required (Field is required), Min length (Too short, Min 2), + Add validator; Add Wrapper below | `/img/docs/reference/reference-forms-1.png` (504x1850, 118 KB) | Same spot (line 58), alt text rewritten (Min length instead of Regex) |
| 65 | `reference/widgets/lists.md` | Details for a new List View: Layout (X, Y, W, H), Type (Builder), List Connect, Item Count 3, Item Builder (Placeholder), Separator None highlighted; scroll settings below | `/img/docs/reference/reference-lists-1.png` (504x1610, 95 KB) | Same spot (line 27), alt text rewritten (X, Y instead of L, T, R, B) |

All 18 rows are marked **retaken** (C2) in `screenshots-to-retake.md`; for the new rows (9, 12, 18, 49, 55) the
Image column now names the file used.

## Notes

- On the board, clicking a field inside a Column selects the Column first, and double-click didn't drill in for me;
  picking the field in the Outline worked. Not a docs change, just a capture tip.
- `Ctrl`+`K` lost the first keystrokes once (the search read "view" for `list view`), as C1 saw.
- Right-click menus opened only with a full right click (`mouse.click({button: 'right'})`), not with separate
  down/up events.
- Video: the headless renderer manages about 12 fps, and each pointer move took about 4 s in real time, so only those
  stretches were retimed to 0.4 to 0.9 s each; Play's zoom, the snack bar and the pauses run at real speed.

## Checks

`python3 -I _rewrite/tools/site-checks.py`: problems 0. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
No `yarn build`, no commit, no `git stash`. (A WIP commit made by someone else at 14:31 already contains my page edits
and images; only the re-recorded video, the row statuses in `screenshots-to-retake.md` and this log are uncommitted.)

**Counts: retaken 18, skipped 0.**
