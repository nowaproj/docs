---
title: Run your app
description: Build and run your real app inside Nowa, in your browser or on your phone, and see your changes after every save.
sidebar_label: Run
keywords: [run, run app, run on, run target, embedded preview, nowa run, app run, hot reload, hot restart, real app preview, qr code, open on mobile, open in browser, logs, console, log sources, out of memory, add web support, pub get, simulator, Linux]
---

**Run** builds your real app, with everything in it, and shows it inside Nowa. Unlike **Play**, nothing is approximated: it's your actual app, running as a web app. Edit, save, and the running app follows, so it's the place to check how your app really behaves before you publish.

This page covers the **Embedded preview**, which earlier release notes call Nowa Run or App Run. To try your app on a phone or an emulator, see [Run on a device or emulator](devices.md).

:::note
In the [playground](../get-started/playground.md), and in a project you opened from someone's public link, **Run** plays your app with [Instant play](instant-play.md#instant-play), and **Save** sits where **Deploy** would be. Save the app to your account to run it for real.
:::

## Run your app

1. Click **Run** in the top bar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>P</kbd> on the board. Nowa saves your project and shows the app in a phone frame.
2. Wait for the first start. It can take a few minutes, and the preview says "Starting app..." and "This may take a few minutes...".
3. Tap, scroll and fill in forms, as your users would.
4. Change something in Nowa and save. Every save, automatic or with <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>S</kbd>, updates the running app.
5. Click the back arrow at the left of the top bar, or press <kbd>Esc</kbd>, to return to the board. The app keeps running in the background, so it's ready the next time you look. Forward takes you back to it.

A dot next to **Run** shows the state. Hover it to read it, for example "Running" or "Failed to start".

## Choose where to run

**Run** is a split button. The arrow next to it opens the **Run on** menu, and **Run** then acts on the target you picked last.

