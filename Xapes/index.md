---
title: Col·lecció de xapes | Arnau Garriga Riba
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
    <p class="eyebrow">04 · Automatització · Col·leccionisme</p>
    <h1>Col·lecció de xapes</h1>
    <p class="project-hero__intro">Un conjunt d’eines per analitzar, visualitzar i organitzar la meva col·lecció de xapes de cava.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Xapes">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#funcionalitats">Explora el projecte <span aria-hidden="true">↓</span></a>
      <a class="button button--text" href="https://www.xapes.net/ca/">Visita Xapes.net <span aria-hidden="true">↗</span></a>
    </div>
    <div class="project-meta"><span>Publicat el 22 de febrer de 2026</span><span>Python · Excel · Dades geogràfiques</span></div>
  </header>

  <article class="project-content" id="funcionalitats">
    <h2>La idea</h2>
    <p>De petit tenia una col·lecció de xapes de cava heretada, que he reprès els últims anys. En un intercanvi em van recomanar que no portés totes les repetides: moltes xapes són molt comunes i aporten poc valor d’intercanvi.</p>
    <p>Per identificar-les amb més criteri, vaig decidir quantificar com n’és de comuna cada xapa. Així puc organitzar la col·lecció i decidir quines repetides val la pena conservar.</p>
    <p>El projecte inclou sis scripts de Python, numerats segons l’ordre recomanat d’execució. No hi ha una dependència estrictament lineal entre tots, però seguir l’ordre ajuda a preparar les dades.</p>

    <h2 id="scraping">Recollida i puntuació de dades</h2>
    <p>L’script <strong>1. extract_xapes.py</strong> recull informació de xapes.net, incloent-hi quants usuaris tenen cada xapa i quants la tenen repetida. Amb aquests valors calcula una puntuació:</p>
    <p class="project-formula"><code>Puntuació = Num_colecció + Num_repetides × 2</code></p>
    <p>El procés recorre més de 200.000 xapes i genera <strong>Excel_xapes.xlsx</strong>, amb l’identificador, la col·lecció o cava, el nombre de col·leccionistes i de repetides, la puntuació, la data d’actualització i un camp per indicar si la xapa forma part de la meva col·lecció.</p>
    <figure class="project-figure">
      <img src="/Xapes/resources/Excel_xapes_exemple.png" alt="Exemple del full de càlcul amb l'inventari i les puntuacions de les xapes" loading="lazy">
      <figcaption>Exemple de l’inventari; en groc, xapes repetides que s’han descartat.</figcaption>
    </figure>
    <p>Com que s’afegeixen xapes noves i les puntuacions poden canviar, la data de l’última actualització permet saber quan es va revisar cada registre.</p>

    <h2>Visualització de les xapes</h2>
    <p>L’script <strong>2. genera_imatges.py</strong> descarrega a una carpeta les imatges corresponents a una llista d’identificadors. Això permet veure les xapes d’una col·lecció concreta o revisar les més importants que encara no tinc, sense obrir manualment cada URL.</p>
    <figure class="project-figure">
      <img src="/Xapes/resources/Carpeta_imatges_xapes.png" alt="Exemple de la carpeta amb imatges de xapes descarregades" loading="lazy">
      <figcaption>Imatges de xapes descarregades a partir dels seus identificadors.</figcaption>
    </figure>

    <h2>Mapa de caves i col·leccions</h2>
    <p>Els scripts <strong>3. estadistiques_xapes.py</strong>, <strong>4. comarc_prov.py</strong> i <strong>5. xapes_mapa.py</strong> agrupen les xapes per col·lecció o cava, calculen una puntuació i localitzen fins a les 1.000 col·leccions més destacades per municipi, comarca i província.</p>
    <ul>
      <li>La puntuació combina la quantitat de xapes i la importància de cadascuna.</li>
      <li>El municipi s’obté de xapes.net.</li>
      <li>La comarca i la província s’afegeixen a partir d’un fitxer CSV de municipis.</li>
    </ul>
    <p>Alguns municipis absents o escrits incorrectament a la font s’han hagut de corregir manualment.</p>
    <div class="project-map">
      <a class="project-map__link" href="/Xapes/resources/mapa_caves_20251213.html" target="_blank" rel="noopener">Obre el mapa en una pestanya nova <span aria-hidden="true">↗</span></a>
      <div class="project-map__frame">
        <button class="map-fullscreen" type="button" aria-label="Obre el mapa a pantalla completa">⛶</button>
        <iframe src="/Xapes/resources/mapa_caves_20251213.html" title="Mapa interactiu de caves i col·leccions de xapes" loading="lazy"></iframe>
      </div>
    </div>

    <h2>Probabilitat de trobar una xapa repetida</h2>
    <p>L’script <strong>6. probs_xapes.py</strong> estima, per a les col·leccions de les quals tinc com a mínim una xapa, la probabilitat que una xapa obtinguda sigui repetida. El càlcul té en compte:</p>
    <ul>
      <li>El nombre total de xapes de la col·lecció en comparació amb les que ja tinc.</li>
      <li>La importància de cada xapa, que afecta la probabilitat d’obtenir-la.</li>
      <li>L’antiguitat de la xapa i si és probable que encara es produeixi.</li>
    </ul>
    <figure class="project-figure project-figure--compact">
      <img src="/Xapes/resources/probs_xapes_output.png" alt="Exemple de les probabilitats estimades de xapes repetides per col·lecció" loading="lazy">
      <figcaption>Exemple de les probabilitats calculades per a algunes col·leccions.</figcaption>
    </figure>

    <p class="project-callout">Consulta els scripts i els detalls de la implementació al <a href="https://github.com/arnaugr55/Xapes">repositori del projecte a GitHub ↗</a>. També pots visitar <a href="https://www.xapes.net/ca/">xapes.net ↗</a> i llegir sobre el <a href="https://es.wikipedia.org/wiki/Placas_de_cava">col·leccionisme de plaques de cava ↗</a>.</p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Wordle_Solver/">Següent projecte: Wordle Solver →</a></footer>
</div>

<script>
  const projectMap = document.querySelector(".project-map__frame");
  const mapFullscreenButton = document.querySelector(".project-map .map-fullscreen");

  mapFullscreenButton.addEventListener("click", async () => {
    if (document.fullscreenElement === projectMap) {
      await document.exitFullscreen();
    } else {
      await projectMap.requestFullscreen();
    }
  });

  document.addEventListener("fullscreenchange", () => {
    const isFullscreen = document.fullscreenElement === projectMap;
    mapFullscreenButton.textContent = isFullscreen ? "×" : "⛶";
    mapFullscreenButton.setAttribute(
      "aria-label",
      isFullscreen ? "Surt de pantalla completa" : "Obre el mapa a pantalla completa"
    );
  });
</script>
