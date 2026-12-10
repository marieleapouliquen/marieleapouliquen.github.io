---
lang: en
ref: home
layout: default
permalink: /en/
title: ""
description: Marie-Léa Pouliquen
---

<a href="{{ '/en/about/' | relative_url }}" class="home-identity" title="About me" aria-label="Go to the About me page">
  <header class="home-name">
    <h1>Marie-Léa Pouliquen</h1>
  </header>

  <p class="home-tagline">PhD candidate in Earth and Environmental Sciences · University of Rennes</p>

<div class="home-banner" role="img" aria-label="Forest landscape"></div>

## Explore my work

<div class="home-cards home-cards--4">

  <a href="{{ '/en/about/#research' | relative_url }}" class="home-card">
    <h3>Research</h3>
    <p>The <em>Cap Nature</em> PhD project and publications.</p>
    <span class="home-card-meta">→ See my work</span>
  </a>

  <a href="{{ '/en/teaching/' | relative_url }}" class="home-card">
    <h3>Teaching</h3>
    <p>Undergraduate climate science courses and open educational resources.</p>
    <span class="home-card-meta">→ Browse the resources</span>
  </a>

  <a href="{{ '/mediation-scientifique/' | relative_url }}" class="home-card">
    <h3>Science communication</h3>
    <p>Public talks, research summaries and a history of the climate crisis (in French).</p>
    <span class="home-card-meta">→ Explore</span>
  </a>

  <a href="{{ '/en/archives/' | relative_url }}" class="home-card">
    <h3>Archives</h3>
    <p>The Terra Klima science communication project and my former educational websites: Terra Klima, Enviro'SYA and Géosons (2019-2024).</p>
    <span class="home-card-meta">→ Browse the archives</span>
  </a>

</div>

## Latest news (in French)

<table class="news-table">
{% assign sorted_news = site.news | sort: 'date' | reverse %}
{% for item in sorted_news limit:5 %}
  <tr>
    <td class="news-date">{{ item.date | date: "%-d %b %Y" }}</td>
    <td class="news-content">
      {% if item.title %}
        <a href="{{ '/mediation-scientifique/' | relative_url }}#{{ item.date | date: '%Y-%m-%d' }}" class="news-title">{{ item.title }}</a>
      {% endif %}
      {% if item.venue %}<span class="news-venue">{{ item.venue }}</span>{% endif %}
    </td>
  </tr>
{% endfor %}
</table>
