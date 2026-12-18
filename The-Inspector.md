[[Home]] › [[Working-on-the-Canvas]] › The Inspector

# The Inspector

The Inspector sits on the right side of the window. It updates dynamically for the selected element (`Element`) or the document (`Diagram`).

## Two tabs

- **Element:** Appears when one or more shapes, groups or connectors are selected.
- **Diagram:** Active when nothing is selected, or when switching manually to edit diagram-wide settings and cloud provider configuration.

Show or hide the Inspector from the top bar toggle button.

## The Element tab

Common fields depend on diagram type:

- **Node / Shape:** **Id**, **Label**, **Markdown label**, **Shape**, **Icon / Image**, **Classes**, and **Fill colour** presets (`Neutral`, `Indigo`, `Teal`, `Amber`, `Rose`, `Lavender`, or custom colour picker).
- **Connector / Edge:** **Label**, **Relation** (on AWS/Azure/GCP diagrams), **From/To ports** (`Architecture`), **Line style** (`Solid`, `Dashed`, `Dotted`, **Path** `Orthogonal`/`Straight`/`Curved`, **Width**, **Colour**), **Start/End arrowheads**, and **Length** (`Flowchart`).
- **OpenTofu (AWS / Azure / GCP):** Appears under **Element → OpenTofu** when an infrastructure icon is selected. Edit required/recommended provider arguments, pick an explicit resource type when an icon matches several types, attach extra subnets, switch plain-text secrets to `ephemeral`/`sensitive` variables, or add typed HCL arguments via **Add properties as JSON** (`{"monitoring":true,"tags":{"Env":"dev"}}`).

## The Diagram tab

- **General:** **Title** (separate from filename) and **Store layout in file** switch.
- **Appearance:** Theme (`Default`, `Dark`, `Forest`, `Neutral`, `Redux`, `Alpana Rice on Earth`, `Alpana Festival`), Look (`Classic`, `Neo`, `Hand Drawn`), Hand Draw Seed, Font Family, and Layout (`Dagre`, `ELK`, etc.).
- **OpenTofu (AWS / Azure / GCP):** Toggle **Strictly align with OpenTofu**, edit active cloud provider arguments (`region`, `project`, `subscription_id`), or add safe provider arguments via **Add properties as JSON**.
- **Type settings:** Type-specific diagram settings (such as **Direction**).
- **Mermaid Settings** *(collapsed by default)*: Settings that affect Mermaid's own renderer (`layout`, `elk`, `grid`, `htmlLabels`, `maxTextSize`, `maxEdges`, `themeCSS`, etc.) without changing Alpana's canvas layout. Disabled automatically when foreign shapes are present.
- **Accessibility** *(collapsed by default)*: `accTitle` and `accDescr`.

Next: [[The-Code-Tab]]

[[Home]]
