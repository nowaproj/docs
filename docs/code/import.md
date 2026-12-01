---
title: Import an existing Flutter project
description: Bring a Flutter app you already have into Nowa from a folder or from GitHub, then keep building with Nowa AI and the visual editor.
sidebar_label: Import a project
keywords: [import project, Clone from GitHub, existing Flutter project, FlutterFlow export, monorepo, workspace, Package to open, pubspec, open existing project, bring your own code, migrate]
---

Already have a Flutter app? Bring it into Nowa and keep going with Nowa AI and visual editing, on top of the code you already wrote. Import a folder from your computer, or clone a repository from GitHub. Either way, your code stays yours: Nowa reads it and draws your screens, and only rewrites the parts you change visually.

## Before you start

- To import a folder, install the [desktop app](../get-started/desktop-app.md). **Import project** isn't in the web app.
- To keep the project on your computer, set up Flutter first. Local projects use the Flutter SDK (the toolkit that builds and runs Flutter apps) on your computer, for example to run your app. See [Set up Flutter](../get-started/desktop-app.md#setting-up-flutter-sdk).

## Choose how to bring it in

| | **Import project** | **Clone from GitHub** |
|---|---|---|
| Where it works | Desktop app only | Web and desktop app |
| What you bring | A Flutter folder on your computer | A repository from your connected GitHub account |
| What you get | A cloud project (an uploaded copy), or a local-only project (your folder, opened in place) | A cloud project, or with **Local-only** (desktop app) a local project cloned to your computer |
| What it needs | A `pubspec.yaml` in the folder (the settings file every Flutter project has) | A plan with GitHub and a connected GitHub account |

Both start from the arrow next to **New project** on the dashboard. Not sure which to pick? Use **Import project** for a folder that's already on your computer, and **Clone from GitHub** when the code lives in a GitHub repository.

## Import a project from a folder

<Badge type="desktop" />

1. Click the arrow next to **New project** and choose **Import project**.
2. Next to **Project folder**, click **Browse** and pick your Flutter project's folder. You can also type or paste a path: Nowa reads the folder as soon as you stop typing.
3. If a **Package to open** menu appears, pick the package to edit. See [Work with a monorepo](#work-with-a-monorepo).
4. Choose where the project lives:
   - To upload a copy to your Nowa account, keep the default. The footer reads "Imported to the cloud — run, share and build from anywhere." The workspace chip at the top of the dialog picks which workspace gets the copy.
   - To keep your folder where it is, expand **Advanced** and click **Local-only project**. The footer reads "Imported locally — stays on this device, no cloud features."
5. Click **Import project**. The project opens, ready for you to design and prompt.

![The Import project dialog for a pub workspace folder: the Project folder path with Browse and the open Package to open menu (highlighted) listing the workspace root as Workspace root, admin_app as App, shop_app as Has boards (selected) and ui_kit as Library. The menu covers most of the locked Local-only project card under Advanced, and the footer reads Imported locally — git and the other packages stay reachable.](/img/docs/code/code-import-1.png)

What to know before you click **Import project**:

- The folder needs a `pubspec.yaml`, which is how Nowa knows it's a Flutter project. Without one, the dialog says "No pubspec.yaml here — Nowa can only import a Flutter project folder."
- A cloud import uploads a copy and leaves your folder alone. It skips `.git/`, `build/`, `.dart_tool/` and `.idea/`, so the copy starts without Git history. To keep history, import as local-only.
- A local-only import opens your folder in place. Nowa doesn't copy it, so you can keep editing the same folder in [VS Code](vs-code.md). The project is listed under **On this device**.
- Monorepos, and projects inside a bigger Git repository, are always local-only. The **Local-only project** card is locked and the footer reads "Imported locally — git and the other packages stay reachable."

## Clone from GitHub

Before you start:

- Connect your GitHub account in [Connect GitHub](github.md), or in the dialog itself, which says "Connect GitHub to pick a repository" until you do.
- Use a plan with GitHub. Otherwise Nowa shows **Time to level up** with an **Upgrade** button.

Then:

1. Click the arrow next to **New project** and choose **Clone from GitHub**.
2. Pick a repository in the list. Type in **Search repositories** to filter it. If you can't find yours, click **Manage your connected repositories** to choose which repositories Nowa can see on GitHub.
3. Check the **Project name**. It starts as the repository name, and it's the name Nowa shows. If you then pick another repository, the name stays, so change it yourself.
4. Choose where the clone goes. The chip at the top picks the workspace for a cloud project. In the desktop app, tick **Local-only** to clone to your computer instead. Nowa puts the clone in a folder named after the repository, inside your **Default Projects Path** from **Local setup**.
5. Click **Clone project**. It turns on once a repository is selected. A timer shows how long the clone has run. The project opens when it finishes.

The new project stays connected to the repository, with its history and branches, so you can commit and click **Sync** in the [Git](git.md) panel right away.

![The Clone from GitHub dialog in the web app, with the Personal workspace chip at the top: the repository list (highlighted) with Search repositories, one private repository selected (owner name blurred, then /docs-capture-repo) and the Manage your connected repositories link, then Project name filled in as docs-capture-repo, and Cancel and Clone project (highlighted).](/img/docs/code/code-import-2.png)

If the clone fails, the dialog shows the reason with a **Fix** button:

- "Set a default projects folder in settings to clone locally." **Fix** opens **Local setup**, where you set **Default Projects Path**.
- "You need to add your credentials to access the remote repository" or "You don't have access to this repository, please check your credentials". **Fix** opens the **Git** settings. See [Connect GitHub](github.md).

## Work with a monorepo

A monorepo is one repository that holds several Flutter packages, for example a customer app, an admin app and a shared library. Nowa treats a folder as a monorepo when its `pubspec.yaml` lists `workspace:` members, or when it keeps packages in `packages/` or `apps/`. You then choose which package to edit, either in **Package to open** while importing or in the **Open** prompt after a local clone ("This workspace holds several packages. You can switch later.").

- Each package carries a hint: **Has boards** (it already has board files), **Workspace root**, **App** (it has a `lib/main.dart`) or **Library**.
- Nowa preselects the package you picked, then one that has boards, then the workspace root. If you pick a package folder inside a workspace, Nowa still opens the whole workspace.
- To switch later, click the package chip in the top bar (tooltip **Package being edited**). It shows only when the project has two or more packages. Nowa saves and reopens the project on the package you choose.
- [Git](git.md) covers the whole repository, including files outside the package you're editing.
- Nowa AI, and any agent you [connect](../ai/external-agent.md), edits the package you picked. Before it changes a file outside it, Nowa asks, for example "Edit a file outside shop_app?": **Allow** lets it change that file until you close the project, and **Cancel** leaves the file as it is.

## What to expect on the board

- **The first time, Nowa opens one of your boards**: `first.board` if you have one, otherwise the first by name. It creates an empty `first` board only when your project has none. Open your boards from the **Boards** chip in the top bar. Your screens and components are in the [Library](../design/library.md) (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>2</kbd>) under **Project**. Drag one onto the board to see it, or double-click it to open it on its own.
- **Nowa draws your code by interpreting it, not compiling it.** Parts it can't draw show as placeholders, and anything it skips is reported in the **Problems** tab. Click **Run** to compile the whole app and see the real output. See [What Nowa can show on the board](limitations.md) and [Write your own code](custom-code.md).
- **Packages decide a lot.** Packages built into Nowa, and popular ones that run from source, show for real on the board. Others show as placeholders, and many can show for real once you choose **Load from source** in the Library. Every package works when you **Run**. See [Add packages](packages.md#choose-how-the-board-shows-a-package).
- **Nowa's app-wide data is built on `provider`.** The global states that Circuit lists under **GLOBALS** are `provider` classes (a `ChangeNotifier` provided at the top of your app). State kept with another package, such as Riverpod or Bloc, still runs in your app, but it doesn't show up there. See [Share data across your app](../logic/global-state.md).
- **Nowa adds a `.nowa` folder** with its settings. Its `temp/` folder and `thumbnail.png` are Git-ignored. Nowa changes the `version` in `.nowa/settings.json` only for a release that has to update your project, so most Nowa updates don't make that file show up as modified in [Git](git.md).
- **FlutterFlow exports work too.** Nowa draws pages that use `safeSetState`, custom functions and Firestore records with placeholder data, even without a Firebase connection on the board.
- **Only the code you change visually is rewritten.** Change one property on the board and only that bit of code changes on save, while your comments, blank lines, formatting and import order stay. The first visual change to a class you wrote adds `@NowaGenerated` and an import of `package:nowa_runtime/nowa_runtime.dart`, and in a workspace package Nowa adds `nowa_runtime` to that package's `pubspec.yaml` so it still builds. Your own `main()` function (one without `@NowaGenerated`) and a file's `library;` and `part` lines stay as you wrote them.

:::tip
Commit before you start editing visually. The [Git](git.md) panel then shows exactly what Nowa changed in your files.
:::

## Next steps

- [Work with local projects](local-projects.md): find, link and safely remove the project on your computer.
- [Write your own code](custom-code.md): use your existing widgets and functions on the board and in Circuit.
- [Use Git](git.md): see exactly what Nowa changes, commit and sync.
- [Connect GitHub](github.md): clone more repositories, or push this one.
