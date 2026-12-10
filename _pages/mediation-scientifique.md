---
layout: default
permalink: /mediation-scientifique/
title: ""
description: Conférences, synthèses et une histoire de la crise climatique
---

# Médiation scientifique

## Une histoire de la crise climatique {#histoire}

<p class="histoire-intro">Série de billets publiée en 2020 sur le blog <a href="{{ '/terra-klima/' | relative_url }}">Terra Klima</a> : de la découverte des glaciations à l'émergence du GIEC, comment la science du climat a révélé le réchauffement en cours. Restaurés à partir des archives, certains billets ont perdu leurs illustrations.</p>

<ol class="histoire-list">
{% assign serie = site.histoire | sort: "ordre" %}
{% for b in serie %}  <li><a href="{{ b.url | relative_url }}">{{ b.title }}</a></li>
{% endfor %}</ol>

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
