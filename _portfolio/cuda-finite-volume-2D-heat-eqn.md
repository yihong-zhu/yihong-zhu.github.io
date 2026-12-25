---
title: "2D Nonlinear Heat Conduction Solver in CUDA/OpenMP with Hyper-Reduced ROM"
excerpt: "A 2D finite volume solver for heat conduction in silicon with nonlinear diffusivity, accelerated with CUDA and a hyper-reduced (ECSW) reduced-order model"
collection: portfolio
share: false
comments: false
---

**Code:** [github.com/yihong-zhu/chipSimulation](https://github.com/yihong-zhu/chipSimulation)

## Overview
This project compares GPU and CPU performance for a full-order model (FOM) and a hyper-reduced reduced-order model (ROM) of 2D nonlinear heat conduction in silicon.

- On the largest grid ($$2002 \times 202$$, 2.46 million time steps), the GPU FOM is $$10.6\times$$ faster than the 24-core CPU FOM.
- The hyper-reduced projection-based ROM (HPROM), which uses POD and ECSW, evaluates the residual on only $$0.05 \%$$ of all cells. Its time stepping is $$43\times$$ faster than the FOM on the GPU and $$155\times$$ faster on the CPU, with a maximum relative error of $$5.1 \times 10^{-4}$$.
- The GPU speeds up the expensive offline stages (FOM snapshots, POD, ECSW training), and hyper-reduction removes the dependence of the online cost on the grid size.

## Problem Setup
### Full-Order Model (FOM)
The FOM solver uses Selberherr's model for silicon and integrates the following equation in time with forward Euler and in space with a finite-volume method:

$$\frac{\partial u}{\partial t} = \nabla \cdot (\alpha(u) \nabla u) \qquad \alpha(u) = \alpha_{300} (300/u)^{4/3}$$

where $$\alpha_{300} = 8.8 \times 10^{-5}\ \text{m}^2/\text{s}$$.

The domain is a $$1\ \text{m} \times 0.1\ \text{m}$$ plate with insulated walls, starting from a Gaussian hot spot on a 300 K background.
Space is discretized in flux form on a cell-centered grid, with face diffusivities averaged from neighboring nodes, and time with forward Euler.

The resulting update rule is:

$$u_{i,j}^{n+1} = u_{i,j}^n + \frac{\Delta t}{\Delta x^2}\left[\alpha_{i+\frac12,j}(u_{i+1,j}^n - u_{i,j}^n) - \alpha_{i-\frac12,j}(u_{i,j}^n - u_{i-1,j}^n)\right] + \frac{\Delta t}{\Delta y^2}\left[\alpha_{i,j+\frac12}(u_{i,j+1}^n - u_{i,j}^n) - \alpha_{i,j-\frac12}(u_{i,j}^n - u_{i,j-1}^n)\right]$$

The time step is 80% of the stability limit

$$\Delta t = 0.8 \Delta t_\text{max} \qquad \Delta t_\text{max} = \frac{1}{2\alpha_\text{max}} \left(\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}\right)^{-1}$$

Because the walls are insulated, the steady state is a uniform temperature $$u_\infty$$ equal to the mean of the initial field. The simulation stops once $$\max \lvert u - u_\infty \rvert$$ falls below $$10^{-4}$$ times its initial value, which takes about 1400 s of simulated time on every grid.

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cuda-heat-fvm/heat.gif" alt="2D-FVM-Nonlinear-Heat">
  <figcaption style="text-align: center;"><em>Time evolution of the nonlinear heat equation; initial Gaussian hot spot is smeared out at steady state</em></figcaption>
</figure>

### Reduced-Order Model (ROM)
A Galerkin ROM is constructed from the Proper Orthogonal Decomposition (POD) modes of the FOM solutions. Using an energy threshold of $$1-10^{-7}$$, the basis size is $$r = 11$$. The ROM is solved using the same forward Euler and finite-volume discretization as the FOM.

Let $$V\in\mathbb{R}^{N\times r}$$ denote the POD basis. We choose an affine approximation for the solution

$$u\approx u_\mathrm{ref} + Vq$$

The projected equation is

$$\begin{align*}
\frac{d(u_\mathrm{ref} + Vq)}{dt} &= \nabla \cdot (\alpha(u_\mathrm{ref} + Vq) \nabla (u_\mathrm{ref} + Vq)) \\
\frac{dq}{dt} &= V^\top \nabla \cdot (\alpha(u_\mathrm{ref} + Vq) \nabla (u_\mathrm{ref} + Vq)) \\
\end{align*}$$