| Target | What it does |
|---|---|
| **Instant play** | Plays your whole app in place of the board, with no build. See [Play your app instantly](instant-play.md#instant-play). |
| **Embedded preview** | Builds your real app and shows it inside Nowa, as on this page. It's where **Run** starts out. |
| Your devices and emulators | Runs the real app on a phone, an emulator or your computer, in the desktop app. See [Run on a device or emulator](devices.md). The web app shows **iOS & Android devices** with "Download the desktop app" instead. |

While Instant play or the preview is open, its row has **Hide**, which takes you back to the board.

In the Linux desktop app, the app shows in your browser instead of inside Nowa. The preview pane says **Your app is running** and "The in-app preview is not available on Linux yet. Open it in your browser instead." Click **Open in Browser**, or copy the address shown under the button.

## Use the run toolbar

While the preview is open, its size menu sits at the left of the top bar, after the back and forward arrows, and its own buttons take **Run**'s place.

| Button | What it does |
|---|---|
| Size (**Phone**) | Shows the app in a **Phone** or **Tablet** frame, so you can check both layouts, or **Full screen** without a frame. Shortcut for full screen: <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>F</kbd>. |
| **Hot reload** (local projects) or **Hot restart** (cloud projects) | Applies your latest saved changes. A local run reloads in place. A cloud run has to come back up. Shortcut: <kbd>Shift</kbd> + <kbd>R</kbd>. |
| **Start** / **Stop** | Starts or stops the app. When it's stopped, **Start App** in the preview also starts it. |
| **Open in browser** (local projects) | Opens the app in your browser at `http://localhost:<port>`, an address only your computer can reach. |
| **Open on mobile** (cloud projects) | Drops down a "Scan the QR" code. Scan it with your phone's camera to open the running app on your phone. **Open In Browser** in the popup opens it on your computer instead. |
| **Run target** (the arrow) | Opens the **Run on** menu. |

![The top of the editor while the embedded preview runs a coffee shop app. Highlighted at the left of the top bar: Back, Forward and the size menu (Phone). Highlighted at the right: Hot restart, Stop, Open on mobile and the Run target arrow. The Scan the QR drop-down from Open on mobile shows its QR code (blurred here) and Open In Browser.](/img/docs/test/test-run-1.png)

## Fix a preview that won't start

The preview runs your app as a web app, so your project needs its main file (where your app starts) and its web files. If something is missing, Nowa tells you when you click **Run**:

- **Web support is missing**: "The preview runs your app as a web app, and … has no web/ folder." Click **Add web support**, and Nowa creates the missing files and opens the preview. If that fails, you see "Could not generate the missing files. Check the logs for details."
- **Nothing to run**: "Cannot find lib/main.dart, so there is no app to launch." Click **Close**, then click **Fix** on "Main file is not found" in [Problems](problems.md) to get a new main file, and click **Run** again. If the dialog says "This folder holds no dart package", the folder isn't an app at all: you can browse and edit its files, but there's nothing to preview.

If the app starts but fails, the preview shows one of these screens.

| What you see | What it means | What to do |
|---|---|---|
| "Your app couldn't start because of a code error" | Something in your project stops the app from starting. | Click **Fix with AI**, or fix the error yourself, then click **Retry**. |
| "The app preview failed to start" | Nowa can't tell whether your project or Nowa is at fault, or the app stopped unexpectedly. | Click **Fix with AI**, which first works out where the problem is, or click **Retry**. |
| "Your app needs more memory" | Your app used more memory than your plan's preview has. The app itself is fine. | Click **Retry**. On a free plan, **Upgrade** gets you a bigger preview. On a paid plan, click **Report issue** if it keeps happening. |
| "The preview hit a problem on our side — your app is fine" | A problem on Nowa's side. | Click **Retry**. If it keeps happening, click **Report issue**. |
| "Your preview session timed out" | The session closed after a while without use. | Click **Restart**. |

When a restart fails, for example after a save, a card at the top right says "Restart failed — showing the previous version". The previous version keeps running, so you can keep testing while you fix the error. Fix it and save again. On cloud projects the card also has **Fix with AI**.

A local project runs the preview with Flutter on your computer. If it isn't set up, the error reads "Flutter SDK path is not set. Please configure it in the settings." Set it up as described in [Install the desktop app](../get-started/desktop-app.md#setting-up-flutter-sdk).

### Let Nowa AI fix it

**Fix with AI** opens the **Assistant** panel and puts a ready-made prompt with the error log into the chat, so you don't have to describe the problem yourself. If the AI isn't busy, the prompt is sent at once. Otherwise it waits in the chat field.

It runs in the chat's current mode, so switch to **Agent** mode to let the AI change your project. In **Plan** mode it only writes a plan. The same button appears on web publishing errors, and **Explain with AI** appears on failed app builds. See [Publish to the web](../publish/web.md) and [Build history and logs](../publish/builds.md).

## Read the logs {#read-the-logs}

Everything your app prints, wherever it runs, plus Nowa's own messages, goes to the **Logs** tab of the **Console**. When something goes wrong while you tap through the app, this is where the error shows up.

When you play your app on the board or in Instant play, **Logs** also shows errors your app handles itself, such as a failed Supabase call that your app answers with its own message. Each one shows up as a warning, with the code it came from. **Run** and runs on a device don't show these yet.

Messages from a `print` step, which writes a message of your choice to the logs, show up here too, both when you run your app and when you test with **Play** or Instant play. See [Write to the logs](../logic/actions.md#write-to-the-logs).

1. Click the last log line in the status bar at the bottom. It reads **Ready** when nothing has been logged. The **Console** opens on its **Logs** tab.
2. Drag the title bar to move the **Console**, drag an edge to resize it, and select text to copy it.
3. Use the buttons at the top right of **Logs**. **Pub get** (the terminal icon) downloads your project's packages (the ready-made add-ons it uses) again, the filter button (**Show: All sources**) shows one source at a time, and **Clear** empties the list.

The filter's sources are **App in Nowa** (the board, **Play** and Instant play), **Nowa Run** (the **Embedded preview**), **Local run** (a device, an emulator or your computer), **Web publish** and **Nowa** (Nowa's own messages). When a run on a device can't start, a separate **Log** panel opens by itself, with the same filter. The **Problems** tab is covered in [Find and fix problems](problems.md).

:::tip
You don't have to read the logs yourself. Play or run the app, then ask Nowa AI in **Agent** mode: "Why does the app show an error when I tap Sign in? Check the logs and fix it." The agent can read your app's logs once you have played or run the app.
:::

## Next steps

- [Run on a device or emulator](devices.md): try the real app on a phone or an emulator.
- [Share your app](share.md): send a link to a preview.
- [Find and fix problems](problems.md): check your project for errors.
