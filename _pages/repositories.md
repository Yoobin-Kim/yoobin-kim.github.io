---
layout: default
permalink: /repositories/
title: repo
nav: true
nav_order: 4
---

{% assign account = site.data.repositories.github_username %}
{% assign profile_url = 'https://github.com/' | append: account %}
<section class="github-projects" aria-labelledby="github-title">
  <header class="github-header">
    <h1 id="github-title">GitHub repositories</h1>
    <a class="github-profile" href="{{ profile_url }}">
      <i class="fa-brands fa-github" aria-hidden="true"></i> @{{ account | escape }}
    </a>
  </header>
  {% for project in site.data.repositories.github_repos %}
    {% assign repo_url = profile_url | append: '/' | append: project.name %}
    <article class="github-project">
      <h2>
        <a href="{{ repo_url }}">
          {{ project.name | escape }}
          <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
        </a>
      </h2>
      <p>{{ project.description | escape }}</p>
      <div class="github-details">
        {% if project.language %}
          <span><i class="fa-solid fa-code" aria-hidden="true"></i> {{ project.language | escape }}</span>
        {% endif %}
        {% if project.license %}
          <span><i class="fa-solid fa-scale-balanced" aria-hidden="true"></i> {{ project.license | escape }} license</span>
        {% endif %}
      </div>
    </article>
  {% endfor %}
</section>
