# Screenshots still missing

The docs are complete without these: each page describes the feature as it works once its bug is fixed, or as it works
for the people who can reach it, and readers see no gap. This list says what to capture and where, so the work can
resume when the blocking bugs are fixed or the missing accounts or devices exist.

Product issue numbers (P…) refer to the issues report in the private repo `nowaproj/nowa`, branch
`claude/tender-pascal-quit5k`, folder `docs/platform_issues/` (`PROGRESS.md` there lists the fix PRs).

## How to add one

1. Take the capture as described in `_rewrite/CAPTURE.md` ("For each request": highlight `#F7A93A`, blur emails, names,
   usernames, avatars, keys and project refs, at most 1600 px wide) and save it as `static/img/docs/<section>/<id>.png`.
2. Add a row `| id | /img/docs/<section>/<id>.png | alt text | yes (<version>) |` to `_rewrite/captures/log.md`. Where
   the id already has a row (an old 3.13.0 capture), replace that row.
3. Where the page still has the invisible placeholder `{/* CAPTURE: id=<id> ... */}`, run
   `python3 -I _rewrite/captures/tools/embed.py` from the repo root: it swaps the placeholder for the image. Where it
   has none (marked "no placeholder" below), add `![alt text](/img/docs/<section>/<id>.png)` at the spot named. For a
   *re-take* of an image that's still embedded, overwrite the file, update the alt text and delete the placeholder
   under it by hand: `embed.py` would add the image a second time.
4. Run `python3 -I _rewrite/captures/tools/to-capture.py`, set the row's status to `captured` in
   `_rewrite/captures/requests/W*.md`, remove the row here, and make the text changes listed with it.

## Needs the owner's accounts or a device (3.18.0)

The account used for the phase 16 captures (Nowa 3.18.0) has no Firebase project, no linked Figma account, no domain,
no Xano account and no phone or emulator, so these wait for the owner. Each page reads complete without the image.
Where a row says "placeholder", an invisible `{/* CAPTURE: id=… what=… needs=… */}` comment marks the spot in the
page. Ranks are the rows of `_rewrite/p16/screenshots-to-retake.md` (status "noted for the team"). The old 3.13.0 rows
for these ids in `_rewrite/captures/log.md` are marked outdated, so `embed.py` leaves the placeholders alone.

