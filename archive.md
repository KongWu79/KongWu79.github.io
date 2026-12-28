---
layout: page
title: 归档
permalink: /archive/
---

{% assign by_year = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for y in by_year %}
<h2 class="year">{{ y.name }}</h2>
<ul class="list compact">
{% for p in y.items %}<li class="item"><time>{{ p.date | date: "%m-%d" }}</time><a class="item-title" href="{{ p.url | relative_url }}">{{ p.title | escape }}</a></li>
{% endfor %}
</ul>
{% endfor %}
