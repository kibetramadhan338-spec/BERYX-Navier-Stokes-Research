# Experiment log

The working Kaggle notebook currently records experiments numbered 01–26. This file is an index of the work as recorded in the project logs. The corresponding source cells and selected data products will be added to this repository after they are checked and curated.

## Experiments 01–06: two-dimensional validation

- **01 — Taylor–Green benchmark:** compare the numerical field and kinetic energy with the known analytical solution.
- **02 — Energy dissipation identity:** check the viscous energy-dissipation relation.
- **03 — Independent 2D solver:** Fourier-vorticity/streamfunction evolution of the Taylor–Green field.
- **04 — Nonlinear vortex interaction:** evolve a nontrivial 2D vorticity field.
- **05 — Spatial refinement:** compare (32^2), (64^2), and (128^2) grids for the selected 2D flow.
- **06 — Temporal refinement:** estimate the observed time-integration order for the selected 2D flow.

## Experiments 07–14: three-dimensional evolution and refinement

- **07 — Instantaneous vortex stretching:** evaluate stretching production and viscous enstrophy dissipation for a periodic incompressible 3D field.
- **08 — 3D evolution:** evolve the field and monitor energy, enstrophy, stretching, dissipation, and divergence.
- **09 — 3D numerical convergence:** compare spatial resolutions and time steps over a finite interval.
- **10 — BKM-inspired diagnostics:** monitor maximum vorticity and a sampled finite-time vorticity integral.
- **11 — Resolution validation:** compare (24^3), (32^3), and (40^3) diagnostics on the selected interval.
- **12 — Temporal convergence at (40^3):** compare time-step refinements.
- **13 — (48^3) evolution:** extend the selected 3D initial-value problem to the study endpoint.
- **14 — (56^3) evolution:** further extend the spatial-resolution study.

## Experiments 15–21: spectral and strain-geometry diagnostics

- **15 — Oversampled spectral diagnostics:** compare native and oversampled vorticity maxima and spectral-tail measures.
- **16 — Common spherical wavenumber spectrum:** compare common low-wavenumber energy and enstrophy.
- **17 — Common Fourier cube:** compare shared Fourier coefficients and reconstructed fields.
- **18 — Vorticity frequency decomposition:** separate lower- and higher-frequency contributions to selected vorticity measurements.
- **19 — Cutoff sensitivity:** test how the frequency decomposition changes with the chosen cutoff.
- **20 — Strain–vorticity alignment:** measure alignment and stretching contributions at intense-vorticity locations and in the top percentile.
- **21 — Strain eigenvector decomposition:** resolve stretching into minimum, intermediate, and maximum strain-eigenvector contributions.

## Experiments 22–26: statistical and identity audits

- **22 — Statistical strain–vorticity alignment:** group grid points by vorticity-strength percentile on (40^3), (48^3), and (56^3) fields.
- **23 — Cross-resolution audit:** quantify the spread of alignment and production statistics between resolutions.
- **24 — Fixed-threshold vorticity audit:** compare identical absolute-vorticity bands across resolutions.
- **25 — Cumulative vorticity-tail audit:** compare statistics above common absolute-vorticity thresholds.
- **26 — Stretching identity audit:** compare direct velocity-gradient, symmetric-strain, and strain-eigendecomposition calculations.

## Important interpretation rule

These experiments describe one selected numerical setup and finite-time flow. They do not establish a theorem about all incompressible 3D Navier–Stokes solutions. Exact source code, initial conditions, parameter files, and output files must accompany any claim intended to be independently reproduced.
