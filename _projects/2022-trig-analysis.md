---
layout: project
title: Automobile Air-Conditioning System Analysis
description: Thermodynamic analysis of a vapor-compression refrigeration cycle and conversion from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Systems
featured: false
image: /assets/images/Graph_1.jpeg
imagealt: Vapor-compression refrigeration cycle and refrigerant property analysis
---

# Automobile Air-Conditioning System Analysis

## Project Overview

This project evaluates a vapor-compression refrigeration cycle using R-1234yf and compares its performance with the original R-134a system. The calculations use the supplied refrigerant property tables and the design conditions below.

### Design Requirements

| Requirement | Value |
|:--|--:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve process | Isenthalpic |

### System Assumptions

The cycle is steady state. Changes in kinetic and potential energy are negligible. State 1 is saturated vapor leaving the evaporator, state 3 is saturated liquid leaving the condenser, and throttling from state 3 to state 4 occurs at constant enthalpy. Pressure ratios use absolute pressures.

# 1. R-1234yf Pressure Calculations

The evaporator and condenser pressures are the saturation pressures at the specified temperatures. The pressure ratio is calculated with absolute pressure values.

![R-1234yf operating pressure calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_1.jpeg' | relative_url }})

| Location | Saturation temperature | Absolute pressure |
|:--|--:|--:|
| Evaporator, states 1 and 4 | 5 °C | 3.73075 bar abs |
| Condenser, states 2 and 3 | 50 °C | 13.023 bar abs |
| Compressor pressure ratio, P₂/P₁ | — | 3.49072 |

Calculation: pressure ratio = 13.023 bar abs ÷ 3.73075 bar abs = 3.49072.

# 2. R-1234yf State Calculations

The property values below are taken from the supplied R-1234yf saturation tables. The saturated vapor at state 1 is compressed to condenser pressure. State 2 is found at the condenser pressure and compressor discharge entropy, using the compressor-efficiency relation in Section 3. The condenser outlet is saturated liquid; the expansion valve preserves enthalpy.

![R-1234yf thermodynamic state calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_2.jpeg' | relative_url }})

## Saturated Properties Used

| Property | At 5 °C | At 50 °C |
|:--|--:|--:|
| Saturation pressure (bar abs) | 3.73075 | 13.023 |
| Saturated-liquid enthalpy, h_f (kJ/kg) | 206.51 | 269.85 |
| Saturated-vapor enthalpy, h_g (kJ/kg) | 366.52 | 391.98 |
| Saturated-liquid entropy, s_f (kJ/kg·K) | 1.2312 | 1.2371 |
| Saturated-vapor entropy, s_g (kJ/kg·K) | 1.5987 | 1.6092 |
| Saturated-liquid specific volume, v_f (m³/kg) | 0.00086178 | 0.00100969 |
| Saturated-vapor specific volume, v_g (m³/kg) | 0.048235 | 0.01318 |

## Property-Table Interpolation

For a property between two tabulated temperatures, use linear interpolation: property at T = lower value + [(T − lower temperature) ÷ (upper temperature − lower temperature)] × (upper value − lower value). For state 2, interpolate in the superheated table at 13.023 bar abs using the discharge entropy, then read the corresponding temperature, enthalpy, and specific volume. The supplied calculation records give T₂ = 53.13 °C, h₂ = 395.9433 kJ/kg, s₂ = 1.6215 kJ/kg·K, and v₂ = 0.013576 m³/kg.

| State | Pressure (bar abs) | Temperature or phase | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) | Specific volume (m³/kg) |
|:--:|--:|:--|--:|--:|--:|
| 1 | 3.73075 | 5 °C, saturated vapor | 366.520 | 1.5987 | 0.048235 |
| 2 | 13.023 | 53.13 °C, superheated vapor | 395.9433 | 1.6215 | 0.013576 |
| 3 | 13.023 | 50 °C, saturated liquid | 269.850 | 1.2371 | 0.00100969 |
| 4 | 3.73075 | Two-phase mixture | 269.850 | 1.2511 | 0.019614 |

# 3. R-1234yf System Performance Calculations

The refrigeration effect is h₁ − h₄ = 366.52 − 269.85 = 96.67 kJ/kg. The mass flow rate is the specified cooling capacity divided by the refrigeration effect. Compressor power is the refrigerant mass flow rate multiplied by the enthalpy rise across the compressor. Condenser heat rejection equals cooling capacity plus compressor power.

![R-1234yf system performance calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_3.jpeg' | relative_url }})

| Quantity | Calculation | R-1234yf result |
|:--|:--|--:|
| Refrigeration effect | h₁ − h₄ = 366.52 − 269.85 | 96.67 kJ/kg |
| Refrigerant mass flow rate | 6.50 kW ÷ 96.67 kJ/kg | 0.06724 kg/s |
| Compressor power | ṁ(h₂ − h₁) | 1.9784 kW |
| Cooling COP | 6.50 kW ÷ 1.9784 kW | 3.2855 |
| Condenser heat rejection | 6.50 kW + 1.9784 kW | 8.4784 kW |
| Compressor-inlet volume flow | ṁv₁ | 0.003243 m³/s (11.6758 m³/h) |

# 4. R-134a and R-1234yf Performance Comparison

The table compares the reported operating and performance quantities for both refrigerants. Percentage change is calculated relative to R-134a.

![Refrigerant performance comparison calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_4.jpeg' | relative_url }})

![Percentage-change calculations]({{ '/assets/images/Thermodynamics%20Portfolio%20Project_5.jpeg' | relative_url }})

| Performance quantity | R-134a | R-1234yf | Change from R-134a |
|:--|--:|--:|--:|
| Evaporator pressure (bar abs) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.26% |
| Compressor pressure ratio | 3.64 | 3.49072 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor-inlet volume flow (m³/h) | 10.19 | 11.6758 | +14.58% |

# 5. Engineering Discussion

At the stated operating conditions, the R-1234yf cycle requires a higher refrigerant mass flow rate and compressor-inlet volume flow to provide the same 6.50 kW cooling capacity. Its calculated compressor power is higher and its cooling COP is lower than the R-134a baseline. The pressure ratio is slightly lower, while condenser heat rejection is slightly higher.

Converting the system therefore requires checking refrigerant compatibility and safety requirements, and confirming that the compressor can provide the required mass flow and displacement. The metering device and heat exchangers should also be checked for the new refrigerant’s operating pressures and capacity. These calculations compare thermodynamic performance; they do not establish component suitability or certify a retrofit.

## Conclusion

The R-1234yf cycle meets the specified cooling load in the calculation, with a mass flow rate of 0.06724 kg/s, compressor power of 1.9784 kW, and cooling COP of 3.2855. A practical conversion depends on confirming component compatibility and capacity for R-1234yf.
