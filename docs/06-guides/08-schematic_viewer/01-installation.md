---
description: setup of schematic viewer
---

# Getting started

TerosHDL supports a basic visualization of the current file you have open. TerosHDL uses [yosys](https://github.com/YosysHQ/yosys), which is an open source hdl synth tool.

The following section describes how to get your environment ready for using the schematic viewer.

## Choose a backend

Select a backend in **TerosHDL Configuration > Schematic Viewer > General**.
The available choices have different installation requirements:

| Backend | Languages | Installation |
|---|---|---|
| Standalone | — | Not supported by the schematic viewer in this version. |
| YoWASP | Verilog/SystemVerilog | Install `yowasp-yosys` and make its executable available on `PATH`. |
| Yosys | Verilog/SystemVerilog | Install Yosys and configure its binary directory or `PATH`. |
| GHDL + Yosys | VHDL or Verilog/SystemVerilog | Install Yosys with GHDL support and configure its binary directory or `PATH`. |

With GHDL + Yosys, the VHDL and Verilog paths are handled separately;
mixed-language designs may need a different workflow.

# Installation

## Linux/Mac/Windows

TerosHDL suggests `OSS CAD Suite`, which is a prebuilt collection of tools which also includes Yosys + VHDL support.
You can download `OSS CAD Suite` by following this [link](https://github.com/YosysHQ/oss-cad-suite-build?tab=readme-ov-file#installation)

:::note
TerosHDL expects the tools to be available in the PATH variable, ensure you add the "bin" folder of the `OSS CAD Suite` to your operating system PATH variable. In other case you need to configure your Yosys installation path in: `TerosHDL Configuration >> Tools >> Yosys >> Installation Path`
:::

## Standalone

Although Standalone appears in the backend selector, the schematic viewer
reports that it is not supported in this version. Use another backend instead.

## Verilog
If you plan to only use verilog in your designs, you can use yowasp-yosys, which is a distribution of yosys running as an executable.

You only need to run the following command:

```
pip install yowasp-yosys
```

To use yowasp-yosys, select **YOWASP** in the configuration menu: `TerosHDL Configuration >> Schematic Viewer >> General >> Backend`


:::note
If you are using Windows add `yowasp-yosys` to the System Path. For example: `C:\Users\xxx\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.7_qbz5n2kfra8p0\LocalCache\local-packages\Python37\Scripts`
:::

As alternative you can install Yosys using `OSS CAD Suite`: https://github.com/YosysHQ/oss-cad-suite-build?tab=readme-ov-file#installation

## VHDL
Yosys was natively designed to work with verilog and thus an additional plugin is required to support VHDL.

To use yosys+ghdl, select **GHDL + Yosys** in the configuration menu.

You can install Yosys+GHDL using `OSS CAD Suite`: https://github.com/YosysHQ/oss-cad-suite-build?tab=readme-ov-file#installation

## Verify the installation

1. For an external backend, open a terminal in the environment used to launch
   the editor and run `yosys --version` or `yowasp-yosys --version`, depending
   on the backend. If the command is not found, check the installation and
   `PATH`, or the configured Yosys installation directory.
2. For **GHDL + Yosys**, ensure the Yosys installation includes the GHDL
   integration. Consult the installation instructions for your distribution.
3. Open a supported HDL file and follow the [usage guide](./02-usage.md) to
   generate a schematic. If generation fails, inspect the TerosHDL output and
   check the selected backend and source files.

You can also run [Verify Setup](../../02-installation_checklist/03-validation.md).