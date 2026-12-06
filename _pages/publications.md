---
layout: page
permalink: /publications/
title: publications
description: Publications of the Music and Culture Technology Lab, in reverse chronological order.
nav: true
nav_order: 2
_styles: >
  .publications ol.bibliography li .author > em { border-bottom: none; }
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2>Journal Articles</h2>

{% bibliography --query @article %}

<h2>Conference Papers</h2>

{% bibliography --query @inproceedings %}

</div>
