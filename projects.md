---
layout: page
title: Projects
permalink: /projects/
---
Things I've built or worked on.

<ul class="items">
{% for p in site.data.projects %}
  <li>
    <div class="item-title">{% if p.url %}<a href="{{ p.url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</div>
    {% if p.year %}<div class="meta">{{ p.year }}</div>{% endif %}
    <div>{{ p.description }}</div>
    {% if p.tags %}<div>{% for t in p.tags %}<span class="tag">{{ t }}</span>{% endfor %}</div>{% endif %}
    {% if p.links %}<div class="btns">{% for l in p.links %}<a href="{{ l.url }}">{{ l.name }}</a>{% endfor %}</div>{% endif %}
  </li>
{% endfor %}
</ul>
