---
layout: page
lang: en
title: Two-phase and interfacial flows
description: Plateau–Rayleigh instability, SPH on GPU, vortex reactors.
permalink: /research/two-phase/
img: assets/img/research/twophase_emptying_tank.jpg
importance: 2
---

## Plateau–Rayleigh instability in capillaries

In the capillaries of fuel cells, a liquid film can become unstable and form liquid plugs.
This phenomenon was the topic of the PhD thesis of Matthieu Rykner (2022–2025), which I co-supervised.

## SPH method on GPU (GPUSPH)

I contribute to the open-source [GPUSPH](https://www.gpusph.org/) code, in collaboration with EDF R&D, INGV Catania and Cnam.
My work deals with numerical accuracy and boundary conditions.
I also contributed to the development of a semi-implicit BiCGSTAB solver for the viscous term.
INGV uses this solver to simulate lava flows of Etna.

Examples of GPUSPH simulations:

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/Uxs0JECJ-WM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="High-resolution dam break, 20 million particles." caption="High-resolution dam break, 20 million particles." %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/wunGjy7TjtM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Effect of bumps on a lava flow." caption="Effect of bumps on a lava flow." %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/vYYzBubFNUg" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Wave generation and breaking." caption="Wave generation and breaking." %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/620BhTVUbbw" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Propelled boat in waves." caption="Propelled boat in waves." %}
  </div>
</div>

## Vortex reactors

I validated the hydrodynamics of un-baffled stirred reactors, then modelled fast precipitation reactions in TrioCFD.
Example: LES on about 3.5 million tetrahedra, with 112 MPI processes (OCCIGEN, CINES).

## Related publications

<div class="publications">

{% bibliography --group_by none --query @*[axis=twophase]* %}

</div>
