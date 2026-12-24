---
title: "CUDA - 2D Finite Volume Solver for Compressible Navier-Stokes Equations"
excerpt: "A 2D vertex-based finite volume solver for the compressible Navier-Stokes equations in C++/CUDA <br/>"
collection: portfolio
share: false
comments: false
---

**Code:** [github.com/yihong-zhu/cfd-2d-fvm](https://github.com/yihong-zhu/cfd-2d-fvm)

## Overview
I wrote a 2D vertex-based finite volume solver for the compressible Navier-Stokes equations in openMP and CUDA. I applied it to three test cases: laminar flow over a flat plate (Blasius solution), a Sod shock tube, and supersonic flow over a ramp.

- The OpenMP and CUDA versions share the same algorithm and kernel structure.
- On the 1.39M-node supersonic ramp mesh, the GPU is 14.8× faster than 4 CPU cores.
- The GPU reaches 123 GB/s effective bandwidth, 53% of peak.

## Solver Details
The solver supports the following features:
- Perfect gas equation of state
- Inviscid and viscous flow
- Unstructured triangular meshes
- Constant and linear spatial reconstruction
  - Linear reconstruction uses the Venkatakrishnan slope limiter
- Heun RK2 time stepping scheme with fixed time step
- Harten-Hyman entropy fix for the Roe flux (applied only to acoustic waves)

## Implementation Detail 
The following diagram shows how functions/kernels are fused together within one time step. 

<details markdown="1">
<summary markdown="span">Kernel fusion diagram for one Heun RK2 time step</summary>

```
  U
  |
  |   computeResidual(U, r) ............................................................
  v
[ primitives           ]   U -> V
  |
  v
[ lsq gradient         ]   V -> gx, gy                        ---.
  |                                                              |
  v                                                              |
[ limiter min/max      ]   V -> Vmax, Vmin                       |--- gradientLimiter
  |                                                              |    (two neighbour loops; Vmax,
  v                                                              |     Vmin never stored)
[ limiter phi          ]   V, gx, gy, Vmax, Vmin -> phi       ---'
  |
  v
[ edge flux            ]   V, gx, gy, phi -> F  (per edge)
  |
  v
[ boundary flux        ]   V -> Fb  (per boundary face)
  |
  v
[ interior gather      ]   F -> r                             ---.
  |                                                              |--- fluxGather
  v                                                              |    (r_n written once)
[ boundary gather      ]   Fb -> r                            ---'
  |
  |   end of computeResidual(U, r) .....................................................
  v
[ stage 1 update       ]   Ustar = U + dt L,  L = -r / area   ---.
  |                                                              |--- stage1
  v                                                              |
[ no-slip              ]   if mu > 0: u = v = 0 at wall nodes ---'
  |
  v
[ computeResidual      ]   Ustar -> r   (same 8 steps as above)
  |
  v
[ stage 2 update       ]   U = 0.5 ((U + Ustar) + dt L)       ---.
  |                                                              |--- stage2
  v                                                              |
[ no-slip              ]   if mu > 0: u = v = 0 at wall nodes ---'
  |
  v
  U   (next time step)
```
</details>

Not fused, and why:
- edge flux + gather: an edge contributes to two nodes, so fusing needs atomic adds, which change the summation order
- primitives + gradient: the gradient at node n needs V at the neighbours, which other threads compute in the same launch.

## Validation Cases
Each case is compared against an exact or theoretical solution. Click a case to expand it.

<details id="blasius-solution" markdown="1">
<summary markdown="span">**Blasius boundary layer**: simulated $$\delta_{99}$$ follows Blasius theory</summary>

$$M_\infty = 0.3$$ over a flat plate. This is computed using linear reconstruction with the Venkatakrishnan slope limiter, using the Navier-Stokes equations. The solver captures the boundary layer accurately: the simulated $$u/U_\infty = 0.99$$ contour closely follows the Blasius boundary-layer thickness $$\delta_{99}$$ along the plate. The slight discrepancy is due to the theory assuming incompressible flow while the solver uses compressible flow.

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/FlatPlateField.png" alt="Flat plate: normalized velocity field with simulated and Blasius boundary-layer thickness">
  <figcaption style="text-align: center;"><em>Flat plate: normalized velocity field, with the simulated \(u/U_\infty = 0.99\) contour (green) and Blasius \(\delta_{99}\) (dashed)</em></figcaption>
</figure>

</details>

<details id="sod-shock-tube" markdown="1">
<summary markdown="span">**Sod shock tube**: matches the exact Riemann solution</summary>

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

</details>

<details id="supersonic-ramp" markdown="1">
<summary markdown="span">**Supersonic ramp**: measured shock angle 37.204° vs. exact 37.210°</summary>

Free-stream Mach number $$M_\infty = 2$$ over an $$8^\circ$$ ramp. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Euler equations.
The exact solution is drawn with dashed lines from inviscid flow theory. The solver captures the shock and expansion waves accurately.

Incident Shock Angle: measured $$37.204^\circ$$, exact $$37.210^\circ$$

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/ramp.png" alt="Supersonic ramp: pressure field">
  <figcaption style="text-align: center;"><em>Supersonic ramp: pressure field</em></figcaption>
</figure>

</details>

## Christmas Tree Vortex Shedding (For Fun!)
Free-stream Mach number $$M_\infty = 0.2$$ and $$Re = 150$$ based on tree height. This is computed using linear reconstruction with the Venkatakrishnan slope limiter on a symmetric triangulated mesh, using the Navier-Stokes equations.
<figure style="display: block; width: 100%; margin: 2em auto;">
  <video src="/images/portfolio/cfd-fvm/tree_flow.mp4" autoplay loop muted playsinline controls style="width: 100%;"></video>
  <figcaption style="text-align: center;"><em>The amazing aurora effect is postprocessed by GPT Astra 6.3</em></figcaption>
</figure>

## Performance

### Hardware
- **CPU:** 4 cores of an AMD EPYC 7543P, parallelized with OpenMP
- **GPU:** One MIG slice (1/4 of NVIDIA A30): 14 SMs, 6 GB HBM2, 233 GB/s peak memory bandwidth

Both versions run in FP64.

### Effective Memory Bandwidth
The effective bandwidth is the minimum number of bytes one time step has to move, divided by the measured time per step. Each array is assumed to be read once and written once, with repeated neighbour reads served from cache. For $$N$$ nodes and $$E$$ edges (boundary faces neglected), the kernels move:

| Kernel | Bytes moved |
|:---|:---:|
| `primitives` | $$64N$$ |
| `gradientLimiter` | $$188N + 16E$$ |
| `edgeFlux` | $$144N + 56E$$ |
| `fluxGather` | $$36N + 44E$$ |
| **One residual** | $$\mathbf{432N + 116E}$$ |
| `stage1` | $$105N$$ |
| `stage2` | $$137N$$ |
| **One time step** (2 residuals + 2 stages) | $$\mathbf{1106N + 232E}$$ |
{: style="width: auto; margin: 0 auto 1.5em;"}

For a triangle mesh $$E \approx 3N$$, so one time step moves about 1.8 kB per node, and

$$\text{effective bandwidth} = \frac{(1106N + 232E)\ \text{bytes}}{\text{time per step}}$$

### CPU vs GPU
The benchmark is the [supersonic ramp](#supersonic-ramp) case on four meshes, each refined by a factor of 2 from the previous one. Each run takes 2,000 time steps with the same CFL number on every mesh. The time per step is the wall clock time of the run (time stepping plus writing the final solution) divided by 2,000.

| Mesh | Nodes $$N$$ | CPU per step (ms) | GPU per step (ms) | GPU bandwidth, GB/s (% of peak) | Speedup |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $$240 \times 90$$ | 21,931 | 4.12 | 0.396 | 99 (43%) | $$10.4\times$$ |
| $$480 \times 180$$ | 87,061 | 17.5 | 1.41 | 111 (48%) | $$12.4\times$$ |
| $$960 \times 360$$ | 346,921 | 76.0 | 5.21 | 120 (51%) | $$14.6\times$$ |
| $$1920 \times 720$$ | 1,385,041 | 300 | 20.3 | 123 (53%) | $$14.8\times$$ |
{: style="width: auto; margin: 0 auto 1.5em;"}

- The speedup grows with mesh size and levels off near $$15\times$$ above about 350,000 nodes.
- The GPU reaches about half of the slice's peak bandwidth. This is lower than the [structured-grid heat solver](/portfolio/cuda-finite-volume-2D-heat-eqn/), which reaches up to 87%, likely because the unstructured mesh reads neighbours through index arrays, so memory accesses are scattered rather than coalesced.

<figure style="display: block; width: 80%; margin: 2em auto;">
  <img src="/images/portfolio/cfd-fvm/performance_comparison.png" alt="CPU and GPU time per step vs mesh size">
  <figcaption style="text-align: center;"><em>CPU and GPU time per step vs mesh size</em></figcaption>
</figure>

