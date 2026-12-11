---
layout: page
title: Book Notes
permalink: /book-notes/
---

{% include shelf.html %}

<div class="shelf-list">
  {% for post in site.posts %}
    {% if post.categories contains "booknotes" %}
      <div class="entry">
        <time>{{ post.date | date: "%b %Y" }}</time>
        <div><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title | remove: " - Book Notes" }}</a>{% if post.book_author %}<span>{{ post.book_author }}</span>{% endif %}</div>
      </div>
    {% endif %}
  {% endfor %}
</div>
