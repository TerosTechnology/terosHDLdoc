---
description: Code folding
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Code folding

You can fold regions of source code using the folding icons on the gutter between line numbers and line start. Move the mouse over the gutter and click to fold and unfold regions. Use `Shift + Click` on the folding icon to fold or unfold the region and all regions inside.

## Example

In a VHDL file, move the pointer to the gutter next to a process and click its
folding control. The process body is hidden; click the control again to show
it. This helps you focus on the surrounding architecture without deleting code.

If the controls are not visible, check the editor's `editor.folding` and
`editor.showFoldingControls` settings. Folding regions depend on the language
and the editor's available folding support.

<p align="center">
<i>Image 1: Folding </i>

![Folding and unfolding VHDL code](/img/editor/folding_vhdl.gif)
</p>