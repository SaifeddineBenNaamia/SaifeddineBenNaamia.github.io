---
layout: page
title: Ideas
permalink: /ideas/
---
Notes, half-formed thoughts and longer posts. [RSS feed]({{ '/ideas/feed.xml' | relative_url }})

<ul class="items">
{% for post in site.posts %}
  <li>
    <a class="item-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <div class="meta">{{ post.date | date: "%B %-d, %Y" }}</div>
    {% if post.excerpt %}<div>{{ post.excerpt | strip_html | truncatewords: 30 }}</div>{% endif %}
  </li>
{% endfor %}
</ul>
