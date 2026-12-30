---
description: Quick start
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Quick start

In this guide you create a project with one VHDL file and open its state
machine. You only need the [TerosHDL extension](../02-installation_checklist/02-extension.md),
no external tools.

## 1. Prepare the file

Save this code as `fsm_1.vhd` in any folder:

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity state_machine is
  port (
    clk    : in  std_logic; --! Main clock
    reset  : in  std_logic; --! Asynchronous reset, active high
    input  : in  std_logic; --! Go to the next state
    output : out std_logic_vector(1 downto 0) --! Number of the current state
  );
end entity;

architecture rtl of state_machine is
  type state_type is (s0, s1, s2);
  signal state : state_type;
begin

  process (clk, reset)
  begin
    if reset = '1' then
      state <= s0;
    elsif rising_edge(clk) then
      case state is
        when s0 =>
          if input = '1' then
            state <= s1;
          end if;
        when s1 =>
          if input = '1' then
            state <= s2;
          end if;
        when s2 =>
          if input = '1' then
            state <= s0;
          end if;
      end case;
    end if;
  end process;

  output <= "00" when state = s0 else
            "01" when state = s1 else
            "10";

end architecture;
```

## 2. Create the project

1. Select the TerosHDL icon in the activity bar.
2. In **Projects**, select **Add Project**.
3. Choose **Create an empty Generic project**.
4. Write a name, for example `fsm_example`, and press <kbd>Enter</kbd>.

The new project appears in green because it is the selected one.

## 3. Add the file

1. Select **Add sources** in the message that appears, or the add button in
   the **Files** view.
2. Choose **Source** and then **Select files...**.
3. Select `fsm_1.vhd`.

## 4. Select the top level

TerosHDL asks for the top level because the project doesn't have one. Select
**Use fsm_1.vhd**. If you closed the message, use the check icon next to the
file in the **Files** view.

The state machine viewer works without a top level, but you will need it for
the [hierarchy](../04-project_configuration/04-hierarchy.md) and to run
[external tools](../11-external_tools/index.mdx).

## 5. Open the state machine

1. Select `fsm_1.vhd` in the **Files** view to open it.
2. Select the **State machine viewer** icon in the top right corner of the
   editor.
3. Click a state or a transition to go to its code.

<div align="center">
  <img
    src={useBaseUrl('/img/gettingStarted/quick_start_fsm.png')}
    width="800"
    alt="State machine of fsm_1.vhd next to its code"
  />
</div>

## 6. Preview the documentation

With the same file open, select the **Module documentation preview** icon. The
comments that start with `--!` appear in the description of the ports. Change
one of them and save the file to update the preview.

## Next steps

- [Install the requirements](../02-installation_checklist/01-prerequisites.md)
  and check them with [Verify Setup](../02-installation_checklist/03-validation.md).
- Run a simulation with the [walkthrough](./02-walkthrough.md).
- Learn more about [projects](../04-project_configuration/02-project.md) and
  [sources](../04-project_configuration/03-sources.md).
