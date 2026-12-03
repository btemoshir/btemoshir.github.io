---
layout: page
permalink: /publications/
title: Publications
description: Publications and preprints in reverse chronological order.
nav: true
nav_order: 3
---

<!-- _pages/publications.md -->

<style>
  /* Venue labels (arXiv, MLST, ...) as plain outlined boxes instead of coloured badges. */
  .publications ol.bibliography li .abbr abbr { background-color: transparent !important; color: var(--global-text-color) !important; border: 1px solid var(--global-text-color); }
  .publications ol.bibliography li .abbr abbr a { color: var(--global-text-color) !important; }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
