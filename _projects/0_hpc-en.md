---
layout: page
lang: en
title: Scientific computing and HPC
description: Common basis. Development of the open-source TRUST platform, from CPU to GPU.
permalink: /research/hpc/
img: assets/img/research/hpc_trust_instabilities.jpg
importance: 0
---

Since 2020, I have been one of the main developers of [TRUST](https://cea-trust-platform.github.io), the open-source CFD platform of CEA.
This work is the common basis of the three research axes.

## Contributions

- Spatial and temporal schemes, code architecture.
- Contribution to 64-bit indexing for very large meshes.
- Parallel interpolation with MEDCoupling.
- Massively parallel post-processing in the CGNS format.
- In-situ particle visualisation (see below).
- Multiphase module, variable-density models and radiation models.
- Phase-field module of TrioCFD.
- Contribution to the GPU port.
- Many couplings between CEA codes.
- Space–time domain decomposition (co-supervision of the PhD thesis of V. Kraemer).

## In-situ particle visualisation

I developed an in-situ particle post-processing for TRUST simulations.
Particles are tracked during the run, to visualise the flow.
The output is written in HDF5 (single file) or VTU.
It is available from TRUST 1.9.9.

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/VPU-t8igpcs" class="img-fluid rounded z-depth-1" width="100%" height="250" title="von Kármán Vortex Street" caption="von Kármán Vortex Street" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/sQelCPHGOpw" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Rayleigh–Bénard Convection" caption="Rayleigh–Bénard Convection" %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/QaKHLqXG_Pk" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Rayleigh–Taylor instability" caption="Rayleigh–Taylor instability" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/bVREBL1aTzM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Kelvin–Helmholtz Instability" caption="Kelvin–Helmholtz Instability" %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/e4jb3XQ10C0" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Emptying tank" caption="Emptying tank" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/YBayVBFGT14" class="img-fluid rounded z-depth-1" width="100%" height="250" title="3D Taylor–Green Vortex" caption="3D Taylor–Green Vortex" %}
  </div>
</div>

## Related publications

<div class="publications">

{% bibliography --group_by none --query @*[axis=hpc]* %}

</div>
