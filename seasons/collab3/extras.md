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
  {% assign is_final = false %}
  {% if task.id == "3c" or task.final %}
    {% assign is_final = true %}
  {% endif %}
  <div class="tally-grid">
    {% for g in task.groups %}
      {% if is_final %}
        {% if g.result == "saved" or g.place == 1 %}
          {% assign card_class = "tally-ligtask-winner" %}
          {% assign status = "winner" %}
        {% else %}
          {% assign card_class = "tally-ligtask-failed" %}
          {% assign status = "eliminated" %}
        {% endif %}
      {% else %}
        {% if g.place == 5 or g.eliminated %}
          {% assign card_class = "tally-ligtask-failed" %}
          {% assign status = "eliminated" %}
        {% else %}
          {% assign card_class = "tally-safe" %}
          {% assign status = "to_next_round" %}
        {% endif %}
      {% endif %}
      <article class="tally-card {{ card_class }}">
        <h3>{{ g.name }}</h3>
        {% unless is_final %}
          <p class="tally-label">{{ g.place | ordinal }} place</p>
        {% endunless %}
        <p class="tally-label">{{ g.members | join: ", " }}</p>
        {% include status-badge.html status=status %}
      </article>
    {% endfor %}
  </div>
{% elsif task.type == "matchup" %}
  {% for m in task.matchups %}
  <article class="nom-board">
    <h4>{{ m.team_a }} {{ m.score_a }} – {{ m.score_b }} {{ m.team_b }}</h4>
    <div class="tally-grid">
      {% for r in m.rounds %}
        {% if r.a_score > r.b_score %}
          {% assign a_class = "tally-ligtask-winner" %}
          {% assign b_class = "tally-ligtask-failed" %}
          {% assign a_status = "winner" %}
          {% assign b_status = "failed" %}
        {% elsif r.b_score > r.a_score %}
          {% assign a_class = "tally-ligtask-failed" %}
          {% assign b_class = "tally-ligtask-winner" %}
          {% assign a_status = "failed" %}
          {% assign b_status = "winner" %}
        {% else %}
          {% assign a_class = "tally-safe" %}
          {% assign b_class = "tally-safe" %}
          {% assign a_status = "tied" %}
          {% assign b_status = "tied" %}
        {% endif %}
        {% assign hm_a = site.data.seasons.collab3.housemates | where: "display_name", r.a | first %}
        {% assign hm_b = site.data.seasons.collab3.housemates | where: "display_name", r.b | first %}
        <article class="tally-card {{ a_class }}">
          <p class="tally-label">Round {{ forloop.index }}</p>
          {% if hm_a %}
            {% include housemate-photo.html id=hm_a.id alt=hm_a.display_name season="collab3" %}
          {% else %}
            <img class="hm-photo" src="{{ '/assets/img/misc/misc_hm.png' | relative_url }}" alt="{{ r.a }}">
          {% endif %}
          <h3>{{ r.a }}</h3>
          <p class="tally-label">{{ r.a_score }}</p>
          {% include status-badge.html status=a_status %}
        </article>
        <article class="tally-card {{ b_class }}">
          <p class="tally-label">Round {{ forloop.index }}</p>
          {% if hm_b %}
            {% include housemate-photo.html id=hm_b.id alt=hm_b.display_name season="collab3" %}
          {% else %}
            <img class="hm-photo" src="{{ '/assets/img/misc/misc_hm.png' | relative_url }}" alt="{{ r.b }}">
          {% endif %}
          <h3>{{ r.b }}</h3>
          <p class="tally-label">{{ r.b_score }}</p>
          {% include status-badge.html status=b_status %}
        </article>
      {% endfor %}
    </div>
  </article>
  {% endfor %}
  <p><strong>Advanced:</strong> {{ task.advanced | join: ", " }}</p>
  <p><strong>Eliminated:</strong> {{ task.eliminated | join: ", " }}</p>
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
  {% assign maya_sorted = site.data.seasons.collab3.extras.maya | sort: "date" | reverse %}
  {% for entry in maya_sorted %}
  <article class="maya-card">
    <div class="maya-date">{{ entry.date }}</div>
    <div class="maya-row">
      <div class="maya-box maya-savings">
        <span class="maya-label">Current savings</span>
        <strong>₱{{ entry.total_savings }}</strong>
      </div>
      {% if entry.interest_earned %}
      <div class="maya-box maya-interest">
        <span class="maya-label">Interest earned</span>
        <strong>₱{{ entry.interest_earned }}</strong>
      </div>
      {% endif %}
      {% if entry.added %}
      <div class="maya-box maya-added">
        <span class="maya-label">Funds added</span>
        <strong>₱{{ entry.added }}</strong>
      </div>
      {% endif %}
      <div class="maya-box maya-decision maya-decision-{{ entry.decision }}">
        <span class="maya-label">Decision</span>
        <strong>{{ entry.decision | capitalize }}</strong>
      </div>
    </div>
    {% if entry.decision == "spend" and entry.note %}
    <p class="maya-note">Spent on: {{ entry.note }}</p>
    {% elsif entry.note %}
    <p class="maya-note">{{ entry.note }}</p>
    {% endif %}
  </article>
  {% endfor %}
</section>