---
description: VHDL with open source tools
id: tutorial_vhdl
---

# VHDL simulation with open source tools

This tutorial uses TerosHDL and [GHDL](https://ghdl.github.io/ghdl/) to
analyze and simulate a VHDL testbench.

## Requirements

Install [TerosHDL and its prerequisites](../02-installation_checklist/01-prerequisites.md).
Install GHDL using the [official installation instructions](https://ghdl.github.io/ghdl/getting/).
Check that it is available in a terminal:

```shell
ghdl --version
```

For waveforms, install a compatible viewer such as GTKWave or the VaporView
extension.

## Configure TerosHDL

Select **GHDL** in **Configuration > Tools > General**. If GHDL is not on
`PATH`, set its installation directory in **Tools > GHDL**. Select a waveform
viewer in the general tool settings. Project settings can override global
settings; [Verify Setup](../02-installation_checklist/03-validation.md)
helps check the effective configuration.

<p align="center">

![Tool selection](/img/tutorial/ghdl/config_manager.png)
</p>

<p align="center">

![GHDL configuration](/img/tutorial/ghdl/config_ghdl.png)
</p>

## Open an example project

1. In **Projects**, choose **Load an example project > GHDL** and select a
   destination folder.
2. Select the loaded project in **Projects**.
3. In **Files**, select `half_adder_tb.vhd` as the top-level source. See the
   [sources guide](../04-project_configuration/03-sources.md) for details.

<p align="center">

![Adding an example project](/img/tool_manager/project/add.png)
</p>

<p align="center">

![Selecting the testbench](/img/tutorial/ghdl/select.png)
</p>

## Run the simulation

1. Open **Tasks** and run **GHDL Run All**.
2. Check the task status and **Output > TerosHDL: Tool Manager** for
   analysis, elaboration and simulation messages.
3. If waveform generation is enabled, use **Open Waveform** to inspect the
   output in the configured viewer.

<p align="center">

![Simulation output](/img/tutorial/ghdl/output.png)
</p>

If GHDL cannot find the testbench, check the selected top level and its
library assignment: the current elaboration and simulation tasks use GHDL's
default `work` library. For your own sources,
also check the compilation order and VHDL standard. See the
[GHDL troubleshooting guide](../11-external_tools/04-ghdl.md#troubleshooting).
