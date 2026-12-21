---
title: "2D Compressible Navier Stokes with Finite Volume Method"
excerpt: "A 2D vertex-based finite volume solver for the compressible Navier-Stokes equations <br/>"
collection: portfolio
share: false
comments: false
---

**Code:** [github.com/yihong-zhu/cfd-2d-fvm](https://github.com/yihong-zhu/cfd-2d-fvm)

A 2D vertex-based finite volume solver for the compressible Navier-Stokes equations and applied it to two problems: a Sod shock tube and supersonic flow over a ramp.
The Blasius solution is recovered as well when testing on a flat plate. 

Solver Details
======
The solver supports the following features:
- Perfect gas equation of state
- Invisicid and viscous flow
- Unstructured triangular meshes
- Constant and linear spatial reconstruction
  - Linear reconstruction uses the Venkatakrishnan slope limiter
- Heun RK2 time stepping schemes with fixed time step
- Harten-Hyman entropy fix for the Roe flux (applied only to acoustic waves)

Sod Shock Tube
======

The sod shock tube starts with two fluid states separated at $$x = 0$$. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Euler equation. The left and right states are:

|               | Pressure $$p$$ $$(\mathrm{N/m^2})$$ | Density $$\rho$$ $$(\mathrm{kg/m^3})$$ | $$u$$ $$(\mathrm{m/s})$$ | $$v$$ $$(\mathrm{m/s})$$ |
|:-------------:|:-----------------------------------:|:--------------------------------------:|:------------------------:|:------------------------:|
| Left $$(L)$$  | $$10^5$$                            | $$1$$                                  | $$0$$                    | $$0$$                    |
| Right $$(R)$$ | $$10^4$$                            | $$0.125$$                              | $$0$$                    | $$0$$                    |
{: style="width: auto; margin: 0 auto 1.5em;"}

<figure style="display: block; width: 100%; margin: 2em auto;">
  <video src="/images/portfolio/cfd-fvm/shockTube.mp4" autoplay loop muted playsinline controls style="width: 100%;"></video>
  <figcaption style="text-align: center;"><em>Shock tube: evolution of pressure and density</em></figcaption>
</figure>

Supersonic Ramp
======

Free-stream Mach number $$M_\infty = 2$$ over an $$8^\circ$$ ramp. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Euler Equation.
The exact solution is drawn with dashed lines from invisicid flow theory. The solver captures the shock and expansion waves accurately.

![Pressure field](/images/portfolio/cfd-fvm/ramp.png)
