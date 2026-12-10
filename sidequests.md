---
layout: default
title: Sidequests
permalink: /sidequests/
published: false
---

<div class="row">
  <div class="main">
    <h1>Sidequests</h1>
    <p class="whisper">Writing down ideas and shipping them has become so easy that whatever ideas we had can actually become realities — if you just <em>whisper to the AI Gods</em>.</p>
    <p class="soft">Sidequests are essentially projects. Whatever I build goes here.</p>
    {% include quests.html %}
  </div>
  <aside class="side">
    {% assign shipped = site.data.sidequests | where: "status", "shipped" %}
    {% assign wip = site.data.sidequests | where: "status", "in progress" %}
    {% assign dropped = site.data.sidequests | where: "status", "abandoned" %}
    <p><b>How to read this log.</b> Each quest gets a number, one line, and a status: <b>shipped</b>, <b>in progress</b>, or <b>abandoned</b>. Abandoned ones stay on the page.</p>
    <p><b>Tally.</b> {{ shipped | size }} shipped · {{ wip | size }} in progress · {{ dropped | size }} abandoned.</p>
  </aside>
</div>
