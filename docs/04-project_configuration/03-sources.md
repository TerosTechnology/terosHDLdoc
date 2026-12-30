---
description: Project Sources
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Sources and libraries

TerosHDL projects are composed of files, which are hierarchically organized into libraries. There are different ways to add files to a TerosHDL project, which will be detailed below.

Once you have added your files/libraries to the project, you must select the toplevel. This allows TerosHDL to compute the hierarchy, dependency diagram, and it will be useful for external tools.

Additionally, your current project and files will be used for the error checker (linter).

## Source or library?

The add button in the **Files** view asks what you want to add:

- **Source**: your design and testbench files. This is what you need most of
  the time.
- **Library**: an empty VHDL library to group files. You only need it if your
  code uses its own libraries, for example `library lib_uart;`. Files that are
  not in a library are compiled in the default one.

You can start with sources only and move the files to a library later.

## Adding sources to a project

You can also add files and organize project sources by dragging and dropping
them in the **Files** view. See [Drag and drop sources](./07-drag-and-drop.md)
for details.

<center>
<img src={useBaseUrl('/img/projectConfiguration/add_sources.png')} width="650" alt="Options to add sources" />
</center>

<center>
| Action                                   | Description                                             |
|------------------------------------------|---------------------------------------------------------|
| Select files... (recommended)            | Choose one or more files from your computer             |
| Add all HDL files from a directory and subdirectories | Add all HDL files recursively from a directory         |
| Add all files from a directory           | Add all the files from a directory and its subdirectories, HDL or not |
| Load from list of files                  | Load a CSV file with the list of files (see below)      |
| Load from VUnit run.py                   | Load files from a VUnit run.py   |
</center>

:::info

The CSV format (list of files) is:

```
library, file path relative to the CSV or absolute
library, file path relative to the CSV or absolute
```

For example:

```
file_0.sv
file_1.vhd
file_2.vhd
```

or

```
lib_0, file_1.vhd
file_2.vhd
lib_0, file_3.vhd
```

Blank lines are ignored. Lines with more than two columns or a trailing comma
are skipped, while valid lines are still loaded. A warning identifies the
skipped line in **Output > TerosHDL: Debug**. Other processing errors can
still prevent the CSV from loading.

:::


## Adding libraries to a project

Click on the add button, select library, and enter the name. Then, you can add files to your library:

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/create_lib.gif')}
    width="650"
    alt="Adding libraries to a project"
  />
</div>

## Selecting the toplevel

Select the top level of your project so that TerosHDL can compute the hierarchy. Additionally, this top level will be 
used when you run an external tool.

If you add sources to a project without a top level, TerosHDL shows a message
to select it. You can also use the check icon next to each file:

<div align="center">
  <img
    src={useBaseUrl('/img/projectConfiguration/toplevel.png')}
    width="500"
    alt="Selecting a source as the project top level"
  />
</div>

## Removing files and libraries

Use the delete action on a source or library in **Files** to remove it from the
project. See the [drag and drop guide](./07-drag-and-drop.md) for organizing
sources in this view.

## Exporting a project

Use **Save project** in **Files** to export the project as EDAM YAML. The
export does not include `teroshdl_state`; see
[Managing a Project](./02-project.md) for details.

