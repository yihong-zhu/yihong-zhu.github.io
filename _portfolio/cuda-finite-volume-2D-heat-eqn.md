---
title: "CUDA - 2D Finite-Volume Solver for Nonlinear Heat Conduction"
excerpt: "A 2D solver for heat conduction in silicon with temperature-dependent diffusivity, implemented in CUDA"
collection: portfolio
share: false
comments: false
---

## Overview
The project aims to compare the speed up of GPU and CPU for both a reduced-order model (ROM) and a full-order model (FOM). 
The physical problem is the 2D nonlinear heat conduction equation for silicon. 

## Problem and Method
The FOM solver uses Selberherr's model for silicon and integrates the following equation in time with forward Euler and in space with a finite-volume method: 

$$\frac{\partial u}{\partial t} = \nabla \cdot (\alpha(u) \nabla u) \qquad \alpha(u) = \alpha_{300} (300/u)^{4/3}$$

where $$\alpha_{300} = 8.8 \times 10^{-5}\ \text{m}^2/\text{s}$$.

The domain is a $$1\ \text{m} \times 0.1\ \text{m}$$ plate with insulated walls, starting from a Gaussian hot spot on a 300 K background.
Space is discretized in flux form on a cell-centered grid, with face diffusivities averaged from neighboring nodes, and time with forward Euler. 

The resulting update rule is:

$$u_{i,j}^{n+1} = u_{i,j}^n + \frac{\Delta t}{\Delta x^2}\left[\alpha_{i+\frac12,j}(u_{i+1,j}^n - u_{i,j}^n) - \alpha_{i-\frac12,j}(u_{i,j}^n - u_{i-1,j}^n)\right] + \frac{\Delta t}{\Delta y^2}\left[\alpha_{i,j+\frac12}(u_{i,j+1}^n - u_{i,j}^n) - \alpha_{i,j-\frac12}(u_{i,j}^n - u_{i,j-1}^n)\right]$$

The time step is 80% of the stability limit 

$$\Delta t = 0.8 \Delta t_\text{max} \qquad \Delta t_\text{max} = \frac{1}{2\alpha_\text{max}} \left(\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}\right)^{-1}$$

<figure style="display: block; width: 100%; margin: 2em auto;">
  <img src="/images/portfolio/cuda-heat-fvm/heat.gif" alt="2D-FVM-Nonlinear-Heat">
  <figcaption style="text-align: center;"><em>Time evolution of the nonlinear heat equation; initial Gaussian hot spot is smeared out at steady state</em></figcaption>
</figure>

## Implementation
- **GPU:** one thread per grid point in double precision, with three kernels per step (diffusivity, fused flux and time stepping, BC enforcement) and two buffers swapped between steps.
- **CPU baseline:** the same algorithm in C++, parallelized with OpenMP on 24 cores and compiled with `-O3`.

## Performance

### Hardware
- **CPU:** Two Intel Xeon Gold 5118 CPUs: 2.3 GHz, 24 cores total
- **GPU:** One MIG slice (1/4 of NVIDIA A40): 14 SMs, 6 GB HBM2, 233 GB/s theoretical peak bandwidth

### Full Order Model
Each step moves about 40 bytes per grid point (read $$u$$ and $$\alpha$$, write $$\alpha$$ and $$u_\text{new}$$), so the bandwidth is estimated as $$40N / t_\text{step}$$ for $$N$$ grid points.

| Grid | Steps | CPU per step ($$\mu$$s) | GPU per step ($$\mu$$s) | GPU bandwidth | Speedup |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $$252 \times 27$$ | 38,573 | 74.5 | 8.95 | 30 GB/s | $$8.3\times$$ |
| $$502 \times 52$$ | 153,976 | 187 | 13.6 | 77 GB/s | $$13.8\times$$ |
| $$1002 \times 102$$ | 614,946 | 541 | 32.0 | 128 GB/s | $$16.9\times$$ |
| $$2002 \times 202$$ | 2,458,825 | 1,897 | 128.6 | 127 GB/s | $$14.8\times$$ |
{: style="width: auto; margin: 0 auto 0;"}

- The GPU bandwidth plateaus at about 127 GB/s, roughly 55% of the slice's estimated 233 GB/s peak. On small grids, the fixed cost of launching kernels dominates.

![Time per step vs grid size](/images/portfolio/cuda-heat-fvm/performance_comparison.png)

### POD Basis Construction
The POD computation is performed on the snapshot matrix $$S\in\mathbb{R}^{N\times m}$$. 
Here $$N=1000$$ because we are only training on the interior points and $$m=276$$ because we sampled the solution more finely at the start and more coarsely at the end. Snapshots are saved at geometrically-spaced time intervals. The saved times are $$t_{k+1}\approx 1.05 t_k$$, including the first and last snapshots. 

This is justified since the solution changes rapidly at the start and slowly at the end.

The comparison is on the same hardware as the FOM table above. The CPU version uses 24 cores with `Eigen::BDCSVD`, while the GPU version uses a quarter of an A30 GPU with `cusolverDnDgesvd`.

|         | POD compression time (sec) | 
|:-------:|:--------------------------:|
| CPU     | $$12.49$$                  |
| GPU     | $$0.43$$                   |
| Speedup | $$29.0\times$$             |
{: style="width: auto; margin: 0 auto 0;"}