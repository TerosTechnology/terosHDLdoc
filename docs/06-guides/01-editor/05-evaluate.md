---
description: Evaluate binary, octal or hexadecimal number
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Evaluate

TerosHDL shows unsigned and, where applicable, signed interpretations of
binary, octal and hexadecimal literals when you hover over them.

## Example

In a VHDL file, hover over the literal `"1101"`. The popup shows the
unsigned value `13` and the signed interpretation `-3`. The same bit pattern
can have different meanings depending on how it is interpreted; this popup
does not change the type or value in your design.

If the popup does not appear, check that the file has the correct language
mode and that `editor.hover.enabled` is enabled.

<p align="center">
<i>Image 1: Evaluate in SV</i>

![Number conversion hover in SystemVerilog](/img/editor/evaluate_verilog.gif)
</p>

<p align="center">
<i>Image 2: Evaluate in VHDL </i>

![Number conversion hover in VHDL](/img/editor/evaluate_vhdl.gif)
</p>