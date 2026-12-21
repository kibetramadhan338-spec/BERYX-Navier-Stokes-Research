# Research note — Navier–Stokes claims and prize status

**Research date:** 21 December 2026  
**Purpose:** record the public claims and their scope without treating an announcement as an accepted theorem or prize award.

## 1. Why this note exists

The research landscape changed substantially during 2026. Public claims of finite-time singularity formation have been announced for both forced and unforced three-dimensional Navier–Stokes equations. BERYX records these claims as research context. It does not endorse or independently verify them.

## 2. The forced claim announced by OpenAI

On 8 September 2026, OpenAI announced an analytical proof and Lean formalization claiming finite-time singularity formation for 3D incompressible Navier–Stokes with a specially constructed smooth external force. OpenAI states that the construction begins from rest, keeps kinetic energy bounded, and establishes alternatives (C) and (D) in the Clay formulation.

Primary sources:

- OpenAI announcement: https://openai.com/index/navier-stokes-solution/
- OpenAI paper: https://cdn.openai.com/pdf/32d9f210-8b73-45e0-91bc-82a30aef8a9a/navier-stokes.pdf
- OpenAI Lean formalization: https://github.com/openai/NavierStokesAndEuler

OpenAI stated that it did not intend to claim the Millennium Prize for this result.

## 3. Forced and unforced alternatives are different

The November 2026 SIAM News commentary by Thomas Y. Hou explains that alternatives (A) and (B) concern global smoothness without external forcing, while alternatives (C) and (D) permit breakdown under specified forcing conditions. The commentary says that, if correct, the OpenAI construction addresses (C) and (D), not the unforced questions (A) and (B).

The article explicitly describes itself as commentary rather than an independent verification of the OpenAI proof. It also explains a central technical issue: the force is designed together with the candidate flow, and the proof must establish that the resulting force extends smoothly through and beyond the singular time.

Source: https://www.siam.org/publications/siam-news/articles/openai-s-navier-stokes-construction-what-c-infty-forcing-changes/

## 4. The unforced claim announced in November

On 20 November 2026, Levent Alpöge and Tristan Buckmaster made public a paper claiming finite-time blow-up for unforced 3D Navier–Stokes, accompanied by a Lean 4 formalization.

- Authors' repository: https://github.com/tristanbuckmaster/navier-stokes
- Terence Tao's 20 November commentary: https://terrytao.wordpress.com/tag/tristan-buckmaster/

Tao describes the broad strategy as technically human-readable and broadly clear, while noting that more work is needed to produce a professionally written proof.

The authors' repository README states that:
- the paper is a 79-page version dated 20 November 2026;
- a Lean package accompanies the paper;
- the formalization contains no numerical certificate data;
- the certificate and the interval-arithmetic computation used to verify it are not included in the repository;
- the patched package had not been rebuilt when that repository snapshot was assembled.

These are important reproducibility points, not proof that the claim is false. The missing certificate and computation mean an independent reproduction of that part cannot yet be performed from the repository contents alone.

## 5. What Clay currently says

The Clay Mathematics Institute's Navier–Stokes page currently labels the problem **Active**:

https://www.claymath.org/millennium/navier-stokes-equation/

On 11 September 2026, Clay said it was contemplating the announcement that the problem had apparently been settled and that the evaluation process would be deliberately unhurried:

https://www.claymath.org/news/navier-stokes-announcement/

Clay's prize rules say that before a proposed solution can be considered:
1. it must be published in a qualifying outlet;
2. at least two years must have passed after publication; and
3. it must have received general acceptance in the global mathematics community.

Clay does not accept direct submissions of proposed solutions.

Rules: https://www.claymath.org/millennium-problems/rules/

**Status recorded here as of 21 December 2026:** public claims exist; Clay's problem page still labels Navier–Stokes Active; this note does not claim that a prize has been awarded or that any claim has completed the acceptance process.

## 6. What BERYX's existing simulations can and cannot say

BERYX Experiments 01–26 contain analytical benchmark checks, 2D and 3D numerical experiments, resolution comparisons, strain–vorticity alignment diagnostics, and an algebraic audit of the stretching identity.

The 3D computations discussed so far concern a selected periodic flow over a finite time interval and finite spatial resolutions. They are not a proof of global regularity or blow-up. In particular:

- a finite grid cannot establish a continuum singularity;
- a simulation of one initial condition cannot prove a statement about every admissible initial condition;
- algebraic agreement between equivalent diagnostics checks implementation consistency, not continuum correctness;
- the current extreme-vorticity statistics remain resolution-sensitive.

The numerical project remains useful as a reproducible computational investigation, but it should not be represented as a direct solution of the Millennium problem.

## 7. BERYX research programme from this point

The project will proceed on two complementary tracks.

### Track A — mathematical literature and proof audit

1. Read the official Clay formulation and distinguish alternatives (A)–(D).
2. Build a theorem-assumption-conclusion table for each public claim.
3. Identify which parts are analytic arguments, which are Lean-formalized, and which depend on external numerical certificates.
4. Record what data, scripts, dependencies, and proof builds are needed for independent verification.
5. Update this note only when there is a source-backed status change.

### Track B — independent computational research

1. Preserve the exact existing solver and initial data.
2. Continue spatial and temporal refinement only when the original solver implementation is available.
3. Quantify sensitivity of extreme-vorticity statistics and distinguish directional alignment from production magnitude.
4. Publish source cells, parameters, dependency versions, CSV files, and selected plots so others can reproduce the computations.

## 8. Research integrity

This is a research log, not a claim of priority or a claim to the Millennium Prize. All external claims are attributed to their authors. BERYX will distinguish clearly between:
- an announcement;
- a preprint or manuscript;
- a formal proof-checking artifact;
- an independently reproduced calculation;
- peer-reviewed and broadly accepted mathematical results;
- an official prize decision.
