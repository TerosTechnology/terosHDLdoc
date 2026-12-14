---
description: Verify Setup
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Verify Setup

Once you have installed all the [requirements](./01-prerequisites.md) and configured TerosHDL, you can validate your setup.

1. Open the Command Palette:

    - Press <kbd>Ctrl + Shift + P</kbd> on Windows and Linux, or <kbd>Cmd + Shift + P</kbd> on macOS. 
    This shortcut opens the Command Palette, which is a search bar for all commands available in VSCode.

2. Execute the verifySetup Command:

    - Type verifySetup into the Command Palette's search bar. As you type, commands matching the entered text 
    will appear in a dropdown menu.Select the verifySetup command from the list 
    by clicking on it or navigating with your keyboard arrows and pressing <kbd>Enter</kbd>.


:::tip

You can also click the `Verify Setup` button in the `Configuration` view of the TerosHDL sidebar.

:::

<center>
<img src={useBaseUrl('/img/installationChecklist/verifySetup.png')} />;
</center>

## Read the results

The report opens in the **TerosHDL: Global** output channel. It checks the
general configuration, linters, the selected external tool, formatters and
the schematic backend. Each section includes details about the checks it ran.
Read the individual results as well as the section summary:

| Result | Meaning | What to do |
|---|---|---|
| `Correctly configured` / `installation path is correctly configured` | The section or individual check succeeded. | No action is needed for that check. |
| `Some checks failed` | At least one check in the section failed. | Read the messages underneath to identify the component and follow the relevant steps below. |
| A tool was found, but its installation path is not correctly configured | The executable was found, but the configured path needs attention. | Set the installation path to the folder containing the executable, rather than the executable itself. |
| A binary or Python package was not found | The checker could not find the component. | Install it if needed for your workflow and check its path or Python environment. |
| A check was skipped | The feature is disabled, or a prerequisite such as Python could not be found. | If you need the feature, enable it or fix its prerequisite, then run the check again. |

An optional dependency such as `cocotb` can be reported as missing without
being needed for your workflow. A successful configuration check does not
guarantee that every project or task will run successfully.

<center>
<img src={useBaseUrl('/img/installationChecklist/verifysetup_and_fail.png')} />
</center>
Example Verify Setup report showing successful and failed checks.

## Resolve failed checks

- **Make or another executable:** install the tool if necessary. Check its
  installation directory in TerosHDL configuration or make it available on
  the system `PATH`. For Make, see [Prerequisites](./01-prerequisites.md#4-make);
  for other tools, see the [external tools guide](../11-external_tools/index.mdx).
- **Python:** install Python and check the Python installation path in
  TerosHDL configuration. If Python cannot be found, its package checks are
  skipped.
- **Python packages:** install the missing package in the Python environment
  configured in TerosHDL, not just another environment. The report checks
  `vunit`, `edalize` and optional `cocotb`; the install name for `vunit` is
  `vunit-hdl`. See [Python package dependencies](./01-prerequisites.md#3-python3-package-dependencies).
- **Linter or formatter:** check the selected backend and its installation
  path. See the [linter](../06-guides/02-linter.md) and
  [formatter](../06-guides/06-formatter.md) guides.
- **External tool or waveform viewer:** check the selected tool, its
  installation path and, if selected, the GTKWave path. Some tools require
  additional components; read the detailed report and the
  [tool-specific guide](../11-external_tools/index.mdx).
- **Schematic backend:** check the selected backend and its installation.
  See the [schematic viewer installation guide](../06-guides/08-schematic_viewer/01-installation.md).

After correcting the configuration, run **Verify Setup** again and review the
new report.