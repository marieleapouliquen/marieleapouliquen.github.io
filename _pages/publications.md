---
layout: default
permalink: /publications/
title: Publications
description: Articles publiés dans des revues à comité de lecture
---

{% assign groups = site.data.publications | group_by: "year" %}
{% for g in groups %}
<h2 class="pubs-year">{{ g.name }}</h2>

{% for p in g.items %}
<div class="publication">
  <p class="pub-title">{{ p.title }}</p>
  <p class="pub-authors">{{ p.authors }} ({{ p.year }})</p>
  <p class="pub-venue">{{ p.venue }}{% if p.details %}, {{ p.details }}{% endif %}</p>
  <p class="pub-links">
    {% if p.abstract %}<button type="button" class="pub-tab" data-panel="abstract" aria-expanded="false">Abstract</button>{% endif %}
    {% if p.resume %}<button type="button" class="pub-tab" data-panel="resume" aria-expanded="false">Résumé</button>{% endif %}
    <a class="external-link" href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener">doi:{{ p.doi }} ↗</a>
  </p>
  {% if p.abstract %}<div class="pub-panel" data-panel="abstract" lang="en" hidden><p>{{ p.abstract }}</p></div>{% endif %}
  {% if p.resume %}<div class="pub-panel" data-panel="resume" lang="fr" hidden><p>{{ p.resume }}</p></div>{% endif %}
</div>
{% endfor %}
{% endfor %}

<script>
  document.querySelectorAll('.publication').forEach(function (pub) {
    var tabs = pub.querySelectorAll('.pub-tab');
    tabs.forEach(function (tab) {
      tab.addEventListener('click', function () {
        var opening = tab.getAttribute('aria-expanded') !== 'true';
        tabs.forEach(function (t) { t.setAttribute('aria-expanded', 'false'); });
        pub.querySelectorAll('.pub-panel').forEach(function (panel) {
          panel.hidden = !(opening && panel.dataset.panel === tab.dataset.panel);
        });
        if (opening) tab.setAttribute('aria-expanded', 'true');
      });
    });
  });
</script>
