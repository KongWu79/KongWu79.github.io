---
layout: page
title: 标签
permalink: /tags/
---

{% assign sorted_tags = site.tags | sort %}
<ul class="tag-list">
{% for tag in sorted_tags %}
<li><a href="{{ '/tags/' | append: tag[0] | append: '/' | relative_url }}">{{ tag[0] }}</a>（{{ tag[1].size }} 篇）</li>
{% endfor %}
</ul>
