---
title: Test and ship with confidence
description: Use Play, Instant play, Run and real devices at the right moments, keep Problems clear, back up your work, keep big boards fast and work through a publish checklist.
sidebar_label: Test and ship tips
keywords: [testing, publish checklist, release checklist, launch, backup, Git, performance, big boards, Problems, instant play, run, device, bundle identifier, signing key, Google Play, web]
---

Shipping is calmer when you test in the right place at the right time and always have a way back to a good version. These tips cover both, plus a checklist for the day you publish, so you don't forget a step.

## Test in the right place

Each way of testing answers a different question, from "does this screen look right?" to "does my app really work on a phone?".

| Test with | When | What you get |
|---|---|---|
| **Play** ([Play your app instantly](../test/instant-play.md)) | While you design | An instant tap-through of one screen on the board. Close to the real app, not exact. |
| **Instant play** ([Play the whole app](../test/instant-play.md#instant-play)) | While you build a flow | Your whole app in place of the board, with no build, so you can go from screen to screen. Close to the real app, not exact. |
| **Run** ([Run your app](../test/run.md)) | Before you share or publish | Your real app in a phone frame, updated on every save. |
| A phone or emulator ([Run on a device or emulator](../test/devices.md), desktop app) | Before you publish | The real app on the device. In a cloud project, **Open on mobile** shows a QR code for your phone. |
| **Share preview** or **Share** ([Share your app](../test/share.md)) | When you want feedback | A link for others to try your app: **Share preview** while you play a screen, or **Share** in Instant play. Cloud projects only. |

If **Play** or **Instant play** disagrees with **Run**, **Run** is right. Both show placeholders for maps and paywalls (the screens that ask people to pay) and simulate Firebase sign-in. Try ads and payments on a device or an emulator.

- **Start a flow at its first screen.** When you play a screen that has a route (an address in your app), Play starts your app's navigation at that screen, so moving to the next screens works.
- **Share the whole app.** A link from a played screen ends with `?screen=` and opens on that screen. Delete that part and the preview starts the app from the beginning.
- **Try the unhappy paths:** a wrong password, a failed request, an empty list. Your users will hit them, so it's better that you do first.

## Keep Problems clear

- The red number in the status bar counts errors. Click it to open **Problems**.
- **From Nowa (Instant)** checks as you edit. **From Code Analysis (Accurate)** checks your whole app thoroughly when you click **Run Code Check**. Run it before you publish: publishing to the web starts with that same check and stops on errors.
- Click **Fix** when a row has one. For the rest, click **Navigate** to jump to the cause, or ask Nowa AI: "Check my project for problems and fix them."
- If something fails only in the running app, read the **Logs** tab, where your app writes what it's doing.

See [Find and fix problems](../test/problems.md).

## Keep a way back

- **Auto save** is on by default, and every Nowa AI request ends with a save.
- **Checkpoints** undo Nowa AI requests. They aren't a backup, though: Git doesn't save them, so keep a Git commit or a downloaded copy of any version you want to return to.
- **Git** keeps your history. Commit (save a version you can return to) before big changes and before you publish. Git works on every plan. See [Use Git](../code/git.md).
- **Download your code** as a zip from code mode in a cloud project. See [Download your code](../publish/download-code.md).
- **A local project** lives only on your computer, and Nowa doesn't back it up. Use Git and GitHub. See [Work with local projects](../code/local-projects.md).
- **Supabase:** **Pull backend files**, in the **More** (⋯) menu of the **Data** panel's **Supabase** tab, copies your database setup (migrations, the recorded changes to your tables), your server functions (edge functions) and your list of storage buckets into your project, so Git can keep them. It needs recorded migrations, and the data in your tables isn't copied. See [Manage your Supabase backend](../integrations/supabase/backend.md).
- **Signing keys:** download your Android signing key and your iOS certificate key, and keep them safe. Without the Android key you can't release updates.

## Keep big boards fast

Big boards need no setup. Items in view build first, and only the item you hover, select or play animates. To help:

- **Zoom in on your work.** When more than 8 items are in or near view, the rest show as still pictures until you hover, select or play them. Select an item and press <kbd>F</kbd> to zoom to it.
- **Use several boards.** One board per flow, such as sign-up or checkout, keeps each one small.
- **Remove what you don't need.** **Remove** takes a screen off the board and keeps it in your project.
- If one item fails to draw, only it shows **This screen failed to render**. Fix the cause and click **Reload screen**. If a project freezes when it opens, choose **Open in safe mode** from its ⋮ menu on the dashboard. It skips the tabs from your last session.

See [Work with boards](../design/boards.md#big-boards-and-errors).

## Publish checklist

<Badge type="cloud" /> <Badge type="paid" />

Publishing needs a cloud project on a paid plan. Work through this list first: fixing something after release can mean another store review.

| Check | Where |
|---|---|
| **App Name**, **Bundle Identifier** (your app's unique ID in the stores: replace the `com.example` start), **Build version**, **Build number** and **App Icon** are set. Choose the identifier before your first store upload. | **Project settings** → **Project Details** |
| Permissions are on for what you use, such as camera or location. | **Project settings** → **Permissions** |
| Test settings are off. Stripe uses live keys instead of test keys, and its webhook (how Stripe reports payments to your backend) has its own destination in live mode. For Google Pay, Google has approved your app for production: with live keys, Google Pay uses Google's real environment by itself. AdMob **Show Test Ads** is off on every banner and ad call, with your real ad unit IDs and an App ID for each platform you ship. Maps has a key for each platform you ship. | [Stripe](../integrations/stripe.md#go-live), [AdMob](../integrations/admob.md#before-you-publish), [Google Maps](../integrations/google-maps.md) |
| No secret key sits in **Constants** or in a REST API's request settings, RLS is on for every table, and the project is **Private**. | [Keep secrets out of your app](data-and-state-tips.md#keep-secrets-out-of-your-app) |
| **Problems** is clear, and you've used the real app on a device. | [Test in the right place](#test-in-the-right-place) |
| **Read the store rules** for each store you publish to: payments, sign-in, accounts and privacy. | [Follow Apple's rules](../publish/ios.md#store-rules), [Follow Google Play's rules](../publish/android.md#store-rules) |
| **Android:** **Debug mode** is off and the signing key is saved and downloaded. Then click **Build** and upload the `.aab` (the file Google Play asks for) in Google Play Console. | [Publish to Google Play](../publish/android.md) |
| **iOS:** your bundle ID is registered in your Apple Developer account, and your App Store Connect credentials and distribution certificate are saved. | [Publish to the App Store](../publish/ios.md) |
| **Web:** click **Deploy**, then **Deploy** on the **Web** row. A custom domain needs a higher plan. | [Publish to the web](../publish/web.md) |
| After launch: raise **Build number** for every store update, and **Redeploy** the website. | [Ship an update](../publish/index.md#ship-an-update) |

## Next steps

- [Build a complete app, start to finish](complete-app.md)
- [Troubleshooting](../troubleshooting/index.md)
