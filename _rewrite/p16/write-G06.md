# Phase 16 writer log: G06 (Data: REST API, Supabase, constants)

Pages: `docs/integrations/constants.md`, `index.md`, `show-data.md`, `rest-api/index.md`, `rest-api/import.md`,
`supabase/connect.md`, `auth.md`, `database.md`, `storage.md`, `backend.md`. Every label below was checked in
`/home/user/nowa-3180` (paths relative to it). Line numbers are the pages as they are now.

Wording used throughout: **Data** in the left sidebar, then the **Api** / **Supabase** tab (first mention per page
"the **Supabase** tab of the **Data** panel", later "the **Supabase** tab"); the ⋯ menu as **More** (⋯) on first
mention, then **More**.

## Plan rows

| Page | Row | Done | How, page:line |
|---|---|---|---|
| `constants.md` | 3-16#10 | yes | updated :14: account menu (avatar at the bottom of the left sidebar) → **Project settings**, or Ctrl/Cmd + , (`nowa_ui/lib/src/side_bar/side_bar.dart:483-496`) |
| `constants.md` | 3-17#36 | yes | updated :22: "Every constant holds text" → constants you add hold text; one holding a number, `true`/`false` or a color shows its value as code (`26.0`) and takes a new value the same way (`core/.../package_config/app_constants_service.dart:45-82`) |
| `index.md` | 3-14-0#30 | yes | updated :48: **Add Missing Dependencies** also opens after a drag onto a screen; removed the "doesn't ask / Hot Fix" sentence (`designer/.../designer_board_controller.dart:296-305`) |
| `index.md` | 3-16#10 | yes | updated :67 (settings path) |
| `index.md` | 3-16#12 | yes | updated :18 (Start here: **Supabase** / **Api** tab of the **Data** panel), :31, :67 ("their own tabs in the **Data** panel"), keyword :5 |
| `index.md` | 3-17#39 | checked, no change | tip :73 still true (Nowa AI tries the request and writes it in code); register says it stays |
| `rest-api/index.md` | 3-14-0#64 | yes | updated :33 (**Add collection**, **New collection**), :73 (**Add request**, **New request**) |
| `rest-api/index.md` | 3-14-0#72 | yes | updated :34, :74: dropped "delete the suggested name", the name is selected so typing replaces it (`core/.../file_name_text_field.dart:99`, `data/.../api_request_dialogs.dart:26`) |
| `rest-api/index.md` | 3-14-0#74 | yes | updated :86: x-www-form-urlencoded is plain text, like `key1=value1&key2=value2` (`.../api_request_body.dart:40`) |
| `rest-api/index.md` | 3-16#15 | yes | updated :32-35 (Data → Api tab, "appears in the tab"), :37 image replaced (below), :43 gear named **Collection settings**, :109 "**Api** tab", :112 search also finds collections by name (`data/.../api_outline.dart:171-191`), :127 **Run request**; keywords :5 |
| `rest-api/index.md` | 3-17#39 | yes | rewrote tip :171: Nowa AI tries the real request first, writes code and model to fit, only public addresses, the request goes into code not the **Api** tab; link to the cURL import (`ai/.../instruction_tools.dart:66-90`, `chat_response_mapper.dart:1104-1115`) |
| `rest-api/import.md` | 3-14-0#64 | yes | updated :15 (**Add collection**), :88 (**Add request**) |
| `rest-api/import.md` | 3-17#39 | yes | rewrote tip :97: Nowa AI writes the request as code; to have it in the **Api** tab, import it with the steps above |
| `rest-api/import.md` | (3-16#12/15) | yes | updated :14, :88 (Data → Api tab) |
| `show-data.md` | 3-14-0#73 | yes | updated :72: the board never sends API requests, so designing can't change live data; a request with a Model shows placeholders (`core/.../interpreter/mock.dart:305-311`) |
| `show-data.md` | 3-16#12 | yes | updated :14-16 (Api / Supabase / Firestore tab), :31 |
| `supabase/auth.md` | 3-16#13 | yes | updated :16 (**Auth** group of the **Supabase** tab), :24 and :50 (**Not signed in**, **Testing as** without colon), :35 (**More** → **Open Supabase**), :45, :47-48, :105 (no AUTH badge any more; "the tab"); keyword :5 |
| `supabase/backend.md` | 3-14-0#19 | yes | updated :45: removed "after you reopen the project it's missing until..." (bundle read on open, `data/.../supabase_plugin.dart:27-34`) |
| `supabase/backend.md` | 3-16#13 | yes | updated :5, :18, :22, :24, :36, :45, :47, :51, :55, :57, :65: **More** menu, **Pull backend files**, **Set up backend**, **Use API keys** |
| `supabase/backend.md` | 3-17#9 | checked, no change | disconnect section :63-72 stays as is (no server revoke in 3.18) |
| `supabase/connect.md` | 3-16#13 | yes | :3, :5 description/keywords; :23 **Use API keys**; :31, :85, :125 **Change API keys**; :37 and :70 Data → **Supabase** tab; :71 **Use API keys** opens **Supabase Setup**; :41 "the tab lists"; removed the old unconnected-panel image (was :43); :101-130 section rewritten for the Supabase tab, heading "Find your way around the Supabase tab" with the old anchor `{#find-your-way-around-the-panel}` kept: search, groups **Auth** / **Queries** / **Storage** / **RPC** / **Edge functions**, **+** (**Add query**), badges only on queries, **Run** on hover, **Rename** / **Remove**, **More** menu with **Set up backend** (`nowa_ui/lib/src/supabase/supabase_panel.dart:95-262`); removed the old connected-panel image; :132 and :145 **More**; added row :146 "Couldn't connect to Supabase" (**Try again**, **Use API keys**) (`supabase_panel.dart:108-117`, `supabase_manager.dart:176-201`) |
| `supabase/connect.md` | 3-17#9 | yes, neutral | :43 "Each Nowa project asks you to authorize once..." → "Once you've authorized Nowa, **Connect** skips the browser step..." (true whether or not one authorization covers every project; see open question 1) |
| `supabase/database.md` | 3-14-1-to-3-15-0#20 | yes | rewrote :105: **Create Record** / **Update Record** send only the fields you fill in, so Supabase fills `id`, creation time, owner; **Update Record** can't clear a column, ask Nowa AI (`data/.../template_source_generator.dart`, `.removeWhere((key, value) => value == null)`) |
| `supabase/database.md` | 3-16#13 | yes | :5 keywords; :22, :28, :83, :128 **More** menu; :78 **Pull backend files**; :82 **+** (**Add query**) next to the search field; :83 **Use API keys**; :109 "show up in the **Supabase** tab" (no badge promise); :120 "**Supabase** tab"; :162-167 heading "RPC and edge functions" with old anchor `{#rpc-and-other-functions}` kept, "Two groups", **Edge functions** |
| `supabase/database.md` | 3-16#16 | yes | added :124: point at a function in the tab and click **Run** to open the test panel and run it at once (`supabase_panel.dart:192-200`, `data/.../ui/sb_panel.dart:61`) |
| `supabase/storage.md` | 3-16#13 | yes | :20 **More** → **Open Supabase**; :68 **+** (**Add query**) |

## Found while reading

- Gone labels for my pages (`gone-labels.tsv` L11 **Generate a Query**, L12 **Not logged in**): both fixed in the 3-16#13 rows.

- `connect.md:60`: **Create Project** no longer reads **Creating...**; the button shows a spinner (`data/.../sb_setup/project_selection_dialog.dart:410-414`, `nowa_ui/.../nbutton.dart:195-197`). Now "The button spins while...".
- `connect.md:141`: added the row "No organizations found. Please create a Supabase organization first." (register 3-14-0#20, optional; `supabase_oauth_manager.dart:7-11`). A new Supabase account without an organization hits it on the first **Connect**.
- `connect.md:125`: **Change API keys** opens a page that still says **Use Keys** (`sb_setup/sb_oauth_setup.dart:69-75`), while the tab's own button is **Use API keys**. Both written as the UI shows them.
- `backend.md:45`: "If nothing is left to apply, no dialog opens" → Nowa says "This project's backend is already set up." (`ui/sb_panel.dart:236-240`).
- `backend.md:57`: dropped "In Nowa 3.13," (no version numbers). See open question 2.
- `database.md:99`: template function names: each word of the table name is capitalized (`shop_items` gives `getAllShopItems`), not only the first letter (`templates/supabase_template_manager.dart:16-22`).
- `rest-api/index.md:43`: named the gear **Collection settings** (its tooltip).
- `show-data.md:16`: "a query from the **Firestore** tab", parallel to the two lines above.
- Checked and still right: Constants page labels (**Custom Constants**, **Add custom constant**, **Submit**, **Confirm**, **Cancel**, **Remove**, **Constants updated** / **Open Constants**, **Custom Expression...**, **Add Custom Expression**, **Eval**); **API Collection...** in the Library's **Add** menu (`lib/project/panels/files_panel/add_lib_menu.dart:86`); **Edit collection details** fields; the request panel and test view labels; JSON editor (**Valid JSON**, **Wrap**, **Compress**, **Prettify**); the **Import From** dialog (the OR line is still there); every import and cURL error string; Xano step labels; the Supabase test panel, RLS and Edit Code strings; template dialog strings; backend pull/setup dialog strings; **Add Missing Dependencies** dialog; Data Builder labels; Circuit labels used on these pages.

## Media

- `rest-api/index.md:37`: replaced `/img/docs/integrations/integrations-rest-api-1.png` (old **Collections** panel with the **Add Collection** menu) with `/img/whats_new/3.16.1-data-panel.png` (Data panel on the Api tab, search and **+**, **Run request**), new alt text.
- `connect.md`: removed `/img/docs/integrations/integrations-supabase-connect-1.png` and `-connect-2.png`; both showed the old Supabase panel, which the rewritten text contradicts (lightning-bolt sidebar icon, **Use Keys**, **Generate a Query**, **Authentication**, AUTH/STORAGE badges, the ⋮ menu). No release-notes image shows the Supabase tab. Neither file is used on any other page.

## Screenshots to retake

| Page | Image | What's different now |
|---|---|---|
| `supabase/connect.md` (after step 5 of "Connect with your Supabase account", where `-connect-1` was) | new capture | Data panel open on the **Supabase** tab, not connected: "Supabase isn't connected" with **Connect** and **Use API keys**, the Data icon highlighted. |
| `supabase/connect.md#find-your-way-around-the-panel` (where `-connect-2` was) | new capture | Supabase tab connected: search field and **+** (**Add query**), **Auth** reading "Testing as …", **Queries** with SELECT badges, **Storage** (no badges), a function hovered showing **Run**, and the **More** (⋯) menu open: **Open Supabase**, **Tables**, **Change API keys**, **Pull backend files**, (**Set up backend** when the project has migrations), **Disconnect**. |
| `supabase/auth.md:52` | `/img/docs/integrations/integrations-supabase-auth-1.png` | Left part shows the old Supabase panel (lightning sidebar icon, **Generate a Query**, highlighted "Authentication / Testing as:", AUTH badges). Now the Data panel's Supabase tab: **Auth**, "Testing as" with no colon, no AUTH badges. The test panel half is still right. |
| `constants.md:37` | `/img/docs/integrations/integrations-constants-1.png` | The settings list shows **Packages** under **General**; that page is gone in 3.18.0. |
| `index.md:69` | `/img/docs/integrations/integrations-index-1.png` | Same: **General** lists **Packages**, which is gone. The highlighted **Integrations** list is still right. |
| `rest-api/index.md:37` (optional) | `/img/whats_new/3.16.1-data-panel.png` now | Fine as is. A capture of the Api tab's **Add collection** menu (**New collection**, **Import from Swagger**, **Import from Postman**, **Import from Xano**) would match step 2 better, as the old image did. |

## For other groups (exact text and place)

- **G01** `guides/complete-app.md:149`: wrong since 3.14.1 (3-14-1-to-3-15-0#20). Replace "The templates send every field, even empty ones, so on a table that fills in columns such as `id` by itself, the Nowa AI way is often simpler." with "The create and update templates send only the fields you fill in, so Supabase fills in columns such as `id` by itself." (or delete the sentence).
- **G01** `guides/complete-app.md:43` "in the **Supabase** panel" → "in the **Supabase** tab of the **Data** panel"; `:55` "click ⋮ in the **Supabase** panel, then **Tables**" → "click **More** (⋯) in the **Supabase** tab, then **Tables**"; `:63` "In the **Supabase** panel, click `signUp` under **Authentication**." → "In the **Supabase** tab, click `signUp` under **Auth**."; `:97` "In the **Supabase** panel, click **+** next to **Generate a Query**, then **Query Templates**." → "In the **Supabase** tab, click **+** (**Add query**), then **Query Templates**."
- **G01** `guides/ship-tips.md:43` "**Pull Backend Files**, in the **Supabase** panel's ⋮ menu," → "**Pull backend files**, in the **More** menu (⋯) of the **Supabase** tab,".
- **G01** `guides/data-and-state-tips.md:60` "click a function in the **Supabase** panel" → "click a function in the **Supabase** tab of the **Data** panel".
- **G02** `ai/connectors.md:25` "**Use Keys**" → "**Use API keys**"; `:52` "from the Supabase panel or the Supabase icon" → "from the **Supabase** tab of the **Data** panel or the Supabase icon".
- **G07** `integrations/stripe.md:13` "**Use Keys** isn't enough" → "**Use API keys** isn't enough".
- **G14** `reference/glossary.md:18` (Api panel) and `:142` ("Connect it from the **Supabase** panel") are on G14's plan (3-16#12): use "the **Api** tab of the **Data** panel" / "the **Supabase** tab of the **Data** panel".
- **G15** `troubleshooting/known-issues.md:122` "connected Supabase with **Use Keys**" → "**Use API keys**"; "in the Supabase panel, click ⋮ → **Change API Keys** → **Connect**" → "in the **Supabase** tab, click **More** (⋯) → **Change API keys** → **Connect**".

## For G11 (`code/generated-code.md`)

- `:285`: the **Supabase** tab (not panel) sorts `SupabaseService` functions into **Auth** (was **Authentication**), **Queries**, **Storage**, **RPC** and **Edge functions** (was **Other Functions**); rules unchanged (`data/.../supabase_manager.dart:265-302`). "doesn't show in the panel" → "in the tab". Only queries get a badge (SELECT, INSERT, UPDATE, DELETE, STREAM).
- `:298` "**Pull Backend Files**, in the panel's ⋮ menu" → "**Pull backend files**, in the tab's **More** menu (⋯)"; `:304` "**Set up Backend**" → "**Set up backend**".
- Create/Update templates: `.insert(data.toJson()..removeWhere((key, value) => value == null))`, same for `.update` (3.14.1), so null fields are left out and a generated update can't set a column to null.
- Template function names: operation + the table name in PascalCase with non-identifier characters dropped (`user_profiles` → `getAllUserProfiles`) (`templates/supabase_template_manager.dart:16-22`).
- Constants that aren't `String` (a `double`, `bool`, `Color` in `AppConstants`) are read and written as Dart code on the Constants page; an invalid value throws "This isn't a valid value. Use a number like 26.0, true or false, or code like Color(0xFF1F9D4E)." and isn't saved (`app_constants_service.dart:45-82`).
- Nowa AI writes API calls with the `http` package after trying them with its `http_request` tool; it no longer creates `.api.dart` collections (`ai/.../instruction_tools.dart:66-90`).

## Open questions

1. `connect.md:43` (3-17#9): the changelog (3.17.0) and PR #3760's description say the server now reuses one Supabase authorization across all of a user's Nowa projects; the 3.18 client still sends the project ID and can't show it. I reworded to "Once you've authorized Nowa, **Connect** skips the browser step and shows your Supabase projects right away", which is true either way. If someone confirms it live with a second project, it could say so outright ("One authorization covers all your Nowa projects").
2. `backend.md:57`: the `schema_migrations_pkey` duplicate-key stop was documented for 3.13. The client code that applies migrations is unchanged in the range (`migrations/sb_backend_bundle_service.dart` not touched), and no changelog entry mentions a fix, so I kept the workaround without the version. Delete the paragraph if it no longer happens.
3. Settings sentence: decision 3 writes "left side bar"; I wrote "left sidebar" to match the 26 other uses in the docs and the "Click **Data** in the left sidebar" steps on the same pages. Normalize across groups if needed.

## Checks

- `python3 -I _rewrite/tools/site-checks.py`: problems: 0.
- `node scripts/check-videos.mjs`: 31 embeds, 27 MP4 files validated.
- `python3 -I _rewrite/tools/audience-check.py <my pages>`: 21 hits, the same 21 as before my edits (all `SupabaseService`, `TodosModel` and the template function names already there). Nothing new.

## Words (git diff --word-diff=porcelain, lines starting + / -; page words before → after)

| Page | + | - | words |
|---|---|---|---|
| `constants.md` | 7 | 6 | 735 → 779 |
| `index.md` | 17 | 16 | 1230 → 1225 |
| `show-data.md` | 7 | 7 | 1055 → 1071 |
| `rest-api/index.md` | 35 | 37 | 2797 → 2826 |
| `rest-api/import.md` | 13 | 13 | 1293 → 1316 |
| `supabase/connect.md` | 46 | 46 | 2229 → 2217 |
| `supabase/auth.md` | 17 | 16 | 1678 → 1683 |
| `supabase/database.md` | 34 | 28 | 2618 → 2623 |
| `supabase/storage.md` | 6 | 4 | 1554 → 1562 |
| `supabase/backend.md` | 25 | 25 | 1326 → 1305 |
