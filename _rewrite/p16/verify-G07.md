# Phase 16 verify log: G07 (Firebase, payments, ads, maps, sign-in, deep links)

Verifier for the 10 G07 pages: `docs/integrations/admob.md`, `deep-links.md`, `google-maps.md`, `google-sign-in.md`,
`revenuecat.md`, `stripe.md`, `firebase/auth.md`, `firebase/connect.md`, `firebase/firestore.md`, `firebase/notifications.md`.
The writer's edits are in WIP commit `a68cfa6`, so I diffed against `origin/main`. Code refs are in `/home/user/nowa-3180`.

## What I checked

Every changed line, against the code:

| Area | Lines | Result | 3.18.0 ref |
|---|---|---|---|
| Settings path (7 pages) | "Open the account menu (your avatar at the bottom of the left side bar) and click **Project settings**, or press Ctrl/Cmd + ," | true. The dialog is titled **Settings** with **General** / **Integrations** sections and pages **AdMob**, **Deep Links**, **Google Maps**, **Google Sign-In**, **RevenueCat**, **Stripe**, **Firebase**, **Project Details** | `nowa_ui/side_bar/side_bar.dart:480-497`; `nowa_ui/settings/project_settings.dart:23`; `core/settings/project_settings_mapper.dart:30-34`; `*_package_config.dart` `displayName` |
| Firestore tab | `firestore.md:33-42,48,58` | all true. **Data** panel = `database.svg` side bar icon; tab **Firestore**; tree groups **Collections** / **Queries**; search field; **+** tooltip **Add** → **New collection** / **New query**; empty state "No collections yet" + **Add collection**; dialogs **Add** (collection) and **Create** (query); row hover **+** tooltip **Add sub-collection**; right-click **Remove**; "Firebase isn’t connected" / "Couldn’t load Firestore" with **Open Firebase settings**; the failed message is "The collections and queries files weren’t found. Refresh the apps and config files in the Firebase settings."; clicking a row opens the **Collections** / **Queries** editor | `nowa_ui/firestore/firestore_panel.dart:80-240`; `data/firebase/firestore/widgets/firestore_tab.dart:40-51,86-110,141-195`; `firestore_outline_tile.dart:20-66`; `firestore_outline.dart:36-70`; `lib/project/panels/data_panel.dart`; `data/firebase/firebase_plugin.dart:38-44,64-71`; `nowa_ui/side_bar/side_bar.dart:114,124` |
| Firestore removals | 3.13 workaround, `add`/`doc` "can't be built", "builder looks empty", "refresh after reopening" ×3 | removals right: `add`/`doc` fixed (`e02a2dfb7`), param click fixed (`92bcc4758`), both ancestors of `e649485ea`; lists load on open (`firebase_manager.dart:63-66` `lookupFiles`) | as listed |
| Firestore kept | `firestore.md:88` whole number for a `double` test parameter dropped | still true: `query_test_provider.dart` only changed an import since 3.13 | `git diff 3cb32031c e649485ea` |
| Data Builder picker | **Select Firestore Query** | true (`'Select $title'`, title **Firestore Query**) | `data/common/data_link_menu.dart:73`; `data/firebase/firebase_field.dart:76` |
| Connect error | `connect.md:55` "Could not create the Firebase apps:" + Firebase's reason; retry with **Connect Apps** | true; retry reuses apps already made (`??=`) | `data/firebase/setup/views/fb_apps.dart:150-162,193-245` |
| Bundle ID | `connect.md:15` Android and iOS registered under this ID | true (`bundleId: packageName`, as typed; older re-cased apps still matched) | `firebase_api_service.dart:100-103`; `fb_apps.dart:176-181` |
| Reload after Connect Apps | `connect.md:44` "in Nowa 3.13" dropped | still true: no save in `createSetup` | `firebase_manager.dart:88-102` |
| `deleteAccount()` | `auth.md:47,59,97,105` | true: added with **Authentication**; true when deleted, false when nobody is signed in or `requires-recent-login`, other errors go to onError; **Delete Account Preview** with **Test account deleted**, **Test recent sign-in needed**, **Test error deleting** | `data/firebase/auth/fb_auth_blocks.dart:471-530`; `fb_auth_manager.dart:33-42` |
| Authentication off | `auth.md:141` removes every function, providers off, sign-in packages out | true | `fb_auth_manager.dart:132-158` |
| Google error text | `auth.md:45` "Must Enable Google Authentication on Firebase" (red) | true: snackbar strips "Exception: " | `fb_auth_manager.dart:60,124`; `auth_management_view.dart:99-101`; `core/utils.dart:110-128` |
| SHA fingerprints | `auth.md:133` | true: colons/whitespace ignored, 40 hex = SHA-1, 64 = SHA-256, else "Enter a SHA-1 (40 hex digits) or SHA-256 (64 hex digits) fingerprint." | `data/firebase/models/sha_key.dart:21-34`; `fb_sha_keys_management.dart:46-52` |
| Test send, expired sign-in | `notifications.md:95` | true: snackbar text exact; only the Google token is dropped, the page falls back to the sign-in view (**Continue with Google**), the project stays connected | `notification_settings.dart:183-189`; `firebase_manager.dart:176-179`; `firebase_settings.dart:42-47` |
| iOS background modes | `notifications.md:31` | true: adding `firebase_messaging` patches `UIBackgroundModes` (`fetch`, `remote-notification`) into `Info.plist` | `firebase_package_config.dart:54`; `package_config_service.dart:158-178,344` |
| Stripe entitlements | `notifications.md:68` | still true: deploy writes `Runner.entitlements` with only Apple Pay | `stripe_manager.dart:102-117` |
| AdMob App IDs | `admob.md:34,36,48,81` | true. Problems text exact: `"Android App ID" or "iOS App ID" is required by AdMob but not set.`; its **Fix** button (shown when `onFixWithContext` is set) opens the **AdMob** page; field help "Needed to run the app on Android/iOS. Leave it empty if you only publish to iOS/Android."; **No API Keys** / **AdMob setup** / **AdMob Android setup** / **AdMob IOS setup** | `admob_package_config.dart:11-51,272-345`; `package_config_service.dart:424-450`; `core/panels/problems_panel.dart:264`; `nowa_ui/problems/problems.dart:403-410` |
| AdMob banner | `admob.md:43` 320 × 50 | true | `core/widgets_to_add/widgets_to_add.dart:878-881` |
| Deep links | `deep-links.md:3,35,42`, removals | true: Android intent filter has only `android:scheme` (so `myapp://products/12` works on both); scheme saved to iOS and Android tokens together; `Info.plist` merges all `CFBundleURLTypes` (Deep Links, Google Sign-In, Firebase Phone) into one array; no handler code anywhere (`app_links` only in its package config), Flutter deep linking stays off | `app_links_package_config.dart:7-94`; `info_plist_template.dart:66-90`; `google_sign_in_package_config.dart:57-92` |
| Google Sign-In | `google-sign-in.md` removed pointers | right; **Managed by Firebase** text and **Open Firebase Settings** unchanged and true | `google_sign_in_package_config.dart:97-160` |
| RevenueCat | `revenuecat.md:106-114` | true: `fetchOfferings`, `purchasePackage`, `restorePurchases`, `configureRevenuecat` in `RevenuecatService` | `revenuecat_package_config.dart:56-123` |
| Stripe Google Pay | `stripe.md:75,162` | true: `testEnv: AppConstants.stripePublishableKey.startsWith('pk_test_')`; the only setting is the **Google Pay** switch (no Environment setting) | `stripe_supabase_service.dart:849-862`; `stripe_settings.dart:339-340` |
| Stripe deploy errors | `stripe.md:111,124` | true: every migration / function / secret call throws on failure, deploy stops, error shows in red under the button, "Deployed successfully!" only without an error | `stripe_supabase_service.dart:231-262,385-439`; `stripe_settings.dart:600-643` |
| `cancelSubscription()` | `stripe.md:153`, "Fix common problems" row removed | true: 3.13 deployed `.order('created_at', ascending: false)` (invalid TypeScript), 3.18 deploys `{ ascending: false }` | `stripe_edge_functions.dart:659` in both trees |
| Stripe kept | `stripe.md:106` ×100 for zero-decimal currencies; `:178` clean-up only after a deploy this session | still true | `stripe_edge_functions.dart:124,302`; `stripe_package_config.dart:65-89`; `stripe_supabase_service.dart:920-926` |

