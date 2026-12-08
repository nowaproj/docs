---
title: Build your first app
description: "Go from one sentence to a running app in about 15 minutes, without code: describe your idea, watch Nowa AI build it, change it by hand, and run it."
sidebar_label: Build your first app
keywords: [quickstart, first app, tutorial, get started, prompt to app, build with AI, Design mode, Agent mode, Make it real, Play, Run, New Cloud Project, first project, no code]
---

You describe an app in plain words, Nowa AI builds it on your board, and you finish with a real app running in your browser. You won't write any code along the way. The walkthrough takes about 15 minutes, and most of that is Nowa AI working while you watch.

## Before you start

- A Nowa account. [Create one](./create-account.md) if you don't have one yet.
- A browser window at least 840 px wide. Narrower windows get the [phone layout](./mobile.md) instead of the full editor.
- Some Nowa AI usage. Every prompt uses part of your plan's AI allowance. See [Plans, billing and AI usage](../account/plans-and-usage.md).

## 1. Describe your app

1. Open [app.nowa.dev](https://app.nowa.dev) and sign in. The dashboard opens with the question **What do you want to build?** A new account answers a short survey first.
2. Type your idea in the box. Describe what people see and do, screen by screen. For example:

   > A habit tracker. The home screen lists today's habits with a checkbox for each one. Another screen adds a new habit.

   Not sure where to start? Click one of the examples under **Or try an example prompt**. It fills the box with a full prompt you can edit, and the refresh button shows more examples.
3. Check the mode chip at the bottom left of the box. It shows the mode and the thinking level, such as **Design · Thinking**, and its menu marks **Design** with **Start here**. Keep Design: Design builds the look and flow of your app first, with demo data (sample content), so you can see and change everything before it's wired up to real data. [Modes](../ai/modes.md) explains **Plan** and **Agent**.
4. Check the thinking level, on the slider in the same menu. Keep it on **Thinking**, or pick **Deep Thinking** for a big, complex app, so Nowa AI reasons more before it builds. Both need a paid plan: on the free plan, Nowa AI uses **Instant**.
5. Click the send button at the bottom right of the box (tooltip **Build it**).

![The dashboard prompt box under What do you want to build? with a short habit tracker prompt typed, and the mode menu open under the Design chip (highlighted): Design marked Start here, Plan and Agent. The Thinking chip, the send button and the example prompt chips (Split the Bill and part of Shared Grocery List) are around it.](/img/docs/get-started/get-started-first-app-1.png)

**You should see:** a loading screen that says "Setting things up…", then "Naming your app…" and "Creating your project…". Nowa creates the project for you, names it, and opens the editor with your prompt in the **Assistant** panel. Nowa AI is already working on it.

If **Welcome to Nowa!** appears over the editor, click **Take the quick tour** for a short guided tour, or **Close**. The [editor tour](./editor-tour.md) covers the same ground.

## 2. Watch Nowa AI build it

The **Assistant** panel on the left shows each step as it happens, and new screens appear on the board in the middle as they're designed. It's worth reading along: you'll see how Nowa AI turns your idea into screens.

- If a **Questions** card appears, Nowa AI wants to check something with you before it goes on. Pick an answer for each question, then click **Send Answers**.
- To stop, click the red stop button at the bottom right of the chat (tooltip **Abort**). Changes made before you stop stay.
- You don't need to save. Nowa saves your project when each run ends.

**You should see:** one or more screens on the board and, at the end of the chat, a short summary of what Nowa AI built. **Suggested next steps** often appear above the chat field with ideas for what to do next.

## 3. Change something by hand

Nowa AI gave you a first version. Now make it yours: everything on the board changes with a click, and you can always undo.

1. Click a widget on a screen, such as a heading or a button. The **Details** panel on the right shows its settings. If it's hard to click, or the click selects something bigger (a heading in the app bar selects the whole app bar), pick it in the **Outline** instead: click **Outline** at the top left of the board to open the list of every widget on it.
2. Change a property. For a text, edit **Text** in **Details**, or double-click the text on the board and type. Colors, sizes and spacing have their own fields in **Details**.
3. Don't like it? Press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> to undo. Selecting counts as a step too, so press it again if the first press only changes the selection.

If you can't see **Details**, make the window wider or close the left panel. Nowa hides **Details** when the board area is narrower than 600 px.

:::tip Or ask Nowa AI
Select a widget, then type in the chat: "Make this button orange with rounded corners." The widget you select is attached to your message automatically, so Nowa AI knows exactly which one you mean.
:::

**You should see:** the widget on the board change as you edit it.

## 4. Play a screen

**Play** lets you try a screen right away, with no build to wait for.

1. Point at a screen's title above it on the board. Two buttons appear: **Play** and **Open in new tab**.
2. Click **Play**. The board zooms to the screen and runs it in place. Click, scroll and type as your users would. Scrolling over the screen scrolls the app, not the board.
3. Click **Stop** in the bar at the bottom of the board when you're done. Select another screen to play that one instead.

**You should see:** the screen reacting to your clicks, and a bar at the bottom of the board that says "This screen is capturing scroll".

**Play** is instant but approximate. The warning icon in the bar says "In board preview is not 100% accurate, run the app to see the real output". You run the real app in step 6.

## 5. Make it work {#5-make-it-real}

Design mode builds every screen with demo data, so your app doesn't save anything yet. **Agent** mode makes the features work, one at a time. To keep data online and let people sign in, you also connect a backend (an online service that stores your app's data and handles sign-in, such as Supabase or Firebase): see [Connect data and services](../integrations/index.md).

