# Advanced Trace Analyzer

Windows program for viewing and evaluating Trace records from **B&R Automation Studio 6**, general CSV files and **Matlab/Simulink** data: step response, comparison of controllers, linearization, system identification and controller design.

[![Main window with a step response evaluated between two cursors](docs/main_window.png)](docs/main_window.png)

## Download

[![Latest release](https://img.shields.io/github/v/release/jozoh-plc/advanced-trace-analyzer?label=Download&style=for-the-badge)](https://github.com/jozoh-plc/advanced-trace-analyzer/releases/latest/download/AdvancedTraceAnalyzer.exe)

One file, `AdvancedTraceAnalyzer.exe`, no installation. All versions are on the [Releases page](https://github.com/jozoh-plc/advanced-trace-analyzer/releases).

The program is not digitally signed, so Windows may show a SmartScreen warning at the first start.

## Requirements

- Windows 10 or 11
- .NET Framework 4.8

## Features

- **Plots:** zoom, pan, two cursors, separate Y axes, signals in one plot or tiled, export to PNG.
- **Step response:** rise time, settling time, overshoot, peak time and overshoot count between the cursors.
- **Control performance:** IAE, ISE, ITAE, ITSE, control effort and signal statistics.
- **Comparison of controllers:** all steps of one record overlaid and evaluated in one table.
- **Data processing:** filters and other operations on signals, deleting a section, appending records.
- **Linearization:** static characteristic with a dead zone and its inverse, measured from steps of the input.
- **System identification:** process models with dead time, OE, ARX and ARMAX, automatic selection of the structure, validation and residual test.
- **Controller design:** P, PI, PD and PID parameters from the identified model, with a simulation of the closed loop.
- **Import:** Matlab, Octave and Simulink (`.mat`), text and CSV with a selectable layout.
- **Export:** Excel, CSV, Matlab, Python, C, HTML reports and libraries for Automation Studio.
- **Languages:** English and Slovak, with an illustrated user guide that works offline.

## Quick Start

1. Start the program and drag a CSV or `.mat` file into the window, or choose *Help → Insert sample record*.
2. Check the role of the signals in the table: `w` set value, `y` controlled variable, `u` manipulated variable.
3. Click in the plot to place the cursors: C1 at or before the step, C2 in the steady state.
4. Read the results on the *Calculations* tab.

The sample records have known process parameters, so you can check the results:

| Sample record | What to try |
|---|---|
| Closed loop | step response and control performance |
| Open loop | system identification (`F7`) and controller design (`Ctrl+R`) |
| Linearization | static characteristic of a process with a dead zone (`F9`) |
| Controller performance | comparison of four controllers (`Shift+F6`) |

The user guide opens with `Ctrl+F1`.

## Comparison of Controllers

Steps are grouped by a signal, for example by the number of the control method. The best and the worst values are marked by colour.

[![Comparison of four controllers](docs/controller_comparison.png)](docs/controller_comparison.png)

## Linearization

The program finds steady points in a record of input steps and calculates the static characteristic, the dead zone and the inverse used in the PLC.

[![Static characteristic and its inverse](docs/linearization.png)](docs/linearization.png)

## System Identification

The model is calculated from the data between the cursors and its simulation is drawn over the measured output.

[![Identified model compared with the measurement](docs/system_identification.png)](docs/system_identification.png)

## Controller Design

The parameters of a P, PI, PD or PID controller are calculated from the identified model by the SIMC rules. The window shows at once how the closed loop responds to a step of the setpoint and to a disturbance.

[![Controller design with a simulation of the closed loop](docs/controller_design.png)](docs/controller_design.png)

- Two sliders set the speed of the loop and the emphasis on disturbance rejection. A coloured scale shows the robustness.
- Your own parameters, for example from the PLC, can be compared with the proposed ones.
- Design for a standard PID (export of C code), for the block `PIDsisoM` (export of the library with a test program) or for `MTBasicsPID` from B&R (parameters as ST text).

The design is only as good as the model. Validate the model before use and start with a slow speed on the machine.

## Libraries for Automation Studio

The results can be exported as a library with function blocks in ST. They can be called from a program in any language supported by Automation Studio.

| Block | Library | Purpose |
|---|---|---|
| [`LINIsiso`](docs/function-blocks.md#linisiso) | `LINsiso` | linearization, between the controller and the PLC output |
| [`LINFsiso`](docs/function-blocks.md#linfsiso) | `LINsiso` | static characteristic for a simulation of the process |
| [`ProcessModel`](docs/function-blocks.md#processmodel) | `MDLsiso` | dynamic model of the process for a simulation |
| [`PIDsisoM`](docs/function-blocks.md#pidsisom) | `PIDsisoM` | PID controller with setpoint weight, anti-windup and manual mode, multi-instance |

<img src="docs/LINIsiso_FB.png" width="440" alt="Function block LINIsiso" />

Interface, call syntax, StatusID and examples, for `PIDsisoM` also the [equations and the choice of the parameters](docs/function-blocks.md#function-description): [Function blocks for Automation Studio](docs/function-blocks.md).

**Adding a library to a project**

1. Export it: *Linearization → Export linearization…* or *System Identification → Export model…*, format *Library for Automation Studio*, or *Controller design → Export PIDsisoM…*
2. Extract the zip file.
3. In the *Logical View* select the folder **Libraries**, double-click **Existing Library** and choose the extracted folder.

## Licence

Freeware, free of charge for personal and commercial use. The program must not be sold, rented or modified without the consent of the author. The source code is not provided. The program is provided "as is", without any warranty. Full text: [LICENSE](LICENSE).

© 2026 Jozef Hrbček

## Citation

If you use this software in your scientific work or publication, please include a reference to the author, for example:

> Hrbček, J. (2026). *Advanced Trace Analyzer* [Computer software]. https://github.com/jozoh-plc/advanced-trace-analyzer

## Related Libraries

- **[DMCsisoM](https://github.com/jozoh-plc/DMCsisoM)** – multi-instance SISO model predictive control. Advanced Trace Analyzer exports the step response for it.
- **[MPCmimo](https://github.com/jozoh-plc/MPCmimo)** – multi-instance MIMO model predictive control.
