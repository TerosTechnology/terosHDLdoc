---
description: Go to definition
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Go to definition

Go to Definition navigates from a symbol to its declaration. For example, place
the cursor on a signal reference and use the command to find its declaration.
Depending on the language provider and project, the definition may be in the
same file or another file.

## Usage

Place the cursor on a symbol and use one of the editor commands:

- Press `F12` to go to its definition.
- Use **Go to Definition** from the editor context menu.
- Use **Open Definition to the Side** to keep both locations visible. Its
  default shortcut is `Ctrl+K`, then `F12` on Windows/Linux, or `Cmd+K`,
  then `F12` on macOS.

Keyboard and mouse bindings can be customized in the editor.

## Languages and configuration

TerosHDL provides definition navigation for VHDL and Verilog/SystemVerilog
files. VHDL uses VHDL-LS when available; Verilog/SystemVerilog uses Verible
when available. TerosHDL also has a fallback provider that searches symbols in
the current file. The definitions and cross-file navigation available depend on
the active provider, symbol and project configuration.

For VHDL, enable **Activate go to definition feature for VHDL** in
**TerosHDL Configuration > General** and restart the editor when prompted.
Ensure the file has the correct language mode and add relevant source files to
the selected project. If a definition is not found, check the project and
language server configuration.

## Examples

<p align="center">
<i>Image 1: Go to definition Verilog Example </i>

![Go to definition in Verilog](/img/editor/go_to_definition_verilog.gif)
</p>


<p align="center">
<i>Image 2: Go to definition VHDL Example </i>

![Go to definition in VHDL](/img/editor/go_to_definition_vhdl.gif)
</p>