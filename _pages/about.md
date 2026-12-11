---
permalink: /
title: "Kirak Kim"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

Hi! I'm a Ph.D. student at [AIRIS Lab](https://airislab.kaist.ac.kr). I'm currently a research intern at the National Institute of Informatics in Tokyo, Japan, under the supervision of [Prof. Shoichi Koyama](https://www.ap.nii.ac.jp/). I'm interested in creating immersive audio experiences in virtual spaces. My research explores virtual environments, artificial intelligence, and spatial audio, with a recent focus on text-to-RIR generation using pretrained audio generative models.

---

<details class="homepage-section" open>
<summary><h2 id="publications" class="homepage-section-title">Publications</h2><span class="section-toggle-icon" aria-hidden="true"></span></summary>

<details class="publication-section" open>
<summary><h3 id="international-conferences">International Conferences</h3><span class="section-toggle-icon" aria-hidden="true"></span></summary>

{% assign cat_posts = site.publications | where: "category", "international" | sort: "date" | reverse %}
{% for post in cat_posts %}
<div style="margin-bottom: 1.2em;">
  <div><strong>{{ post.title }}</strong>{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank" rel="noopener noreferrer" style="font-size:0.85em;">[Link]</a>{% endif %}</div>
  <div style="font-size:0.85em; margin-top:0.15em;">{{ post.authors }}</div>
  <div style="font-size:0.85em; color:#888; margin-top:0.1em;">{{ post.venue }}</div>
</div>
{% endfor %}
</details>

<details class="publication-section" open>
<summary><h3 id="posters-demos-and-workshop-papers">Posters, Demos, and Workshop Papers</h3><span class="section-toggle-icon" aria-hidden="true"></span></summary>

{% assign cat_posts = site.publications | where: "category", "demos" | sort: "date" | reverse %}
{% for post in cat_posts %}
<div style="margin-bottom: 1.2em;">
  <div><strong>{{ post.title }}</strong>{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank" rel="noopener noreferrer" style="font-size:0.85em;">[Link]</a>{% endif %}</div>
  <div style="font-size:0.85em; margin-top:0.15em;">{{ post.authors }}</div>
  <div style="font-size:0.85em; color:#888; margin-top:0.1em;">{{ post.venue }}</div>
</div>
{% endfor %}
</details>

<details class="publication-section" open>
<summary><h3 id="domestic-korean">Domestic (Korean)</h3><span class="section-toggle-icon" aria-hidden="true"></span></summary>

{% assign cat_posts = site.publications | where: "category", "domestic" | sort: "date" | reverse %}
{% for post in cat_posts %}
<div style="margin-bottom: 1.2em;">
  <div><strong>{{ post.title }}</strong>{% if post.paperurl %} <a href="{{ post.paperurl }}" target="_blank" rel="noopener noreferrer" style="font-size:0.85em;">[Link]</a>{% endif %}</div>
  <div style="font-size:0.85em; margin-top:0.15em;">{{ post.authors }}</div>
  <div style="font-size:0.85em; color:#888; margin-top:0.1em;">{{ post.venue }}</div>
</div>
{% endfor %}
</details>
</details>

---

<details class="homepage-section" open>
<summary><h2 id="art-projects" class="homepage-section-title">Art Projects</h2><span class="section-toggle-icon" aria-hidden="true"></span></summary>

{% assign art = site.portfolio | sort: "date" | reverse %}
{% for post in art %}
<div style="margin-bottom: 1.2em;">
  <div><strong>{% if post.external_url %}<a href="{{ post.external_url }}" target="_blank" rel="noopener noreferrer">{{ post.title }}</a>{% else %}{{ post.title }}{% endif %}</strong></div>
  {% if post.role and post.role != "" %}<div style="font-size:0.85em; margin-top:0.15em;">{{ post.role }}</div>{% endif %}
  <div style="font-size:0.85em; color:#888; margin-top:0.1em;">{% if post.venue and post.venue != "" %}{{ post.venue }} · {% endif %}{{ post.date | date: "%b %Y" }}</div>
</div>
{% endfor %}
</details>
