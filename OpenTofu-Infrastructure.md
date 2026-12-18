[[Home]] › [[Diagram-Types]] › [[Architecture-Diagrams]] › OpenTofu Infrastructure

# OpenTofu Infrastructure (AWS, Azure & GCP)

Alpana generates and reads a supported subset of **OpenTofu v1.13** HCL for the **Amazon Web Services**, **Microsoft Azure**, and **Google Cloud** vendor presets (`architecture-beta`). Supported resources and typed relationships appear on the canvas; unsupported or unmodelled declarations are retained in the code and reported where possible. A successful parse does not mean every cloud resource or relationship can be drawn. See the [current coverage and open items](https://github.com/git-maniam/Alpana/blob/main/docs/OPENTOFU.md#17-provider-evidence-and-open-items).

## Start a cloud infrastructure diagram

1. Press **⌘N** to open the **New Diagram** gallery.
2. Under **Architecture**, select **Amazon Web Services**, **Microsoft Azure**, or **Google Cloud** (either a starter template or blank cloud preset).
3. Each diagram stays scoped to **one cloud**; icons from other vendors can still be placed visually as diagram-only annotations.

## Edit properties in the Inspector

- **Element → OpenTofu:** Select any mapped cloud icon or group container (VPC, Subnet, Resource Group, VNet) to fill required and recommended provider fields (`CIDR`, `AMI`, `instance_type`, `machine_type`, DB engine/class, extra `subnet_ids`, etc.). Where one icon maps to several resource types (e.g. ECS cluster vs service), pick the resource type in the form.
- **Diagram → OpenTofu:** Configure the active provider (`region`, `project`, `subscription_id`, AzureRM `features {}`) and toggle **Strictly align with OpenTofu**.
- **Add properties as JSON:** Both Element and Diagram forms let you paste a JSON object of additional schema-valid attributes (e.g. `{"monitoring":true,"tags":{"Environment":"dev"}}`) that immediately turn into editable Inspector fields and typed HCL arguments.

## Typed Infrastructure Connectors & Strict Mode

Set a connector's **Relation** in the Inspector (or draw directly from **Infrastructure Connectors** in the palette when Strict mode is enabled):

- **Network:** Generates AWS Security Groups + ingress/egress rules or GCP tagged `compute_firewall` rules.
- **IAM:** Generates IAM roles/policies/instance profiles (AWS), `azurerm_role_assignment` (Azure), or service accounts + IAM members (GCP).
- **Load-balancer target**, **Event trigger** (e.g. S3 → Lambda aggregated notification), **Encryption key** (supported targets only), **Dependency** (`depends_on`), **Data flow** (diagram-only), and **Containment** (parent group references). Provider support varies by target and is listed in the engineering spec.
- **Strictly align with OpenTofu:** Turns on immediately, hiding unmappable icons in the palette, flagging non-mappable elements/untyped edges on canvas & in Problems (`N items not in OpenTofu`), and omitting them from generated HCL without deleting anything from your canvas.

## Secret protection (D10)

- Plain-text secret literals trigger a `tofu.secret_literal` warning in Problems (values are never echoed in logs or diagnostics).
- Click **"Use a secret variable"** to remove the literal, create an `ephemeral` + `sensitive` variable in `variables.tofu` without a default, and bind write-only fields (`password_wo`, `root_password_wo`, `secret_data_wo`) with explicit `_wo_version` rotation tracking (or a `sensitive` variable with state warning where write-only is unavailable).

## View and edit OpenTofu (`⌘2`)

- **Five-file editor:** Switch the Code tab to **OpenTofu**. The files `versions.tofu`, `providers.tofu`, `variables.tofu`, `main.tofu`, and `outputs.tofu` have separate editable sections and share one draft. Edits remain unsaved until **Apply changes**. **Discard draft** restores all five applied files.
- **Apply and redraw:** Apply validates the combined draft. In the review dialog, choose **Redraw** to update the canvas from supported HCL, **Keep editing** to return to the draft, or **Roll back** to discard the draft. Invalid or unsupported HCL can prevent a redraw; retained declarations are not necessarily represented by canvas shapes. The parser does not execute HCL.
- **Paste:** Pasting `.tofu` or `.tf` uses the same bounded parser and review path. Unsupported/custom blocks can be retained as code without being drawn. Check review diagnostics and the current coverage list before relying on the resulting topology.
- **Folder export:** Choose **Export… → OpenTofu files (folder)** to export all five `.tofu` files. Export uses staging and rollback, refuses symlink targets, warns about `.tf` shadowing/overrides, and can optionally run `tofu fmt` when installed.

## Known coverage limits

- Some resources are kept in the source without a corresponding canvas shape, and some inferred cloud relationships remain incomplete. In particular, the Azure school-portal example still needs an end-to-end check against its expected topology.
- Google service-agent key grants are not generated. Encryption support is limited to the documented resource targets; nested-block encryption and several Azure targets are still open.
- AWS load-balancer fields are evolving: IP target availability zones and multiple listeners for IP targets are not fully represented. Verify the current limits in the [OpenTofu spec](https://github.com/git-maniam/Alpana/blob/main/docs/OPENTOFU.md).
- Keyboard navigation, VoiceOver, Apply/Discard/Paste dialogs, folder export, and some new load-balancer fields still need manual verification.

Next: [[Planning-Diagrams]]

[[Home]]
