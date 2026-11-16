---
title: "标签"
permalink: /tags/
---
{% assign tags = site.tags | sort %}
<p class="tag-cloud">
{% for t in tags %}<a class="tag" href="#{{ t[0] | slugify }}">{{ t[0] }} <small>{{ t[1].size }}</small></a> {% endfor %}
</p>

{% for t in tags %}
<h2 class="year" id="{{ t[0] | slugify }}">{{ t[0] }}</h2>
<ul class="post-list">
  {% for post in t[1] %}{% include post-item.html post=post %}{% endfor %}
</ul>
{% endfor %}
