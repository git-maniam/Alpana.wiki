[[Home]] › [[Diagram-Types]] › Thinking and Strategy Diagrams

# Thinking and Strategy Diagrams

These diagrams help you organise ideas and plan strategy. All five are interactive.

## Mindmap (`mindmap`)

Shows a central idea with branches of related ideas.

**Editing:** Interactive. Drop nodes from the palette (onto a node to make a child). Drag a node onto another to move it under that node, or up and down to reorder it. Choose a node's shape in the Inspector. Icons and class lines belong to their node and move with it.

```mermaid
mindmap
    root((Idea))
        First step
```

## Ishikawa (`ishikawa-beta`)

Shows causes and effects, also called a fishbone diagram.

**Editing:** Interactive. Beta syntax. The first line is the effect, categories are the ribs and the deeper lines are causes. Drop a Category or a Cause (onto a rib to attach it). Drag a cause onto another line to nest it, or a category onto another to reorder.

## Wardley Map (`wardley-beta`)

Shows components of a business by how visible they are and how mature they are.

**Editing:** Interactive. Beta syntax. Drag a component, anchor, note, force or annotation to move it: the drag writes its `[visibility, evolution]` numbers into the code. Pipeline members and evolve arrows move along the evolution axis. Renaming a component renames it in every link. Deleting one deletes its links.

## Cynefin (`cynefin-beta`)

Sorts situations into domains, such as simple, complicated, complex and chaotic.

**Editing:** Interactive. Beta syntax. The five regions are fixed. Drop items onto a domain, drag an item into another domain to move it, and add the missing domains and transitions from the palette.

## TreeView (`treeview-beta`)

Shows nested items, like folders in a tree.

**Editing:** Interactive. Beta syntax. Drop files and folders (onto a folder to nest them), drag a row onto a folder to move it in or onto a row to put it before that row, and add highlights and descriptions in the Inspector. Tree-drawing characters in your code are kept.

> **Tip:** Every edit on the canvas changes only the line or lines it affects in the Code tab.

For the other types, go back to [[Diagram Types|Diagram-Types]].

**Next:** [[Switching a Diagram's Type|Switching-Diagram-Type]]

[[Home]]
