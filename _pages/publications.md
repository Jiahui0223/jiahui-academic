---
layout: page
permalink: /publications/
title: Publications
description: Publications, preprints, and research projects.
nav: true
nav_order: 2
---

<!-- Papers come from _bibliography/papers.bib, grouped by year -->
{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

## Projects
{: #projects .section-title}

<!-- Projects come from _projects/*.md, sorted by `importance` -->
<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  {% for project in sorted_projects %}
    {% include projects_horizontal.liquid %}
  {% endfor %}
</div>
