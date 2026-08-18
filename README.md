# Young's Double Slit Experiment - Lumerical FDTD Simulation

**Author:** Ali Mahdizadeh  
**Student ID:** 97334040  
**Course:** B.Sc. Optical and Laser Engineering

## Overview

This project simulates Young's double-slit experiment using Lumerical FDTD Solutions software. The simulation demonstrates the interference pattern produced when coherent light passes through two narrow slits.

## Theory

When light passes through two narrow slits, it diffracts and produces an interference pattern of bright and dark fringes on a screen. The condition for constructive interference (bright fringes) is:

```
d sin(θ) = mλ
```

where:
- `d` = slit separation
- `θ` = angle from central axis
- `m` = integer order of interference (m = 0, ±1, ±2, ...)
- `λ` = wavelength

The position of bright fringes on the screen is:

```
ym = mλD/d
```

where `D` is the distance from slits to screen.

## Simulation Setup

- **Method:** 2D FDTD (Finite-Difference Time-Domain)
- **Source:** Total-Field Scattered-Field (TFSF)
- **Barrier:** PEC (Perfect Electric Conductor) with etch slits
- **Monitors:**
  - Movie monitor (field propagation animation)
  - Two frequency-domain field profile monitors (near and far)

## Default Parameters

| Parameter | Value |
|-----------|-------|
| Wavelength range | 0.4 - 0.7 μm |
| Slit width | 0.5 μm |
| Slit separation | 4 μm |
| Barrier thickness | 0.2 μm |
| Simulation domain | 20 × 10 μm |

## Files

- `youngs_double_slit.fsp` - Main FDTD simulation file
- `parametric_sweep.lsf` - Parametric sweep script for varying λ, d, and slit width

## How to Run

1. Open Lumerical FDTD Solutions
2. Load `youngs_double_slit.fsp`
3. Click **Run** to start the simulation
4. After completion, right-click on monitors and select **Visualize** to view results

For parametric sweeps:
1. Open the script editor in Lumerical
2. Load and run `parametric_sweep.lsf`

## Results

The simulation produces:
- Interference patterns (bright and dark fringes)
- Field distribution plots at different distances from the slits
- Verification of the relationship: ym = mλD/d

## References

- Faradars.org
- Ostad-rahnama.com
- Optical Physics Lab Manual
