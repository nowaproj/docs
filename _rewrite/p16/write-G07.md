# Phase 16 writer log: G07 (Firebase, payments, ads, maps, sign-in, deep links)

Pages: `docs/integrations/admob.md`, `deep-links.md`, `firebase/auth.md`, `firebase/connect.md`, `firebase/firestore.md`,
`firebase/notifications.md`, `google-maps.md`, `google-sign-in.md`, `revenuecat.md`, `stripe.md`. Every fact below was
checked in `/home/user/nowa-3180`. No new pages, no moved pages, no headings renamed except the one noted (anchor kept).

Checks: `site-checks.py` 0 problems; `check-videos.mjs` passes (28 embeds); `audience-check.py` on my 10 pages: 41 hits
before and 41 after (all UI-visible Circuit function and service names, R3; no new developer-only details).

## Plan rows

| Row | Page | Done | How, page:line | 3.18.0 ref |
|---|---|---|---|---|
| 3-16#10 settings moved | admob, deep-links, google-maps, google-sign-in, revenuecat, stripe, firebase/connect | done | updated: "Open the account menu (your avatar at the bottom of the left side bar) and click **Project settings**, or press Ctrl/Cmd + ,": `admob.md:32`, `deep-links.md:19`, `google-maps.md:33`, `google-sign-in.md:29`, `revenuecat.md:37`, `stripe.md:29`, `firebase/connect.md:33`. "**Settings** → **Integrations** → **Firebase**" paths kept: the dialog is still titled **Settings** with an **Integrations** section | `nowa_ui/side_bar/side_bar.dart:480-498`; `nowa_ui/settings/project_settings.dart:24`; `core/settings/project_settings_mapper.dart:30-34` |
| 3-14-0#97 banner size | admob | done | updated `admob.md:43`: lands at 320 × 50, Google's standard banner (the "set **W** to 320" advice removed) | `core/widgets_to_add/widgets_to_add.dart:877-881` |
| 3-14-1-to-3-15-0#12 + 3-16#22 App IDs | admob | done | updated `admob.md:34` (paste the App ID of each platform you publish to), `:36` (an empty App ID means no app on that platform; with neither, **Problems** lists `"Android App ID" or "iOS App ID" is required by AdMob but not set.` and **Fix** opens the AdMob page), `:48` (**AdMob Android setup** / **AdMob IOS setup** = that platform has no App ID; leave it if you don't publish there), `:81` (publish checklist) | `admob_package_config.dart:16-51,281-345`; `package_config_service.dart:424-450`; `nowa_ui/problems/problems.dart:403-410` |
| 3-14-0#32 no `open.my.app` | deep-links | done | updated table `deep-links.md:35` (`myapp://products/12`); removed the "Write your links with `open.my.app`" bullet | `app_links_package_config.dart:10-15,86-94` |
| 3-14-0#33 scheme reaches Android | deep-links | done | removed the ":::note Save Host too, so Android gets your scheme" | `package_config_service.dart:85-92` |
| 3-14-0#34 deep links + Google sign-in | deep-links, google-sign-in | done | removed the H2 "Use deep links with Google Sign-In" (problem, AI merge workaround, "Nowa can undo the merge"); one bullet in "Things to know" `deep-links.md:42` says both work together, with `<Anchor id="with-google-sign-in" />` so the old anchor still resolves. Removed the two "read Use deep links with Google Sign-In" pointers in `google-sign-in.md` (after the field table, and in "When Firebase manages Google sign-in" `:47`) | `core/file_system/templates/ios/info_plist_template.dart:66-90` |
| 3-14-0#10 `deleteAccount()` | firebase/auth | done | added a row to the function table `auth.md:59`; a **Delete account** row in the email-flow table `:97`; the store-rules sentence `:47` now points to `deleteAccount()` (App Store and Google Play); the **Delete Account Preview** buttons in "Test sign-in in Nowa" `:105` | `data/firebase/auth/fb_auth_blocks.dart:471-530`; `fb_auth_manager.dart:42,140` |
| 3-14-0#11 Google provider compiles | firebase/auth | done | removed the ":::note In Nowa 3.13, the **Google** provider writes `signInWithGoogle()` for an older version…" | `fb_auth_manager.dart:65` (`google_sign_in ^7.2.0`) |
| 3-14-0#12 Authentication off removes all | firebase/auth | done | rewrote "Turn Authentication off" `auth.md:141`: removes every function in the table, switches providers off, takes the sign-in packages out; AI/code-mode workaround for `sendPasswordResetEmail()` removed | `fb_auth_manager.dart:135-158` |
| 3-14-0#70 no "Exception: " | firebase/auth | done | `auth.md:45` "Must Enable Google Authentication on Firebase" | `core/utils.dart:110-126` |
| 3-14-1-to-3-15-0#18 SHA format | firebase/auth | done | `auth.md:133`: leave out `SHA1:`; colons and spaces don't matter; Nowa tells SHA-1 from SHA-256 by length; otherwise "Enter a SHA-1 (40 hex digits) or SHA-256 (64 hex digits) fingerprint." | `data/firebase/models/sha_key.dart:21-34`; `fb_sha_keys_management.dart:46-52` |
| 3-14-0#14 Connect Apps retry | firebase/connect | done | `connect.md:55`: banner "Could not create the Firebase apps:" + Firebase's reason; fix the cause, click **Connect Apps** again (back-arrow workaround removed). No time limit or quota text added (claims list #5) | `fb_apps.dart:150-162,198-249` |
| 3-14-0#15 Bundle ID as typed | firebase/connect | done | `connect.md:15`: lowercase warning removed; "registers your Android and iOS apps in Firebase under this ID" | `firebase_api_service.dart:100-103` |
| 3-14-0#16 reload after Connect Apps | firebase/connect | done (wording) | `connect.md:44`: "in Nowa 3.13" dropped; step 8 kept. No unsaved-changes warning documented | no save in `firebase_manager.dart`, no `beforeunload` guard |
| 3-14-0#9 + 3-16#14 Firestore tab | firebase/firestore, firebase/connect | done | `firestore.md`: section "Add collections and queries in Nowa 3.13" rewritten as "## Add collections and queries {#add-collections-and-queries}" `:33-44` (Data panel → **Firestore** tab; **+** (**Add**) → **New collection** / **New query**; **Add collection** when empty; name, **Add** / **Create**; click to open the editor; **Add sub-collection**; right-click → **Remove**; "Firebase isn't connected" → **Open Firebase settings**; "Couldn't load Firestore" → same button, then refresh). Removed the 3.13 bullet in Before you start, the AI workaround, the "what works today" bullets, `:54` pointer, the `add`/`doc` "can't be built" text `:78`, "If the builder then looks empty" `:80`, the "refresh after reopening" notes `:61`, `:110`, `:115`. Editors now open by clicking in the tab `:48`, `:58`. Description and keywords updated (gone labels **Add Main Collection**, **Add New Query** removed). `connect.md:66` points to the tab | `nowa_ui/firestore/firestore_panel.dart:83-240`; `data/firebase/firestore/widgets/firestore_tab.dart:40-51,87-110,166-195`; `firestore_outline_tile.dart:20-68` (dialog: **Add**); `firestore_outline.dart:38-70` (dialog: **Create**); `firebase_manager.dart:63-66` (lists load on open); commits `e02a2dfb7` (add/doc), `92bcc4758` (params) |
| 3-14-0#13 expired sign-in on test send | firebase/notifications | done | the :::warning (Nowa disconnects Firebase, turn things back on) replaced by one paragraph `notifications.md:95`: "Your Google sign-in expired. Sign in again to send a test notification.", the page shows **Continue with Google**, sign in and send again, project stays connected | `notification_settings.dart:183-189`; `firebase_manager.dart:176-179`; `firebase_settings.dart:42-47` |
| 3-14-0#24 `restorePurchases` | revenuecat | done | `revenuecat.md:106-114`: three steps (`fetchOfferings`, `purchasePackage`, `restorePurchases`), "the fourth one, `configureRevenuecat`"; the AI prompt now names `restorePurchases` | `revenuecat_package_config.dart:116-123` |
| 3-14-0#21 cancel works | stripe | done | removed "In Nowa 3.13 it fails" from the method table `stripe.md:153` and the whole "`cancelSubscription()` always fails" row in Fix common problems | `stripe_edge_functions.dart:660-680` |
| 3-14-0#22 deploy reports errors | stripe | done | `stripe.md:111`: "If a step fails, deploying stops there and its error shows in red under the button"; `:124` dashboard check kept as "To double-check" | `stripe_supabase_service.dart:23-28,231-262,385-439`; `stripe_settings.dart:614-628` |
| 3-14-0#23 Google Pay follows the key | stripe | done | `stripe.md:75`: the publishable key picks the environment (`pk_test_` test, `pk_live_` real payments once Google approves); AI switch prompt, code link and "deploying puts it back to test" removed. Go live step 4 `:162`: once Google approves, the live publishable key switches Google Pay to production. **No Environment setting documented** (claims list #2) | `stripe_supabase_service.dart:855-862`; `stripe_settings.dart:339` (only a **Google Pay** switch) |

