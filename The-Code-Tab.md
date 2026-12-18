[[Home]] › The Code Tab

# The Code Tab

The Code tab keeps source editing beside the canvas. Choose **Mermaid**, **Python**, or **OpenTofu** from the language selector. The preview pane shows the applied diagram; it can be opened or closed from the pane controls.

## Mermaid

Edit Mermaid source and use **Redraw** to review and apply changes to the canvas. Invalid Mermaid is reported in Problems and does not replace the current diagram. Mermaid is the portable source format for supported Mermaid diagrams.

## Python

View or edit the generated Python source. **Render preview** displays the generated program's preview; it does not execute arbitrary text pasted into the editor. Pasting Python and choosing **Redraw** uses Alpana's safe parser and review dialog.

## OpenTofu

The OpenTofu view has five separately editable files: `versions.tofu`, `providers.tofu`, `variables.tofu`, `main.tofu`, and `outputs.tofu`. All edits belong to one shared draft. Switch files freely, then choose **Apply changes** to validate and review the combined draft. **Discard draft** rolls back edits to all five files.

In the review dialog, choose **Redraw** to apply supported HCL to the canvas, **Keep editing** to return to the draft, or **Roll back** to discard the draft. Paste uses the same bounded parser and review. HCL is never executed by the parser. Unsupported declarations may be retained as code without being represented on the canvas; see [[OpenTofu-Infrastructure]] for limitations and export steps.

## Problems and keyboard use

The Problems panel lists parse errors, warnings, and available quick fixes. Use the panel and editor controls as labeled; full keyboard-order and VoiceOver coverage is still being verified.

Next: [[Problems-and-Quick-Fixes]]
