[[Home]] › [[Files-and-Export]] › Saving and Opening

# Saving and Opening

## Open a file

1. Press **⌘O**, or choose **File > Open…**
2. Pick a file that ends in `.mmd`, `.mermaid` or `.md`.

You can also click **Open File…** in the New Diagram gallery (⌘N).

> **Tip:** Choose **File > Open Recent** to reopen one of your last files. The list holds up to 10 files.

## Save a file

| Action | Shortcut |
|---|---|
| Save | ⌘S |
| Save As… | ⇧⌘S |

Save As… saves a `.mmd` file. The default name is `Untitled.mmd`.

A dot on a tab means the diagram has changes that are not saved yet.

## The layout block

Alpana remembers where each shape sits. It stores those positions in a comment block at the end of the `.mmd` file. The block starts with `%% @alpana v1` and ends with `%% @end`.

- Mermaid ignores the block.
- Moving or resizing a shape changes only this block.
- Editing the text changes only the lines that the edit affects.
- If nothing has changed, the file saves exactly as it was.
- Saving the block is always on. There is no switch for it.
- The block is folded in the Code tab, so you do not see it there.
- A file you edit outside Alpana still opens. Shapes are matched by their ids.

> **Tip:** You can delete the block. The diagram is then laid out automatically. See [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]] for how to reset the layout.

## Files from other people

Alpana treats every file you open as untrusted. It never opens links on its own, and it never runs click actions in the diagram.

**Next:** [[Exporting|Exporting]]

[[Home]]
