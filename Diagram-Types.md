[[Home]] › Diagram Types

# Diagram Types

Alpana supports **all 33 Mermaid diagram types** with interactive canvas editing, **Free Hand Canvas** (`.alpdiag`) for mixed multi-diagram canvases, **Python** generation/import across **22** node-and-edge types, and **OpenTofu v1.13** code generation/import for AWS, Azure, and Google Cloud Architecture presets.

Pick a type or template in the **New Diagram** gallery (`⌘N`). Format badges on each card show **Mermaid** and **Python** availability.

## Categories

- [[Free-Hand-Canvas]]: mix live Mermaid blocks, free shapes, cloud icons and curved links on one canvas (`.alpdiag`)
- [[Flow and Process Diagrams|Flow-and-Process-Diagrams]]
- [[Software Design Diagrams|Software-Design-Diagrams]]
- [[Architecture Diagrams|Architecture-Diagrams]] & [[OpenTofu-Infrastructure]]
- [[Planning Diagrams|Planning-Diagrams]]
- [[Data and Chart Diagrams|Data-and-Chart-Diagrams]]
- [[Thinking and Strategy Diagrams|Thinking-and-Strategy-Diagrams]]

## All 33 Mermaid types

| Name | Mermaid keyword | Category | Canvas Editing | Beta |
|---|---|---|---|---|
| Flowchart | `flowchart` | Flow & Process | Interactive (Mermaid + Python) | No |
| Grid Layout | `flowchart` (`grid` cells) | Flow & Process | Interactive (Mermaid + Python) | No |
| Swimlanes | `swimlane-beta` | Flow & Process | Interactive (Mermaid + Python) | Yes |
| User Journey | `journey` | Flow & Process | Interactive | No |
| Block | `block` | Flow & Process | Interactive (Mermaid + Python) | No |
| Event Modeling | `eventmodeling` | Flow & Process | Interactive | No |
| Agentflow | `agentflow-beta` | Flow & Process | Interactive (Mermaid + Python) | No |
| Sequence | `sequenceDiagram` | Software Design | Interactive | No |
| ZenUML | `zenuml` | Software Design | Interactive | No |
| Class | `classDiagram` | Software Design | Interactive (Mermaid + Python) | No |
| State | `stateDiagram-v2` | Software Design | Interactive (Mermaid + Python) | No |
| Entity Relationship | `erDiagram` | Software Design | Interactive (Mermaid + Python) | No |
| Requirement | `requirementDiagram` | Software Design | Interactive (Mermaid + Python) | No |
| Use Case | `usecase-beta` | Software Design | Interactive (Mermaid + Python) | Yes |
| C4 | `C4Context` and related | Architecture | Interactive (Mermaid + Python) | No |
| Architecture | `architecture-beta` | Architecture | Interactive (Mermaid + Python + OpenTofu on AWS/Azure/GCP) | Yes |
| Gantt | `gantt` | Planning | Interactive | No |
| Timeline | `timeline` | Planning | Interactive | No |
| Kanban | `kanban` | Planning | Interactive | No |
| GitGraph | `gitGraph` | Planning | Interactive | No |
| Pie | `pie` | Data & Charts | Interactive | No |
| XY Chart | `xychart-beta` | Data & Charts | Interactive | No |
| Quadrant Chart | `quadrantChart` | Data & Charts | Interactive | No |
| Sankey | `sankey-beta` | Data & Charts | Interactive | No |
| Radar | `radar-beta` | Data & Charts | Interactive | Yes |
| Treemap | `treemap-beta` | Data & Charts | Interactive | Yes |
| Venn | `venn-beta` | Data & Charts | Interactive | Yes |
| Packet | `packet` | Data & Charts | Interactive | No |
| Mindmap | `mindmap` | Thinking & Strategy | Interactive (Mermaid + Python) | No |
| Ishikawa | `ishikawa-beta` | Thinking & Strategy | Interactive | Yes |
| Wardley Map | `wardley-beta` | Thinking & Strategy | Interactive | Yes |
| Cynefin | `cynefin-beta` | Thinking & Strategy | Interactive | Yes |
| TreeView | `treeview-beta` | Thinking & Strategy | Interactive (Mermaid + Python) | Yes |

## Switching diagram type or mixing shapes

You can switch a diagram's type — or drop non-Mermaid shapes on supported diagrams in Python-only fallback mode — using **Other Shapes** in the palette. See [[Switching-Diagram-Type]] and [[Shapes-and-the-Palette]].

Next: [[Free-Hand-Canvas]]

[[Home]]
