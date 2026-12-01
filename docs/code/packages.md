---
title: Add packages
description: Add, update and remove pub.dev packages in the Library, choose how the board shows them, and update older projects for Flutter 3.50.1.
sidebar_label: Packages
keywords: [packages, pub.dev, pubspec, dependencies, add package, remove package, update package, change version, package version, pub get, Show packages, Add package, Load from source, Use placeholders, run from source, placeholders, Packages settings, Add New Package, Update for Flutter 3.50.1, Flutter 3.50, material_ui, cupertino_ui, plugin, library, dev dependency]
---

Packages are ready-made building blocks from [pub.dev](https://pub.dev), Flutter's package site, such as animations, charts or date tools. They save you from writing that code yourself. Add one in the Library and Nowa writes it into your `pubspec.yaml` (the project's settings file, which lists the packages your app uses), loads it so the board can draw it, and checks your project for you.

## See your packages {#open-the-packages-page}

1. Open the [Library](../design/library.md): click **Library** in the left sidebar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>2</kbd>.
2. Click **Show packages**, the box icon to the right of the **Widgets** and **All** chips. Click it again (**Show the project**) to go back.

Under **Packages**, the list starts with your own project, then **Flutter** (Flutter's widgets and Nowa's own), then each package in your `pubspec.yaml` with its version. The icon at the end of a row tells you [how the board shows that package](#choose-how-the-board-shows-a-package). Expand a package to see what it offers, and drag its widgets onto the board like any other. To find a package, type its name in the search box.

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

The board doesn't build your app, so Nowa draws each package's widgets in one of three ways. The icon at the end of the package's row says which. Hover it for details.

| Icon | What the board shows |
|---|---|
| Bolt (**Built into Nowa**) | Nowa has its own support for the package, such as `provider`, `go_router`, `dio`, `shared_preferences`, `flutter_svg`, `lottie`, `rive`, `gap`, `flutter_animate`, `google_fonts` and `smooth_page_indicator`. A warning icon instead means your `pubspec.yaml` asks for a version Nowa doesn't ship: the tooltip names both, and the board uses Nowa's. |
| Code (**Runs from source**) | Nowa runs the package's own code, so its widgets look and work as in your app, on the board and when you play your app. A warning icon (**Runs from source, with problems**) means part of it didn't load, and the tooltip says what. |
| Square (**Placeholders**) | Its widgets show as placeholders and its functions return stand-in values. See [What Nowa can show on the board](limitations.md). |

Fourteen popular packages run from source in every project: `animate_do`, `animated_text_kit`, `badges`, `dotted_border`, `flutter_html`, `flutter_rating_bar`, `flutter_slidable`, `flutter_spinkit`, `flutter_staggered_animations`, `flutter_widget_from_html_core`, `like_button`, `markdown_widget`, `percent_indicator` and `shimmer`. Any other package starts on placeholders. To see its widgets for real, right-click it and choose **Load from source**. Its row shows a spinner while Nowa reads the package, then the code icon. Big packages such as `fl_chart` and `flutter_quill` work too, but take several seconds to load, which is why they don't start that way.

**Use placeholders** puts a package back. Nowa saves your choice in the project, so it's the same for everyone who opens it.

If a package can't run from source, its icon turns red with **Could not load from source** and the reason, and the board keeps its placeholders. Right-click it for **Retry loading from source**, or **Copy diagnostics** to copy the details for a support request. A plugin, a package with code that runs on the phone itself such as camera or location access, always stays on placeholders. **Run** shows every package for real.

## How Nowa loads your packages

- **pub.dev, Git and path packages.** Nowa loads the packages under `dependencies` that list a version. Packages with a `git:` or `path:` source are listed too, and in a local project Nowa loads them from where `flutter pub get` put them. An `sdk:` package, one that ships with Flutter itself such as `flutter_localizations`, counts as installed and has no row of its own. A package from another host isn't loaded, and **Problems** says `'<name>' is in the pubspec from a source Nowa does not load, so nothing it defines is available.` Anything under `dev_dependencies` (packages used only by tests and tools, not by your app's code) isn't loaded either. If your code imports a dev dependency, **Problems** says `'<name>' is a dev dependency, so Nowa does not load it. Move it to dependencies to use it in lib/.`
- **Only the packages you list.** Packages that your packages depend on aren't loaded for you. If your code imports one, add it to your list too.
- **After the project opens.** Packages load in the background, with a progress card at the bottom right. **Problems** shows "Loading packages..." and reports nothing until they finish.
- **When one won't load.** Its row shows **Not loaded**, and **Problems** says `'<name>' is installed but failed to load, so nothing it defines is available:` and gives the reason. Click **Fix** to load it again without reopening the project.
- **`nowa_runtime`.** Nowa raises it to the version your Nowa release needs (`^0.4.0` in Nowa 3.18) when your version rules that one out. A project not yet [updated for Flutter 3.50.1](#flutter-update) keeps its own version.

## Update for Flutter 3.50.1 {#flutter-update}

Flutter 3.50.1 moves Material and Cupertino out of Flutter into their own packages, `material_ui` and `cupertino_ui`. New projects start on them. An older project keeps building as it is, and you can move it over whenever you're ready. When you open one, the **Update for Flutter 3.50.1** card shows at the bottom right.

1. Click **Update**. In a project without Git, the button reads **Set up Git & update**: Nowa sets up Git first so the update can be undone.
2. Nowa commits the changes you already have as "Before the Flutter 3.50.1 update". Then it adds `material_ui` and `cupertino_ui`, rewrites your imports, moves `nowa_runtime`, `go_router`, `google_fonts`, `flutter_stripe`, `youtube_player_flutter` and `pin_code_fields` to their new releases and, if Android builds need it, updates your Android files.
3. Nowa checks your project. The card says "Your project is updated, with nothing left to fix.", or how many errors are left, which **Problems** lists. Click **Fix with AI** to hand them to Nowa AI.

The update itself stays uncommitted, so you can read every change in the [Git panel](git.md) (**Review changes**). To undo it, discard those changes there. Close the card (**Later**) to put the update off until you next open the project.

Some package releases need the update, such as `go_router` 18 or `flutter_stripe` 15, which Stripe uses. In a project that isn't updated, adding one shows the card with "`<name>` needs this update." If you put it off, the package isn't added.

## Other updates for older projects {#page-indicator-migration}

Older versions of `nowa_runtime` came with a few things your project now keeps itself. When you open a project that still relies on them, Nowa shows a notice with one button, **Migrate**:

- **Page indicator migration**: "nowa_runtime no longer includes smooth_page_indicator. Nowa will add it to your pubspec and import it in `<files>`." Nowa adds `smooth_page_indicator`, the package that draws the dots of a Page View, and imports it where it's used. If adding the package fails, a red message reads "Could not add smooth_page_indicator to the pubspec" and the notice stays open.
- **Web View update**: Nowa adds `lib/nowa/nowa_web_view.dart` and the `webview_flutter`, `webview_flutter_web` and `url_launcher` packages, and imports the web view in your screens, which look and work the same. If that fails, a red message starts with "Could not update the Web View", the project stays as it was, and the notice comes back next time.

## Edit pubspec.yaml yourself

`pubspec.yaml` is a normal file in [code mode](code-mode.md). Right-click a package in the Library and choose **Show in pubspec** to open the file in code mode at that package's line. To have Nowa load a new package right away, add it in the Library instead. After you change `pubspec.yaml` by hand, click **Pub get** (the terminal icon) in the **Logs** tab of the **Console** to fetch the packages. See [Run your app](../test/run.md#read-the-logs).

When `pubspec.yaml` or `pubspec.lock` changes some other way, for example after a Git pull or a branch switch, an edit by Nowa AI or, in a local project, an edit in another editor, Nowa loads the packages added, unloads the ones removed and reloads the ones whose version changed, without reopening the project. If that fails, **Logs** says "Could not apply the packages changed outside Nowa:" followed by the error.

Nowa also keeps the `assets` and `fonts` lists in `pubspec.yaml` in step with your `assets/` folder. See [Images, videos and other files](../design/assets.md).

:::tip Or ask Nowa AI
Try "Add the `intl` package and show each order's date as 12 March 2026." Nowa AI can add and remove packages for you. In **Plan** mode it only writes the plan.
:::

## Next steps

- [Write your own code](custom-code.md): wrap a package's widgets and functions in your own code.
- [What Nowa can show on the board](limitations.md): see what the board draws from packages.
- [Find and fix problems](../test/problems.md): read the package messages in **Problems**.
- [Run your app](../test/run.md): see every package working for real.
