---
layout: default
title: Katherine Collard - Portfolio
permalink: /projects/
---
<p class="eyebrow">01 / Portfolio</p>
<h1 class="page-heading">Selected projects<span class="accent">.</span></h1>
<p class="page-intro">A collection of engineering design, manufacturing, testing and research projects.</p>
<div class="gallery-container">
  <div class="project-gallery">
    {% assign sorted_projects = site.projects | sort: "order" %}
    {% for project in sorted_projects %}
      {% if project.show_on_home != false %}
        <article class="gallery-item">
          <a href="{{ project.url | relative_url }}">
            {% if project.image %}<img src="{{ project.image | relative_url }}" alt="" loading="lazy">{% endif %}
            <p>{{ project.title | escape }} <span aria-hidden="true">↗</span></p>
          </a>
        </article>
      {% endif %}
    {% endfor %}
  </div>
</div>
