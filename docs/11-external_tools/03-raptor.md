---
description: Raptor
---

# Raptor

:::caution

TerosHDL is compatible with Raptor 2023.04 (Ubuntu)

:::


## Configuration

1. [Configure Raptor as your tool.](01-run.md)
2. Configure your Raptor binary directory in the [TerosHDL configuration](01-run.md): `TerosHDL >> Configuration >> Tools >> Raptor Design Suite >> Installation path`. E.g: `/opt/RapidSilicon/Raptor/2023.04/bin`
3. Configure your GTKwave binary path: `TerosHDL >> Configuration >> Tools >> General >> GTKWave`. E.g: `/opt/RapidSilicon/Raptor/2023.04/bin/gtkwave/bin`

## Running an implementation

1. [Create an empty project.](../04-project_configuration/02-project.md)
2. [Select the project and add your sources.](../04-project_configuration/03-sources.md#adding-sources-to-a-project)

:::caution

Don't add the testbenches as source. You need to configure your testbench paths in the Raptor configuration menu.

:::

3. [Select the top level and run the implementation.](../04-project_configuration/03-sources.md#selecting-the-toplevel)
4. Navigate through the generated artifacts:
    - Summary: TCL project file.
    - Routing, Place... reports.
    - Simulation waveforms.
5. If, in the outputs view, you click in `Summary >> Build folder` TerosHDL will open your Raptor project folder.

## Running a simulation

1. In the Raptor configuration (`TerosHDL >> Configuration >> Tools >> Raptor Design Suite`) select *RTL simulation*, *Simulate Gate*...

<p align="center">

![Views](/img/tool_manager/tools/raptor/config.png)
</p>


2. Create and select a project.
3. Add your design sources and constraints files, and select the design top level.
4. Set the testbench path in **Tools > Raptor Design Suite > Simulation top
   level path**.
5. Add any additional testbench files in **Other simulation sources**, separated
   by commas.
6. Run Raptor and open the waveform from the output view. **Summary > Build
   folder** opens the generated project folder.

<p align="center">

![Views](/img/tool_manager/tools/raptor/output.png)
</p>


## Running a Raptor project sample

You can add a Raptor project sample from [the TerosHDL menu](../04-project_configuration/02-project.md):

- raptor_counter
- raptor_counter_vhdl
- AES_DECRYPT
- raptor_and2_gemini

:::info

After this you need to configure the Tool Manager and Raptor.

:::

