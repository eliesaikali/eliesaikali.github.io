---
layout: page
lang: fr
title: recherche
permalink: /research/
description: Modélisation physique et simulation HPC des systèmes énergétiques complexes.
nav: true
nav_order: 1
---

Mes travaux reposent sur un socle commun de calcul scientifique, la plateforme [TRUST](https://cea-trust-platform.github.io), et s'organisent en trois axes.
Le fil conducteur est la production de calculs de référence pour évaluer et améliorer des modèles plus simples.

<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="research-grid research-grid-wide">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
