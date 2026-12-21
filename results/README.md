# Current numerical observations

This page summarizes selected results reported by the working Kaggle notebook. All values are from finite-resolution numerical runs, not analytical theorems.

## Strain–vorticity alignment

Across the (40^3), (48^3), and (56^3) saved fields, the mean squared cosine between vorticity and the intermediate strain eigenvector increases with vorticity strength.

Experiment 24 used the same absolute-vorticity bands on each grid. Selected values were:

| Absolute vorticity band | (40^3) | (48^3) | (56^3) |
|---|---:|---:|---:|
| 1–2 | 0.446041 | 0.446324 | 0.447471 |
| 3–4 | 0.624129 | 0.626177 | 0.624294 |
| 5–6 | 0.849866 | 0.840932 | 0.841732 |
| 7–8 | 0.993036 | 0.992527 | 0.992519 |
| 8–8.5 | 0.997833 | 0.997272 | 0.996119 |

For comparison, the mean squared projection of a uniformly random direction onto any fixed unit direction in 3D is (1/3). The observed values in the stronger-vorticity bands are substantially above this reference. This comparison describes orientation statistics in these fields.

## Cumulative high-vorticity tail

Experiment 25 examined all points above each common absolute threshold. For the threshold (|\omega|\geq8.5), the notebook reported:

| Metric | (40^3) | (48^3) | (56^3) |
|---|---:|---:|---:|
| Number of points | 5 | 26 | 71 |
| Grid fraction | 0.007812% | 0.023510% | 0.040429% |
| Mean vorticity magnitude | 8.628117 | 8.889360 | 9.049649 |
| Mean squared middle alignment | 0.998630 | 0.997596 | 0.997285 |
| Mean total production | 117.257397 | 124.865320 | 126.187849 |
| Middle-direction production share | 99.9395% | 99.6469% | 99.4300% |

The directional alignment is similar across the tested grids, while the number of points and production magnitudes in the strongest tail change noticeably. The extreme tail is therefore not demonstrated to be resolution-converged. Spatially neighboring grid points are correlated, so the raw counts are not independent sample sizes.

## Stretching identity audit

Experiment 26 evaluated the identity

\[
\boldsymbol\omega^T(\nabla\mathbf u)\boldsymbol\omega
=\boldsymbol\omega^TS\boldsymbol\omega
=\sum_i\lambda_i(\mathbf e_i\cdot\boldsymbol\omega)^2.
\]

Reported relative (L^2) residuals across all grid points:

| Resolution | Direct vs symmetric strain | Symmetric strain vs eigen-decomposition |
|---|---:|---:|
| (40^3) | (1.1390\times10^{-16}) | (8.3612\times10^{-16}) |
| (48^3) | (1.1554\times10^{-16}) | (8.3243\times10^{-16}) |
| (56^3) | (1.1200\times10^{-16}) | (8.5261\times10^{-16}) |

Maximum reported divergence was between (1.11\times10^{-15}) and (1.33\times10^{-15}). These checks show agreement of the diagnostic formulas on the saved fields; they do not establish the accuracy of the underlying continuum solution.

## Overall interpretation

The current evidence supports a limited statement: in the particular simulated flow examined, stronger-vorticity regions show stronger alignment with the intermediate strain eigenvector, and this directional trend is similar across the tested (40^3), (48^3), and (56^3) resolutions.

The strongest-vorticity population and its production statistics remain resolution-sensitive. Further refinement, convergence analysis, solver/source publication, and independent reproduction are required. No claim is made that these experiments prove or disprove global smoothness of 3D Navier–Stokes solutions.
