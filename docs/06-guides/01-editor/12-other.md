---
description: Basic features.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Other basic features

## Auto-closing brackets and quotes

The editor can insert a closing bracket or quote when you type its opening
character. For example, typing `(` can insert `)` with the cursor between
them. The behavior depends on the language and the selected editor settings.

Open **Settings** and search for **Editor: Auto Closing Brackets** or
**Editor: Auto Closing Quotes**. Choose the desired option from each setting's
dropdown; use `never` to disable the corresponding behavior.

## Commenting

Select one or more lines and use **Toggle Line Comment** to add or remove
line comments: `Ctrl+/` on Windows/Linux or `Cmd+/` on macOS. The comment
syntax depends on the language, for example `--` for VHDL and `//` for
Verilog.

For languages that support block comments, use **Toggle Block Comment**:
`Shift+Alt+A` on Windows, `Ctrl+Shift+A` on Linux, or `Shift+Option+A` on
macOS. Run the command again to remove the block comment.

:::note

Note that the exact key bindings for commenting may vary depending on your operating system and keyboard layout. If the above key bindings do not work for you, you can check the Visual Studio Code documentation or keyboard shortcuts settings to find the appropriate key bindings for your system.

:::

## Column (box) selection

You can select blocks of text by holding `Shift+Alt` (`Shift+Option` on macOS) while you drag your mouse. A separate cursor will be added to the end of each selected line.

<p align="center">
<i>Image 1: column selection </i>

![Example Problem](/img/editor/column.gif) 
</p>

## Show hidden characters

Sometimes you may also need to display hidden characters - such as spaces or tabs - in the code editor:

- Solution 1:

The fastest way is to press `F1` and type `Toggle Render Whitespace` in the input field that appears. Hint, if you just type `render` that might be enough. Select the option and toggle the value by pressing `Enter` . 

- Solution 2:

Open the settings panel. File --> Preferences -> Settings In the search box, type `render whitespace`. Then select the all option if you want to see the tabs and spaces everywhere.

## Side by side editing

Keyboard shortcut: `Ctrl+\` on Windows/Linux or `Cmd+\` on macOS.

You can also drag and drop editors to create new editor groups and move editors between groups.

<p align="center">
<i>Image 2: Side by side editing </i>

![Example Problem](/img/editor/side.gif) 
</p>

## Copy line up / down

Keyboard shortcuts:

- Windows: `Shift+Alt+Up` / `Shift+Alt+Down`.
- Linux: `Ctrl+Shift+Alt+Up` / `Ctrl+Shift+Alt+Down`.
- macOS: `Shift+Option+Up` / `Shift+Option+Down`.

<p align="center">
<i>Image 3: copy lines </i>

![Example Problem](/img/editor/copy.gif)
</p>

## Move lines

To move a line, use `Alt+Up` / `Alt+Down` on Windows/Linux or
`Option+Up` / `Option+Down` on macOS. Select multiple lines first to move
them together.

<p align="center">
<i>Image 4: move lines </i>

![Example Problem](/img/editor/move.gif)
</p>