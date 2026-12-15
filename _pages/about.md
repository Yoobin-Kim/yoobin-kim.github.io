---
layout: about
title: About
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
      Hi! I’m a Ph.D. student in Robotics at Georgia Tech, advised by
      <a href="https://kyriakos.ae.gatech.edu/">Dr. Kyriakos G. Vamvoudakis</a>. My research focuses on output feedback control and reinforcement
      learning to help robots make safe decisions with limited sensor data.
    </p>
    <p>
      Before starting my Ph.D., I earned my B.S. and M.S. in Aerospace Engineering from Georgia Tech, where I worked on the modeling and control of
      morphing wings.
    </p>
    <h2><a href="{{ '/news/' | relative_url }}">news</a></h2>
    {% include_relative _news-list.html limit=5 %}
  </div>
</div>
