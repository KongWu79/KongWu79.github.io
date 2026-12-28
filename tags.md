---
layout: page
title: 标签
permalink: /tags/
---

<div class="chips" id="chips">
  <a class="chip active" href="#" data-tag="">全部 <small>{{ site.posts.size }}</small></a>
  {% assign sorted_tags = site.tags | sort %}
  {% for tag in sorted_tags %}<a class="chip" href="#{{ tag[0] }}" data-tag="{{ tag[0] }}">{{ tag[0] }} <small>{{ tag[1].size }}</small></a>{% endfor %}
</div>

<ul class="list compact" id="tag-posts">
{% for p in site.posts %}<li class="item" data-tags="{{ p.tags | join: '|' }}"><time>{{ p.date | date: "%Y-%m-%d" }}</time><a class="item-title" href="{{ p.url | relative_url }}">{{ p.title | escape }}</a></li>
{% endfor %}
</ul>

<p class="adm-link"><a href="{{ '/admin/' | relative_url }}">✎ 管理标签</a></p>

<script>
(function(){
  var chips=document.querySelectorAll('.chip'),items=document.querySelectorAll('#tag-posts .item');
  function apply(){
    var t=decodeURIComponent(location.hash.slice(1));
    chips.forEach(function(c){c.classList.toggle('active',c.dataset.tag===t)});
    items.forEach(function(li){li.style.display=(!t||li.dataset.tags.split('|').indexOf(t)>-1)?'':'none'});
  }
  window.addEventListener('hashchange',apply);apply();
  chips.forEach(function(c){c.addEventListener('click',function(e){if(!c.dataset.tag){e.preventDefault();history.pushState('',document.title,location.pathname);apply()}})});
})();
</script>
