[[Home]] › [[Working-on-the-Canvas]] › Shapes and the Palette

# Shapes and the Palette

The left dock contains the **Shape Library** (Shapes & Layers), giving you access to every shape, icon, connector, and element in your diagram.

## What is in the palette

- **Search shapes:** Filter items by name, syntax keyword, or cloud service code (`ec2`, `lambda`, `sql`, etc.).
- **Recent:** Quick access to shapes you placed recently.
- **Diagram sections & Connectors:** Shapes for the active diagram type, **Edges** (such as Arrow, Dotted, Thick, or **Branch** on Hierarchy diagrams), and **Infrastructure Connectors** when **Strictly align with OpenTofu** is enabled.
- **Pinned Connectors (Free Hand Canvas):** Always visible at the top of the `.alpdiag` palette (`Line`, `Arrow`, `Double arrow`, `Dotted`, `Thick`, `Curved`).
- **Other Shapes:** Shapes from other Mermaid diagram types.
- **Layers:** Lists elements in the diagram; clicking an item selects and centres it on the canvas without changing zoom or document order.

## Add a shape

1. **Click and click:** Click a tile in the palette, then click on the canvas (or inside a group/subgraph container).
2. **Double-click:** Double-click a tile to place it cleanly on the canvas.
3. **Drag:** Drag a tile onto the canvas or directly onto an existing arrow to insert it in the middle.

Press `Esc` to disarm a selected palette tile.

## Using Other Shapes (Foreign Shapes vs Type Switching)

When you pick a shape from **Other Shapes** that does not belong to the active diagram type:

- **On a diagram type with Python output (e.g. Flowchart):** Alpana asks `"Add a shape that is not Mermaid?"`
  - **Yes:** The shape is added alongside your existing diagram in **Python-only mode** (`Not Mermaid: Python only`). All shapes stay visible; Mermaid Code editing and Mermaid Settings are paused until the foreign shape is deleted.
  - **No:** Nothing is added.
- **When dropping into an empty/header-only diagram or triggering a type switch:** Alpana switches the diagram type and preserves the previous body as Mermaid comments (one undo step). See [[Switching-Diagram-Type]].
- **On a diagram type without Python output:** Foreign drops that cannot be represented are refused cleanly.

## Cloud icons in Flowcharts and Architecture

AWS, Azure, Google Cloud, and `shape:` icons render directly on Flowchart nodes as well as Architecture diagrams (`architecture-beta` and Free Hand Canvas).

Next: [[Editing-Labels]]

[[Home]]
