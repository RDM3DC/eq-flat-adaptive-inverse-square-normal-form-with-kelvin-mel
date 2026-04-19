# Flat-Adaptive Inverse-Square Normal Form with Kelvin-Mellin Structure


<!-- HERO_ANIMATION:BEGIN -->
![Flat-adaptive inverse-square normal form](images/flat_inverse_square_normal_form.gif)

_Hero animation: **Flat-adaptive inverse-square normal form**. [Download high-resolution MP4](images/flat_inverse_square_normal_form.mp4)._
<!-- HERO_ANIMATION:END -->

**ID:** `eq-flat-adaptive-inverse-square-normal-form-with-kelvin-mel`  
**Tier:** derived  
**Score:** 94  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\sqrt{w_f(r)}\,\Delta_f^{\mathrm{rad}}\!\left(w_f(r)^{-1/2}\psi(r)\right)=\psi''(r)-\frac{\beta^2-1}{4r^2}\psi(r),\quad w_f(r)=2\pi\lambda_0 r_0^{-\beta}r^{\beta+1}
$$

## Description

Within the Flat Adaptive \pi_f framework, the power-law branch \pi_f(r)=\pi\lambda_0(r/r_0)^\beta induces the radial operator \Delta_f^{rad}u=u''+((\beta+1)/r)u'. Under the half-density substitution \psi=\sqrt{w_f}\,u, this operator is exactly conjugate to the one-dimensional inverse-square Schr\u00f6dinger operator -\partial_r^2+(\beta^2-1)/(4r^2). The same exponent \beta also controls the effective-dimension identity d_eff=\beta+2, Kelvin covariance under r\mapsto1/r, and the Mellin symbol m_\beta(s)=s(s+\beta) with reflection law s\mapsto-\beta-s. The novelty claim is not that inverse-square potentials or Hardy inequalities are new in themselves, but that the proposed flat-adaptive radial branch organizes these exact structures under one constitutive exponent inside a framework that explicitly remains separate from ordinary Euclidean \pi. It is submitted as an internal mathematical framework result, not as a replacement for ordinary Euclidean pi or as a claimed established physical law.

## Assumptions

- Power-law flat branch: pi_f(r)=pi lambda_0 (r/r_0)^beta with lambda_0>0
- Radial sector only
- Shell weight w_f(r)=2 pi_f(r) r is positive and smooth on the domain
- Half-density transform psi(r)=sqrt(w_f(r)) u(r)
- For the weighted Hardy statement, u belongs to C_c^infty(0,infty)

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