## Found while reading

- `firebase/notifications.md:31`: the iPhone row said background modes reach `Info.plist` only at the next rebuild, with a
  "toggle an unused iOS permission" workaround. In 3.18.0, turning on FCM patches `UIBackgroundModes` (`fetch`,
  `remote-notification`) in at once (`package_config_service.dart:116-178`, `firebase_package_config.dart:54`, P65
  `3776a9211`). Row now: "Nowa adds the background settings iOS needs to receive notifications."
- Version wording removed where the fact is still true in 3.18.0: `notifications.md:68` (Stripe deploy rewrites the
  entitlements file, `stripe_manager.dart:102-117`); `stripe.md:106` (zero-decimal currencies still ×100,
  `stripe_edge_functions.dart:124,302`); `stripe.md:178` (Stripe clean-up only after a deploy this session,
  `stripe_package_config.dart:82-88`); `firestore.md:88` (a whole number for a `double` test parameter is still
  dropped; `query_test_provider.dart` unchanged); `auth.md:28,67` (Phone's iOS URL scheme still comes only with the
  `google_sign_in` package, `google_sign_in_package_config.dart:57-79`).
- `auth.md:105`: "In Instant Play (**Play**)" → "When you try a screen with [**Play**](../../test/instant-play.md)"
  (decision 2).
