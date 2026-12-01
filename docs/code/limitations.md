---
title: What Nowa can show on the board
description: See what the board and Play can't draw yet, how Nowa marks it with placeholders and in Problems, and how to check the real result with Run.
sidebar_label: What the board shows
keywords: [limitations, limits, placeholder, unsupported, not supported, interpreter, Kept as code, could not be loaded, board preview not accurate, not 100% accurate, Instant Play, Instant play, Load from source, Dart features, custom code, run the app]
---

The board and [Play](../test/instant-play.md) don't compile your app. Nowa reads your Dart and draws it itself, which makes them instant and means a few things look different or don't show up. None of this changes your real app: **Run** compiles everything for real, so it always shows the true result, the same one your users get when you publish.

| | Board and **Play** | **Run** |
|---|---|---|
| How it works | Nowa reads your Dart and draws it | Your real app is compiled and started |
| Your own code | Most of it. What Nowa can't read is skipped, or kept as code and shown as a placeholder | All of it |
| Packages | Those built into Nowa or [run from source](packages.md#choose-how-the-board-shows-a-package), for real. Others as placeholders | All of them, for real |

The warning icon in the play controls says it too: "In board preview is not 100% accurate, run the app to see the real output".

## What shows as a placeholder

| You see | What it means | What to do |
|---|---|---|
| A small box crossed by two lines, only as big as a widget's name | The widget comes from a package on placeholders: one that isn't built into Nowa and doesn't run from source. | In the Library, right-click the package and choose **Load from source** ([Add packages](packages.md#choose-how-the-board-shows-a-package)), or click **Run**. |
| A light blue panel with a blue crossed box and a widget's name in large letters | A widget of yours that Nowa keeps as code. Nowa couldn't read it, or you imported it as custom code. | Select it. If Nowa couldn't read it, **Details** shows **Kept as code** and the reason. |
| A small crossed box with no name | A widget that Nowa has no value for, shown as a small slot so it doesn't take over your layout. | Give it a value, or click **Run**. |

![A custom OrderStatus widget on the home screen, below the Order now button, drawn as a light blue placeholder with a blue crossed box and its name in large letters, and selected on the board. In Details, the Kept as code box (highlighted) gives the reason, Unsupported mixin: RouteAware, and lists the supported mixins for State classes.](/img/docs/code/code-limitations-1.png)

Functions that Nowa doesn't run return a stand-in value, such as `[...]` for text, `0` for a number or `false` for a true/false value. That covers a function marked [`@CustomFunction`](custom-code.md#custom-function), a method Nowa couldn't read, and any function from a package on placeholders. Each call is written to **Logs**: "calling: `<name>`" for your own code and "Calling `<name>`" for package functions.

Where a value is empty, the board fills in a stand-in so the design isn't blank. See [Design with realistic content](../design/responsive.md#design-with-realistic-content). A value that may be empty, such as an optional number, true/false value, color or enum, stays empty instead, so the widget's own default shows.

A package widget that wraps a child shows that child instead of a placeholder, and so does a method you call on a widget that gives back a widget, such as an effect. A widget that can't be drawn where a scroll view needs a sliver (a piece of a scrolling area, in a `sliver:` or `slivers:` slot) is drawn as a sliver, so the scroll view keeps working.

## What Nowa skips

When your code uses Dart that Nowa can't read yet, Nowa skips only that part and loads the rest of the file. What it skips, a method or a whole top-level function, stays in your file as you wrote it, even when Nowa rewrites the file, and the rest works normally. You see why in **Problems** or **Details**, as [described below](#how-nowa-tells-you). Nowa can't read:

| This | Try this instead |
|---|---|
| `extension type` | A class, or a regular `extension` |
| List and map destructuring, such as `final [a, b] = items;` | Read the items by index |
| Pattern assignment, such as `(a, b) = (b, a);` | Use a temporary variable |
| A `switch` case with a list or map pattern | An `if` inside the case |
| A `State` class with a Flutter mixin other than `TickerProviderStateMixin`, `SingleTickerProviderStateMixin`, `WidgetsBindingObserver`, `RestorationMixin` or `AutomaticKeepAliveClientMixin`, such as `RouteAware` | Remove the mixin to see the widget on the board, or check it with **Run** |

These do work: `sync*` and `async*` generators with `yield`, record and object destructuring at any depth (`final (a, (b, c)) = pair;`, `for (final MapEntry(:key, :value) in map.entries)`), a `switch` that matches constants, `||`, `&&`, relational (`> 5`), record or object patterns, with or without a `when` guard, records that compare by their values, enhanced enums, your own mixins and redirecting constructors. An `is` check narrows the value inside the same `&&`, `? :` or `if`, as in `other is Trip && other.id == id`.

### Classes that extend Flutter classes

Widgets, `State` and `ChangeNotifier` classes work as you'd expect. You can also extend many Flutter classes, such as `CustomPainter`, `CustomClipper`, `Color`, `ShapeBorder`, `TextInputFormatter`, `NavigatorObserver`, `PopupRoute`, `SliverPersistentHeaderDelegate`, `SingleChildLayoutDelegate`, `ScrollController`, `ScrollBehavior`, `Tween`, `Curve`, `RenderBox`, `FocusNode`, `PreferredSizeWidget`, `InheritedWidget` and `Equatable`. A Flutter class Nowa can't take over, such as `TextStyle` in `class BrandStyle extends TextStyle`, loads, but its objects aren't real ones. Where Flutter needs the real class, the board uses what the object wraps, for example an inner `ImageProvider`, or a placeholder of that class, so the screen keeps drawing. **Problems** warns about it.

### Imports and packages

- `package:` imports are the best supported form. `part` isn't followed, but a `part of` file uses its library's imports. When Nowa rewrites a file you changed visually, it keeps the `library;`, `part '...';` and `part of '...';` lines and adds no generated imports to a part file.
- `show` is ignored, so a `show` import brings in the whole file. A conditional import, such as `if (dart.library.io)`, uses its default file.
- Nowa loads the packages you list under `dependencies`, but not `dev_dependencies`, packages from another host or the packages your packages depend on. See [How Nowa loads your packages](packages.md#how-nowa-loads-your-packages).

### What runs differently

- In a constructor's initializer list, `assert(...)` doesn't run. `super(...)` runs the parent constructor when the parent is a plain class of your own. To a widget, a `State` or most Flutter classes, it passes on only its named arguments, read like `super.name`: set other fields directly, or use `super.name` parameters.
- When a `catch` catches an object of a class you wrote, reading its fields gives `null`.

## How Nowa tells you

- **Placeholders.** See the table above.
- **Details.** Select a widget Nowa kept as code. **Kept as code** shows why. You see nothing there for code you imported as custom code on purpose.
- **Problems.** Click the error count in the status bar. For your own code, it lists a function, enum or other declaration that Nowa couldn't load as `'<name>' could not be loaded: <reason>`. It also lists a warning like `'BrandStyle' extends 'TextStyle', which Nowa can read but cannot construct.` and every syntax error, one per problem. Nowa keeps the text of a file with a syntax error as you wrote it. See [Find and fix problems](../test/problems.md).

Beyond those, **Problems** checks only code Nowa generated. To include your own code, click the filter button (**Which code Nowa checks**) and choose **All files**. Those checks read your code the way the board does, so a problem can be a false alarm. For an exact check, switch to **From Code Analysis** and click **Run Code Check**, which runs `flutter analyze`.

## Check the real result

Click **Run**. Your own code, your packages and anything the board can't draw run for real, as in the app you publish. If **Run** reports an error, [Run your app](../test/run.md) explains each one.

## Next steps

- [Write your own code](custom-code.md): control what the board shows for your functions.
- [Add packages](packages.md): see which packages show for real on the board.
- [Play your app instantly](../test/instant-play.md): tap through your screens and your whole app without a build.
- [Run your app](../test/run.md): see the real result.
