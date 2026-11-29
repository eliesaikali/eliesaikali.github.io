---
layout: page
lang: en
title: software
permalink: /software/
description: Codes I develop and tools I use.
nav: true
nav_order: 4
---

## Codes and developments

**[TRUST](https://cea-trust-platform.github.io)** — open-source HPC CFD platform developed at CEA. I have been one of its main developers since 2020. Source code: [github.com/cea-trust-platform](https://github.com/cea-trust-platform).

**In-situ particle visualisation in TRUST** — in-situ particle post-processing for visualisation, with HDF5 (single file) or VTU output. Available from TRUST 1.9.9. [Examples]({{ '/research/hpc/' | relative_url }}).

**[TrioCFD](https://triocfd.cea.fr/)** — open-source CFD code built on TRUST. I contributed to its reaction models and to its phase-field module.

**[GPUSPH](https://www.gpusph.org/)** — the first implementation of weakly-compressible SPH to run entirely on GPU, with CUDA. Open-source code, developed with INGV Catania and Cnam.

**EmbreeToTRUST** — view factors computed by Monte Carlo ray tracing, for the radiation models of TRUST. Developed during the internships of L. Bulgarelli and A. Monneret.

## Tools I use

- **[SALOME](https://www.salome-platform.org/)** — open-source integration platform for numerical simulation, used for pre- and post-processing.
- **[MEDCoupling](https://docs.salome-platform.org/latest/dev/MEDCoupling/developer/index.html)** — library to handle fields and meshes, used in particular for parallel interpolation in TRUST.
