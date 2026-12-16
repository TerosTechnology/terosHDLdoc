---
description: Watchers
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Watchers

Watchers monitor files that define a project's sources. When a watched file
changes, TerosHDL refreshes the sources contributed by the configured
watchers. This is useful when the source list is maintained outside the
**Files** view.

## Before you start

[Create or load a project](./02-project.md) and select it as current. Prepare
one of the supported watcher files:

- **CSV**: a list of sources and optional library names, using the
  [sources CSV format](./03-sources.md#adding-sources-to-a-project).
- **VUnit**: a VUnit `run.py` script. Configure Python and the dependencies
  needed by the script; see [Prerequisites](../02-installation_checklist/01-prerequisites.md).

## Add a watcher

1. Open **Watchers** in the TerosHDL sidebar and select the add button.
2. Choose **CSV** or **VUnit**.
3. Select the corresponding file. TerosHDL loads its sources into the
   current project.
4. Open **Files** to inspect the sources. Select a top level if you want to
   explore the [hierarchy](./04-hierarchy.md).

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/add_watcher.gif')}
    width="650"
    alt="Adding libraries to a project"
  />
</div>

## Update or remove a watcher

Edit and save the watched CSV or VUnit script when its source list changes.
TerosHDL refreshes the watcher contributions and updates the project sources.
Files added manually are tracked separately from watcher contributions.

To stop monitoring a file, use the delete action on that entry in **Watchers**.
Sources contributed only by that watcher can be removed from the project
when the list refreshes.

## Troubleshooting

If a watcher file is missing or cannot be loaded during a refresh, TerosHDL
logs a message and skips that watcher while continuing with the others.
Sources contributed only by the failed watcher can disappear from the project
until it can be loaded again. Check **Output > TerosHDL: Debug**, fix the
file or its configuration, and save it again to trigger another refresh.

For a CSV watcher, malformed lines can be skipped individually with a warning;
see the [CSV format](./03-sources.md#adding-sources-to-a-project).
