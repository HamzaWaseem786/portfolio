---
layout: project
title: Automobile Air-Conditioning System Analysis
description: Thermodynamic analysis of a vapor-compression refrigeration cycle and conversion from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Systems
featured: true
image: /assets/images/Graph_1.jpeg
imagealt: Vapor-compression refrigeration cycle and refrigerant property analysis
---

# Automobile Air-Conditioning System Analysis

## Project Overview

Analyzed a conventional vapor-compression automobile air-conditioning system and evaluated its conversion from R-134a to R-1234yf. The objective was to maintain the same evaporator cooling capacity while operating at identical evaporator and condenser saturation temperatures.

The analysis involved determining refrigerant properties, calculating thermodynamic states, evaluating compressor performance, and quantifying the component changes required to accommodate the replacement refrigerant.

### Design Requirements

```text
| Parameter | Specified Value |
|:---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve | Isenthalpic |
```

### System Assumptions

- Steady-state operation.
- Negligible pressure losses throughout the system.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- Expansion valve operates at constant enthalpy.
- Negligible changes in kinetic and potential energy.

---

# 1. R-1234yf Operating Pressure Calculations

![Operating pressure calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_1.jpeg' | relative_url }})


image: /assets/images/Thermodynamics Portfolio Project_1.jpeg

---

# 2. R-1234yf Thermodynamic State Calculations

![Thermodynamic state calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_2.jpeg' | relative_url }})


## Saturated Property Table

The following properties were extracted from the supplied R-1234yf temperature table.

```text
| Property | 5°C | 50°C |
|:---|---:|---:|
| Saturation pressure (bar) | 3.73075 | 13.023 |
| Saturated liquid enthalpy, hf (kJ/kg) | 206.51 | 269.85 |
| Saturated vapor enthalpy, hg (kJ/kg) | 366.52 | 391.98 |
| Saturated liquid entropy, sf (kJ/kg·K) | 1.0234 | 1.2312 |
| Saturated vapor entropy, sg (kJ/kg·K) | 1.5987 | 1.6092 |
| Saturated liquid volume, vf (m³/kg) | 0.00086178 | 0.00100969 |
| Saturated vapor volume, vg (m³/kg) | 0.048235 | 0.01318 |
```

## State 1: Saturated Vapor at 5°C

At the compressor inlet, the refrigerant is saturated vapor.

From the property table:

\[
P_1=3.73075\text{ bar}
\]

\[
T_1=5^\circ C
\]

\[
h_1=366.52\text{ kJ/kg}
\]

\[
s_1=1.5987\text{ kJ/(kg K)}
\]

\[
v_1=0.048235\text{ m}^3/\text{kg}
\]

## State 2s: Isentropic Compressor Outlet

For isentropic compression:

\[
s_{2s}=s_1=1.5987
\]

At the condenser pressure, the saturated properties are:

\[
s_f=1.2312
\]

\[
s_g=1.6092
\]

Since:

\[
s_f<s_{2s}<s_g
\]

State 2s is inside the saturation dome.

### Calculate Quality

\[
x_{2s}=\frac{s_{2s}-s_f}{s_g-s_f}
\]

\[
x_{2s}=
\frac{1.5987-1.2312}{1.6092-1.2312}
\]

\[
\boxed{x_{2s}=0.97222}
\]

### Calculate Enthalpy

\[
h_{2s}=h_f+x_{2s}(h_g-h_f)
\]

\[
h_{2s}=269.85+0.97222(391.98-269.85)
\]

\[
\boxed{h_{2s}=388.5875\text{ kJ/kg}}
\]

## State 2: Actual Compressor Outlet

The compressor isentropic efficiency is:

\[
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
\]

Rearranging:

\[
h_2=h_1+\frac{h_{2s}-h_1}{\eta_c}
\]

Substituting:

\[
h_2=366.52+
\frac{388.5875-366.52}{0.75}
\]

\[
\boxed{h_2=395.9433\text{ kJ/kg}}
\]

Since the actual discharge enthalpy exceeds the saturated vapor enthalpy at the condenser pressure, state 2 is superheated.

### Superheated Temperature Interpolation

Using the 13-bar superheated-vapor table:

```text
| Temperature (°C) | Enthalpy (kJ/kg) |
|:---|---:|
| 50 | 392.0 |
| 55 | 398.3 |
```

Linear interpolation:

\[
T_2=50+
\frac{395.9433-392.0}{398.3-392.0}(55-50)
\]

\[
\boxed{T_2=53.13^\circ C}
\]

The specific volume and entropy are also interpolated using the 13-bar superheated table.

\[
v_2=0.0132+
\frac{53.1296-50}{5}(0.0138-0.0132)
\]

\[
\boxed{v_2=0.013576\text{ m}^3/\text{kg}}
\]

\[
s_2=1.609+
\frac{53.1296-50}{5}(1.629-1.609)
\]

\[
\boxed{s_2=1.6215\text{ kJ/(kg K)}}
\]

## State 3: Saturated Liquid at 50°C

At the condenser outlet:

\[
P_3=13.023\text{ bar}
\]

\[
T_3=50^\circ C
\]

\[
\boxed{h_3=269.85\text{ kJ/kg}}
\]

## State 4: Expansion Valve Outlet

The expansion valve is isenthalpic:

\[
h_4=h_3
\]

\[
\boxed{h_4=269.85\text{ kJ/kg}}
\]

### Calculate Quality

At 5°C:

\[
h_f=206.51,\qquad h_g=366.52
\]

\[
x_4=\frac{h_4-h_f}{h_g-h_f}
\]

\[
x_4=\frac{269.85-206.51}{366.52-206.51}
\]

\[
\boxed{x_4=0.39585}
\]

### Additional Mixture Properties

Entropy:

\[
s_4=s_f+x_4(s_g-s_f)
\]

\[
s_4=1.0234+0.39585(1.5987-1.0234)
\]

\[
\boxed{s_4=1.2511\text{ kJ/(kg K)}}
\]

Specific volume:

\[
v_4=v_f+x_4(v_g-v_f)
\]

\[
v_4=0.00086178+0.39585(0.048235-0.00086178)
\]

\[
\boxed{v_4=0.019614\text{ m}^3/\text{kg}}
\]

## Complete R-1234yf State Table

```text
| State | Description | P (bar) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|:---:|:---|---:|---:|---:|---:|---:|
| 1 | Saturated vapor | 3.73075 | 5.00 | 366.520 | 1.5987 | 0.048235 |
| 2s | Two-phase, isentropic | 13.023 | 50.00 | 388.588 | 1.5987 | 0.012842 |
| 2 | Superheated vapor | 13.023 | 53.13 | 395.943 | 1.6215 | 0.013576 |
| 3 | Saturated liquid | 13.023 | 50.00 | 269.850 | 1.2312 | 0.00100969 |
| 4 | Two-phase mixture | 3.73075 | — | 269.850 | 1.2511 | 0.019614 |
```

*State 2s is a saturated mixture at the condenser pressure. Its temperature is the saturation temperature. The 13-bar superheated table is used for state 2, with pressure approximated by the nearest tabulated pressure.*

---

# 3. R-1234yf System Performance Calculations

![System performance calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_3.jpeg' | relative_url }})


### 3.1 Refrigeration Effect

\[
q_e=h_1-h_4
\]

\[
q_e=366.52-269.85
\]

\[
\boxed{q_e=96.67\text{ kJ/kg}}
\]

### 3.2 Refrigerant Mass Flow Rate

\[
\dot m=\frac{\dot Q_e}{q_e}
\]

\[
\dot m=\frac{6.50}{96.67}
\]

\[
\boxed{\dot m=0.067239\text{ kg/s}}
\]

### 3.3 Compressor Power

\[
\dot W_c=\dot m(h_2-h_1)
\]

\[
\dot W_c=0.067239(395.9433-366.52)
\]

\[
\boxed{\dot W_c=1.9784\text{ kW}}
\]

### 3.4 Cooling Coefficient of Performance

\[
COP_R=\frac{\dot Q_e}{\dot W_c}
\]

\[
COP_R=\frac{6.50}{1.9784}
\]

\[
\boxed{COP_R=3.2855}
\]

### 3.5 Condenser Heat-Rejection Rate

\[
\dot Q_c=\dot Q_e+\dot W_c
\]

\[
\dot Q_c=6.50+1.9784
\]

\[
\boxed{\dot Q_c=8.4784\text{ kW}}
\]

### 3.6 Compressor Inlet Volumetric Flow Rate

\[
\dot V_1=\dot m v_1
\]

\[
\dot V_1=0.067239(0.048235)
\]

\[
\boxed{\dot V_1=0.00324328\text{ m}^3/\text{s}}
\]

Converting to m³/h:

\[
\dot V_1=0.00324328(3600)
\]

\[
\boxed{\dot V_1=11.6758\text{ m}^3/\text{h}}
\]

## R-1234yf Performance Summary

```text
| Performance Parameter | R-1234yf Result |
|:---|---:|
| Refrigeration effect (kJ/kg) | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.067239 |
| Compressor power (kW) | 1.9784 |
| Cooling COP | 3.2855 |
| Condenser heat rejection (kW) | 8.4784 |
| Compressor inlet volume flow (m³/h) | 11.6758 |
```

---

# 4. R-134a and R-1234yf Performance Comparison

![Refrigerant performance comparison]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_4.jpeg' | relative_url }})


The following table compares the calculated R-1234yf performance with the supplied R-134a baseline.

```text
| Performance Parameter | R-134a | R-1234yf |
|:---|---:|---:|
| Evaporator pressure (bar abs) | 3.626 | 3.73075 |
| Condenser pressure (bar abs) | 13.189 | 13.023 |
| Compressor pressure ratio | 3.64 | 3.49072 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.067239 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.9433 |
| Compressor power (kW) | 1.79 | 1.9784 |
| Cooling COP | 3.63 | 3.2855 |
| Condenser heat rejection (kW) | 8.29 | 8.4784 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.6758 |
```

## Percentage Changes

![Effects of changing refrigerants]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_5.jpeg' | relative_url }})

Percentage change is calculated using:

\[
\%\Delta=
\frac{\text{New Value}-\text{Original Value}}
{\text{Original Value}}\times100
\]

```text
| Parameter | Percentage Change |
|:---|---:|
| Refrigerant mass flow rate | +33.65% |
| Compressor inlet volumetric flow | +14.58% |
| Required compressor displacement | +14.58% |
| Compressor power | +10.53% |
| Cooling COP | -9.49% |
| Condenser heat rejection | +2.27% |
| Evaporator pressure | +2.89% |
| Condenser pressure | -1.26% |
| Compressor pressure ratio | -4.10% |
```

## Compressor Displacement Comparison

The compressor volumetric flow rate is:

\[
\dot V_1=\eta_v V_dN
\]

Assuming identical volumetric efficiency and compressor speed:

\[
\frac{V_{d,yf}}{V_{d,134a}}
=
\frac{\dot V_{1,yf}}{\dot V_{1,134a}}
\]

Substituting:

\[
\frac{V_{d,yf}}{V_{d,134a}}
=
\frac{11.6758}{10.19}
\]

\[
\boxed{\frac{V_{d,yf}}{V_{d,134a}}=1.1458}
\]

Therefore, the compressor displacement must increase by approximately:

\[
\boxed{14.58\%}
\]

to maintain the same cooling capacity at identical compressor speed and volumetric efficiency.

---

# 5. Engineering Discussion

## Effects of Changing Refrigerants

Changing from R-134a to R-1234yf significantly affects the operating characteristics of the automobile air-conditioning system, even though the required cooling capacity and saturation temperatures remain unchanged.

The refrigeration effect decreases from 129.20 kJ/kg for R-134a to 96.67 kJ/kg for R-1234yf. As a result, the replacement system requires approximately 33.65% more refrigerant mass flow to maintain the same evaporator cooling capacity.

The compressor inlet volumetric flow rate also increases by approximately 14.58%. Assuming the same compressor speed and volumetric efficiency, the compressor displacement must increase by approximately 14.58% to accommodate the additional refrigerant volume. Compressor power increases by 10.53%, while the cooling COP decreases by 9.49%, indicating a reduction in thermodynamic performance under the specified operating conditions.

The condenser must also reject approximately 2.27% more heat. Additionally, the evaporator pressure increases by 2.89%, while the condenser pressure decreases by 1.26%. These changes demonstrate that refrigerant conversion affects both the operating pressures and the required capacities of system components.

The expansion valve must also be recalibrated or redesigned to account for the different pressure and enthalpy characteristics of R-1234yf. It must regulate refrigerant flow appropriately to maintain the required evaporator conditions and cooling capacity.

Overall, converting to R-1234yf requires consideration of compressor displacement, compressor power, expansion valve operation, and condenser capacity rather than simply replacing the refrigerant.

---

# 6. Governing Equations

The following equations were used throughout the analysis.

**Refrigeration effect**

\[
q_e=h_1-h_4=h_1-h_3
\]

**Mass flow rate**

\[
\dot m=\frac{\dot Q_e}{q_e}
\]

**Isentropic compression**

\[
s_{2s}=s_1,\qquad P_{2s}=P_2
\]

**Compressor isentropic efficiency**

\[
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
\]

**Compressor power**

\[
\dot W_c=\dot m(h_2-h_1)
\]

**Cooling COP**

\[
COP_R=\frac{\dot Q_e}{\dot W_c}
\]

**Condenser heat rejection**

\[
\dot Q_c=\dot Q_e+\dot W_c
\]

**Volumetric flow rate**

\[
\dot V_1=\dot m v_1
\]

**Compressor pressure ratio**

\[
r_p=\frac{P_2}{P_1}
\]

**Expansion valve**

\[
h_4=h_3
\]

**Two-phase quality**

\[
x=\frac{h-h_f}{h_g-h_f}
\]

**Compressor displacement relationship**

\[
\dot V_1=\eta_v V_dN
\]

---


# 7. Conclusions

The conversion from R-134a to R-1234yf maintains the required 6.50 kW cooling capacity and the specified evaporator and condenser temperatures, but requires changes to accommodate the different refrigerant properties.

The most significant results are:

- 33.65% increase in refrigerant mass flow rate.
- 14.58% increase in required compressor displacement.
- 10.53% increase in compressor power.
- 9.49% decrease in cooling COP.
- 2.27% increase in condenser heat rejection.

The analysis demonstrates the importance of refrigerant properties in determining compressor sizing, expansion valve operation, and overall refrigeration system performance.