1. Pick the feature to make work first. The quickest way: click a **Suggested next steps** entry marked **Agent**. It writes the prompt into the chat field and switches the chat to **Agent** mode, but sends nothing yet.
2. No suggestion fits? Click the mode chip at the bottom left of the chat field, choose **Agent**, and type the feature you want, for example: "Make the add habit screen work: save the new habit and show it on the home screen." Want to change the design first? Ask for that in **Design** mode instead.
3. Click send, then watch the steps in the chat.

![The editor after a Design run of a coffee shop app: the board shows HomePage, DrinkDetailsPage and OrderConfirmationPage side by side, the Assistant panel ends with Nowa AI's summary and the Created Widgets card, and the mode menu is open from the Design · Thinking chip at the bottom left of the chat field. Agent (For everything, from design to functionality) is highlighted under Design and Plan, above the thinking slider set to Thinking.](/img/docs/get-started/get-started-first-app-2.png)

**You should see:** **Agent** on the mode chip, then new steps as Nowa AI makes the feature work.

If you picked **Agent** on the dashboard, skip this step: Agent mode builds features as it goes.

Changed your mind about something Nowa AI did? Hover the dotted line above its reply, click **Restore Checkpoint**, and confirm. That also undoes the later requests in the same session. See [Undo AI changes](../ai/undo-and-history.md).

## 6. Run the real app

**Play** gave you a quick look. **Run** builds and starts your actual app, with nothing approximated, so you see how it really behaves before you publish.

1. Click **Run** at the right of the top bar.
2. Wait while Nowa starts your app. The first start can take a few minutes.
3. Use the app in the phone frame. To change something, click the back arrow at the top left (or press <kbd>Esc</kbd>), edit, and save. The preview restarts with your changes.
4. To try it on your phone, click **Open on mobile** (the QR icon in the top bar) and scan the code.

**You should see:** your app running for real in a phone frame inside the editor.

Errors can happen. If an error screen offers **Fix with AI**, click it: Nowa AI gets the error and tries to fix it.

## 7. Save and share

- **Save:** Nowa saves as you go. **Auto save** is on by default, and every Nowa AI run ends with a save. Press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>S</kbd> to save right away and you see **Saved!**
- **Share a screen:** play it (step 4), click **Share preview** in the bar at the bottom of the board, and choose **Private** (people with access to the project) or **Public** (anyone with the link). Then copy the link or show the QR code. People you share it with get an interactive preview in any browser, which is a nice way to collect feedback.
- **Come back later:** click the Nowa logo at the top left to return to the dashboard. Your project is listed under **Projects** and in the **RECENTS** list in the sidebar.

:::warning
**Public** makes the whole project public. Anyone with the link can read every file and save their own copy, including any API keys inside it (the passwords your app uses to reach other services). Nowa asks you to confirm first.
:::

## Next steps

- [Build a complete app](../guides/complete-app.md): follow one app from idea to published.
- [How logic works](../logic/index.md): make your app react to taps, remember values and move between screens.
- [Connect data and services](../integrations/index.md): save data in a database and add sign-in.
- [Get ready to publish](../publish/index.md): put your app on the web, Android and iOS.