Using the same finite-volume formulation as the FOM, we have the update rule:

$$q^{n+1} = q^n + V^\top R(u_\mathrm{ref} + Vq^n)$$

where

$$R(u^n) = \frac{\Delta t}{\Delta x^2} \left[ \alpha_{i+1/2, j}(u_{i+1,j}^n - u_{i,j}^n) - \alpha_{i-1/2, j}(u_{i,j}^n - u_{i-1,j}^n) \right] + \frac{\Delta t}{\Delta y^2} \left[ \alpha_{i, j+1/2}(u_{i,j+1}^n - u_{i,j}^n) - \alpha_{i, j-1/2}(u_{i,j}^n - u_{i,j-1}^n) \right]$$

Clearly, although we have reduced the number of unknowns to only $$r$$, we still need to compute the nonlinear fluxes on the full grid. This is a common problem in nonlinear ROMs, and can be addressed with hyper-reduction techniques such as ECSW.

### Hyper-Reduction with ECSW
Energy-Conserving Sampling and Weighting (ECSW) [Farhat et al., 2015] removes the full-grid cost from the ROM. DEIM-type methods first approximate $$R$$ and then project it. ECSW instead approximates the projected residual $$V^\top R$$ directly, as a weighted sum over a small subset of cells.

Each cell's residual $$R_e$$ depends only on its 5-point stencil, so the projected residual is a sum of per-cell contributions:

$$V^\top R(u) = \sum_{e=1}^{N} V_e^\top R_e(u)$$

where $$e$$ indexes cell $$(i,j)$$ and $$V_e \in \mathbb{R}^{1\times r}$$ is the corresponding row of $$V$$. ECSW keeps only a subset of cells $$\tilde{E}$$ and gives each one a positive weight:

$$V^\top R(u) \approx \sum_{e\in\tilde{E}} \xi_e\, V_e^\top R_e(u) \qquad \xi_e > 0$$

In structural mechanics, where ECSW was introduced, each entry of $$V^\top R$$ is the virtual work of the internal forces along one basis vector, a sum of element contributions. Here the analogous quantity is the projection of each cell's residual onto the basis vectors. ECSW approximates this cell-by-cell sum with a sparse set of positive weights, much like a quadrature rule, so every retained cell contributes with the same sign as in the full sum.

#### Offline training
The weights are trained on $$n_s$$ snapshots $$q^{(k)} = V^\top(u^{(k)} - u_\mathrm{ref})$$ taken from the FOM. For each cell and snapshot, compute the contribution

$$c_e^{(k)} = V_e^\top R_e\left(u_\mathrm{ref} + Vq^{(k)}\right) \in \mathbb{R}^{r}$$

and stack these contributions into a matrix $$C \in \mathbb{R}^{r n_s \times N}$$. Column $$e$$ of $$C$$ holds all snapshots for cell $$e$$. The exact projection corresponds to setting every weight to 1, which gives the target $$d = C\mathbf{1}$$. The weights then solve

$$\min_{\xi}\ \lVert\xi\rVert_0 \quad \text{s.t.} \quad \lVert C\xi - d\rVert_2 \le \varepsilon\,\lVert d\rVert_2 \qquad \xi \ge 0$$

This problem is NP-hard. In practice it is solved approximately with a sparse non-negative least-squares (NNLS) solver: a Lawson–Hanson active-set method that adds cells greedily and stops as soon as the tolerance $$\varepsilon$$ is met.

#### Online evaluation
To evaluate $$R_e$$ at a sampled cell, we also need its four neighbors, because the face diffusivities $$\alpha_{i\pm\frac12,j}$$ and $$\alpha_{i,j\pm\frac12}$$ depend on them. The *reduced mesh* is therefore the set of sampled cells plus their stencil neighbors. Let $$V_s$$ and $$u_{\mathrm{ref},s}$$ be the rows of $$V$$ and $$u_\mathrm{ref}$$ on this reduced mesh. Each time step then consists of three operations:

1. Reconstruct the state on the reduced mesh only: $$u_s = u_{\mathrm{ref},s} + V_s q^n$$.
2. Evaluate the nonlinear residual $$R_e(u_s)$$ at the sampled cells.
3. Update the reduced coordinates: $$q^{n+1} = q^n + \sum_{e\in\tilde{E}} \xi_e V_e^\top R_e(u_s)$$.

