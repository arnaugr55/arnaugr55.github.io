---
title: Flags Similarity | Arnau Garriga Riba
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
    <p class="eyebrow">03 · Machine learning · Visualització</p>
    <h1>Flags Similarity</h1>
    <p class="project-hero__intro">Un model KNN explora la semblança entre banderes i representa les seves relacions en gràfics interactius.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Flags-Similarity">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#resultats">Explora els resultats <span aria-hidden="true">↓</span></a>
    </div>
    <div class="project-meta"><span>Publicat el 19 de febrer de 2023</span><span>Python · KNN · Jupyter</span></div>
  </header>

  <article class="project-content" id="detalls">
    <h2>Les dades</h2>
    <p>El projecte parteix d’un conjunt de dades sobre banderes de 214 països i territoris. Inclou característiques dels països —com la zona, la superfície, la població, la llengua i la religió— i de les banderes, com els colors, les franges i els símbols.</p>
    <p>Les dades originals provenen d’un conjunt publicat el 1986 a la <a href="https://archive.ics.uci.edu/ml/datasets/Flags">UCI Machine Learning Repository</a>. Per actualitzar-lo, he afegit països nous, eliminat els que ja no existeixen i revisat les dades demogràfiques i les banderes que havien canviat. També he simplificat la característica d’estrelles i sols: cap, un o més d’un.</p>

    <h2>Conjunt de dades interactiu</h2>
    <p>Explora les característiques de les banderes en aquesta taula interactiva.</p>
    <div class="project-embed">
      <iframe src="/Flags_Similarity/resources/banderas_paises.html" title="Taula interactiva de dades de banderes" loading="lazy"></iframe>
    </div>

    <h2 id="resultats">Banderes més semblants</h2>
    <p>Amb un model de K veïns més propers es calculen, per a cada bandera, les deu més similars. L’usuari pot seleccionar un país i consultar les correspondències ordenades segons la semblança.</p>
    <figure class="project-figure">
      <img src="/Flags_Similarity/resources/top10_similitud.png" alt="Exemple de les deu banderes més semblants a la d'Espanya" loading="lazy">
      <figcaption>Exemple de banderes semblants a l’espanyola segons el model.</figcaption>
    </figure>

    <h2>Grafs de similitud</h2>
    <p>El notebook genera sis representacions en forma de graf per explorar les relacions entre banderes.</p>
    <div class="project-embed">
      <iframe src="/Flags_Similarity/resources/grafos_banderas_tabla.html" title="Galeria interactiva de grafs de similitud de banderes" loading="lazy"></iframe>
    </div>

    <p class="project-callout">El notebook inclou el codi i els resultats explicats pas a pas. <a href="https://github.com/arnaugr55/Flags-Similarity">Consulta’l a GitHub ↗</a></p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Xapes/">Següent projecte: Xapes →</a></footer>
</div>
