[[Home]] › The Code Tab

# The Code Tab

The Code tab shows your diagram as Mermaid text. You can type or paste Mermaid here, and the canvas updates to match.

To open it, click **Code** in the top bar, or press **⌘2** (View > Code).

## What you will see

| Part | What it does |
|---|---|
| Editor | Shows the Mermaid text with colours and line numbers |
| Red squiggle and gutter icon | Mark a line that has an error |
| Status bar | Shows **N errors** when something is wrong, or **Valid Mermaid** when it is fine |
| Problems panel | Lists every error with its line, column and message (⇧⌘E) |
| Completion popup | Suggests words while you type |

## How the code and canvas stay in sync

1. Type or paste Mermaid in the editor.
2. Alpana waits about 150 ms after your last key press.
3. It reads the code again and updates the canvas.

If the code has an error, the canvas keeps showing the last valid diagram. The canvas is read-only until the code is valid again.

## Editing keys

| Key | Action |
|---|---|
| Tab | Indent |
| Shift+Tab | Outdent |
| Enter | Start a new line at the same indent |
| ⌘= / ⌘- | Make the code font bigger or smaller (6 to 48 pt) |

> **Tip:** In the Code tab, ⌘= and ⌘- change the code font size. On the canvas, the same keys zoom.

The layout block at the end of the file is folded, so you do not see it here. Read [[Saving and Opening|Saving-and-Opening]] to learn what it does.

To learn the canvas, read [[Working on the Canvas|Working-on-the-Canvas]].

**Next:** [[Problems and Quick Fixes|Problems-and-Quick-Fixes]]

[[Home]]
