[[Home]] › [[Diagram-Types]] › Software Design Diagrams

# Software Design Diagrams

These diagrams show how software is built: messages, classes, states, data and requirements. All seven are interactive.

## Sequence (`sequenceDiagram`)

Shows messages passed between people or systems, in time order.

**Editing:** Interactive. Elements snap to lifelines. Line breaks in labels are stored as `<br/>`.

```mermaid
sequenceDiagram
    Alice->>Bob: Hello
```

## ZenUML (`zenuml`)

A sequence-style diagram with its own syntax.

**Editing:** Interactive. Elements snap to slots. Labels are single-line, so a line break becomes a space.

## Class (`classDiagram`)

Shows classes and how they relate to each other.

**Editing:** Interactive. Drag from a round handle to connect two classes.

```mermaid
classDiagram
    Animal <|-- Dog
```

## State (`stateDiagram-v2`)

Shows the states a thing can be in, and the moves between them.

**Editing:** Interactive.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Done
```

## Entity Relationship (`erDiagram`)

Shows data tables and how they link to each other.

**Editing:** Interactive.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
```

## Requirement (`requirementDiagram`)

Shows requirements and the items that satisfy or test them.

**Editing:** Interactive.

## Use Case (`usecase-beta`)

Shows what people can do with a system.

**Editing:** Interactive. Beta syntax. Line breaks in labels are stored as `<br/>`.

**Next:** [[Architecture Diagrams|Architecture-Diagrams]]

[[Home]]
