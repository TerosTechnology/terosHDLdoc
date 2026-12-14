---
description: Format VHDL, Verilog and SystemVerilog code.
id: formatter
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Code Formatting

TerosHDL formats HDL code using the selected backend. The available options
and output depend on the language and formatter configuration.

## Available formatters

| Language | Formatter | Requirements |
|---|---|---|
| VHDL | Standalone | Included with TerosHDL. |
| VHDL | VSG | Install VSG and make its executable available on `PATH` or configure its installation directory. |
| Verilog/SystemVerilog | iStyle | Included with TerosHDL. |
| Verilog/SystemVerilog | s3sv | Configure Python 3; the formatter script is included. |
| Verilog/SystemVerilog | Verible | Install Verible and make its formatter executable available on `PATH` or configure its installation directory. |

## Configuration

In **TerosHDL Configuration > Formatter**, select the VHDL and
Verilog/SystemVerilog backends. Configure their options in the corresponding
formatter sections. Project settings can override the global settings.

### Verible

Install [Verible](https://github.com/chipsalliance/verible) and check that
`verible-verilog-format --help` works in a terminal. Alternatively, configure
the directory containing the binary in **Tools > Verible > Installation
path**.

### VSG

Install [VSG](https://vhdl-style-guide.readthedocs.io/en/latest/index.html)
in a Python environment, for example with `python -m pip install vsg`.
Make its `vsg` executable available on `PATH` or configure its binary
directory in **Tools > VSG**.

### s3sv

[Configure Python 3](../02-installation_checklist/01-prerequisites.md#2-python3)
and select **s3sv** as the Verilog/SystemVerilog formatter.

## Format code

1. Open a VHDL, Verilog or SystemVerilog file.
2. Open the Command Palette and run **Format Document**, or use the TerosHDL
   formatting button in the editor toolbar.
3. If prompted to choose a formatter, select TerosHDL. Review the changes
   before saving.

Default **Format Document** shortcuts are `Shift+Alt+F` on Windows,
`Ctrl+Shift+I` on Linux and `Shift+Option+F` on macOS. Bindings can be
changed in the editor's Keyboard Shortcuts settings.

<div align="center">
  <img
    src={useBaseUrl('/img/formatter.png')}
    alt="TerosHDL formatting button in the editor"
    width="600"
  />
</div>

## Example

With **iStyle** selected for Verilog/SystemVerilog, open a Verilog file
containing:

```verilog
module and_gate(input wire a, b, output wire y);
assign y=a&b;
endmodule
```

Run **Format Document**. With the default iStyle settings, the assignment is
indented:

```verilog
module and_gate(input wire a, b, output wire y);
  assign y=a&b;
endmodule
```

The exact output can differ with another formatter or configuration.

## Troubleshooting

If formatting fails, check the selected backend, its installation and
configuration, and the file's language mode. Check **Output > TerosHDL:
Global** for formatter errors and the command. You can also run
[Verify Setup](../02-installation_checklist/03-validation.md) to check the
configured formatter.