Then read all 10 pages top to bottom against 3.18.0 (labels in Circuit, Problems, the Firebase connected page, **Save now** /
**All changes saved**, **Navigate** in the Problems menu, the Run on targets, the Library, Constants and Deployment pages).

Constraints: no version numbers, "now/new/improved" or bug-fix talk left on the pages (grep for `Nowa 3.`, `currently`,
`no longer`, `until a fix`, `Instant Play`, `gear`, `top bar`); no duplicate sections; edits in place. Word counts vs
`origin/main`: admob 1245 → 1254, deep-links 934 → 659, auth 2302 → 2284, connect 1717 → 1656, firestore 2311 → 1898,
notifications 1516 → 1417, google-maps 1034 → 1044, google-sign-in 928 → 879, revenuecat 2003 → 2061, stripe 2887 → 2810.
`audience-check.py` on the 10 pages: 45 hits on `origin/main`, 41 now. The only added hits are `deleteAccount()` ×3, a
Circuit function name in the same table as the others (R3). `site-checks.py`: 0 problems. `check-videos.mjs`: 32 embeds pass.
Old anchors: `deep-links.md#with-google-sign-in` kept with `<Anchor>` (global in `src/theme/MDXComponents.js`), and
`firestore.md#add-collections-and-queries` kept. Every inbound `#anchor` to a G07 page resolves.

## Changes I made

