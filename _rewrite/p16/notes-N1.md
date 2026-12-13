# Phase 16, N1: spots that need the owner's accounts or a device

The owner's instruction: where a capture needs their own work (linking Firebase, Stripe or Figma, a real phone or
emulator), the docs keep their steps without the picture, and a note says where a screenshot or video is still needed.
This pass did that for the rows of `screenshots-to-retake.md` that need a service the capture account doesn't have or a
phone/emulator. Checking every row of that file found the same five that `capture-setup.md` lists: ranks 17, 20, 53, 57
and 58 (rows 5, 10, 19, 43, 44, 54 and 60 were left alone: another agent is capturing them; 51 is desktop-app only, 67
needs nothing). Nothing under `static/` was touched.

## The rows

Placeholders use the format `{/* CAPTURE: id=<image id> what=<what to show> needs=<…> */}`, on one line.

| Rank | Page | Image id | Note (page:line) | Status set | Page text changed |
|---|---|---|---|---|---|
| 17 | `docs/test/devices.md` ("Run on a device") | `test-devices-1` | `docs/test/devices.md:57`, after step 6 (where the 3.13.0 image was until G08 removed it). needs=phone or emulator (desktop app with Flutter set up) | noted for the team | None. The steps already read complete: step 4 names **Stop**, **Hot reload**, **Hot restart** and **Run target**; no "shown below", no reference to the removed image. |
| 20 | `docs/integrations/firebase/firestore.md` ("Add collections and queries") | `integrations-firebase-firestore-3` (new; image cell in the row set to `/img/docs/integrations/integrations-firebase-firestore-3.png`) | `docs/integrations/firebase/firestore.md:42`, after the numbered steps. needs=Firebase project | noted for the team | See the next two lines: same page. |
| 20 (same page) | `docs/integrations/firebase/firestore.md` ("Define your collections") | `integrations-firebase-firestore-2` (was in `MISSING-MEDIA.md` with no placeholder, blocked by P48, which 3.18.0 fixes) | `docs/integrations/firebase/firestore.md:56`, after the numbered steps. needs=Firebase project | (part of row 20) | None. |
| 20 (same page) | `docs/integrations/firebase/firestore.md` ("Test a query") | `integrations-firebase-firestore-1` | `docs/integrations/firebase/firestore.md:98`, in place of the image | (part of row 20) | **Removed the image** `![The Queries editor for a query named productsByPrice: …](/img/docs/integrations/integrations-firebase-firestore-1.png)`. It was a 3.13.0 capture showing the old top bar (gear, avatar), the old sidebar and the hidden **Files** panel with `queries.dart`, while the page says the editor opens from the **Firestore** tab. The text around it ("Click **Run Test**…", "The preview shows your documents as JSON…") reads complete without it. The file stays in `static/`, unused. |
| 53 | `docs/ai/connectors.md` ("Connect Figma") | `ai-connectors-1` | `docs/ai/connectors.md:73`, after "Click the Figma icon again to open its menu" (the placeholder was already there; rewritten in the format above with needs=linked Figma account) | noted for the team | None. The page has no Figma warning left (D31), and the steps name the menu's three items. Row's note "Waits for Figma linking to work" changed to say linking isn't blocked (D31) and the capture account has no Figma linked; page ref `:76` → `:73`. |
| 57 | `docs/integrations/firebase/connect.md` ("Connect your project") | `integrations-firebase-connect-1` | `docs/integrations/firebase/connect.md:48`, under the embedded image (re-take). needs=Firebase project and a Google account that can manage it | noted for the team (image kept: content right) | None. **Image kept**: a 3.13.0 crop of the Firebase page only, and every label in it is in 3.18.0 (`fb_apps.dart:92,138`; the back arrow is `FirebaseSettingHeader(onBack:)`, `firebase_settings.dart:68-69`). Only the font is old, so nothing contradicts the text. |
| 58 | `docs/integrations/firebase/connect.md` ("The connected page") | `integrations-firebase-connect-2` | `docs/integrations/firebase/connect.md:89`, under the embedded image (re-take). needs=Firebase project connected to the demo project | noted for the team (image kept: content right) | None. **Image kept** for the same reason: all its labels are in 3.18.0 (`connected_main_screen.dart`, `notification_settings.dart`, `fb_sha_keys_management.dart`). Row's page ref `:85` → `:87` (the image moved down two lines). |

## Other files changed

