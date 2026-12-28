# Function blocks for Automation Studio

Detailed description of the blocks from the libraries exported by [Advanced Trace Analyzer](../README.md). The same description is in the program: *Help → User guide*.

## Overview

| Block | Library | Purpose |
|---|---|---|
| [`LINIsiso`](#linisiso) | `LINsiso` | linearization: inverse static characteristic, between the controller and the PLC output |
| [`LINFsiso`](#linfsiso) | `LINsiso` | direct static characteristic for a simulation of the process |
| [`ProcessModel`](#processmodel) | `MDLsiso` | dynamic model of the process for a simulation without the real machine |

- The blocks are written in ST according to IEC 61131-3. The main program can be in any language: ST, IL, LD, FBD, SFC, Automation Basic, C or C++.
- The names LINIsiso, LINFsiso and ProcessModel are the default ones and can be changed in the export. The prefix of the constants is the name of the library in capital letters.
- Colours in the pictures: orange = basic parameters and commands, gray = variables read and written in every cycle, white = extended functions. Optional parameters are in italics.

## LINIsiso

LINIsiso compensates the nonlinearity of the process in the steady state, for example of a motor with a dead zone. The input is the controller output, i.e. the demanded steady-state y. The output is the real input of the process that reaches it. The controller then sees a process with a static gain of about 1.

<img src="LINIsiso_FB.png" width="520" alt="Function block LINIsiso" />

### Interface

| I/O | Parameter | Data type | Description |
|---|---|---|---|
| IN | `Enable` | `BOOL` | TRUE = the block calculates, FALSE = all outputs are 0. |
| IN | `In` | `LREAL` | Controller output = demanded steady-state y. |
| IN | *`ExtrapolEnable`* | `BOOL` | In outside the table: FALSE = Out holds the last value, TRUE = Out continues linearly. Optional. |
| IN | *`BypassEnable`* | `BOOL` | TRUE = Out equals In, the table is not used. Optional. |
| OUT | `Active` | `BOOL` | The block is active and Out is valid. |
| OUT | `Error` | `BOOL` | Error, Out = 0. The cause is in StatusID. |
| OUT | `StatusID` | `DINT` | Status information, 0 = no error (see the table StatusID). |
| OUT | `Out` | `LREAL` | Real input of the process, for example PWM in %. |
| OUT | *`LimitExceed`* | `BOOL` | In is outside the table, Out is limited or extrapolated. Optional. |

### Call syntax

ST

```iecst
LINIsiso_0(Enable := NOT StopActive, In := OutU, ExtrapolEnable := FALSE, BypassEnable := FALSE);
PwmU := LINIsiso_0.Out;
```

C, C++

```c
LINIsiso_0.Enable = !StopActive;
LINIsiso_0.In = OutU;
LINIsiso_0.ExtrapolEnable = 0;
LINIsiso_0.BypassEnable = 0;
LINIsiso(&LINIsiso_0);
PwmU = LINIsiso_0.Out;
```

### StatusID

| StatusID | Hex | Constant | Cause | Solution |
|---|---|---|---|---|
| `-1058012183` | `16#C0F003E9` | `LINSISO_ERR_TABLE` | The table is not sorted in ascending order or does not start with linY = 0. | Correct the table in the .fun file or export the library again. |
| `-1058012181` | `16#C0F003EB` | `LINSISO_ERR_NODES` | Invalid number of nodes nPos or nNeg. | The number must be 0 or 2 up to the size of the array, at least one direction must have nodes. |
| `-1058004096` | `16#C0F02380` | `LINSISO_ERR_NAN` | The input In is NaN or Inf. | The error disappears when In is valid again. Look for the cause in the controller. |

### Behaviour

- **Standstill:** switch Enable off. Even a small In gives the edge of the dead zone at the output.
- **Around zero:** for |In| &lt; vEps, Out rises linearly from 0 to the value from the table, so the passage through the dead zone is smooth.
- **Error:** Out = 0. Stop the controller and the identification in this case, otherwise the integral part winds up.
- **BypassEnable:** In then has the units of Out. Switch it only at standstill with the controller off, otherwise Out jumps. It is intended for measuring the characteristic in manual mode.
- **Limits of the controller** (OutMin, OutMax) must be in the units of In and inside the range of the table. The range is in the comment of the block.
- If only one direction was measured, the other one gives Out = 0 and LimitExceed = TRUE. The tables are initial values in the .fun file and are checked once after Enable is switched on. After changing them switch Enable off and on.

## LINFsiso

LINFsiso calculates in the opposite direction to LINIsiso: it gives the steady-state y for the real input of the process. It has the same tables, so inside the table the two blocks cancel each other out (for |In| ≥ vEps). It is intended for a simulation, not for the control of the real process.

<img src="LINFsiso_FB.png" width="520" alt="Function block LINFsiso" />

### Interface

| I/O | Parameter | Data type | Description |
|---|---|---|---|
| IN | `Enable` | `BOOL` | TRUE = the block calculates, FALSE = all outputs are 0. |
| IN | `In` | `LREAL` | Real input of the process, for example PWM in %. |
| IN | *`ExtrapolEnable`* | `BOOL` | In outside the table: FALSE = Out holds the last value, TRUE = Out continues linearly. Optional. |
| OUT | `Active` | `BOOL` | The block is active and Out is valid. |
| OUT | `Error` | `BOOL` | Error, Out = 0. The cause is in StatusID. |
| OUT | `StatusID` | `DINT` | Status information, 0 = no error (see the table StatusID). |
| OUT | `Out` | `LREAL` | Steady-state y. |
| OUT | *`LimitExceed`* | `BOOL` | In is outside the table, Out is limited or extrapolated. Optional. |

### Call syntax

ST

```iecst
LINFsiso_0(Enable := TRUE, In := PwmU, ExtrapolEnable := FALSE);
SimV := LINFsiso_0.Out;
```

C, C++

```c
LINFsiso_0.Enable = 1;
LINFsiso_0.In = PwmU;
LINFsiso_0.ExtrapolEnable = 0;
LINFsiso(&LINFsiso_0);
SimV = LINFsiso_0.Out;
```

### StatusID

| StatusID | Hex | Constant | Cause | Solution |
|---|---|---|---|---|
| `-1058012183` | `16#C0F003E9` | `LINSISO_ERR_TABLE` | The table is not sorted in ascending order or does not start with linY = 0. | Correct the table in the .fun file or export the library again. |
| `-1058012181` | `16#C0F003EB` | `LINSISO_ERR_NODES` | Invalid number of nodes nPos or nNeg. | The number must be 0 or 2 up to the size of the array, at least one direction must have nodes. |
| `-1058004096` | `16#C0F02380` | `LINSISO_ERR_NAN` | The input In is NaN or Inf. | The error disappears when In is valid again. Look for the cause in the controller. |

### Behaviour

- **Dead zone:** until |In| exceeds its edge, Out = 0.
- **Dynamics:** the block has none, Out changes at once. Connect ProcessModel after it.
- If only one direction was measured, the other one gives Out = 0 and LimitExceed = TRUE. The tables are initial values in the .fun file and are checked once after Enable is switched on. After changing them switch Enable off and on.
- **Manual change of the table:** each block has its own copy, change it in both LINIsiso and LINFsiso.

## ProcessModel

ProcessModel simulates the process according to the identified model: it calculates y from u with a difference equation including the dead time. A controller can thus be tested without the real machine.

<img src="ProcessModel_FB.png" width="520" alt="Function block ProcessModel" />

### Interface

| I/O | Parameter | Data type | Description |
|---|---|---|---|
| IN | `u` | `LREAL` | Process input. |
| IN | *`Reset`* | `BOOL` | TRUE = steady state for the actual u. With an integrating model y starts from y0. Optional. |
| OUT | `y` | `LREAL` | Process output. |
| OUT | `Error` | `BOOL` | u is NaN or Inf, the model continues with the last valid value. |

### Call syntax

ST

```iecst
ProcessModel_0(u := ManualU, Reset := ModelReset);
Yout := ProcessModel_0.y;
```

C, C++

```c
ProcessModel_0.u = ManualU;
ProcessModel_0.Reset = ModelReset;
ProcessModel(&ProcessModel_0);
Yout = ProcessModel_0.y;
```

### Behaviour

- **Period:** call the block in every cycle of a task with the period Ts given in the comment of the block. With another period the dynamics is wrong.
- **No Enable:** the block calculates whenever it is called and stands still when it is not called.
- **The first call** does the same as Reset.
- **Quick test:** it is enough to call `ProcessModel_0();` and to change `ProcessModel_0.u` and `.Reset` in the Watch window.
- **The coefficients** b, f and y0 can be changed in the Watch window, Reset returns the exported values.

## Example

A controller with linearization that can be switched between the real and the simulated process. ProcessModel must be identified from the linearized input, i.e. with a gain of about 1.

`Variables.var`

```iecst
VAR
    LINIsiso_0 : LINIsiso;          (* linearization *)
    LINFsiso_0 : LINFsiso;          (* simulation: static characteristic *)
    ProcessModel_0 : ProcessModel;  (* simulation: dynamics *)
    OutU : LREAL;                   (* output of the controller *)
    PwmU : LREAL;                   (* output of the linearization *)
    PwmOut : LREAL;                 (* value written to the real actuator *)
    ActY : LREAL;                   (* controlled variable *)
    MeasuredY : LREAL;              (* scaled value from the sensor *)
    StopActive : BOOL;              (* TRUE = standstill *)
    SimActive : BOOL;               (* TRUE = simulation instead of the real process *)
    ModelReset : BOOL;              (* TRUE = model in the steady state *)
END_VAR
```

`Main.st`

```iecst
(* 1. controller: calculates OutU from the set value and ActY *)

(* 2. linearization *)
LINIsiso_0(Enable := NOT StopActive, In := OutU, ExtrapolEnable := FALSE, BypassEnable := FALSE);
PwmU := LINIsiso_0.Out;         (* 0 at standstill and in case of an error *)

(* 3. simulated or real process *)
IF SimActive THEN
    LINFsiso_0(Enable := TRUE, In := PwmU, ExtrapolEnable := FALSE);
    ProcessModel_0(u := LINFsiso_0.Out, Reset := ModelReset);
    ActY := ProcessModel_0.y;
    PwmOut := 0.0;              (* the real actuator stands still *)
ELSE
    ActY := MeasuredY;
    PwmOut := PwmU;
END_IF;
```

During a simulation 0 is written to the real actuator, otherwise it would move without feedback. `LINIsiso_0.Error` should be used in the controller in the next cycle: switch it to manual mode with the output 0.
