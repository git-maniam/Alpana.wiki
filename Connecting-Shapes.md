[[Home]] › [[Working-on-the-Canvas]] › Connecting Shapes

# Connecting Shapes

Connectors join shapes with arrows, lines, branches or typed infrastructure links.

## 1. Connect directly from a shape handle

1. Select a shape or hover near it so its round connection handles appear.
2. Drag a handle onto another shape to connect them.
3. Or release on blank space to open **Quick-add** and create a connected new shape at the drop point.

## 2. Draw connectors freely with Edge Drawing mode

1. Click any connector item in the palette (**Edges**, **Infrastructure Connectors**, or pinned **Connectors** in Free Hand Canvas).
2. The cursor becomes a crosshair and a top banner reminds you that Edge Drawing mode is active (`Esc` cancels).
3. Drag anywhere on the canvas — between shapes, from a shape to blank space, or completely freehand on empty canvas.
4. Drag either end of an unattached connector onto a shape to snap-connect it.

> **Tip:** While an unattached connector remains on a Mermaid canvas, the status bar marks the diagram invalid (`Code` / `Problems` show the violation). As soon as both ends snap onto shapes (or you delete the unattached connector), `Valid Mermaid` returns automatically.

## 3. Bend, reshape and straighten arrows

- **Activate bend handles:** **Double-click** a connector on the canvas to show its bend handles (single-clicking selects it cleanly without accidental bends).
- **Reshape:** Drag segment midpoints or bend handles to route edges around shapes. Bent waypoints move with endpoints and save in the `%% @alpana` layout block.
- **Straighten / Reset:** Select the bent connector and click **Auto-Adjust** (or use **Reset Edge Route** in the menu/Inspector) to straighten only that edge without disturbing the rest of the diagram.

## 4. Hierarchy `Branch` connector (Mindmap, TreeView, Treemap, Ishikawa)

On Hierarchy diagrams, clicking **Branch** arms a tree-parenting connector:

- Drag from a parent node to another node to re-parent it (indentation updates automatically; cycles and invalid targets are refused cleanly).
- Drag from a parent node to blank canvas to quick-add a child node directly under it.

## 5. Typed infrastructure connectors (AWS / Azure / GCP OpenTofu)

When working on an AWS, Azure, or Google Cloud Architecture diagram, connectors carry an optional OpenTofu **Relation** in the Inspector (`Network`, `IAM`, `Load-balancer target`, `Event trigger`, `Encryption key`, `Dependency`, or `Data flow`). See [[OpenTofu-Infrastructure]].

## Change how an arrow looks

Select the edge and open **Element** in [[The-Inspector]] to edit its **Label**, **Line** (`solid`, `dashed`, `dotted`), **Path** (`orthogonal`, `straight`, `curved`), arrowheads, width, and colour.

Next: [[Moving-Resizing-and-Snapping]]

[[Home]]
