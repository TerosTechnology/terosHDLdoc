---
description: Code snippets are templates that make it easier to enter repeating code patterns, such as loops or conditional-statements.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Autocomplete and snippets

Code snippets are templates that make it easier to enter repeating code patterns, such as loops or conditional-statements.

In Visual Studio Code, snippets appear in IntelliSense (`Ctrl+Space`) mixed with other suggestions, as well as in a dedicated snippet picker (Insert Snippet in the Command Palette). There is also support for tab-completion: Enable it with `"editor.tabCompletion": "on"`, type a snippet prefix (trigger text), and press Tab to insert a snippet.

TerosHDL includes snippets for VHDL, Verilog, SystemVerilog, TCL, XDC, LDC and
TL-Verilog. SystemVerilog also receives the Verilog snippets, and LDC uses the
XDC snippets.

## Example

Open a VHDL file, type `entity` and select the `entity` snippet from
IntelliSense. Use `Tab` to move between the inserted placeholders. If the
snippet is not shown, check the file's language mode and request suggestions
with `Ctrl+Space`.

## Available prefixes

These are the snippet prefixes bundled with TerosHDL. A slash separates
alternative prefixes for the same snippet.

### VHDL

`alias`, `aliasext`, `architecture`, `typearray`, `assert`, `attributedec`,
`attributespec`, `block`, `case`, `fsm`, `casegen`, `componentdec`,
`componentinst`, `constant`, `signal`, `configuration`, `context`,
`contextieee`, `disconnect`, `else`, `elsegen`, `elsif`, `elsifgen`,
`entity`, `entarch`, `typeenum` / `typefsm`, `for`, `forgen`, `funcbody`,
`funcdec`, `generic`, `genericmap`, `if`, `ifgen`, `intrange`, `library`,
`libraryieee`, `librarytextio`, `loop`, `naturalrange`, `nextloop`, `others`,
`pack`, `packbody`, `port`, `portmap`, `procedurebody`, `proceduredec`,
`aproc` / `processasync`, `sproc` / `processsync`, `cproc` / `processclk`,
`process`, `typerecord`, `sign`, `sl`, `sul`, `std` / `slv`,
`stddec` / `slvdec`, `stdu` / `sulv`, `stdudec` / `sulvdec`,
`typesubtype`, `uns`, `use`, `useieee`, `when`, `whenelse`, `while`,
`sel` / `withsel`.

### Verilog

`paramod`, `mod`, `al`, `alclk`, `begin`, `case`, `reg`, `rega`, `regm`,
`wire`, `wirea`, `inc`, `def`, `param`, `ter`, `if`, `ifelse`, `for`,
`while`, `function`, `tb`.

### SystemVerilog

In addition to the Verilog prefixes: `ff`, `comb`, `inc`, `parameter`,
`initial`, `bit`, `int`, `byte`, `logic`, `packed`, `this`, `array`,
`typedefstructpacked`, `class`, `classextends`, `task`, `interface`,
`display`, `ts`, `setmodule`, `typedefenum`, `enum`, `queue`, `mailbox`,
`AA`, `assert`, `forkjoin`, `forever`.

### TCL

`for`, `foreach`, `if`, `elseif`, `else`, `proc`, `while`, `catch`, `try`,
`switch`, `oo::class create`, `tk_chooseDirectory`, `tk_getOpenFile`,
`tk_getSaveFile`, `tk_messageBox`, `osvvm_SetLibraryDirectory`,
`osvvm_GetLibraryDirectory`, `osvvm_library`, `osvvm_LinkLibrary`,
`osvvm_LinkLibraryDirectory`, `osvvm_LinkCurrentLibraries`,
`osvvm_RemoveLibrary`, `osvvm_RemoveLibraryDirectory`,
`osvvm_RemoveAllLibraries`, `osvvm_analyze`, `osvvm_simulate`,
`osvvm_generic`, `osvvm_DoWaves`, `osvvm_SetSecondSimulationTopLevel`,
`osvvm_TestCase`, `osvvm_RunTest`, `osvvm_SkipTest`, `osvvm_TestSuite`,
`osvvm_include`, `osvvm_build`, `osvvm_SetTranscriptType`,
`osvvm_GetTranscriptType`, `osvvm_ChangeWorkingDirectory`,
`osvvm_JoinWorkingDirectory`, `osvvm_SetVHDLVersion`, `osvvm_GetVHDLVersion`,
`osvvm_SetSimulatorResolution`, `osvvm_GetSimulatorResolution`,
`osvvm_SetCoverageAnalyzeEnable`, `osvvm_GetCoverageAnalyzeEnable`,
`osvvm_SetCoverageAnalyzeOptions`, `osvvm_GetCoverageAnalyzeOptions`,
`osvvm_SetCoverageSimulateEnable`, `osvvm_GetCoverageSimulateEnable`,
`osvvm_SetCoverageSimulateOptions`, `osvvm_GetCoverageSimulateOptions`,
`osvvm_SetCoverageEnable`, `osvvm_GetCoverageEnable`,
`osvvm_SetVhdlAnalyzeOptions`, `osvvm_GetVhdlAnalyzeOptions`,
`osvvm_SetVerilogAnalyzeOptions`, `osvvm_GetVerilogAnalyzeOptions`,
`osvvm_SetExtendedAnalyzeOptions`, `osvvm_GetExtendedAnalyzeOptions`,
`osvvm_SetExtendedSimulateOptions`, `osvvm_GetExtendedSimulateOptions`,
`osvvm_SetDebugMode`, `osvvm_GetDebugMode`, `osvvm_SetLogSignals`,
`osvvm_GetLogSignals`, `osvvm_SetInteractiveMode`, `osvvm_GetInteractiveMode`,
`osvvm_SetExtendedElaborateOptions`, `osvvm_GetExtendedElaborateOptions`,
`osvvm_SetExtendedRunOptions`, `osvvm_GetExtendedRunOptions`,
`osvvm_SetSaveWaves`, `osvvm_GetSaveWaves`, `osvvm_FileExists`.

### XDC and LDC

`for`, `foreach`, `if`, `elseif`, `else`, `proc`, `while`, `catch`, `try`,
`switch`, `oo::class create`, `tk_chooseDirectory`, `tk_getOpenFile`,
`tk_getSaveFile`, `tk_messageBox`.

### TL-Verilog

`ff`, `comb`, `paramod`, `mod`, `if`, `inc`, `def`, `parameter`, `ifelse`,
`for`, `while`, `function`, `begin`, `initial`, `bit`, `int`, `byte`, `logic`,
`packed`, `this`, `array`, `typedefstructpacked`, `class`, `classextends`,
`task`, `interface`, `display`, `ts`, `setmodule`, `typedefenum`, `enum`,
`case`, `queue`, `mailbox`, `AA`, `assert`, `forkjoin`, `forever`.

<p align="center">
<i>Image 1: Example snippets </i>

![Inserting a code snippet](/img/editor/snippet.gif)
</p>
