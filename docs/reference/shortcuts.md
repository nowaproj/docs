---
title: Keyboard shortcuts
description: The keyboard shortcuts and mouse gestures of the Nowa editor, with the keys for Windows, Linux and macOS.
keywords: [keyboard shortcuts, hotkeys, instant play, key bindings, cheat sheet, shortcuts sheet, undo, redo, copy, paste, duplicate, delete, zoom, zoom to fit, pan, layers, align, distribute, flip, auto layout, group, layer order, bring to front, bring forward, send backward, send to back, widget picker, library, add a widget, go to a widget, back, forward, boards, run, save, embedded preview, hot reload, hot restart, open widget picker, ungroup, Ctrl, Cmd, Option, Alt, Mac, Windows, Linux]
---

Keep your hands on the keyboard while you build: add a widget, group a few, run your app or undo a mistake without reaching for the mouse. This page lists the editor's shortcuts, grouped by where you use them. You don't need to learn them all at once. Start with these five:

- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> opens the Library so you can add a widget.
- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> undoes your last change.
- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>G</kbd> groups the selected widgets.
- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>P</kbd> runs your app in the **Embedded preview**.
- <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>.</kbd> shows the Shortcuts sheet, in case you forget the rest.

Most shortcuts use <kbd>Ctrl</kbd> on Windows and Linux and <kbd>Cmd</kbd> on macOS, so the tables below list both. On a Mac, tooltips and menus show <kbd>Control</kbd> as ⌃, <kbd>Option</kbd> as ⌥, <kbd>Shift</kbd> as ⇧ and <kbd>Cmd</kbd> as ⌘, always in that order, as in ⇧⌘Z or ⌥⌘]. On Windows and Linux they show Ctrl, Alt and ⇧ in the same order. You can't change the shortcuts.

:::tip
Hover a board tool, or open a right-click menu, to see its shortcut next to the name.
:::

## Open the Shortcuts sheet

The editor has a built-in cheat sheet with common shortcuts, handy while you're still learning them.

1. Click **?** (**Help**) at the bottom of the left sidebar and choose **Shortcuts**, or press <kbd>Ctrl</kbd> + <kbd>.</kbd> (<kbd>Cmd</kbd> + <kbd>.</kbd> on macOS). The sheet opens over the editor.
2. Close it with the same keys, the close button, <kbd>Esc</kbd> or a click outside the sheet.

The sheet shows its shortcuts in six groups, **General**, **Zoom**, **Tab Actions**, **Widgets**, **Designer** and **Layers**, and leaves out many that are on this page.

## General

These work across the project editor. Some act on the area you're in.

| Action | Windows / Linux | macOS |
|---|---|---|
| Save (shows **Saved!**) | <kbd>Ctrl</kbd> + <kbd>S</kbd> | <kbd>Cmd</kbd> + <kbd>S</kbd> |
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>Cmd</kbd> + <kbd>Z</kbd> |
| Redo | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Ctrl</kbd> + <kbd>Y</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Cmd</kbd> + <kbd>Y</kbd> |
| Open **Action History** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> |
| Copy the selected widgets | <kbd>Ctrl</kbd> + <kbd>C</kbd> | <kbd>Cmd</kbd> + <kbd>C</kbd> |
| Cut the selected widgets | <kbd>Ctrl</kbd> + <kbd>X</kbd> | <kbd>Cmd</kbd> + <kbd>X</kbd> |
| Paste widgets you copied, or an image or text from another app | <kbd>Ctrl</kbd> + <kbd>V</kbd> | <kbd>Cmd</kbd> + <kbd>V</kbd> |
| Remove the selection, such as widgets and board items on the board, files in **Files** (code mode), or routes in the **Router** editor | <kbd>Delete</kbd> | <kbd>Backspace</kbd> (⌫) |
| **Go to a widget**: in the designer, open the [Library](../design/library.md) with its search ready (the field reads **Go to...**). In code mode, open **Search for a file** | <kbd>Ctrl</kbd> + <kbd>O</kbd> | <kbd>Cmd</kbd> + <kbd>O</kbd> |
| Open **Project settings** | <kbd>Ctrl</kbd> + <kbd>,</kbd> | <kbd>Cmd</kbd> + <kbd>,</kbd> |
| Show or hide the Shortcuts sheet | <kbd>Ctrl</kbd> + <kbd>.</kbd> | <kbd>Cmd</kbd> + <kbd>.</kbd> |
| Open the **Boards** list with its search ready (not in code mode or while your app plays) | <kbd>Ctrl</kbd> + <kbd>B</kbd> | <kbd>Cmd</kbd> + <kbd>B</kbd> |
| **Back**: go back to the editor you were in before, like a browser's back button | <kbd>Ctrl</kbd> + <kbd>-</kbd> | <kbd>Control</kbd> + <kbd>-</kbd> |
| **Forward**: go forward again | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>-</kbd> | <kbd>Control</kbd> + <kbd>Shift</kbd> + <kbd>-</kbd> |

