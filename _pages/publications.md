---
layout: default
permalink: /publications/
title: Publications
description: Articles publiés dans des revues à comité de lecture
---

<p class="pubs-intro">Articles publiés dans des revues à comité de lecture, du plus récent au plus ancien.</p>

<input type="search" class="pubs-filter" placeholder="Filtrer (titre, auteur, revue…)" aria-label="Filtrer les publications">

<div class="pubs">
{% assign groups = site.data.publications | group_by: "year" %}
{% for g in groups %}
  <section class="pubs-year">
    <h2 class="pubs-year-label">{{ g.name }}</h2>
    <ol class="pubs-list">
    {% for p in g.items %}
      <li class="pub">
        <p class="pub-title">{{ p.title }}</p>
        <p class="pub-authors">{% for a in p.authors %}{% if a == "Marie-Léa Pouliquen" %}<span class="pub-me">{{ a }}</span>{% else %}{{ a }}{% endif %}{% unless forloop.last %}{% if forloop.rindex == 2 %}, et {% else %}, {% endif %}{% endunless %}{% endfor %}</p>
        <p class="pub-venue"><em>{{ p.venue }}</em>{% if p.details %}, {{ p.details }}{% endif %} · {{ p.month }} {{ p.year }}</p>
        <div class="pub-buttons">
          {% if p.abstract %}<button type="button" class="pub-btn pub-abs-toggle" aria-expanded="false">Résumé</button>{% endif %}
          <a class="pub-btn" href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener">DOI</a>
        </div>
        {% if p.abstract %}<div class="pub-abstract" hidden><p>{{ p.abstract }}</p></div>{% endif %}
      </li>
    {% endfor %}
    </ol>
  </section>
{% endfor %}
</div>

<p class="pubs-empty" hidden>Aucune publication ne correspond à ce filtre.</p>

<script>
  document.querySelectorAll('.pub-abs-toggle').forEach(function (b) {
    b.addEventListener('click', function () {
      var box = b.closest('.pub').querySelector('.pub-abstract');
      box.hidden = !box.hidden;
      b.setAttribute('aria-expanded', String(!box.hidden));
      b.classList.toggle('is-open', !box.hidden);
    });
  });
  (function () {
    var input = document.querySelector('.pubs-filter');
    var norm = function (s) { return s.toLowerCase().normalize('NFD').replace(/[̀-ͯ]/g, ''); };
    input.addEventListener('input', function () {
      var q = norm(input.value.trim()), total = 0;
      document.querySelectorAll('.pubs-year').forEach(function (sec) {
        var shown = 0;
        sec.querySelectorAll('.pub').forEach(function (li) {
          var ok = !q || norm(li.textContent).indexOf(q) !== -1;
          li.hidden = !ok; if (ok) shown++;
        });
        sec.hidden = shown === 0; total += shown;
      });
      document.querySelector('.pubs-empty').hidden = total !== 0;
    });
  })();
</script>
