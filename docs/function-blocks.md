# Function blocks for Automation Studio

Detailed description of the blocks from the libraries exported by [Advanced Trace Analyzer](../README.md). The same description is in the program: *Help → User guide*.

## Overview

| Block | Library | Purpose |
|---|---|---|
| [`LINIsiso`](#linisiso) | `LINsiso` | linearization: inverse static characteristic, between the controller and the PLC output |
| [`LINFsiso`](#linfsiso) | `LINsiso` | direct static characteristic for a simulation of the process |
| [`PIDsisoM`](#pidsisom) | `PIDsisoM` | PID controller with setpoint weight, multi-instance |
| [`ProcessModel`](#processmodel) | `MDLsiso` | dynamic model of the process for a simulation without the real machine |

- The blocks are written in ST according to IEC 61131-3. The main program can be in any language: ST, IL, LD, FBD, SFC, Automation Basic, C or C++.
- The names LINIsiso, LINFsiso and ProcessModel are the default ones and can be changed in the export, the name PIDsisoM is fixed. The prefix of the constants is the name of the library in capital letters.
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

## PIDsisoM

PIDsisoM is a PID controller. The parameters Gain, IntegrationTime, DerivativeTime and FilterTime have the same meaning as in MTPIDParametersType. It takes the derivative of ActValue only, therefore u has no peak after a step of the setpoint, and the weight SetWeight reduces the overshoot. The response to a disturbance is the same as with a usual PID.

<img src="PIDsisoM_FB.png" width="520" alt="Function block PIDsisoM" />

### Interface

| I/O | Parameter | Data type | Description |
|---|---|---|---|
| IN | `Enable` | `BOOL` | TRUE = the block calculates, FALSE = all outputs are 0. |
| IN | `Parameter` | `PIDsisoM_Param_typ` | Parameters, taken over after Enable is switched on or on a rising edge of Update. |
| IN | `Update` | `BOOL` | Rising edge: take over new parameters without a jump of Out. |
| IN | `SetValue` | `LREAL` | Setpoint w. |
| IN | `ActValue` | `LREAL` | Controlled variable y. |
| IN | *`FeedForward`* | `LREAL` | Value added to the output. Optional. |
| IN | *`ManualMode`* | `BOOL` | TRUE = Out follows ManualValue. Optional. |
| IN | *`ManualValue`* | `LREAL` | Output in the manual mode. Optional. |
| OUT | `Active` | `BOOL` | The block is active and Out is valid. |
| OUT | `Error` | `BOOL` | Error, Out = 0. The cause is in StatusID. |
| OUT | `StatusID` | `DINT` | Status information, 0 = no error (see the table StatusID). |
| OUT | `UpdateDone` | `BOOL` | The new parameters were taken over, TRUE until Update = FALSE. |
| OUT | `Out` | `LREAL` | Manipulated variable u, MinOut to MaxOut. |
| OUT | *`OutLimited`* | `BOOL` | Out is at a limit. Optional. |
| OUT | *`ProportionalPart`* | `LREAL` | Proportional part. Optional. |
| OUT | *`IntegrationPart`* | `LREAL` | Integral part. Optional. |
| OUT | *`DerivativePart`* | `LREAL` | Derivative part. Optional. |

### PIDsisoM_Param_typ

| Parameter | Data type | Description |
|---|---|---|
| `Gain` | `LREAL` | Gain Kp, must not be 0. Its sign is the sign of the process gain. |
| `IntegrationTime` | `LREAL` | Integration time Ti [s], 0 = no integral part. |
| `DerivativeTime` | `LREAL` | Derivative time Td [s], 0 = no derivative part. |
| `FilterTime` | `LREAL` | Filter time constant of the derivative Tf [s], usually Td / 10. |
| `SetWeight` | `LREAL` | Setpoint weight 0 to 1, usually 0.8. 1 = no weighting, as in a usual PID. |
| `MinOut, MaxOut` | `LREAL` | Limits of Out, MinOut &lt; MaxOut. |
| `SampleTime` | `UDINT` | Cycle time of the task [µs], for example RTInfo_0.cycle_time. |

Equations, quantities and the choice of the parameters: [Function description](#function-description).

### Call syntax

ST

```iecst
PIDsisoM_0(Enable := TRUE, Parameter := PID_param, Update := ParUpdate, SetValue := SetValue, ActValue := ActY,
           ManualMode := ManualMode, ManualValue := ManualU);
OutU := PIDsisoM_0.Out;
```

C, C++

```c
PIDsisoM_0.Enable = 1;
PIDsisoM_0.Parameter = PID_param;
PIDsisoM_0.Update = ParUpdate;
PIDsisoM_0.SetValue = SetValue;
PIDsisoM_0.ActValue = ActY;
PIDsisoM_0.ManualMode = ManualMode;
PIDsisoM_0.ManualValue = ManualU;
PIDsisoM(&PIDsisoM_0);
OutU = PIDsisoM_0.Out;
```

### StatusID

| StatusID | Hex | Constant | Cause | Solution |
|---|---|---|---|---|
| `-1057963183` | `16#C0F0C351` | `PIDSISOM_ERR_SAMPLETIME` | SampleTime is 0. | Enter the cycle time of the task. |
| `-1057963182` | `16#C0F0C352` | `PIDSISOM_ERR_LIMITS` | MinOut is not less than MaxOut. | Correct the limits. |
| `-1057963181` | `16#C0F0C353` | `PIDSISOM_ERR_GAIN` | Gain is 0 or not a valid number. | Enter the gain. |
| `-1057963180` | `16#C0F0C354` | `PIDSISOM_ERR_TIME` | A time constant is negative or not a valid number. | Correct the time constants. |
| `-1057963179` | `16#C0F0C355` | `PIDSISOM_ERR_WEIGHT` | SetWeight is outside 0 to 1. | Enter 0 to 1. |
| `-1057963178` | `16#C0F0C356` | `PIDSISOM_ERR_NAN` | An input is NaN or Inf. | The block recovers by itself when the inputs are valid. Look for the cause in the measurement. |

The warning `PIDSISOM_WRN_…` has the same meaning, in hexadecimal it starts with 16#80F0. The new parameters were not taken over.

### Function description

The controller adds up three parts and FeedForward and limits the result. The proportional part uses the weight of the setpoint, the derivative part only the controlled variable, the integral part the whole control error.

<img src="PIDsisoM_diagram.png" width="900" alt="Block diagram of PIDsisoM" />

#### Equations

Transfer function form:

```math
U(s)=K_p\left[\,b\,W(s)-Y(s)+\frac{1}{T_i\,s}\left(W(s)-Y(s)\right)-\frac{T_d\,s}{1+T_f\,s}\,Y(s)\right]+U_{FF}(s)
```

Time domain form, <i>u<sub>D</sub></i> is the filtered derivative part:

```math
u(t)=K_p\left(b\,w(t)-y(t)\right)+\frac{K_p}{T_i}\int_0^t e(\tau)\,d\tau+u_D(t)+u_{FF}(t)+I(0),\qquad e(t)=w(t)-y(t)
```

```math
T_f\,\frac{du_D(t)}{dt}+u_D(t)=-K_p\,T_d\,\frac{dy(t)}{dt}
```

Limitation: MinOut ≤ <i>u</i> ≤ MaxOut. With <i>b</i> = 1 and the derivative of the error <i>e</i> instead of −<i>y</i> you get the standard PID controller as used by MTBasicsPID:

```math
G_C(s)=\frac{U(s)}{E(s)}=K_p\left(1+\frac{1}{T_i\,s}+\frac{T_d\,s}{1+T_f\,s}\right)
```

Both controllers have the same response to a disturbance (as long as u is not at a limit), the same stability and robustness. They differ only in the response to a change of <i>w</i>. Conversion from the gains of the parts: <i>T</i><sub>i</sub> = <i>K</i><sub>p</sub> / <i>K</i><sub>i</sub>, <i>T</i><sub>d</sub> = <i>K</i><sub>d</sub> / <i>K</i><sub>p</sub>.

#### Quantities

| Symbol | In the block | Unit | Meaning |
|---|---|---|---|
| <i>w</i> | `SetValue` | unit of y | setpoint |
| <i>y</i> | `ActValue` | unit of y | controlled variable, measured value |
| <i>e</i> | – | unit of y | control error <i>w</i> − <i>y</i> |
| <i>u</i> | `Out` | unit of u | manipulated variable, controller output |
| <i>u</i><sub>FF</sub> | `FeedForward` | unit of u | feedforward, or the working point of a P or PD controller |
| <i>K</i><sub>p</sub> | `Gain` | unit of u / unit of y | controller gain |
| <i>T</i><sub>i</sub> | `IntegrationTime` | s | integration time |
| <i>T</i><sub>d</sub> | `DerivativeTime` | s | derivative time |
| <i>T</i><sub>f</sub> | `FilterTime` | s | filter time constant of the derivative |
| <i>b</i> | `SetWeight` | – | weight of the setpoint in the proportional part |
| <i>T</i><sub>s</sub> | `SampleTime` | µs | cycle time of the task, in seconds in the equations |
| P, I, D | `ProportionalPart`<br>`IntegrationPart`<br>`DerivativePart` | unit of u | parts of the output, their sum with FeedForward is Out before the limitation |

#### Calculation in one cycle

The block uses the backward Euler method with the period <i>T</i><sub>s</sub>. In the cycle <i>k</i> it calculates:

```math
P(k)=K_p\left(b\,w(k)-y(k)\right)
```

```math
d(k)=\frac{T_f\,d(k-1)-\left(y(k)-y(k-1)\right)}{T_f+T_s},\qquad D(k)=K_p\,T_d\,d(k)
```

```math
I(k)=I(k-1)+\frac{K_p\,T_s}{T_i}\left(w(k)-y(k)\right)
```

```math
u(k)=P(k)+I(k)+D(k)+u_{FF}(k),\qquad u_{min}\le u(k)\le u_{max}
```

**Anti-windup:** if the increment of I moved the output beyond a limit, I grows only to the value at which the output is exactly at the limit. Away from the limit, I changes at once, therefore the controller leaves the limit without a delay:

```math
I(k)=u_{max}-P(k)-D(k)-u_{FF}(k)
```

The same applies to the lower limit. If the output is already beyond the limit because of the other parts, I does not change towards the limit.

**Without a jump:** if the controller has an I part, it is set in the manual mode and when the parameters are changed so that the output continues from the value <i>u</i><sub>0</sub>, which is ManualValue or the last Out:

```math
I(k)=u_0-P(k)-D(k)-u_{FF}(k)
```

**The first cycle** after Enable is switched on: D = 0 and I = <i>K</i><sub>p</sub>(1 − <i>b</i>)<i>w</i>, so the output starts as with a standard PID: <i>K</i><sub>p</sub>·<i>e</i> + FeedForward and the first increment of I. If the controller is to take over from a known value of u, switch it on in the manual mode.

**In the steady state** (<i>y</i> = <i>w</i>) P = −<i>K</i><sub>p</sub>(1 − <i>b</i>)<i>w</i>. With <i>b</i> &lt; 1, P is therefore not zero, the integral part makes up for it. This is correct.

#### Setpoint weight

<img src="PIDsisoM_weight.png" width="900" alt="Effect of the setpoint weight" />

Simulation of the block with the process 1.5 / ((0.5s + 1)(0.15s + 1)) and a dead time of 0.1 s, step of <i>w</i> from 0 to 50 at 0.5 s, disturbance +6.7 at the process input from 4 s. The parameters are from the example below. After the disturbance all three responses are the same.

| `SetWeight` | Overshoot | Settling ±2 % | Maximum of Out |
|---|---|---|---|
| 1.0 | 8.1 % | 1.83 s | 97 |
| 0.8 | 0.4 % | 0.87 s | 81 |
| 0.5 | 0 % | 1.90 s | 56 |

#### Choice of the parameters

The Controller design window calculates the parameters from the identified model. When tuning by hand, change only one parameter at a time:

| Parameter | When you increase it | Usual value |
|---|---|---|
| `Gain` | faster response and a smaller effect of a disturbance, but larger changes of u and lower robustness; too large a value makes the loop oscillate | from the design; negative if y falls when u rises |
| `IntegrationTime` | calmer response, but slower removal of the error after a disturbance | from the design; 0 = no integral part |
| `DerivativeTime` | better damping of a process of the 2nd order, but a larger effect of measurement noise on u | 0 for a process of the 1st order and with large noise |
| `FilterTime` | less noise in u, but a weaker effect of the derivative part | <i>T</i><sub>d</sub> / 10, not less than the cycle time |
| `SetWeight` | faster rise after a step of <i>w</i>, but a larger overshoot; no effect on a disturbance | 0.8 |
| `MinOut`, `MaxOut` | larger range of the manipulated variable | the real range of the actuator, so that the anti-windup works |

SampleTime must equal the real cycle time of the task. It is not a tuning parameter: with a wrong value all time constants are shifted.

| Controller type | `IntegrationTime` | `DerivativeTime` | Property |
|---|---|---|---|
| P | 0 | 0 | permanent offset, enter the working point through FeedForward |
| PI | &gt; 0 | 0 | no permanent offset, the most frequent choice |
| PD | 0 | &gt; 0 | permanent offset, better damping |
| PID | &gt; 0 | &gt; 0 | no permanent offset, faster with processes of the 2nd order |

#### Example with parameters

```iecst
PROGRAM _INIT
    RTInfo_0(enable := TRUE);
    PID_param.SampleTime := RTInfo_0.cycle_time;    (* us *)
    PID_param.Gain := 1.651;
    PID_param.IntegrationTime := 0.65;              (* s *)
    PID_param.DerivativeTime := 0.1154;             (* s *)
    PID_param.FilterTime := 0.01154;                (* s *)
    PID_param.SetWeight := 0.8;
    PID_param.MinOut := 0.0;
    PID_param.MaxOut := 100.0;
END_PROGRAM

PROGRAM _CYCLIC
    PIDsisoM_0(Enable := TRUE, Parameter := PID_param, Update := ParUpdate,
               SetValue := SetValue, ActValue := ActY);
    OutU := PIDsisoM_0.Out;
    IF PIDsisoM_0.UpdateDone THEN
        ParUpdate := FALSE;
    END_IF;
END_PROGRAM
```

During operation write new values to PID_param and set ParUpdate := TRUE. All of them are taken over at once in one cycle. RTInfo is from the library brsystem.

### Behaviour

- **Multi-instance:** all data are in the instance. Declare one for each controller and call it once per cycle.
- **Invalid parameters:** when switching on, Error = TRUE and Out = 0. When changing during operation, the block continues with the old ones and StatusID is the warning PIDSISOM_WRN_….
- **Change of the mode:** from manual to automatic it is without a jump. For the other direction write ManualValue := Out in the automatic mode.
- **IntegrationTime = 0:** P or PD controller. SetWeight is then 1 and a change of the mode or the parameters is not without a jump.
- **Anti-windup:** at a limit the integral part changes only away from it.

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