| Page:line | Change | Why | Code ref |
|---|---|---|---|
| `deep-links.md:48` | ~ "An older project that uses Navigator shows **Enable GoRouter** in the **Router** panel, which lists deep linking as built in for GoRouter and "Not supported out of the box" for Navigator. See [Switch an older project to GoRouter]…" → "Older projects that use the Navigator have no route paths for a link to point to: see [Older projects that use the Navigator](../logic/router.md#switch-an-older-project-to-gorouter)." | Found while reading; the plan (3-16#17) didn't list this page. The **Router** side bar panel is gone. The only way to open the router editor (and the **Enable GoRouter** migration screen) is the **Open Router Editor** button in **Route Settings**, which Navigator projects don't show. So users can't reach **Enable GoRouter**. The `router.md` writer already rewrote that section the same way, and the link keeps its anchor. | `nowa_ui/side_bar/side_bar.dart:107-125` (no Router); `core/editors/router_editor/router_editor_actions.dart:12-37` (only caller: `designer/details/route_details.dart:133`); `route_details.dart:116` (`if (!isGoRouter) return SizedBox.shrink()`) |
| `stripe.md:128` | + "Do the same if you set up Stripe a while ago, so your project gets the latest payment code." | Writer's open question 1, confirmed. `StripePaymentService` (with the Google Pay `testEnv` line) and the Supabase functions (with `stripe-cancel-subscription`) are only rewritten by **Deploy Configuration**. `saveConfiguration()` also regenerates them but has no caller, and no migration touches them. So a project deployed with the old code keeps `testEnv: true` and the broken cancel function until it deploys again. | `stripe_supabase_service.dart:366-439` (`deploy()` → `_updateServiceClass()`, `_deploySubscriptionFlow()`); `stripe_settings.dart:637` (only `deploy()` caller); 3.13 `stripe_supabase_service.dart:850` `testEnv: true` |
| `revenuecat.md:112` | + "Don't see `restorePurchases`? Your project turned RevenueCat on a while ago: [turn RevenueCat off](#turn-revenuecat-off) and on again, then paste your keys again." | Writer's open question 1, confirmed. `revenuecat_service.dart` is written only when the package is added (`GenerationTrigger.onPackageAdd`). Turning RevenueCat off deletes it (`deleteOnRemove` defaults to true), and turning it on writes it again with `restorePurchases`. Turning it on also resets every key to empty (`setupPackage` → `AppConstantsService.update(key, '')`), hence "paste your keys again". The link goes to the section that says to remove paywalls and `RevenuecatService` steps first. | `revenuecat_package_config.dart:56-62`; `package_config/package_config.dart:214-226`; `package_config/generated_file.dart:25-52`; `package_config_service.dart:115-151,183-198`; `app_constants_service.dart:45-53` |

No other changes: every other line the writer changed is true in 3.18.0.

## Couldn't confirm

- `auth.md:38` and known issue `#invalid-type-in-status-bar`: the status-bar error "Unsupported operation: Unsupported
  invalid type" after turning on **Authentication** can't be reproduced from the code. **No issues detected** is still the
  Problems empty state (`nowa_ui/problems/problems.dart:282`). The line is hedged ("may"). Kept, as the writer did.
- Whether Circuit nodes that call `RevenuecatService` relink by themselves after a quick off-and-on. The new RevenueCat
  sentence therefore points to "Turn RevenueCat off", which says to remove them first.

## Open questions

1. **`deleteAccount()` in older Firebase projects** (same kind as the Stripe/RevenueCat question, not added). `connectAuth()`
   returns early when **Authentication** is already on, and nothing else adds `deleteAccount` (`fb_auth_manager.dart:33-42`;
   only caller of `DeleteAccountFunc` is line 42). Projects that turned Authentication on before it existed lack it until
   **Authentication** is turned off and on. That also removes every sign-in function and provider
   (`fb_auth_manager.dart:132-158`), so their buttons need rewiring and providers adding again. This is heavier than for
   RevenueCat, so I left it out. If wanted, one sentence after the function table in `auth.md` (after line 67): "Don't see
   `deleteAccount()`? Your project turned **Authentication** on a while ago: [turn it off](#turn-authentication-off) and on
   again, then add your providers again."
2. **For G11:** re-enabling RevenueCat empties its keys in `AppConstants` (`package_config_service.dart:148-151`). Other
   integrations with Dart-only tokens behave the same way, such as Stripe's publishable key and merchant fields and
   Google Sign-In's **Web Client ID**. Worth a line in `generated-code.md` if it covers turning integrations off and on.
3. The writer's notes for G01, G11 and G15 still stand (known issues `#firebase-on-windows`, `#firebase-reload-after-connect`,
   `#stripe-cancel-subscription`; `ship-tips.md:67`; `data-and-state-tips.md:62`). I checked them against the code above
   and they're accurate.

## Fixes per page

deep-links.md 1 · stripe.md 1 · revenuecat.md 1 · admob.md 0 · google-maps.md 0 · google-sign-in.md 0 ·
firebase/auth.md 0 · firebase/connect.md 0 · firebase/firestore.md 0 · firebase/notifications.md 0
