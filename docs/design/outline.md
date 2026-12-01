---
title: Use the Outline
description: See your design as a widget tree, jump to any widget, reorder widgets by dragging, and preview the branches of a condition.
sidebar_label: Outline
keywords: [outline, outline panel, outline chip, widget tree, layers, hierarchy, reorder, drag to reorder, conditions, branches, wrappers, home screen, select widget, right-click menu]
---

The Outline lists every widget on the board as a tree, like a table of contents for your design. It's the quickest way to find a widget, to select one that's hidden or hard to click, such as a widget behind another one, and to reorder widgets by dragging.

## Open the Outline

The **Outline** floats at the top left of every board, and of a screen or component opened on its own. It starts closed, as a small **Outline** chip: click it to open the tree, and click the title to close it again. Drag its inner edge to make it wider. On a board, every screen, component and loose widget is a top-level row.

![The Outline panel with HomePage expanded: the home icon, the appBar slot row, the selected Button row (highlighted, with the layers icon) and the loose Container row.](/img/docs/design/design-outline-1.png)

![The home screen opened on its own: the floating Outline at the top left of the board (highlighted, open, with the HomePage row), the Details card at the top right with the Variables icon in its header, and in the top bar the Back and Forward arrows, the Boards chip (showing Boards) and the HomePage chip, highlighted together.](/img/docs/design/design-outline-2.png)

Every row starts collapsed. When you select a widget on the board, the Outline opens the rows above it and scrolls to it, so you can see right away where it sits in your design. A component you use stays collapsed when you select it: click its chevron to see what's inside.

## Read the tree

Rows are nested the way your widgets are: a card inside a column shows as a row inside the column's row. Where it helps, a row is named after what it shows: the data a text reads, an icon's name or an image's file.

| You see | It means |
|---|---|
| Chevron | Expand or collapse the rows inside. |
| Orange home icon on the right | The home screen, the one your app opens on. |
| Purple name | A component (a reusable widget you built) used inside a screen or another component. |
| Layers icon on the right | The widget has wrappers, such as Padding or Scroll View, that add spacing, scrolling and similar extras around it. Hover for their names. Click to unfold them as rows above the widget. |
| Tag icon | A slot, a named place that holds a widget, such as `appBar`. |
| Repeat icon | Widgets repeated for each item in a list, such as one card per product. |
| Split icon with branch rows | A condition that decides which widgets show. |
| Dimmed row | A branch that isn't showing. |

## Select, find and zoom

- Click a row to select the widget. <kbd>Shift</kbd> + click adds to the selection. The Outline and the board stay in sync, and hovering a row highlights the widget on the board.
- Double-click a row to zoom the board to that widget. If Nowa can't find it on the board, you see **Cannot find widget … on the board.**
- Right-click a widget row for the same menu as on the board. On a row that's part of your selection, it acts on every selected widget. Any other row is selected first. From there you can copy, group, reorder, replace or remove widgets, or **Create component**, all without leaving the tree. See [Select, move and resize](select-and-edit.md#use-the-right-click-menu) for every entry.

## Reorder by dragging

Drag a row and drop it above, inside or below another row. It's handy when the board is crowded, for example to move a button into another card. A line, or a box for "inside", shows where it will land, and only valid places accept the drop. The widget moves in your design too, and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> undoes it.

In a **Stack**, the order of the rows is the stacking order: later rows sit on top. Reordering also works from the board. See [Select, move and resize](select-and-edit.md).

## Preview the branches of a condition

Some screens show different widgets in different situations, for example a loading spinner while data loads and the list once it's there. A [**Conditional**](../logic/expressions.md#conditional) that picks between two widgets works this way, and so do conditions in screens Nowa AI builds. For each one, the Outline has a condition row with one branch row per outcome. The eye on a branch tells you its state:

- **Shown by the condition**: the board shows this branch now.
- **Click to show this branch**: the board shows another branch.
- **Shown on click. Click again to let the condition decide**: you forced this branch.

Click a branch row to make the board show it, so you can design every case, not only the one showing right now. Click it again to let the condition decide. This changes only what the board shows: it isn't saved and doesn't change your app, so it's safe to flip through every branch. To learn how conditions work, see [Expressions and conditions](../logic/expressions.md).

## Next steps

- [Select, move and resize](select-and-edit.md) widgets on the board.
- [Change widget properties](properties.md) of the widget you selected.
- [Build reusable components](components.md) and spot their instances in purple.
