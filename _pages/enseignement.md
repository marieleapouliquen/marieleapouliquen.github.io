---
lang: fr
ref: teaching
layout: default
permalink: /enseignement/
title: Climat et dynamique des enveloppes fluides
subtitle: Formation avancée · Université de Rennes
description: Climat et Dynamique des Enveloppes Fluides, cours de climatologie physique à l'Université de Rennes (Licence 2 – Licence 3)
subnav: cours_nav
---

<img src="{{ '/assets/img/enseignement-def.jpg' | relative_url }}" alt="Système convectif au-dessus de l'océan" loading="lazy">

## Présentation {#presentation}

<p class="course-facts">Université de Rennes · Licence 2 – Licence 3 (STE / SVT / CPES) · 2025-2026 · Cours magistraux 9 h + travaux dirigés 8 h · 3 ECTS</p>

Ce module constitue une introduction à la climatologie physique. Il vise à comprendre le fonctionnement du système climatique comme système couplé Terre-atmosphère-océan à partir des lois fondamentales de la physique : la source d'énergie du climat (rayonnement solaire), le bilan radiatif terrestre, le rôle de l'atmosphère et des gaz à effet de serre, la dynamique de l'atmosphère et la circulation océanique.

Ce cours constitue un socle fondamental de la climatologie. Il prépare aux enseignements de climatologie avancée, de météorologie et d'océanographie physique.

**Prérequis :** physique de niveau lycée scientifique (énergie, température, pression) ; notions de mathématiques (fonctions, puissances, équations simples).

## Objectifs pédagogiques {#objectifs}

<div class="course-goals">
  <div>
    <h3>Connaissances</h3>
    <ul>
      <li>Définir scientifiquement le climat et le distinguer de la météo (définition statistique sur au moins 30 ans)</li>
      <li>Expliquer l'origine énergétique du climat terrestre</li>
      <li>Comprendre et calculer un bilan radiatif</li>
      <li>Décrire le mécanisme physique de l'effet de serre naturel</li>
      <li>Interpréter la circulation atmosphérique globale</li>
      <li>Comprendre le rôle thermique des océans dans la régulation climatique</li>
    </ul>
  </div>
  <div>
    <h3>Compétences scientifiques</h3>
    <ul>
      <li>Manipuler les ordres de grandeur énergétiques (W·m⁻²)</li>
      <li>Utiliser les lois physiques : Stefan-Boltzmann, Wien, gaz parfaits, équilibre hydrostatique</li>
      <li>Interpréter graphiques et climatogrammes</li>
      <li>Relier processus physiques et observations climatiques</li>
    </ul>
  </div>
  <div>
    <h3>Compétences méthodologiques</h3>
    <ul>
      <li>Construire un raisonnement physique</li>
      <li>Réaliser un modèle simple du système climatique</li>
      <li>Lire une carte climatique (Köppen, circulation générale)</li>
      <li>Quantifier un phénomène naturel</li>
    </ul>
  </div>
</div>

## Organisation du cours {#organisation}

<div class="course-parts">
  <div>
    <p class="course-part-num">Partie I</p>
    <h3>Énergie et bilan radiatif</h3>
    <ul><li>Définition du climat</li><li>Source d'énergie du climat</li><li>Propriétés du rayonnement</li><li>Bilan radiatif terrestre</li><li>Effet de serre</li><li>Forçage radiatif et variations climatiques</li></ul>
  </div>
  <div>
    <p class="course-part-num">Partie II</p>
    <h3>Dynamique de l'atmosphère</h3>
    <ul><li>Structure verticale de l'atmosphère</li><li>Échanges surface-atmosphère</li><li>Convection atmosphérique</li><li>Force de Coriolis</li><li>Circulation générale</li><li>Phénomènes saisonniers (moussons)</li></ul>
  </div>
  <div>
    <p class="course-part-num">Partie III</p>
    <h3>Dynamique de l'océan</h3>
    <ul><li>L'hydrosphère</li><li>Propriétés thermiques de l'océan</li><li>Stratification océanique</li><li>Rôle climatique des océans</li></ul>
  </div>
