---
title: Tour the editor
description: Find your way around the Nowa editor, from the top bar and sidebar panels to the board, Details, Circuit, the status bar and help.
sidebar_label: Editor tour
keywords: [interface, editor, layout, explore interface, top bar, sidebar, panels, library, widgets panel, Data panel, Outline, board, boards chip, back, forward, toolbar, Details, Variables, Circuit, status bar, console, account menu, project settings, help, welcome tour, Nothing is open]
---

The editor is where your app comes together. It's made of a handful of areas that always stay in the same place, so once you know them, you can find anything. Here's what each one does, with a link to the page that covers it in depth.

![The whole Nowa editor with a coffee shop app open, numbered 1 to 7: 1 the top bar (Back, Forward and the Boards chip at the left, the chip showing the board's name, first; code mode, Run and Deploy at the right), 2 the sidebar (Assistant, Library, Themes, Search, Git and Data at the top; Enter Fullscreen, Help, Notifications and the account avatar, covered here, at the bottom), 3 the side panel with the Assistant conversation, 4 the board with three screens side by side, 5 the Outline chip at the top left of the board and the Details panel at the top right, with the Variables button in its header, 6 the board toolbar, 7 the status bar with the project name, v3.18.0-95 and the Git branch.](/img/docs/get-started/get-started-editor-tour-1.png)

## The layout at a glance

1. **Top bar**: where you are, plus the main actions (**Run** and **Deploy**).
2. **Sidebar**: a strip of icons on the left. The icons at the top open panels, and help, notifications and your account sit at the bottom.
3. **Side panel**: the panel you opened. **Assistant** is open by default, so you can start talking to Nowa AI right away.
4. **Board**: the large area in the middle, where your screens, components and widgets sit.
5. **Details**, **Variables** and the **Outline**: panels docked on the board, the first two at the top right and the Outline at the top left.
6. **Board toolbar**: the tools at the bottom of the board.
7. **Status bar**: the strip along the bottom edge.

## Top bar

| Control | What it does |
|---|---|
| Nowa logo | Returns to the dashboard. If files are unsaved, Nowa lists them and asks first: **Cancel** stays, **Close** leaves without saving, and **Save and close** saves, then leaves. |
| Starting-point chip | Shown in the playground and in public projects you open as a guest. Switches to another starter app or a template. See [Try Nowa without an account](./playground.md). |
| Package chip | Appears only when a project holds several packages (separate parts of the code, as some imported projects have), and picks the one you edit. Most projects never show it. |
| **Back** and **Forward** | Two arrows before the **Boards** chip. They step through the editors you opened, like a browser: <kbd>Ctrl</kbd> + <kbd>-</kbd> goes back and <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>-</kbd> goes forward (the Control key, also on a Mac). An arrow is greyed out when there is nowhere to go. While your app plays in place of the board, **Back** returns to the board and **Forward** takes you back to your app. They aren't shown in code mode, but the keys still work. |
| **Boards** chip | Shows the current board's name, or **Boards** when you're not on a board. Click it, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>B</kbd>, to open the list of boards with a **Search boards** field. Pick one, hover a row for **Rename** and **Delete**, or click **Create new board**. To leave a screen you opened on its own, click **Back** or pick a board. See [Work with boards](../design/boards.md). |
| Screen or component chip | Appears after the **Boards** chip when a screen or component is open on its own, and names it. If its file holds several views, click it to switch between them. |
| Avatars | Show who else has the project open. Click one to follow them. See [Work on a project together](../account/work-together.md). |
| **Upgrade** | Shown when your account is on the free plan. See [Plans, billing and AI usage](../account/plans-and-usage.md). |
| `<>` | Switches code mode on and off. You don't need it to build your app. See [Edit code in Nowa](../code/code-mode.md). |
| **Run** and **Deploy** | **Run** runs your real app in the editor ([Run your app](../test/run.md)). The arrow next to it opens the **Run on** menu, where you can pick a device (desktop app) or [Instant play](../test/instant-play.md#instant-play), which plays your whole app with no build. **Deploy** publishes a cloud project ([Get ready to publish](../publish/index.md)). In the playground and for guests, **Run** opens Instant play and **Save** replaces **Deploy**. |

## Sidebar and panels

Click an icon to open its panel, and click it again to close it. You can also press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> plus the number in the table. The playground and public projects you open as a guest have no **Git** icon, so there the numbers after **Search** are one lower.

| Icon | What it opens | Number | Learn more |
|---|---|---|---|
| **Assistant** | Chat with Nowa AI. | 1 | [How Nowa AI works](../ai/index.md) |
| **Library** | Everything you can put on the board: your screens, components, models and more, Nowa's built-in widgets, your packages' widgets and your assets (the images and other files your app uses). Search, add, open and drag them onto the board, and manage the packages your app uses. | 2 | [Find and add things with the Library](../design/library.md) |
| **Themes** | Colors, text styles and widget styles for the whole app, so every screen matches. | 3 | [Create and edit themes](../design/themes.md) |
| **Search** | Find text across your project, such as a label you want to reword, and replace it everywhere at once. **Symbols** finds names, such as a screen's. | 4 | [Manage project files](../code/files.md) |
| **Git** | Version history with Git, for people who use it: changes, commits and branches. Not in the playground or for guests. | 5 | [Use Git](../code/git.md) |
| **Data** | Where your app's data comes from, in three tabs: **Api** for online services (REST APIs) and the requests your app sends them, **Firestore** for Firebase's database, and **Supabase** for your Supabase backend (sign-in, database and storage). It reopens on the tab you used last. | 6 | [Connect data and services](../integrations/index.md) |

In code mode, **Files** (the folder icon) takes the Library's place: second in the strip, and also <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>2</kbd>. It shows the whole project. See [Manage project files](../code/files.md). The [Router](../logic/router.md) opens from a screen's **Route Settings** in **Details**.

At the bottom of the strip sit **Enter Fullscreen** (web app only; it reads **Exit Fullscreen** while the editor is fullscreen), **?** (**Help**), the bell (**Notifications** from Nowa) and your avatar, which opens the account menu. See [Help, settings and code mode](#help-settings-and-code-mode).

## Board and toolbar

The board holds your screens, components and loose widgets side by side, so you can see your whole app at once. Scroll to pan. Hold <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> and scroll, or pinch, to zoom. Select something and press <kbd>F</kbd> to zoom to it.

Each screen and component has a title bar. Point at it to get **Play**, which lets you tap through the screen right on the board, and **Open in new tab**. The home screen has a home icon.

| Tool | Key | What it does |
|---|---|---|
| **Select tool** | <kbd>V</kbd> | Select and move things. |
| **Shape** | <kbd>R</kbd> | Draws a box (a Container). |
| **Screen** | | Creates a screen from a template. Not shown while a screen is open on its own. |
| **Text** | <kbd>T</kbd> | Places a text. |
| **Widget** | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> | Opens the Library with its search ready to add a widget. |
| Zoom level | | Shows how far the board is zoomed, such as **100%**. Click it for zoom options, such as **Zoom to fit**. |

See [Add widgets](../design/add-widgets.md) and [Select, move and resize](../design/select-and-edit.md).

## Details, Variables and the Outline {#details-and-variables}

These panels are docked on the board: **Details** and **Variables** at the top right, the **Outline** at the top left. Click a closed panel's chip, or its button in an open panel's header, to open it, and drag an open panel's inner edge to widen it.

**Details** is open from the start. It shows the settings of whatever you select: its position and size under **Layout**, then the widget's own settings, such as a text's words or a button's color. With nothing selected, it shows board settings: **Show Grid**, **Board Color** and **Reset**, plus **Language** for an app in several languages, to show every board in the one you pick. See [Change widget properties](../design/properties.md).

**Variables** is closed until you click it. It lists what the selected screen or component knows and does:

- **Params**: values it receives from outside, such as the recipe a detail screen should show.
- **Variables**: values it remembers while it's open, such as the number of items in a cart.
- **Functions**: named sets of steps it can run, such as "add to cart".

With nothing selected, it shows **Globals**: your app's global states, the data every screen can use. See [Store data in variables](../logic/variables.md) and [Share data across your app](../logic/global-state.md).

The **Outline** lists every widget on the board in a tree, nested the way they sit inside each other, and opens at the widget you selected. Handy for selecting a small or hidden widget. See [Use the Outline](../design/outline.md).

The panels hide when the board area is narrower than 600 px. Widen the window or close the side panel to bring them back.

## Circuit, where logic lives

Circuit is where you decide what your app does, for example what happens when someone taps **Add to cart**. Instead of writing code, you stack steps one under the other, and they run from top to bottom.

Circuit opens as a floating panel. The usual way in is an event: select a button, then in **Details** click the button next to an event such as **On Pressed**. It reads **+** or **Edit**, and either one opens Circuit. You can also open a function from the **Variables** panel.

![Circuit open for the onPressed event of an ElevatedButton: the event at the top, then the showDialog and openUrl steps stacked under it. The selected openUrl step is outlined, and the Details box on the right shows Expression: openUrl(...) and its Url field set to https://nowa.dev.](/img/exploreinterface/circle.png)

Logic that Nowa AI builds in **Agent** mode lands in the same events and functions, so you can open most of it in Circuit to check the steps and adjust them. A few kinds of steps, such as some loops, can't be shown there. See [Build logic in Circuit](../logic/circuit.md).

## Status bar and Console

From left to right, the status bar shows:

- The project name. Click it to see and copy the project ID.
- The Nowa version. Click it for details. It turns amber when something needs attention, such as a missing or old Flutter for a local project (see [Set up Flutter](./desktop-app.md#setting-up-flutter-sdk)).
- Counts of errors, warnings and info messages. Click them to open the **Console** on **Problems**.
- The latest log line, or **Ready**. Click it to open the **Console** on **Logs**.
- Loading progress while files load, and the Git branch with its ahead and behind counts, for projects with Git version history (new projects have it from the start).
- The Save button. Click it for **Save options**: turn **Auto save** on or off, or click **Save now**.

**Problems** lists issues Nowa finds in your project, with a **Fix** button for some, so it's the first place to look when something doesn't work. **Logs** shows messages from Nowa and from your running app, and its filter button shows one source at a time, such as **App in Nowa** or **Local run**. See [Find and fix problems](../test/problems.md).

## Resize and close panels

- **Side panel:** drag the divider between it and the board to resize it. Click its sidebar icon again to close it.
- **Bottom panel:** an API request, a Supabase function test and a Git commit's details open in a panel docked below the board. Drag its top divider to resize it, and click **×** to close it.
- **Floating panels:** the **Console** and **Action History** (see [Undo and redo](../design/select-and-edit.md#undo-and-redo)) float over the editor. Drag the title bar to move one, drag an edge or corner to resize it, and click **×** to close it.

## Help, settings and code mode

- **Help:** **?** at the bottom of the sidebar opens **Docs**, **Talk to an expert**, **Support** and **Shortcuts** (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>.</kbd>, a cheat sheet of every key). **Support** opens the support panel, where you can **Report an issue** or **Chat with support**. If you're stuck, the Nowa team is a click away. See [Get help](../account/help.md).
- **Settings:** your avatar at the bottom of the sidebar opens the account menu (signed out, a gear opens project settings instead). **Project settings** (or <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd>) opens your project's settings in a popup, with **General** pages such as **Project Details** and **Constants**, and **Integrations** pages. **Account settings** holds your account, plan and editor settings, and **Log out** signs you out. See [Project settings](../account/project-settings.md) and [Account settings](../account/account-settings.md).
- **Code mode:** `<>` switches to a code editor. The **Files** panel opens with the whole project tree in place of the Library, and each file you open gets a tab. Click **Back** at the top left to return to the board. It's there for you or a developer who wants to see the code, and you can build a whole app without it.

## The welcome tour {#welcome-tour}

**Welcome to Nowa!** appears over a new project until you finish or skip the tour once. Click **Take the quick tour** for seven short tooltips, or **Close** to skip it. It doesn't come back for your account after that.

| Tour step | What it points to |
|---|---|
| **The Design Board** | The board. |
| **Create Screen** | The **Screen** tool. |
| **Widget Palette** | The **Widget** tool. |
| **AI Agent** | The **Assistant** icon. |
| **Run your app** | The **Run** button. |
| **Data Sources** | The **Data** icon. |
| **Screens & Components** | The **Library** icon. |

Use **Next**, **Back** or **Skip** while you tour. On the last tooltip, **Next** reads **Got it!** At the end, **You're all set!** offers **Explore more features** (three more steps: **Git**, **Project Settings** and **Themes**) or **Start building**.

## When nothing is open

If you close everything, or open a project in safe mode (an option on the dashboard for a project that freezes when it opens), the workspace says **Nothing is open**. Click **Open board**, **Browse widgets** or **Open code mode** to continue. **Browse widgets** opens the [Library](../design/library.md).

## Next steps

- [Build your first app](./first-app.md): put the editor to work.
- [How designing works](../design/index.md): boards, screens, widgets and themes.
- [Keyboard shortcuts](../reference/shortcuts.md): every key in one place.
- [Glossary](../reference/glossary.md): what each Nowa term means.
