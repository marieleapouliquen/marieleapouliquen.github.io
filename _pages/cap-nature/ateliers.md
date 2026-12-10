---
lang: fr
permalink: /cap-nature/ateliers/
full_width: true
layout: cap-nature
title: "Les Ateliers"
description: "Les deux ateliers Cap Nature : bioacoustique et microclimat"
---

<div class="acc" data-acc>
{% for a in site.data.cap_nature_ateliers %}
  <section class="acc-panel" id="{{ a.id }}" tabindex="0" aria-label="{{ a.nom }}">
    <div class="acc-cover" style="background-image: url('{{ a.image | relative_url }}');" role="img" aria-label="{{ a.alt }}"></div>
    <div class="acc-label">
      <span class="acc-label-name">{{ a.nom }}</span>
    </div>
    <div class="acc-content">
      <p class="atelier-eyebrow">{{ a.nom }}</p>
      <h1 class="acc-title">{{ a.titre }}</h1>
      {% include cap-nature/atelier-{{ a.id }}.html %}
    </div>
  </section>
{% endfor %}
</div>

<script>
  (function () {
    var acc = document.querySelector('[data-acc]');
    var panels = acc.querySelectorAll('.acc-panel');
    function activate(id) {
      acc.classList.toggle('has-active', !!id);
      panels.forEach(function (p) { p.classList.toggle('is-active', p.id === id); });
    }
    // Un clic (ou un toucher sur mobile) fige l'atelier ouvert, pour pouvoir lire sans garder la souris dessus.
    panels.forEach(function (p) {
      p.addEventListener('click', function (e) {
        if (e.target.closest('a')) return;
        if (!p.classList.contains('is-active')) { history.replaceState(null, '', '#' + p.id); activate(p.id); }
      });
      p.addEventListener('keydown', function (e) {
        if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); history.replaceState(null, '', '#' + p.id); activate(p.id); }
      });
    });
    // Adresse directe : /cap-nature/ateliers/#bioacoustique ou #microclimat
    var h = location.hash.replace('#', '');
    if (h) {
      var el = document.getElementById(h);
      var panel = el && el.closest('.acc-panel');
      if (panel) activate(panel.id);
    }
  })();
</script>
