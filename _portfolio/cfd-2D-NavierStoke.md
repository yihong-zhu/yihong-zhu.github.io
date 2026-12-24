---
title: "2D Finite Volume Solver for Compressible Navier-Stokes Equations"
excerpt: "A 2D vertex-based finite volume solver for the compressible Navier-Stokes equations <br/>"
collection: portfolio
share: false
comments: false
---

**Code:** [github.com/yihong-zhu/cfd-2d-fvm](https://github.com/yihong-zhu/cfd-2d-fvm)

I wrote a 2D vertex-based finite volume solver for the compressible Navier-Stokes equations and applied it to three test cases: laminar flow over a flat plate (Blasius solution), a Sod shock tube, and supersonic flow over a ramp.

Solver Details
======
The solver supports the following features:
- Perfect gas equation of state
- Inviscid and viscous flow
- Unstructured triangular meshes
- Constant and linear spatial reconstruction
  - Linear reconstruction uses the Venkatakrishnan slope limiter
- Heun RK2 time stepping scheme with fixed time step
- Harten-Hyman entropy fix for the Roe flux (applied only to acoustic waves)

Blasius Solution
======
$$M_\infty = 0.3$$ over a flat plate. This is computed using linear reconstruction with the Venkatakrishnan slope limiter, using the Navier-Stokes equations. The solver captures the boundary layer accurately: the simulated $$u/U_\infty = 0.99$$ contour closely follows the Blasius boundary-layer thickness $$\delta_{99}$$ along the plate. The slight discrepancy is due to the theory assuming incompressible flow while the solver uses compressible flow.

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/FlatPlateField.png" alt="Flat plate: normalized velocity field with simulated and Blasius boundary-layer thickness">
  <figcaption style="text-align: center;"><em>Flat plate: normalized velocity field, with the simulated \(u/U_\infty = 0.99\) contour (green) and Blasius \(\delta_{99}\) (dashed)</em></figcaption>
</figure>

Sod Shock Tube
======

The Sod shock tube starts with two fluid states separated at $$x = 0$$. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Euler equations. The left and right states are:

|               | Pressure $$p$$ $$(\mathrm{N/m^2})$$ | Density $$\rho$$ $$(\mathrm{kg/m^3})$$ | $$u$$ $$(\mathrm{m/s})$$ | $$v$$ $$(\mathrm{m/s})$$ |
|:-------------:|:-----------------------------------:|:--------------------------------------:|:------------------------:|:------------------------:|
| Left $$(L)$$  | $$10^5$$                            | $$1$$                                  | $$0$$                    | $$0$$                    |
| Right $$(R)$$ | $$10^4$$                            | $$0.125$$                              | $$0$$                    | $$0$$                    |
{: style="width: auto; margin: 0 auto 1.5em;"}

<figure style="display: block; width: 100%; margin: 2em auto;">
  <video src="/images/portfolio/cfd-fvm/shockTube.mp4" autoplay loop muted playsinline controls style="width: 100%;"></video>
  <figcaption style="text-align: center;"><em>Shock tube: evolution of pressure and density</em></figcaption>
</figure>

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/shocktube.png" alt="Comparison of Sod shock tube against exact solution">
  <figcaption style="text-align: center;"><em>Comparison of Sod shock tube against exact solution</em></figcaption>
</figure>

Supersonic Ramp
======

Free-stream Mach number $$M_\infty = 2$$ over an $$8^\circ$$ ramp. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Euler equations.
The exact solution is drawn with dashed lines from inviscid flow theory. The solver captures the shock and expansion waves accurately.

Incident Shock Angle: measured $$37.204^\circ$$, exact $$37.210^\circ$$

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/ramp.png" alt="Supersonic ramp: pressure field">
  <figcaption style="text-align: center;"><em>Supersonic ramp: pressure field</em></figcaption>
</figure>

Christmas Tree Vortex Shedding
=====
Free-stream Mach number $$M_\infty = 0.2$$ and $$Re = 150$$ based on tree height. This is This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Navier-Stokes equations.
<figure style="display: block; width: 100%; margin: 2em auto;">
  <video src="/images/portfolio/cfd-fvm/tree_flow.mp4" autoplay loop muted playsinline controls style="width: 100%;"></video>
  <figcaption style="text-align: center;"><em>The amazing aurora effect is postprocessed by GPT Astra 6.3</em></figcaption>
</figure>

