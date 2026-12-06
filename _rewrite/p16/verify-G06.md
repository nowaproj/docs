# Phase 16 verify log: G06 (Data: REST API, Supabase, constants)

Verifier for the 10 G06 pages: `docs/integrations/constants.md`, `index.md`, `show-data.md`, `rest-api/index.md`,
`rest-api/import.md`, `supabase/connect.md`, `auth.md`, `database.md`, `storage.md`, `backend.md`. The writer's edits
sit in the WIP commits, so I diffed against `origin/main`. Code refs are relative to `/home/user/nowa-3180`
(3.18.0, `e649485ea`).

## What I checked

Every changed line, against the code:

| Area | Pages and lines | Result | 3.18.0 ref |
|---|---|---|---|
| Data panel and its tabs | `index.md:18,31,67`, `show-data.md:14-16,31`, `rest-api/index.md:32,37`, `import.md:14`, `connect.md:36,70`, `auth.md:16` and every "**Supabase** tab" | true. Side bar item **Data** (`database.svg`); tabs **Api**, then the plugin tabs **Firestore** and **Supabase**; reopens on the last tab. Firestore tab has queries, so "a query from the **Firestore** tab" is right | `lib/project/panels/data_panel.dart:14-35`; `nowa_ui/side_bar/side_bar.dart:114,124`; `data/firebase/firebase_plugin.dart:38-44`; `data/supabase/supabase_plugin.dart:24`; `nowa_ui/firestore/firestore_panel.dart:83-89,144-145` |
| Settings path | `constants.md:14`, `index.md:67` | true: avatar at the bottom of the left sidebar opens **Project settings** (shortcut shown), **Account settings**, **Log out**; Ctrl/Cmd + , opens it; **Constants** is under **General**; dialog titled **Settings** | `nowa_ui/side_bar/side_bar.dart:179-186,449-497`; `lib/setup_general_actions.dart:49`; `core/settings/constants_settings.dart:19`; `nowa_ui/settings/project_settings.dart:24` |
| Non-text constants | `constants.md:22` | true: constants added on the page are `String`; any other type reads and writes as code (`26.0`, `Color(...)`), invalid code is refused with an error under the field | `core/.../package_config/app_constants_service.dart:17-81`; `core/fields/nowa_fields.dart:1264-1310` |
| Add Missing Dependencies on drag | `index.md:48` | true: a drop from the Library checks the dropped tree and opens the dialog (**Add**, **Cancel**). "Then places the widget" correctly dropped (a dragged widget is already placed) | `designer/.../designer_board_controller.dart:296-305`; `core/dependency_system/missing_dependency_dialog.dart:55-100` |
| Api tab labels | `rest-api/index.md:33,43,73,109,112,127`, `import.md:15,88` | true: **+** tooltip **Add collection** → **New collection**, **Import from Swagger/Postman/Xano**; collection hover: gear **Collection settings**, **+** **Add request** → **New request**, **Import from curl**; request hover **Run request** (opens test view with auto-run); right-click **Rename** / **Remove**; **Search...** matches a collection's name (shows all its requests) or a request's name or endpoint | `nowa_ui/api_collections/api_collections_panel.dart:163-345`; `data/api/views/api_outline/api_outline.dart:65-100,171-191`; `nowa_ui/components/nsearch_field.dart:18` |
| Suggested names selected | `rest-api/index.md:34,74` | true: both dialogs select the suggested name; **Create New Collection** still shows **Class name** and **Path**, **Submit**; request dialog **Create** | `core/file_system/widgets/file_name_text_field.dart:98-99,182,209`; `data/api/views/widgets/api_request_dialogs.dart:24-26,80-81`; `create_collection_dialog.dart:60,87` |
| x-www-form-urlencoded | `rest-api/index.md:86` | true: plain text field, hint `key1=value1&key2=value2` | `data/.../api_request_body/api_request_body.dart:40,44-61` |
| Board never sends requests | `show-data.md:72` | true: in designer mode a Future/Stream expression is mocked before it runs; a request without a model gets a mocked `Response` | `core/interpreter/block_tree.dart:871-877`; `core/interpreter/mock.dart:305-312`; `core/interpreter/scope.dart:200` |
| Nowa AI tries requests, writes code (3.17.4) | `rest-api/index.md:171`, `import.md:97` | true in the client: the API instructions say to try every request with `http_request` before writing it with the `http` package and to build models from the real body; chat step "Calling …"; the old collection-writing tool is gone, so the code doesn't appear in the **Api** tab (which lists `ApiCollection` classes). "Public internet only" is server-side: see below | `ai/tools/instruction_tools.dart:67-91`; `ai/ui/chat_response_mapper.dart:779,1104-1115`; `data/api/views/api_outline/api_outline.dart:136-150` |
| Supabase tab states | `connect.md:36-41,70-71,146` | true: "Supabase isn’t connected" with **Connect** and **Use API keys**; "Couldn’t connect to Supabase" with the error, **Try again**, **Use API keys**; **Use API keys** pushes the keys page headed **Supabase Setup** (**API Url**, **Key**, **Connect**) | `nowa_ui/supabase/supabase_panel.dart:88-118`; `data/supabase/ui/sb_panel.dart:57-74,99-116`; `supabase_manager.dart:176-201`; `sb_setup/sb_keys_setup.dart:78,92,118`; `sb_setup/sb_app_bar.dart:34` |
| Use API keys vs Use Keys | `connect.md:23,71,85,125,145`, `backend.md:18,47`, `database.md:83` | true as written: the tab's button is **Use API keys**; **Change API keys** opens the old page whose buttons are still **Connect** and **Use Keys** | `supabase_panel.dart:92`; `sb_setup/sb_oauth_setup.dart:69-75` |
| Groups, badges, Run, Add query | `connect.md:101-118`, `auth.md:16,24,45-50,105`, `database.md:82,109,120,124,162-167`, `storage.md:68` | true: groups **Auth** (subtitle **Not signed in** / **Testing as** + email or id), **Queries**, **Storage**, **RPC**, **Edge functions**, each hidden when empty or filtered out; search by function name; badges only on queries (SELECT, INSERT, UPDATE, DELETE, STREAM, upper-cased); hover **Run** opens the test panel and runs; right-click **Rename** / **Remove**; **+** tooltip **Add query** opens **Add Supabase Function**; empty state "No queries yet" + **Add query**. Auth group only catches `.auth.s…` calls, so a password reset doesn't show | `supabase_panel.dart:121-262`; `sb_panel.dart:58-70,139-175`; `nowa_ui/data_sources/data_tab.dart:280`; `supabase_manager.dart:265-302`; `sb_add_function_dialog.dart:26,76-86` |
| More menu | `connect.md:120-132`, `auth.md:35`, `database.md:22,28,78,84,128`, `storage.md:20`, `backend.md:24,45-55,65` | true: tooltip **More**, ⋯ icon; **Open Supabase**, **Tables**, **Change API keys**, **Pull backend files**, **Set up backend** (only when the project has migration files: read on project open, on pull and on connect), divider, **Disconnect** | `supabase_panel.dart:208-238`; `data/supabase/supabase_plugin.dart:27-35`; `migrations/sb_backend_bundle_service.dart:63-78` |
| Set up backend later | `backend.md:45,47` | true: with nothing pending it shows "This project's backend is already set up."; on a **Use API keys** connection it opens the authorization first and returns, so you click **Set up backend** again | `sb_panel.dart:233-243`; `migrations/sb_backend_setup_flow.dart:19-36`; `sb_oauth_setup.dart:164-170` |
| Create Project spinner | `connect.md:60` | true: **Create Project** has `loading`, NButton draws a spinner, no "Creating..." text | `sb_setup/project_selection_dialog.dart:410-414`; `nowa_ui/components/nbutton.dart:194-196` |
| Authorization reuse | `connect.md:43` | neutral wording is true either way: `_start` lists organizations first and only opens the browser step when that fails | `sb_setup/sb_oauth_setup.dart:116-138` |
| No organizations row | `connect.md:141` | true: exact text; shown in the error dialog with **Close** | `supabase_oauth_manager.dart:8-11,78-94`; `sb_oauth_setup.dart:121-122,228-245` |
| Create/Update templates | `database.md:105` | true that only filled fields are sent and that an update can't set a column to empty; one wording fix (below) | `templates/template_source_generator.dart:67-91` |
| Template names | `database.md:99` | true: operation + table name in PascalCase, non-identifier characters dropped | `templates/supabase_template_manager.dart:16-22` |
| Removed lines | `backend.md:45` (reopen workaround), `:57` ("In Nowa 3.13"), `index.md:48` (Hot Fix after drag), `connect.md` old panel images | right to remove: the bundle is read on project open; no version numbers | `supabase_plugin.dart:27-35` |

