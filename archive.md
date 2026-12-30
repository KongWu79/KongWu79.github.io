---
layout: page
title: 归档
permalink: /archive/
---

<p class="arc-sum">共 {{ site.posts.size }} 篇文章</p>

{% assign by_year = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for y in by_year %}
<section class="arc-grp">
  <div class="arc-year">{{ y.name }}<small>{{ y.items.size }} 篇</small></div>
  <div class="arc-items">
    {% for p in y.items %}
    <a class="arc-row" href="{{ p.url | relative_url }}">
      <span class="arc-title">{{ p.title | escape }}</span>
      <span class="arc-meta">{{ p.date | date: "%m-%d" }}{% for t in p.tags limit:2 %}<b>{{ t }}</b>{% endfor %}</span>
    </a>
    {% endfor %}
  </div>
</section>
{% endfor %}
