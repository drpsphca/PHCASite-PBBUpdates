---
layout: default
title: Collab 3.0 - Extras
permalink: /collab3/extras/
description: View all other happenings of Pinoy Big Brother Collab 3.0 here.
---

<section class="hero">
  <p class="kicker">PBB Collab 3.0</p>
  <h1>Extras</h1>
  <p>Ligtask challenges, Sponsored Tasks, and Save with Maya updates.</p>
</section>

<section class="card block">
  <h2>Ligtask Challenges</h2>
  {% for task in site.data.seasons.collab3.extras.ligtasks %}
<article class="nom-board">
  <h3>{{ task.title }}</h3>
  <p class="mono">{{ task.nomination }}</p>
  <p>{{ task.mechanics }}</p>

  {% if task.type == "group" %}
    <div class="tally-grid">
      {% for g in task.groups %}
        <article class="tally-card {% if g.place == 1 %}tally-ligtask-winner{% elsif g.eliminated %}tally-ligtask-failed{% else %}tally-safe{% endif %}">
          <h3>{{ g.name }}</h3>
          <p class="tally-label">{{ g.place | ordinal }} place</p>
          <p class="tally-label">{{ g.members | join: ", " }}</p>
          {% if g.place == 1 %}
            {% include status-badge.html status="winner" %}
          {% elsif g.eliminated %}
            {% include status-badge.html status="failed" %}
          {% else %}
            {% include status-badge.html status="safe" %}
          {% endif %}
        </article>
      {% endfor %}
    </div>
  {% else %}
    <h4>Kapuso</h4>
    <div class="tally-grid">
      {% for r in task.results.kapuso %}
        {% assign hm = site.data.seasons.collab3.housemates | where: "display_name", r.name | first %}
        <article class="tally-card{% if r.result == 'winner' %} tally-ligtask-winner{% else %} tally-ligtask-failed{% endif %}">
          {% if hm %}
            {% include housemate-photo.html id=hm.id alt=hm.display_name season="collab3" %}
          {% else %}
            <img class="hm-photo" src="{{ '/assets/img/misc/misc_hm.png' | relative_url }}" alt="{{ r.name }}">
          {% endif %}
          <h3>{{ r.name }}</h3>
          <p class="tally-label">{% if r.time %}{{ r.time }}{% elsif r.score %}{{ r.score }}{% else %}—{% endif %}</p>
          {% if r.result == "winner" %}
            {% include status-badge.html status="winner" %}
          {% else %}
            {% include status-badge.html status="failed" %}
          {% endif %}
        </article>
      {% endfor %}
    </div>

    <h4>Kapamilya</h4>
    <div class="tally-grid">
      {% for r in task.results.kapamilya %}
        {% assign hm = site.data.seasons.collab3.housemates | where: "display_name", r.name | first %}
        <article class="tally-card{% if r.result == 'winner' %} tally-ligtask-winner{% else %} tally-ligtask-failed{% endif %}">
          {% if hm %}
            {% include housemate-photo.html id=hm.id alt=hm.display_name season="collab3" %}
          {% else %}
            <img class="hm-photo" src="{{ '/assets/img/misc/misc_hm.png' | relative_url }}" alt="{{ r.name }}">
          {% endif %}
          <h3>{{ r.name }}</h3>
          <p class="tally-label">{% if r.time %}{{ r.time }}{% elsif r.score %}{{ r.score }}{% else %}—{% endif %}</p>
          {% if r.result == "winner" %}
            {% include status-badge.html status="winner" %}
          {% else %}
            {% include status-badge.html status="failed" %}
          {% endif %}
        </article>
      {% endfor %}
    </div>
  {% endif %}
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