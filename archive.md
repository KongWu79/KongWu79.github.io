---
layout: page
title: 归档
permalink: /archive/
---

<p class="arc-sum">共 {{ site.posts.size }} 篇文章</p>

{% assign by_year = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for y in by_year %}
<section class="arc-year">
  <h2 class="arc-year-title">{{ y.name }}<span>{{ y.items.size }} 篇</span></h2>
  {% assign by_month = y.items | group_by_exp: "p", "p.date | date: '%m'" %}
  {% for m in by_month %}
  <div class="arc-month">
    <div class="arc-month-label">{{ m.name | plus: 0 }} 月</div>
    <ul class="arc-list">
      {% for p in m.items %}
      <li>
        <a class="arc-title" href="{{ p.url | relative_url }}">{{ p.title | escape }}</a>
        <span class="arc-meta">{% for t in p.tags limit:2 %}<span class="arc-tag">{{ t }}</span>{% endfor %}<time>{{ p.date | date: "%m-%d" }}</time></span>
      </li>
      {% endfor %}
    </ul>
  </div>
  {% endfor %}
</section>
{% endfor %}
