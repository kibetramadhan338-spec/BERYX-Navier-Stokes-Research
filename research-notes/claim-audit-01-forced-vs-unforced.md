# Claim Audit 01 — Forced versus unforced Navier–Stokes

**Research date:** 21 December 2026  
**Status:** literature study and reproducibility audit; not an independent verification of either proposed proof.

## 1. The equation and the difference

The incompressible three-dimensional Navier–Stokes equations with an external force are

\[
\partial_t u+(u\cdot\nabla)u
=-\nabla p+\nu\Delta u+f,
\qquad \nabla\cdot u=0,
\]

where:
- \(u(x,t)\) is velocity;
- \(p(x,t)\) is pressure (with density absorbed into its definition);
- \(\nu>0\) is viscosity;
- \(f(x,t)\) is external force per unit mass.

The **unforced** equation is the special case \(f\equiv0\):

\[
\partial_t u+(u\cdot\nabla)u
=-\nabla p+\nu\Delta u,
\qquad \nabla\cdot u=0.
\]

The distinction is mathematical, not just descriptive. In the forced equation, the force is an additional function that must satisfy the conditions of the problem. In the unforced equation, there is no forcing function to choose: the acceleration, nonlinear transport, pressure and viscosity must balance exactly by themselves.

## 2. What the four Clay alternatives ask

Charles Fefferman's official problem description gives four possible statements. Proving any one of them would resolve the stated alternative in the formulation.

| Alternative | Domain | Force | Requested conclusion |
|---|---|---|---|
| A | \(\mathbb R^3\) | \(f=0\) | Every admissible smooth divergence-free initial velocity has a global smooth solution with bounded energy. |
| B | Periodic 3D torus | \(f=0\) | The periodic unforced counterpart has a global smooth solution. |
| C | \(\mathbb R^3\) | Some admissible smooth force | There exist admissible smooth data and force for which no global smooth bounded-energy solution exists. |
| D | Periodic 3D torus | Some admissible smooth periodic force | The periodic forced counterpart breaks down. |

The forced alternatives are not permission to use an arbitrary singular or rough forcing. Fefferman imposes strong regularity and decay requirements on the force. The unforced alternatives A and B are stronger in a different direction: they ask for global regularity for every admissible initial velocity with no external input.

Official source: Charles L. Fefferman, *Existence and Smoothness of the Navier–Stokes Equation*, Clay Mathematics Institute:
https://www.claymath.org/wp-content/uploads/2022/06/navierstokes.pdf

## 3. Why the designed force is a nontrivial construction

Rearrange the forced equation:

\[
f=\partial_t u+(u\cdot\nabla)u
-\nu\Delta u+\nabla p.
\]

This identity gives a useful way to understand the construction strategy discussed by Thomas Y. Hou in SIAM News. One starts with a carefully designed divergence-free velocity and pressure, then defines the force as the residual in the momentum equation.

That does **not** automatically solve the forced problem. A velocity field that becomes singular will generally make this residual singular too. The hard part is arranging precise cancellations so that:
- the velocity develops the claimed singular behaviour;
- the force extends as a fixed \(C^\infty\) function of space and time through and beyond the singular time;
- all the required spatial, temporal and mixed derivatives have the necessary bounds;
- the other hypotheses of the chosen Clay alternative are also satisfied.

The construction is therefore not simply “put an infinite force into the equation.” The claimed force is specially engineered, but it must remain in the prescribed smoothness class. A finite-grid residual check cannot prove smoothness of every derivative.

SIAM News commentary by Thomas Y. Hou (2 November 2026):
https://www.siam.org/publications/siam-news/articles/openai-s-navier-stokes-construction-what-c-infty-forcing-changes/

OpenAI's 8 September 2026 announcement and paper:
https://openai.com/index/navier-stokes-solution/

OpenAI says its proposed construction starts from rest, uses a smooth external force, and claims finite-time singularity with bounded kinetic energy. Hou's SIAM commentary explains that, if correct, this addresses alternatives C and D, not the unforced alternatives A and B. Hou explicitly says his article is commentary, not an independent verification.

## 4. Why removing the force changes the proof

For an unforced blow-up construction, the desired flow must satisfy

\[
\partial_t u+(u\cdot\nabla)u
-\nu\Delta u+\nabla p=0
\]

