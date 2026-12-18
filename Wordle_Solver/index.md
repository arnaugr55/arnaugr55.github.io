---
title: Wordle Solver | Arnau Garriga Riba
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
    <p class="eyebrow">05 · Algorismes · Jocs de paraules</p>
    <h1>Wordle Solver</h1>
    <p class="project-hero__intro">Un assistent en Python que proposa paraules per resoldre el Wordle anglès pas a pas.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Wordle-solver">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#detalls">Com funciona <span aria-hidden="true">↓</span></a>
    </div>
    <div class="project-meta"><span>Publicat l’11 de desembre de 2022</span><span>Python · Jupyter Notebook · Algorismes</span></div>
  </header>

  <article class="project-content" id="detalls">
    <h2>Com funciona</h2>
    <p>El projecte és un notebook de Python que, a cada ronda, recomana una paraula per provar al <a href="https://www.nytimes.com/games/wordle/index.html">Wordle anglès</a>.</p>
    <p>La primera proposta és «SOARE», una paraula amb una bona combinació de lletres segons l’algorisme. Després d’introduir-la al joc, s’indica al notebook el resultat de cada lletra: verda (<code>G</code>), groga (<code>Y</code>) o grisa (<code>B</code>). L’algorisme actualitza les paraules possibles i proposa el següent intent, fins que troba la solució.</p>

    <figure class="project-figure">
      <img src="/Wordle_Solver/resources/Worlde_Solver_example.png" alt="Exemple dels intents i els resultats introduïts al solucionador de Wordle" loading="lazy">
      <figcaption>El notebook alterna entre les paraules que cal provar i l’entrada del resultat de colors.</figcaption>
    </figure>

    <h2>Paraules i solucions</h2>
    <p>El joc té 12.974 paraules acceptades com a intents, però només 2.316 poden ser la solució del dia. Les llistes de solucions possibles i de la resta de paraules es van obtenir de <a href="https://www.kaggle.com/datasets/bcruise/wordle-valid-words">Kaggle</a> i estan disponibles al repositori.</p>

    <h2>Com tria la paraula següent</h2>
    <p>A cada ronda, el codi calcula les freqüències de les lletres, tant en general com per a cadascuna de les cinc posicions. Només té en compte les paraules que encara encaixen amb les pistes introduïdes.</p>
    <ul>
      <li>Les propostes es trien entre totes les paraules acceptades mentre hi ha moltes solucions possibles.</li>
      <li>Quan queden cinc solucions o menys, les propostes es limiten a les paraules que poden ser la solució.</li>
      <li>Quan queden dues opcions, el notebook en proposa una; quan només en queda una, la dona com a solució.</li>
    </ul>

    <p class="project-callout">Vols veure el notebook i els detalls de la implementació? <a href="https://github.com/arnaugr55/Wordle-solver">Explora el repositori a GitHub ↗</a></p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Puzzle_Solver/">Següent projecte: Puzzle Solver →</a></footer>
</div>
