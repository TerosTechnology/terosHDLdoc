---
description: Drag and drop sources
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Drag and drop sources

Use the **Files** view in the TerosHDL sidebar to add, move, or reorder source
files in a project.

## Before you start

- [Create or load a project](./02-project.md) and select it as the current project.
- Open the **Files** view in the TerosHDL sidebar. It shows the libraries and
  source files of the selected project.

## Add files from outside the project

Drag files from the VS Code Explorer, or another file browser where supported,
onto a library or one of its source files:

- Dropping onto a library adds the files to that library.
- Dropping onto a source file adds the files to the same library as that source.
- Dropping into empty space adds the files to the root library.

Only files can be added this way. Directories and duplicate manual files are
skipped with a warning.

<div align="center">
  <img
    src={useBaseUrl('img/draganddrop/drag-and-drop-external.gif')}
    width="650"
  />
</div>

## Move and reorder project sources

Drag one or more sources within the **Files** view. To select several sources,
click the first one and then hold `Ctrl` (`Cmd` on macOS) while clicking the
others, or hold `Shift` to select a range. Then drag any of the selected sources:

- Drop onto another source to move the dragged sources immediately before it.
- Drop onto a library to move the sources to the end of that library.
- When dragging multiple sources, their existing visual order is preserved.

<div align="center">
  <img
    src={useBaseUrl('img/draganddrop/drag-and-drop-reorder.gif')}
    width="650"
  />
</div>

<div align="center">
  <img
    src={useBaseUrl('img/draganddrop/drag-and-drop-multiple.gif')}
    width="650"
  />
</div>

Internal sources must be dropped onto a library or another source. Dropping
them into empty space does not move them to the root library.

The order shown in the **Files** view is visual only. Compilation order is
calculated separately from source dependencies and any configured [manual
compilation order](./06-manual_compilation_order.md).

## Quartus projects

Drag and drop is not supported for Quartus projects. TerosHDL displays a
warning and leaves the project unchanged.
