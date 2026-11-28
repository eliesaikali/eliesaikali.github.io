---
layout: about
lang: fr
title: accueil
permalink: /
subtitle: Ingénieur-chercheur au <a href="https://www.cea.fr/">CEA Paris-Saclay</a>. Chargé de cours au <a href="https://www.cnam.fr/">Cnam</a>.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>CEA Paris-Saclay</p>
    <p>DES/ISAS/DM2S/SGLS/LCAN</p>
    <p>91191 Gif-sur-Yvette Cedex</p>

selected_papers: false # the list is placed below, with a French heading
social: true

announcements:
  enabled: false # news will be added in a second step
latest_posts:
  enabled: false
---

Je suis ingénieur-chercheur au CEA Paris-Saclay. Je développe des modèles physiques et des simulations HPC pour des systèmes énergétiques complexes.

Mes travaux reposent sur la plateforme open source [TRUST](https://cea-trust-platform.github.io), dont je suis l'un des principaux développeurs. Ils s'organisent en trois axes :

- [les écoulements dilatables à faible nombre de Mach]({{ '/research/low-mach/' | relative_url }}) ;
- [les écoulements diphasiques et interfaciels]({{ '/research/two-phase/' | relative_url }}) ;
- [les transferts radiatifs]({{ '/research/radiation/' | relative_url }}).

Le fil conducteur est la production de calculs de référence pour évaluer et améliorer des modèles plus simples.

J'enseigne aussi [les mathématiques appliquées au Cnam]({{ '/teaching/' | relative_url }}).

<div style="clear: both;"></div>

## actualités

<div class="news">
  <table class="table table-sm table-borderless">
    {% assign news = site.news | sort: "date" | reverse %}
    {% for item in news limit: 5 %}
      <tr>
        <th scope="row" style="width: 20%">{{ item.date | date: "%m/%Y" }}</th>
        <td>{{ item.content | remove: "<p>" | remove: "</p>" }}</td>
      </tr>
    {% endfor %}
  </table>
</div>

## [publications choisies]({{ '/publications/' | relative_url }})

{% include selected_papers.liquid %}
