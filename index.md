---
layout: default
title: About
---
<div class="intro">
  <!-- Replace assets/img/profile.svg with your photo (e.g. assets/img/profile.jpg) and update the path below -->
  <img src="{{ '/assets/img/profile.svg' | relative_url }}" alt="Photo of {{ site.author.name }}">
  <div>
    <h1>{{ site.author.name }}</h1>
    <p class="role">{{ site.author.role }} &middot; {{ site.author.affiliation }}</p>
    {% include links.html %}
  </div>
</div>

## About me

_Placeholder: write two or three short paragraphs about who you are, what you work on, and what you're curious about._

Hi! I'm Saifeddine. I work on **[your field]**, with a focus on **[topic A]** and **[topic B]**. Before that, I [previous role or studies].

## Interests

- Research interest 1
- Research interest 2
- Research interest 3

## News

<ul class="items">
  <li><span class="meta">Dec 2026</span> &middot; Launched this website.</li>
  <!-- Add news items here, newest first -->
</ul>

## Latest ideas

<ul class="items">
{% for post in site.posts limit:3 %}
  <li><a class="item-title" href="{{ post.url | relative_url }}">{{ post.title }}</a> <span class="meta">&middot; {{ post.date | date: "%b %Y" }}</span></li>
{% endfor %}
</ul>