The weighted operator $$[\xi_e V_e^\top]_{e\in\tilde{E}}$$ is precomputed offline. The online cost per step is therefore $$\mathcal{O}(\lvert\tilde{E}\rvert\, r)$$ rather than $$\mathcal{O}(N r)$$, and it no longer depends on the size of the full grid.

## Implementation
- **FOM, GPU:** one thread per grid point in double precision, with three kernels per step (diffusivity, fused flux and time stepping, BC enforcement) and two buffers swapped between steps.
- **Diffusivity:** $$(300/u)^{4/3}$$ is computed as `cbrt(300/u)` raised to the fourth power, which is faster than `pow(300.0/u, 4.0/3.0)`.
- **FOM, CPU baseline:** the same algorithm in C++, parallelized with OpenMP on 24 cores and compiled with `-O3`.
- **POD:** `cusolverDnDgesvd` on the GPU and `Eigen::BDCSVD` on the CPU.
- **ECSW training:** the NNLS solver is adapted from [eigen3-nnls](https://github.com/hmatuschek/eigen3-nnls). It is modified to stop as soon as $$\lVert C\xi - d\rVert_2 \le \varepsilon \lVert d\rVert_2$$, and to evaluate the gradient as $$C^\top(d - C\xi)$$ with two matrix-vector products instead of forming the $$N \times N$$ matrix $$C^\top C$$, so only one copy of $$C$$ is stored.
- **HPROM, GPU:** the whole time loop runs in a single fused kernel on one thread block, with $$q$$ held in shared memory. The kernel is launched once per snapshot interval instead of once per time step, which removes the per-step launch overhead.

## Performance

### Hardware
- **CPU:** Two Intel Xeon Gold 5118 CPUs: 2.3 GHz, 24 cores total
- **GPU:** One MIG slice (1/4 of NVIDIA A30): 14 SMs, 6 GB HBM2

The theoretical peaks of the two devices are close:

| Device | Peak memory bandwidth | Peak FP64 throughput |
|:---|:---:|:---:|
| 1/4 A30 (MIG slice) | 233 GB/s | 1.3 TFLOPS |
| 2 $$\times$$ Xeon Gold 5118 | 230 GB/s | 0.88 TFLOPS |
{: style="width: auto; margin: 0 auto 0;"}

The MIG slice gets a quarter of the A30's 3072-bit memory bus, so its bandwidth almost equals that of the CPU node's 12 DDR4-2400 channels (assuming all channels are populated). The two devices are therefore roughly matched in hardware.

### Full Order Model
Each step moves about 40 bytes per grid point (read $$u$$ and $$\alpha$$, write $$\alpha$$ and $$u_\text{new}$$), so the bandwidth is estimated as $$40N / t_\text{step}$$ for $$N$$ grid points.

| Grid | Steps | CPU per step ($$\mu$$s) | GPU per step ($$\mu$$s) | GPU bandwidth, GB/s (% of peak) | Speedup |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $$252 \times 27$$ | 38,573 | 49.4 | 8.13 | 34 (14%) | $$6.1\times$$ |
| $$502 \times 52$$ | 153,976 | 113 | 10.6 | 98 (42%) | $$10.6\times$$ |
| $$1002 \times 102$$ | 614,946 | 279 | 20.1 | 204 (87%) | $$13.9\times$$ |
| $$2002 \times 202$$ | 2,458,825 | 931 | 87.5 | 185 (79%) | $$10.6\times$$ |
{: style="width: auto; margin: 0 auto 0;"}

- On the two larger grids, the GPU reaches 79–87% of the slice's 233 GB/s peak. On small grids, the fixed cost of launching kernels dominates.

<figure style="display: block; width: 80%; margin: 2em auto;">
  <img src="/images/portfolio/cuda-heat-fvm/performance_comparison.png" alt="performance comparison">
  <figcaption style="text-align: center;"><em>Time per step vs. number of cells</em></figcaption>
</figure>

### POD Basis Construction
All ROM results are on the $$2002 \times 202$$ grid. The POD computation is performed on the snapshot matrix $$S\in\mathbb{R}^{N\times m}$$.
Here $$N=2000 \times 200 = 400{,}000$$ because we are not training on the ghost cells, and $$m=157$$ because we sampled the solution more finely at the start and more coarsely at the end. Snapshots are saved at geometrically spaced times, $$t_{k+1}\approx 1.1 t_k$$, including the first and last snapshots.
This is justified since the solution changes rapidly at the start and slowly at the end.

The cumulative energy of the singular values determines the basis size $$r = 11$$ (dashed line):

<figure style="display: block; width: 80%; margin: 2em auto;">
  <img src="/images/portfolio/cuda-heat-fvm/singular_values_plot.png" alt="Cumulative singular value energy">
  <figcaption style="text-align: center;"><em>Cumulative energy of the POD singular values</em></figcaption>
</figure>

### Hyper-Reduced ROM (HPROM)
ECSW is trained with tolerance $$\varepsilon = 10^{-4}$$. The CPU and GPU training give the same reduced mesh and ECSW residual.

| Quantity | Value |
|:---|:---:|
| POD basis size $$r$$ | 11 |
| ECSW training matrix $$C$$ ($$rm \times N$$) | 5.53 GB |
| Sampled cells $$\lvert\tilde{E}\rvert$$ | 41 |
| Reduced mesh (sampled cells + stencil neighbors) | 199 of 400,000 |
| ECSW residual $$\lVert C\xi - d\rVert_2 / \lVert d\rVert_2$$ | $$6.45 \times 10^{-5}$$ |
{: style="width: auto; margin: 0 auto 0;"}

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cuda-heat-fvm/ReducedMesh.png" alt="ECSW reduced mesh">
  <figcaption style="text-align: center;"><em>The ECSW reduced mesh: sampled cells (inferno color) and their stencil neighbors (green)</em></figcaption>
</figure>

The table below compares each stage on the CPU and the GPU. The POD and NNLS times are the mean of three runs; the HPROM times are from a single run. The NNLS time is the solver only and excludes copying $$C$$ to the GPU, and the HPROM time excludes writing snapshots to disk.

| Stage | CPU (s) | GPU (s) | Speedup |
|:---|:---:|:---:|:---:|
| FOM time stepping (2,458,825 steps) | 2,288.8 | 215.1 | $$10.6\times$$ |
| POD | 20.59 | 1.02 | $$20.1\times$$ |
| ECSW NNLS solve | 3.13 | 1.87 | $$1.7\times$$ |
| HPROM time stepping (2,458,825 steps) | 14.74 | 4.95 | $$3.0\times$$ |
| **HPROM vs FOM time stepping speedup** | $$155\times$$ | $$43\times$$ | |
{: style="width: auto; margin: 0 auto 0;"}

The accuracy of the HPROM is measured by the relative error $$\lVert u_\text{FOM} - u_\text{HPROM}\rVert_2 / \lVert u_\text{FOM}\rVert_2$$ at each saved FOM snapshot. The CPU and GPU HPROMs give the same errors.

| Max relative error | Final relative error | Max pointwise error (K) |
|:---:|:---:|:---:|
| $$5.09 \times 10^{-4}$$ | $$2.62 \times 10^{-4}$$ | 0.239 |
{: style="width: auto; margin: 0 auto 0;"}

## Conclusion
- **FOM and POD:** both offer a lot of independent work, and the SVD performs many operations on each entry it loads, so the GPU gives large speedups ($$10.6\times$$ for the FOM and $$20\times$$ for the POD).
- **ECSW NNLS:** the matrix is just as large, but each iteration reads all of $$C$$ to perform only a few operations per entry, and the iterations run one after another. The solve is limited by memory bandwidth, and the GPU slice's bandwidth is similar to the CPU node's, so the speedup is only $$1.7\times$$.
- **HPROM:** hyper-reduction leaves so little work per step that the GPU cannot be filled. Its performance depends on removing overheads such as per-step kernel launches, which is why the time loop runs in a single fused kernel.
- **Overall:** the GPU and the ROM complement each other. The GPU accelerates the expensive offline stages, while hyper-reduction makes the online cost independent of the grid size, which gives the largest speedup of all over the FOM.

## References
- C. Farhat, T. Chapman and P. Avery, "Structure-preserving, stability, and accuracy properties of the energy-conserving sampling and weighting method for the hyper reduction of nonlinear finite element dynamic models", *International Journal for Numerical Methods in Engineering*, 102:1077–1110, 2015. [doi:10.1002/nme.4820](https://doi.org/10.1002/nme.4820)
- C. L. Lawson and R. J. Hanson, *Solving Least Squares Problems*, Prentice-Hall, 1974.
- H. Matuschek, eigen3-nnls, [github.com/hmatuschek/eigen3-nnls](https://github.com/hmatuschek/eigen3-nnls)
