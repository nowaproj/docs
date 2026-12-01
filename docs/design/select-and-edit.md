---
title: Select, move and resize
description: Select widgets, drag and resize them with snapping guides, shape padding, gaps and corners right on the board, and use copy, group, reorder, replace, export and undo.
sidebar_label: Select, move and resize
keywords: [select, selection, move, resize, snap, guides, measure, align, distribute, handles, padding, margin, gap, spacing, corner radius, rotate, flip, shadow, gradient, layers, group, ungroup, copy, paste, paste to replace, duplicate, reorder, bring forward, send backward, bring to front, send to back, move up, move down, replace with, add child, export as image, remove, delete widget, undo, redo, action history, drop rules]
---

Click to select, drag to move, pull a handle to resize, and shape padding, gaps and corners right where you see them. Guides snap things into line as you go, and every change can be undone, so you can rearrange freely until it looks right.

## Select widgets

| To | Do this |
|---|---|
| Select a widget | Click it. A click picks the outermost widget under the pointer, and a component in a screen as a whole. To select a screen itself, click its title. |
| Go one level deeper | Double-click the selected widget, or press <kbd>Enter</kbd> to select the widgets inside it. On a **Text**, both start editing instead. On a component, a double-click takes you inside it: see [Build reusable components](components.md#edit-a-component-or-one-instance). |
| Pick the innermost widget | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + click, even inside a component. |
| Add or remove a widget | <kbd>Shift</kbd> + click, on the board or in the [Outline](outline.md). |
| Select with a box | Drag on empty space. Start on the board to select whole screens and components. Start inside a screen to select the widgets placed freely in its main **Stack** group. <kbd>Shift</kbd> toggles. |
| Select all | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>A</kbd> selects the selected widget and the other widgets in the same group (its siblings). With nothing or a board item selected, it selects every board item. |
| Select a parent (the widget around it) | Press <kbd>Shift</kbd> + <kbd>Enter</kbd>, or click its name in the breadcrumbs at the top of **Details**. |
| See a widget's layers | Hold <kbd>Ctrl</kbd> (<kbd>Control</kbd> on a Mac) and point at it. The board shows each layer around it, such as a **Padding**, and what it adds. |
| Clear the selection | Click empty board space, or press <kbd>Esc</kbd>. Each <kbd>Esc</kbd> goes up one level first, and clears the selection at the top. |

## Move widgets

- Drag a widget. You don't need to select it first.
- Hold <kbd>Shift</kbd> while dragging to move along one axis only.
- Hold <kbd>Alt</kbd>/<kbd>Option</kbd> while dragging to drag a copy instead. You can press or release the key mid-drag.
- Press an arrow key to nudge a free widget by 1 pixel, or <kbd>Shift</kbd> + arrow for 10. Free means placed in a **Stack** or directly on the board. In a **Row** or **Column**, the arrow along the layout direction moves the widget one place earlier or later.

Screens always stay board items, so you can't drop one inside another item. If a widget can't move on the board, for example because a loop in your code repeats it, Nowa tells you why next to the pointer. To type exact positions and sizes instead of dragging, see [Lay out widgets](layout.md).

## Where a dragged widget lands {#where-a-dragged-widget-lands}

What happens when you drop depends on what is under the pointer, so watch the outline on the board before you let go.

| Under the pointer | What happens |
|---|---|
| Empty board | The widget becomes its own board item and snaps to nearby items. |
| A **Stack** | It is placed where you drop it. A widget from elsewhere goes on top of the others, and one you move within the stack keeps its place in the stacking order (use **Bring to front** to change that). The stack is outlined in purple. |
| A **Row**, **Column**, **Wrap** or **List View** | It is inserted between the children at the pointer. An orange box outlines the dragged widget. |
| A screen | An App Bar, Floating Action Button, Bottom Navigation Bar or Drawer goes into its slot, wherever you drop it on the screen, even over a **Stack**. Anything else dropped outside the screen's groups goes into the body. |
| An app bar | The left, middle and right zones fill the leading, title and actions. |
| A **Text** or a **Padding** | A text can't hold children, so the drop goes to the container behind it. **Padding** passes it to its child. |
| Any other widget, such as a **Container** | It doesn't take drops. The drop goes to whatever is behind it. To put a widget inside, use **+** in **Details**. |

A component can't be dropped into itself.

<video controls playsInline preload="metadata" width="100%" style={{maxWidth: '456px'}}>
  <source src="/videos/docs/design/design-select-and-edit-1.mp4" type="video/mp4" />
</video>

## Resize widgets

Select a widget and drag a corner handle, or an edge, to resize it. Hold <kbd>Shift</kbd> to keep the proportions. Hold <kbd>Alt</kbd>/<kbd>Option</kbd> to resize from the center. With several widgets selected, they resize together.

Some widgets have no handles, for example a widget placed directly inside a **Container** or **Padding**, because the widget around it decides its size. Set their size in **Layout** instead. See [Lay out widgets](layout.md).

## Shape widgets on the board {#shape-widgets-on-the-board}

Select a widget and shape it right where you see it, as in a design tool. Handles show their value while you drag, and padding, gap and corner handles change every selected widget at once.

| To | Do this |
|---|---|
| Change padding or a margin | Point at the widget's padding to see it, then drag its edge. Each padding and margin is its own ring, named when there are several, such as **Padding 16**. Hold <kbd>Alt</kbd>/<kbd>Option</kbd> to move the opposite side too, and add <kbd>Shift</kbd> for all four. |
| Change a gap | Drag the space between the children of a **Row**, **Column** or **Wrap**. |
| Round the corners | Drag the dot inside a corner. Hold <kbd>Alt</kbd>/<kbd>Option</kbd> to round only that corner. |
| Turn a widget | Drag from just outside a corner. Hold <kbd>Shift</kbd> to turn in steps of 15°. |
| Flip a widget | Press <kbd>Shift</kbd> + <kbd>H</kbd> or <kbd>Shift</kbd> + <kbd>V</kbd>, or right-click it and choose **Flip**. |
| Move a shadow | Drag the handle where the shadow falls. |
| Edit a gradient | Right-click a widget with a gradient and choose **Edit gradient**, then drag its ends and color stops. Press <kbd>Esc</kbd> to finish. |

Padding, margins, shadows and gradients get handles once the widget has them, so add new ones in **Details** (see [Change widget properties](properties.md)). A value that comes from your code, such as a constant or your data, shows as locked and says where it comes from.

<video controls playsInline preload="metadata" width="100%" poster="/videos/whats-new/3.15.0-board-handles.jpg">
  <source src="/videos/whats-new/3.15.0-board-handles.mp4" type="video/mp4" />
</video>

## Snap, measure and align {#snapping-and-guides}

While you move or resize, edges and centers snap to nearby items, and red guides show what lined up and how far apart things are. Equal gaps between neighbors snap too, and are marked. Widgets in a **Stack** snap to the stack's edges, its center and their siblings. Board items snap to other board items. Hold <kbd>Shift</kbd> or <kbd>Alt</kbd> while resizing to skip snapping. Nothing snaps to the board's grid.

The size of the selection shows under it, such as `120 × 48`, with **Auto** or **Expand** for a side that fits its content or fills the space. To measure, hold <kbd>Alt</kbd>/<kbd>Option</kbd> and point at another widget.

To line up widgets placed freely, in a **Stack** or on the board, select them, right-click and choose **Align**, or press a key such as <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>A</kbd> to align left (all in [Keyboard shortcuts](../reference/shortcuts.md)). A single widget lines up with what holds it. **Align** also spaces three or more evenly (**Distribute horizontally** or **Distribute vertically**), and dragging the gap between two selected widgets spaces them all the same.

## Edit text on the board

Double-click a **Text**, **Markdown** or **Html** widget (the last two show formatted text), or place one with the **Text** tool, and type. Press <kbd>Esc</kbd> or click away to save. Rich text (text that mixes styles, such as one bold word in a sentence) is edited in **Details**. If the text comes from a variable, editing it here replaces that link with the text you typed. Undo brings the link back.

## Copy, cut and paste

Press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>C</kbd>, <kbd>X</kbd> or <kbd>V</kbd>. A widget's right-click menu has **Copy** and **Cut**, and the menu on empty board space has **Paste**. A paste lands at your pointer. With a widget selected, it goes into that widget's parent, the widget it sits in. For pasting images and text, see [Add widgets](add-widgets.md).

To swap a widget for one you copied, right-click it and choose **Paste to replace**. The copy takes its place, exactly as you copied it, and one undo brings the old widget back. It works on one widget inside a screen or component, not on a whole board item.

## Use the right-click menu {#use-the-right-click-menu}

Right-click a widget to see everything you can do with it. An unselected widget is selected first, and entries that don't apply to it stay hidden.

| Entry | What it does |
|---|---|
| **Copy**, **Cut**, **Paste to replace** | See [Copy, cut and paste](#copy-cut-and-paste). |
| **Bring to front**, **Send to back**, **Order** | Move the widget to the last or first place among the widgets in its group, or, under **Order**, one place later (**Bring forward**) or earlier (**Send backward**). Keys: <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>&#93;</kbd> or <kbd>&#91;</kbd> for one place, plus <kbd>Alt</kbd>/<kbd>Option</kbd> to go all the way. |
| **Group**, **Ungroup** | **Group** (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>G</kbd>) puts the selected widgets into one group, which matches its parent inside a **Row**, **Column** or **Stack** and is a **Stack** elsewhere. **Ungroup** shows when one group is selected: it moves the children out and removes the group. The key never ungroups. |
| **Add auto layout**, **Remove auto layout**, **Simplify wrappers** | Line several widgets up in a **Row** or **Column**, place them freely again, or fold a stack of wrappers into one. See [Lay out widgets](layout.md) and the [list of wrappers](../reference/wrappers.md). |
| **Align**, **Edit gradient**, **Flip** | See [Shape widgets on the board](#shape-widgets-on-the-board) and [Snap, measure and align](#snapping-and-guides). |
| **Create component**, **Detach**, **Copy as new widget** | See [Build reusable components](components.md). |
| **Add child...**, **Replace with...** | Opens the widget picker dialog to fill an empty widget, or to swap the widget for the one you pick. **Replace with...** keeps its children and the properties the new widget also has. See [Add widgets](add-widgets.md#put-a-widget-inside-a-container). |
| **Play**, **Export as image...** | **Play** plays the screen or component right on the board: see [Play your app on the board](../test/instant-play.md). **Export as image...** saves a picture of it: see below. |
| **Remove** | Takes the selected widgets out of your design. A screen or component only leaves the board and stays in your project. Key: <kbd>Delete</kbd>, or <kbd>Backspace</kbd> on macOS. |

Later means lower in a **Column**, further right in a **Row**, and in front in a **Stack**, where later widgets sit on top. Each entry shows its own keys. An entry that can't run, such as **Bring forward** on the last widget, is greyed out. Right-click empty board space for **Undo**, **Redo**, **Save**, **Create a page** and **Paste**.

## Export as image

Need a picture of a screen, for a pitch deck or to show a teammate? Right-click a widget or screen and choose **Export as image...**. Choose a **Format** (**PNG** or **JPG**) and a **Size** (**1x** to **4x**, or type a number), then click **Export** and choose where to save.

**Transparent background** is available for PNG. **Resolution** shows the picture size in pixels, and **Export** turns off if a side would pass 8192 pixels. Exporting also works with the **View Only** role.

## Undo and redo

Press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> to undo. Press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> or <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Y</kbd> to redo. The board's right-click menu has **Undo** and **Redo** too. The keys do nothing while you type in a field.

Each area keeps its own history: every board, the [Library](library.md), and a screen opened on its own. To jump back several steps at once, press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> to open **Action History**. Click an entry to undo it and every later step. Dimmed entries are steps you undid. Click one to redo up to it.

:::tip Or ask Nowa AI
Select a widget, then type something like "Make this button full width with rounded corners." The selected widget is attached to your message automatically. See [Give Nowa AI context](../ai/context.md).
:::

## Next steps

- [Change widget properties](properties.md): edit what you selected in **Details**.
- [Lay out widgets](layout.md): rows, columns, stacks and sizes.
- [Use the Outline](outline.md): select any widget from the widget tree.
