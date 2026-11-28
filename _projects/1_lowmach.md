---
layout: page
lang: fr
title: Écoulements dilatables à faible nombre de Mach
description: Sûreté hydrogène, stockage souterrain de gaz, piles à combustible.
permalink: /research/low-mach/
img: assets/img/research/lowmach_dns_hydrogen.jpg
importance: 1
---

## Sûreté hydrogène

J'étudie les jets légers en milieu confiné, typiques d'une fuite d'hydrogène dans une enceinte ventilée.
Les simulations LES sont validées par comparaison avec des mesures expérimentales.
Des DNS de référence complètent ces calculs : jusqu'à 2 milliards de mailles, sur environ 50 000 processus MPI (IRENE AMD, ROME).

Exemple : LES avec TRUST/TrioCFD d'environ 250 millions de mailles, sur 5 376 processus MPI (IRENE ROME, CCRT), dans la cavité GAMELAN de 1 m³ à deux évents.

## Modèle faiblement compressible dans TRUST

- **Correction hydrostatique** pour les domaines fermés stratifiés. Application au stockage souterrain de gaz en cavité (thèse de B. Akpan, avec Storengy).
- **Formulation en pression totale** pour les écoulements à frottement dominant en canal long. Application aux piles à combustible (post-doctorat de P.-H. Musiedlak, projet AIDAS avec le CEA Liten et le Forschungszentrum Jülich).
- **Termes sources de masse** sélectifs par espèce.

## Perspectives

Gaz réels et domaines fermés.

## Publications associées

<div class="publications">

{% bibliography --group_by none --query @*[axis=lowmach]* %}

</div>
