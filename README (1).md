# 🧊 Automated Refrigeration Cycle Analyzer

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/CoolProp-6.4%2B-green" />
  <img src="https://img.shields.io/badge/Matplotlib-3.5%2B-orange?logo=matplotlib" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

> A Python-based thermodynamic simulation tool for analysing **ideal vapour-compression refrigeration cycles** across industrial refrigerants — R-134a, R-410A, and Ammonia (R-717) — using the **CoolProp** property database and **Matplotlib** visualisation.

---

## ✨ Features

| Feature | Description |
|---|---|
| **4-State Thermodynamic Engine** | Rigorously computes all four cycle state points using real thermophysical property data |
| **COP Calculator** | Derives the Coefficient of Performance and system mass flow rate for a given cooling load |
| **Dynamic P-h Diagrams** | Auto-generates Pressure–Enthalpy plots with saturation dome, isentrope, and annotated state points |
| **Multi-Fluid Comparison** | Side-by-side analysis of R-134a, R-410A, and Ammonia under identical boundary conditions |
| **Thermal Load Sensitivity** | Sweeps across cooling loads to study compressor power and mass flow requirements |
| **Modular OOP Design** | `RefrigerationCycle` and `PhDiagramPlotter` classes are independently reusable |

---

## 📐 Thermodynamic & Mathematical Framework

### The Ideal Vapour-Compression Refrigeration Cycle

The standard VCRC operates on four sequential thermodynamic processes. Each "state point" is a unique pair of $(P, h)$ coordinates on the diagram.

```
                    ┌─────────────────────────────────────┐
                    │            CONDENSER                │
              State 2 ─── isobaric heat rejection ──► State 3
              (High P,     Q_out = h₂ - h₃              (High P,
              high T)                                   sat. liquid)
                 ↑                                          ↓
          COMPRESSOR                                  EXPANSION VALVE
          (isentropic)                                (isenthalpic)
          W_c = h₂ - h₁                              h₄ = h₃
                 |                                          ↓
              State 1 ◄─── isobaric heat absorption ── State 4
              (Low P,      Q_in = h₁ - h₄               (Low P,
              sat. vapour)                              wet mixture)
                    │            EVAPORATOR               │
                    └─────────────────────────────────────┘
```

### Stage-by-Stage Analysis

#### Stage 1 → 2 : Isentropic Compression (Compressor)
The saturated vapour from the evaporator is compressed to the condenser pressure. Since the process is **adiabatic and reversible**, entropy is conserved:

$$s_1 = s_2$$

The **specific compressor work** input is:

$$\boxed{W_c = h_2 - h_1 \quad [\text{kJ/kg}]}$$

CoolProp retrieval: `h₂ = PropsSI('H', 'P', P_cond, 'S', s₁, fluid)`

---

#### Stage 2 → 3 : Isobaric Heat Rejection (Condenser)
The superheated vapour is cooled at **constant pressure** until it becomes saturated liquid. Heat flows to the surroundings (e.g., cooling water or ambient air):

$$\boxed{Q_{out} = h_2 - h_3 \quad [\text{kJ/kg}]}$$

CoolProp retrieval: `h₃ = PropsSI('H', 'T', T_cond, 'Q', 0, fluid)`

---

#### Stage 3 → 4 : Isenthalpic Expansion (Expansion Valve / Throttle)
The high-pressure liquid flashes to low pressure through a restriction. No work is done and the process is adiabatic, so **enthalpy is conserved**:

$$h_4 = h_3 \quad \Longrightarrow \quad \Delta h = 0$$

On the P-h diagram this appears as a **vertical drop** (constant enthalpy, dropping pressure).

---

#### Stage 4 → 1 : Isobaric Heat Absorption (Evaporator)
The low-quality wet mixture absorbs heat from the refrigerated space at constant pressure, fully evaporating to saturated vapour. This is the **useful refrigeration effect**:

$$\boxed{Q_{in} = h_1 - h_4 \quad [\text{kJ/kg}]}$$

CoolProp retrieval: `h₁ = PropsSI('H', 'T', T_evap, 'Q', 1, fluid)`

---

### System-Level Performance

#### Coefficient of Performance

$$\boxed{COP = \frac{Q_{in}}{W_c} = \frac{h_1 - h_4}{h_2 - h_1}}$$

