[[Home]] › [[The-Code-Tab]] › Problems and Quick Fixes

# Problems and Quick Fixes

Alpana inspects your diagram continuously and highlights syntax errors, Mermaid rule violations, and OpenTofu diagnostics in the **Problems** dock.

## How issues appear

- **Status bar validity chip:** Shows `Valid Mermaid` (green check) or severity counts (`N errors`, `N warnings`), or `Not Mermaid: Python only` / `OpenTofu: strict` / `N items not in OpenTofu`. Click the chip or press `⇧⌘E` to open Problems.
- **Inline code markers:** Red squiggles and gutter severity icons mark affected lines in the editor.
- **Canvas markers (OpenTofu Strict):** Unmapped icons, unattached connectors, or incomplete required arguments are flagged directly on canvas elements and in Problems (`tofu.*` codes).

## Open the Problems panel & apply quick fixes

1. Press **`⇧⌘E`** (or **View > Show Problems**) to open the Problems dock.
2. Click any row to jump directly to its line or canvas element.
3. Press **`⌘.`** at a highlighted caret location (or click a **Fix** link inside a Problems row) to apply an unambiguous quick fix:
   - Replace deprecated cloud icon aliases (`icon-alias` / `unknown-icon`).
   - Convert an OpenTofu plain-text secret literal into an `ephemeral` + `sensitive` variable (`"Use a secret variable"`).

## Common diagnostics

| Diagnostic | Meaning & Action |
| --- | --- |
| Unattached connector (`CR-002`) | Snap both ends onto shapes or delete the dangling connector to restore `Valid Mermaid` |
| `tofu.missing_argument` | Resource is missing a required provider field (`# TODO` emitted in HCL until filled in Inspector) |
| `tofu.secret_literal` | Secret is stored as plain text; click `"Use a secret variable"` to fix |
| `tofu.unmapped` / `tofu.unmapped_edge` | Icon or connector has no OpenTofu mapping/relation (omitted from HCL, marked in Strict mode) |
| `tofu.unsafe_kept` | Kept HCL block (e.g. `provisioner` or kept secret) preserved verbatim without execution |

Next: [[Completion-and-Hover]]

[[Home]]
