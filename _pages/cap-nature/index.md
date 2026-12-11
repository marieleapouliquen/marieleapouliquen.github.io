---
lang: fr
permalink: /cap-nature/
full_width: true
layout: cap-nature
title: "Projet doctoral"
---

{%- assign photos = "cour-du-lycee|Exploration de la cour du lycée,paroi-rocheuse|Écoute des oiseaux au pied d'une paroi rocheuse,talus-arbore|Enregistrement à la parabole sur un talus arboré,sous-les-arbres|Écoute sous les arbres et mesure du niveau sonore,parc-du-campus|Écoute à la parabole dans le parc du campus,jardin-arbres|Repérage des oiseaux dans un jardin,retours-en-salle-1|Retours en salle : mise en commun des observations,retours-en-salle-2|Retours en salle : réalisation d'une carte sensible" | split: "," -%}

<div class="cn-site-main">

  <section class="section-full-bleed" style="background-color: #ffffff; padding: 2rem 0; margin: 0;">
    <div class="cn-container">
      <div class="cn-page-content" style="padding-top: 0; padding-bottom: 0;">
        <h1 class="cn-page-title">Projet doctoral</h1>
        <p class="cn-page-subtitle">mené à l'Université de Rennes (Laboratoire Géosciences Rennes)</p>
      </div>
    </div>
  </section>

  <section id="reconnecter" class="section-full-bleed cn-merged-section cn-first-section">
    <div class="cn-container">
      <div class="cn-page-content" style="padding-top: 0; padding-bottom: 0;">

        <h2 class="cn-section-title">Reconnecter les jeunes à la nature</h2>

        <figure class="page-banner" style="margin: 0 0 2.5rem 0;">
          <img src="{{ '/assets/cap-nature/img/atelier-paroi-rocheuse.jpg' | relative_url }}"
               alt="Atelier Cap Nature avec des Secondes du Lycée Jules Lesven"
               class="page-banner-img">
          <figcaption class="page-banner-credit">Atelier Cap Nature avec des Secondes du Lycée Jules Lesven — © Marie-Léa Pouliquen</figcaption>
        </figure>
        <p>Dans son évaluation mondiale de 2019,<sup><a href="#ref1">1</a></sup> la Plateforme intergouvernementale sur la biodiversité et les services écosystémiques (Intergovernmental Science-Policy Platform on Biodiversity and Ecosystem Services – IPBES) dressait un constat alarmant : la biodiversité décline à un rythme sans précédent dans l'histoire humaine. Son rapport <em>Nexus</em>, publié fin 2024,<sup><a href="#ref2">2</a></sup> va plus loin en montrant que biodiversité, climat, eau, alimentation et santé humaine forment <strong>cinq crises interconnectées</strong> — interdépendantes dans leurs causes, leurs effets et les réponses à y apporter. Pour enrayer cet effondrement, l'IPBES appelle à des <strong>« changements transformateurs »</strong>, qui touchent aussi, comme le souligne l'Office français de la biodiversité (OFB),<sup><a href="#ref3">3</a></sup> <strong>nos représentations et nos relations au vivant</strong>.</p>
        <p>Or, à l'heure où l'urbanisation s'intensifie et où les loisirs se numérisent, le contact direct avec la nature se raréfie. Ce phénomène nourrit ce que les chercheurs nomment l'<strong>amnésie environnementale</strong> (ou <em>shifting baseline syndrome</em>) : chaque génération prend pour « normal » l'environnement appauvri de son enfance, si bien que l'ampleur réelle des pertes passe inaperçue d'une génération à l'autre.<sup><a href="#ref4">4</a></sup></p>
        <p>Cette perte de lien n'est pas anodine. La recherche établit aujourd'hui que la <strong>connexion à la nature</strong> constitue un véritable levier de durabilité : elle prédit à la fois le bien-être des individus et l'adoption de comportements favorables à l'environnement.<sup><a href="#ref5">5</a></sup> Reconnecter les personnes au vivant est même décrit comme un « point de levier » pour promouvoir un modèle économique et social écologiquement soutenable.<sup><a href="#ref6">6</a></sup> <strong>Promouvoir le lien des jeunes au vivant</strong> est ainsi un enjeu à la fois éducatif et écologique.</p>

      </div>
    </div> 
  </section>

  <section id="ateliers" class="section-full-bleed cn-merged-section">
    <div class="cn-container">
      <div class="cn-page-content" style="padding-top: 0; padding-bottom: 0;">
        <h2 class="cn-section-title cn-section-title--tight">Les Ateliers Cap Nature</h2>
        <p class="cn-page-subtitle">(Re)découvrir la nature avec des capteurs participatifs</p>
        <p class="cn-page-lead"><strong>Cap Nature</strong> est un dispositif d'ateliers participatifs qui invite les jeunes à renouer avec la nature qui les entoure.</p>
      </div>
    </div>
  </section>

  <div style="height: 1.8rem;"></div>

