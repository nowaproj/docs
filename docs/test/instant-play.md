---
title: Play your app instantly
description: Try your app with no build and no waiting. Play a screen right on the board, or play the whole app with Instant play, change what you see while it plays and share a link.
sidebar_label: Play and Instant play
keywords: [instant play, play, play button, instant preview, app preview, play mode, play while edit, play-while-edit, test a screen, preview on the board, interpreted preview, select while playing, start over]
---

You can try your app without building it. Nowa acts it out on the spot, so it starts at once, which makes it the fastest way to check a layout or a flow while you design: does the button open the right screen, does the list scroll, does the form accept what you type? There are two ways to play:

- **Play** runs one screen or component right on the board, among your designs.
- **Instant play** runs your whole app in place of the board. You can change what you see while it plays, and share it with a link.

## Play a screen

1. Hover the title bar above a screen or component on the board, or select the item. A play button appears next to the name.
2. Click it (its tooltip is **Play**). The board zooms to the item and selects it, an orange border marks it, and it comes alive.
3. Tap, scroll and type as you would in the real app. While an item plays, scrolling over it scrolls your app, not the board.
4. Click **Stop** when you're done. It sits in the item's title bar and in the controls at the bottom of the board.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/docs/test/test-instant-play-video.mp4" type="video/mp4" />
</video>

While something plays, the toolbar at the bottom of the board is replaced by the play controls.

![The home screen playing on the board with an orange border. The stop button in its name bar and the play controls at the bottom (This screen is capturing scroll, Share preview, Reset zoom, Stop, and a warning icon) are highlighted.](/img/docs/test/test-instant-play-1.png)

| Control | What it does |
|---|---|
| **This screen is capturing scroll** | A reminder that scrolling over the playing item scrolls your app, not the board. |
| **Share preview** | Opens a link and QR code to share a preview. Cloud projects only. See [Share your app](share.md). |
| **Reset zoom** | Zooms the board back onto the playing item. |
| **Stop** | Stops playing. |
| Warning icon | Hover it to read the accuracy note (see below). |

A screen plays at the size it has on the board. To try it at another phone or tablet size, resize it first, as [Check your layout at other sizes](../design/responsive.md#check-your-layout-at-other-sizes) shows.

## Play any widget

Right-click a widget on the board and choose **Play**. Nowa plays the whole board item the widget belongs to: the screen, the component, or the loose widget itself. That's how you play a loose widget, which has no title bar of its own.

**Play** shows in the right-click menu when exactly one widget is selected and nothing is playing yet.

## Switch to another item

While an item plays, select another item on the board to play that one instead. You don't need to stop first.

The playing item can't be moved or resized, and clicks on it go to your app, not to the editor. The designer's keyboard shortcuts are off until you stop, so a key you press goes to your app.

## Play the whole app with Instant play {#instant-play}

Instant play puts your app where the board was, so you can use it the way your users will, from screen to screen. The side panel stays beside it, so Nowa AI is one click away.

1. Click the arrow next to **Run** in the top bar and choose **Instant play** in the **Run on** menu. Your app starts in a second, on the screen you selected on the board or the one you played last.
2. Tap, scroll and type through your app.
3. Click the back arrow at the left of the top bar to return to the board. Forward takes you right back to your app.

**Run** then opens Instant play, until you choose another target in the **Run on** menu. In the playground and in templates, **Run** always opens it.

While your app plays, its controls sit in the top bar.

| Control | What it does |
|---|---|
| Size (**Phone**) | Plays your app at **Phone**, **Tablet** or **Desktop** size, or **Full screen**. |
| What plays (a screen's name) | Switches to another screen, to your whole app, or to a prototype: a clickable flow on demo data. **New prototype with AI** starts a request for one in the chat. |
| **Select** (<kbd>V</kbd>) | Picks a widget to change it or to ask Nowa AI about it. See below. |
| **Start over** | Runs your app again from the beginning, with its data reset, as if it had just opened. |
| **Share** | Copies a link to your app. See [Share your app](share.md#share-from-instant-play). |

Change something on the board, in **Details** or with Nowa AI, and your app starts again with the change.

### Change what you see while it plays {#edit-while-it-plays}

Spotted something that's off? Fix it without leaving your app.

1. Click **Select** in the top bar, or press <kbd>V</kbd>.
2. Click the widget in your app. Nowa outlines it and shows its size, as on the board. Hold <kbd>Shift</kbd> to pick a few at once.
3. Open **Details** beside your app and change the text, color or spacing. Your app shows each change as you make it.
4. Press <kbd>Esc</kbd>, or click **Select** again, to go back to using your app.

Nowa AI sees what you pick, too. With **Select** on, ask the **AI Assistant** to "make this button bigger", and it knows exactly which button, on which screen, you mean.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/whats-new/3.16.1-select-edit.mp4" type="video/mp4" />
</video>

## Know what Play can't show {#know-what-instant-play-cant-show}

Play and Instant play are quick because Nowa interprets your app (reads it and acts it out on the spot) instead of building it. That keeps them close to the real app, but not identical. On the board, hover the warning icon in the play controls to read Nowa's own note: "In board preview is not 100% accurate, run the app to see the real output".

Expect these differences:

- Some code that was written by hand, and widgets from some packages (ready-made add-ons), show as placeholders or not at all. [What Nowa can show on the board](../code/limitations.md) lists what is supported, and how to show a package for real.
- Widgets that need a real device show a note instead. The **Google Maps** and **RevenueCat Paywall** widgets say "Run on a simulator/emulator or mobile device to preview".
- Some services are simulated. Firebase sign-in, for example, doesn't really sign you in: Nowa asks you to pick a test user or a test error, so you can try both paths of your flow.

To check the real behavior, [run your app](run.md), or [run it on a device](devices.md).

## Placeholders on the board, real values in Play

On the board, Nowa fills in empty values so a design never looks blank. Text from an empty variable (a value your screen remembers, such as a user's name) shows as `[name]`, a list shows three sample items, and an image shows a stand-in picture. These placeholders are only there to help you design.

When you press **Play**, your app runs its own logic instead. You see what your variables and functions really produce, so an empty list stays empty until your logic fills it, as it does in the real app. If a screen looks empty in **Play** but full on the board, that's usually why.

## Next steps

- [Share your app](share.md): send a link to your app.
- [Run your app](run.md): build and run the real thing.
- [Find and fix problems](problems.md): see why a screen doesn't look right.
- [Work with boards](../design/boards.md): move around the board and its items.
