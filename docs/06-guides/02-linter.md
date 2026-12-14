---
description: The linter provides real-time feedback to detect and highlight errors in your HDL code.
id: linter
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Linting (errors checking)

TerosHDL checks your code for potential errors, bugs, and stylistic issues, helping you to write code that is more readable, maintainable, and error-free. 

Overall, using TerosHDL linting in VSCode can help you write better code by catching errors and enforcing style guidelines, saving you time and reducing the risk of bugs and maintenance issues down the line.

## Supported linters

| Language | Tool | Notes |
|---|---|---|
| VHDL | VHDL-LS | Bundled language server; its diagnostics depend on the VHDL language feature configuration. |
| VHDL | GHDL | External compiler and simulator. |
| VHDL | NVC | External VHDL compiler and simulator. |
| VHDL | ModelSim | Uses the ModelSim VHDL tools. |
| VHDL | Vivado | Uses `xvhdl`. |
| Verilog/SystemVerilog | Icarus | Uses `iverilog`. |
| Verilog/SystemVerilog | ModelSim | Uses the ModelSim Verilog tools. |
| Verilog/SystemVerilog | Verilator | External linting and simulation tool. |
| Verilog/SystemVerilog | Vivado | Uses `xvlog`. |


:::danger

Currently TerosHDL linter has a limitation in that it only analyzes the current file you are working on and does not take into account other files in your project. This means that if there is a dependency or module that is used in other files, the linter cannot analyze them to find issues or errors.

Only VHDL-LS for VHDL supports multiple files.

:::

## Configuration

Install the external linter you want to use and configure its binary directory
in `TerosHDL configuration >> Tools >> Tool name >> Installation path`.

Under the configuration menu, you'll find <i>Linter Settings</i>.

TerosHDL allows you to pass arguments for each linter tool. E.g: `--std=08 --ieee=synopsys`

## Example: a syntax error

In a VHDL file, omitting the semicolon after a signal declaration is a syntax
error:

```vhdl
signal ready : std_logic
```

With a VHDL linter enabled, inspect the diagnostic in the editor or
**Problems**, then add the missing semicolon. Exact messages depend on the
selected linter.

## Checking errors
Once configuration was performed correctly, TerosHDL will route all errors from your chosen linter to VSCode built in error system.

Errors detected will be shown with red squigglies.

Hovering over the error will show the linters reported issue:

<p align="center">
<i>Image 1: Example Error in Code</i>

![Example Error](/img/linter/linter-error-example.png) 
</p>

You can also see all of the errors in all of the currently open files under the <i>Problems</i> tab:
<p align="center">
<i>Image 2: Example Error in Problems</i>

![Example Error](/img/linter/linter-problems.png) 
</p>