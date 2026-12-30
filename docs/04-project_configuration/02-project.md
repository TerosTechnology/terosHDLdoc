---
description: TerosHDL projects
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Creating and Importing Projects

TerosHDL allows multiple ways to create a project: empty project, load from Quartus®, from a previously saved project, 
and more.

:::tip Which one should I choose?

- Choose **Create an empty Generic project** if you have your own VHDL, Verilog
  or SystemVerilog files.
- Choose **Load an example project** if you only want to try TerosHDL.

The [quick start](../03-getting_started/00-quick_start.md) creates a Generic
project step by step.

:::

Here is a summary table with all the options:

<center>
<img src={useBaseUrl('/img/projectConfiguration/project_types.png')} width="650" alt="Project types" />
</center>


| Action                                    | Description of the Action                                 |
|-------------------------------------------|-----------------------------------------------------------|
| Create an empty Generic project (recommended) | Create a new project and add your own files to it.    |
| Load an example project                   | Copy an example to a folder and open it.                  |
| Create an empty Intel® Quartus® Prime project | Create a new project specifically for Intel® Quartus® Prime environment. |
| Load an existing Intel® Quartus® Prime project | Open an existing project that was created in the Intel® Quartus® Prime environment. |
| Load project from JSON EDAM               | Import project settings and configurations from a JSON EDAM file. |
| Load project from YAML EDAM               | Import project settings and configurations from a YAML EDAM file. |
| Load project from VUnit run.py            | Import a project that is set up using a VUnit run.py script. |
| Create an empty TL-Verilog project        | Start a new project with a setup for TL-Verilog development. |

The project name can have letters, numbers, spaces, `-` and `_`. Use a name that
describes the design, for example `fsm_example`. Two projects can't have the
same name.

:::note Quartus projects

Drag and drop is not supported for Quartus projects. TerosHDL displays a
warning and leaves the project unchanged. See the
[drag and drop guide](./07-drag-and-drop.md#quartus-projects).

:::

# Managing a Project

When you create or load a project, TerosHDL selects it as the current project. The selected
project is highlighted in green. Click another project to change the selection.

<center>
<img src={useBaseUrl('/img/projectConfiguration/select.png')} width="450" />
</center>

Now you will be able to change project settings, rename it, or delete it.

The **Save project** command in the **Files** view exports an EDAM YAML
project. The export does not include `teroshdl_state`, which stores TerosHDL
state such as the visual file order and source provenance. Do not rely on the
export to transfer that state to another workspace.

<center>
<img src={useBaseUrl('/img/projectConfiguration/manage.png')} width="450" />
</center>
