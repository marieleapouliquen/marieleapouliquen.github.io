---
lang: fr
permalink: /cap-nature/en-images/
full_width: true
layout: cap-nature
title: "En images"
description: "Les Ateliers Cap Nature en images : sorties d'écoute et d'observation, retours en salle"
---

{%- assign photos = "cour-du-lycee|Exploration de la cour du lycée,paroi-rocheuse|Écoute des oiseaux au pied d'une paroi rocheuse,talus-arbore|Enregistrement à la parabole sur un talus arboré,sous-les-arbres|Écoute sous les arbres et mesure du niveau sonore,parc-du-campus|Écoute à la parabole dans le parc du campus,jardin-arbres|Repérage des oiseaux dans un jardin,retours-en-salle-1|Retours en salle : mise en commun des observations,retours-en-salle-2|Retours en salle : réalisation d'une carte sensible" | split: "," -%}

<div class="page-wrapper page-wrapper--single">
  <div class="content gallery-page">
    <h1>En images</h1>

    <div class="cn-gallery">
      {%- for p in photos -%}
      {%- assign parts = p | split: "|" -%}
      <a class="cn-gallery-item" href="{{ '/assets/cap-nature/img/en-images/' | append: parts[0] | append: '.jpg' | relative_url }}" target="_blank" rel="noopener">
        <img src="{{ '/assets/cap-nature/img/en-images/' | append: parts[0] | append: '.jpg' | relative_url }}" alt="{{ parts[1] }}" loading="lazy">
      </a>
      {%- endfor -%}
    </div>
  </div>
</div>

<div class="cn-site-main">
  {% include cap-nature/partenaires.html %}
</div>