</div>

## Supports de cours {#supports}

<div class="deck-viewer">
  <div class="deck-tabs" role="tablist">
    <button type="button" role="tab" class="active" aria-selected="true" data-src="{{ '/assets/pdf/cours-climat-seance-1-energie.pdf' | relative_url }}"><span>Partie I</span> Énergie du système climatique</button>
    <button type="button" role="tab" aria-selected="false" data-src="{{ '/assets/pdf/cours-climat-seance-2-atmosphere.pdf' | relative_url }}"><span>Partie II</span> Dynamique de l'atmosphère</button>
    <button type="button" role="tab" aria-selected="false" data-src="{{ '/assets/pdf/cours-climat-seance-3-ocean.pdf' | relative_url }}"><span>Partie III</span> Dynamique de l'océan</button>
  </div>
  <div class="deck-frame deck-frame--pdf">
    <iframe src="{{ '/assets/pdf/cours-climat-seance-1-energie.pdf' | relative_url }}#view=FitH&navpanes=0&pagemode=none" title="Support de cours" loading="lazy"></iframe>
  </div>
  <p class="deck-help">Faites défiler le document dans la fenêtre. <a class="deck-full" href="{{ '/assets/pdf/cours-climat-seance-1-energie.pdf' | relative_url }}" target="_blank" rel="noopener">Ouvrir le PDF ↗</a></p>
</div>

<script>
  (function () {
    var v = document.querySelector('.deck-viewer'); if (!v) return;
    var f = v.querySelector('iframe'), full = v.querySelector('.deck-full');
    v.querySelectorAll('.deck-tabs button').forEach(function (b) {
      b.addEventListener('click', function () {
        v.querySelectorAll('.deck-tabs button').forEach(function (o) { o.classList.toggle('active', o === b); o.setAttribute('aria-selected', o === b); });
        f.src = b.dataset.src + '#view=FitH&navpanes=0&pagemode=none'; full.href = b.dataset.src;
      });
    });
  })();
</script>

<hr class="tk-sep">

## Ressources externes {#ressources}

<div class="external-resources">

  <a href="https://interactive-atlas.ipcc.ch/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">IPCC Interactive Atlas <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Atlas interactif du 6<sup>e</sup> rapport du GIEC : projections climatiques régionales selon les scénarios SSP.</span>
  </a>

  <a href="https://en-roads.climateinteractive.org/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">En-ROADS <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Simulateur de scénarios climatiques développé par Climate Interactive et le MIT.</span>
  </a>

  <a href="https://climatereanalyzer.org/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">Climate Reanalyzer <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Visualisation en temps réel des données climatiques mondiales (températures, anomalies).</span>
  </a>

  <a href="https://carbon.manchester.ac.uk/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">Carbon Savings Tool <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Calculateur d'empreinte carbone des trajets (avion, train, voiture) — Université de Manchester.</span>
  </a>

  <a href="https://climateactiontracker.org/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">Climate Action Tracker <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Évaluation indépendante des engagements climatiques nationaux face aux objectifs de l'Accord de Paris.</span>
  </a>

  <a href="https://www.carbonbrief.org/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">Carbon Brief <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Journalisme scientifique rigoureux sur le climat, l'énergie et les politiques publiques.</span>
  </a>

  <a href="https://meteofrance.com/climat/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">Météo-France — Climat <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Ressources francophones de Météo-France : observations, projections, indicateurs climatiques.</span>
  </a>

  <a href="https://www.ipsl.fr/" target="_blank" rel="noopener" class="external-resource">
    <span class="resource-name">IPSL — Institut Pierre-Simon Laplace <span class="external-arrow">↗</span></span>
    <span class="resource-desc">Laboratoire de référence en sciences du climat en France. Articles, modèles, données.</span>
  </a>

</div>

