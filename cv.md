---
layout: page
title: CV
permalink: /cv/
---
<!-- Put your PDF at assets/files/cv.pdf to make this button work -->
<p><a class="button" href="{{ '/assets/files/cv.pdf' | relative_url }}">Download full CV (PDF)</a></p>

{% for section in site.data.cv %}
## {{ section.section }}
{% for e in section.entries %}
<div class="cv-entry">
  <div class="when">{{ e.when }}</div>
  <div>
    <div class="item-title">{{ e.title }}</div>
    {% if e.where %}<div class="muted">{{ e.where }}</div>{% endif %}
    {% if e.details %}<div>{{ e.details | markdownify }}</div>{% endif %}
  </div>
</div>
{% endfor %}
{% endfor %}
