---
description: State machine examples
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Examples

These VHDL and SystemVerilog examples describe the same four-state machine.
Both use an active-low reset and keep the current state when no transition
condition is met. The `done` output is high in the `CRC` state.

To try an example, copy its code into a file with the indicated extension,
open it in the editor, and start the **State Machine Viewer**. See the
[usage guide](./01-usage.md) for details.

## VHDL

Save this example as `vhdl_sm.vhd`. It uses VHDL-2008 for `process (all)`:

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity vhdl_sm is
    port (
        clk         : in  std_logic;
        reset       : in  std_logic;
        new_data    : in  std_logic;
        push_a_done : in  std_logic;
        push_b_done : in  std_logic;
        done        : out std_logic
    );
end entity vhdl_sm;

architecture rtl of vhdl_sm is
    type sm_t is (IDLE, PUSH_A, PUSH_B, CRC);
    signal state      : sm_t;
    signal next_state : sm_t;
begin
    state_register: process (clk, reset)
    begin
        if reset = '0' then
            state <= IDLE;
        elsif rising_edge(clk) then
            state <= next_state;
        end if;
    end process;

    next_state_logic: process (all)
    begin
        next_state <= state;
        case state is
            when IDLE =>
                if new_data = '1' then
                    next_state <= PUSH_A;
                end if;
            when PUSH_A =>
                if push_a_done = '1' and push_b_done = '1' then
                    next_state <= CRC;
                elsif push_a_done = '1' then
                    next_state <= PUSH_B;
                end if;
            when PUSH_B =>
                if push_b_done = '1' then
                    next_state <= PUSH_A;
                end if;
            when CRC =>
                next_state <= IDLE;
        end case;
    end process;

    done <= '1' when state = CRC else '0';
end architecture rtl;
```

The viewer should show transitions between `IDLE`, `PUSH_A`, `PUSH_B` and
`CRC`. The `PUSH_A` to `CRC` transition requires both completion inputs.

<div align="center">
  <img
    src={useBaseUrl('/img/state_machine_viewer/usage_vhdl.png')}
    width="800"
  />
</div>

## SystemVerilog

Save this example as `verilog_sm.sv`:

```systemverilog
module verilog_sm (
    input  logic clk,
    input  logic rstn,
    input  logic new_data,
    input  logic push_a_done,
    input  logic push_b_done,
    output logic done
);
    typedef enum logic [1:0] {IDLE, PUSH_A, PUSH_B, CRC} state_t;
    state_t state;
    state_t nextstate;

    always_ff @(posedge clk or negedge rstn) begin
        if (!rstn)
            state <= IDLE;
        else
            state <= nextstate;
    end

    always_comb begin
        nextstate = state;
        case (state)
            IDLE: if (new_data) nextstate = PUSH_A;
            PUSH_A: begin
                if (push_a_done && push_b_done)
                    nextstate = CRC;
                else if (push_a_done)
                    nextstate = PUSH_B;
            end
            PUSH_B: if (push_b_done) nextstate = PUSH_A;
            CRC: nextstate = IDLE;
            default: nextstate = IDLE;
        endcase
    end

    assign done = (state == CRC);
endmodule
```

The same states and transitions should be visible in the viewer.

<div align="center">
  <img
    src={useBaseUrl('/img/state_machine_viewer/verilog_sv.png')}
    width="800"
  />
</div>
