# Mutual Inhibition Model

This repository contains the RMarkdown notebook and supporting code for a project simulating mutual inhibition in a simple neural network. The model explores how reciprocal inhibitory coupling between neurons can generate switching, competition, and bistable activity.

---

## Report  
**File:** `mutual-inhibition.Rmd`  
Covers:
- Concept of mutual inhibition and winner-take-all dynamics  
- Derivation of coupled differential equations  
- Simulation of activity over time under varying input conditions  
- Phase-plane and nullcline analysis  
- Parameter sensitivity (gain, inhibition strength, adaptation, etc.)  
- Visualisation of stable/unstable states and switching behaviour  

Render the report with:
```r
rmarkdown::render("mutual-inhibition.Rmd")
```

---

## Code Overview
All code written in **R** within the RMarkdown notebook.

| Section | Description | Key Function(s) |
|----------|--------------|-----------------|
| Model Setup | Defines coupled inhibitory equations | `mutual_inhibition()` |
| Simulation | Numerical integration (ODE) | `deSolve::ode()` |
| Analysis | Phase-plane and stability analysis | `plot_nullclines()`, `simulate_dynamics()` |
| Visualisation | Plots trajectories, time courses | `ggplot2`-based plotting functions |

Dependencies:
```r
install.packages(c("deSolve", "ggplot2", "reshape2"))
```

---

## Summary
The notebook demonstrates how simple inhibitory interactions can give rise to emergent competition, oscillation, or bistability, forming a foundational motif for models of decision-making and central pattern generation (CPG) dynamics.

