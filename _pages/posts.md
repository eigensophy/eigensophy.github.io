---
title: "全部文章"
permalink: /posts/
---
{% assign years = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for y in years %}
<h2 class="year">{{ y.name }}</h2>
<ul class="post-list">
  {% for post in y.items %}{% include post-item.html post=post %}{% endfor %}
</ul>
{% endfor %}
