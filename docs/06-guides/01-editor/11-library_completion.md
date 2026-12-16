---
description: Library completion.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Basic Library completion

:::caution

Only VHDL

:::

## Example

In a VHDL file, type `use ieee.` and choose `std_logic_1164` from the
completion list. The suggestion inserts `std_logic_1164.all`; complete the
statement with a semicolon. You can also type `use ` to request library
suggestions.

If suggestions do not appear automatically, request them with `Ctrl+Space`.
Check the editor's suggestion settings and that the file's language mode is
VHDL.

## Available libraries and packages

- STD
    - standard
    - env
    - textio
- IEEE
    - std_logic_1164
    - numeric_std
    - math_real
    - math_complex
    - float_pkg
    - fixed_pkg

<p align="center">
<i>Image 1: VHDL library completion </i>

![Completing a VHDL standard library and package](/img/editor/vhdl_library.gif)
</p>