---
lang: fr
ref: home
layout: default
permalink: /
title: ""
full_width: true
show_brand: true
description: Marie-Léa Pouliquen
---

<div class="container home-v3">

<div class="hv-hero" role="img" aria-label="Paysage forestier">
  <div class="hv-hero-text">
    <p class="hv-hero-kicker">Université de Rennes · Géosciences Rennes</p>
    <p class="hv-hero-title">Doctorante en sciences de la Terre et de l'environnement</p>
  </div>
</div>

<section class="hv-section hv-about">
<p class="hv-label">À propos</p>
{% include about-bio.html %}
</section>

<section class="hv-section hv-explore">
<p class="hv-label">Explorer mon travail</p>
<div class="home-tk-wrap">
<a href="{{ '/terra-klima/' | relative_url }}" class="home-tk" aria-label="Découvrir la formation Terra Klima">
  <img src="{{ '/assets/img/terra-klima-globe.png' | relative_url }}" alt="" class="home-tk-logo">
  <div class="home-tk-text">
    <p class="home-tk-eyebrow">Formation</p>
    <h2>Terra Klima</h2>
    <p class="home-tk-tagline">Comprendre le système climatique à l'heure de l'Anthropocène</p>
    <p>Une introduction aux processus climatiques fondamentaux et à la pensée systémique, pour former les futurs professionnels de tous secteurs. Présentations des séances et outils interactifs en ligne.</p>
    <span class="home-tk-cta">Découvrir la formation →</span>
  </div>
</a>
</div>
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
    <h3>Conférences</h3>
    <p>Conférences grand public sur le climat et l'environnement.</p>
    <span class="home-card-meta">→ Découvrir</span>
  </a>

  <a href="{{ '/archives/' | relative_url }}" class="home-card">
    <h3>Archives</h3>
    <p>Mes anciens sites pédagogiques : Terra Klima, Enviro'SYA et Géosons (2019-2024).</p>
    <span class="home-card-meta">→ Parcourir les archives</span>
  </a>

</div>
</section>

<section class="hv-section hv-news">
<p class="hv-label">Dernières actualités</p>
<table class="news-table">
{% assign sorted_news = site.news | sort: 'date' | reverse %}
{% for item in sorted_news limit:5 %}
  <tr>
    <td class="news-date">{% include date-fr.html date=item.date %}</td>
    <td class="news-content">
      {% if item.title %}
        <a href="{{ '/mediation-scientifique/' | relative_url }}#{{ item.date | date: '%Y-%m-%d' }}" class="news-title">{{ item.title }}</a>
      {% endif %}
      {% if item.venue %}<span class="news-venue">{{ item.venue }}</span>{% endif %}
    </td>
  </tr>
{% endfor %}
</table>
</section>

</div>
