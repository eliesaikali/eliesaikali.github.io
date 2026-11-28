---
layout: about
lang: en
title: home
permalink: /
banner: assets/img/research/banner_kelvin_helmholtz.jpg
banner_alt: Kelvin–Helmholtz instability simulated with TRUST
subtitle: Research scientist at <a href="https://www.cea.fr/en/">CEA Paris-Saclay</a>. Lecturer at <a href="https://www.cnam.fr/">Cnam</a>.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>CEA Paris-Saclay</p>
    <p>DES/ISAS/DM2S/SGLS/LCAN</p>
    <p>91191 Gif-sur-Yvette Cedex, France</p>

selected_papers: false # the list is placed below
social: true

announcements:
  enabled: false # news will be added in a second step
latest_posts:
  enabled: false
---

I am a research scientist at CEA Paris-Saclay. I develop physical models and HPC simulations for complex energy systems.

My work relies on the open-source [TRUST](https://cea-trust-platform.github.io) platform, of which I am one of the main developers. It is organised in three axes:

- [low-Mach-number variable-density flows]({{ '/research/low-mach/' | relative_url }});
- [two-phase and interfacial flows]({{ '/research/two-phase/' | relative_url }});
- [radiative heat transfer]({{ '/research/radiation/' | relative_url }}).

The common thread is the production of reference calculations to assess and improve simpler models.

I also [teach applied mathematics at Cnam]({{ '/teaching/' | relative_url }}).

<div style="clear: both;"></div>

<div class="home-band">

<h2><a href="{{ '/research/' | relative_url }}">research</a></h2>

<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-sm-2 row-cols-md-4">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

</div>

## news

<div class="news">
  <table class="table table-sm table-borderless">
    {% assign news = site.news | sort: "date" | reverse %}
    {% for item in news limit: 5 %}
      <tr>
        <th scope="row" style="width: 20%">{{ item.date | date: "%b %Y" }}</th>
        <td>{{ item.content | remove: "<p>" | remove: "</p>" }}</td>
      </tr>
    {% endfor %}
  </table>
</div>

## [selected publications]({{ '/publications/' | relative_url }})

{% include selected_papers.liquid %}
