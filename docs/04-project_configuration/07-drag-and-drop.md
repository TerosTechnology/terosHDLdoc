---
description: Drag and drop sources
---

# Drag and drop sources

Use the **Files** view in the TerosHDL sidebar to add, move, or reorder source
files in a project.

## Add files from outside the project

Drag files from the VS Code Explorer, or another file browser where supported,
onto a library or one of its source files:

- Dropping onto a library adds the files to that library.
- Dropping onto a source file adds the files to the same library as that source.
- Dropping into empty space adds the files to the root library.

Only files can be added this way. Directories and duplicate manual files are
skipped with a warning.

![Dragging an external file onto a library in the Files view](../../static/img/draganddrop/drag-and-drop-external.gif)

## Move and reorder project sources

Drag one or more sources within the **Files** view:

- Drop onto another source to move the dragged sources immediately before it.
- Drop onto a library to move the sources to the end of that library.
- When dragging multiple sources, their existing visual order is preserved.

![Reordering a source file within a library](../../static/img/draganddrop/drag-and-drop-reorder.gif)

![Moving multiple sources to another library](../../static/img/draganddrop/drag-and-drop-multiple.gif)

Internal sources must be dropped onto a library or another source. Dropping
them into empty space does not move them to the root library.

The order shown in the **Files** view is visual only. Compilation order is
calculated separately from source dependencies and any configured [manual
compilation order](./06-manual_compilation_order.md).

## Quartus projects

Drag and drop is not supported for Quartus projects. TerosHDL displays a
warning and leaves the project unchanged.
