---
layout: page
title: 标签
permalink: /tags/
---

{% assign sorted_tags = site.tags | sort %}
<p>
{% for tag in sorted_tags %}
<a href="#{{ tag[0] | slugify }}">{{ tag[0] }}</a>（{{ tag[1].size }}）{% unless forloop.last %} · {% endunless %}
{% endfor %}
</p>

{% for tag in sorted_tags %}
<h2 id="{{ tag[0] | slugify }}">{{ tag[0] }}（{{ tag[1].size }} 篇）</h2>
<ul>
{% for post in tag[1] %}
<li>{{ post.date | date: "%Y-%m-%d" }} <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
{% endfor %}
