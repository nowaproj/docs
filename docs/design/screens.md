---
title: Create and set up screens
description: Add a screen from a template, set up its app bar, drawer and background, give it a route, and choose the screen your app opens on.
sidebar_label: Screens
keywords: [screen, screens, page, create a page, new screen, scaffold, app bar, drawer, floating action button, bottom navigation bar, route, home screen, make home screen, rename screen, duplicate screen, detach screen, template, open in new tab]
---

Screens are the pages of your app: a home page, a settings page, a profile page. Add one from a template in a few clicks, then set up its frame, its address in your app, and whether your app opens on it.

## Add a screen

1. Click **Screen** in the toolbar at the bottom of the board, or right-click empty board space and choose **Create a page**. The template picker opens.
2. Next to **Search for:**, keep **Screens** selected. The other choice, **Components**, lists templates for components. Type in **Search for templates** or scroll, and highlight a template to preview it on the right.
3. Click a template. **Empty Page** gives you a blank screen to fill yourself. To start it at another size, highlight it and click a device size in the list on the right, such as **iPhone 12**.
4. Type a name, such as `SettingsPage`, and click **Submit**. The dialog is titled after the template, such as **New Empty Page**. Its **Class name** and **Path** lines show how the screen is named and stored in your project's code, and you can leave them as they are.
5. The screen appears in the middle of your view, ready to fill. In projects that use GoRouter, the navigation system new projects start with, Nowa also gives it a route, its address in your app (see [Name the route](#name-the-route)).

![The template picker for new screens with Onboarding Screen highlighted: the Search for templates box and the Screens and Components chips (highlighted together), the template list with Premium badges on Article and Dashboard, and the preview pane showing the Onboarding Screen template.](/img/docs/design/design-screens-1.png)

A new screen is 393 × 808 (the **Pixel 3a** size) unless the template sets its own or you pick another size for **Empty Page**. It doesn't become your home screen by itself: see [Choose the home screen](#choose-the-home-screen).

Some templates add several files. The dialog is then titled **Add** plus the template name and lists the files. Review them and click **Import**. Nowa asks before it overwrites a file with the same name, so nothing is replaced by surprise.

Templates marked **Premium** need a plan that includes premium templates. If yours doesn't, Nowa shows an upgrade dialog. See [pricing](https://nowa.dev/pricing). Browse what's available in [Start from a template](templates.md).

:::tip Or ask Nowa AI
Try "Create a login screen with email and password fields and a Sign in button." When Nowa AI creates a screen, it places it on your open board, so you can check it and adjust it right away.
:::

## Set up a screen

Click the screen's title to select it. In **Details**, the **Screen** section (click it to open it) holds the screen's frame: the parts around your content.

| Setting | What it does |
|---|---|
| **Color** | The background color. It starts as your theme's surface color. |
| **App Bar** | The bar at the top, for the screen's title and buttons. Click the slot, pick a widget, then edit its title and colors. |
| **Drawer** | A side menu that slides in. |
| **Floating Action Button** | A round button that floats over the content, such as **+** to add a new item. |
| **Bottom Navigation Bar** | A bar at the bottom for switching between the main parts of your app. |
| **Size** | Resizes the screen on the board. Presets: **Pixel 3a**, **iPhone 11 Pro**, **Galaxy S20+**, **iPhone 12**, **MacBook Pro** and **1920x1080**. |

Fill the other slots the same way: click the slot, which reads **null** (empty) until you fill it, and pick a widget. You can also drag one of these widgets anywhere onto the screen, and it goes into its slot.

**Size** only changes how big the screen looks on the board. Your app fills the real device, whatever its size. See [Design for every screen size](responsive.md).

![Details for the selected home screen, scrolled down. The Screen section is highlighted (Color, App Bar, Drawer, Floating Action Button, Bottom Navigation Bar, Size). Below it are Route Settings with the Path field and the line This is the home screen.](/img/docs/design/design-screens-2.png)

Your content usually lives in the screen's main group, which you set up in the **Group** section of **Details**. A screen made from **Empty Page** starts as a **Stack**, where you place widgets freely. Switch it to a **Column** when you want them to line up and make room for each other: see [Lay out widgets](layout.md#pick-the-right-arrangement). Other sections, such as **Safe Area** (which keeps your content clear of notches and system bars), come from wrappers: see [Add a wrapper](properties.md#add-a-wrapper) and the [list of wrappers](../reference/wrappers.md#safe-area).

A widget counts as a screen when it has the **Screen** wrapper. Without it, it's a component.

## Name the route

A route is a screen's address in your app, such as `/settings`. Other screens use it to open this one, and on the web it becomes part of the page's link. **Route Settings**, in the **Screen** section, sets it. It appears in projects that use GoRouter, which all new projects do. For an older project, see [Older projects that use the Navigator](../logic/router.md#switch-an-older-project-to-gorouter).

1. In **Route Settings**, type a path such as `/settings` in **Path** and press <kbd>Enter</kbd>. If the path can't be used, the field tells you why, for example **The path must start with '/'**. You can also set it in the Router panel: click the route icon next to **Route Settings** (**Open Router Editor**).
2. To pass data in the address, such as which recipe to show, expand **Route Parameters** and click **+** (**Add Route Parameter**). It works once the screen has a path.
3. Type a **Param name** and link it to one of the screen's params (the values the screen receives) with the link button. See [Pass data with parameters](../logic/parameters.md).

A screen without a route shows the default path as the hint in **Path**: its name in lowercase words joined by hyphens, for example `/home-page`. Type a path there to give it a route, or see [Set up routes in the Router panel](../logic/router.md#add-nest-and-delete-routes).

## Choose the home screen

The home screen is the one people see first when they open your app.

1. Select the screen.
2. Click **Make home screen**, at the bottom of the **Screen** section.

The current home screen shows **This is the home screen** instead of the button. Its title on the board and its row in the [Outline](outline.md) show a home icon, so you can spot it at a glance.

## Rename, describe, copy and open

- **Rename.** Double-click the title on the board, or the name at the top of **Details**, type the new name and press <kbd>Enter</kbd>. Nowa updates every place that uses the screen for you.
- **Add description.** Click **Add description** under the name in **Details**, write a short note about what the screen is for, then click the back arrow (**Back to fields**). It's a handy note for your teammates and for Nowa AI. It shows in the details card of the [Library](library.md) and in the widget picker dialog when you pick the screen.
- **Copy as new widget.** Right-click the screen's title and choose **Copy as new widget**, name it and click **Submit**. You get a separate screen, placed on the board, that you can change without touching the original.
- **Open in new tab.** Hover the title and click **Open in new tab**, or select the screen and press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>I</kbd>. The screen opens on its own, which helps when you want to focus on one screen. To go back, click **Back** in the top bar, or open the **Boards** chip and pick the board.

### One screen, many places

The same screen can sit on several boards, or twice on one board, for example to compare two sizes. Every one of those board items shows the same screen, so a change in one shows in all of them. Copy and paste works the same way: it adds another board item for the same screen, not a new screen.

When you want a separate screen, use **Copy as new widget**. **Detach** shows on a screen's right-click menu too, but it swaps that board item for a loose copy that isn't part of your app. The screen itself stays in your project, and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> undoes the swap.

## Delete a screen

To take a screen off the board, click its title, then right-click the title and choose **Remove**, or press <kbd>Delete</kbd> (<kbd>Backspace</kbd> on macOS). The screen stays in your project, so you can drag it back from the [Library](library.md) any time.

To delete the screen itself, open the [Library](library.md), find the screen under **Project**, right-click it and choose **Delete**, then click **Yes**. If other places use it, Nowa lists them and asks you to confirm again. See [Build reusable components](components.md#manage-screens-and-components).

## Next steps

- [Add widgets](add-widgets.md): fill the screen from the Library.
- [Navigation bars and screen parts](../reference/widgets/navigation.md): set up the app bar, drawer, floating button and bottom navigation bar.
- [Build reusable components](components.md): turn part of a screen into a widget you can reuse.
- [Navigate between screens](../logic/navigation.md): open one screen from another.