exactly. There is no residual that can be retained as a forcing term.

This removes a degree of freedom. A proposed profile must solve the nonlinear viscous equation, satisfy incompressibility and pressure compatibility, and be connected to admissible smooth initial data. The proof must rule out smooth continuation at a finite time.

The Alpöge–Buckmaster paper dated 20 November 2026 claims such an unforced construction. Its abstract states that it produces smooth divergence-free initial data on \(\mathbb R^3\) and on the torus, with finite-time blow-up. The paper's outline has two major stages:

1. **Profile-to-blow-up theorem.** An exact backward discretely self-similar solution (possibly combined with a fixed spatial isometry) implies finite-time blow-up for solutions arising from smooth data.
2. **Certificate-to-profile theorem.** A rigorously checked approximate profile satisfying explicit inequalities is used to obtain an exact profile.

The paper says the profile is discretely self-similar: it repeats after a fixed shift in logarithmic time, together with a corresponding spatial rescaling and possibly an isometry. This is different from simply observing a high-vorticity structure in a finite-resolution simulation.

Authors' repository, paper and Lean 4 formalization:
https://github.com/tristanbuckmaster/navier-stokes

Authors' paper (20 November 2026) in that repository:
https://github.com/tristanbuckmaster/navier-stokes/blob/main/paper/finite-time-blow-up-navier-stokes.pdf

Terence Tao's 20 November 2026 first commentary says the strategy is broadly clear—numerical construction of an approximate discretely self-similar profile followed by rigorous perturbation theory—but that more work was needed for a polished, professionally written proof:
https://terrytao.wordpress.com/2026/11/

## 5. What Lean verifies, and what it does not automatically verify

A Lean formalization can check that a theorem follows from its stated definitions, hypotheses, and proof terms, subject to the trusted foundations and any axioms used.

It does not automatically verify numerical evidence that is not represented inside the formal development.

The Alpöge–Buckmaster repository README, as inspected on 21 December 2026, says:
- the Lean package accompanies the paper;
- the formalization contains no certificate data;
- the certificate named in the paper is not in the repository;
- the separate rigorous interval-arithmetic computation (128-bit Arb/FLINT) checking the certificate is also not in the repository;
- the patched Lean package had not been rebuilt when that repository snapshot was assembled.

These are current reproducibility gaps in the public release, not proof that the mathematical claim is false. The claim should be reassessed if the authors release the certificate, checker, build evidence, or subsequent revisions.

## 6. Status discipline

As checked on 21 December 2026:
- OpenAI has publicly claimed a forced blow-up construction.
- Alpöge and Buckmaster have publicly claimed an unforced blow-up construction.
- The Clay Navier–Stokes problem page is still labelled **Active**.
- Clay's 11 September statement says it was contemplating the announcement that the problem had apparently been settled and that its evaluation process would be deliberately unhurried.

Clay status:
https://www.claymath.org/millennium/Navier-Stokes-Equation/

Clay announcement:
https://www.claymath.org/news/navier-stokes-announcement/

This note does not state that either claim has been accepted by Clay or that a Millennium Prize has been awarded. A public announcement, a preprint, a Lean formalization, independent reproduction, broad mathematical acceptance, and an official prize decision are different milestones.

## 7. What this means for BERYX

BERYX's existing Experiments 01–26 are finite-time numerical investigations of particular flows. They do not verify either construction described above and do not establish global regularity or singularity formation.

The comparison changes how we should describe our next steps:

- Keep the computational track focused on validating our solver and identifying which numerical observations survive refinement.
- Start a separate mathematical track for reading the unforced paper's profile-to-blow-up theorem and certificate-to-profile theorem.
- Keep numerical exploration distinct from rigorous interval arithmetic and formal proof.
- Do not claim a result that our calculations do not establish.

## 8. Next reading questions

1. What is a discretely self-similar solution, and why is it natural near a candidate singular time?
2. What exactly is the profile equation in the paper's self-similar variables?
3. What is the certificate: which unknown approximate profile, finite-dimensional data, inequalities, and error bounds does it encode?
4. Which certificate checks are formalized in Lean, and which are checked by the external interval-arithmetic program?
5. What stability/perturbation argument converts the profile into blow-up from smooth initial data?

These are the next questions for a careful, source-based reading of the unforced claim.
