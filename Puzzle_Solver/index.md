---
title: Solucionador de puzzles | Arnau Garriga Riba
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
    <p class="eyebrow">06 · Visió per computador · MATLAB</p>
    <h1>Solucionador de puzzles</h1>
    <p class="project-hero__intro">Un projecte de visió per computador que separa les peces d’un puzzle i les col·loca automàticament a la seva posició.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Puzzle_solver-CAT-">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#detalls">Explora el projecte <span aria-hidden="true">↓</span></a>
    </div>
    <div class="project-meta"><span>Publicat el juny de 2021</span><span>MATLAB · Processament d’imatges</span></div>
  </header>

  <article class="project-content" id="detalls">
    <h2>De la imatge a la solució</h2>
    <p>El projecte resol automàticament un puzzle de 35 peces distribuïdes en una quadrícula de 7 × 5. A partir d’una fotografia del puzzle complet, el programa segmenta les peces individuals i en determina la posició correcta.</p>
    <p>El procés combina tècniques de processament d’imatges per detectar els contorns de les peces, reconèixer-ne els patrons i reconstruir la disposició original.</p>

    <figure class="project-figure project-figure--portrait">
      <img src="/Puzzle_Solver/resources/foto_final.jpg" alt="Resultat final del projecte de resolució de puzzles" loading="lazy">
      <figcaption>Imatge del resultat final del solucionador de puzzles.</figcaption>
    </figure>

    <h2>Implementació</h2>
    <p>La implementació es va fer en llenguatge M, utilitzant MATLAB i les seves eines de processament d’imatges.</p>
    <p class="project-callout">Consulta el codi i els materials del projecte a <a href="https://github.com/arnaugr55/Puzzle_solver-CAT-">GitHub ↗</a>.</p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Strava/">Torna a l’inici dels projectes →</a></footer>
</div>