{% include cap-nature/accordeon.html %}

  <section id="en-images" class="section-full-bleed cn-merged-section">
    <div class="cn-container">
      <div class="cn-page-content">
        <h2 class="cn-section-title">En images</h2>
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
  </section>

  <section id="references" class="section-full-bleed cn-merged-section">
    <div class="cn-container">
      <div class="cn-page-content" style="padding-top: 0; padding-bottom: 0;">
        
        <h2 class="cn-section-title cn-section-title--small">Références bibliographiques</h2>
        <ol class="references">
          <li id="ref1">IPBES (2019), <em>Résumé à l'intention des décideurs du rapport sur l'évaluation mondiale de la biodiversité et des services écosystémiques</em>. <a href="https://ofb.gouv.fr/doc/reference-urgence-pour-la-nature-et-humain-resume-a-intention-des-decideurs-du-rapport-sur" target="_blank" rel="noopener">Présentation et résumé en français (OFB)</a>.</li>
          <li id="ref2">IPBES (2024), <em>Rapport Nexus — Évaluation des interactions entre biodiversité, eau, alimentation, santé et changement climatique</em>. <a href="https://www.ipbes.net/nexus-assessment" target="_blank" rel="noopener">https://www.ipbes.net/nexus-assessment</a>.</li>
          <li id="ref3">Office français de la biodiversité, <a href="https://ofb.gouv.fr/transformer-la-relation-au-vivant-un-enjeu-de-societe-autant-que-de-biodiversite" target="_blank" rel="noopener">« Transformer la relation au vivant, un enjeu de société autant que de biodiversité »</a>.</li>
          <li id="ref4">Concept proposé par Kahn &amp; Friedman (1995) et nommé « shifting baseline syndrome » par D. Pauly, « Anecdotes and the shifting baseline syndrome of fisheries », <em>Trends in Ecology &amp; Evolution</em>, 10(10), 1995, p. 430. <a href="https://doi.org/10.1016/S0169-5347(00)89171-5" target="_blank" rel="noopener">https://doi.org/10.1016/S0169-5347(00)89171-5</a>. Voir aussi la fiche OFB : <a href="https://ofb.gouv.fr/amnesie-environnementale-et-la-diminution-des-experiences-de-nature" target="_blank" rel="noopener">« L'amnésie environnementale et la diminution des expériences de nature »</a>.</li>
          <li id="ref5">G. Barragan-Jason et al., « Human–nature connectedness as a pathway to sustainability: a global meta-analysis », <em>Conservation Letters</em>, 15(1), 2022, e12852. <a href="https://doi.org/10.1111/conl.12852" target="_blank" rel="noopener">https://doi.org/10.1111/conl.12852</a></li>
          <li id="ref6">C. D. Ives et al., « Human–nature connection: a multidisciplinary review », <em>Current Opinion in Environmental Sustainability</em>, 26-27, 2017, p. 106-113. <a href="https://doi.org/10.1016/j.cosust.2017.05.005" target="_blank" rel="noopener">https://doi.org/10.1016/j.cosust.2017.05.005</a></li>
        </ol>

      </div>
    </div>
  </section>

  {% include cap-nature/partenaires.html %}

</div>