Then I read every page top to bottom against 3.18.0. Spot checks that still hold (not changed by the writer):
Constants page labels and **Submit** / **Reset** icons, integration constant labels, **Custom Expression...**;
**Authentication Template**, **Enabled**, **Managed by Firebase**, **Admob Banner**, **RevenueCat Paywall**, **Google
Maps**; Data Builder **Source** / **Query** / **API** rows and **Select Supabase Functions** (`'Select $title'`,
`data/common/data_link_menu.dart:73`); **Add Wrapper**; JSON editor ⋮ menu (**Wrap**, **Compress**, **Prettify**,
copy) and **Valid JSON** / **Invalid JSON** (`core/model_generator/json_editor.dart:139-191`); **Edit collection
details** fields and **Add header**; test view (**Test**, **Run Test**, **Back to Request**, **Auth token value**,
**Upload File**); model labels (**Generate Model**, **Generate from Schema**, **Select Model**, **Return as Response
Object**); **Import From** dialog, OR line, cURL dialog (**Function Name**, **cURL Command**, **Invalid curl**);
collection delete text `Are you sure you want to delete "<file>"?` (`core/file_system/actions/file_actions.dart:151-152`);
Supabase connect flow strings (**Waiting for Authorization...**, **Projects in**, **Change organization**,
**Unavailable**, **Select**, "Connecting to …", "Authorization timed out. Please try again.", "Anon key not found for
project …", "Error fetching tables: …"); template dialog, test panel, RLS and **Edit Code** strings; storage templates;
pull and setup dialog titles and buttons; **Hot Fix** under **Dependencies**; chat-field Supabase icon; board **Play** /
**Stop**. A sweep of all 344 bold labels on the 10 pages against the 3.18.0 sources left only labels that come from
Supabase, Xano, Postman or Google Cloud, from parameter names, or from composed strings.

User constraints: edits are in place (no appended notes, no duplicate sections); no "now/new", bug-fix or version
wording in added lines; voice matches the pages; every page uses "left sidebar"; old anchors kept
(`connect.md#find-your-way-around-the-panel`, `database.md#rpc-and-other-functions`). Word counts against `origin/main`
after my fixes: `constants.md` 735 → 779, `index.md` 1230 → 1225, `show-data.md` 1055 → 1071, `rest-api/index.md`
2797 → 2826, `rest-api/import.md` 1293 → 1316, `supabase/connect.md` 2229 → 2217, `supabase/auth.md` 1678 → 1633,
`supabase/database.md` 2618 → 2636, `supabase/storage.md` 1554 → 1562, `supabase/backend.md` 1326 → 1305. The growth
is the longer settings path and the AI/constants facts; nothing to cut without losing a fact.

Checks (from `/home/user/docs`): `python3 -I _rewrite/tools/site-checks.py`: problems: 0. `node scripts/check-videos.mjs`:
31 embeds, 27 MP4 files validated (the embed count moves with other groups' pages; G06 pages' video embeds are
unchanged). `python3 -I _rewrite/tools/audience-check.py <10 pages>`: 21 hits, all `SupabaseService`, `TodosModel`
and template function names that were already on these lines before; nothing new.

## Changes I made

| Page | Change | Reason | Code ref |
|---|---|---|---|
| `supabase/database.md:105` | `~` "send only the fields you fill in, so Supabase fills in the rest itself, such as the automatic `id`…" → "send only the fields you fill in. On a new row, Supabase fills in the rest itself, such as the automatic `id`, the creation time or the owner, and an update leaves the other columns as they are." | For **Update Record** the unsent columns aren't filled in by Supabase; they keep their values. The old wording applied the insert behaviour to both | `templates/template_source_generator.dart:72,85` (`.update(...removeWhere(null))`) |
| `rest-api/index.md:171` | `~` "Nowa AI can only call APIs on the public internet" → "can only try APIs on the public internet" | The limit is on the test request Nowa AI sends while it works, not on the code it writes; "call" read as if your app couldn't reach a private API | changelog 3.17.4 (`docs/new/change-log.md:54`); server-side `http_request` tool |
| `supabase/auth.md:52` | `−` image `/img/docs/integrations/integrations-supabase-auth-1.png` and its alt text | It shows the old Supabase panel (lightning side bar icon, **Generate a Query**, AUTH badges) and highlights "Authentication / Testing as:", the exact labels the updated text replaces with **Auth** / **Testing as**. Same reason the writer removed the two old panel images on `connect.md`; P16-WRITE says to remove an image the text update makes wrong. The file stays in `static/`; it's used nowhere else | `nowa_ui/supabase/supabase_panel.dart:166-171,252-258` |

## Screenshots to retake

The writer's list stands. One update: `supabase/auth.md` (after step 6 of "Test sign-up and sign-in") now has no image.
A new capture would show the Data panel's **Supabase** tab with **Auth** reading "Testing as docs.tester@example.com",
`signIn` selected, and the **Testing signIn** panel with **Testing values** and **Run**.

## What I couldn't confirm in the code

1. **Nowa AI's test requests reach public addresses only** (`rest-api/index.md:171`). The `http_request` tool runs on
   the server (the client only maps its chat step), so the limit comes from the 3.17.4 changelog alone. Kept, since
   server-side facts are known only from the changelog (P16-BRIEF), and it explains why a local or private API can't be
   tried.
2. **One Supabase authorization for every Nowa project** (`connect.md:43`, 3-17#9). Server-side. The writer's neutral
   sentence is true either way.
3. **`schema_migrations_pkey` stop after the first migration** (`backend.md:57`). The client code that applies migrations
   is unchanged since 3.13 apart from the setup-flow gate (`git diff 3cb32031c..e649485ea -- packages/data/lib/src/supabase/migrations/`),
   and the error comes from Supabase's side, so whether it still happens can't be read from the code. Kept without the
   version, as the writer did.

## Open questions

1. **Product issue, not docs:** on a **Use API keys** connection, **More** → **Set up backend** opens the authorization
   dialog; if you cancel it, Nowa shows "This project's backend is already set up." because `offerSetupIfPending`
   returns the dialog's `false` (`migrations/sb_backend_setup_flow.dart:26-29`, `ui/sb_panel.dart:237-241`). The docs
   don't describe cancelling, so nothing to change; worth a line in `_rewrite/product-issues.md`.
2. **Product inconsistency:** the tab's button is **Use API keys**, but **Change API keys** opens a page whose button is
   still **Use Keys** (`sb_setup/sb_oauth_setup.dart:69-75`). The docs name both as shown; if the app is aligned later,
   `connect.md:125` needs one word changed.
3. `index.md:74` tip ("paste a cURL command … 'Add a request for this and show the results in a list on the home
   screen'") is still roughly true after 3.17.4 (Nowa AI tries it and writes code), so I left it, as the register says.
   If the orchestrator wants it aligned with the REST page, the same prompt without "a request" works.
4. Links from `show-data.md:74`, `auth.md:69` and `database.md:179` read "Play your app on the board" and point at
   `test/instant-play.md`, which G08 retitled "Play your app instantly". The link resolves and the page still covers
   board Play; aligning the link text is optional and not a G06 change line.

Fixes per page: `supabase/database.md` 1, `rest-api/index.md` 1, `supabase/auth.md` 1, `constants.md` 0, `index.md` 0,
`show-data.md` 0, `rest-api/import.md` 0, `supabase/connect.md` 0, `supabase/storage.md` 0, `supabase/backend.md` 0.
