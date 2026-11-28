---
layout: page
lang: en
title: research
permalink: /research/
description: Physical modelling and HPC simulation of complex energy systems.
nav: true
nav_order: 1
---

My work relies on a common scientific computing basis, the [TRUST](https://cea-trust-platform.github.io) platform, and is organised in three axes.
The common thread is the production of reference calculations to assess and improve simpler models.

<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="research-grid research-grid-wide">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
