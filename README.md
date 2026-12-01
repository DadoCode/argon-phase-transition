# Argon Liquid–Vapour Phase Transition Analysis

A scientific-computing project analysing the liquid–vapour coexistence behaviour of argon from molecular simulation data using density profiling, nonlinear curve fitting and critical-point estimation.

---

## Project Overview

The project analyses molecular simulation configurations of argon across nine temperatures from 70 K to 150 K.

Atomic position data are converted into one-dimensional density profiles across the simulation cell. Hyperbolic-tangent models are fitted to these profiles to estimate the liquid and vapour densities at each temperature.

The resulting coexistence data are then fitted using a critical-scaling relationship to estimate the critical temperature and critical density of argon.

Results are compared with reference data from the NIST Chemistry WebBook.

---

## Methodology

### Pipeline at a glance

```mermaid
flowchart LR
    A["Simulation configurations<br/>70 K to 150 K"] --> B["Bin atoms into<br/>density profiles"]
    B --> C["Fit tanh interface model<br/>(SciPy, per temperature)"]
    C --> D["Liquid and vapour<br/>densities"]
    D --> E["Coexistence curve"]
    E --> F["Critical-scaling fit"]
    F --> G["Tc, critical density, beta"]
    G --> H["Compare with reference data"]
```

### 1. Molecular Simulation Data

The dataset contains argon configurations at:

- 70 K
- 80 K
- 90 K
- 100 K
- 110 K
- 120 K
- 130 K
- 140 K
- 150 K

Each configuration contains atomic-position data from a molecular simulation cell.

### 2. Density Profile Construction

Atomic coordinates are grouped into spatial bins to construct density profiles across the simulation cell.

The profiles distinguish the higher-density liquid region from the lower-density vapour region and capture the transition across the liquid–vapour interfaces.

### 3. Interface Model

The density profiles are represented using a hyperbolic-tangent model:

    ρ(z) = ρV + (ρL - ρV)/2 × [tanh((z-c1)/w) - tanh((z-c2)/w)]

where:

- `ρL` is the liquid density
- `ρV` is the vapour density
- `c1` and `c2` describe the interface locations
- `w` represents the interfacial width

Nonlinear fitting is performed using SciPy.

### 4. Critical-Point Estimation

The fitted liquid and vapour densities are used to construct the coexistence curve.

The critical region is modelled using:

    ρ± = ρc + a|T - Tc| ± b|T - Tc|^β

with the scaling exponent fixed at:

    β = 0.3258

The fit is used to estimate the critical temperature and critical density.

### 5. Reference Comparison

The simulation-derived coexistence behaviour is compared against argon saturation-property data from the NIST Chemistry WebBook.

---

## Results

The analysis produced the following critical-point estimates:

| Property | Estimated Value |
|---|---:|
| Critical Temperature | 156.0 ± 0.19 K |
| Critical Density | 7.9 ± 0.03 atoms/nm³ |
| Scaling Exponent | β = 0.3258 |

The liquid density decreases with increasing temperature while the vapour density increases, with the two branches converging as the system approaches the critical region.

---

### Figures

**A density profile across the simulation cell.** The liquid slab is the plateau in the middle, with vapour on either side.

![Density profile](images/plot_01.png)

**Fitted profiles at all nine temperatures.** Points are binned simulation data with error bars; lines are the hyperbolic-tangent fit. The fitted liquid and vapour densities are printed on each panel.

![Fitted density profiles](images/plot_03.png)

**Coexistence curve and critical point.** The branches are fitted with the critical-scaling relationship, and the star marks the estimated critical point (T = 156.0 K, density = 7.9 atoms/nm³).

![Coexistence curve and critical point](images/plot_05.png)

---

## Technologies

- Python
- NumPy
- pandas
- SciPy
- Matplotlib
- Plotly
- Jupyter Notebook

---

## Project Structure

    argon-phase-transition/
    ├── data/
    │   ├── conf.70.dat
    │   ├── conf.80.dat
    │   ├── conf.90.dat
    │   ├── conf.100.dat
    │   ├── conf.110.dat
    │   ├── conf.120.dat
    │   ├── conf.130.dat
    │   ├── conf.140.dat
    │   ├── conf.150.dat
    │   └── NSITdata.csv
    ├── notebooks/
    │   └── argon_coexistence_analysis.ipynb
    ├── RESULTS.md
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Running the Project

Clone the repository:

    git clone https://github.com/DadoCode/argon-phase-transition.git
    cd argon-phase-transition

Install the dependencies:

    pip install -r requirements.txt

Launch the notebook:

    jupyter notebook notebooks/argon_coexistence_analysis.ipynb

---

## Key Skills Demonstrated

- Scientific data analysis
- Molecular simulation data processing
- Statistical modelling
- Nonlinear curve fitting
- Weighted least-squares fitting
- Uncertainty quantification
- Critical-point estimation
- Numerical analysis
- Scientific visualisation
- Model validation against reference data

---

## Data

The repository contains molecular simulation configuration files for temperatures between 70 K and 150 K.

Reference thermodynamic data are based on saturation-property information from the NIST Chemistry WebBook.

---

## Limitations and Future Work

The critical-point estimate is derived from the available simulation temperatures and the selected scaling model.

Potential extensions include:

- Simulating additional temperatures closer to the critical region
- Investigating sensitivity to histogram binning and fitting assumptions
- Calculating radial distribution functions
- Estimating surface tension from simulation results
- Extending the workflow to other noble gases

---

## References

- NIST Chemistry WebBook — Argon fluid properties
- Molecular simulation data analysed in this repository
