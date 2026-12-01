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

Under **Packages**, the list starts with your own project, then **Flutter** (Flutter's widgets and Nowa's own), then each package in your `pubspec.yaml` with its version. The icon at the end of a row tells you [how the board shows that package](#choose-how-the-board-shows-a-package). Expand a package to see what it offers and drag its widgets onto the board. To find one, type its name in the search box.

New projects start with seven: `material_ui` and `cupertino_ui` (Flutter's Material and Cupertino widgets), `nowa_runtime` (Nowa's own helpers), `provider` (app-wide data), `shared_preferences` (values saved on the device), `dio` (calls to web APIs) and `go_router` (moving between screens). Leave `nowa_runtime` in place, because the code Nowa writes imports it.

![The Library showing the project's packages: the Show packages button and the Add package button next to the Packages heading are highlighted. The fl_chart row shows the Placeholders icon, and its menu is open with Load from source highlighted, above Change version, Show in pubspec and Remove.](/img/whats_new/3.18-library-packages.png)

## Add a package

1. Click **Add package**, the **+** on the **Packages** heading. The **New Package** dialog opens.
2. Start typing the package name. Nowa suggests matching packages from pub.dev. Pick one, or type the full name.
3. Check the version. Nowa fills in the latest one as a caret version such as `^2.1.0`, where `^` means this version or any newer one that stays compatible with it. Change it if you need another.
4. Click **Add**. A card at the bottom right shows "Adding `<name>`..." while Nowa works, then the package appears in the list.

Nowa adds the package to `pubspec.yaml`, loads it so the board knows what it offers, and refreshes **Problems**.

The dialog tells you what's wrong: "This field is required" for an empty name or version, "Package is already installed" for a name that's already in the list, and a red error when pub.dev has no package with that name.

A few packages need phone permissions, such as `geolocator` for location. For those, **Add Missing Dependencies** opens with "Package `<name>` requires the following dependencies" and lists each one. Click **Add** to turn them on, or **Cancel** to stop adding the package. The same dialog appears when you add a widget that needs a package. See [Add widgets](../design/add-widgets.md#add-a-widget-that-needs-a-package).

## Change a version

1. Right-click the package and choose **Change version** (<kbd>F2</kbd>). The version turns into a text field.
2. Type the new version, such as `^3.0.0`, and press <kbd>Enter</kbd>. Nowa updates `pubspec.yaml` and loads the package again at that version.

In a local project Nowa also runs `flutter pub get`, Flutter's command that downloads the packages listed in `pubspec.yaml`.

Only a package from pub.dev has a version to change. A package from a Git repository or a folder on your computer shows **git** or **workspace** instead, and its menu has no **Change version**: edit its entry in `pubspec.yaml` if you need to.

## Remove a package

Right-click the package, choose **Remove** and confirm "Remove `<name>`? Code that uses it stops working until it comes back." Nowa removes it from `pubspec.yaml` and unloads it. In a local project it also runs `flutter pub get`.

Code that still imports the package shows a problem: `'<name>' is imported but is not in the pubspec.` Remove the import, or click **Fix** in **Problems** to add the latest version back.

With the **View Only** role, you can see the packages but not add, change or remove them.

## Choose how the board shows a package

The icon at the end of a package's row says how the board draws it. Hover it for details.

| Icon | What the board shows |
|---|---|
| Bolt (**Built into Nowa**) | Nowa has its own support for the package, such as `provider`, `go_router`, `dio`, `flutter_svg`, `lottie` or `google_fonts`. A warning icon means your `pubspec.yaml` asks for a version Nowa doesn't ship: the board uses Nowa's, and the tooltip names both. |
| Code (**Runs from source**) | Nowa runs the package's own code, so its widgets look and work as in your app. A warning icon (**Runs from source, with problems**) means part of it didn't load. |
| Square (**Placeholders**) | Placeholders for its widgets and stand-in values for its functions. See [What Nowa can show on the board](limitations.md). |

Fourteen popular packages, such as `shimmer`, `percent_indicator`, `flutter_rating_bar`, `badges` and `flutter_slidable`, run from source in every project. Others start on placeholders: right-click one and choose **Load from source** to see its widgets for real. Big packages such as `fl_chart` and `flutter_quill` take several seconds to load, which is why they don't start that way. **Use placeholders** puts a package back, and Nowa saves your choice in the project for everyone.

If a package can't run from source, its icon turns red (**Could not load from source**) and the tooltip gives the reason. Right-click it for **Retry loading from source**, or **Copy diagnostics** to copy the details for a support request. A plugin, a package with code that runs on the phone itself such as camera or location access, can't run from source. **Run** always shows every package for real.

## How Nowa loads your packages

- **pub.dev, Git and path packages.** Nowa loads the packages under `dependencies` that list a version. Packages with a `git:` or `path:` source are listed too, and in a local project Nowa loads them from where `flutter pub get` put them. An `sdk:` package, one that ships with Flutter itself such as `flutter_localizations`, counts as installed and has no row of its own. A package from another host isn't loaded, and **Problems** says `'<name>' is in the pubspec from a source Nowa does not load, so nothing it defines is available.` Anything under `dev_dependencies` (packages used only by tests and tools, not by your app's code) isn't loaded either. If your code imports a dev dependency, **Problems** says `'<name>' is a dev dependency, so Nowa does not load it. Move it to dependencies to use it in lib/.`
- **Only the packages you list.** Packages that your packages depend on aren't loaded for you. If your code imports one, add it to your list too.
- **After the project opens.** Packages load in the background, with a progress card at the bottom right. **Problems** shows "Loading packages..." and reports nothing until they finish.
- **When one won't load.** Its row shows **Not loaded**, and **Problems** says `'<name>' is installed but failed to load, so nothing it defines is available:` and gives the reason. Click **Fix** to load it again without reopening the project.
- **`nowa_runtime`.** Nowa raises it to the version your Nowa release needs (`^0.4.0` in Nowa 3.18) when your version rules that one out. A project not yet [updated for Flutter 3.50.1](#flutter-update) keeps its own version.

## Update for Flutter 3.50.1 {#flutter-update}

Flutter 3.50.1 moves Material and Cupertino into their own packages, `material_ui` and `cupertino_ui`. New projects start on them. An older project keeps building as it is, and the **Update for Flutter 3.50.1** card at the bottom right offers the move each time you open it.

1. Click **Update**. In a project without Git, it reads **Set up Git & update**: Nowa sets up Git first, so the update can be undone.
2. Nowa commits your pending changes as "Before the Flutter 3.50.1 update", adds the two packages, rewrites your imports, moves packages such as `nowa_runtime`, `go_router` and `google_fonts` to their new releases and, if Android builds need it, updates your Android files.
3. Nowa checks your project and says what's left to fix, which **Problems** lists. Click **Fix with AI** to hand it to Nowa AI.

The update itself stays uncommitted: read it in the [Git panel](git.md) (**Review changes**), and discard its changes there to undo it. Close the card (**Later**) to put the update off until you next open the project.

Some package releases need the update, such as `go_router` 18 or `flutter_stripe` 15, which Stripe uses. Adding one to an older project shows the card with "`<name>` needs this update.", and if you put the update off, the package isn't added.

## Other updates for older projects {#page-indicator-migration}

Older versions of `nowa_runtime` came with a few things your project now keeps itself. When you open a project that still relies on them, Nowa shows a notice with one button, **Migrate**:

- **Page indicator migration**: "nowa_runtime no longer includes smooth_page_indicator. Nowa will add it to your pubspec and import it in `<files>`." Nowa adds `smooth_page_indicator`, the package that draws the dots of a Page View, and imports it where it's used. If adding the package fails, a red message reads "Could not add smooth_page_indicator to the pubspec" and the notice stays open.
- **Web View update**: Nowa adds `lib/nowa/nowa_web_view.dart` and the `webview_flutter`, `webview_flutter_web` and `url_launcher` packages, and imports the web view in your screens, which look and work the same. If that fails, the project stays as it was and the notice comes back next time.

## Edit pubspec.yaml yourself

`pubspec.yaml` is a normal file in [code mode](code-mode.md). Right-click a package in the Library and choose **Show in pubspec** to open the file in code mode at that package's line. To have Nowa load a new package right away, add it in the Library instead. After you change `pubspec.yaml` by hand, click **Pub get** (the terminal icon) in the **Logs** tab of the **Console** to fetch the packages. See [Run your app](../test/run.md#read-the-logs).

When `pubspec.yaml` or `pubspec.lock` changes some other way, for example after a Git pull, an edit by Nowa AI or, in a local project, an edit in another editor, Nowa applies the added, removed and changed packages without reopening the project. If that fails, **Logs** says "Could not apply the packages changed outside Nowa:" followed by the error.

Nowa also keeps the `assets` and `fonts` lists in `pubspec.yaml` in step with your `assets/` folder. See [Images, videos and other files](../design/assets.md).

:::tip Or ask Nowa AI
Try "Add the `intl` package and show each order's date as 12 March 2026." Nowa AI can add and remove packages for you. In **Plan** mode it only writes the plan.
:::

## Next steps

- [Write your own code](custom-code.md): wrap a package's widgets and functions in your own code.
- [What Nowa can show on the board](limitations.md): see what the board draws from packages.
- [Find and fix problems](../test/problems.md): read the package messages in **Problems**.
- [Run your app](../test/run.md): see every package working for real.