| id | page and spot | what it shows | needs | set-up |
|---|---|---|---|---|
| ai-connectors-2 | `docs/ai/connectors.md` (rank 44), "Approve what a connector does", after the approval steps (placeholder; the 3.13 image showed the old Thinking process rows) | The **Approval Required** card for a Supabase connector tool: **Tool** `apply_migration` with its **Arguments**, **Deny** and **Approve** highlighted, under the 3.18 activity line | One **Agent** request with the Supabase connector on | A test Supabase project (not one with real users), connected in a demo project; ask for a small change such as adding a column, capture the card, then **Deny** |
| test-devices-1 | `docs/test/devices.md` (rank 17), "Run on a device", after step 6 (placeholder; the 3.13.0 image was taken off in phase 16) | The **Run on** menu in the desktop app: **Instant play** and **Embedded preview**, **Devices** with the running phone or emulator and its **Stop**, **Start an emulator**, the **Local cache** row hovered with **Clear the local cache** and **Re-download everything and run again**; above it the top bar's **Stop**, **Hot reload**, **Hot restart** and **Run target** | A phone or an emulator (the capture machine has the Linux desktop app, but no Flutter SDK, Android SDK or emulator) | Desktop app signed in, Flutter set up through **Local setup** (plus the Android toolchain and emulator, or Xcode for the iOS Simulator), a cloud project running on the device, the arrow next to **Run** clicked. **Run settings** shows only in local projects, so it isn't in this shot |
| integrations-firebase-firestore-3 | `docs/integrations/firebase/firestore.md` (rank 20), "Add collections and queries", after the numbered steps (placeholder) | The **Data** panel on the **Firestore** tab (Data icon highlighted): the search field, a collection under **Collections**, a query under **Queries**, and the **+** (**Add**) menu open with **New collection** and **New query** | A Firebase project | Signed-in cloud project connected to Firebase (**Project settings** → **Firebase** → **Continue with Google** → **Connect Apps**), a collection such as `orders` and a query added, **+** clicked |
| integrations-firebase-firestore-2 | `docs/integrations/firebase/firestore.md`, "Define your collections", after the numbered steps (placeholder) | The **Collections** editor for a collection such as `orders` with three or four fields of different types, one field selected with its **Edit** panel on the right (**Name**, **Type**, **Default Value**, **Is Final**, **Is Static**, **Remove**), and the **Firestore** tab on the left | A Firebase project | Firebase-connected project, a collection with a few fields added with **+ Field**, the collection clicked in the **Firestore** tab. The old file of this name (3.13.0, the hidden **Files** popup) isn't used: overwrite it |
| integrations-firebase-firestore-1 | `docs/integrations/firebase/firestore.md`, "Test a query", after the paragraph on security rules (placeholder; the 3.13.0 image, opened from the hidden **Files** panel under the old top bar and sidebar, was taken off in phase 16) | The **Queries** editor for a query such as `productsByPrice` (`collection('products')`, `where` price >= `minPrice`, `orderBy` price descending, `snapshots`) with the check mark at the lower right; **Test** with **Min Price** set, **Restart** and a **Preview** of two documents as JSON; **Params** on the right; the **Firestore** tab on the left | A Firebase project with a Firestore database and a few documents | Firebase-connected project, a `products` collection with two or three documents in the database, the query built and clicked in the **Firestore** tab, **Run Test** clicked. Give **Min Price** a value with a fraction, such as `20.5` (P158) |
| ai-connectors-1 | `docs/ai/connectors.md` (rank 53), "Connect Figma", after "Click the Figma icon again to open its menu" (placeholder) | The Figma menu above the chat field: **Connected**, **Auto-approve tools (all connectors)** and **Turn off MCP** | A linked Figma account (on the capture account, **Connected accounts** shows Figma with **Connect**) | Signed-in project, Figma linked (Figma icon in the chat field, or **Account settings** → **Account details** → **Connected accounts** → **Connect**), the Figma connector on, the Figma icon clicked again. Crop to the chat field and the menu; cover the Figma account name if it shows |
| integrations-firebase-connect-1 | `docs/integrations/firebase/connect.md` (rank 57), "Connect your project", the image after "Why step 8 matters" (*re-take*: still embedded, placeholder under it) | Same as today, taken in 3.18.0: the **Firebase** page after picking a project, the **Apps** list ("Android App / iOS App / Web App will be automatically created") and **Connect Apps**. Today's 3.13.0 image is right apart from the old font. Low priority | A Firebase project and a Google account that can manage it | Signed-in project with a **Bundle Identifier** set, **Project settings** → **Firebase** → **Continue with Google**, a project picked; capture before **Connect Apps** |
| integrations-firebase-connect-2 | `docs/integrations/firebase/connect.md` (rank 58), "The connected page", the image after the table (*re-take*: still embedded, placeholder under it) | Same as today, taken in 3.18.0: the whole connected **Firebase** page from **Project ID** and **Refresh/Update apps and config files** down to **Disconnect Project**, with **Authentication** and **Push Notifications (FCM)** on. Low priority | A Firebase project connected to the demo project | As the row above, then **Connect Apps**, **Authentication** and **Push Notifications (FCM)** on, one provider added. Blur the project ID |
| publish-web-2 | `docs/publish/web.md`, "Use your own domain" (placeholder) | The **DNS Records** page: **Pending**, **Verify** and the **Name** / **Type** / **Value** table with copy icons | A domain or subdomain the owner controls (don't click **Verify** with a domain you don't own) | Paid plan, the web app published, a custom domain set on it, **DNS** clicked |
| integrations-import-2 | `docs/integrations/rest-api/import.md`, "From Xano", after the second list of numbered steps (no placeholder) | The **Import From** dialog on **Xano**: **Select an API Group** with one group imported (check mark) and one not (**+**) | A Xano account and a Metadata API token | Data → **Api** tab → **+** (**Add collection**) → **Import from Xano**, a Xano token pasted, instance and workspace chosen |
| troubleshooting-known-issues-1 | `docs/troubleshooting/known-issues.md`, "Firestore queries can't be tested on Windows" (no placeholder) | The dimmed **Test** section with "Testing Firestore Queries isn't possible on Windows version" | The Windows desktop app and a Firebase project | Windows desktop app, a Firebase-connected project, a query opened from the **Firestore** tab |

## Blocked by product bugs

| id | page and spot | what it shows | set-up | blocked by | when it's fixed |
|---|---|---|---|---|---|
| integrations-supabase-backend-2 (optional re-take) | `docs/integrations/supabase/backend.md`, "Set up a backend that came with a project" (embedded) | **Backend ready** after one run that applies every migration | A project with two or more migration files, freshly connected to an empty Supabase project, **Set up** clicked once | B-1 and B-4 in `_rewrite/captures/phase13/b.md` (not in the issues report yet): the run stops after the first migration, so today's image is from a second run and reads "1 migrations applied." | Re-take it, and remove the paragraph "A backend with two or more migrations can stop after the first one" |

## Text to update when the fixes ship

Pages describe Nowa 3.18.0 as shipped, with a workaround where a bug gets in the way. When a fix is released, update
the sentence named here. The full list for every issue is the table "Docs to update after each fix" in the issues
report's `README.md`; the rows below are the notes added with the local and cloud capture sessions of 12 October 2026
that the pages still carry in 3.18.0.

| issue | pages and note to change |
|---|---|
| P158 (whole numbers dropped in a `double` test parameter) | `docs/integrations/firebase/firestore.md`, "Test a query" step 1 |
| P155 (reload soon after Connect Apps) | `docs/integrations/firebase/connect.md` paragraph after the steps ("Why step 8 matters"); `docs/troubleshooting/known-issues.md#firebase-reload-after-connect` |
| P151 (InvalidType in the status bar) | `docs/integrations/firebase/auth.md` step 2; `docs/troubleshooting/known-issues.md#invalid-type-in-status-bar` |
| Not in the report yet: B-1, B-2 and B-5 in `_rewrite/captures/phase13/b.md` (Set up Backend stops on the second migration, migration-history query on a new project, Stripe choices not kept) | `docs/integrations/supabase/backend.md` (the paragraph "A backend with two or more migrations can stop after the first one", the **Pull failed** paragraph); `docs/integrations/stripe.md` (step 3's **Country Code** note, "Nowa saves the purchase types, and the table and field choices below") |
