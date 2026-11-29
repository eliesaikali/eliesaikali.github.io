---
layout: page
lang: fr
title: Écoulements diphasiques et interfaciels
description: Instabilité de Plateau–Rayleigh, méthode SPH sur GPU, réacteurs à effet vortex.
permalink: /research/two-phase/
img: assets/img/research/twophase_emptying_tank.jpg
importance: 2
---

## Instabilité de Plateau–Rayleigh dans les capillaires

Dans les capillaires des piles à combustible, un film liquide peut se déstabiliser et former des bouchons.
Ce phénomène est le sujet de la thèse de Matthieu Rykner (2022–2025), que j'ai co-encadrée.

## Méthode SPH sur GPU (GPUSPH)

Je contribue au code open source [GPUSPH](https://www.gpusph.org/), en collaboration avec EDF R&D, l'INGV Catania et le Cnam.
Mes travaux portent sur la précision numérique et les conditions aux limites.
J'ai aussi contribué au développement d'un solveur BiCGSTAB semi-implicite pour le terme visqueux.
L'INGV utilise ce solveur pour simuler des coulées de lave de l'Etna.

Exemples de simulations GPUSPH :

<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/Uxs0JECJ-WM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Rupture de barrage haute résolution, 20 millions de particules." caption="Rupture de barrage haute résolution, 20 millions de particules." %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/wunGjy7TjtM" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Effet de bosses sur une coulée de lave." caption="Effet de bosses sur une coulée de lave." %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/vYYzBubFNUg" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Génération et déferlement de vagues." caption="Génération et déferlement de vagues." %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/620BhTVUbbw" class="img-fluid rounded z-depth-1" width="100%" height="250" title="Bateau propulsé dans la houle." caption="Bateau propulsé dans la houle." %}
  </div>
</div>

## Réacteurs à effet vortex

J'ai validé l'hydrodynamique de réacteurs agités sans chicanes, puis modélisé des réactions de précipitation rapides dans TrioCFD.
Exemple : LES sur environ 3,5 millions de tétraèdres, avec 112 processus MPI (OCCIGEN, CINES).

## Publications associées

<div class="publications">

{% bibliography --group_by none --query @*[axis=twophase]* %}

</div>
