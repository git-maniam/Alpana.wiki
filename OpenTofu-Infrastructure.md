[[Home]] › [[Diagram-Types]] › [[Architecture-Diagrams]] › OpenTofu Infrastructure

# OpenTofu Infrastructure (AWS, Azure & GCP)

Alpana generates and reads **OpenTofu v1.13** HCL code directly from the **Amazon Web Services**, **Microsoft Azure**, and **Google Cloud** vendor presets (`architecture-beta`). Drawing on the canvas, setting Inspector fields, and connecting services emits valid HCL — and editing or pasting `.tofu` / `.tf` code redraws the canvas cleanly.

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
- **Load-balancer target**, **Event trigger** (e.g. S3 → Lambda aggregated notification), **Encryption key** (AWS KMS), **Dependency** (`depends_on`), **Data flow** (diagram-only), and **Containment** (parent group references).
- **Strictly align with OpenTofu:** Turns on immediately, hiding unmappable icons in the palette, flagging non-mappable elements/untyped edges on canvas & in Problems (`N items not in OpenTofu`), and omitting them from generated HCL without deleting anything from your canvas.

## Secret protection (D10)

- Plain-text secret literals trigger a `tofu.secret_literal` warning in Problems (values are never echoed in logs or diagnostics).
- Click **"Use a secret variable"** to remove the literal, create an `ephemeral` + `sensitive` variable in `variables.tofu` without a default, and bind write-only fields (`password_wo`, `root_password_wo`, `secret_data_wo`) with explicit `_wo_version` rotation tracking (or a `sensitive` variable with state warning where write-only is unavailable).

## View, edit, paste & export OpenTofu (`⌘2`)

- **Five-section Code view:** Switch the Code tab toggle to **OpenTofu** to inspect or edit `versions.tofu`, `providers.tofu`, `variables.tofu`, `main.tofu`, and `outputs.tofu` alongside a **Resource Summary** pane.
- **Safe Paste & Redraw:** Pasting `.tofu` or `.tf` HCL runs Alpana's bounded safe-subset HCL parser (never executed), converts mappable resources to nodes/groups, displays `module` calls as groups, keeps unsupported/custom blocks (`locals`, `data`, `for_each`, comments) byte-exact as `"kept, not drawn"`, and confirms via the **Redraw** review dialog.
- **Folder Export & `tofu fmt`:** Choose **Export… → OpenTofu files (folder)** to write all five `.tofu` files with atomic staging, backup rollback, symlink refusal, `.tf` shadowing warnings, and optional formatting via `tofu fmt` if `tofu` is installed locally.

Next: [[Planning-Diagrams]]

[[Home]]
