---
layout: home
title: Home
---

Welcome — I write about building agents with **Microsoft Copilot Studio** and the
**Power Platform**: real production patterns, governance, troubleshooting, and
architecture decisions. Not intro tutorials — the stuff you hit once you're past
the demo stage.

## Latest posts

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <span class="post-date">{{ post.date | date: "%b %-d, %Y" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% if post.tags %}
      <div class="post-tags">
        {% for tag in post.tags %}<span class="tag">{{ tag }}</span>{% endfor %}
      </div>
    {% endif %}
  </li>
{% endfor %}
</ul>
