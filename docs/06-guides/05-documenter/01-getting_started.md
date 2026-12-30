---
description: Getting Started
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Getting Started

## Tutorial

You have [some examples](https://github.com/TerosTechnology/teroshdl-examples/tree/main/documenter/examples). Or you can add a project with the samples from the TerosHDL project manager using **Load an example project**; see [projects](../../04-project_configuration/02-project.md).

## Configuration

A special symbol can be configured to identify the comments to be extracted from the HDL file. The special symbol must follow the comment characters of the language that is being used.

By default TerosHDL uses "!" as the symbol. Configure the VHDL and Verilog
symbols in **TerosHDL Configuration > Documentation**.

<div align="center">
  <img
    src={useBaseUrl('/img/editor/symbols.png')}
    width="500"
  />
</div>

```vhdl
-- Other comment not included
--! This is a description
--! of the entity.
entity counter is
port (
    clk: in std_logic; --! Clock comment
    out_data: out std_logic --! Description **port comment**
);
end counter;
```


```verilog
// This is a
// license header
//! This is a description
//! of the module.
module flipflop (q,qbar,clk);
        output reg q; //! Port 0
        output qbar; //! Port 1
        input clk; //! Clock
endmodule
```

## Preview the documentation

Open an HDL file with documentation comments and select **Module
documentation preview** from the editor toolbar. TerosHDL opens a preview
of the extracted documentation, with the Markdown of your comments already
rendered.

Keep the preview open next to the code while you write. It is updated every
time you save the file, so you don't need to export the documentation to check
the result.

<div align="center">
  <img
    src={useBaseUrl('/img/editor/module_docu.png')}
    width="650"
  />
</div>
