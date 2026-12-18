[[Home]] › [[Diagram-Types]] › Thinking and Strategy Diagrams

# Thinking and Strategy Diagrams

These diagrams help you organise ideas and plan strategy. All five are interactive on the canvas.

## Mindmap (`mindmap`)

Shows a central idea with branches of related ideas.

**Editing:** Interactive (Mermaid + Python). Drop nodes from the palette (onto a node to make a child), drag a node onto another to re-parent or reorder, or use the **Branch** palette connector to attach existing nodes or quick-add a new child anywhere on empty canvas.

```mermaid
mindmap
    root((Idea))
        First step
```

## Ishikawa (`ishikawa-beta`)

Shows causes and effects, also called a fishbone diagram.

**Editing:** Interactive. Beta syntax. Use the **Branch** connector or drag-and-drop to attach causes and sub-causes under category ribs.

## Wardley Map (`wardley-beta`)

Shows components by visibility and evolution.

**Editing:** Interactive. Beta syntax. Drag components, anchors, notes or forces to write `[visibility, evolution]` coordinates directly into code. Renaming updates every link.

## Cynefin (`cynefin-beta`)

Sorts situations into domains (`clear`, `complicated`, `complex`, `chaotic`, `confusion`).

**Editing:** Interactive. Beta syntax. Drop or drag items between the five fixed regions and add transitions.

## TreeView (`treeview-beta`)

Shows nested folder and file hierarchies.

**Editing:** Interactive (Mermaid + Python). Beta syntax. Drag items, use the **Branch** connector to nest under folders or add new children, and set highlights/descriptions in the Inspector.

> **Tip:** Every canvas edit updates only the affected lines in the Code tab.

Next: [[Switching-Diagram-Type]]

[[Home]]
