---
description: Generate testbenches and HDL declarations from an existing design.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Templates

TerosHDL generates templates from an open VHDL, Verilog or SystemVerilog
design. The result is copied to the clipboard so you can paste and adapt it
to your project.

## Available templates

The options shown depend on the language of the open file:

| Template | VHDL source | Verilog/SystemVerilog source | Result |
|---|---|---|---|
| Testbench | Yes | Yes | Testbench in the source language. |
| VUnit testbench | Yes | Yes | VUnit testbench in the source language. |
| cocotb | Yes | Yes | Python cocotb example. |
| Copy as signal | Yes | Yes | Signal declarations based on the design. |
| Copy as component | Yes | No | VHDL component declaration. |
| Copy as instance | Yes | Yes | Instantiation in the source language. VHDL also offers a VHDL 93 variant. |
| Cross-language component | No | Yes | VHDL component declaration for a Verilog design. |
| Cross-language instance | Yes | Yes | Instantiation in the other HDL language. |
| Cross-language testbench | Yes | Yes | Testbench in the other HDL language. |
| Cross-language VUnit testbench | Yes | Yes | VUnit testbench in the other HDL language. |

Generated testbenches are starting points: review and complete them before
running them. VUnit and cocotb testbenches require the corresponding tools
for execution.

## Generate a template

1. Open a VHDL, Verilog or SystemVerilog file and place the cursor in its
   editor.
2. Select **TerosHDL: Generate template** from the editor toolbar, or run the
   command from the Command Palette.
3. Choose a template from the list. TerosHDL copies the generated text to
   the clipboard and displays a confirmation.
4. Paste it into the destination file with `Ctrl+V` on Windows/Linux or
   `Cmd+V` on macOS, then review and adapt it.

<div align="center">
  <img
    src={useBaseUrl('/img/templates/step_0.png')}
    alt="Template generation button in the editor"
    width="600"
  />
</div>

<div align="center">
  <img
    src={useBaseUrl('/img/templates/step_1.png')}
    alt="Template selection menu"
    width="600"
  />
</div>

## Example: instantiate a VHDL entity

Open `half_adder.vhd` from the [GHDL walkthrough](../03-getting_started/02-walkthrough.md),
then select **TerosHDL: Generate template > Copy as instance**. Paste the
result into the architecture where you want to use the adder. Check the
entity library and connect the generated port mappings to signals in that
architecture. The generated syntax can vary with the configured
instantiation style.

<div align="center">
  <img
    src={useBaseUrl('/img/templates/template.gif')}
    width="800"
  />
</div>

## Configuration and troubleshooting

In **TerosHDL Configuration > Templates**, configure the header file,
indentation, clock generation style and instantiation style.

If generation fails, check that the HDL file is active in the editor and
contains a valid entity or module. Check **Output > TerosHDL: Global** for
the reported error.
