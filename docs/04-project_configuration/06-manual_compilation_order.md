---
description: Manual Compilation Order
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Manual Compilation Order

TerosHDL normally calculates compilation order from source dependencies.
You can also configure a CSV file with a preferred order for project sources.
The [CSV format](./03-sources.md#adding-sources-to-a-project) accepts a file
path alone or a library name followed by a file path.

## Example

This example uses the GHDL project from the
[VHDL simulation tutorial](../13-tutorials/01-vhdl.md):

1. Load and select the GHDL example project. Its sources include
   `half_adder.vhd` in the `mylib` library and `half_adder_tb.vhd` without a
   library name.
2. In the folder containing those files, create a file named
   `compilation_order.csv` with the following content:

   ```csv
   mylib, half_adder.vhd
   half_adder_tb.vhd
   ```

3. Open the project's configuration and set **Tools > General > Path to the
   file with the manual compilation order** to the path of the CSV file.
4. Run a GHDL task, such as **GHDL Run All**, and inspect the tool output.

Paths in the CSV are relative to the CSV file unless they are absolute. Each
entry must match both the source path and its library in the project. Files not
listed in the CSV remain in the project and are considered after the listed
files. TerosHDL then calculates dependencies, so the final compilation order
may differ from the CSV when dependencies require it.

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/compilation_csv.png')}
    width="650"
  />
</div>

## Visual order and compilation order

The order displayed in **Files** is visual only. Reordering files there does
not change the compilation order. Conversely, configuring a manual compilation
order does not reorder the **Files** view. See the
[drag and drop guide](./07-drag-and-drop.md) for visual ordering.
