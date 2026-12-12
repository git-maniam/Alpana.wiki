[[Home]] › [[Diagram-Types]] › Data and Chart Diagrams

# Data and Chart Diagrams

These diagrams show numbers, shares and groups. All of them are interactive. Values are edited in the Inspector, and the charts also have handles you can drag.

## Pie (`pie`)

Shows the parts of a whole as slices.

**Editing:** Interactive. Drop slices and a title from the palette, edit label and value in the Inspector, and drag a slice around the pie to reorder it. A slice cannot be negative.

## XY Chart (`xychart-beta`)

Shows values on two axes.

**Editing:** Interactive. Every value is a handle: drag a bar's top or a line point up or down, or pull a bar's top edge, to change the value. Add bar and line series, a title and axes from the palette. Edit names, values, categories and ranges in the Inspector. Horizontal charts keep their `horizontal` keyword but are drawn vertically.

## Quadrant Chart

Places items into four areas of a grid, such as priorities.

**Editing:** Interactive. Elements snap to fixed slots.

## Sankey

Shows how quantities flow from one part to another.

**Editing:** Interactive. Drag the top or bottom edge of a flow's handle to change its value. Drop a flow from the palette (onto a node to start there). Rename a node and every row that uses it is renamed. You cannot move nodes by hand: their order follows the rows.

## Radar (`radar-beta`)

Shows values across several axes at once.

**Editing:** Interactive. Beta syntax. Drag a value handle along its axis to set the value. Add curves, axes, a title and options (`max`, `min`, `ticks`, `graticule`, `showLegend`) from the palette. A new axis adds a 0 to every curve. To remove an axis, edit the code, because every curve has a value for it.

## Treemap (`treemap-beta`)

Shows parts as nested rectangles, sized by value.

**Editing:** Interactive. Beta syntax. Tile area follows value. Resize a leaf to rescale its value, drag a tile onto a section to move it in, and add sections and leaves from the palette. A leaf cannot hold other tiles.

## Venn (`venn-beta`)

Shows overlapping groups.

**Editing:** Interactive. Beta syntax. Resize a set or an overlap to change its size, drop text onto a set, and add sets and overlaps from the palette. Removing a set also removes the overlaps that use it. The sets sit on a ring, not in an area-exact layout.

## Packet

Shows the fields of a data packet.

**Editing:** Interactive. Elements snap to fixed slots.

> **Tip:** You can also change any of these in the Code tab. Check the Problems panel (⇧⌘E) for errors.

**Next:** [[Thinking and Strategy Diagrams|Thinking-and-Strategy-Diagrams]]

[[Home]]
