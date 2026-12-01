---
title: Known issues
description: Platform limits and editor quirks you may run into when you use Nowa, why they happen, and the quickest way around each one.
sidebar_label: Known issues
keywords: [known issues, limitations, Windows, Firebase, Firestore, test query, Firebase console query builder, Apple sign-in, Google Maps, AdMob, CORS, Play, Instant play, not 100% accurate, desktop app, Linux, Connect Apps, firebase_options, InvalidType, Supabase tables, Use API keys, Use Keys, Access to schema is forbidden, Figma, Waiting for Authorization, Failed to start Figma OAuth flow, InitState Function, await, initState returned a Future]
---

A few things work differently depending on where you run Nowa or your app, and a few editor actions need a workaround
in this version. Here's what to expect, why it happens, and the quickest way around each one.

## Firestore queries can't be tested on Windows {#firebase-on-windows}

In the Windows desktop app, the **Test** section of a Firestore query is switched off. It shows "Testing Firestore
Queries isn't possible on Windows version", with the hint "Simply connect your query to the UI and test it by running
the app on a simulator, or use Nowa web or MacOS version". The Windows version of Nowa can't run Firestore queries
itself, so it can't try them out for you.

That doesn't stop you from building a Firebase app on Windows. Your queries still work in your app. You only check the
results another way:

1. Connect the query to your UI (see [Use Cloud Firestore](../integrations/firebase/firestore.md)).
2. Run your app in the **Embedded preview** to see real results: it runs the web version of your app. Or run it on
   an Android emulator or a phone (see [Run on a device or emulator](../test/devices.md)). Skip **Windows** in the
   **Run on** menu: Nowa connects Firebase for web, Android, iOS and macOS, not for Windows or Linux apps.

You can also test a query outside the Windows app:

- **In the Firebase console.** Open your Firebase project, go to **Databases & Storage** → **Firestore** → **Data**
  and click the **Query builder** tab. Choose **Collection** and type the collection's name, click **Add to query**
  for each filter, then click **Run**. Once the results look right, build the same query in Nowa. Reads you make in the console count toward your
  Firestore usage. See Firebase's guide to [querying data in the console](https://firebase.google.com/docs/firestore/using-console#query_data).
