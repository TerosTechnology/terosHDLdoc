---
description: Name refactoring.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Name refactoring

Use **Rename Symbol** (`F2`) to rename a VHDL symbol and its references,
including references in other project files when supported by the language
server. TerosHDL's VHDL rename feature requires VHDL-LS to be running;
its fallback provider does not provide rename.

:::caution

This feature is only supported on VHDL

:::

## Example

1. Open a VHDL project and place the cursor on a declared signal or entity.
2. Press `F2`, enter the new name and press `Enter`.
3. Review the affected references, including those in other project files.

If rename is unavailable, check that VHDL language features are enabled in
**TerosHDL Configuration > General**, VHDL-LS is running, and the relevant
files belong to the selected project. See also
[Go to definition](./03-go_to_definition.md).

<p align="center">
<i>Image 1: Code refactor cross file </i>

![Renaming a VHDL symbol and its references](/img/editor/rename.gif)
</p>