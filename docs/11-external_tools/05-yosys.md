---
description: Yosys
---

# Yosys

## Table of Contents
1. [Introduction](#introduction)
2. [Project Setup](#project-setup)
3. [Yosys Tasks Overview](#yosys-tasks-overview)
4. [Show Schematic](#show-schematic)
5. [Resource Utilization Analysis](#resource-utilization-analysis)
6. [Workflow: Changing Configuration Between Stages](#workflow-changing-configuration-between-stages)
7. [Saving Design Between Stages](#saving-design-between-stages)
8. [Configuration Tips](#configuration-tips)

## Introduction

Yosys is an open-source RTL synthesis framework that TerosHDL integrates seamlessly. This guide explains how to use Yosys within TerosHDL to synthesize your Verilog and SystemVerilog designs, visualize circuits, and analyze resource utilization.

:::warning

**Current Language Support**: This integration currently supports Verilog and SystemVerilog only. VHDL support is not available in the current implementation.

:::

## Project Setup

### Adding Source Files

1. **Create a new TerosHDL project** or open an existing one
2. **Add your HDL source files** to the project:
   - Select "Add files"
   - **Note**: VHDL is not currently supported by the Yosys integration
3. **Selecting the Top Levels**:
   - Click in the tick icon next to the top-level module in Sources View

## Yosys Tasks Overview

TerosHDL provides several Yosys tasks that follow the typical synthesis workflow:


![alt text](../../static/img/yosys/tasks.png)

### 1. Compile All
- **Purpose**: Run Load Files, Analyze and Elaborate in sequence.
  Run **Synthesis** separately when you need a synthesized netlist.

### 2. Load Files
- **Purpose**: Reads Verilog and SystemVerilog sources into Yosys
- **What it does**:
  - Reads the parsed Verilog/SystemVerilog files into Yosys
  - Creates an internal representation of your design

### 3. Analyze
- **Purpose**: Analyzes the design for structural issues
- **What it does**:
  - Runs checks when enabled in the configuration
  - Analyzes the design hierarchy and dependencies

### 4. Elaborate
- **Purpose**: Expands the design hierarchy and resolves all references
- **What it does**:
  - Instantiates all modules and resolves parameters
  - Flattens the design hierarchy if needed
  - Resolves all signal connections and port mappings

### 5. Synthesis
- **Purpose**: Performs RTL synthesis to generate a gate-level netlist
- **What it does**:
  - Converts RTL code to logic gates
  - Maps to target technology (iCE40, ECP5 or Gowin)
  - Generates the final synthesized netlist. [nextpnr](./07-nextpnr.md) needs it in JSON:
    set the output JSON file of your target in the Yosys settings

## Show Schematic

The Show feature generates and displays a visual schematic of your design:

![alt text](../../static/img/yosys/schematic.png)

### How to Use Show Schematic
1. **Complete at least the Elaborate task** (recommended after Synthesis for best results)
2. **Run the Show task**:
   - Go to the Tasks panel
   - Click on "Show Schematic" under Yosys tasks
   - Wait for the task to complete

3. **View the schematic**:
   - A webview will open displaying the circuit diagram
   - Use zoom controls to navigate the schematic
   - The diagram shows logic gates, connections, and signal paths

### Troubleshooting Show Schematic
- **Empty diagram**: Ensure your design has been elaborated or synthesized
- **No webview appears**: Check that the design contains synthesizable logic
- **Large designs**: May take time to render; be patient with complex circuits

## Resource Utilization Analysis

The Resource Utilization feature provides detailed statistics about your design:

![alt text](../../static/img/yosys/resource.png)

### How to Use Resource Utilization
1. **Complete the Elaborate/Synthesis task** (required for accurate statistics)
2. **Run the Resource Utilization task**:
   - Go to the Tasks panel
   - Click on "Resource Utilization" under Yosys tasks
   - Wait for analysis to complete

3. **View the report**:
   - A webview opens with detailed tables
   - Review design overview and per-module statistics

### Report Contents

#### Design Overview Table
- **Wires**: Total number of wires in the design
- **Wire Bits**: Total number of individual wire bits
- **Ports**: Number of input/output ports
- **Port Bits**: Total bits in all ports
- **Memories**: Number of memory instances
- **Memory Bits**: Total memory capacity in bits
- **Processes**: Number of behavioral processes
- **Cells**: Total number of logic cells/gates

#### Module Breakdown Table
- Individual statistics for each module in your design
- Cell types breakdown showing specific gate types used
- Helps identify resource-heavy modules

#### Cell Types Table
- Detailed breakdown of logic gate types
- Shows optimization results and technology mapping

## Workflow: Changing Configuration Between Stages
You can change stage-specific configuration between tasks. If you change
source files or an earlier stage's settings, rerun the affected stage and
its successors before inspecting results.

![alt text](../../static/img/yosys/compare.png)


## Saving Design Between Stages

Yosys TerosHDL integration automatically saves design state between tasks.

### Automatic State Management
- Compilation stages save RTLIL state files in the project directory.
- Individual stages use the preceding stage's saved state.
- Show Schematic and Resource Utilization select the most advanced state file
  that exists, not necessarily the most recently generated one. An older
  synthesis state can therefore be selected after rerunning only Elaborate.
  Rerun Synthesis for current synthesized results.


### Configuration Tips
- **Start with default settings** for initial experiments
- **Gradually adjust optimization** levels based on results
- **Use technology-specific synthesis** for FPGA targets
- **Enable verbose logging** for debugging synthesis issues