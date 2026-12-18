---
title: Simulació de la Champions | Arnau Garriga Riba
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
    <p class="eyebrow">02 · Simulació · Esports</p>
    <h1>Simulació de la Champions</h1>
    <p class="project-hero__intro">Una simulació en Python de la Champions League: des del sorteig de la fase de lliga fins a la final, amb classificacions, eliminatòries i simulacions a gran escala.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="https://github.com/arnaugr55/Simulacio_UCL">Veure el codi <span aria-hidden="true">↗</span></a>
      <a class="button button--text" href="#desenvolupament">Explora el projecte <span aria-hidden="true">↓</span></a>
    </div>
    <div class="project-meta"><span>Publicat el 30 d’agost de 2025</span><span>Python · Flask · Simulació</span></div>
  </header>

  <article class="project-content" id="desenvolupament">
    <p>El projecte simula el desenvolupament complet de la Champions League, des de la definició dels 144 partits de la fase de lliga fins a la final. També permet executar moltes simulacions consecutives i exportar-ne els resultats a un CSV.</p>

    <h2>Codi i estructura</h2>
    <ul>
      <li><strong>main.py</strong> orquestra el procés i demana les opcions de simulació, com ara el nombre d’iteracions o si es vol reutilitzar una fase de lliga ja generada.</li>
      <li><strong>funcions.py</strong> conté les funcions principals per generar la fase de lliga, simular partits i crear les classificacions i els resultats en HTML.</li>
    </ul>
    <p>Les preguntes inicials permeten configurar la simulació i evitar de repetir processos que poden trigar força estona.</p>

    <h2>Fase de lliga</h2>
      <p>La generació del calendari es fa en diverses etapes:</p>
      <ol>
        <li><strong>validem_sorteig_fase_lliga()</strong> repeteix el sorteig fins que s’han assignat tots els enfrontaments de la fase de lliga.</li>
        <li><strong>sorteig_fase_lliga()</strong> assigna vuit rivals a cada equip, respectant els límits d’equips del mateix bombo i de la mateixa lliga. Si no pot completar un sorteig, es torna a començar.</li>
        <li><strong>definim_local_visitant()</strong> converteix la matriu d’enfrontaments en els 144 partits i reparteix equitativament els partits de local i visitant.</li>
        <li><strong>assignar_jornades()</strong> distribueix els partits en vuit jornades.</li>
      </ol>
      <p>La funció <strong>fase_lliga_imatge()</strong> crea les imatges dels quatre bombos amb els rivals de cada equip. Com que generar un sorteig pot trigar, també es pot reutilitzar una fase de lliga ja preparada.</p>
    <figure class="project-figure project-figure--compact">
      <img src="/Simulació%20UCL/resources/fase_lliga_POT1.png" alt="Rivals assignats als equips del primer bombo de la fase de lliga" loading="lazy">
      <figcaption>Exemple dels enfrontaments assignats als equips del primer bombo.</figcaption>
    </figure>

    <h3>Simular partits i classificació</h3>
      <p>La funció <strong>partit()</strong> simula cada encontre a partir dels punts de poder de cada equip, basats en les valoracions del FC25. Per exemple, si el PSG té 83 punts i el Benfica 79, l’avantatge de camp suma 2 punts a l’equip local i en resta 1 al visitant.</p>
      <p>Amb els valors ajustats es calcula la probabilitat de victòria mitjançant la fórmula <code>poder_1^elevat / (poder_1^elevat + poder_2^elevat)</code>. L’exponent varia segons la ronda; a la fase de lliga és 15. El model reserva una probabilitat d’empat que disminueix quan augmenta la diferència entre els equips.</p>
      <p>També s’hi apliquen ajustos específics: per exemple, l’avantatge local del Bodo/Glimt i una reducció dels punts de poder dels equips ja classificats a la setena jornada, que poden jugar la vuitena amb suplents.</p>
      <p><strong>fase_lliga()</strong> simula els partits jornada a jornada i actualitza la classificació. <strong>html_results_fase_lliga()</strong> genera els resultats de cada jornada i <strong>html_table_fase_lliga()</strong> mostra la classificació i les zones de classificació. En acabar, <strong>desempat()</strong> resol els empats a punts.</p>
    <figure class="project-figure">
      <img src="/Simulació%20UCL/resources/resultats_jornada.png" alt="Resultats dels partits d'una jornada de la Champions simulada" loading="lazy">
      <figcaption>Resultats d’una jornada simulada.</figcaption>
    </figure>
    <figure class="project-figure project-figure--compact">
      <img src="/Simulació%20UCL/resources/classificacio_final.png" alt="Classificació final de la fase de lliga simulada" loading="lazy">
      <figcaption>Classificació de la fase de lliga.</figcaption>
    </figure>

    <h2>Playoffs i eliminatòries</h2>
    <p><strong>determinar_classificat()</strong> simula els partits d’anada i tornada de cada eliminatòria i, si el marcador global acaba empatat, resol el desempat. <strong>update_results()</strong> desa fins on ha arribat cada equip. <strong>genera_imatge_brackets_final()</strong> actualitza la imatge del bracket a mesura que s’avança de ronda, i <strong>bracket_phase()</strong> orquestra les eliminatòries fins a la final.</p>
    <figure class="project-figure">
      <img src="/Simulació%20UCL/resources/resultats_playoffs.png" alt="Resultats de les rondes eliminatòries de la Champions simulada" loading="lazy">
      <figcaption>Exemple de resultats dels playoffs.</figcaption>
    </figure>
    <figure class="project-figure">
      <img src="/Simulació%20UCL/resources/bracket_final.png" alt="Bracket de la fase eliminatòria de la Champions simulada" loading="lazy">
      <figcaption>Bracket de les rondes eliminatòries fins a la final.</figcaption>
    </figure>

    <h2>Resultats de 10.000 simulacions</h2>
    <p>El projecte pot executar simulacions repetides i guardar en un CSV els resultats de cada equip: quantes vegades guanya la Champions o arriba a la final, a les semifinals i a altres rondes. A continuació es poden consultar els resultats d’un exemple de 10.000 simulacions de la temporada 2025/26.</p>
    <div class="project-embed project-embed--tall">
      <iframe src="/Simulació%20UCL/resources/Equips_resultats_10000x.html" title="Resultats de 10.000 simulacions de la Champions League" loading="lazy"></iframe>
    </div>

    <p class="project-callout">Consulta el codi i els detalls de la implementació al <a href="https://github.com/arnaugr55/Simulacio_UCL">repositori del projecte a GitHub ↗</a>.</p>
  </article>

  <footer class="project-footer"><a href="/#projectes">← Torna als projectes</a><a href="/Flags_Similarity/">Següent projecte: Flags Similarity →</a></footer>
</div>
