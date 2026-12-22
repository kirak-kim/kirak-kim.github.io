---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
cv_last_updated: 2026-12-22
cv_revision: 2
redirect_from:
  - /resume
---

<p class="page__meta">Last updated: <time datetime="{{ page.cv_last_updated | date: '%Y-%m' }}">{{ page.cv_last_updated | date: '%B %Y' }}</time></p>

{% assign cv_version = page.cv_last_updated | date: "%Y%m%d" %}
{% if page.cv_revision %}
{% assign cv_version = cv_version | append: "_" | append: page.cv_revision %}
{% endif %}
{% assign cv_url = "/files/Kirak_Kim_CV_2026.pdf?v=" | append: cv_version %}
<a href="{{ cv_url }}" download="Kirak_Kim_CV_{{ cv_version }}.pdf" style="display:inline-block;margin-bottom:1em;">Download PDF</a>

<iframe src="{{ cv_url }}" title="Kirak Kim CV" width="100%" height="900px" style="border:none;"></iframe>
