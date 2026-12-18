[[Home]] › [[Files-and-Export]] › Exporting

# Exporting

Export diagrams as crisp images, PDFs, clean Mermaid, Markdown, Python, or a five-file OpenTofu folder.

## Steps

1. Click **Export** in the top bar, or choose **File > Export…**.
2. Pick a format from the table below.
3. Choose the destination filename or folder (Alpana remembers your active document folder or recent export location).

## Formats

| Format | Extension / Output | Notes |
|---|---|---|
| **PNG** | `.png` | Raster image at `2×` (large scenes scale proportionally within bitmap limits so nothing clips) |
| **SVG** | `.svg` | Vector image matching the canvas and bundled icons |
| **PDF** | `.pdf` | Vector PDF document |
| **Mermaid / Mermaid + icon packs** | `.mmd` | Clean Mermaid source (plus icon packs when needed). Prompts before dropping OpenTofu data; disabled while foreign shapes exist |
| **Markdown** | `.md` | Diagram embedded in Markdown fence |
| **Python (`graphviz` / `Diagrams`)** | `.py` | Generated deterministic Python program (available for 22 Mermaid types, foreign-shape diagrams, and Free Hand Canvas) |
| **OpenTofu files (folder)** | 5 `.tofu` files | Available on AWS, Azure, and GCP diagrams: `versions.tofu`, `providers.tofu`, `variables.tofu`, `main.tofu`, `outputs.tofu` |

## Good to know

- Exports never contain app decoration (except Mermaid themes you explicitly chose).
- OpenTofu export stages all 5 files safely, refuses symlink target paths, confirms before writing into folders with existing `.tf`/`.tofu` files (warning about `.tf` shadowing), and optionally formats generated blocks with `tofu fmt`.
- If you have unapplied edits in the OpenTofu Code view, Export uses the applied model and alerts you.

Next: [[Tabs-and-Multiple-Documents]]

[[Home]]
