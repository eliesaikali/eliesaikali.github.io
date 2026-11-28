---
layout: page
lang: en
title: Scientific computing and HPC
description: Common basis. Development of the open-source TRUST platform, from CPU to GPU.
permalink: /research/hpc/
importance: 0
---

Since 2020, I have been one of the main developers of [TRUST](https://cea-trust-platform.github.io), the open-source CFD platform of CEA.
This work is the common basis of the three research axes.

## Contributions

- Spatial and temporal schemes, code architecture.
- 64-bit indexing for very large meshes.
- Parallel interpolation with MEDCoupling.
- Massively parallel post-processing in the CGNS format.
- Multiphase module, variable-density models and radiation models.
- Phase-field module of TrioCFD.
- Contribution to the GPU port.
- Many couplings between CEA codes.
- Space–time domain decomposition (PhD thesis of V. Kraemer).

## Related publications

<div class="publications">

{% bibliography --group_by none --query @*[axis=hpc]* %}

</div>
