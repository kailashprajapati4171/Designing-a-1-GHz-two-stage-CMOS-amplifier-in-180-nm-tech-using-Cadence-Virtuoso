# Design and Simulation Analysis of a Two-Stage CMOS Amplifier

**Institute:** Indian Institute of Technology Mandi  
**Designer:** Kailash (B24486)  
**Design Environment:** Cadence Virtuoso  
**Technology:** TCL 180 nm CMOS (as designated in the project report)

## Project Overview

Transistor-level design and simulation of a two-stage differential CMOS amplifier targeting a minimum voltage gain of 40 dB and a unity-gain bandwidth of 1 GHz at a 1.8 V supply.

## Design and Simulation Work

### 1. Amplifier Design
- NMOS differential input pair with PMOS active loads.
- Second-stage gain and differential output branches.
- Transistor sizing, multiplicity selection and bias network design.
- RC compensation branches (316.1 ohms and 1.92 pF).
- Simulation testbench with 1 pF output capacitors.

### 2. Nominal AC and Operating-Point Analysis

| Parameter | Simulated result |
|---|---:|
| Supply voltage | 1.8 V |
| Process corner | TT18 |
| Temperature | 27 °C |
| Maximum voltage gain | 57.9322 dB |
| Unity-gain bandwidth | 1.00006 GHz |
| Phase margin | 60.0046° |
| Tail current | 1.3337 mA |
| Average power | 25.8063 mW |

### 3. PVT Analysis
- Process corners: TT18, FF18, SS18, FS18 and SF18.
- Supply voltages: 1.62 V, 1.80 V and 1.98 V.
- Temperatures: 0, 27, 50, 75, 100 and 125 °C.
- Characterization of gain, unity-gain bandwidth, phase margin and average power across operating conditions.

### 4. Noise Analysis
- Simulation and evaluation of noise spectral density.

### 5. Monte Carlo Analysis

| Parameter | Mean | Reported three-sigma interval |
|---|---:|---:|
| Gain | 57.95 dB | 54.35–61.56 dB |
| UGBW | 1002.79 MHz | 947.60–1057.99 MHz |
| Phase margin | 60.44° | 55.52–65.35° |
| Average power | 25.73169 mW | 22.81519–28.64818 mW |

## Project Documentation

- `G21_Project_Report.pdf`: Complete technical report containing the transistor-level schematic, device sizing table, simulation testbench, nominal AC response, PVT characterization, noise analysis and Monte Carlo results.

## Results and Limitations

- The nominal gain and UGBW targets were achieved, with approximately 60° nominal phase margin.
- Gain remains above 40 dB across the plotted PVT conditions.
- UGBW falls below 1 GHz at several PVT conditions and within the reported Monte Carlo interval; further optimization is needed for robust bandwidth compliance.
- Results are schematic-level simulation results, not measured silicon performance. Layout, DRC, LVS and post-layout extraction are not established by the supplied report.
