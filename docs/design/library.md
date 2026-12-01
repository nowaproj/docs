---
title: Find and add things with the Library
description: Search your screens, components and assets, Nowa's own widgets and your packages in one panel, then drag a row onto the board, insert it or open it.
sidebar_label: Library
keywords: [library, library panel, widgets panel, widget picker, search, find a widget, add a widget, go to a widget, insert, widgets chip, all chip, filter, show packages, packages, flutter, built-in, assets, upload assets, view, tree, list, grid, rename, delete, show in code, add menu, ctrl k, ctrl o, files panel]
---

The Library is one panel for everything you can put on your board: your own screens and components, your images and other files, Nowa's own widgets and the widgets your packages bring. Search it, drag a row onto the board, or press <kbd>Enter</kbd> to drop a widget where your pointer last was. It's also where you rename, organize and delete your screens and components, and manage your packages.

## Open the Library

Click **Library**, the second icon in the left sidebar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>2</kbd>. At the top are **Add** (+) and **View**, then the search field, the **Widgets** and **All** chips and **Show packages**, then the rows.

![The Library opened from the second sidebar icon (highlighted): Add (+) and View in the header, the Go to... search field, the Widgets chip (on), the All chip and Show packages, then the Project group with the pages folder (HomePage) and the DrinkCard component, and the Assets group, with Upload assets on its heading, listing latte.jpg, logo.png and matcha.jpg.](/img/docs/design/design-library-1.png)

In code mode, **Files** takes the Library's place (see [Manage project files](../code/files.md)). A phone-sized window has no Library (see the [phone layout](../get-started/mobile.md)).

## Choose where to look

At first the Library shows your project in two groups:

- **Project**: your screens and components, in folders such as `pages`. A red number counts the errors in a row or folder. Named versions of a component that were set up in code sit under it.
- **Assets**: your images, fonts, videos and other files, in the folders of your `assets` folder. Its **Upload assets** button adds files from your computer.

The chips choose what your project shows. **Widgets**, the default, lists screens, components and widgets, so the rest of your project stays out of the way. **All** lists every kind, such as models (descriptions of your data, such as a recipe), global states (data every screen shares), functions, enums and variables, and private items, whose names start with an underscore (`_`). Assets show either way.

**Show packages**, the box icon next to the chips, swaps your project for the **Packages** list: your project, **Flutter**, then each package your project uses (add-ons that bring extra widgets and features), with its version. **Flutter** holds Nowa's own widgets in groups such as **Basic**, **Buttons** and **Layout**, then Flutter's libraries, with **Material** (Google's design style) and **Cupertino** (Apple's iOS style) first. Click the icon again (**Show the project**) to come back. To add, update or remove a package, see [Add packages](../code/packages.md).

