---
layout: default
title: What do you want to do before you die?
permalink: /bucket-list/
---

{% assign total = site.data.bucket_list | size %}
{% assign done = site.data.bucket_list | where: "done", true | size %}
<div class="row">
  <div class="main">
    <h1>{{ page.title }}</h1>
    <p>My core life philosophy is to be <strong>1% better every day</strong>.</p>
    <p>Here's a list of things that I wish to do before I die — <strong>{{ done }} down, {{ total | minus: done }} to go!</strong></p>
  </div>
  <aside class="side">
    <p><b>Progress — {{ done }} of {{ total }}.</b>
      <span class="tally">{% for b in site.data.bucket_list %}<i{% if b.done %} class="d"{% endif %}></i>{% endfor %}</span></p>
  </aside>
</div>

<h2 class="sec wide">My Bucket List</h2>
<ol class="board">
  {% for b in site.data.bucket_list %}
  <li{% if b.done %} class="done"{% endif %}>
    <span class="n">{{ forloop.index | prepend: "0" | slice: -2, 2 }}</span>
    {% if b.url %}<a href="{{ b.url }}">{{ b.item }}</a>{% else %}<span class="t">{{ b.item }}</span>{% endif %}
    {% if b.done %}<span class="mark">Done{% if b.url %} · read the story &rarr;{% endif %}</span>{% endif %}
  </li>
  {% endfor %}
</ol>

<div class="board-image">
  <img src="/images/bucket-list.png" alt="Bucket List - All Items Complete! A Life Well Lived">
</div>
