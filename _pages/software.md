---
layout: page
lang: fr
title: logiciels
permalink: /software/
description: Codes que je développe et outils que j'utilise.
nav: true
nav_order: 4
---

## Codes et développements

**[TRUST](https://cea-trust-platform.github.io)** — plateforme open source de CFD pour le HPC, développée au CEA. J'en suis l'un des principaux développeurs depuis 2020. Code source : [github.com/cea-trust-platform](https://github.com/cea-trust-platform).

**Visualisation in-situ de particules dans TRUST** — post-traitement in-situ de particules pour la visualisation, avec sortie HDF5 (fichier unique) ou VTU. Disponible à partir de TRUST 1.9.9. [Exemples]({{ '/research/hpc/' | relative_url }}).

**[TrioCFD](https://triocfd.cea.fr/)** — code open source de CFD construit sur TRUST. J'ai contribué à ses modèles de réaction et à son module de champ de phase.

**[GPUSPH](https://www.gpusph.org/)** — première implémentation de la méthode SPH faiblement compressible entièrement exécutée sur GPU, avec CUDA. Code open source, développé avec l'INGV Catania et le Cnam.

**EmbreeToTRUST** — calcul des facteurs de vue par lancer de rayons Monte Carlo, pour les modèles de rayonnement de TRUST. Développé pendant les stages de L. Bulgarelli et A. Monneret.

## Outils que j'utilise

- **[SALOME](https://www.salome-platform.org/)** — plateforme open source d'intégration pour la simulation numérique, utilisée en pré- et post-traitement.
- **[MEDCoupling](https://docs.salome-platform.org/latest/dev/MEDCoupling/developer/index.html)** — bibliothèque de manipulation de champs et de maillages, utilisée notamment pour l'interpolation parallèle dans TRUST.
