---
layout: default
title: Collab 3.0 - Extras
permalink: /collab3/extras/
description: View all other happenings of Pinoy Big Brother Collab 3.0 here.
---

<section class="hero">
  <p class="kicker">Collab 3.0</p>
  <h1>Extras</h1>
  <p>Ligtask challenges, Sponsored Tasks, and Save with Maya updates.</p>
</section>

<section class="card block">
  <h2>Ligtask Challenges</h2>
  {% for task in site.data.seasons.collab3.extras.ligtasks %}
  <article class="row">
    <div>
      <strong>{{ task.title }}</strong>
      <p>{{ task.nomination }} · {{ task.mechanics }}</p>
      <p>Kapuso winner: {{ task.results.kapuso | where: "result", "winner" | map: "name" | first }}</p>
      <p>Kapamilya winner: {{ task.results.kapamilya | where: "result", "winner" | map: "name" | first }}</p>
    </div>
  </article>
  {% endfor %}
</section>

<section class="card block">
  <h2>Sponsored Tasks</h2>
  {% for task in site.data.seasons.collab3.extras.sponsored_tasks %}
  <article class="row">
    <div>
      <strong>{{ task.sponsor }} · {{ task.title }}</strong>
      <p>{{ task.mechanics }}</p>
      <p>Result: {{ task.result }}</p>
    </div>
  </article>
  {% endfor %}
</section>

<section class="card block">
  <h2>Save with Maya</h2>
  {% for entry in site.data.seasons.collab3.extras.maya %}
  <article class="row">
    <div>
      <strong>{{ entry.date }}</strong>
      <p>Total savings: ₱{{ entry.total_savings }}</p>
      {% if entry.interest_earned %}<p>Interest earned: ₱{{ entry.interest_earned }}</p>{% endif %}
      {% if entry.added %}<p>Added: ₱{{ entry.added }}</p>{% endif %}
      <p>Decision: {{ entry.decision | capitalize }}</p>
    </div>
  </article>
  {% endfor %}
</section>