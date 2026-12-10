---
layout: default
permalink: /mediation-scientifique/
title: ""
description: Conférences, synthèses et fiches de médiation scientifique
---

# Médiation scientifique

## Conférences et synthèses

<div class="blog-list">
{% assign all_items = site.news | concat: site.syntheses | sort: 'date' | reverse %}
{% for item in all_items %}
  <article class="blog-entry{% if item.collection == 'syntheses' %} blog-entry--synthese{% endif %}" id="{{ item.date | date: '%Y-%m-%d' }}">
    <p class="blog-date">{{ item.date | date: "%-d %B %Y" }}</p>

    {% if item.collection == 'syntheses' %}
      <h2 class="blog-title"><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h2>
      {% if item.venue %}<p class="blog-venue">{{ item.venue }}</p>{% endif %}
      {% if item.summary %}
      <div class="blog-content">
        <p>{{ item.summary }}</p>
      </div>
      {% endif %}
      <a class="blog-readmore" href="{{ item.url | relative_url }}">Lire la synthèse</a>
    {% else %}
      {% if item.title %}<h2 class="blog-title">{{ item.title }}</h2>{% endif %}
      {% if item.venue %}<p class="blog-venue">{{ item.venue }}</p>{% endif %}
      <div class="blog-content">
        {{ item.content | markdownify }}
      </div>
    {% endif %}
  </article>
{% endfor %}
</div>

## Fiches Terra Klima (2020) {#fiches}

<p class="fiches-intro">Ces fiches de médiation sur le climat ont été publiées en 2020 sur la première version du site <a href="{{ '/terra-klima/' | relative_url }}">Terra Klima</a>, dont la page présente aussi les modules de cours et les outils interactifs. Elles sont restaurées ici à partir des archives ; certaines illustrations n'ont pas pu être retrouvées.</p>

<div class="fiches-themes">
{% for t in site.data.fiches_themes %}
  <section class="fiches-theme">
    <h3>{{ t.titre }}</h3>
    <ul>
    {% assign fs = site.fiches | where: "theme", t.id | sort: "date" %}
    {% for f in fs %}<li><a href="{{ f.url | relative_url }}">{{ f.title }}</a></li>{% endfor %}
    </ul>
  </section>
{% endfor %}
</div>

