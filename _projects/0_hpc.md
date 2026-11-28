---
layout: page
lang: fr
title: Calcul scientifique et HPC
description: Socle commun. Développement de la plateforme open source TRUST, du CPU au GPU.
permalink: /research/hpc/
importance: 0
---

Depuis 2020, je suis l'un des principaux développeurs de [TRUST](https://cea-trust-platform.github.io), la plateforme open source de CFD du CEA.
Ce travail sert de socle aux trois axes de recherche.

## Contributions

- Schémas spatiaux et temporels, architecture du code.
- Indexation 64 bits pour les très grands maillages.
- Interpolation parallèle avec MEDCoupling.
- Post-traitement massivement parallèle au format CGNS.
- Module multiphasique, modèles dilatables et modèles de rayonnement.
- Module de champ de phase de TrioCFD.
- Contribution au portage GPU.
- Nombreux couplages de codes du CEA.
- Décomposition de domaine espace–temps (thèse de V. Kraemer).

## Publications associées

<div class="publications">

{% bibliography --group_by none --query @*[axis=hpc]* %}

</div>
