---
title: Design for every screen size
description: Build one layout that stretches and flows to fit phones, tablets and browsers, then check it at other sizes. Nowa has no breakpoints.
sidebar_label: Responsive design
keywords: [responsive, responsive design, make screen responsive, breakpoints, screen size, device size, adaptive layout, tablet, desktop, phone, landscape, orientation, media query, expand, constraints, device preview, play settings, free size, placeholder values]
---

People will open your app on a small phone, a big tablet and a wide browser window. Instead of designing each size separately, you build one layout that stretches and flows to fit, then check it at other sizes without leaving the board.

## Nowa has no breakpoints

Some design tools use breakpoints: widths at which a screen swaps to a different layout. Nowa has no breakpoints, no setting for separate phone and tablet layouts, and no per-device options in **Details**. Each screen has one layout, and you make that layout flexible. When you really need a different arrangement on wide screens, you can [switch widgets by width](#show-different-widgets-on-wide-and-narrow-screens) yourself.

## Make a layout that adapts

A layout adapts when each part knows how to react to more or less space. A sign-up form, for example, looks right on any phone when its fields stretch to the full width while the logo keeps its size. [Lay out widgets](layout.md) explains the tools.

| You want | Do this |
|---|---|
| A widget to fill the width | In a **Column**, set its **W** to **Expand**. In a **Stack**, use **Left and right** constraints. |
| Widgets to share a row | In a **Row**, set **W** to **Expand** on each to split the space equally. A **Fixed** or **Auto** widget keeps its size and the others share the rest. |
| A widget to keep its size | Set **W** and **H** to **Fixed**. In a **Stack**, pin it to an edge or choose **Center**. |
| A widget to fit its content | Set **W** or **H** to **Auto**, offered when the widget has a natural size, such as a text or an icon. |
| Space between widgets to grow | In a **Row** or **Column**, set **Spacing** to **Between**, **Around** or **Evenly**. |
| Widgets to continue on a new line | Use a **Wrap** widget. |
| More columns on wider screens | In a **Grid View**, choose **Max**. It fits as many columns as it can without a tile getting wider than **Max Cross Axis Extent**. |
| Tall content to scroll | Add the [**Scroll View**](../reference/wrappers.md#scrollview) wrapper, or use a **List View**. |

## Try it: make a screen stretch

This takes a minute and shows the idea in action.

1. Click the screen's title. In **Details**, find the **Group** section and click the down arrow. The screen's main group becomes a **Column**, with your widgets in the same order and the space between them kept as the **Gap**.
2. Select a text field, a card or a button. Under **Layout**, set **W** to **Expand** so it fills the width. Repeat for other widgets that should stretch, and leave small things, such as icons, alone.
3. Click the screen's title, open the **Screen** section and set **Size** to **1920x1080**, then to a phone preset such as **iPhone 12**. The stretched widgets follow the width of the screen, while the rest keep their size.

## Check your layout at other sizes

**On the board.** Click a screen's title, then click the **Screen** section in **Details** to open it and find **Size**.

| Preset | Size |
|---|---|
| **Pixel 3a** | 393 × 808 |
| **iPhone 11 Pro** | 375 × 812 |
| **Galaxy S20+** | 384 × 854 |
| **iPhone 12** | 390 × 844 |
| **MacBook Pro** | 1155 × 807 |
| **1920x1080** | 1920 × 1080 |

![The Screen section of Details for the selected home screen with the Size dropdown open (highlighted): Pixel 3a, iPhone 11 Pro, Galaxy S20+, iPhone 12 (the current choice), MacBook Pro and 1920x1080. The Color, App Bar, Drawer, Floating Action Button and Bottom Navigation Bar rows are partly behind the list.](/img/docs/design/design-responsive-1.png)

A new screen starts at 393 × 808 unless its template sets another size. For any other size, drag a corner of the screen or type **W** and **H** under **Layout**, and swap them to try landscape. Don't worry about picking the "right" size: **Size** only changes how big the screen looks on the board, and your app fills whatever device it runs on. On the board, a screen is clipped to its frame, so anything that overflows it is cut off instead of painting over the items around it.

To compare two sizes at once, select the screen's title, press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>C</kbd>, point at empty board space and press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>V</kbd>. Give the copy another **Size**. Both items show the same screen, so every edit appears in both. In the web app, your browser may ask to see your clipboard the first time you paste: allow it, or nothing is pasted.

![The home screen twice on the board, at phone size (393 × 808) on the left and at MacBook Pro size (1155 × 807) on the right, both titled HomePage (the two title bars are highlighted). A purple Container pinned left and right stretches across each width.](/img/docs/design/design-responsive-2.png)

Hover a screen's title and click **Play** to tap and scroll at its current size. See [Play your app on the board](../test/instant-play.md).

**In a device frame.** In a cloud project, play a screen, click **Share preview**, then the **Open in browser** icon. On a computer, the preview page has a toolbar. Click **Device Settings** to open **Play Settings**.

- **Device Size**: pick a device by platform, listed with its size. The **Custom** tab takes a **Width**, **Height** and **Pixel ratio**.
- **Free Size**: drops the frame, so the app fills the window. Resize the window to watch the layout react.
- **Orientation**: rotates devices that can rotate.

**Full Screen** in the same toolbar opens a bigger view with a **Device** panel. See [Share your app](../test/share.md#what-people-see-in-a-preview).

**In Instant play.** Choose **Instant play** in the **Run on** menu (the arrow next to **Run**) to play your whole app in place of the board, without a build. The frame button at the left of the top bar switches between **Phone**, **Tablet**, **Desktop** and **Full screen**. See [Play the whole app with Instant play](../test/instant-play.md#instant-play).

**In the real app.** **Run** shows your compiled app in a phone frame. The same frame button switches to **Tablet**, or to **Full screen**, which drops the frame. See [Run your app](../test/run.md) and [Run on a device or emulator](../test/devices.md).

## Design with realistic content

On the board, Nowa fills in values that are still empty, such as a list your app only fills once it runs, so a design doesn't look blank. Real content is usually longer, so test with it too: a product name that runs to two lines, or a list of 30 orders instead of three.

| Empty value | What the board shows |
|---|---|
| Text | The name of the variable or param, in square brackets, such as `[title]` |
| List | Three sample items with numbered text, such as `[title 0]`, `[title 1]` and `[title 2]` |
| Image | A stand-in picture, 48 × 48 pixels when the image sets no size |
| Color | Gray. A color that may be empty stays empty, so the widget's own default shows |
| Icon | An info icon |
| Widget | A small 48-pixel placeholder box |

To see your own content, give the variable (a value the screen remembers) or param (a value passed in from outside) a **Default Value**. The board shows it as a real value. See [Store data in variables](../logic/variables.md) and [Pass data with parameters](../logic/parameters.md).

If a **Column**, **Row** or **Stack** repeats a widget for each item of a list, such as one card per recipe, the end of its **Group** section has a **Test** button named after the item type, such as **Test String** for a list of texts. Set how many **Copies** to show and a sample value to preview a long list or long names. **Edit Test** and **Clear** appear afterwards. The test changes only the board, never your app.

**Play** uses your app's real values instead of placeholders. See [Placeholders on the board, real values in Play](../test/instant-play.md#placeholders-on-the-board-real-values-in-play).

## Show different widgets on wide and narrow screens

A screen can read its own width, and the [**Visibility**](../reference/wrappers.md#visibility) wrapper shows or hides a widget, so together they can switch what shows by width. A common example: a side menu on tablets and computers, and a bottom bar on phones. On the board and in **Play**, a screen's width is the width of its board item, so changing **Size** is a quick way to test.

The easiest way is to ask Nowa AI in **Agent** mode, for example: "Show a side menu when the screen is at least 600 pixels wide, and a bottom bar when it's narrower." Then change the screen's **Size** and click **Play** at each size to check that the right version shows.

To set it up yourself:

1. Build both versions, for example the side menu and the bottom bar.
2. Select the wide version, click **Add Wrapper** and choose **Visibility**.
3. Click the **Visibility** section to open it, then click the **Visible** label, open **EXPRESSIONS** and choose **Logical**. A popup opens.
4. Set **Type** to `double` (a decimal number) first, because changing it resets both sides. Then set **Operator** to `greaterThanOrEqual` (is at least).
5. Click the **Left side** label, open **GLOBALS** and click **Media Query**, which knows the screen's size. In the list that follows, pick `size`, then `width`.
6. Type `600` in **Right side**, or the width where your layout should change.
7. Select the narrow version and set it up the same way, with the operator `smallerThan` (is less than).
8. Change the screen's **Size**, then click **Play** to see which version shows.

Comfortable typing a formula? In step 3, choose **Custom Expression...** instead, type `MediaQuery.of(context).size.width >= 600` for the wide version, or `MediaQuery.of(context).size.width < 600` for the narrow one, and press <kbd>Enter</kbd>. See [Write your own expression](../logic/expressions.md#custom-expression). For more on **Media Query**, see [Read the screen size](../logic/actions.md#read-the-screen-size).

:::tip Or ask Nowa AI
Try "Make this screen work on phones and tablets: stretch the fields to the full width and put the cards in a grid that adds columns on wider screens." Then check the result at other sizes. See [Write prompts that work](../ai/prompting.md).
:::

## Next steps

- [Lay out widgets](layout.md): rows, columns, stacks and sizing in detail.
- [Play your app on the board](../test/instant-play.md): tap through a screen at any size.
- [Make screen responsive](../legacy/tutorials/design-responsive.md): an older walkthrough made with an earlier version of Nowa.
