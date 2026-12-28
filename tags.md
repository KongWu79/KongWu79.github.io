---
layout: page
title: 标签
permalink: /tags/
---

<div class="chips" id="chips">
  <a class="chip active" href="#" data-tag="">全部</a>
  {% assign sorted_tags = site.tags | sort %}
  {% for tag in sorted_tags %}<a class="chip" href="#{{ tag[0] }}" data-tag="{{ tag[0] }}">{{ tag[0] }} <small>{{ tag[1].size }}</small></a>{% endfor %}
</div>

{% for tag in sorted_tags %}
<section class="tag-group" data-tag="{{ tag[0] }}">
  <h2 id="{{ tag[0] }}">{{ tag[0] }}</h2>
  <ul class="list compact">
  {% for p in tag[1] %}<li class="item"><time>{{ p.date | date: "%Y-%m-%d" }}</time><a class="item-title" href="{{ p.url | relative_url }}">{{ p.title | escape }}</a></li>
  {% endfor %}
  </ul>
</section>
{% endfor %}

<script>
(function(){
  var chips=document.querySelectorAll('.chip'),groups=document.querySelectorAll('.tag-group');
  function apply(){
    var t=decodeURIComponent(location.hash.slice(1));
    chips.forEach(function(c){c.classList.toggle('active',c.dataset.tag===t)});
    groups.forEach(function(g){g.style.display=(!t||g.dataset.tag===t)?'':'none'});
  }
  window.addEventListener('hashchange',apply);apply();
  chips.forEach(function(c){c.addEventListener('click',function(e){if(!c.dataset.tag){e.preventDefault();history.pushState('',document.title,location.pathname);apply()}})});
})();
</script>
