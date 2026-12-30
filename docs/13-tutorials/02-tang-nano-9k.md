---
description: From Verilog to a Tang Nano 9K with open source tools
id: tutorial_tang_nano_9k
---

# Tang Nano 9K with open source tools

In this tutorial you will build a small Verilog design and load it in a
[Sipeed Tang Nano 9K](https://wiki.sipeed.com/hardware/en/tang/Tang-Nano-9K/Nano-9K.html)
without leaving TerosHDL. The design is a binary counter on the 6 LEDs of the board.

Everything is done with open source tools:

| Step | Tool | Result |
| --- | --- | --- |
| Synthesis | [Yosys](https://github.com/YosysHQ/yosys) | `synth_out.json` |
| Place and route | [nextpnr](https://github.com/YosysHQ/nextpnr) | `nextpnr_out.json` |
| Bitstream | [Project Apicula](https://github.com/YosysHQ/apicula) | `nextpnr_out.fs` |
| Load | [openFPGALoader](https://github.com/trabucayre/openFPGALoader) | Design running on the board |

![Tang Nano 9K](/img/tang_nano_9k/photo-board.jpg)

*The Tang Nano 9K, with its 6 LEDs and 2 user buttons.*

## What you need

- A Tang Nano 9K.
- A USB-C cable **with data wires**. Charge-only cables turn on the board, but the computer
  does not see it.
- [TerosHDL and its prerequisites](../02-installation_checklist/01-prerequisites.md).

The steps have been tested on Linux.

## Step 1: Install the tools

[OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build#installation) includes the four
tools. Download the file for your system from its
[releases page](https://github.com/YosysHQ/oss-cad-suite-build/releases/latest) and extract it.
In this tutorial it is in `/opt/oss-cad-suite`:

```shell
sudo tar -xzf oss-cad-suite-linux-x64-*.tgz -C /opt
```

Check the tools:

```shell
/opt/oss-cad-suite/bin/yosys -V
/opt/oss-cad-suite/bin/nextpnr-himbaechel --version
/opt/oss-cad-suite/bin/openFPGALoader -V
```

## Step 2: Connect the board

Connect the board to your computer.

![Board connected to the computer](/img/tang_nano_9k/photo-usb.jpg)

*The board connected with the USB-C cable.*

On Linux, check that it is detected:

```shell
lsusb | grep 0403:6010
```

You should see a line like this one:

```text
Bus 003 Device 007: ID 0403:6010 Future Technology Devices International, Ltd FT2232C/D/H Dual UART/FIFO IC
```

If there is nothing, try another cable. Then read the FPGA:

```shell
/opt/oss-cad-suite/bin/openFPGALoader -b tangnano9k --detect
```

```text
index 0:
	idcode 0x100481b
	manufacturer Gowin
	family GW1N
	model  GW1N(R)-9C
	irlength 8
```

If the result is `unable to open ftdi device: -4 (usb_open() failed)`, your user has no
permission to use the cable. Follow
[USB permissions on Linux](../11-external_tools/08-openfpgaloader.md#usb-permissions-on-linux).

## Step 3: Tell TerosHDL where the tools are

1. Open the command palette (`Ctrl+Shift+P`) and run
   **TerosHDL: Open Global Settings Menu**.
2. Under **Tools**, open **Yosys**, **nextpnr** and **OpenFPGALoader**, and write
   `/opt/oss-cad-suite/bin` as the installation path in the three of them.
3. Click **Apply and Close**.

![Installation path of nextpnr](/img/tang_nano_9k/installation-path.png)

You can skip this step if the tools are in your `PATH`.

## Step 4: Open the example project

1. In the TerosHDL view, click **Add Project** and choose **Load an example project**.

   ![Load an example project](/img/tang_nano_9k/add-project.png)

2. Choose **Tang Nano 9K**.

   ![Choose the Tang Nano 9K example](/img/tang_nano_9k/select-example.png)

3. Select an empty folder. The files of the example are copied there.

   ![Select the destination folder](/img/tang_nano_9k/select-folder.png)

4. Click the project in **Projects** to select it.

The project has two files. The green icon in `blinky.v` means that it is the top level.

![Files of the project](/img/tang_nano_9k/project.png)

### The design

`blinky.v` counts 4 times per second and shows the value on the LEDs. The LEDs turn on with
a 0, so the value is inverted. The button S1 resets the counter.

```verilog title="blinky.v"
module blinky (
    input  wire       clk,    // 27 MHz oscillator
    input  wire       rst_n,  // Button S1, 0 when it is pressed
    output wire [5:0] led
);

    // Clock cycles between two counts: 27 MHz / 4 = 0.25 s
    localparam integer TICK_CYCLES = 27_000_000 / 4;

    reg [22:0] tick_count = 0;
    reg [5:0]  value = 0;

    always @(posedge clk) begin
        if (!rst_n) begin
            tick_count <= 0;
            value      <= 0;
        end else if (tick_count == TICK_CYCLES - 1) begin
            tick_count <= 0;
            value      <= value + 1'b1;
        end else begin
            tick_count <= tick_count + 1'b1;
        end
    end

    assign led = ~value;

endmodule
```

### The pin constraints

`tang_nano_9k.cst` connects each port with a pin of the FPGA. `IO_LOC` is the pin number and
`IO_PORT` its electrical configuration:

```text title="tang_nano_9k.cst"
IO_LOC  "clk" 52;
IO_PORT "clk" IO_TYPE=LVCMOS33 PULL_MODE=UP;

IO_LOC  "rst_n" 4;
IO_PORT "rst_n" IO_TYPE=LVCMOS18 PULL_MODE=UP;

IO_LOC  "led[0]" 10;
IO_PORT "led[0]" IO_TYPE=LVCMOS18 DRIVE=8;
// led[1] to led[5] are the same with the pins 11, 13, 14, 15 and 16
```

### The settings

The example is already configured. To see the settings, click the gear icon of the project.
The options that the project changes have the label **Modified in project**.

In **Tools > Yosys**:

![Yosys settings](/img/tang_nano_9k/yosys-settings.png)

In **Tools > nextpnr**:

![nextpnr settings](/img/tang_nano_9k/nextpnr-settings.png)

To do it in your own project, add the Verilog and `.cst` files, select the top level and set
these values:

| Tool | Setting | Value |
| --- | --- | --- |
| General | Select a tool | `Yosys` |
| Yosys | Synthesis target FPGA | `Gowin` |
| Yosys | Gowin device family | `GW1N (LittleBee)` |
| Yosys | Output JSON file path (*Synthesis: Gowin*) | `synth_out.json` |
| nextpnr | Target FPGA architecture | `Gowin` |
| nextpnr | Gowin part number | `GW1NR-LV9QN88PC6/I5` |
| nextpnr | Gowin device family | `GW1N-9C` |
| nextpnr | CST pin constraints file | Empty: the `.cst` file of the project is used |
| nextpnr | Target frequency in MHz | `27` |

## Step 5: Run the synthesis

In the **Tasks** view:

1. Click **Compile All** and wait for the green check.
2. Click **Yosys Synthesis**.

![Synthesis finished](/img/tang_nano_9k/synthesis.png)

## Step 6: Place and route, and generate the bitstream

1. Click the gear icon of the project. In **Tools**, change the tool to **nextpnr** and click
   **Apply and Close**.

   ![Select nextpnr](/img/tang_nano_9k/select-nextpnr.png)

2. The **Tasks** view shows now the nextpnr tasks. Click **nextpnr Place and Route**.
3. Click **Generate Bitstream**. The last line of the output is the path of the bitstream,
   `nextpnr_out.fs`.

   ![Bitstream generated](/img/tang_nano_9k/bitstream.png)

The warnings about Numpy, Msgspec and fastcrc are harmless.

**Utilization & Timing Report** shows the resources used by the design and its maximum
frequency:

![Utilization and timing report](/img/tang_nano_9k/report.png)

## Step 7: Load the bitstream in the board

1. Open `blinky.v` and click the **OpenFPGALoader** icon in the toolbar.

   ![Open the openFPGALoader panel](/img/tang_nano_9k/open-panel.png)

2. Click **Detect Devices**. The FPGA `GW1N(R)-9C` appears in the list of detected devices.
3. In **Board**, choose `tangnano9k`.

   ![Select the board](/img/tang_nano_9k/select-board.png)

4. Click **Browse...** and select `nextpnr_out.fs`. The dialog opens in the folder where it
   was generated.

   ![Select the bitstream](/img/tang_nano_9k/select-bitstream.png)

5. Click **Program**. It takes about one second.

   ![Bitstream loaded](/img/tang_nano_9k/programmed.png)

## Step 8: Check the result

The LEDs count in binary, 4 times per second. The full count takes 16 seconds. Press S1 to
start again from 0.

![LED counter, first moment](/img/tang_nano_9k/photo-leds-1.jpg)

![LED counter, second moment](/img/tang_nano_9k/photo-leds-2.jpg)

*The counter at two different moments.*

:::info

The bitstream is in the SRAM of the FPGA. When you power off the board, the design is lost
and the one stored in its flash runs again. Your board is not modified.

:::

## Next steps

- Change `TICK_CYCLES` to make the counter faster or slower. Then select Yosys again and
  repeat the steps 5 to 7.
- Read more about [Yosys](../11-external_tools/05-yosys.md),
  [nextpnr](../11-external_tools/07-nextpnr.md) and
  [openFPGALoader](../11-external_tools/08-openfpgaloader.md) in TerosHDL.

## Troubleshooting

- **The board turns on, but it is not detected**: the USB cable probably has no data wires.
- **Permission denied**: see
  [USB permissions on Linux](../11-external_tools/08-openfpgaloader.md#usb-permissions-on-linux).
- **No Yosys JSON output is configured**: set the output JSON file in the *Synthesis: Gowin*
  section of Yosys and run the synthesis again.
- **Unconstrained IO**: a port of the top level is not in the `.cst` file, or the project does
  not include that file.
- **gowin_device and gowin_family are required**: fill both fields in the nextpnr settings.
