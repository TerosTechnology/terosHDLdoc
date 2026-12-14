---
description: Configuration
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Configuration

TerosHDL provides global settings and settings for individual projects.
Project-specific settings can override the corresponding global settings.

## Global Configuration

Use **Global Settings** for preferences shared across TerosHDL projects.
For example, configure the Python and Make paths, select external tools, or
adjust linter and formatter settings. Open the global configuration from the
**Configuration** section of the TerosHDL sidebar.

After configuring the tools you need, use [Verify Setup](../02-installation_checklist/03-validation.md)
to check their configuration.

<p align="center">

![TerosHDL global settings](/img/getting_started/global_config.png)
</p>

## Project Configuration

Use **Project Settings** when one project needs settings that differ from the
global configuration, such as a different external tool or tool options. Open
the configuration for that project from the **Projects** view. Changes made
there apply to that project rather than changing the global settings.

An indicator appears next to a setting that differs from its global value.
This helps you identify project-specific overrides.

<p align="center">

![TerosHDL project settings](/img/getting_started/prj_config.png)
</p>