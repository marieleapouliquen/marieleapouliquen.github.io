---
lang: fr
permalink: /cap-nature/ateliers/
full_width: true
layout: cap-nature
title: "Les Ateliers"
description: "Les deux ateliers Cap Nature : bioacoustique et microclimat"
---

<div class="ateliers" data-ateliers>
{% for a in site.data.cap_nature_ateliers %}
  <section class="atelier" id="{{ a.id }}">

    <a class="atelier-teaser" href="#{{ a.id }}">
      <span class="atelier-teaser-img" style="background-image: url('{{ a.image | relative_url }}');" role="img" aria-label="{{ a.alt }}"></span>
      <span class="atelier-teaser-body">
        <span class="atelier-eyebrow">{{ a.nom }}</span>
        <span class="atelier-teaser-title">{{ a.titre }}</span>
        <span class="atelier-teaser-lead">{{ a.lead }}</span>
        <span class="btn">Découvrir l'atelier →</span>
      </span>
    </a>

    <div class="atelier-full">
      <div class="page-wrapper">
        <aside class="sidebar">
          <p class="atelier-back"><a href="#ateliers">← Les deux ateliers</a></p>
          <h3>Sur cette page</h3>
          <ul>
            {%- for item in a.toc -%}
            <li><a href="#{{ item.id }}">{{ item.label }}</a></li>
            {%- endfor -%}
          </ul>
          {%- for b in site.data.cap_nature_ateliers -%}{%- if b.id != a.id -%}
          <h3>L'autre atelier</h3>
          <ul><li><a href="#{{ b.id }}">→ {{ b.nom }}</a></li></ul>
          {%- endif -%}{%- endfor -%}
        </aside>
        <div class="content">
          <p class="atelier-eyebrow">{{ a.nom }}</p>
          <h1>{{ a.titre }}</h1>
          <p class="page-lead">{{ a.lead }}</p>
          {% include cap-nature/atelier-{{ a.id }}.html %}
        </div>
      </div>
    </div>

  </section>
{% endfor %}
</div>

<script>
  (function () {
    var root = document.querySelector('[data-ateliers]');
    var ids = Array.prototype.map.call(root.querySelectorAll('.atelier'), function (s) { return s.id; });
    function atelierFor(hash) {
      var h = (hash || '').replace('#', '');
      if (!h) return null;
      if (ids.indexOf(h) !== -1) return h;
      var el = document.getElementById(h);
      var sec = el && el.closest ? el.closest('.atelier') : null;
      return sec ? sec.id : null;
    }
    function render(scroll) {
      var open = atelierFor(location.hash);
      root.classList.toggle('is-open', !!open);
      root.querySelectorAll('.atelier').forEach(function (s) { s.classList.toggle('is-open', s.id === open); });
      if (!scroll) return;
      var h = location.hash.replace('#', '');
      if (open && h !== open) { var t = document.getElementById(h); if (t) { t.scrollIntoView(); return; } }
      window.scrollTo(0, 0);
    }
    window.addEventListener('hashchange', function () { render(true); });
    render(location.hash.length > 1);
  })();
</script>
