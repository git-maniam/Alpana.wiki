[[Home]] › [[Files-and-Export]] › Saving and Opening

# Saving and Opening

## Open a file

1. Press **⌘O**, choose **File > Open…**, or click **Open File…** in the New Diagram gallery (`⌘N`).
2. Or drag and drop `.mmd`, `.alpdiag`, `.mermaid`, or `.md` files directly from Finder onto the Alpana window (or double-click in Finder).
3. Markdown files containing multiple `mermaid` code fences open a picker so you can choose a block (and export/copy updates back via **File > Copy as Markdown**).

> **Tip:** Choose **File > Open Recent** to reopen any of your last 10 files.

## Save a file

| Action | Shortcut |
|---|---|
| Save | `⌘S` |
| Save As… | `⇧⌘S` |

- Mermaid diagrams save as `.mmd` (`Untitled.mmd` default or derived from your diagram title).
- Free Hand canvases save as `.alpdiag`.
- If a file was modified or deleted on disk by another tool while open in Alpana, Alpana warns you before overwriting on Save.
- Non-UTF-8 encodings such as UTF-16/UTF-32 BOM files show clear conversion guidance instead of silently failing.

## The `%% @alpana` layout block

Alpana stores canvas positions, manual edge waypoints, colours, foreign shapes, and OpenTofu metadata inside a trailing comment block (`%% @alpana v1 ... %% @end`):

- Mermaid ignores this block completely.
- Moving, resizing, styling, or editing OpenTofu fields changes only the layout block, leaving your Mermaid code clean.
- Unedited files re-save byte-identically.
- You can toggle **Store layout in file** in the **Diagram** Inspector tab; if turned off while OpenTofu edits exist, Alpana warns before discarding unsaved OpenTofu data.
- Files edited outside Alpana reopen and match shapes safely by Mermaid ID/type.

## Security & untrusted files

Alpana treats every opened and pasted file as untrusted: it never runs `click` callbacks, never opens links automatically, never executes pasted Python or HCL, and enforces strict file-size and nesting limits.

Next: [[Exporting]]

[[Home]]
