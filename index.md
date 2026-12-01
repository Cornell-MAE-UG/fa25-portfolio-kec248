---
layout: default
title: Katherine Collard
---
<div class="portfolio-hero">
  <div class="hero-copy">
    <p class="eyebrow">Cornell University / Mechanical Engineering</p>
    <h1>Katherine<br>Collard<span class="accent">.</span></h1>
    <p class="hero-lead">Engineering at the intersection of design, manufacturing and experimentation.</p>
    <p>I'm Kate, a junior mechanical engineering student at Cornell University with interests in automotive and aerospace engineering. Explore my work, from composite structures to hands-on engineering projects.</p>
    <div class="hero-actions">
      <a class="portfolio-button" href="{{ '/projects/' | relative_url }}">Explore my projects <span aria-hidden="true">↗</span></a>
      <a class="portfolio-link" href="{{ '/cv/' | relative_url }}">View CV</a>
      <a class="portfolio-link" href="https://www.linkedin.com/in/katecollard/">LinkedIn ↗</a>
    </div>
  </div>
  <div class="hero-portrait"><img src="{{ '/assets/images/profile-pic.jpg' | relative_url }}" alt="Katherine Collard"><p class="eyebrow">Design / Build / Test</p></div>
</div>

<section class="home-work">
  <p class="eyebrow">01 / Portfolio</p>
  <h2>Selected work</h2>
  <div class="project-gallery">
    {% assign sorted_projects = site.projects | sort: "order" %}
    {% assign shown = 0 %}
    {% for project in sorted_projects %}
      {% if project.show_on_home != false and shown < 3 %}
        <article class="gallery-item">
          <a href="{{ project.url | relative_url }}">
            {% if project.image %}<img src="{{ project.image | relative_url }}" alt="" loading="lazy">{% endif %}
            <p>{{ project.title | escape }} <span aria-hidden="true">↗</span></p>
          </a>
        </article>
        {% assign shown = shown | plus: 1 %}
      {% endif %}
    {% endfor %}
  </div>
  <a class="portfolio-link" href="{{ '/projects/' | relative_url }}">See all projects ↗</a>
</section>
