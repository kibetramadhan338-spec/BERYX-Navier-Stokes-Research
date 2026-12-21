# Methodology and mathematical definitions

This document records the mathematical quantities and numerical checks used in the BERYX working experiments. Exact solver source and environment lockfiles are still being prepared for publication.

## Governing equations

For an incompressible Newtonian fluid with constant kinematic viscosity (\nu), the 3D Navier–Stokes equations are

\[
\partial_t\mathbf u +(\mathbf u\cdot\nabla)\mathbf u
=-\nabla p+\nu\Delta\mathbf u,
\qquad \nabla\cdot\mathbf u=0.
\]

The vorticity is (\boldsymbol\omega=\nabla\times\mathbf u\). Its evolution is

\[
\partial_t\boldsymbol\omega +(\mathbf u\cdot\nabla)\boldsymbol\omega
=(\boldsymbol\omega\cdot\nabla)\mathbf u
+\nu\Delta\boldsymbol\omega.
\]

## Strain tensor and stretching

Let (A=\nabla\mathbf u), with components (A_{ij}=\partial_j u_i). The symmetric rate-of-strain tensor is

\[
S=\tfrac12(A+A^T).
\]

The local vortex-stretching/enstrophy-production term is

\[
P=\boldsymbol\omega^T A\boldsymbol\omega
=\boldsymbol\omega^T S\boldsymbol\omega.
\]

The antisymmetric part of (A) contributes zero to this quadratic form. If the real symmetric matrix (S) has orthonormal eigenvectors (\mathbf e_i) and ordered eigenvalues (\lambda_1\leq\lambda_2\leq\lambda_3), then

\[
P=\sum_{i=1}^{3}\lambda_i
(\mathbf e_i\cdot\boldsymbol\omega)^2.
\]

For an incompressible field, (\operatorname{tr}(S)=\nabla\cdot\mathbf u=0).

## Numerical approach recorded in the working notebook

The project uses periodic Fourier/spectral representations. The 3D evolution experiments recorded in the research log use a spectral velocity formulation with incompressibility projection, two-thirds dealiasing, and fourth-order Runge–Kutta time integration. The working 3D setup used in the reported refinement sequence includes viscosity (\nu=0.001) and an integration interval ending at (t=1).

These details are a summary of the current notebook history. The exact solver implementation, initial Fourier coefficients, timestep policy, and environment details must be published before an independent researcher can reproduce the runs exactly.

## Validation layers

1. **Analytical benchmark:** compare a known solution and derived quantities to the numerical implementation.
2. **Conservation and budget checks:** evaluate kinetic-energy and enstrophy balances, including the effects of finite time sampling.
3. **Incompressibility:** monitor (\|\nabla\cdot\mathbf u\|_\infty).
4. **Temporal refinement:** reduce the timestep while holding the grid and initial condition fixed.
5. **Spatial refinement:** increase grid resolution while holding the physical problem and numerical method fixed.
6. **Diagnostic identity checks:** calculate stretching from the full velocity gradient, from the symmetric strain tensor, and from the strain eigen-decomposition.
7. **Statistical robustness:** compare percentile groups, fixed absolute thresholds, and cumulative tails.

## Interpretation cautions

- A small divergence residual is a numerical constraint check; it is not a proof that all discretization errors are small.
- Algebraic identity agreement validates the diagnostic calculations, not the continuum accuracy of a simulated solution.
- Grid refinement must compare the same physical initial-value problem. Initial data must be represented consistently across grids.
- Percentile bins have resolution-dependent absolute thresholds; fixed-threshold bins answer a different question.
- Cumulative threshold sets overlap and must not be treated as independent samples.
- Extreme-tail point counts are small and spatially correlated.
- A sampled finite-time integral of maximum vorticity is not itself a rigorous Beale–Kato–Majda regularity proof.
