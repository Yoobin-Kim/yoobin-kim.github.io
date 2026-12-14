---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/rendercv/rendercv_output/Yoobin_Kim_CV.pdf
---

{% assign cv = site.data.cv.cv %}
<article class="academic-cv">
  <header class="cv-header">
    <div>
      <h1>Curriculum Vitae</h1>
      <p>{{ cv.name | escape }} &middot; {{ cv.location | escape }}</p>
    </div>
    <a class="cv-download" href="{{ page.cv_pdf | relative_url }}" download>
      <i class="fa-solid fa-download" aria-hidden="true"></i> Download PDF
    </a>
  </header>
  <nav class="cv-links" aria-label="CV sections">
    {% for section in cv.sections %}
      <a href="#{{ section[0] | slugify }}">{{ section[0] | split: ' ' | first | escape }}</a>
    {% endfor %}
  </nav>
  {% for section in cv.sections %}
    <section id="{{ section[0] | slugify }}">
      <h2>{{ section[0] | escape }}</h2>
      {% for item in section[1] %}
        {% if item.label %}
          <div class="cv-skill">
            <strong>{{ item.label | escape }}</strong>
            <span>{{ item.details | escape }}</span>
          </div>
        {% else %}
          <div class="cv-entry">
            <div class="cv-row">
              <h3>
                {% if item.degree %}
                  {{ item.degree | escape }} in {{ item.area | escape }}
                {% else %}
                  {{ item.position | default: item.title | default: item.name | escape }}
                {% endif %}
              </h3>
              {% if item.start_date %}
                <span class="cv-date">
                  {{ item.start_date | append: '-01' | date: '%b %Y' }} &ndash;
                  {% if item.end_date == 'present' %}
                    Present
                  {% else %}
                    {{ item.end_date | append: '-01' | date: '%b %Y' }}
                  {% endif %}
                </span>
              {% elsif item.date %}
                <span class="cv-date">{{ item.date | escape | newline_to_br }}</span>
              {% endif %}
            </div>
            {% if item.institution or item.company %}
              <p class="cv-meta">
                {{ item.institution | default: item.company | escape }}
                {% if item.location %} &middot; {{ item.location | escape }}{% endif %}
              </p>
            {% endif %}
            {% if item.authors %}
              <p class="cv-meta">{{ item.authors | join: ', ' | escape }}</p>
              {% if item.journal %}<p><em>{{ item.journal | escape }}</em></p>{% endif %}
            {% endif %}
            {% if item.summary %}<p>{{ item.summary | escape }}</p>{% endif %}
            {% if item.highlights %}
              <ul>
                {% for point in item.highlights %}
                  <li>{{ point | escape }}</li>
                {% endfor %}
              </ul>
            {% endif %}
          </div>
        {% endif %}
      {% endfor %}
    </section>
  {% endfor %}
</article>
