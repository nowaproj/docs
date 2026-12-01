# Phase 16 capture check

I checked the 37 rows marked **retaken** in `screenshots-to-retake.md` (C1: 19, C2: 18): 33 PNGs and 4 videos. I didn't
take any of them. For each one I opened the file (PNG with Read; videos as 1 fps contact sheets plus full-size frames
at the key moments, in `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/check/`), found
every place it's embedded, and checked it against the text next to it and `/home/user/nowa-3180` (3.18.0).

Checks per image: (1) alt text matches what's shown and highlighted, (2) 3.18.0 UI with labels that match the page and
the source, (3) the highlight marks what the step names, (4) nothing private, no error toasts, no "Could not open the
last chat", no signed-out gear where the text talks about the avatar, (5) at most 1600 px wide, videos pass
`node scripts/check-videos.mjs`, (6) no page shows an image that contradicts its text.

## Summary

- **Width, format, videos:** all 33 PNGs are real PNGs, 480 to 1600 px wide. The 4 videos are H.264 High, yuv420p,
  30 fps, 13.7 to 16.9 s, 440 to 1280 px wide. `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
  `python3 -I _rewrite/tools/site-checks.py`: problems 0 (after my edits).
- **Privacy and state:** no private data, no toasts, no "Could not open the last chat" in any image or video frame.
  The sidebar footer (gear) is cropped or covered everywhere, so no image shows the gear. The AdMob, Stripe and Google
  Maps shots crop to the settings page, so they don't contradict "your avatar at the bottom of the left sidebar".
- **Labels against 3.18.0:** spot-checked in the source and all present: **Upload Assets...**, **Upload assets**,
  **Show packages**, **Paste to replace**, **Export as image...**, **Show in code**, **Kept as code** and the mixin
  message (`ast_to_block_visitor.dart:956-971`), **Open Router Editor**, "Supabase isn’t connected", **Use API
  keys**, **No API collections yet**, **Import from Xano**, **Add collection** (the **+** tooltip), **Select all**,
  **Collapse all**, **Expand all**, **Browse Google Fonts**, **Add color**, "Search screens, components, files…",
  "This screen is capturing scroll", the Variables `{}` icon (`board_workspace.dart:78-82`).
- **Result:** 37 checked, 11 fixes on 10 pages (6 alt texts, 3 moves, 2 page-text fixes), 0 removed. No row goes back
  to the list.

## Fixes

| Rank | File | Problem | Fix |
|---|---|---|---|
| 3 | `design/design-index-1.png` (`design/index.md:25`) | Alt said "The whole editor", but the sidebar icons and status bar are cropped. It called the board chip "the Boards chip", but it shows the board's name, **first** (`editor-tour.md:28`: the chip shows the current board's name). | Alt: "The editor …", "the Starter app chip, … the Boards chip (showing the board's name, first)". |
| 15 | `get-started/get-started-playground-1.png` (`get-started/playground.md:25`) | Same: the chip reads **first**. | Alt: "the Boards chip (showing the board's name, first)". |
| 6 | `design/design-select-and-edit-2.png` (`design/select-and-edit.md:115`) | "(highlighted)" sat after the heading's text, so it read as if the heading were highlighted. The menu is. | Alt: "The right-click menu (highlighted) of the selected heading …". |
| 18 | `test/test-instant-play-2.png` (`test/instant-play.md:79`) | The highlighted **Select** button has a **1** badge, the count of picked widgets (`instant_play.dart:295-306`), and the alt didn't say so. | Alt: "(the Select button in the top bar, with a 1 for the one widget picked, is highlighted)". |
| 12 | `logic/logic-router-2.png` (`logic/router.md:16`) | "Details scrolled to the end of its Screen section", but the shot shows Group, Safe Area, Screen and then Route Settings. | Alt: "Details scrolled down past Group, Safe Area and Screen to Route Settings: …". |
| 47 | `reference/reference-forms-2.png` (`reference/widgets/forms.md:75`) | "a group of two Text Fields", but the group's **Children** reads 3, and the Variables card is CheckoutPage's. | Alt: "a group, wrapped in a Form, that holds the name and phone Text Fields of a CheckoutPage". |
| 9 | `integrations/integrations-supabase-connect-1.png` (`integrations/supabase/connect.md`) | It sat after step 5 ("Then the tab lists your Supabase functions"), but it shows the panel before connecting ("Supabase isn't connected", **Connect**, **Use API keys**), so it looked like the result of step 5. | Moved under step 1 (line 39, indented in the list), where the Data icon and the Supabase tab it highlights are named. Row 9's Page column updated. |
| 55 | `integrations/integrations-rest-api-3.png` (`integrations/rest-api/index.md`) | It sat after step 4 ("The collection appears in the tab"), but it shows "No API collections yet" with the **+** menu open. | Moved under step 2 ("Click **+** (**Add collection**), then **New collection**", line 35), which is what the highlight marks. Row 55 updated. |
| 31 | `design/design-assets-1.png` (`design/assets.md`) | It highlights **Add** (+) and its **Upload Assets...** entry, and the open menu hides the **Upload assets** button that step 2 names. Two paragraphs separated it from the sentence about **Add** (+). | Moved to right after "… **Add** (+) in the header has **Upload Assets...** too …" (line 18). Row 31 updated. |
| 24, 25 | `design/design-themes-1.png`, `design-themes-video.mp4` (`design/themes.md:12-15`) | Steps 1-2 said only the theme in use opens and "To see all your themes, click the arrow next to the theme's name". The image and the video both show the full list (lightTheme, darkTheme, Create New Theme) as soon as the panel opens, with no arrow. That's right for 3.18.0: `themes_panel.dart:33` starts with `_folded = false`, and only picking a theme folds the list (`:36-42`). The arrow (**Show all themes**, `:219-226`) shows only on the folded row. | Page text: step 1 now says the panel lists your themes and opens the one in use below the list; step 2 says picking a theme folds the list and the arrow (**Show all themes**) brings it back. |
| 49 | `logic/logic-models-3.png` (`integrations/rest-api/index.md:141`) | The highlight marks **Select all**, **Collapse all** and **Expand all**, but the REST API step only said "untick the fields you don't need" (the models page names them). | Step 2 now adds: "The **Select all** checkbox ticks or clears them all, and the **Collapse all** and **Expand all** icons help with long answers." |

## Rows checked with no change needed

| Rank | File | Embedded at | Notes |
|---|---|---|---|
| 7 | `design/design-library-2.png` (684x876) | `design/library.md:58` | Packages (47), **Button** first and highlighted, then Icon/Floating/Popup Menu Button. Matches "`button` highlights Nowa's own **Button**". |
| 8 | `design/design-add-widgets-1.png` (1272x956) | `design/add-widgets.md:19` | Details card with preview, Button, Widget · Buttons, as step 3 says. |
| 13 | `ai/ai-modes-1.png` (676x524) | `ai/modes.md:21` | Menu descriptions match the table word for word. Locks on Thinking and Deep Thinking match the free-plan note (`:69`). |
| 14 | `ai/ai-index-1.png` (684x1312) | `ai/index.md:14` | Header, suggestions, chat field with one **Agent · Instant** chip, +, Supabase, Figma, Send. |
| 23 | `design/design-themes-2.png` (1440x1466) | `design/themes.md:62` | Edit "Primary" with reset icon, no back arrow, swatch at the bottom; HEX 6F4E37 and OP highlighted with the eyedropper. |
| 25 | `design-themes-video.mp4` (1280x760, 16.4 s) | `design/themes.md:59` | Themes icon (tooltip "Themes Ctrl 3"), Primary tile, popup with no back arrow, hue drag purple → teal → yellow → orange, the switch and button recolor, click outside. Matches steps 1-4. |
| 26 | `design-add-widgets-video.mp4` (960x760, 16.9 s) | `design/add-widgets.md:24` | Ctrl / Cmd + K and Enter badges, Button lands at the pointer, then Icon Button dragged in, with the board showing where it lands. Widgets/All chips, Packages group. |
| 27 | `design-select-and-edit-1.mp4` (440x560, 14.4 s) | `design/select-and-edit.md:50` | Stack outlined in purple, red guides with distances (79, 40), purple equal-gap labels, drop. Matches the table above it and "Snap, measure and align". |
| 28 | `design/design-library-1.png` (764x872) | `design/library.md:14` | Second sidebar icon highlighted; header, chips, Show packages, Project and Assets as the text lists. |
| 30 | `design/design-layout-1.png` (480x572) | `design/layout.md:55` | Stack/Row/Column buttons highlighted, Row on; no Padding row. |
| 32 | `design/design-components-2.png` (788x952) | `design/components.md:68` | Row menu (Insert Ctrl ⏎, Open ⏎, Rename F2, Delete, Show in code) matches the list under it. The page's example name stays ProductCard; the image shows DrinkCard, which the alt names. |
| 33 | `design/design-outline-2.png` (1600x1001) | `design/outline.md:16` | Outline open at top left, Boards chip reads **Boards** with the HomePage chip, as `editor-tour.md:28-29` says for a screen opened on its own. |
| 48 | `design/design-fonts-icons-1.png` (1360x1016) | `design/fonts-icons.md:20` | Import, Search with filter button, **Browse Google Fonts**, Roboto selected, fonts in their typefaces. |
| 52 | `ai/ai-context-1.png` (1600x1354) | `ai/context.md:33` | Palette hint "Search screens, components, files…", UPLOAD and FROM YOUR APP, key hints; + highlighted in the chat field. |
| 21 | `integrations/integrations-admob-1.png` (1600x560) | `integrations/admob.md:38` | Note "Add the App ID of each platform you publish to" matches the paragraph above it. |
| 22 | `code/code-limitations-1.png` (1456x1500) | `code/limitations.md:26` | "Unsupported mixin: RouteAware" and the 4-item list match the source. `AutomaticKeepAliveClientMixin` is ignored, not listed (`:963-968`), so the page's "other than … or `AutomaticKeepAliveClientMixin`" (`:44`) still holds. |
| 29 | `logic/logic-parameters-1.png` (1448x1184) | `logic/parameters.md:60` | SectionTitle copy with **Edit**, Title param field highlighted. |
| 34 | `code/code-files-1.png` (1040x780) | `code/files.md:33` | Add menu matches the table under it, entry for entry. |
| 49 | `logic/logic-models-3.png` (1600x1088) | `logic/models.md:56` | Matches step 3 exactly. (REST API spot fixed above.) |
| 50 | `code/code-code-mode-1.png` (1600x820) | `code/code-mode.md:18` | `<>` next to Run and Save, Files tree, `material_ui` import, Play · App preview. |
| 56 | `logic/logic-variables-1.png` (520x940) | `logic/variables.md:32` | Variables card for HomePage, `quantity` int, Default Value 1. |
| 59 | `integrations/integrations-stripe-1.png` (1600x1126) | `integrations/stripe.md:44` | Country Code US, One-Time selected, the "Connect to Supabase…" note quoted on the page. |
| 61 | `integrations/integrations-google-maps-1.png` (1600x692) | `integrations/google-maps.md:39` | Three key fields with the AIza placeholder. |
| 62 | `test/test-problems-1.png` (1100x1040) | `test/problems.md:16` | Console on Problems, From Nowa, Packages, Fix; counts 1 0 0 highlighted; status bar v3.18.0-95. |
| 63 | `test-instant-play-video.mp4` (740x924, 13.7 s) | `test/instant-play.md:21` | Hover title bar, **Play** tooltip, orange border, play controls (capturing scroll, share, reset zoom, stop, warning) as in the table, snack bar, Stop. No **?** button. |
| 64 | `reference/reference-forms-1.png` (504x1850) | `reference/widgets/forms.md:58` | Too short / Min 2 are values the user typed (defaults are "Too small", 6 per `form_validator.dart:42`, as the table says). The alt reports what's shown. |
| 65 | `reference/reference-lists-1.png` (504x1610) | `reference/widgets/lists.md:27` | Type on Builder, List Connect, Item Count 3, Placeholder, Separator None, scroll settings below. |

## Notes for the team

- The REST API page's running example is the catfact API, while the shared Select Data image (rank 49) shows a coffee
  order. The alt says so, and the dialog is the same, so I kept it. If someone retakes it from a real **Generate Model**
  run, a catfact answer would fit that page better.
- `design/components.md:75` quotes "Are you sure you want to delete ProductCard?", which matches the page's running
  example. The image shows a `DrinkCard`. That's not a contradiction, so I left it.

Nothing committed, no `yarn build`, no `git stash`.

**Images checked: 37 (33 PNGs, 4 videos). Fixed: 11 (6 alt texts, 3 moves, 2 page-text fixes, on 10 pages). Removed: 0.**
