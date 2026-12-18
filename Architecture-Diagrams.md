[[Home]] › [[Diagram-Types]] › Architecture Diagrams

# Architecture Diagrams

Use these diagrams to show software systems, cloud architectures, and infrastructure topologies.

## Architecture (`architecture-beta`) & Cloud Vendor Presets

Shows system components, cloud groups (VPCs, VNets, Subnets, Resource Groups) and services using bundled icons across **three cloud presets**:

- **Amazon Web Services (AWS)**
- **Microsoft Azure**
- **Google Cloud (GCP)**

For **AWS**, **Azure**, and **Google Cloud** diagrams, Alpana also generates, reads, validates, and exports **OpenTofu v1.13** HCL code from your canvas and Inspector fields. See [[OpenTofu-Infrastructure]].

### Add cloud icons quickly

1. Open an Architecture diagram and drag tiles from the **AWS / Azure / GCP** sections in the left **Shapes** palette (or search by service name such as `ec2`, `rds`, `aks`, `cloud-run`).
2. Or switch to the **Code** tab (`⌘2`), start typing an icon code inside `service id(...)`, and pick from the completion popup (`↑` / `↓`, then `Enter` or `Tab`).

### Vendor reference cards

The **New Diagram** gallery (`⌘N`) includes ready-made vendor starters and three-tier reference architectures under **Architecture**.

## C4 (`C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment`)

Shows systems, people, containers, components, and boundaries using the C4 model. Drop elements onto boundaries to nest them, connect elements to add relationships, and edit label, technology, description, and alias in the Inspector.

Next: [[OpenTofu-Infrastructure]]

[[Home]]
