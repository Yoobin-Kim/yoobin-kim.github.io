---
layout: about
title: about
permalink: /
subtitle: Ph.D. Student in Robotics @ Georgia Institute of Technology
headshot: /assets/img/opposum.jpg
---

<div class="about-overview">
  <aside class="about-profile" aria-label="Profile">
    <img src="{{ page.headshot | relative_url }}" alt="Opossum placeholder for Yoobin Kim’s headshot" width="400" height="400">
    <div class="profile-links">
      <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}&amp;hl=en">
        <i class="fa-brands fa-google-scholar" aria-hidden="true"></i> Google Scholar
      </a>
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/">
        <i class="fa-brands fa-linkedin" aria-hidden="true"></i> LinkedIn
      </a>
    </div>
  </aside>
  <div class="about-intro">
    <p>
      Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
      quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
    </p>
    <h2><a href="{{ '/news/' | relative_url }}">news</a></h2>
    {% include_relative _news-list.html limit=5 %}
  </div>
</div>
