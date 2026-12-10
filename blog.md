---
layout: page
title: Inner Musings
permalink: /blog/
---

<div>
  {% for post in site.posts %}
    {% if post.categories contains "booknotes" %}
    {% else %}
      <div class="entry">
        <time>{{ post.date | date: "%b %Y" }}</time>
        <div><a href="{{ post.url }}">{{ post.title }}</a>{% if post.blurb %}<span>{{ post.blurb }}</span>{% endif %}</div>
      </div>
    {% endif %}
  {% endfor %}
</div>

<div class="subscribe">
  <div class="subscribe-title">Get these directly in your inbox</div>
  <p>Thoughts on building companies, AI × Commerce, and startup lessons from someone who's scaled companies beyond $100M+.</p>
  <a href="https://rhythm.substack.com" class="button" target="_blank" rel="noopener">Subscribe</a>
</div>
