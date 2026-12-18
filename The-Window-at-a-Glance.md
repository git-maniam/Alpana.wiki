[[Home]] › [[Getting-Started]] › The Window at a Glance

# The Window at a Glance

This page names each part of the Alpana window so the rest of the guide is easy to follow.

## The top bar

The top bar runs across the top of the window. From left to right, it has:

- **Document title** and dirty dot (`•`) when changes are unsaved.
- **Canvas | Code switch.** Switch between drawing on the canvas (`⌘1`) and editing code + preview (`⌘2`).
- **Tool buttons** (Canvas tab): **Select** (`V`) and **Hand** (`H`).
- **Zoom to Fit** (`⇧⌘1`), **Actual Size** (`⌘0`), and the clickable **Zoom percentage** (`100%`).
- **Auto-Adjust:** Lays out selected shapes, resets selected bent routes, or re-lays out the whole diagram (`⇧⌘L`).
- **Redraw Canvas:** Rebuilds the whole canvas from the Mermaid source (with confirmation).
- **Export:** Opens the export dialog (PNG, SVG, PDF, Mermaid, Markdown, Python, or OpenTofu files).
- **Palette and Inspector toggles:** Show or hide the left and right docks.

## The tab strip

Under the top bar is the tab strip. Each open diagram has its own tab.

- A dot on a tab means it has unsaved changes.
- The **+** button opens a new tab.
- When many tabs are open, the tab strip scrolls horizontally so `+` and the active tab stay accessible.

See [[Tabs-and-Multiple-Documents]].

## The Shape Library / Palette (left)

The left panel holds **Shapes** you can add (with Search, Recent, diagram-specific sections, **Other Shapes**, and **Pinned Connectors** in Free Hand Canvas) plus the **Layers** list to locate and centre elements on the canvas. See [[Shapes-and-the-Palette]].

## The canvas (middle)

The canvas is infinite. A small **minimap** sits in the bottom-right corner and avoids overlapping diagram labels when you move around. See [[Zoom-and-Navigation]].

## The Inspector (right)

The Inspector has two tabs: **Element** (for the selected shape or connector) and **Diagram** (for document-wide settings, **Appearance**, **Mermaid Settings**, **Accessibility**, and **OpenTofu**). See [[The-Inspector]].

## The Code tab & Preview pane

In the **Code** tab (`⌘2`), switch between **Mermaid**, **Python**, and (on AWS/Azure/GCP architectures) **OpenTofu**. A collapsible **Preview** pane on the right displays Mermaid's rendered output, Python Graphviz preview, or an OpenTofu resource summary. See [[The-Code-Tab]].

## The status bar (bottom)

The status bar along the bottom shows:

- The diagram type, direction, active cloud preset (if any) and element count.
- A status message when an action completes or fails.
- A **validity chip**:
  - **Valid Mermaid** (or **N errors** / **N warnings** — click or press `⇧⌘E` to open Problems).
  - **Not Mermaid: Python only** when a foreign non-Mermaid shape is placed on a diagram.
  - **OpenTofu: strict** or **N items not in OpenTofu** when Strict alignment is active on a cloud architecture diagram.
- Switches for **Snap to grid** and **Minimap**, plus the **Appearance** button (**Auto**, **Light**, **Dark**).

Next: [[Working-on-the-Canvas]]

[[Home]]
