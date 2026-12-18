[[Home]] › Troubleshooting and FAQ

# Troubleshooting and FAQ

Quick answers to common questions.

### Why is the status bar amber with `"Not Mermaid: Python only"`?

You placed a **foreign shape** (a shape from another diagram type, such as a Sequence actor inside a Flowchart) that Mermaid syntax cannot express. Every element on the canvas stays editable, Python code & preview remain active, and deleting the foreign shape returns the diagram to `Valid Mermaid`.

### Why don't I see the OpenTofu tab or OpenTofu Inspector fields?

OpenTofu (`CR-010`) is only enabled on the three cloud presets in **Architecture** (`Amazon Web Services`, `Microsoft Azure`, and `Google Cloud`). Standard Flowcharts, Sequence diagrams, generic Architecture diagrams, and Free Hand Canvases do not activate OpenTofu.

### How do I bend an arrow, and how do I straighten it again?

**Double-click** an arrow to show its bend handles and drag waypoints where you want. To straighten it again without changing the rest of the diagram, select the bent arrow and click **Auto-Adjust** (or use **Reset Edge Route**).

### Why is Redraw Canvas disabled?

**Redraw Canvas** is only available for a valid Mermaid diagram when the code has zero syntax errors. It is disabled on Free Hand Canvas (`.alpdiag`) or while Mermaid has parse errors in the Code tab.

### Why is the canvas read-only?

Your Mermaid text has a syntax error. The canvas holds the last valid drawing until you fix the error in the **Code** tab (`⌘2`) or **Problems** panel (`⇧⌘E`).

### Why is `tofu fmt` disabled or reporting an error during OpenTofu export?

Alpana runs optional `tofu fmt` only when the `tofu` CLI binary is installed on your Mac (`PATH` / Homebrew folders) and never runs `tofu init` or any network command. If `tofu` is missing or formatting fails, your generated files are preserved intact.

### How do I reset the `%% @alpana` layout?

1. Either select nothing and press **`⇧⌘L`** (**Auto-Adjust Diagram**), OR open the `.mmd` file in a text editor and delete the trailing `%% @alpana v1 ... %% @end` block (deleting that block also discards OpenTofu properties/links stored in it).

### Why did `Add a shape` or `Auto-Adjust` refuse a change?

Some Mermaid types enforce strict rules (e.g. only one start state, no cycles in Dependencies or Hierarchy `Branch` re-parenting). Alpana shows an inline message explaining why instead of breaking your file.

### Does Alpana work offline?

Yes. Alpana works completely offline (including its bundled Mermaid preview, Python + Graphviz runtime, and offline OpenTofu catalogues) and sends zero telemetry.

[[Home]]
