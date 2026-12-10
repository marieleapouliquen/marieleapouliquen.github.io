---
layout: default
permalink: /mediation-scientifique/
title: ""
description: Le changement climatique en bref et conférences
---

# Médiation scientifique

## Le changement climatique en bref {#histoire}

<ol class="histoire-list">
{% assign serie = site.histoire | sort: "ordre" %}
{% for b in serie %}  <li><a href="{{ b.url | relative_url }}">{{ b.title }}</a></li>
{% endfor %}</ol>

## Conférences grand public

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
