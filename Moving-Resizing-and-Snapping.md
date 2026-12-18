[[Home]] › [[Working-on-the-Canvas]] › Moving, Resizing and Snapping

# Moving, Resizing and Snapping

You can move and resize shapes manually, use smart alignment guides, or let Alpana lay out your selection or whole diagram.

## Move a shape

- With the **Select** (`V`) or **Hand** (`H`) tool, drag a shape to move it. Smart alignment guides snap centres and edges cleanly to neighbouring shapes.
- Press **Arrow keys** to nudge selected shapes `1 pt` (`Shift + Arrow` nudges `10 pt`).
- Dragging a bent connector's endpoint re-anchors attached paths onto shape outlines automatically.

## Resize a shape

1. Select one or more shapes (`⌘A` or `Shift+click`).
2. Drag any corner or side handle (hold `Shift` to preserve aspect ratio).

## Snap to grid

- Toggle **Snap to grid** in the status bar or press `⇧⌘'`.
- Hold `⌘` while dragging to invert snapping temporarily for that drag.

## Auto-Adjust (`⇧⌘L`)

The top bar **Auto-Adjust** button adapts to your current selection:

| Selection | What Auto-Adjust does |
| --- | --- |
| **One or more connectors** | Straightens and re-routes only the selected edges |
| **One or more shapes** | Arranges only the selected shapes without disturbing the rest |
| **Nothing selected** | Lays out the entire diagram and re-routes all edges |

## Redraw Canvas

Click **Redraw Canvas** beside **Auto-Adjust** in the top bar when you want to rebuild the entire canvas cleanly from the current Mermaid text (full re-parse and fresh layout, with a confirmation prompt). Foreign shapes and links remain intact.

## Store layout in file

Moving and resizing update only the `%% @alpana` layout block when **Store layout in file** is enabled in **Diagram** Inspector settings.

Next: [[Selecting-Duplicating-and-Deleting]]

[[Home]]
