---
title: Use Nowa with VS Code (Hybrid approach)
description: Open the same local Flutter project in Nowa and VS Code at once, design visually in one and write code in the other, and see every save in both.
sidebar_label: VS Code
keywords: [Hybrid approach, hybrid, VS Code, Visual Studio Code, IDE, Android Studio, IntelliJ, Open in VS Code, VS Code Path, VS code Path, Set up VS Code, View in folder, custom code, local project, code command, hot reload, sync]
---

A local project is an ordinary Flutter folder, so you can open it in Nowa and in VS Code at the same time. Design screens and wire up logic visually in Nowa, write your own widgets and functions in VS Code, and watch every save show up in the other. You never copy files between the two, and you can switch between visual building and coding at any stage of your app. Earlier docs and release notes call this the **Hybrid approach**.

<Badge type="desktop" /> <Badge type="local" />

## Before you start

- A [local project](local-projects.md) open in the [desktop app](../get-started/desktop-app.md).
- VS Code installed. Nowa finds it in the usual install places by itself.
- A cloud project instead? Link a local copy with [Project Sync](local-projects.md#link-a-cloud-copy-with-project-sync). Cloud projects get [Code download](../publish/download-code.md) where local projects get **Open in VS Code**.

## Open the project in VS Code

1. In Nowa, click the code icon (`<>`) in the top bar to open [code mode](code-mode.md).
2. Click **Open in VS Code**, the icon at the right end of the tab bar above the editor, next to the preview toggle.

VS Code opens your project folder at the file you were viewing. If the open tab isn't a Dart file, it opens `lib/main.dart`.

![Nowa and VS Code side by side: on the left the desktop app in code mode on a local project, with lib/pages/home_page.dart open and the Open in VS Code icon (highlighted) at the right end of the tab bar, next to the preview toggle; on the right VS Code, opened by that icon, with the same project folder in its Explorer and home_page.dart open at the same code.](/img/docs/code/code-vs-code-1.png)

Two more shortcuts:

- In code mode, right-click a file or folder in **Files** and choose **View in folder** to show its folder in your file manager.
- Outside code mode, on a plain text file tab, click **Open in VS Code** in the details panel.

If Nowa can't find VS Code, **Set up VS Code** says so and offers **Download VS Code**, **Set its folder in Local Setup** for a copy installed somewhere else, and **Open in Nowa instead**, which opens the file in Nowa's own editor tab.

Prefer another editor? The folder is a normal Flutter project, so Android Studio, IntelliJ or any other editor can open it too. Everything on this page about syncing works the same way; **Open in VS Code** is only the shortcut Nowa builds in for VS Code.

## Set the VS Code path

Nowa opens VS Code with its `code` command (the one that opens VS Code from a terminal). It looks in the folder set here first, then where VS Code usually installs it, on a Mac inside the VS Code app itself. Set the folder only if VS Code lives somewhere else.

1. Open settings: click **Settings** in the dashboard sidebar, or in a project open the account menu (your avatar at the bottom of the left sidebar) and click **Account settings**.
2. Under **Editor settings**, click **Local setup**.
3. In **VS Code Path**, enter the folder that contains the `code` command, or click **Browse**.

The default is `/usr/local/bin` on macOS, `/usr/bin` on Linux and `C:\Program Files\Microsoft VS Code\bin` on Windows. See [VS Code's command line guide](https://code.visualstudio.com/docs/editor/command-line) for where the `code` command lives.

## What syncs and when

Nowa watches your project folder, so you never copy anything between the two tools.

| You do this | What happens |
|---|---|
| Save in Nowa (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>S</kbd>, or autosave) | Nowa writes your changes to the files in the folder, so VS Code sees them. In code mode, the edits you typed are compiled into the design on save. |
| Save a file in VS Code | Nowa notices a moment later and reloads the file. The board updates, and a new file in `lib/` shows up too. A new file in the `lib/` or `boards/` folder of a package in a workspace shows up as well. |
| Edit a file right after Nowa saves it | Your edit counts. Nowa remembers what it wrote and compares it with what is on disk, so an outside change isn't lost, however soon it comes. A save that writes a temporary file and renames it over the original counts as a change too. |
| Switch branches or pull in VS Code or a terminal | Nowa loads the changed files. When more than 50 Dart files or Nowa's project settings change at once, it reloads the whole project instead ("Files changed outside Nowa, reloading project"), unless you have unsaved edits. A changed `pubspec.yaml` or `pubspec.lock` loads the packages you added, removed or changed there, without a reload. |
| Change a file in both places before saving | If you have unsaved edits in Nowa's code editor when the file changes on disk, a banner says "This file changed while you were editing it". Click **Keep mine** or **Reload**. |

Autosave is on by default. To change how often it runs, click the save icon in the status bar (tooltip **Save options**) and use **Auto save** and **Save every**. Nowa ignores `.git/`, `build/` and `.DS_Store`, and never loads the hidden temporary files that editors create while saving, such as `.!123!main.dart`.

## What to expect from your code

Nowa reads your Dart so it can draw it, and writes it back exactly as you wrote it until you change that part visually.

- When you change something visually, Nowa rewrites only the code that changed, on save: edit one property and only that bit of code changes. Your comments, blank lines, formatting and import order stay. The first visual change to a class you wrote adds `@NowaGenerated` and an import of `package:nowa_runtime/nowa_runtime.dart`.
- Saved files follow the page width in your project's `analysis_options.yaml`.
- Code Nowa can't draw shows as a placeholder on the board. **Run** compiles everything for real, so use it to check the output.

See [Nowa and your Flutter code](index.md), [Write your own code](custom-code.md) and [What Nowa can show on the board](limitations.md) for the full rules.

## Run and use Git from either place

Run on a device or simulator from Nowa or from VS Code. When you run it from Nowa, saving in Nowa or in VS Code hot reloads the app: your change appears on the device in a moment, without restarting the app or losing your place in it ([Run on a device or emulator](../test/devices.md)). A change to `pubspec.yaml` can't hot reload, so Nowa asks you to stop the app and run it again.

To run on your own iPhone, set up signing once in Xcode. Open `ios/Runner.xcworkspace` from your project folder, add your Apple Account under **Xcode** → **Settings** → **Apple Accounts**, then select the **Runner** target and pick your team under **Signing & Capabilities**. A free personal team works for your own devices. Xcode keeps the choice in the project's `ios/` folder, and a local project runs straight from that folder, so it sticks. A cloud project's device runs use a copy that Nowa manages, so a change made there may not last. For the phone side, such as Developer Mode, see [Run on your iPhone or iPad](../test/devices.md#run-on-your-iphone-or-ipad).

Git works from either place too. Nowa's [Git panel](git.md), VS Code, GitHub Desktop and the terminal all use the same repository in your folder, so commit, push, pull or switch branches wherever you like. The panel updates when files change outside Nowa and each time you come back to Nowa, so a commit or branch switch you made elsewhere shows up.

The same goes for AI coding assistants in your editor: they change the same files, and Nowa picks up what they save.

## Next steps

- [Write your own code](custom-code.md): use the widgets and functions you write in VS Code on the board and in Circuit.
- [Edit code in Nowa](code-mode.md): make a quick change without leaving Nowa.
- [Use Git](git.md): commit and sync from Nowa's Git panel.
- [Run on a device or emulator](../test/devices.md): test on your phone or a simulator, with hot reload.
