---
layout: page
lang: en
title: Low-Mach-number variable-density flows
description: Hydrogen safety, underground gas storage, fuel cells.
permalink: /research/low-mach/
img: assets/img/research/lowmach_dns_hydrogen.jpg
importance: 1
---

## Hydrogen safety

I study light jets in confined spaces, typical of a hydrogen leak in a ventilated enclosure.
The LES are validated against experimental measurements.
Reference DNS complete these calculations: up to 2 billion cells, with about 50,000 MPI processes (IRENE AMD, ROME).

Example: LES with TRUST/TrioCFD on about 250 million cells, with 5,376 MPI processes (IRENE ROME, CCRT), in the 1 m³ two-vented GAMELAN cavity.

## Weakly compressible model in TRUST

- **Hydrostatic correction** for stratified closed domains. Application to underground gas storage in caverns (PhD thesis of B. Akpan, with Storengy).
- **Total-pressure formulation** for friction-dominated flows in long ducts. Application to fuel cells (post-doctorate of P.-H. Musiedlak, AIDAS project with CEA Liten and Forschungszentrum Jülich).
- **Species-selective mass source terms**.

## Outlook

Real gases and closed domains.

## Related publications

<div class="publications">

{% bibliography --group_by none --query @*[axis=lowmach]* %}

</div>
