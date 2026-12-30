---
description: openFPGALoader
---

# openFPGALoader

## Introduction

[openFPGALoader](https://trabucayre.github.io/openFPGALoader/) is an open source tool to
program FPGAs from many vendors. TerosHDL uses it to detect the FPGA connected to your
computer and to load a bitstream in it.

It does not depend on the tool that generated the bitstream, so you can use it after any
flow. For a complete example, from the Verilog code to the board, follow the
[Tang Nano 9K tutorial](../13-tutorials/02-tang-nano-9k.md).

## Installation

Install openFPGALoader in one of these ways:

- Download [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build#installation).
  It also includes Yosys, nextpnr and the packers.
- Follow the
  [openFPGALoader installation guide](https://trabucayre.github.io/openFPGALoader/guide/install.html).

Check that it works in a terminal:

```shell
openFPGALoader -V
```

The integration has been tested with openFPGALoader 0.13.1 and 1.2.0 on Linux.

### USB permissions on Linux

By default only `root` can write to the JTAG cable. The
[installation guide](https://trabucayre.github.io/openFPGALoader/guide/install.html#udev-rules)
explains how to install the udev rules of openFPGALoader. With those rules your user must
be in the `plugdev` group:

```shell
sudo usermod -aG plugdev $USER
```

Log out and log in again after changing the group.

As an alternative, you can give access to a single cable without changing groups. This rule
is for cables with the USB identifier `0403:6010`, as the one of the Tang Nano 9K:

```shell
echo 'SUBSYSTEM=="usb|tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/70-jtag-cable.rules
sudo udevadm control --reload
```

Then unplug the board and plug it in again.

:::note

The number in the file name matters: `uaccess` only works in rules that are processed before
`73-seat-late.rules`.

:::

## Configuration

If openFPGALoader is not in your `PATH`, set the folder that contains the executable in
**Tools > OpenFPGALoader > Installation path**, in the global or project settings.

![openFPGALoader settings](/img/openfpgaloader/settings.png)

## Load a bitstream from the panel

1. Select a project in the **Projects** view.
2. Open a Verilog, SystemVerilog or VHDL file and click the **OpenFPGALoader** icon in the
   editor toolbar.
3. Click **Detect Devices** to check the connection. This step is optional.
4. Choose your **Board** in the list.
5. Click **Browse...** and select the bitstream. The dialog opens in the build folder of the
   project.
6. Click **Program**.

![openFPGALoader panel](/img/openfpgaloader/panel.png)

| Option | Description |
| --- | --- |
| Detected device | FPGA found by **Detect Devices**. It is only a hint to choose the board. |
| Board | Board to program. It also selects the JTAG cable. |
| JTAG Frequency (Hz) | Leave it empty to use the default frequency of the board. |
| Verify write | Check the data after writing. It only applies to SPI flash. |
| Verbose output | Print more details in the output. |
| Bitstream File | File with extension `bit`, `bin`, `fs`, `jed`, `mcs`, `rbf`, `rpd` or `svf`. |

The messages of openFPGALoader are in **Output > TerosHDL: Tool Manager**. You can cancel the
operation in the progress notification.

:::info

TerosHDL runs openFPGALoader without the option to write the flash. On boards such as the
Tang Nano 9K the bitstream is loaded in the SRAM of the FPGA and is lost when the board is
powered off.

:::

## Load a bitstream from the command palette

There are two commands that ask for the options step by step:

- **TerosHDL: Detect OpenFPGALoader Devices**: detects the FPGA and remembers it for the
  selected project.
- **TerosHDL: Load OpenFPGALoader Bitstream**: asks for the board and the bitstream, and
  loads it.

## Troubleshooting

### You must first select a project

Select a project in the **Projects** view. The settings of openFPGALoader are read from it.

### The JTAG device or cable is not found

- Check that your computer sees the board. On Linux, run `lsusb` before and after connecting
  it: there must be a new line.
- If there is no new line, change the USB cable. Many USB-C cables only have the power wires:
  the board turns on, but there is no data connection.
- **Detect Devices** uses the default cable of openFPGALoader. If your board has another one,
  skip the detection and choose the board directly.

### Permission denied while opening the JTAG cable

The cable is connected, but your user can't write to it. See
[USB permissions on Linux](#usb-permissions-on-linux).

### openFPGALoader is not found

Set the installation path in the settings, or add the tool to the `PATH` and restart
VS Code.
