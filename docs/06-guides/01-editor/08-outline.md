---
description: Navigate symbols in the active file.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Outline

The Outline view is a separate section in the bottom of the File Explorer. TerosHDL will show the symbol tree of the currently active editor.

## Example

1. Open a VHDL or Verilog/SystemVerilog file in the editor.
2. Expand **Outline** in the Explorer.
3. Expand a symbol and select an entry, such as a port or process, to jump to
   its location in the file. The available entries depend on the file.

The Outline view follows the active editor; switch files to inspect their
symbols. Use the view's filter to narrow the displayed entries.

<p align="center">
<i>Image 1: SV/Verilog outline </i>

![Outline of a Verilog source file](/img/editor/outline_verilog.png)
</p>

<p align="center">
<i>Image 2: VHDL outline </i>

![Outline of a VHDL source file](/img/editor/outline_vhdl.png)
</p>