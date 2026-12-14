---
description: Getting started
---

# Getting started

TerosHDL provides a comprehensive development experience with Intel® Quartus® Prime Pro.

<p align="center">

![Quartus](/img/tool_manager/tools/quartus/diagram.svg)
</p>

# Configuration

## Quartus installation path

TerosHDL looks for the Quartus binary directory in this order:

1. **TerosHDL Settings > Tools > Quartus > Installation Path**.

2. `QUARTUS_ROOTDIR`, then `QSYS_ROOTDIR`.
3. The system `PATH` when neither is configured.

Use the directory containing the Quartus executable for the configured
installation path. Run [Verify Setup](../../02-installation_checklist/03-validation.md)
and check the relevant output if Quartus cannot be found.

## Quartus configuration

### Project settings

<p align="center">

![Quartus](/img/tool_manager/tools/quartus/settings.png)
</p>

### Project device

<p align="center">

![Quartus](/img/tool_manager/tools/quartus/device.png)
</p>


