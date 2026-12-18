---
title: Strava Dashboard | Arnau Garriga Riba
lang: ca
---

<link rel="stylesheet" href="/custom.css">

<nav class="site-nav project-nav" aria-label="Navegació principal">
  <a class="site-nav__brand" href="/">AG<span>.</span></a>
  <div class="site-nav__links">
    <a href="/#projectes">Projectes</a>
    <a href="/#skills">Skills</a>
    <a href="/#sobre-mi">Sobre mi</a>
    <a href="/#contacte">Contacte</a>
  </div>
</nav>

<div class="portfolio project-page">
  <header class="project-hero">
    <a class="project-back-link" href="/#projectes">← Tots els projectes</a>
    <p class="eyebrow">01 · Dades · Visualització</p>
    <h1>Strava Dashboard</h1>
    <p class="project-hero__intro">Un dashboard interactiu fet amb Python i Power BI per explorar les meves activitats, rutes i estadístiques de Strava.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Strava_project">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#detalls">Explora el projecte <span aria-hidden="true">↓</span></a>
    </div>
    <div class="project-meta"><span>Publicat el 8 de juny de 2024</span><span>Python · Power BI · GPX</span></div>
  </header>

  <article class="project-content" id="detalls">
    <p>En aquest projecte he descarregat l’arxiu amb les dades de les meves activitats i estadístiques de Strava. Amb Python he transformat aquestes dades i he creat diversos conjunts de dades per alimentar un dashboard interactiu a Power BI.</p>

    <h2>Preparació de les dades</h2>
    <p>Els scripts, disponibles al <a href="https://github.com/arnaugr55/Strava_project">repositori del projecte</a>, transformen els fitxers d’activitats i preparen les dades per al dashboard:</p>
    <ol>
      <li><strong>script_principal.py</strong> recorre els fitxers GPX i registra els municipis visitats i les muntanyes pujades.</li>
      <li><strong>activities_csv.py</strong> adapta el fitxer d’activitats de Strava per treballar-hi còmodament.</li>
      <li><strong>create_json_gpx.py</strong> desa en format JSON les coordenades dels recorreguts.</li>
      <li><strong>poblacions.py</strong> enriqueix les dades dels municipis amb informació addicional.</li>
    </ol>
    <p>Els scripts estan comentats pas a pas al repositori.</p>

    <h2>El dashboard</h2>
    <p>El dashboard està organitzat en dues pàgines interactives.</p>

    <h3>General</h3>
    <figure class="project-figure">
      <img src="/Strava/resources/captura_01.png" alt="Vista general del dashboard d'activitats de Strava" loading="lazy">
      <figcaption>Resum d’activitats, recorreguts i estadístiques generals.</figcaption>
    </figure>
    <p>Aquesta pàgina reuneix:</p>
    <ul>
      <li>Totals d’activitats, distància, temps, desnivell positiu i muntanyes pujades.</li>
      <li>Mapa interactiu dels recorreguts, amb informació de cada punt, com ara l’altitud, la data i la distància.</li>
      <li>Les activitats més llargues, ràpides, duradores i amb més desnivell.</li>
      <li>Una taula ordenable amb el detall de cada activitat.</li>
      <li>Classificacions geogràfiques de municipis, comarques i províncies segons els quilòmetres recorreguts.</li>
    </ul>
    <p>Els filtres per data i distància permeten explorar les activitats i actualitzen la informació de la pàgina. També es pot seleccionar una activitat o un territori per veure’n els recorreguts corresponents.</p>

    <h3>Mapes i estadístiques</h3>
    <figure class="project-figure">
      <img src="/Strava/resources/captura_02.png" alt="Mapes i estadístiques del dashboard de Strava" loading="lazy">
      <figcaption>Estadístiques temporals, territorials i de muntanya.</figcaption>
    </figure>
    <p>Aquesta pàgina inclou un mapa de muntanyes pujades amb dades d’altitud, ascensos i temps; gràfiques de distància i temps per mes i any; activitat per hora del dia; i mapes de municipis i comarques recorreguts.</p>
    <p>Es pot filtrar per data, període, municipi o comarca. Els filtres actualitzen els gràfics i els mapes relacionats.</p>

    <h2>Demostració</h2>
    <div class="project-embed">
      <iframe src="https://www.linkedin.com/embed/feed/update/urn:li:activity:7205284381215625216" title="Vídeo de demostració del dashboard de Strava" loading="lazy" allowfullscreen></iframe>
    </div>
    <p class="project-callout">T’interessa fer un dashboard semblant amb les teves dades? <a href="mailto:agarrigariba@gmail.com">Escriu-me i en parlem</a>.</p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Simulació%20UCL/">Següent projecte: Simulació UCL →</a></footer>
</div>