- `deep-links.md:3` description: "send people straight to the right screen" → "then add the logic that takes people to
  the right screen", so it can't read as Nowa opening the right screen itself (decision 7; Flutter's deep-link handling
  is still off and Nowa adds no handler, `app_links_package_config.dart:17-27`). The "Handle the link in your app"
  section is unchanged.
- `admob.md`: image `integrations-admob-1.png` removed. Its header note says to add a key for both platforms, which
  now contradicts the page; no release-notes image replaces it. See Screenshots to retake.

## Screenshots to retake

- `admob.md` (removed, re-add after retake): `/img/docs/integrations/integrations-admob-1.png`, AdMob page in Project
  settings. The description now reads "Add your AdMob App IDs to show ads in your app. … Add the App ID of each platform
  you publish to…", and the settings dialog has the 3.16+ look.
- `firebase/connect.md`: `integrations-firebase-connect-1.png` and `integrations-firebase-connect-2.png`: content still
  right, but the settings dialog chrome is the 3.16+ one. Low priority.
- `stripe.md`: `integrations-stripe-1.png`, `integrations-stripe-2.png`: same, content still right. Low priority.
- `google-maps.md`: `integrations-google-maps-1.png`: same. Low priority.
- `firebase/firestore.md`: no image of the **Firestore** tab exists (the 3.16.1 Data panel image shows the **Api** tab).
  A crop of Data → **Firestore** with the **+** menu open (**New collection**, **New query**) would help the new section.

## For other groups (exact text and place)