- **In the web app or the macOS desktop app.** Open the same project there, click the query in the **Firestore** tab
  of the **Data** panel, and use its **Test** section (see [Test a query](../integrations/firebase/firestore.md#test-a-query)).
  For a local project, make a cloud copy first with
  [Project Sync](../code/local-projects.md#link-a-cloud-copy-with-project-sync), test the query in that copy, then
  build the same query in your local project.

## API tests fail in the web app but work elsewhere {#api-requests-blocked-in-the-browser}

In the web app, Nowa sends test requests from your browser. Browsers follow a safety rule called CORS: a web page may
only call an API that says it accepts calls from that page's address. If an API doesn't, the test fails in the web
app, even though the same request works in the desktop app and in your built mobile app.

To test it anyway, use the desktop app. If you run the API yourself, for example on a backend service you set up, look
in its settings for the list of allowed addresses (often called allowed origins or CORS) and add
`https://app.nowa.dev`. Your published web app runs in a browser too, so allow its address as well. See
[Connect a REST API](../integrations/rest-api/index.md).

## Continue with Apple is missing in the desktop app

**Continue with Apple** appears only in the web app and on iOS. In the desktop app, sign in with email or
**Continue with Google**. If you signed up with Apple, sign in from the web app or on iOS. See
[Create your account](../get-started/create-account.md).

## Google Maps shows a placeholder

The **Google Maps** widget shows "Run to preview" on the board. In **Play**, **Instant play** and a shared preview it
says "Run on a simulator/emulator or mobile device to preview". None of them draws a live map, so run your app to see
the real one. See [Add Google Maps](../integrations/google-maps.md).

## Ads show test ads

The **Admob Banner** widget and interstitial ads show Google's test ads (sample ads meant for testing) until you turn
**Show Test Ads** off, and real ads run only on Android and iOS. See [Show ads with AdMob](../integrations/admob.md).

## Play and Instant play are close, not exact {#instant-play-is-close-not-exact}

**Play** on the board and **Instant play** show your app instantly, without a build, because Nowa draws your screens
itself. That makes them an approximation. The board's Play controls say so: "In board preview is not 100% accurate,
run the app to see the real output". Run your app in the **Embedded preview** or on a device whenever you need to know
how the real app behaves. See [Play and Instant play](../test/instant-play.md).

## Linux: the preview opens in your browser and updates are manual

The Linux desktop app has no in-app preview yet. When you run your app, the preview pane says "Your app is running" and offers **Open in Browser**. Click it to open your app in your browser. See [Run your app](../test/run.md#choose-where-to-run).

The Linux app doesn't update itself either. When a new version is out, the update message offers **Download v…** and **Skip**. To update, download the new archive and run `install.sh` again, as you did to install it. See [Install on Linux](../get-started/desktop-app.md#install-on-linux).

## Reloading right after connecting Firebase loses the connection {#firebase-reload-after-connect}

If you reload the page or close Nowa soon after **Connect Apps**, the connection can be lost before it's saved. Your app then can't start, because a Firebase settings file it needs is gone, and the **Firebase** page of your project settings asks for your project again. To avoid it, save first: press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>S</kbd>, or click the save icon in the status bar, then **Save now**. The icon shows a check mark once everything is saved. If it already happened, connect again: Nowa reuses the Firebase apps it created, so you don't end up with duplicates in Firebase. See [Connect Firebase](../integrations/firebase/connect.md#connect-your-project).

## The status bar shows "Unsupported invalid type" {#invalid-type-in-status-bar}

After you turn on Firebase **Authentication**, the status bar can show a cut-off error that starts with "Unsupported operation: Unsupported invalid type InvalidType", while **Problems** says "No issues detected". Nothing has been found to stop working because of it, so you can carry on. See [Sign users in with Firebase](../integrations/firebase/auth.md).

## Supabase tables don't show up after connecting with keys {#supabase-tables-use-keys}

If you connected Supabase with your API keys (**Use API keys**), the **Tables** page can show "Error fetching tables: … Access to schema is forbidden", and **Query Templates** can stay on **No Tables Found**. Nowa asks for your list of tables with your anon key (the public key you pasted), and Supabase announced that from April 2026 it only shares that list with a full-access key. Authorize Nowa once: in the **Supabase** tab of the **Data** panel, click **More** (⋯) → **Change API keys** → **Connect**, then **Select** the same project. Your functions stay. See [Connect with keys](../integrations/supabase/connect.md#connect-with-keys).

## Connecting Figma doesn't work right now {#figma-connect}

When you click the Figma icon in the chat field, or **Connect** next to Figma in your account settings, **Waiting for Authorization...** appears but no browser window opens. The dialog then closes with an error, such as "Failed to start Figma OAuth flow: …", so Figma can't be linked. Linking fails for every account, so until it's fixed you can't turn on the Figma connector unless your account was already linked to Figma. See [Connect Figma and Supabase to Nowa AI](../ai/connectors.md#connect-figma).

## The app shows an error when a screen loads data at start {#await-in-initstate}

If you turn on **await** for a step in a screen's **InitState Function** (the logic that runs when the screen opens), the screen shows an error when you run your app, with a message that includes "initState() returned a Future". **await** makes the whole start-up function wait, and Flutter, the toolkit your app is built on, doesn't allow that. Put the waiting steps in a function of their own, with **await** inside it, and call that function from **InitState Function** with **await** off. Or ask Nowa AI in **Agent** mode, for example: "Load the products in a separate function and call it when the screen opens, without awaiting it." Then click **Run** to check that the error is gone. See [Run logic when a screen opens or closes](../logic/functions.md#lifecycle).

## Next steps

- [Troubleshooting](index.md): find a fix by the message you see.
- [Get help](../account/help.md): chat with the Nowa team, report an issue or find the community.