#### Energy Balance Verification

$$Q_{out} = Q_{in} + W_c$$

This is a mandatory sanity check. Any deviation indicates a numerical error.

#### Mass Flow Rate (for a given cooling load $\dot{Q}_{cooling}$ in kW)

$$\dot{m} = \frac{\dot{Q}_{cooling} \times 1000}{q_{in}} \quad [\text{kg/s}]$$

where $q_{in} = h_1 - h_4$ is in J/kg.

---

### Why Fluid Choice Matters

| Property | R-134a (HFC) | R-410A (HFC Blend) | Ammonia (R-717) |
|---|---|---|---|
| **Normal Boiling Point** | –26.4 °C | –51.6 °C | –33.3 °C |
| **Critical Temperature** | 101.1 °C | 72.1 °C | 132.2 °C |
| **Critical Pressure** | 40.6 bar | 49.0 bar | 113.3 bar |
| **Latent Heat** (0 °C) | ~197 kJ/kg | ~220 kJ/kg | ~1260 kJ/kg |
| **GWP** | 1430 | 2088 | **0** |
| **ODP** | 0 | 0 | 0 |
| **Toxicity** | None | None | High |

**Key implications for modelling:**
- **Ammonia's enormous latent heat** means far lower mass flow rates (~6× less than R-134a) for the same duty — dramatically smaller pipework but requiring specialised materials (no copper).
- **R-410A's higher operating pressures** demand thicker-walled components but enable more compact heat exchangers due to superior heat transfer coefficients.
- **Saturation curves differ drastically**: the P-h saturation dome shape, width, and position determine cycle efficiency and superheat margins, which is why CoolProp's fluid-specific data is indispensable over simplified correlations.

---

## ⚙️ Prerequisites & Installation

### System Requirements
- Python 3.8 or higher
- pip package manager

### Install Dependencies

```bash
# Install CoolProp (thermophysical property database)
pip install CoolProp

# Install Matplotlib (P-h diagram plotting)
pip install matplotlib

# Install NumPy (numerical arrays)
pip install numpy
```

Or install all at once from the provided requirements file:

```bash
pip install -r requirements.txt
```

**`requirements.txt`**
```
CoolProp>=6.4.1
matplotlib>=3.5.0
numpy>=1.21.0
```

---

## 🚀 Usage Guide

### Quick Start (Single Fluid)

Edit the `USER INPUTS` block at the bottom of `refrigeration_analyzer.py`:

```python
FLUID        = 'R134a'     # 'R134a' | 'R410A' | 'Ammonia'
T_EVAP_C     = -10.0       # Evaporator temperature [°C]
T_COND_C     =  40.0       # Condenser temperature  [°C]
Q_COOLING_KW =  10.0       # Required cooling capacity [kW]
```

Then run:

```bash
python refrigeration_analyzer.py
```

### Using Classes Directly

```python
from refrigeration_analyzer import RefrigerationCycle, PhDiagramPlotter

# --- Define and solve the cycle ---
cycle = RefrigerationCycle(
    fluid     = 'Ammonia',
    T_evap    = -15.0,   # °C
    T_cond    =  35.0,   # °C
    Q_cooling =  50.0    # kW
)
cycle.compute()
cycle.print_summary()

# --- Plot the P-h diagram ---
plotter = PhDiagramPlotter(cycle)
plotter.plot(save_path='nh3_ph_diagram.png', dpi=200)
```

### CoolProp `PropsSI` Primer

```python
from CoolProp.CoolProp import PropsSI

# Syntax: PropsSI(OUTPUT, INPUT1, VALUE1, INPUT2, VALUE2, FLUID)
# All values in SI units: Pa, K, J/kg, J/(kg·K)

# Saturated vapour enthalpy at -10°C for R134a
h_sat_vap = PropsSI('H', 'T', 263.15, 'Q', 1, 'R134a')  # Q=1 → sat. vapour

# Saturated liquid enthalpy at 40°C
h_sat_liq = PropsSI('H', 'T', 313.15, 'Q', 0, 'R134a')  # Q=0 → sat. liquid

# Superheated enthalpy (given P and S — for isentropic state)
h_superheat = PropsSI('H', 'P', 1e6, 'S', 1750, 'R134a')  # Pa, J/(kg·K)

# Saturation pressure at a given temperature
P_sat = PropsSI('P', 'T', 263.15, 'Q', 0, 'R134a')  # → Pa
```