- **G15** `troubleshooting/known-issues.md:32-37` (`#firebase-on-windows`): the anchor
  `firestore.md#add-collections-and-queries` still exists; change the link text "Add collections and queries in Nowa
  3.13" and the "once the query editor works again" route: the query editor works, so "In another version of Nowa"
  can say: open the same project in the web app or the macOS desktop app, open the query from Data → **Firestore**,
  and use **Test**. `#firebase-reload-after-connect` (:112-114): drop "In Nowa 3.13", still true.
  `#stripe-cancel-subscription` (:124-126): delete (row 3-14-0#21).
- **G01** `guides/data-and-state-tips.md:62`: replace with "- **Firestore:** open the query from the **Firestore** tab
  of the **Data** panel and click **Run Test** in the **Queries** editor. Testing isn't possible in the Windows desktop
  app. See [Test a query](../integrations/firebase/firestore.md#test-a-query)."
- **G01** `guides/ship-tips.md:67`: replace "Google Pay is switched from Google's test environment to the real one (ask
  Nowa AI … ). Do that after your last **Deploy Configuration**, because each deploy puts Google Pay's test setting
  back." with "Google Pay switches to Google's real environment with your live publishable key, once Google has approved
  your app." and "with your real ad unit IDs and both App IDs" with "with your real ad unit IDs and an App ID for each
  platform you ship".
- **G14** `reference/widgets/index.md:131` (Admob Banner row) says "your App IDs in **Settings** (**AdMob**, under
  **Integrations**)": still true, no change needed.

## For G11 (`code/generated-code.md`)

- Firestore (`:355`): drop "Adding them in Nowa 3.13…"; collections and queries are added in Data → **Firestore**
  (`firestore_tab.dart:166-195`); the tab follows `collections.dart` and `queries.dart`, so code edits show up without
  a refresh (`firestore_tab.dart:87-110`).
- Stripe (`:409`): `PaymentSheetGooglePay(… testEnv: AppConstants.stripePublishableKey.startsWith('pk_test_'))`
  (`stripe_supabase_service.dart:855-862`). A service generated before 3.14 still has `testEnv: true` until the next
  **Deploy Configuration** regenerates `StripePaymentService`.
- Deep links (`:497`, `:508`, `:513`): Android intent filter is `<data android:scheme="…" />` with no host; saving any
  field rewrites every platform file it applies to; `Info.plist` merges all `CFBundleURLTypes` snippets into one array
  (`info_plist_template.dart:66-90`).
- Firebase (`:346`): Phone's `app-…` URL scheme comes from the `google_sign_in` package config's computed token, so it's
  written only while `google_sign_in` is installed (`google_sign_in_package_config.dart:57-79`).
- Push notifications: `firebase_messaging` patches `UIBackgroundModes` (`fetch`, `remote-notification`) into
  `Info.plist` when it's added (`package_config_service.dart:158-178`, `firebase_package_config.dart:54`).
- RevenueCat: `restorePurchases()` returns `CustomerInfo?` (null on failure); `revenuecat_service.dart` is generated
  only on package add (`GenerationTrigger.onPackageAdd`, `revenuecat_package_config.dart:56-61`), so projects that
  turned RevenueCat on before 3.14 lack it until RevenueCat is turned off and on.

## Open questions

1. **Old projects and redeploys.** Projects that deployed Stripe before 3.14 keep the broken `stripe-cancel-subscription`
   function and `testEnv: true` until they click **Deploy Configuration** again; RevenueCat projects from before 3.14
   lack `restorePurchases` until RevenueCat is turned off and on. Rule 3 keeps version talk off the pages, so I didn't
   add this. If the orchestrator wants it, the least intrusive place is `stripe.md:128` ("After any change … click
   **Deploy Configuration** again"), e.g. "…, and once after Nowa updates its payment functions".
2. `auth.md:38` and known issue `#invalid-type-in-status-bar` ("Unsupported operation: Unsupported invalid type" after
   turning on Authentication) aren't in any register and can't be reproduced from code alone; kept as is.
