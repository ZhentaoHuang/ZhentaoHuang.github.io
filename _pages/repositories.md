---
layout: page
permalink: /repositories/
title: Code
description: Open-source implementations from my research.
nav: true
nav_order: 4
---

<div class="row row-cols-1 row-cols-md-2">
  {% for repo in site.data.repositories.github_repos %}
    <div class="col mb-4">
      <a href="{{ repo.url }}">
        <div class="card h-100 hoverable">
          <div class="card-body">
            <h2 class="card-title">{{ repo.name }}</h2>
            <p class="card-text">{{ repo.description }}</p>
            <small class="card-text">{{ repo.language }}</small>
          </div>
        </div>
      </a>
    </div>
  {% endfor %}
</div>

More on [GitHub](https://github.com/ZhentaoHuang).