![The Library with Show packages on (highlighted) next to the Widgets and All chips. Under the Packages heading, with its Add package (+) button, are the project my_app, Flutter and the project's packages with their versions and status icons. The right-click menu of fl_chart is open with Load from source, Change version, Show in pubspec and Remove.](/img/whats_new/3.18-library-packages.png)

**View** sets how rows are laid out: **Tree** keeps the folders, **List** flattens them into one list, and **Grid** shows each widget as a preview tile.

## Find something

Type in the search field. It looks in your project, your assets and every package, whatever **Show packages** says, and lists every name that contains what you typed. The hint tells you what <kbd>Enter</kbd> does.

| Hint | How you get it | <kbd>Enter</kbd> | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Enter</kbd> |
|---|---|---|---|
| **Go to...** | The default, or <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>O</kbd> | Opens the result | Inserts it |
| **Add...** | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> or the **Widget** tool | Inserts the result | Opens it |

**Add...** lasts until you add something, click a row or leave the panel. In code mode, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>O</kbd> opens **Search for a file** instead (see [Manage project files](../code/files.md)).

Results come in groups, in the order **Project**, **Assets** and **Packages** (where Nowa's and Flutter's widgets are), with a count at the end of each heading. In a group, Nowa's own picks come first, then the closest matches.

Nowa highlights the first result as you type, and <kbd>Enter</kbd> acts on the highlighted row, so check it first. In a new project, for example, `button` highlights Nowa's own **Button**.

A group shows 100 rows, then a row such as **Show all 250**. With **Widgets** on, rows such as **Show 3 more of other kinds** and **Show 2 private matches** reveal what it hides. When nothing matches, the panel says **No matches**.

## Add something to the board

You need an open board, screen or component. Without one, Nowa says "Open a screen, a component or a board to insert into".

1. Click **Widget** in the toolbar or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd>. The Library opens with the search ready, and the field reads **Add...**.
2. Type part of a name, such as `button`. Check the highlighted result and press <kbd>↓</kbd> until it's the one you want.
3. Press <kbd>Enter</kbd>. The widget lands where your pointer last was on the board, and the keys go back to the board, so you can keep working right away.

![The Library in add mode with button typed in the search field: nothing in the project matches, so the results sit under the Packages heading with its count (47), and Nowa's own Button, the first result, is highlighted, followed by Icon Button, Floating Button and Popup Menu Button.](/img/docs/design/design-library-2.png)

You can also:

- Right-click a row and choose **Insert**, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Enter</kbd> on it.
- Drag a row onto the board. The Library stays open and the board shows where it will land. See [where a dragged widget lands](select-and-edit.md#where-a-dragged-widget-lands).

A double-click doesn't add. The first click ends **Add...**, and the second opens the row if it has something to open.

**Insert** works for widgets: your screens and components, and the widgets of Nowa, your packages and Flutter. To place an asset, drag it onto the board. See [Images, videos and other files](assets.md).

If a widget needs a package your project doesn't have yet, **Add Missing Dependencies** opens, before the widget lands when you insert it and right after the drop when you drag it. Click **Add** and Nowa adds the package.

## Preview a row

Click a row, or move to it with the arrow keys, and a details card opens beside the panel. It shows a preview, the name, the kind and where it lives (for example **Component · lib/components**), and the first lines of its description. It's a quick way to check you've got the right one before you add it. To write a description for a screen or component, use **Add description** in **Details**.

Nowa's own widgets, your screens and components, and most assets show a preview, and other rows show an icon. Once the card is open, it follows your pointer from row to row. Press <kbd>Esc</kbd> on a row to put it away. The **Grid** view shows the previews as tiles instead, so it has no card.

## Open, rename, delete and move

Right-click a row for its menu.

| Entry | What it does |
|---|---|
| **Insert** | Adds the widget to the open board. Key: <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Enter</kbd>. |
| **Open** | Opens it on its own: a screen or component in place of the board, and an asset, such as an image, so you can look at it. Key: <kbd>Enter</kbd>, or double-click the row. Nowa's own widgets and Flutter's have nothing to open, so they have no **Open**. |
| **Upload assets...** | On a folder in `assets`: choose files from your computer to add to it. |
| **Rename** | Edits the name in place. Press <kbd>Enter</kbd> to save. Key: <kbd>F2</kbd>. For a screen, component or asset, Nowa updates every place that uses it for you. |
| **Delete** | Asks **Are you sure you want to delete ProductCard?** with **Cancel** and **Yes**. If something uses it, Nowa lists the places and asks again (**Cancel** or **Remove**). |
| **Show in code** | Switches to code mode and shows its code, for when you work with code. |

**Rename**, **Delete** and **Show in code** work on your own rows, under **Project** and **Assets**, and folders have no **Show in code**. The widgets of **Flutter** and your packages can't be renamed or deleted, and a package's own row has a menu of its own, with **Change version** and **Remove** (see [Add packages](../code/packages.md)). Made a mistake? While the Library has focus, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> undoes a rename or a delete.

To tidy up, drag a row onto a folder. Screens and components move between the folders of your project, and assets between the folders of `assets`, with the widgets that use them following along. Working in the code? See [What Nowa adds to your code](../code/generated-code.md#project-files).

The Library works on one row at a time, and the Delete key doesn't act on its rows, so use the menu. With the **View Only** role, you can search, preview and open rows, but not add, insert, rename, move or delete anything.

## Create things from the Library

Click **Add** (+) in the header and choose what to make.

| Entry | What it does |
|---|---|
| **New Widget...** | Opens the template picker for a screen or component. The new one opens on its own, ready to design. See [Start from a template](templates.md). |
| **New Folder...** | Makes a folder inside the folder of the row you highlighted last, or at the top of **Project**. |
| **New Model...** | Makes a model: a description of one kind of data, such as a recipe with a title and a cooking time. See [Data models](../logic/models.md). |
| **New Global State...** | Makes a global state: data every screen of your app can share, such as the items in a cart. See [Share data across your app](../logic/global-state.md). |
| **Generate Models From Json...** | Builds models from a sample of your data in JSON, the text format most web services use. |
| **API Collection...** | Creates a REST API collection, to connect your app to a web service. See [Connect a REST API](../integrations/rest-api/index.md). |
| **Import Dart code...** | For people who code: brings Dart code you wrote into your project. See [Write your own code](../code/custom-code.md#import-dart-code). |
| **Upload Assets...** | Choose files to add to the highlighted `assets` folder, or to `assets`. |

## Use the keyboard

- Type a letter, digit or symbol while a row is focused to jump into the search, and keep typing.
- <kbd>↓</kbd> moves from the search into the results. <kbd>↑</kbd> on the first result stops on its group heading, and one more <kbd>↑</kbd> goes back to the search.
- In the search field, <kbd>Esc</kbd> clears the search. On an empty search it gives the keys back to the board, so shortcuts work again. On a row, <kbd>Esc</kbd> puts the details card away.
- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> works in the Library too: it clears the search and switches it to **Add...**.
- <kbd>Enter</kbd>, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Enter</kbd> and <kbd>F2</kbd> work as in [Find something](#find-something) and the menu above.

:::tip Or ask Nowa AI
Try "Create a ProductCard component with an image, a title and a price, and use it on the Home screen." The new component then shows up in the Library, where you can open it and fine-tune it.
:::

## Next steps

- [Add widgets](add-widgets.md): the toolbar tools, drag and drop, and pasting.
- [Build reusable components](components.md): make a component and use it again.
- [Images, videos and other files](assets.md): add and use your assets.
- [Keyboard shortcuts](../reference/shortcuts.md): every key in one place.
