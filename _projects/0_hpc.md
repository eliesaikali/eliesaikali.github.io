---
layout: page
lang: fr
title: Calcul scientifique et HPC
description: Socle commun. Développement de la plateforme open source TRUST, du CPU au GPU.
permalink: /research/hpc/
img: assets/img/research/hpc_trust_instabilities.jpg
importance: 0
---

Depuis 2020, je suis l'un des principaux développeurs de [TRUST](https://cea-trust-platform.github.io), la plateforme open source de CFD du CEA.
Ce travail sert de socle aux trois axes de recherche.

## Contributions

- Schémas spatiaux et temporels, architecture du code.
- Contribution à l'indexation 64 bits pour les très grands maillages.
- Interpolation parallèle avec MEDCoupling.
- Post-traitement massivement parallèle au format CGNS.
- Visualisation in-situ de particules (voir ci-dessous).
- Module multiphasique, modèles dilatables et modèles de rayonnement.
- Module de champ de phase de TrioCFD.
- Contribution au portage GPU.
- Nombreux couplages de codes du CEA.
- Décomposition de domaine espace–temps (co-encadrement de la thèse de V. Kraemer).

## Visualisation in-situ de particules

J'ai développé un post-traitement in-situ de particules pour les simulations TRUST.
Des particules sont suivies pendant le calcul, pour la visualisation de l'écoulement.
La sortie se fait en HDF5 (fichier unique) ou en VTU.
Ce post-traitement est disponible à partir de TRUST 1.9.9.

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/VPU-t8igpcs" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Allée de von Kármán" caption="Allée de von Kármán" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/sQelCPHGOpw" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Convection de Rayleigh–Bénard" caption="Convection de Rayleigh–Bénard" %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/QaKHLqXG_Pk" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Instabilité de Rayleigh–Taylor" caption="Instabilité de Rayleigh–Taylor" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/bVREBL1aTzM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Instabilité de Kelvin–Helmholtz" caption="Instabilité de Kelvin–Helmholtz" %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/e4jb3XQ10C0" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Vidange d'un réservoir" caption="Vidange d'un réservoir" %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/YBayVBFGT14" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Tourbillon de Taylor–Green 3D" caption="Tourbillon de Taylor–Green 3D" %}
  </div>
</div>

## Publications associées

<div class="publications">

{% bibliography --group_by none --query @*[axis=hpc]* %}

</div>
