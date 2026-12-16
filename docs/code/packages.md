---
title: Add packages
description: Add, update and remove pub.dev packages in the Library, choose how the board shows them, and update older projects for Flutter 3.50.1.
sidebar_label: Packages
keywords: [packages, pub.dev, pubspec, dependencies, add package, remove package, change version, pub get, Show packages, Load from source, Use placeholders, placeholders, Packages settings, Add New Package, Update for Flutter 3.50.1, material_ui, cupertino_ui, plugin, dev dependency]
---

Packages are ready-made building blocks from [pub.dev](https://pub.dev), Flutter's package site, such as animations, charts or date tools. They save you from writing that code yourself. Add one in the Library and Nowa writes it into your `pubspec.yaml` (the project's settings file, which lists the packages your app uses), loads it so the board can draw it, and checks your project for you.

## See your packages {#open-the-packages-page}

1. Open the [Library](../design/library.md): click **Library** in the left sidebar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>2</kbd>.
2. Click **Show packages**, the box icon to the right of the **Widgets** and **All** chips. Click it again (**Show the project**) to go back.

Under **Packages** you see your own project, then **Flutter** (Flutter's widgets and Nowa's own), then each package in your `pubspec.yaml` with its version and an icon that tells you [how the board shows it](#choose-how-the-board-shows-a-package). Expand a package to see what it offers and drag its widgets onto the board.

New projects start with seven packages, among them `material_ui` and `cupertino_ui` (Flutter's Material and Cupertino widgets) and `nowa_runtime` (Nowa's own helpers). Leave `nowa_runtime` in place, because the code Nowa writes imports it.

![The Library showing the project's packages: the Show packages button and the Add package button next to the Packages heading are highlighted. The fl_chart row shows the Placeholders icon, and its menu is open with Load from source highlighted, above Change version, Show in pubspec and Remove.](/img/whats_new/3.18-library-packages.png)

## Add a package

1. Click **Add package**, the **+** on the **Packages** heading. The **New Package** dialog opens.
2. Start typing the package name. Nowa suggests matching packages from pub.dev. Pick one, or type the full name.
3. Check the version. Nowa fills in the latest one as a caret version such as `^2.1.0`, where `^` means this version or any newer one that stays compatible with it. Change it if you need another.
4. Click **Add**. A card at the bottom right shows "Adding `<name>`..." until the package is in the list.

If a field is empty, or the package is already installed or isn't on pub.dev, the dialog says so.

A package that needs phone permissions, such as `geolocator` for location, opens **Add Missing Dependencies** first: click **Add** to turn them on, or **Cancel** to stop. See [Add widgets](../design/add-widgets.md#add-a-widget-that-needs-a-package).

## Change a version

1. Right-click the package and choose **Change version** (<kbd>F2</kbd>). The version turns into a text field.
2. Type the new version, such as `^3.0.0`, and press <kbd>Enter</kbd>. Nowa updates `pubspec.yaml` and loads the package again at that version. In a local project it also runs `flutter pub get`, Flutter's command that downloads the packages listed in `pubspec.yaml`.

A package from Git or a folder on your computer shows **git** or **workspace** instead of a version, and has no **Change version**: edit its entry in `pubspec.yaml`.

## Remove a package

Right-click the package, choose **Remove** and confirm "Remove `<name>`? Code that uses it stops working until it comes back." Nowa removes it from `pubspec.yaml` and unloads it, and in a local project runs `flutter pub get`.

Code that still imports the package shows a problem: `'<name>' is imported but is not in the pubspec.` Remove the import, or click **Fix** in **Problems** to add the latest version back.

With the **View Only** role, you can see the packages but not change them.

## Choose how the board shows a package

The icon at the end of a package's row says how the board draws it, and its tooltip says more.

| Icon | What the board shows |
|---|---|
| Bolt (**Built into Nowa**) | Nowa's own support for the package, such as `provider`, `go_router` or `google_fonts`. A warning icon means your `pubspec.yaml` asks for a version Nowa doesn't ship, and the board uses Nowa's. |
| Code (**Runs from source**) | The package's own code, so its widgets look and work as in your app. A warning icon means part of it didn't load. |
| Square (**Placeholders**) | Placeholders for its widgets and stand-in values for its functions. See [What Nowa can show on the board](limitations.md). |

Popular packages such as `shimmer`, `badges` and `percent_indicator` run from source in every project. Others start on placeholders: right-click one and choose **Load from source** to see its widgets for real. Big ones such as `fl_chart` take a few seconds to load, which is why they don't start that way. **Use placeholders** switches back. Nowa saves your choice in the project, for everyone who works on it.

If a package can't run from source, its icon turns red and the tooltip says why. Right-click it for **Retry loading from source**, or **Copy diagnostics** to send the details with a support request. A plugin, a package with code that runs on the phone itself such as camera or location access, can't run from source.

## How Nowa loads your packages

- **pub.dev, Git and path packages.** Nowa loads the packages under `dependencies` (in a local project, from where `flutter pub get` put them). An `sdk:` package that ships with Flutter, such as `flutter_localizations`, counts as installed and has no row of its own. Packages from another host and `dev_dependencies` (packages used only by tests and tools) aren't loaded: if your code imports one, **Problems** tells you.
- **Only the packages you list.** Packages that your packages depend on aren't loaded for you. If your code imports one, add it to your list too.
- **After the project opens.** Packages load in the background, with a progress card at the bottom right. **Problems** shows "Loading packages..." and reports nothing until they finish.
- **When one won't load.** Its icon turns red (**Not loaded**), and **Problems** gives the reason. Click **Fix** there to load it again without reopening the project.
- **`nowa_runtime`.** Nowa raises it to the version it needs when yours rules that one out, unless the project isn't [updated for Flutter 3.50.1](#flutter-update) yet.

## Update for Flutter 3.50.1 {#flutter-update}

Flutter 3.50.1 moves Material and Cupertino into their own packages, `material_ui` and `cupertino_ui`. New projects start on them. An older project keeps building as it is, and each time you open it, the **Update for Flutter 3.50.1** card at the bottom right offers the move.

![The Update for Flutter 3.50.1 card at the bottom right of the editor: Flutter 3.50.1 moves Material and Cupertino into their own packages, your app keeps building as it is, and Problems lists anything that needs the update first. Below that, a note that your changes are committed first as "Before the Flutter 3.50.1 update", so Discard all in the Git panel undoes only the update, then Review local changes and the Update button (highlighted). The close button (Later) at the top right is highlighted too.](/img/docs/code/code-packages-2.png)

1. Click **Update**. In a project without Git, the button reads **Set up Git & update**: Nowa sets up Git first, so the update can be undone.
2. Nowa commits your pending changes as "Before the Flutter 3.50.1 update", adds the two packages, rewrites your imports, moves packages such as `nowa_runtime` and `go_router` to their releases for Flutter 3.50.1 and, if Android builds need it, updates your Android files.
3. Nowa checks your project and says what's left to fix. **Problems** lists it, and **Fix with AI** hands it to Nowa AI.

The update itself stays uncommitted: review it in the [Git panel](git.md) (**Review changes**), and discard its changes there to undo it. To put the update off until you next open the project, close the card (**Later**).

Turning on Stripe or adding a **YouTube Player** or **Pin Code Field** needs the update too, as does a recent release of some packages, such as `go_router`. In an older project, the card then shows "`<name>` needs this update.", and if you put the update off, the package isn't added.

## Other updates for older projects {#page-indicator-migration}

An older project can rely on things that older versions of `nowa_runtime` came with, such as the dots of a Page View or the Web View. When you open one, Nowa shows a notice with one button, **Migrate**:

- **Page indicator migration**: Nowa adds `smooth_page_indicator`, the package that draws the dots, and imports it where it's used. If that fails, a red message says why and the notice stays open.
- **Web View update**: Nowa adds `lib/nowa/nowa_web_view.dart` and the packages the web view needs, and imports it in your screens, which look and work the same. If that fails, the notice comes back next time.

## Edit pubspec.yaml yourself

`pubspec.yaml` is a normal file in [code mode](code-mode.md): right-click a package in the Library and choose **Show in pubspec** to jump to its line. To have Nowa load a new package right away, add it in the Library instead. After you change `pubspec.yaml` by hand, click **Pub get** (the terminal icon) in the **Logs** tab of the **Console** to fetch the packages. See [Run your app](../test/run.md#read-the-logs).

When `pubspec.yaml` or `pubspec.lock` changes another way, such as a Git pull, an edit by Nowa AI, a save by someone else in the project or, in a local project, an edit in another editor, Nowa applies the added, removed and changed packages without reopening the project. If that fails, **Logs** says "Could not apply the packages changed outside Nowa:" followed by the error.

Nowa also keeps the `assets` and `fonts` lists in `pubspec.yaml` in step with your `assets/` folder. See [Images, videos and other files](../design/assets.md).

:::tip Or ask Nowa AI
Try "Add the `intl` package and show each order's date as 12 March 2026." Nowa AI can add and remove packages for you. In **Plan** mode it only writes the plan.
:::

## Next steps

- [Write your own code](custom-code.md): wrap a package's widgets and functions in your own code.
- [What Nowa can show on the board](limitations.md): see what the board draws from packages.
- [Find and fix problems](../test/problems.md): read the package messages in **Problems**.
- [Run your app](../test/run.md): see every package working for real.
