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

<section class="etc-hero" role="img" aria-label="Paysage forestier">
  <div class="etc-hero-inner">
    <h1 class="etc-hero-title">Marie-Léa Pouliquen</h1>
    <p class="etc-hero-sub">Doctorante en sciences de la Terre et de l'environnement · Université de Rennes</p>
  </div>
</section>

<section class="etc-band">
  <div class="container etc-cols">
    <a class="etc-col" href="{{ '/about/' | relative_url }}">
      <span class="etc-icon"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c1.5-4 4.5-6 8-6s6.5 2 8 6"/></svg></span>
      <h2>À propos</h2>
      <p>Titulaire d'un double diplôme en ingénierie et en géosciences, je me suis d'abord spécialisée dans l'étude des processus physiques atmosphériques et océaniques, puis j'ai enseigné les sciences de la Terre et de l'environnement…</p>
      <span class="etc-more">Lire la suite</span>
    </a>
    <a class="etc-col" href="{{ '/cap-nature/' | relative_url }}">
      <span class="etc-icon"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M5 19c8 0 14-6 14-14-8 0-14 6-14 14z"/><path d="M5 19l7-7"/></svg></span>
      <h2>Projet doctoral</h2>
      <p>À l'heure où l'exposition quotidienne à la nature se raréfie, ma thèse examine les conditions dans lesquelles des technologies mobiles peuvent contribuer à renouveler l'expérience de la nature et la connexion au vivant, en contexte urbain…</p>
      <span class="etc-more">Lire la suite</span>
    </a>
    <a class="etc-col" href="{{ '/terra-klima/' | relative_url }}">
      <span class="etc-icon"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c3 3.2 3 14.8 0 18M12 3c-3 3.2-3 14.8 0 18"/></svg></span>
      <h2>Terra Klima</h2>
      <p>Une formation pour comprendre le système climatique à l'heure de l'Anthropocène : processus climatiques fondamentaux et pensée systémique, à destination des futurs professionnels de tous secteurs…</p>
      <span class="etc-more">Lire la suite</span>
    </a>
  </div>
</section>

<section class="container etc-news">
<h2>Dernières actualités</h2>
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
