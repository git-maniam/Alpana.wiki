[[Home]] › Troubleshooting and FAQ

# Troubleshooting and FAQ

Quick answers to common questions.

### Why is the canvas read-only?

Your Mermaid code has an error. The canvas shows the last valid diagram and cannot be edited until the code is fixed. Open the Code tab (⌘2) and fix the errors listed in the Problems panel (⇧⌘E). See [[Problems and Quick Fixes|Problems-and-Quick-Fixes]].

### Why was my shape drop refused?

Some drops are refused. Alpana shows a message that explains why. For example, a diagram can have only one start state per level.

### Why does my diagram type have no palette?

Every one of the 33 types has a palette and canvas editing. If the palette is empty, the Mermaid in the Code tab probably has an error, which leaves the canvas read-only. Open the Problems panel (⇧⌘E) and fix the first error. See [[Diagram Types|Diagram-Types]].

### Why can't I make the window smaller?

The window has a minimum size of 980 by 620.

### Where are the shape positions stored?

At the end of the `.mmd` file, in a comment block that starts with `%% @alpana v1` and ends with `%% @end`. Mermaid ignores it. See [[Saving and Opening|Saving-and-Opening]].

### How do I reset the layout?

Delete the layout block and the diagram is laid out automatically again.

1. Open the file in a plain text editor. The Code tab hides the block.
2. Delete the lines from `%% @alpana v1` to `%% @end`.
3. Save the file and open it in Alpana.

> **Tip:** If you want to keep the current positions, copy the file first.

You can also press **⇧⌘L** (View > Auto-arrange Diagram) to lay out the diagram again.

### What does Beta mean?

A Beta type uses Mermaid syntax that is still in beta. Its gallery card shows a β badge. The syntax may change in later versions.

### Does Alpana work offline?

Yes. Alpana works offline. It does not send telemetry.

### Why don't links open when I open a file?

Alpana treats files you open as untrusted. It never opens links on its own, and it never runs click actions.

### Why does a line break in a label turn into a space?

Journey, Timeline, Kanban and ZenUML use single-line syntax, so a line break becomes a space. Sequence, Use Case and Block store line breaks as `<br/>`.

### Why is there no Edit menu?

That is on purpose. Undo (⌘Z), Redo (⇧⌘Z) and Duplicate (⌘D) work from the keyboard. See [[Menus|Menus]].

### Which arrow styles can I use in Agentflow?

Agentflow edge styles are limited to the three operators Mermaid supports: solid arrow, dotted line and cross.

### Why did Alpana rewrite a whole diagram body?

This is rare. Invisible edges, or a minimum length above 1 on a labelled edge, can make Alpana rewrite the whole diagram text instead of only the changed lines.

[[Home]]