The Library has no <kbd>Delete</kbd> key: right-click a row and choose **Delete**. **Back** and **Forward** step through the editors you opened. The **Back** and **Forward** arrows in the top bar do the same and grey out when there's nowhere to go. They're hidden in code mode, where the keys still work. While your app plays in Instant play or the **Embedded preview**, **Back** takes you to the board and **Forward** takes you back to your app.

Undo and Redo work on the area you're in, and each area keeps its own history: every board or open screen, the **Library**, **Files** (code mode), **Themes**, **Api**, the **Router** editor and **Circuit**. So undoing in Circuit doesn't touch your design on the board. **Action History** lists the changes of that area. Click an entry to undo it and every change after it.

## Sidebar panels

Press <kbd>Ctrl</kbd> (<kbd>Cmd</kbd> on macOS) and a number to open a panel. Press the keys again to close it.

| Panel | Windows / Linux | macOS |
|---|---|---|
| **Assistant** | <kbd>Ctrl</kbd> + <kbd>1</kbd> | <kbd>Cmd</kbd> + <kbd>1</kbd> |
| **Library** (**Files** in code mode) | <kbd>Ctrl</kbd> + <kbd>2</kbd> | <kbd>Cmd</kbd> + <kbd>2</kbd> |
| **Themes** | <kbd>Ctrl</kbd> + <kbd>3</kbd> | <kbd>Cmd</kbd> + <kbd>3</kbd> |
| **Search** | <kbd>Ctrl</kbd> + <kbd>4</kbd> or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | <kbd>Cmd</kbd> + <kbd>4</kbd> or <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> |
| **Git** | <kbd>Ctrl</kbd> + <kbd>5</kbd> | <kbd>Cmd</kbd> + <kbd>5</kbd> |
| **Data** (**Api**, **Firestore** and **Supabase**) | <kbd>Ctrl</kbd> + <kbd>6</kbd> | <kbd>Cmd</kbd> + <kbd>6</kbd> |

The **Router** isn't in the sidebar: select a screen and click the route icon (**Open Router Editor**) under **Route Settings** in its **Details**. In the playground, and in a public project you open as a guest, there's no **Git** panel, so the panels after **Search** move up one number.

## Design on the board

These work on a board, on a screen or component opened on its own, and in the **Outline** panel. See [Select, move and resize](../design/select-and-edit.md) and [Add widgets](../design/add-widgets.md) for what they do.

