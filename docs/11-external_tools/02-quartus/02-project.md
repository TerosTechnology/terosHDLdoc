---
description: Quartus Project
---

# Project creation

To fully leverage the potential of Intel® Quartus® integration with TerosHDL, you need to create a Quartus®-type project. This can be achieved by either creating a new project or adding an existing one.

TerosHDL works with the Quartus project files. Check the project in Quartus
after making changes, especially when editing it in both applications.

## New Intel Quartus project

When you create a new project from scratch in TerosHDL, it will prompt you for the directory where the project will be saved, the name of the new project, the device family, and the device. The last two are based on the devices installed on your PC.

In **Projects**, select **Add > Create an empty Intel Quartus Prime
project** and follow those prompts.

<p align="center">

![Quartus](/img/tool_manager/tools/quartus/new_project.png)
</p>

## Loading an Intel Quartus project

In **Projects**, select **Add > Load an existing Intel Quartus Prime
project**, then select its `.qsf` file. Select the loaded project in
**Projects** before working with its files and tasks.

Drag and drop is not supported for Quartus projects; see
[Creating and Importing Projects](../../04-project_configuration/02-project.md).