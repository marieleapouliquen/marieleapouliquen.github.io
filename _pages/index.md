---
lang: fr
ref: home
layout: default
permalink: /
title: ""
description: Marie-Léa Pouliquen
---

<a href="{{ '/about/' | relative_url }}" class="home-identity" title="À propos" aria-label="Aller à la page À propos">
  <header class="home-name">
    <h1>Marie-Léa Pouliquen</h1>
  </header>

  <p class="home-tagline">Doctorante en sciences de la Terre et de l'environnement · Université de Rennes</p>

<div class="home-banner" role="img" aria-label="Paysage forestier"></div>

## Explorer mon travail

<div class="home-cards home-cards--4">

  <a href="{{ '/about/#recherche' | relative_url }}" class="home-card">
    <h3>Recherche</h3>
    <p>Thèse <em>Cap Nature</em> et publications.</p>
    <span class="home-card-meta">→ Voir mes travaux</span>
  </a>

  <a href="{{ '/enseignement/' | relative_url }}" class="home-card">
    <h3>Enseignement</h3>
    <p>Cours de climatologie en licence et ressources pédagogiques en libre accès.</p>
    <span class="home-card-meta">→ Accéder aux ressources</span>
  </a>

  <a href="{{ '/mediation-scientifique/' | relative_url }}" class="home-card">
    <h3>Médiation scientifique</h3>
    <p>Conférences grand public, synthèses et une histoire de la crise climatique.</p>
    <span class="home-card-meta">→ Découvrir</span>
  </a>

  <a href="{{ '/archives/' | relative_url }}" class="home-card">
    <h3>Archives</h3>
    <p>Le projet de médiation Terra Klima et mes anciens sites pédagogiques : Terra Klima, Enviro'SYA et Géosons (2019-2024).</p>
    <span class="home-card-meta">→ Parcourir les archives</span>
  </a>

</div>

## Dernières actualités

<table class="news-table">
{% assign sorted_news = site.news | sort: 'date' | reverse %}
{% for item in sorted_news limit:5 %}
  <tr>
    <td class="news-date">{{ item.date | date: "%d %b %Y" }}</td>
    <td class="news-content">
      {% if item.title %}
        <a href="{{ '/mediation-scientifique/' | relative_url }}#{{ item.date | date: '%Y-%m-%d' }}" class="news-title">{{ item.title }}</a>
      {% endif %}
      {% if item.venue %}<span class="news-venue">{{ item.venue }}</span>{% endif %}
    </td>
  </tr>
{% endfor %}
</table>
