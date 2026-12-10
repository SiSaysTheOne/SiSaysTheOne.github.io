---
layout: archive
title: "Career Experience"
permalink: /career/
author_profile: true
redirect_from:
  - /cv
  - /resume
---

<!-- TODO: Start and end dates in _career/*.md -->

{% include base_path %}

<div class="resume-download-links">
  <a href="{{ base_path }}/files/resume.pdf" class="btn btn--primary">View Resume as PDF</a>
</div>

{% for post in site.career %}
  {% include archive-single.html %}
{% endfor %}