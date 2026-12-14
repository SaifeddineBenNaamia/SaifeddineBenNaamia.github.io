---
layout: page
title: Papers
permalink: /papers/
---
{% if site.author.scholar != "" %}See also my [Google Scholar](https://scholar.google.com/citations?user={{ site.author.scholar }}) profile.{% endif %}

{% assign groups = site.data.papers | group_by: "year" | sort: "name" | reverse %}
{% for g in groups %}
## {{ g.name }}
<ul class="items">
{% for p in g.items %}
  <li>
    <div class="item-title">{{ p.title }}</div>
    <div>{% capture me %}<strong>{{ site.author.name }}</strong>{% endcapture %}{{ p.authors | replace: site.author.name, me }}</div>
    <div class="muted"><em>{{ p.venue }}</em></div>
    {% if p.links %}<div class="btns">{% for l in p.links %}<a href="{{ l.url | relative_url }}">{{ l.name }}</a>{% endfor %}</div>{% endif %}
  </li>
{% endfor %}
</ul>
{% endfor %}
