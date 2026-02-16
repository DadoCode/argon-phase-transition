# Argon Liquid-Vapor Phase Transition Analysis

A Python data science project analyzing the liquid-vapor coexistence curve of Argon using molecular simulation data and advanced statistical modeling.

**Built with:** Python, NumPy, SciPy, Matplotlib, Plotly

## About This Project

I built this project to learn Python for scientific data analysis. It explores phase transition behavior of Argon atoms near the critical point using molecular dynamics simulation data. The analysis includes:

- Density profile modeling across liquid-vapor interfaces
- Histogram normalization and statistical analysis
- Nonlinear curve fitting with uncertainty quantification
- Critical point determination using scaling laws
- Data visualization and comparison with NIST reference data

## Project Motivation

I wanted to learn Python for data science and scientific computing, so I challenged myself with a real-world physics problem: determining the critical point of a substance from simulation data. This required:

- Processing and normalizing large datasets
- Implementing mathematical models from equations
- Fitting curves to noisy data with proper error handling
- Validating results against experimental databases

The project combines physics, statistics, and programming - perfect for learning how data science works in scientific contexts.

## Key Features

- **Data Processing**: Handles 20,133 Argon atom positions across 9 temperatures (70-150K)
- **Statistical Modeling**: Implements hyperbolic tangent density profiles
- **Curve Fitting**: Uses `scipy.optimize.curve_fit` with weighted least-squares
- **Visualization**: 3D scatter plots, histograms, and coexistence curves
- **Validation**: Comparison with NIST Chemistry WebBook experimental data

## Technologies Used

- **Python 3.x**
- **NumPy** - Array operations and numerical computing
- **Pandas** - Data manipulation and CSV handling
- **Matplotlib** - 2D plotting and visualization
- **Plotly** - Interactive 3D scatter plots
- **SciPy** - Nonlinear optimization and curve fitting

## Project Structure

```
argon-phase-transition/
├── notebooks/
│   └── argon_coexistence_analysis.ipynb    # Main analysis notebook
├── data/
│   ├── conf.70.dat through conf.150.dat    # Atomic position data
│   └── NSITdata.csv                         # NIST reference data
├── requirements.txt
├── README.md
└── LICENSE
```

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/argon-phase-transition.git
cd argon-phase-transition

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook notebooks/argon_coexistence_analysis.ipynb
```

## Results

### Key Findings

| Property | Value |
|----------|-------|
| **Critical Temperature** | 156.0 ± 0.19 K |
| **Critical Density** | 7.9 ± 0.03 atoms/nm³ |
| **Scaling Exponent** | β = 0.3258 (fixed) |

### My Analysis Workflow

1. **Data Exploration** - Visualized 20,133 Argon atoms in 3D to understand phase structure
2. **Preprocessing** - Computed normalized density histograms (atoms/nm³)
3. **Model Implementation** - Coded hyperbolic tangent density profile from equations
4. **Curve Fitting** - Applied weighted nonlinear optimization with proper uncertainties
5. **Validation** - Compared outputs against NIST reference database
6. **Critical Point** - Extracted from simultaneous liquid-vapor branch fitting

## What I Learned

This project helped me develop skills in:

### Python Programming
- Working with large datasets (>1.5M data points)
- NumPy array operations and vectorization
- Writing custom mathematical functions
- Object-oriented thinking for data structures

### Data Science
- Statistical analysis and uncertainty quantification
- Nonlinear curve fitting with SciPy
- Error propagation through covariance matrices
- Weighted regression techniques

### Visualization
- Creating interactive 3D plots with Plotly
- Multi-subplot layouts with Matplotlib
- Publication-quality scientific figures
- Choosing appropriate visualization types

### Scientific Computing
- Implementing mathematical models in code
- Numerical optimization strategies
- Validating results against reference data
- Understanding physical phase transitions

## Mathematical Model

The density profile is modeled as:

```
ρ(z) = ρ_V + (ρ_L - ρ_V)/2 * [tanh((z-c1)/w) - tanh((z-c2)/w)]
```

Critical point scaling law:

```
ρ± = ρ_c + a|T - T_c| ± b|T - T_c|^β
```

Where β = 0.3258 is the universal scaling exponent for density.

## Data Sources

- **Simulation Data**: Molecular dynamics at 8.80675 × 8.80675 × 30.0 nm periodic cell
- **Validation Data**: [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/fluid/) saturation properties

## Validation

Results compared against NIST experimental data show:
- Consistent trends in liquid density decrease with temperature
- Vapor density increase approaching critical point
- Agreement within simulation uncertainty bounds

## Ideas for Future Expansion

Things I'd like to add when I have more time:
- Interactive web dashboard with Plotly Dash
- Automated NIST data fetching via API
- Extend analysis to other noble gases (Neon, Krypton, Xenon)
- Add radial distribution function calculations
- Surface tension computation from density profiles

## Citation

If you use this code, please cite:

```bibtex
@misc{Abadi2025Argon,
  author = {Mohamad Abadi},
  title = {Argon Liquid-Vapor Phase Transition Analysis},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/yourusername/argon-phase-transition}
}
```

## References

1. NIST Chemistry WebBook - Argon Fluid Properties
2. Statistical mechanics of phase transitions
3. Molecular dynamics simulation techniques

## License

MIT License - see LICENSE file for details

---

*A data science project to learn Python, NumPy, and scientific computing*
