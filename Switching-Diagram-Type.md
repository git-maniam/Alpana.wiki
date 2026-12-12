[[Home]] › [[Diagram-Types]] › Switching a Diagram's Type

# Switching a Diagram's Type

You can change an open diagram to another type from the palette.

## Steps

1. Open the **Palette** on the left.
2. Open the collapsed **Other Shapes** section.
3. Use an item from the type you want. Click the item and then click the canvas, double-click it, or drag it onto the canvas.

The diagram switches to that type.

## What happens to your text

| Part of the document | What happens |
|---|---|
| The header line | Replaced by the new type's header |
| The old body | Kept as `%%` comments, so you can still read it in the Code tab |
| The change | Counts as one undo step |

> **Tip:** Press **⌘Z** to undo the switch in one step.

A blank document, or one with only a header line, switches without asking.

## If a drop is refused

Some drops are refused, and Alpana shows a message that says why. For example, a diagram can have only one start state per level. See [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]].

**Next:** [[Diagram Types|Diagram-Types]]

[[Home]]
