---
description: Hierarchy
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Hierarchy

The **Hierarchy** view shows the design structure starting from the selected
top-level source. Expand its entries to explore their dependencies and select
an entry to open its source file.

## Before you start

1. Configure [Python and the required dependencies](../02-installation_checklist/01-prerequisites.md).
2. [Create or load a project](./02-project.md) and select it as current.
3. [Add the source files](./03-sources.md#adding-sources-to-a-project), including
   the files needed by the design.
4. [Select the top-level source](./03-sources.md#selecting-the-toplevel).

## Explore the hierarchy

Open **Hierarchy** in the TerosHDL sidebar. Expand the top-level entry to
inspect its dependencies, then expand further entries to explore the design.
Select an entry to open its file in the editor. Use **Refresh** in the view
if you need to update the displayed hierarchy.

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/tree_explore_hierachy.png')}
    width="400"
    alt="Tree Hierachy"
  />
</div>

## View the dependency diagram

Select **Dependencies viewer** in the **Hierarchy** toolbar to open a
graphical view of the project's dependencies. The viewer also provides an
option to export the diagram as an SVG image.

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/dependencies_viewer.png')}
    width="800"
    alt="Dependencies viewer"
  />
</div>

## Troubleshooting

If the view is empty or incomplete, check that the intended project and top
level are selected, that its dependencies have been added to the project, and
that the Python configuration is correct. Refresh the view after correcting
the configuration. Check **Output > TerosHDL: Global** for dependency graph
errors.
