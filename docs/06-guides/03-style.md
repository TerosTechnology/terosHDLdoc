---
description: The style linter focuses on ensuring that your code follows consistent styling guidelines.
id: style
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Linting (style checking)

TerosHDL analyzes your code to ensure that it conforms to a set of pre-defined style rules or guidelines. In other words, it checks your code for style violations and suggests changes to bring it in line with the specified style rules.

## Supported style linters

| Language | Tool | Purpose |
|---|---|---|
| VHDL | [VSG](https://github.com/jeremiah-c-leary/vhdl-style-guide#installation) | Checks VHDL against configurable style rules. |
| Verilog/SystemVerilog | [Verible](https://github.com/chipsalliance/verible#installation-1) | Checks Verilog/SystemVerilog against configurable style rules. |

## Configuration

Install the style linter and configure its binary directory in
`TerosHDL configuration -> Tools -> Tool name -> Installation path`.

Under the configuration menu, you'll find <i>Linter Settings</i>.

TerosHDL allows you to pass arguments for each linter tool. E.g: `--rules="enum-name-style,+line-length=length:80,-no-tabs"`

## Example: a line that is too long

With Verible's `line-length` rule enabled and configured with a limit of 80
characters, a source line longer than that limit can be reported in
**Problems**. Split the line or adjust the rule to match your project's style.
The available diagnostics depend on the selected tool and its rules.

## Checking errors
Once configuration was performed correctly, TerosHDL will route all errors from your chosen style-checker to VScode's built in error system.


Problems detected will be shown with yellows squigglies.

Hovering over the error will show the linters reported issue:


<p align="center">
<i>Image 1: Example Problem in Code</i>

![Example Problem](/img/stylechecker/verible-warning-inline.png) 
</p>

You can also see all of the errors in all of the currently open files under the <i>Problems</i> tab:
<p align="center">
<i>Image 2: Example Problem in Problems</i>

![Example Problem](/img/stylechecker/verible-warning-problems.png) 
</p>


We can also see examples of this in VSG:
<p align="center">
<i>Image 3: VSG Problem in Problems</i>

![Example Problem](/img/stylechecker/vsg-warning-problems.png) 
</p>