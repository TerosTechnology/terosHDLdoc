# Running an External Tool

## Project Configuration

Follow the instructions in the [project configuration section](../04-project_configuration/index.mdx).

## Tool Selection

1. Select the external tool in **Configuration > Tools > General**.
2. Configure its installation and options under **Tools > [Your Tool]**.
3. Add sources, select a top level and run a task from **Tasks**. See the
   [external tools overview](./index.mdx) and the tool-specific guide.

## Execution Mode

It allows to select how the external tool will be executed:

`Settings >> Tools >> Execution Mode`

- GUI: request the graphical interface when supported by the selected tool.
- Command Line: run the tool in text mode.


## Waveform Viewer

:::note

Make sure that `GTKWave` is correctly configured.

:::

Select a waveform viewer in **Settings > Tools > General > Waveform viewer**.
Availability depends on the selected integration and the waveform format.

- GTKWave: open the waveform with the configured GTKWave installation.
- VaporView: use the VaporView extension when installed and active.
- Tool GUI: the generic waveform-opening command currently reports that no
  handler is implemented for this option.