# BERYX — 3D Navier–Stokes Computational Research

**Status:** exploratory computational research; numerical results are being documented and independently checked.

BERYX is an independent computational project investigating selected properties of three-dimensional incompressible fluid flow, with a particular focus on vortex stretching, strain–vorticity alignment, numerical convergence, and resolution sensitivity.

The project uses Fourier/spectral numerical methods in periodic domains and evaluates analytical benchmarks, conservation-budget diagnostics, and cross-resolution statistics.

> **Scientific scope:** This repository does not claim to solve the three-dimensional Navier–Stokes existence and smoothness problem. Finite-resolution simulations and numerical diagnostics cannot establish global regularity or prove singularity formation.

## Research questions

1. How accurately can the numerical implementation reproduce known analytical and numerical benchmarks?
2. How do kinetic energy, enstrophy, and vortex-stretching production evolve in the tested flows?
3. How does vorticity align with the eigenvectors of the rate-of-strain tensor?
4. Which alignment and production statistics remain stable as spatial resolution increases?
5. Which extreme-vorticity statistics remain resolution-sensitive?

## Current computational programme

The working notebook records 26 experiments, including:

- A two-dimensional Taylor–Green vortex benchmark and energy-dissipation checks.
- A two-dimensional nonlinear vorticity solver with spatial- and temporal-refinement tests.
- Three-dimensional incompressible velocity fields and vortex-stretching diagnostics.
- Three-dimensional temporal and spatial refinement studies.
- BKM-inspired finite-time diagnostic calculations.
- Strain-eigenvector alignment statistics, fixed-threshold and cumulative-tail comparisons.
- An algebraic audit of the vorticity-stretching identity.

The most recent cross-resolution analyses use saved velocity fields on (40^3), (48^3), and (56^3) grids. The current notebook reports that the measured directional alignment with the intermediate strain eigenvector becomes stronger in higher-vorticity regions and is similar across those three resolutions. The magnitudes and populations of the most extreme-vorticity regions remain resolution-sensitive.

These are observations for the particular finite-time flow and numerical setup tested. They should not be generalized to all 3D Navier–Stokes solutions.

## Repository map

- [Experiments](experiments/README.md) — experiment inventory and status.
- [Methodology](methodology/README.md) — equations, numerical approach, and validation principles.
- [Results](results/README.md) — current observations and limitations.
- [Data](data/README.md) — policy for publishing generated data and checkpoints.

## Reproducibility status

The working research notebook is maintained in Kaggle. Numerical logs and checkpoint files have been generated there. The source notebook, exact solver cells, dependency versions, and selected output files are still being curated for publication in this repository.

Until those files are committed, this repository should be treated as a project record and research summary, **not yet as a complete one-command reproduction package**.

No raw checkpoint archive is included at this stage. Large files will be reviewed for size, provenance, and usefulness before publication.

## Scientific and numerical limitations

- A finite grid cannot resolve arbitrarily small scales.
- Agreement between algebraically equivalent diagnostics checks implementation consistency, not the accuracy of the continuum solution.
- Agreement across (40^3), (48^3), and (56^3) grids is evidence about those tested resolutions only.
- Very high-vorticity bins contain relatively few grid points; spatial correlation means those points are not independent statistical samples.
- A finite-time BKM-inspired integral computed from sampled numerical data is not a proof of the mathematical BKM condition for an exact solution.
- The initial flow, domain, viscosity, time interval, dealiasing, and time-stepping method must be held fixed in a fair refinement comparison.

## Research status update

A dated, source-linked note records the public Navier–Stokes proof claims and the state of the prize discussion as checked on 21 December 2026: [2026-12-21 research note](research-notes/2026-12-21-navier-stokes-claims-and-prize-status.md). The note distinguishes forced from unforced claims, lists reproducibility questions, and does not treat an announcement as an accepted proof or prize award.

## Research notes

- [Claim Audit 01 — Forced versus unforced Navier–Stokes](research-notes/claim-audit-01-forced-vs-unforced.md) — equations, the four Clay alternatives, the role of smooth forcing, and reproducibility questions for the announced unforced claim.

## How to cite or discuss this project

For now, please cite the repository URL and identify the specific experiment, notebook version, grid resolution, and date of the result being discussed. A formal paper citation will be added only if a manuscript is prepared.

## Collaboration

Constructive criticism, reproducibility checks, and mathematically precise feedback are welcome. Please distinguish a numerical observation from a theorem or proof when discussing the results.
