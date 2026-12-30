---
description: TerosHDL Walkthrough
id: TerosHDL Walkthrough
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Walkthrough

This walkthrough introduces the TerosHDL interface while taking you from
opening an example project to running a simulation and inspecting its output.
It uses the GHDL VHDL example; for a more detailed simulation tutorial, see
[VHDL simulation with open source tools](../13-tutorials/01-vhdl.md).

If you don't have any tool installed yet, start with the
[quick start](./00-quick_start.md).

Before starting, [install TerosHDL](../02-installation_checklist/02-extension.md)
and the [prerequisites](../02-installation_checklist/01-prerequisites.md).
Install GHDL and configure it as the external tool as described in the
[GHDL guide](../11-external_tools/04-ghdl.md). You can use
[Verify Setup](../02-installation_checklist/03-validation.md) to check your
configuration.

1. [TerosHDL Sidebar](#1-teroshdl-sidebar)
2. [Editor Commands](#2-editor-view)
3. [Log console](#3-log-console)
4. [Outline](#4-outline)


<img src={useBaseUrl('/img/gettingStarted/walkthrough.png')} />

## 1. TerosHDL Sidebar

Select the TerosHDL icon in the activity bar to open the sidebar. Its views
include:

- [Projects](../04-project_configuration/02-project.md): create, import and select projects.
- [Files](../04-project_configuration/03-sources.md): add, import and remove files and libraries.
- [Hierarchy](../04-project_configuration/04-hierarchy.md): explore the design hierarchy.
- **Testbenches**: work with testbenches.
- [Watchers](../04-project_configuration/05-watcher.md): track files that define project sources.
- **Tasks**: run project tasks and access their results.
- **IP Catalog**: browse the IP catalog for Quartus projects.
- **Testbenches - Output**: inspect test and compilation results.
- **Configuration**: open settings, documentation and Verify Setup.

<center>
<img src={useBaseUrl('/img/gettingStarted/sidebar.png')} width="400" />
</center>

### Open the example project

1. In **Projects**, select the add project button.
2. Choose **Load an example project**, then **GHDL**.
3. Select a destination folder for the example files.
4. The loaded project is selected in **Projects**. Expand **Files** to see
   its sources, including `half_adder.vhd` and `half_adder_tb.vhd`.
5. In **Files**, select `half_adder_tb.vhd` as the top level. The
   [sources guide](../04-project_configuration/03-sources.md) explains how
   to add your own files and choose a top level.
6. Open **Hierarchy** to explore the selected design. See the
   [hierarchy guide](../04-project_configuration/04-hierarchy.md) for more.

<center>
<img src={useBaseUrl('/img/gettingStarted/example_project.png')} />
</center>

## 2. Editor View

Open one of the example files from **Files**. When you open an HDL file
(VHDL/Verilog/SV), the icons for TerosHDL commands appear in the top right
corner of the editor:

1. [Code Formatting](../06-guides/06-formatter.md)
2. [Auto Documentation](../06-guides/05-documenter/01-getting_started.md)
3. [Schematic Viewer](../06-guides/08-schematic_viewer/01-installation.md)
4. [State Machine Viewer](../06-guides/07-state_machine_viewer/01-usage.md)
5. [Template Generator: testbenches, entity...](../06-guides/04-templates.md)

<center>
<img src={useBaseUrl('/img/gettingStarted/editor.png')} />
</center>

You can edit the file and inspect any reported diagnostics in the **Problems**
panel. The [linter guide](../06-guides/02-linter.md) explains how to configure
error checking. For navigation and other editing features, see the
[editor guides](../06-guides/01-editor/03-go_to_definition.md).

### Run the example

With GHDL configured and `half_adder_tb.vhd` selected as the top level, open
**Tasks** in the TerosHDL sidebar and run **GHDL Run All**. This task analyzes,
elaborates and simulates the example. For details and individual tasks, see
the [GHDL guide](../11-external_tools/04-ghdl.md#tasks).

<center>
<img src={useBaseUrl('/img/gettingStarted/GHDL_runALL.png')} width="200"/>
</center>

## 3. Log Console

In TerosHDL, you can access the log console by using the Output panel. To open the Output panel, 
go to the View menu, select Output, or use the shortcut <kbd>Ctrl + Shift + U</kbd> on 
Windows and Linux, or <kbd>Cmd + Shift + U</kbd> on macOS. Once the Output panel is open, you 
can select different types of log outputs from the dropdown menu at the right-hand side 
of the panel:

- `TerosHDL: Debug`
- `TerosHDL: Global`
- `TerosHDL: Tool Manager`

Select **TerosHDL: Tool Manager** to follow the simulation output and check
whether the task completed or reported errors. If it fails, check the message,
the selected top level and the GHDL installation path. The
[external tools guide](../11-external_tools/index.mdx) describes how to
inspect generated results.

<center>
<img src={useBaseUrl('/img/gettingStarted/output_GHDL.png')} width="450"/>
</center>

## 4. Outline

The Outline view in TerosHDL is a powerful tool that provides a hierarchical overview of the symbols in your code file. 
It displays a structured tree view of all the ports, entities, and other significant elements present in the file. 
This feature helps developers quickly navigate through complex files and understand the structure of their code at a glance.

You can access the Outline view from the Explorer pane or activate it using the command palette. The symbols in the 
Outline are organized in the order they appear in the code, and you can click on any symbol to jump directly to its 
location in the file.

With an example file open, expand **Outline** in the Explorer and select a
symbol to navigate to its definition. See the
[Outline guide](../06-guides/01-editor/08-outline.md) for more information.

<center>
<img src={useBaseUrl('/img/gettingStarted/outline.png')} width="450"/>
</center>

You can now follow the [VHDL simulation tutorial](../13-tutorials/01-vhdl.md)
in more detail or create a project with your own sources using the
[project configuration guides](../04-project_configuration/index.mdx).
