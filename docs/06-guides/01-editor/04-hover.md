---
description: Hover
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Hover

Hovers show information about the symbol/object that's below the mouse cursor: type of the symbol and a description.

## Example

Open an HDL file and move the pointer over a signal or other symbol. If the
language provider has information for it, a popup can show its declaration or
description. Move the pointer away to dismiss the popup.

The information available depends on the symbol, language and configured
language provider. If no popup appears, check the editor's `editor.hover.enabled`
setting. VHDL language features can be configured in **TerosHDL Configuration
> General**.

<p align="center">
<i>Image 1: Hover in SV and VHDL </i>

![Hover information for HDL symbols](/img/editor/hover.gif)
</p>