- **`_rewrite/MISSING-MEDIA.md`**
  - New section **"Needs the owner's accounts or a device (3.18.0)"** with columns id, page and spot, what it shows,
    needs, set-up. It holds the 7 spots above (4 new rows: `test-devices-1`, `integrations-firebase-firestore-3`,
    `integrations-firebase-connect-1`, `integrations-firebase-connect-2`; 3 moved from "Blocked by product bugs" and
    rewritten for 3.18.0: `ai-connectors-1`, `integrations-firebase-firestore-2`, `integrations-firebase-firestore-1`)
    and the 3 rows of the old "Blocked by a missing account or decision" section (`publish-web-2`,
    `integrations-import-2`, `troubleshooting-known-issues-1`), which fit the same heading. Their labels are still in
    3.18.0 (`dns_records.dart:116`, `xano_import_step_view.dart:245`, `queries_builder.dart:130`). Updated: the Xano
    set-up path (Data → **Api** tab → **+** (**Add collection**)) and the Windows row (dropped "needs the P48 fix" and
    "also blocked by P48").
  - **Removed** the old "Blocked by a missing account or decision" heading (merged). "Blocked by product bugs" keeps
    only `integrations-supabase-backend-2`; its quote now matches the page ("A backend with two or more migrations can
    stop after the first one"; the "In Nowa 3.13, …" wording is gone).
  - **"Text to update when the fixes ship"**: removed 7 rows whose text is gone from the pages: P117 (Figma, D31),
    P48/P49 (Firestore tab, G07), P156 (`add`/`doc`), P34 (expired sign-in now shows a message,
    `notifications.md:95`), P150 (`router.md` step 3, `#redirect-logic-plus` removed in G15), P152 (`devices.md` no
    longer has the refresh note), P153 (`supabase/connect.md` no longer has "Each Nowa project asks you to authorize
    once"). Kept P158, P155 (named the "Why step 8 matters" paragraph) and P151. The B row now lists B-1, B-2 and B-5
    with today's wording (B-3's "no dialog opens" is gone: the page says the "already set up" message shows). Intro:
    "Nowa 3.13.0" → "Nowa 3.18.0".
  - **"How to add one"**: step 2 says to replace an id's old 3.13.0 row; step 3 says a *re-take* of an embedded image
    is done by overwriting the file, updating the alt text and deleting the placeholder by hand.
  - None of its rows was retaken in phase 16 (none of its ids is **retaken** in `screenshots-to-retake.md`).
- **`_rewrite/captures/log.md`**: the `checked` cell of `test-devices-1`, `integrations-firebase-firestore-1`,
  `integrations-firebase-firestore-2`, `integrations-firebase-connect-1` and `integrations-firebase-connect-2` changed
  from `yes (3.13.0, macOS)` to `outdated: 3.13.0 capture (macOS), re-take for 3.18.0 (see _rewrite/MISSING-MEDIA.md)`.
  Why: `embed.py --dry-run` showed it would swap the new placeholders for those old files (putting the 3.13.0 images
  back, and adding the two kept Firebase images a second time). After the change it embeds 0 and lists all 8
  placeholders.
- **`_rewrite/p16/screenshots-to-retake.md`**: the status legend gained *noted for the team*; rows 17, 20, 53, 57 and
  58 set to it (row 20's cell also names the two other Firestore spots); row 20's image cell names the new file; row
  53's note and rows 53 and 58's line refs updated as above.

## For the team

- `_rewrite/captures/tools/to-capture.py` reads the older `| state: … | show: …` fields, so if `to-capture.md` is
  regenerated, these 7 placeholders appear with an empty description. Their full description is in `MISSING-MEDIA.md`.
  I didn't regenerate it.
- Rank 17: the Linux desktop app here could show the device controls with the computer itself as the device, once
  Flutter and Linux's build packages are installed (about 10 GB). The page is about phones and emulators, so the row
  still asks for one.
- `git status` also lists 11 changed files under `static/img/` (old docs' images, smaller). They aren't from this pass.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems 0.
- The four pages compile with the repo's `@mdx-js/mdx` and `remark-gfm` (heading `{#id}` anchors stripped first, as
  Docusaurus does; the committed versions need the same).
- `node scripts/check-videos.mjs`: 31 embeds, 27 files, passed.
- `python3 -I _rewrite/captures/tools/embed.py --dry-run`: embedded 0, placeholders left 8.
- No commit, no `yarn build`, no `git stash`.

## Counts

- Rows handled: 5 (ranks 17, 20, 53, 57, 58), all set to "noted for the team".
- Placeholders: 7 on 4 pages (6 new, 1 rewritten).
- Images taken off a page: 1 (`integrations-firebase-firestore-1`). Images kept: 2 (ranks 57, 58).
- Page prose changed: none.
- `MISSING-MEDIA.md`: 10 rows under the new heading (4 new, 6 moved and updated); 7 "Text to update" rows removed, 2
  updated.
- `log.md` cells changed: 5.
