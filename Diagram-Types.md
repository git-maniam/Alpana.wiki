[[Home]] › Diagram Types

# Diagram Types

Alpana supports **33 diagram types**. Every diagram is plain Mermaid text. Pick a type in the **New Diagram** gallery (⌘N), or start from one of its templates.

- **Interactive** types have a palette, canvas editing and the Inspector.
- **Code only** types open in the Code tab, with highlighting and the Problems panel. The canvas shows an empty placeholder with a kolam motif, and there is no palette.
- **Beta** types use Mermaid syntax that is still in beta. Their gallery cards show a β badge.

> **Tip:** Use the search box or the category filter in the gallery to find a type fast.

## Categories

- [[Flow and Process Diagrams|Flow-and-Process-Diagrams]]
- [[Software Design Diagrams|Software-Design-Diagrams]]
- [[Architecture Diagrams|Architecture-Diagrams]]
- [[Planning Diagrams|Planning-Diagrams]]
- [[Data and Chart Diagrams|Data-and-Chart-Diagrams]]
- [[Thinking and Strategy Diagrams|Thinking-and-Strategy-Diagrams]]

## All 33 types

| Name | Mermaid keyword | Category | Editing | Beta |
|---|---|---|---|---|
| Flowchart | `flowchart` | Flow & Process | Interactive | No |
| Grid Layout | flowchart (with grid cells) | Flow & Process | Interactive | No |
| Swimlanes | `swimlane-beta` | Flow & Process | Interactive | Yes |
| User Journey | `journey` | Flow & Process | Interactive | No |
| Block | `block` | Flow & Process | Interactive | No |
| Event Modeling | `eventmodeling` | Flow & Process | Interactive | No |
| Agentflow | `agentflow-beta` | Flow & Process | Interactive | No |
| Sequence | `sequenceDiagram` | Software Design | Interactive | No |
| ZenUML | `zenuml` | Software Design | Interactive | No |
| Class | `classDiagram` | Software Design | Interactive | No |
| State | `stateDiagram-v2` | Software Design | Interactive | No |
| Entity Relationship | `erDiagram` | Software Design | Interactive | No |
| Requirement | `requirementDiagram` | Software Design | Interactive | No |
| Use Case | `usecase-beta` | Software Design | Interactive | Yes |
| C4 | C4Context and related | Architecture | Code only | No |
| Architecture | `architecture-beta` | Architecture | Interactive | Yes |
| Gantt | `gantt` | Planning | Interactive | No |
| Timeline | `timeline` | Planning | Interactive | No |
| Kanban | `kanban` | Planning | Interactive | No |
| GitGraph | `gitGraph` | Planning | Interactive | No |
| Pie | `pie` | Data & Charts | Code only | No |
| XY Chart | `xychart-beta` | Data & Charts | Code only | No |
| Quadrant Chart | `quadrantChart` | Data & Charts | Interactive | No |
| Sankey | `sankey-beta` | Data & Charts | Code only | No |
| Radar | `radar-beta` | Data & Charts | Code only | Yes |
| Treemap | `treemap-beta` | Data & Charts | Code only | Yes |
| Venn | `venn-beta` | Data & Charts | Code only | Yes |
| Packet | `packet` | Data & Charts | Interactive | No |
| Mindmap | `mindmap` | Thinking & Strategy | Code only | No |
| Ishikawa | `ishikawa-beta` | Thinking & Strategy | Code only | Yes |
| Wardley Map | `wardley-beta` | Thinking & Strategy | Code only | Yes |
| Cynefin | `cynefin-beta` | Thinking & Strategy | Code only | Yes |
| TreeView | `treeview-beta` | Thinking & Strategy | Code only | Yes |

There are 21 interactive types and 12 code-only types. The Beta column follows the β badge in the gallery; Agentflow and XY Chart use a `-beta` keyword but carry no badge.

## Change a diagram to another type

You can switch the type of an open diagram from the palette. See [[Switching a Diagram's Type|Switching-Diagram-Type]].

**Next:** [[Flow and Process Diagrams|Flow-and-Process-Diagrams]]

[[Home]]