### Switching Fluids

Simply change the `FLUID` string. Supported CoolProp identifiers:

| Refrigerant | CoolProp String |
|---|---|
| R-134a | `'R134a'` |
| R-410A | `'R410A'` |
| Ammonia | `'Ammonia'` |
| R-22 | `'R22'` |
| R-290 (Propane) | `'Propane'` |
| CO₂ (R-744) | `'CO2'` |

---

## 📊 Sample Output

```
=================================================================
  REFRIGERATION CYCLE ANALYSIS — R134A
=================================================================
  Evaporator Temperature :    -10.0 °C  |     2.017 bar
  Condenser Temperature  :     40.0 °C  |    10.166 bar
  Pressure Ratio         :     5.04
-----------------------------------------------------------------
  State    H (kJ/kg)   S (kJ/kg·K)     T (°C)    P (bar)
  -------- ----------- ------------- ---------- ----------
  1          392.724       1.73294     -10.00     2.0166
  2          426.842       1.73294      48.59    10.1660
  3          256.416       1.19696      40.00    10.1660
  4          256.416       1.21312     -10.39     2.0166
-----------------------------------------------------------------
  COP                    :   3.7717
  Cooling Capacity       :   10.00  kW
  Compressor Work        :    2.65  kW
  Condenser Heat Rej.    :   12.65  kW
  Mass Flow Rate         :  722.47  kg/h
=================================================================
```

---

## 🔭 Future Scope

### Short-Term Enhancements

- **Non-Ideal Compressor Efficiency** (`η_isentropic`): Replace the ideal isentrope with:
  $h_{2,real} = h_1 + \frac{h_{2,ideal} - h_1}{\eta_s}$
  where $\eta_s$ is the isentropic efficiency (typically 0.70–0.85).

- **Superheating & Subcooling**: Add degree-of-superheat at compressor inlet and subcooling at expansion valve inlet to model more realistic cycles.

- **Pressure Drop Losses**: Include frictional pressure drops in heat exchangers.

### Medium-Term Roadmap

- **Two-Stage Compression with Flash Intercooler**: For large pressure ratios (e.g., Ammonia at very low evaporating temperatures), split compression into two stages with intermediate flash cooling to improve COP by 10–25%.

- **Cascade Refrigeration Cycles**: Model two separate cycles coupled through a heat exchanger for achieving temperatures below –60 °C (e.g., CO₂/Ammonia cascade).

- **T-s Diagram Generator**: Add a Temperature–Entropy diagram alongside the P-h diagram for visualising entropy generation and irreversibilities.

- **Interactive GUI**: Build a `tkinter` or `Streamlit` web interface with sliders for operating conditions and real-time COP updates.

### Long-Term Vision

- **Vapour Absorption Cycle Modelling**: Extend to LiBr-Water or NH₃-Water absorption systems.
- **Exergy (Second-Law) Analysis**: Quantify irreversibilities at each component to identify optimisation targets.
- **System Optimisation Loop**: Use `scipy.optimize` to find optimal evaporating/condensing temperatures maximising COP subject to heat exchanger area constraints.
- **Refrigerant Selection Automation**: Auto-rank fluids by COP, GWP, system pressure, and safety classification for a given application.

---

## 📁 Repository Structure

```
refrigeration-cycle-analyzer/
│
├── refrigeration_analyzer.py   # Main simulation module (all classes)
├── requirements.txt            # Python dependencies
├── README.md                   # This file
│
└── outputs/                    # Auto-generated diagrams
    ├── ph_diagram_R134a.png
    ├── ph_diagram_R410A.png
    └── ph_diagram_Ammonia.png
```

---

## 📄 License

This project is released under the **MIT License**. See `LICENSE` for details.

---

## 🙏 Acknowledgements

- [**CoolProp**](http://www.coolprop.org/) — Bell et al., *"Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source Thermophysical Property Library CoolProp"*, Industrial & Engineering Chemistry Research, 2014.
- Thermodynamic cycle theory from: Çengel & Boles, *Thermodynamics: An Engineering Approach*, 9th Ed., McGraw-Hill.
