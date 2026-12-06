---
title: Add widgets
description: Add widgets from the Library, draw shapes and text, drag in screens, components and assets, or paste images, links and text.
sidebar_label: Add widgets
keywords: [library, add widget, ctrl k, widget tool, widget picker, widget palette, search for a widget, text tool, shape tool, container, add child, request a widget, drag and drop, drop files, paste image, paste svg, add missing dependencies]
---

Add a widget in seconds: press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd>, type what you want, check the highlighted result and press <kbd>Enter</kbd>. You can also draw shapes and text, drag in screens, components and assets, or paste images straight onto the board.

## Add a widget from the Library {#add-a-widget-with-the-widget-picker}

1. Click **Widget** in the toolbar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd>. The [Library](library.md) opens with the search ready, and the field reads **Add...**.
2. Type part of a name, such as `text` or `button`. Results come in groups (**Project**, **Assets**, then **Packages**, where Nowa's own widgets are), with Nowa's picks first. A row such as **Show 3 more of other kinds** reveals what the **Widgets** chip hides.
3. Check the highlighted result, then press <kbd>↓</kbd> until it's the widget you want. In a new project, for example, `button` highlights Nowa's own **Button** first. After your first <kbd>↓</kbd> or a click, a details card opens beside the panel with a preview, the name and the first lines of the description, so you can check before you add.
4. Press <kbd>Enter</kbd>. The widget lands where your pointer last was on the board, and the keys go back to the board. A double-click doesn't add it: the first click ends add mode, and the second opens the result if it has something to open. To leave without adding anything, press <kbd>Esc</kbd> in the search field to clear the search, and again to hand the keys back.

You need an open board, screen or component. Without one, Nowa says "Open a screen, a component or a board to insert into".

![The Library with button typed in the search field: the results sit under the Packages heading with its count (47), Nowa's own Button is the highlighted first result, and a details card beside the panel shows its preview, the name Button and Widget · Buttons.](/img/docs/design/design-add-widgets-1.png)

Because the Library puts a widget at the last spot your pointer was on the board, point at the board first. To choose the exact spot, drag the row onto the board instead. The Library stays open while you drag, and the board shows where the widget will land. See [where a dragged widget lands](select-and-edit.md#where-a-dragged-widget-lands).

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/docs/design/design-add-widgets-video.mp4" type="video/mp4" />
</video>

## Add a widget that needs a package

Some widgets rely on a package, an add-on that brings extra widgets or features to your app. If your project doesn't have it yet, **Add Missing Dependencies** opens with the message "This widget requires the following dependencies": before the widget lands when you press <kbd>Enter</kbd> or choose **Insert**, and right after the drop when you drag it. Click **Add**, and Nowa adds the packages.

**Cancel** leaves out a widget you inserted. One you dragged stays, but the package is still missing: **Problems** lists `'<package>' is imported but is not in the pubspec.` with a **Fix** button. The message means the widget uses a package your project doesn't have yet. **Details** also shows **Dependencies** with a **Hot Fix** button: click **Hot Fix** to add the package.

## Draw a shape or text

- **Shape** (<kbd>R</kbd>): click the board to place a gray box (a **Container**). Click over a **Stack**, **Row** or **Column** and it goes inside. Click and drag to draw its size. Hold <kbd>Shift</kbd> to keep the proportions and <kbd>Alt</kbd>/<kbd>Option</kbd> to draw from the center.
- **Text** (<kbd>T</kbd>): click to place a text that says "Write something" and type right away. Click and drag to draw its size.

Both tools switch back to **Select tool** after one use, so you don't add a second one by accident. Tool keys don't work while you type in a field, so typing never switches tools.

## Drag screens, components and assets {#drag-screens-components-and-files}

- **Screens and components.** Drag a row from the [Library](library.md) onto the board. A screen always becomes its own board item. Drop a component inside a screen to use it there. See [Build reusable components](components.md).
- **Assets.** Drag an image, an SVG (a drawing that stays sharp at any size), a font, a Rive animation or a video from the Library's **Assets** group onto the board. Nowa creates the matching widget for you, and a font file creates a text that uses that font. You can also drop a file from your computer straight onto the board. See [Images, videos and other files](assets.md).

## Paste images, links and text

Copy something, point at the board and press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>V</kbd>, or right-click empty board space and choose **Paste**. With a widget selected, the paste goes into that widget's parent, at your pointer, so point inside that parent. In the web app, your browser may ask to see your clipboard the first time you paste: allow it, or nothing is pasted.

- A copied widget pastes as a copy.
- A copied image becomes an **Image** widget, and Nowa saves the picture in your `assets` folder, where it shows under **Assets** in the Library. In the desktop app you can also copy image files from your file manager.
- Copied SVG code, such as an icon from a design tool or a website, becomes an **SVG** image, saved in your `assets` folder too.
- A link that starts with `http` becomes an **Image** widget that loads the picture from that address.
- Any other text becomes a **Text** widget.

## Put a widget inside a container

A shape you draw is an empty **Container**, and **Details** shows **Child** with a **+** button. To fill it, for example with a title, select the container, click **+** (or right-click it and choose **Add child...**) and pick a widget in the widget picker. Dropping a widget onto a container doesn't put it inside, so use **+** for this.

The widget picker is a dialog with the hint **Search for a widget**. It opens from the **+** of an empty widget slot, from any property that takes a widget (an app bar slot, or **Pick Widget** in a property's menu), and from **Add child...** and **Replace with...** in the right-click menu. <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> and the **Widget** tool open the Library instead.

- Type to search. Next to **Search for:**, choose **All**, **BuiltIn** (the widgets that come with Nowa) or **Components** (the screens and components in your project).
- Move through the list with the arrow keys. The preview on the right shows the widget, a short description, its **Dependencies** and, for many built-in widgets, an **Open Documentation.** link.
- If a widget has variants, they show as chips under the description. Press <kbd>Tab</kbd> or <kbd>Shift</kbd> + <kbd>Tab</kbd> to switch between them, or click one to use it.
- Press <kbd>Enter</kbd> or click the widget to pick it. Press <kbd>Esc</kbd> to close the picker.

## Set up lists, forms, navigation bars and media

Four guides cover the widgets that need some setup after you drop them on the board:

- [Lists and grids](../reference/widgets/lists.md): repeat one item design for every entry in a list.
- [Text fields and forms](../reference/widgets/forms.md): add a text field and check what people type.
- [Navigation bars and screen parts](../reference/widgets/navigation.md): add an app bar, drawer, floating button and bottom navigation bar.
- [Images, video and web content](../reference/widgets/media.md): show pictures, video, animations and web pages.

## Can't find a widget?

Browse every built-in widget in the [widget catalog](../reference/widgets/index.md). If a widget is missing, tell the Nowa team: open the widget picker (select an empty container and click **+**, for example), click **Request a Widget** in its search bar, describe the widget and click **Submit Request**. The Library has no such link.

:::tip Or ask Nowa AI
Try "Add a search field under the title and a list of recent orders below it." Nowa AI picks the widgets for you. You can still adjust them on the board.
:::

## Next steps

- [Find and add things with the Library](library.md): search, filter, preview and manage everything you can add.
- [Select, move and resize](select-and-edit.md) the widgets you add.
- [Change widget properties](properties.md) and wrap widgets with **Add Wrapper**.
- [Lay out widgets](layout.md) with rows, columns and stacks.
