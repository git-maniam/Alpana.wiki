[[Home]] › [[Diagram-Types]] › Free Hand Canvas

# Free Hand Canvas (`.alpdiag`)

**Free Hand Canvas** lets you mix live Mermaid diagram blocks of different types alongside free shapes, groups, AWS/Azure/GCP cloud icons, and styled connectors on one infinite canvas.

## Create a Free Hand Canvas

1. Press **⌘N** to open the **New Diagram** gallery.
2. Pick **Free Hand** in the left sidebar and click **Free Hand Canvas** → **Create**.
3. Save files in Alpana's `.alpdiag` format.

## What you can place on the canvas

- **Live Mermaid Diagram blocks:** Embed Flowcharts, Sequence diagrams, Gantt charts, Architecture blocks, or any other diagram type. Double-click or select a block to edit its inner elements on the canvas or view its Mermaid source in the **Code** tab.
- **Free Shapes & Groups:** Rectangles, ellipses, notes, text blocks, and collapsible/styled groups. Style fill colours, stroke colours, and labels in the Inspector.
- **Cloud Icons:** AWS, Azure, and Google Cloud icon tiles (689 mapped directly to Python `diagrams` classes).
- **Pinned Connectors:** Always visible at the top of the Free Hand palette (**Line**, **Arrow**, **Double arrow**, **Dotted line**, **Dotted arrow**, **Thick line**, **Thick arrow**, **Curved line**, **Curved arrow**). Connectors can start or end on shapes, specific elements inside a diagram block, or empty canvas.

## Python & Mermaid export

- **Code tab (fixed on Python):** When no embedded Mermaid block is selected, the Code tab shows deterministic Python (`diagrams`) code generated from your shapes, cloud icons, groups, and links.
- **Edit or paste Python:** Edit or paste safe-subset Python in the Code tab to redraw shapes, groups, and links via the **Redraw** dialog (without touching embedded diagram blocks/notes).
- **Render preview:** Click **Render preview** in the Preview pane to render the generated diagram offline with the bundled Python + Graphviz runtime.
- **Export:** Export the full canvas as PNG, SVG, or PDF, export Python (`.py`), export Flowchart-compatible Mermaid, or export each embedded diagram block as its own `.mmd` file.

Next: [[Flow-and-Process-Diagrams]]

[[Home]]