| Action | Windows / Linux | macOS |
|---|---|---|
| **Add a widget**: open the [Library](../design/library.md) with its search ready (the field reads **Add...**). <kbd>Enter</kbd> inserts the highlighted result | <kbd>Ctrl</kbd> + <kbd>K</kbd> | <kbd>Cmd</kbd> + <kbd>K</kbd> |
| Switch to the **Select tool** | <kbd>V</kbd> | <kbd>V</kbd> |
| Switch to the **Shape** tool (draws a Container) | <kbd>R</kbd> | <kbd>R</kbd> |
| Switch to the **Text** tool | <kbd>T</kbd> | <kbd>T</kbd> |
| Select all: the selected widget and its siblings, or every board item when nothing or a board item is selected | <kbd>Ctrl</kbd> + <kbd>A</kbd> | <kbd>Cmd</kbd> + <kbd>A</kbd> |
| Select the widgets inside the selection, or edit a selected Text | <kbd>Enter</kbd> | <kbd>Return</kbd> |
| Select the widget that holds the selection | <kbd>Shift</kbd> + <kbd>Enter</kbd> | <kbd>Shift</kbd> + <kbd>Return</kbd> |
| Finish editing text. Otherwise go up one layer, and at the top clear the selection | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Zoom in or out | <kbd>+</kbd> (or <kbd>=</kbd>), <kbd>-</kbd> | <kbd>+</kbd> (or <kbd>=</kbd>), <kbd>-</kbd> |
| Zoom to fit everything, to the selection, or to 100% | <kbd>Shift</kbd> + <kbd>1</kbd>, <kbd>F</kbd> or <kbd>Shift</kbd> + <kbd>2</kbd>, <kbd>Shift</kbd> + <kbd>0</kbd> | <kbd>Shift</kbd> + <kbd>1</kbd>, <kbd>F</kbd> or <kbd>Shift</kbd> + <kbd>2</kbd>, <kbd>Shift</kbd> + <kbd>0</kbd> |
| Group the selected widgets | <kbd>Ctrl</kbd> + <kbd>G</kbd> | <kbd>Cmd</kbd> + <kbd>G</kbd> |
| **Add auto layout**: put the selected widgets in a Row or Column, keeping their spacing | <kbd>Shift</kbd> + <kbd>A</kbd> | <kbd>Shift</kbd> + <kbd>A</kbd> |
| **Remove auto layout**: turn a Row or Column back into freely placed widgets | <kbd>Shift</kbd> + <kbd>Alt</kbd> + <kbd>A</kbd> | <kbd>Shift</kbd> + <kbd>Option</kbd> + <kbd>A</kbd> |
| **Bring forward**: move the selected widget one step later in its parent | <kbd>Ctrl</kbd> + <kbd>]</kbd> | <kbd>Cmd</kbd> + <kbd>]</kbd> |
| **Send backward**: move it one step earlier | <kbd>Ctrl</kbd> + <kbd>[</kbd> | <kbd>Cmd</kbd> + <kbd>[</kbd> |
| **Bring to front**: move it to the last place | <kbd>Alt</kbd> + <kbd>Ctrl</kbd> + <kbd>]</kbd> | <kbd>Option</kbd> + <kbd>Cmd</kbd> + <kbd>]</kbd> |
| **Send to back**: move it to the first place | <kbd>Alt</kbd> + <kbd>Ctrl</kbd> + <kbd>[</kbd> | <kbd>Option</kbd> + <kbd>Cmd</kbd> + <kbd>[</kbd> |
| Align left, horizontal centers or right | <kbd>Alt</kbd> + <kbd>A</kbd>, <kbd>H</kbd> or <kbd>D</kbd> | <kbd>Option</kbd> + <kbd>A</kbd>, <kbd>H</kbd> or <kbd>D</kbd> |
| Align top, vertical centers or bottom | <kbd>Alt</kbd> + <kbd>W</kbd>, <kbd>V</kbd> or <kbd>S</kbd> | <kbd>Option</kbd> + <kbd>W</kbd>, <kbd>V</kbd> or <kbd>S</kbd> |
| Space three or more widgets evenly across or down | <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> or <kbd>V</kbd> | <kbd>Option</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> or <kbd>V</kbd> |
| Flip the selection horizontally or vertically | <kbd>Shift</kbd> + <kbd>H</kbd> or <kbd>V</kbd> | <kbd>Shift</kbd> + <kbd>H</kbd> or <kbd>V</kbd> |
| Nudge a widget you place freely (in a Stack, where widgets sit on top of each other, or loose on the board) by 1 px | <kbd>←</kbd> <kbd>↑</kbd> <kbd>→</kbd> <kbd>↓</kbd> | <kbd>←</kbd> <kbd>↑</kbd> <kbd>→</kbd> <kbd>↓</kbd> |
| Nudge by 10 px | <kbd>Shift</kbd> + an arrow key | <kbd>Shift</kbd> + an arrow key |
| Move a widget one place inside a Row (<kbd>←</kbd> <kbd>→</kbd>) or a Column (<kbd>↑</kbd> <kbd>↓</kbd>) | an arrow key | an arrow key |
| Open the screen or component that holds the selection on its own | <kbd>Ctrl</kbd> + <kbd>I</kbd> | <kbd>Cmd</kbd> + <kbd>I</kbd> |
| Create a board (opens **New Board**) | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> |

In a Stack, later widgets are drawn in front, so <kbd>]</kbd> brings a widget forward and <kbd>[</kbd> sends it back. Align and spacing work on widgets you place freely; a single one lines up inside what holds it. To ungroup, right-click the group and choose **Ungroup**.

## Mouse and trackpad

| Action | Windows / Linux | macOS |
|---|---|---|
| Pan the board | Scroll, or slide two fingers on a trackpad | Scroll, or slide two fingers on a trackpad |
| Pan sideways | <kbd>Shift</kbd> + scroll | <kbd>Shift</kbd> + scroll |
| Pan by dragging | Hold <kbd>Space</kbd> and drag, or drag with the middle mouse button | Hold <kbd>Space</kbd> and drag, or drag with the middle mouse button |
| Zoom toward the pointer | <kbd>Ctrl</kbd> + scroll, or pinch on a trackpad | <kbd>Cmd</kbd> + scroll, or pinch on a trackpad |
| Select several items | Drag a box on an empty part of the board | Drag a box on an empty part of the board |
| Add to the selection (board, **Outline**, screen and component titles, and **Instant play** with **Select** on) | <kbd>Shift</kbd> + click | <kbd>Shift</kbd> + click |
| Select a range in **Files** (code mode) | <kbd>Shift</kbd> + click | <kbd>Shift</kbd> + click |
| Add or remove one item in **Files** (code mode) | <kbd>Ctrl</kbd> + click | <kbd>Cmd</kbd> + click |
| Select the innermost widget under the pointer | <kbd>Ctrl</kbd> + click | <kbd>Cmd</kbd> + click |
| Select the widget inside the selected one, or edit a Text widget's text | Double-click | Double-click |
| Zoom the board to a widget | Double-click it in **Outline** | Double-click it in **Outline** |
| Rename a screen or component | Double-click its title, type, press <kbd>Enter</kbd> | Double-click its title, type, press <kbd>Enter</kbd> |
| Move along one axis only | Hold <kbd>Shift</kbd> while dragging | Hold <kbd>Shift</kbd> while dragging |
| Drag a copy of the selection | Hold <kbd>Alt</kbd> while dragging | Hold <kbd>Option</kbd> while dragging |
| Keep the proportions while resizing, or while drawing with **Shape** or **Text** | Hold <kbd>Shift</kbd> | Hold <kbd>Shift</kbd> |
| Resize or draw from the center | Hold <kbd>Alt</kbd> | Hold <kbd>Option</kbd> |
| Round only the corner you drag (the dot inside a corner) | Hold <kbd>Alt</kbd> | Hold <kbd>Option</kbd> |
| Turn a widget in 15° steps (drag just outside a corner) | Hold <kbd>Shift</kbd> | Hold <kbd>Shift</kbd> |
| Drag two opposite paddings at once, or all four | Hold <kbd>Alt</kbd>, or <kbd>Alt</kbd> + <kbd>Shift</kbd> | Hold <kbd>Option</kbd>, or <kbd>Option</kbd> + <kbd>Shift</kbd> |
| Close a tab in code mode | Middle-click the tab | Middle-click the tab |

Snapping is off while you hold <kbd>Shift</kbd> or <kbd>Alt</kbd>/<kbd>Option</kbd> to resize. For more on panning and zooming, see [Work with boards](../design/boards.md).

## Run your app

| Action | Windows / Linux | macOS |
|---|---|---|
| Run your app in the **Embedded preview** (from a board or an open screen or component) | <kbd>Ctrl</kbd> + <kbd>P</kbd> | <kbd>Cmd</kbd> + <kbd>P</kbd> |
| Restart the app while the **Embedded preview** is open | <kbd>Shift</kbd> + <kbd>R</kbd> | <kbd>Shift</kbd> + <kbd>R</kbd> |
| Show the app in the **Full screen** frame while the **Embedded preview** is open | <kbd>Ctrl</kbd> + <kbd>F</kbd> | <kbd>Cmd</kbd> + <kbd>F</kbd> |
| Go back to the board from the **Embedded preview**. The app keeps running | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Turn **Select** on or off while your app plays in **Instant play** | <kbd>V</kbd> | <kbd>V</kbd> |
| Go back to using your app in **Instant play** | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

The restart key does what the restart button in the top bar does: it puts your latest saved changes into the running app. In a local project that's **Hot reload**, which updates the app in place. In a cloud project it's **Hot restart**, which starts the app again. Playing a single screen on the board has no shortcut: hover the screen's title and click **Play**. See [Run your app](../test/run.md) and [Play your app instantly](../test/instant-play.md).

## Chat with Nowa AI

These work in the chat field of the **Assistant** panel. See [Chat with Nowa AI](../ai/chat.md) and [Give Nowa AI context](../ai/context.md).

| Action | Windows / Linux | macOS |
|---|---|---|
| Send your message | <kbd>Enter</kbd> | <kbd>Return</kbd> |
| Add a new line | <kbd>Shift</kbd> + <kbd>Enter</kbd> or <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | <kbd>Shift</kbd> + <kbd>Return</kbd> or <kbd>Cmd</kbd> + <kbd>Return</kbd> |
| Delete the previous word | <kbd>Alt</kbd> + <kbd>Backspace</kbd> | <kbd>Option</kbd> + <kbd>Backspace</kbd> (⌫) |
| Paste text or an image | <kbd>Ctrl</kbd> + <kbd>V</kbd> | <kbd>Cmd</kbd> + <kbd>V</kbd> |
| Mention a screen, component or class | Type <kbd>@</kbd>, pick with <kbd>↑</kbd> <kbd>↓</kbd> and <kbd>Enter</kbd> | Type <kbd>@</kbd>, pick with <kbd>↑</kbd> <kbd>↓</kbd> and <kbd>Return</kbd> |
| Close the mention list | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

## Pickers

Pickers are search lists with a field at the top, such as **Search for a file** (code mode), the widget picker dialog, the template picker and **Add context** in the AI chat. Type to filter the list, then use these keys.

| Action | Windows / Linux | macOS |
|---|---|---|
| Move through the results | <kbd>↑</kbd> <kbd>↓</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> |
| Choose the highlighted result | <kbd>Enter</kbd> | <kbd>Return</kbd> |
| Go back one step (when the search field is empty and the footer shows **to cancel selected action**) | <kbd>Backspace</kbd> | <kbd>Backspace</kbd> (⌫) |
| Close the picker | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Library search

The search at the top of the [Library](../design/library.md) works like a picker, with a few extras.

| Action | Windows / Linux | macOS |
|---|---|---|
| Move down through the results. While you type, the first result is already highlighted, so the first press goes to the second | <kbd>↓</kbd> | <kbd>↓</kbd> |
| Go back to the search from the first result. The first press stops on its group heading, and the next one reaches the search | <kbd>↑</kbd> | <kbd>↑</kbd> |
| Act on the highlighted result: open it when the field reads **Go to...**, insert it when it reads **Add...** | <kbd>Enter</kbd> | <kbd>Return</kbd> |
| Do the other one: insert it when the field reads **Go to...**, open it when it reads **Add...** | <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | <kbd>Cmd</kbd> + <kbd>Return</kbd> |
| Clear the search. On an empty search, give the keys back to the board so shortcuts work again | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Jump from a row into the search and keep typing there | Type a letter, digit or symbol | Type a letter, digit or symbol |
| Rename the row you're on | <kbd>F2</kbd> | <kbd>F2</kbd> |
| Put the details card away | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

## Circuit

These work in the [Circuit](../logic/circuit.md) logic editor, where each step of your logic is a node.

| Action | Windows / Linux | macOS |
|---|---|---|
| Select the previous or next node | <kbd>↑</kbd> <kbd>↓</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> |
| Move the selected node up or down | <kbd>Shift</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | <kbd>Shift</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> |
| Remove the selected node | <kbd>Backspace</kbd> (<kbd>Delete</kbd> works too) | <kbd>Backspace</kbd> (⌫) |
| Undo | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>Cmd</kbd> + <kbd>Z</kbd> |
| Redo | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Ctrl</kbd> + <kbd>Y</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Cmd</kbd> + <kbd>Y</kbd> |

## Tabs in code mode

In code mode, files open as tabs. See [Edit code in Nowa](../code/code-mode.md).

| Action | Windows / Linux | macOS |
|---|---|---|
| Open a **New Tab** (only one can be open) | <kbd>Ctrl</kbd> + <kbd>T</kbd> | <kbd>Cmd</kbd> + <kbd>T</kbd> |
| Go to the next tab | <kbd>Ctrl</kbd> + <kbd>Tab</kbd> | <kbd>Control</kbd> + <kbd>Tab</kbd> |
| Go to the previous tab | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Control</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> |
| Close the current tab | <kbd>Ctrl</kbd> + <kbd>W</kbd> | <kbd>Cmd</kbd> + <kbd>W</kbd> |

On macOS, switching tabs uses <kbd>Control</kbd>, not <kbd>Cmd</kbd>. In the designer, <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>W</kbd> closes the board or screen you're on and shows **Nothing is open**.

## Code editor

These work in the code editor in code mode.

| Action | Windows / Linux | macOS |
|---|---|---|
| Save | <kbd>Ctrl</kbd> + <kbd>S</kbd> | <kbd>Cmd</kbd> + <kbd>S</kbd> |
| Find | <kbd>Ctrl</kbd> + <kbd>F</kbd> | <kbd>Cmd</kbd> + <kbd>F</kbd> |
| Replace | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F</kbd> | <kbd>Cmd</kbd> + <kbd>Option</kbd> + <kbd>F</kbd> |
| Turn match case (**Aa**) on or off in Find | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> | <kbd>Cmd</kbd> + <kbd>Option</kbd> + <kbd>C</kbd> |
| Turn regular expressions (`.*`, search patterns) on or off in Find | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> | <kbd>Cmd</kbd> + <kbd>Option</kbd> + <kbd>R</kbd> |
| Close Find | <kbd>Esc</kbd> | <kbd>Esc</kbd> |
| Comment or uncomment the line | <kbd>Ctrl</kbd> + <kbd>/</kbd> | <kbd>Cmd</kbd> + <kbd>/</kbd> |
| Comment or uncomment a block | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>/</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>/</kbd> |
| Delete the line | <kbd>Ctrl</kbd> + <kbd>D</kbd> | <kbd>Cmd</kbd> + <kbd>D</kbd> |
| Select the line | <kbd>Ctrl</kbd> + <kbd>L</kbd> | <kbd>Cmd</kbd> + <kbd>L</kbd> |
| Move the line up or down | <kbd>Alt</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | <kbd>Option</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> |
| Indent or outdent | <kbd>Tab</kbd> or <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> or <kbd>Shift</kbd> + <kbd>Tab</kbd> |
| Go to the definition of a name (Dart files) | <kbd>Ctrl</kbd> + click | <kbd>Cmd</kbd> + click |

Select all, cut, copy, paste and undo use the usual keys (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>A</kbd>, <kbd>X</kbd>, <kbd>C</kbd>, <kbd>V</kbd>, <kbd>Z</kbd>). Redo is <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd>. <kbd>Home</kbd>, <kbd>End</kbd> and the arrow keys move the cursor.

## When a shortcut does nothing

- **Focus.** Designer shortcuts work when the board or **Outline** has focus. Click the board or an item on it first.
- **Typing.** While you type in a field, the tool keys (<kbd>V</kbd>, <kbd>R</kbd>, <kbd>T</kbd>), <kbd>F</kbd>, the arrow keys, <kbd>[</kbd> and <kbd>]</kbd>, select all, copy, cut, paste, remove, undo and redo are ignored, so they don't change your design by accident.
- **Playing.** Designer shortcuts are off while an item plays on the board. Click **Stop**, then try again.
- **Embedded preview on Windows.** In the desktop app on Windows, once you click into your app in the **Embedded preview**, <kbd>Esc</kbd>, <kbd>Shift</kbd> + <kbd>R</kbd> and <kbd>Ctrl</kbd> + <kbd>F</kbd> go to your app. Click the frame around it, then press them again.
- **View only.** If you have the **View Only** role, only copy, the two tab-switching keys and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>W</kbd> work. Panning and zooming with the mouse or trackpad still work.
- **Pop-ups.** <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>O</kbd> and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd> don't open while the Shortcuts sheet or a picker is already open.
- **Browser.** A browser keeps some combinations for itself, such as <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>W</kbd>, so a few shortcuts may not reach the web app. Use the buttons instead.

## If you used an older version

If you learned Nowa from older videos, tutorials or an older Shortcuts sheet, two shortcuts may not do what you remember:

| You may know | Now |
|---|---|
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>P</kbd> opens the widget picker | It runs your app in the **Embedded preview**. To add a widget, press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>K</kbd>, which opens the [Library](../design/library.md) ready to search. |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>G</kbd> groups and ungroups | It only groups. To ungroup, right-click the group and choose **Ungroup**. |

## Next steps

- [Tour the editor](../get-started/editor-tour.md)
- [Select, move and resize](../design/select-and-edit.md)
- [Work with boards](../design/boards.md)
- [Edit code in Nowa](../code/code-mode.md)
