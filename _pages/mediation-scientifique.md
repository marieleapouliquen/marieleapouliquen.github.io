---
layout: default
permalink: /mediation-scientifique/
title: ""
description: Conférences et une histoire de la crise climatique
---

# Médiation scientifique

## Une histoire de la crise climatique {#histoire}

<p class="histoire-intro">Série de billets publiée en 2020 sur le blog <a href="{{ '/terra-klima/' | relative_url }}">Terra Klima</a> : de la découverte des glaciations à l'émergence du GIEC, comment la science du climat a révélé le réchauffement en cours. Restaurés à partir des archives, certains billets ont perdu leurs illustrations.</p>

<ol class="histoire-list">
{% assign serie = site.histoire | sort: "ordre" %}
{% for b in serie %}  <li><a href="{{ b.url | relative_url }}">{{ b.title }}</a></li>
{% endfor %}</ol>

## Conférences

<div class="blog-list">
{% assign items = site.news | sort: 'date' | reverse %}
{% for item in items %}
  <article class="blog-entry" id="{{ item.date | date: '%Y-%m-%d' }}">
    <p class="blog-date">{% include date-fr.html date=item.date %}</p>
    {% if item.title %}<h2 class="blog-title">{% if item.link %}<a href="{{ item.link }}" target="_blank" rel="noopener" title="Voir la présentation officielle">{{ item.title }} <span class="blog-title-arrow">↗</span></a>{% else %}{{ item.title }}{% endif %}</h2>{% endif %}
    {% if item.venue %}<p class="blog-venue">{{ item.venue }}</p>{% endif %}
    <div class="blog-content">
      {{ item.content | markdownify }}
    </div>
  </article>
{% endfor %}
</div>
