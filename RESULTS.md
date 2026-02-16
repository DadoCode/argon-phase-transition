# Analysis Results Summary

## Overview

This document summarizes the key results from analyzing Argon's liquid-vapor phase transition using molecular simulation data.

## Critical Point Parameters

| Parameter | Value | Uncertainty |
|-----------|-------|-------------|
| Critical Temperature (Tc) | 156.0 K | ± 0.19 K |
| Critical Density (ρc) | 7.9 atoms/nm³ | ± 0.03 atoms/nm³ |

## Fitted Densities by Temperature

| Temperature (K) | Liquid Density (atoms/nm³) | Vapor Density (atoms/nm³) |
|-----------------|---------------------------|--------------------------|
| 70 | 22.37 ± 0.03 | 0.00 ± 0.03 |
| 80 | 21.58 ± 0.04 | 0.02 ± 0.03 |
| 90 | 20.71 ± 0.04 | 0.09 ± 0.04 |
| 100 | 19.78 ± 0.04 | 0.16 ± 0.03 |
| 110 | 18.84 ± 0.05 | 0.44 ± 0.04 |
| 120 | 17.59 ± 0.05 | 0.69 ± 0.04 |
| 130 | 16.48 ± 0.07 | 1.30 ± 0.07 |
| 140 | 15.05 ± 0.07 | 2.09 ± 0.07 |
| 150 | 12.87 ± 0.08 | 3.43 ± 0.09 |

## Key Observations

### Phase Behavior
- **Liquid phase**: High density (~22 atoms/nm³ at 70K) that decreases with temperature
- **Vapor phase**: Low density (~0 atoms/nm³ at 70K) that increases with temperature
- **Interface**: Clear distinction between phases at low temperatures
- **Critical region**: Phases converge near 156K where distinction disappears

### Statistical Quality
- Used Poisson statistics for error estimation: σ = √(N/V_bin)
- Weighted least-squares fitting improved accuracy
- Uncertainties increase at higher temperatures due to interface broadening

### Model Validation
- Results compared favorably with NIST experimental data
- Trends consistent: liquid density decreases, vapor density increases
- Small deviations likely due to simulation approximations

## Scaling Law Fit

The coexistence curve was fitted to:

```
ρ± = ρc + a|T - Tc| ± b|T - Tc|^β
```

Where:
- **β = 0.3258** (universal scaling exponent, fixed)
- **a = 0.838** (amplitude parameter)
- **b = 2.531** (asymmetry parameter)

## Mathematical Model Used

Density profile function:
```
ρ(z) = ρ_V + (ρ_L - ρ_V)/2 × [tanh((z-c1)/w) - tanh((z-c2)/w)]
```

Parameters fitted at each temperature:
- **ρ_L**: Liquid density
- **ρ_V**: Vapor density  
- **c1, c2**: Interface positions
- **w**: Interface width

## Validation Against NIST Data

Comparison with NIST Chemistry WebBook shows:
- ✓ Correct density magnitude order
- ✓ Proper temperature dependence trends
- ✓ Reasonable approach to critical point
- ✓ Agreement within expected simulation uncertainties

## Visualization Highlights

The analysis includes:
1. **3D scatter plot** - Shows spatial atom distribution in periodic cell
2. **Density histograms** - 9 temperatures with fitted profiles
3. **Coexistence curve** - Liquid and vapor branches vs temperature
4. **Critical point plot** - Both data and scaling law fit

## Technical Notes

### Data Processing
- Bin volume: 0.467 nm³ (50 bins across 30 nm z-direction)
- Simulation box: 8.80675 × 8.80675 × 30.0 nm
- Number of atoms: 20,133 per configuration
- Periodic boundary conditions in all directions

### Fitting Strategy
- Initial guesses crucial for convergence
- Liquid density: ~20 atoms/nm³
- Vapor density: ~0.1 atoms/nm³
- Interface positions and width estimated from histogram

### Challenges Overcome
- Handling sparse vapor phase data (low atom counts)
- Proper histogram normalization to number density
- Simultaneous two-branch fitting for critical point
- Error propagation through optimization
